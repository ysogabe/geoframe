# Mac からの写真の直接登録 設計

- 作成: 2026-12-24
- 要求: [prd.md](prd.md)

## 概要

受け取り専用の小さなサービス `geoframe-ingest` を新しく作る。Mac のアプリは tailnet 経由で原本を分割して送り、`geoframe-ingest` は MD5 を確かめて HDD に置き、写真サービス（`geoframe serve`）に知らせる。写真サービスは同期サイクルの新しい段で原本を読み、表示用の画像を作ってカタログに登録する。

## 今の作り

- 取り込み: 同期サイクルは 8 段（`crates/geoframe/src/sync.rs:51`）。`index_drive` が Drive の一覧から行を作り、`fetch_derivatives` が原本を一時的に取って表示用の画像を作り、原本を消す（`drive/fetch.rs`）。
- 重複: 行の一意性は `drive_id` と `path` で決まり（`schema.rs`）、MD5 では判定していない。
- 回転: 原本ではなく今の表示用の画像を回す（`rotate.rs` の `read_source`）。`source='drive'` の行だけを受け付ける（`rotate.rs:204`）。
- ローカル経路（`photos/`）: 位置の無い写真には表示用の画像を作らず（`local.rs:651`）、回転もできない。`path` が同じ行を `source` を見ずに上書きする。
- 認証: 写真サービスには利用者の認証が無い。`geoframe-export` は、tailnet の IP だけの待ち受け・トークン・送信元の制限を持つ（`crates/geoframe-export/src/serve.rs`、`serve/token.rs`）。
- Drive を止める: 鍵のファイルが無ければ Drive の段は飛ばされ、行は消えない（`drive/index.rs` の `NO_KEY`）。止めるための設定は無い。保留の解除（`sync.rs` の `index_drive_stage_only`）と CLI の `--allow-mass-delete` は、定期の同期とは別に Drive を読む。
- 推定の取り消し: 起点の写真の位置が無くなると、`infer` は推定した位置と一緒に `display` も消す（`geo/infer.rs` の `write_plan`）。今は Drive から取り直して戻るが、Drive を止めると戻らない。
- 失敗の記録: `crate::backoff` はメモリだけにあり、再起動で消える。画像の解析でのメモリ確保の失敗は、段ごとの `catch_unwind` では拾えずプロセスが落ちる（`imaging/heic_guard.rs`）。
- Mac のアプリ: 原本の取り出し・MD5・EXIF・位置の補完は Drive に依存しない。`DriveClient` への依存は `UploadCoordinator`・`UploaderService` にあり、`folderId` とリモートのファイル ID が履歴とキャッシュに入っている。

## 方針

| 論点 | 選んだ案 | 選ばなかった案と理由 |
|---|---|---|
| 受け取る場所 | 別プロセス `geoframe-ingest` | 写真サービスに足す: 認証が無く全インターフェースで待ち受けているため、書き込みの入口を置けない |
| Mac のアプリ | 既存アプリの送り先を置き換える | 新しいアプリ・ショートカット・osxphotos: 原本の取り出し、iCloud からの取り寄せ、重複確認、位置の補完を作り直すことになる |
| カタログへの書き込み | 写真サービスの新しい段 | 受け取り側が DB に書く: 書き手を 1 つにする約束を破る |
| 行の識別 | `source='upload'`、`drive_id='upl-<md5>'` | 新しい列: 表示用の画像の名前・サムネイル・回転が `drive_id` を使っており、変更が広がる。今の列を使えばスキーマは変わらず、`UNIQUE` が二重登録も防ぎ、前の版のバイナリでも表示できる。Drive が発行する ID とは形も長さも違い、実際には重ならない |
| `photos/` に置く | 使わない | 上の「ローカル経路」の制限があり、`photos/` は SSD にある |
| 再開の仕組み | MD5 を鍵にした自前の小さな API | tus などの汎用の規格: 依存が増え、MD5 での重複確認は別に要る |

## 構成

```mermaid
flowchart LR
  A[Mac の写真アプリ] --> B[GeoFrame Uploader]
  B -- "tailnet / HTTP + トークン" --> C[geoframe-ingest]
  C -- 原本 --> H[(HDD originals/)]
  C -- 受付票 --> Q[(SSD queue/)]
  C -- "一覧の照会・同期の依頼（loopback）" --> S[geoframe serve]
  Q --> S
  H --> S
  S --> D[(SSD catalog.db・derivatives/)]
```

### `geoframe-ingest`（新しい crate `crates/geoframe-ingest`）

- 専用ユーザー `geoframe-ingest` で動く。DB・AI・Drive には触れず、画像も解析しない（形式を先頭のバイトで見分けるだけ）。
- `geoframe-export` と共通に使うのは、アドレスの判定・送信元の制限・トークンの照合・接続の受け付けだけ。小さな crate `crates/geoframe-net` に移し、上限の値は使う側が渡す。移すだけのコミットを先に置き、`geoframe-export` の試験がそのまま通ることを確かめる。
- トークンのファイルの検査は共通にしない。`LoadCredential` の写しは root の所有・0440 になるので、所有が root か自分で、その他の権限が無く、グループの権限は gid 0 の読み取りだけのものを受け付ける。`geoframe-export` の検査は緩めない。
- MD5 ごとに 1 つのロックを持ち、開始・一部の受け取り・完了・期限切れの掃除をすべてその中で行う。ロックを取ってから `.part` の大きさと `offset` を比べる。

### 写真サービス（`crates/geoframe`）

新しい段 `register_uploads` を `index_drive` の次、`infer` の前に足す。位置のある写真を、同じ周の推定の起点にするため。受付票ごとに次を行い、1 枚の失敗でほかの写真を止めない。

1. 受付票を検査する。16 KiB まで、ファイル名と中身の MD5 の一致、拡張子・位置の由来・位置の範囲。原本のパスは MD5 から組み立て、受付票の値は使わない。
2. 同じ MD5 で `display` のある行があれば、何もしない（登録済み）。
3. 原本を `O_NOFOLLOW|O_NONBLOCK` で開き、通常のファイルであることと大きさを確かめる。開いたファイルを子プロセス（同じバイナリの隠しサブコマンド）の標準入力に渡す。
4. 子プロセスは、原本を 1 回だけメモリに読み、MD5 の確認・EXIF・表示用の画像の生成をすべてそのバイト列で行い、結果を標準出力で返す。DB・設定・鍵は読まない。始めに自分のメモリの上限（`RLIMIT_AS`）を掛ける。今の unit は `OOMPolicy=stop` なので、カーネルに子が殺されるとサービスごと止まるため。親は 1 度に 1 つだけ動かし、出力の大きさと時間に上限を付け、サービスの停止では子も止める。
5. `lock_derivatives` を取り、`derivatives/upl-<md5>.jpg` を書く。子プロセスを待つあいだはロックを持たない。
6. 1 つのトランザクションで、同じ MD5 の行をもう一度探す。無ければ `display` を入れた行を挿入する。`display` の無い Drive の行があれば、新しい行を作らず、その行に `display`・日時・位置を入れる（保存済みの回転も反映する。規則は「撮影日時と位置」）。

失敗は 2 つに分ける。

- 一時的（HDD が読めない、DB に書けない、子プロセスを起動できない）: 受付票を残し、間隔を空けて試す。
- 確定（壊れている、対応していない、画素数の上限、原本が無い・合わない、子プロセスが 2 回続けて異常終了・時間切れ）: 試行の番号と理由を `ingest/state` で返し、受付票が消えるまで解析し直さない。

確定した失敗は写真サービスのメモリにだけ持つ。受け取り側が拾う前に写真サービスが再起動したら、残っている受付票からもう一度解析する。解析で落ちるのは子プロセスだけなので、何枚あっても、何度くり返しても、サービスの再起動の上限（120 秒に 5 回）を使わない。

1 周で最大 200 枚。ダウンロードが無いので `GEOFRAME_FETCH_PER_CYCLE` とは分ける。

ほかの変更:

- `infer` は、推定を取り消すときに `display` を消さない。配信用の一覧は位置のある写真だけを出すので、位置の無い写真が配信されることはない。**Drive を止める前に必ず入れる。**
- `index_drive` は、一覧の MD5 が `source='upload'` の行と同じなら、挿入も更新もしない（Drive で同じ ID のファイルが差し替えられ、直接登録済みの写真と同じ中身になった場合を含む。そのときは今の Drive の行と画像を残す）。更新は `source='drive'` の行に限る。
- `GEOFRAME_DRIVE_SYNC`（既定 `1`）を足す。`0` のとき、`index_drive` と `fetch_derivatives` は段の入口で、鍵を読まずに終わる。保留の解除・CLI・`--dry-run` も同じ段を通るので止まる。運用タブに「Drive の読み取りは停止中」と出し、保留の解除は受け付けない。
- 回転（`rotate.rs`）と回転ボタン（`web/static/js/photos.js`）は `source='upload'` も受け付ける。

### Mac のアプリ（別のリポジトリ）

- 送り先を表す protocol（接続の確認・登録済みの一覧・送信・状態の照会）を作り、GEOFRAME 用を実装する。Drive への送信と Google の認証は、画面・CLI から外す。
- 重複の判定（`RemoteIndex`）に入れるのは `registered` だけ。`uploading` はサーバーの `offset` から続け、`received` は状態を照会し、`failed` は理由を出して、送り直すかを利用者が選ぶ。
- 今の「完了の応答と一覧の両方で確かめる」検証は、「`received` の応答と、あとから照会した `registered`」に置き換える。中止は送信と照会を止めるだけにし、次に開いたときに MD5 で照会する。
- 履歴とキャッシュの送信状態は、送り先ごとに持つ。今は写真 1 枚に状態が 1 つで、送り先が不明なら一致とみなしているため、送り先の識別子を足すだけでは Drive の履歴と混ざる。MD5 の計算結果は送り先に関係なく使い回す。Drive の履歴ファイルは書き換えない。
- 接続は、tailnet のアドレスを持つインターフェースに拘束する（Network.framework の `requiredInterface` と、送信元アドレスの指定）。確かめてからつなぐだけでは、直後に Tailscale が切れたときに別の経路へ出うるため。拘束できることを実機で確かめられなければ、サーバーを検証できる HTTPS に変える。どちらにするかは、`geoframe-ingest` を作る前に決める。
- トークンは Keychain に「この端末だけ・同期しない」で置き、Google 用とは項目を分ける。CLI では標準入力から受け取り、引数と環境変数では受け取らない。

## インターフェース

### 受け取り API（`geoframe-ingest`）

`/healthz` 以外は `Authorization: Bearer <トークン>` が要る。送信元の制限は `/healthz` にもかかる。`<md5>` は小文字の 16 進 32 文字。

| 要求 | 内容 | 応答 |
|---|---|---|
| `GET /healthz` | トークンなし | `200 {"ok":true}` だけ |
| `GET /v1/photos` | 登録済み・処理中・失敗の一覧 | `200 {"photos":[{"md5","state","ticket"?,"reason"?}]}` |
| `PUT /v1/uploads/<md5>` | 開始。本文は `{"size","name","location"?,"retry"?}` | 記録が無ければ受け取りを始めて `uploading`。あれば今の状態をそのまま返す（`failed` も変えない） |
| `PATCH /v1/uploads/<md5>?ticket=T&offset=N` | 本体の一部（最大 8 MiB） | 書いたあとの状態。`ticket` か `offset` が合わなければ `409` と今の状態 |
| `GET /v1/uploads/<md5>` | 1 枚の状態 | 今の状態。無ければ `404` |

- 状態の形は、どの経路も `{"state","ticket"?,"offset"?,"reason"?}`。`ticket` は試行の番号で、受け取りを始めるたびに新しくなる。
- 状態は `uploading` → `received`（写真サービスの処理待ち）→ `registered`。取り込めないと確定したら `failed`。3 つの照会の経路は、いつも同じ状態を返す。
- `registered` は、同じ MD5 で表示用の画像がある行がカタログにあること。Drive の `md5Checksum` は小文字にそろえて比べ、MD5 の無い行は一致とみなさない。
- 最後の一部が届くと、サーバーが MD5 を確かめてから `received` を返す。合わなければ `422 md5_mismatch` を返し、届いた分を捨てて同じ試行の 0 からに戻す。届き終わった写真に一部がもう一度来たら、書かずに今の状態（`received`・`registered`・`failed`）を返す。
- 開始は何度送ってもよい。`size` が前と違うときは `409 size_mismatch`。
- 送り直しは、利用者が選んだときだけ、`retry` に失敗した試行の `ticket` を入れて送る。今の状態が `failed` で `ticket` が一致するときだけ、新しい試行を始める。通信の再試行や遅れて届いた要求では、失敗の記録は消えない。
- `size` は 1 以上 512 MiB 以下。`offset` と長さの和が `size` を超えたら、書く前に断る。未知のキー・重複したキーは断る。
- `location` は `{"lat","lon","source"}`。有限の値で、緯度は ±90、経度は ±180 まで。`source` は `photos_asset`・`uploader_manual`・`uploader_borrowed` のどれか。
- エラーは `{"error":"<固定の語>"}`。`unauthorized`（401）、`forbidden`（403）、`stale_ticket`・`offset_mismatch`（409）、`busy`（409）、`too_large`（413）、`unsupported_format`（415）、`storage_unavailable`・`catalog_unavailable`・`backlog_full`（503）、`insufficient_storage`（507）。
- 写真サービスの状態を確かめられないとき、または取り込みが無効（`GEOFRAME_INGEST=0`）のときは、`503 catalog_unavailable` にする。空の一覧は返さない（全部を未登録と誤らせないため）。
- 本体の受け取りは、30 秒進みが無いか、全体で 5 分を超えたら切る。

### 写真サービスに足す読み取り API

- `GET /api/admin/ingest/state` → `{"ingest":true,"md5":[…],"failed":[{"md5","ticket","reason"}]}`。
- `geoframe-ingest` は loopback で読む。転送に従わず、proxy を使わず、大きさと時間に上限を付ける。形の違う応答は `catalog_unavailable` とし、受付票を消す根拠にしない。
- 写真サービスには認証が無いので、LAN と tailnet からも読める。出すのは MD5・試行の番号・失敗の種類だけで、名前・位置・パスは出さない。今の `/api/admin/*` がすでに出している情報より狭い。

同期の依頼は、今ある `POST /api/admin/ops/sync`（本文 `{}`）を使う。受付票が残っていて、前に受け付けられた依頼のあとに受付票の顔ぶれが変わっていれば送る。15 秒ごとに見るだけで、ほかのタイマーは持たない。間隔は、写真サービスが今も持つ「前回の終了から 60 秒」の制限に任せ、断られたら次の 15 秒で送り直す。届かなくても定期の周で取り込まれる。

### 撮影日時と位置

- `taken_at` は EXIF の値（今のローカル写真と同じ読み方）。無ければ空（Drive の写真で日時が無いときと同じ）。
- 位置は、EXIF にあれば `loc_source='exif'`。無くて `location` があれば `loc_source='drive_meta'`（Drive の補完と同じ値。推定の起点の条件を変えないため）。画面の表示名は「DRIVE」から「付属情報」に変える。
- `display` の無い Drive の行を使うとき: 手で直した位置（`manual`）は変えない。それ以外は、EXIF → その行の Drive の位置（`exif`・`drive_meta`）→ `location` の順で、最初にあるものを使う。推定した位置は無いものとして扱う。位置が変わったら地名と標高を空にし、後ろの段で付け直す。日時は、EXIF にあればその値、無ければ行の値を残す。

### 設定

| 場所 | 項目 |
|---|---|
| `geoframe-ingest` | `--listen`、`--allow`、`--originals-dir`（HDD）、`--originals-id`（目印の値）、`--state-dir`（SSD）、`--feed-base`（既定 `http://127.0.0.1:8080`）、トークンのファイル |
| 写真サービス | `GEOFRAME_DRIVE_SYNC`、`GEOFRAME_UPLOAD_QUEUE_DIR`、`GEOFRAME_UPLOAD_ORIGINALS_DIR`、`GEOFRAME_UPLOAD_ORIGINALS_ID`（後ろの 3 つがそろわなければ新しい段は飛ばす） |

## データ

所有はすべて `geoframe-ingest:geoframe-ingest`。写真サービスには、unit の drop-in で `SupplementaryGroups=geoframe-ingest` を足して読ませる。逆に `geoframe-ingest` を `geoframe` グループに入れることはしない（カタログとバックアップが読めてしまうため）。

| 場所 | 中身 | 権限 |
|---|---|---|
| HDD `<originals-dir>/.geoframe-originals` | 目印（乱数の ID） | 0440 |
| HDD `<originals-dir>/incoming/<md5>.part` | 受け取り途中 | ディレクトリ 0700 |
| HDD `<originals-dir>/originals/<md5 の先頭 2 文字>/<md5>.<拡張子>` | 原本 | ディレクトリ 0750、ファイル 0640 |
| SSD `<state-dir>/uploads/<md5>.json` | 状態の正。段階・試行の番号・大きさ・名前・位置・失敗の理由 | ディレクトリ 0700 |
| SSD `<state-dir>/queue/<md5>.json` | 受付票（写真サービスへの依頼） | ディレクトリ 0750、ファイル 0640 |

完了の順番は、`.part` を fsync → MD5 を確認 → `originals/` へ名前を変えて両方のディレクトリを fsync → 受付票を書いて fsync → 状態を `received` にする → 応答を返す。状態と受付票は、一時ファイルから名前を変えて置く。

状態をそろえる処理は 1 つだけにする。MD5 のロックの中で、上から順に見て最初に当てはまる行を行い、変わる所が無くなるまでくり返す。起動時、最後の一部が届いたとき、`PUT`・`PATCH`・`GET` を受けたとき、`ingest/state` を読んだとき（受付票があるあいだ 15 秒ごと）に、同じ処理を呼ぶ。SSD への書き込みだけが失敗してプロセスが生きている場合も、次の呼び出しで続きから進む。

| 順 | 見つかったもの | すること |
|---|---|---|
| 1 | カタログに登録済み | 受付票 → `.part` → 状態の順に消す（原本は残す） |
| 2 | 状態が `failed` | 受付票 → 原本 → `.part` の順に、残っているものを消す。状態は残す |
| 3 | `ingest/state` に、同じ `ticket` の確定した失敗 | 状態を `failed` と理由にする（→ 2） |
| 4 | 状態が `received` で、原本が無い | 状態を `failed`（`original_missing`）にする（→ 2） |
| 5 | 原本がある | 状態が `uploading` なら大きさと MD5 を確かめる（合わなければ原本と受付票を消して → 7）。受付票が無ければ出し、状態を `received` にする |
| 6 | 全部届いた `.part` | MD5 を確かめて `originals/` へ移す（→ 5）。合わなければ `.part` を消す（→ 7） |
| 7 | 途中の `.part`、または何も無い | `uploading`。`offset` は `.part` の実際の大きさ（無ければ 0） |

- 状態のファイルは最初に書き、最後に消す。状態の無い `.part` と受付票は、起動時に消す。状態の無い原本は登録済みのものなので残す。
- カタログの状態を確かめられないあいだは、この処理をせずに `503 catalog_unavailable` を返す。登録済みや失敗の写真を、受付票から処理し直さないため。
- 1 が 2・3 より先なので、失敗と記録したあとに登録済みになった写真（Drive から入った場合など）は `registered` になる。
- 送り直し（`retry`）は、2 の掃除が終わってから、新しい `ticket` の `uploading` を書く。古い試行の結果は `ticket` が合わないので使われない。
- HDD が読めないときは、状態を変えずに待つ。
- 3 日間動きのない受け取り途中のファイルは消す。失敗の記録は 90 日で消す。
- スキーマの変更は無い。`photos` の `source` に `upload` が加わる。`path` は `NULL` のままにする（ローカル写真の索引が `path` で照合するため）。
- 原本が失われても行と表示用の画像は残る。原本が無いことを理由に行を消さない。

## 安全面

- 待ち受けは tailnet の IP だけ。`0.0.0.0`・loopback・ポート 0 は起動時に断る。許可する送信元は Mac だけにし、403 を 401 より先に判定する。
- 通信は HTTP。tailnet の中は WireGuard で暗号化される。Tailscale が切れた Mac から平文で出ることは、アプリが接続を tailnet のインターフェースに拘束して防ぐ（AC12）。
- トークンは 32 文字以上の乱数。`geoframe-export` とは別のものにし、サーバーはハッシュだけを持つ。漏れたときは、ファイルを差し替えて再起動し、Mac で入れ直す。
- ログに出すのは経路のひな形・状態・大きさだけ。MD5 は、認証を通り、受け取りの記録があるものだけ出す。名前・位置・トークンは出さない。
- `name` は表示名としてだけ使い、制御文字と 255 バイトを超えるものは断る。
- 上限: 1 枚 512 MiB、同時の受け取り 2 枚、受け取り途中は 20 枚・宣言の大きさで 4 GiB、登録待ちは 2,000 枚・20 GiB。HDD の空きが 50 GiB を切ったら断る。空きは一部を書くたびに確かめる。
- HDD の確認: 要求ごとに `<originals-dir>` を開き、その fd から目印を読んで `--originals-id` と比べ、以後の作成・名前の変更も同じ fd からの相対で行う。写真サービスも、読む前に同じ確認をする。
- SSD 側のマウント先のディレクトリは root の所有で、`geoframe-ingest` は書けない。確認が漏れても SSD には書けない。目印は、`findmnt` でマウントを確かめてから作る。
- `geoframe-ingest` の unit: `RequiresMountsFor=`、`ReadWritePaths=` は `<originals-dir>` の 1 つだけ（分けると名前の変更が別のマウントをまたいで失敗する）、`UMask=0027`、`StateDirectoryMode=0750`、`LoadCredential=`。ほかは `geoframe-export.service` と同じ制限。HDD が無ければ起動せず、アプリには「つながらない」と見える。HDD を戻したあとは手で起動する。
- 写真サービスの unit には HDD への依存を足さない。

## テスト計画

| 条件 | 確かめ方 |
|---|---|
| AC1・AC3 | `geoframe-ingest` の結合試験。完了・失敗・掃除の各操作の直後に強制終了し、上の表のとおりにそろうこと。受付票や状態の書き込みだけが失敗し、プロセスは動き続ける場合。失敗のあとに遅れて届いた `PUT`・`PATCH`、古い `ticket`、`offset` のずれ、同じ `offset` の同時送信、最後の応答の喪失、1 バイトの変化 |
| AC1・AC2・AC4・AC5 | 2 つのサービスを実際につないだ結合試験。5 形式を表示用の画像まで通す。Drive と直接登録の両方の順序、Drive の同じ ID のファイルの差し替え、`display` と位置の無い Drive の行。日時と位置は期待値付きの試験データ |
| AC4（既存との比較） | Mac の履歴にある EXIF の日時と、カタログの日時を MD5 で突き合わせる。写真は動かさない |
| AC6 | 待ち受け・401・403 の試験と、本番の待ち受けの確認。写真サービスの POST の経路の一覧が変わっていないこと |
| AC7 | 目印なし・違う目印・書き込みエラーの試験と、検証用の小さなファイルシステムで外す・読み取り専用にする試験。本番の HDD は外さない |
| AC8 | 偽の Drive への要求が 0 件であること（定期・保留の解除・CLI・`--dry-run`）。回転済みの写真で推定を取り消し、一覧・サムネイル・検索が動くこと |
| AC9 | 壊れた画像。子プロセスが落ちる・止まる・メモリの上限に当たる写真（試験用の差し込み）を 6 枚と正常な写真を同じ周に入れ、写真サービスのプロセスが変わらず、正常な写真が登録されること。失敗のあとの 2 つのサービスそれぞれの再起動と送り直し |
| AC9・AC10・AC11・AC12 | Mac の実機で確かめる。AC12 は、送信の前・接続の直後・本体の送信中のそれぞれで Tailscale を切り、ほかのインターフェースにサーバー宛てのパケットが出ないことをパケットの記録で見る |

## リスクと対策

| リスク | 対策 |
|---|---|
| Drive 由来と EXIF 由来で撮影日時の作り方が違い、並び順がずれる | 切り替えの前に、既存の写真で突き合わせる（AC4） |
| Mac の MD5 と Drive の `md5Checksum` が合わず、既存の写真を二重に登録する | アプリは今も両者の一致で送信を検証している。切り替えの前に、登録済みの数枚が「登録済み」と出ることを確かめる |
| macOS が HTTP の通信を止める（ATS）、または接続を tailnet に拘束できない | `geoframe-ingest` を作る前に、小さな試験用の接続だけを Mac で試して方式を決める。だめなら HTTPS（tailnet の証明書）にする |
| 通信が中継サーバー経由になり遅い | 本体の時間の上限を「進みの有無」で切る。同じ接続の試しで速度も測る |
| 前の版へ戻す | 下の「戻し方」のとおりにする |
| Drive を止めたあと、Drive から取得済みの写真を持ち続けてよいか | 規約の文言からは決められない。技術的には残る。判断はオーナー |

## 戻し方

- PR ② → PR ① の版: `geoframe-ingest` を止めてから戻す。Drive の停止と表示用の画像の保持は効いたまま。`upload` の行は表示できる（回転だけできない）。
- PR ① より前の版: 起動する前に、`GEOFRAME_INGEST=0` と、`GEOFRAME_DRIVE_KEY` を存在しない絶対パスにする設定の両方を入れる。前の版は `GEOFRAME_DRIVE_SYNC` を知らず、鍵があると `sync --dry-run` でも Drive へつなぐ。取り込みを動かすと、推定の取り消しで表示用の画像への参照も消える。
- PR は ② → ① の順に取り消す。② を残して ① だけを取り消すことはしない。

## 実装の順番

このリポジトリ（PR 2 本。① は単独でマージでき、② は ① の上に載る）:

1. PR ①「Drive を止められるようにする」: 推定の取り消しで `display` を残す、`GEOFRAME_DRIVE_SYNC`、運用タブの表示
2. 接続の試し（Mac の実機。ATS・tailnet への拘束・速度）。HTTP のままか HTTPS にするかをここで決める
3. PR ②「直接登録」:
   1. 共通の部分を `geoframe-net` に移す（動作は変えない）
   2. 写真サービス: `register_uploads`、`ingest/state`、回転、`index_drive` の重複の防止
   3. `geoframe-ingest`（API、保存、再開、同期の依頼）と、2 つをつないだ試験
   4. unit・管理スクリプト・`deploy/README.md`・設定リファレンス・取り込みの説明の更新

Mac のアプリ（別のリポジトリ、PR 1 本。PR ② の API が固まってから Mac 側で進める）:

4. protocol と GEOFRAME 用の実装
5. 送り先ごとの履歴、設定画面・状態の表示・文言、Drive と Google 認証の取り外し、文書の更新

切り替え:

6. PR ① の版を配る（Drive の読み取りはまだ動いたまま）
7. PR ② の版と `geoframe-ingest` を配る。Mac からの直接の送信はまだ始めない
8. 日時と MD5 を突き合わせる
9. Mac の今のアプリで新しい送信を止め、送信と照合が終わるのを待ってからアプリを終了する。以後、今の版は起動しない
10. そのあとに同期を 1 回動かす。Drive の一覧の全部の写真（最後に送った分を含む）が、表示用の画像付きで登録されたことを MD5 で確かめる
11. `GEOFRAME_DRIVE_SYNC=0` にする
12. Mac に新しい版を入れ、少ない枚数を送って AC を確かめてから、普段の利用に移る
