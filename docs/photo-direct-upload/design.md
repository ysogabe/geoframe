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
- Drive を止める: 鍵のファイルが無ければ Drive の段は飛ばされ、行は消えない（`drive/index.rs` の `NO_KEY`）。止めるための設定は無い。
- Mac のアプリ: 原本の取り出し・MD5・EXIF・位置の補完は Drive に依存しない。`DriveClient` への依存は `UploadCoordinator`・`UploaderService` にあり、`folderId` とリモートのファイル ID が履歴とキャッシュに入っている。

## 方針

| 論点 | 選んだ案 | 選ばなかった案と理由 |
|---|---|---|
| 受け取る場所 | 別プロセス `geoframe-ingest` | 写真サービスに足す: 認証が無く全インターフェースで待ち受けているため、書き込みの入口を置けない |
| Mac のアプリ | 既存アプリの送り先を置き換える | 新しいアプリ・ショートカット・osxphotos: 原本の取り出し、iCloud からの取り寄せ、重複確認、位置の補完を作り直すことになる |
| カタログへの書き込み | 写真サービスの新しい段 | 受け取り側が DB に書く: 書き手を 1 つにする約束を破る |
| 行の識別 | `source='upload'`、`drive_id='upl-<md5>'` | 新しい列: 表示用の画像の名前・サムネイル・回転が `drive_id` を使っており、変更が広がる。今の列を使えばスキーマは変わらず、`UNIQUE` が二重登録も防ぎ、前の版のバイナリでも表示できる |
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

- 専用ユーザー `geoframe-ingest` で動く。DB・AI・Drive には触れない。
- 待ち受けの検査・トークン・送信元の制限・接続数と時間の上限は、`geoframe-export` にあるものを小さな共有 crate `crates/geoframe-net` に移して両方で使う。認証のコードを 2 つに増やさないため。移すだけのコミットを先に置き、`geoframe-export` の試験がそのまま通ることを確かめる。

### 写真サービス（`crates/geoframe`）

- 新しい段 `register_uploads` を `index_drive` の次、`infer` の前に足す。位置のある写真を、同じ周の推定の起点にするため。
- 受付票ごとに次を行う。1 枚の失敗でほかの写真を止めない。
  1. 同じ MD5 の行があれば何もしない（登録済み）。
  2. 原本を開き、大きさと MD5 が受付票と合うことを確かめる。
  3. EXIF を読み、`imaging::store_derivative` で `derivatives/upl-<md5>.jpg` を作る。
  4. `display` を入れた行を 1 つのトランザクションで挿入する。挿入の直前に、同じ MD5 の行が無いことをもう一度確かめる。
- 1 周で最大 200 枚。ダウンロードが無いので `GEOFRAME_FETCH_PER_CYCLE` とは分ける。失敗した写真は `crate::backoff` で間隔を空けて試し、失敗の種類をメモリに持つ。
- 回転（`rotate.rs`）と回転ボタン（`web/static/js/photos.js`）は `source='upload'` も受け付ける。
- `GEOFRAME_DRIVE_SYNC`（既定 `1`）を足す。`0` のとき `index_drive` と `fetch_derivatives` は鍵を読まずに飛ばす。起動ログと運用タブに「Drive の読み取りは停止中」と出す。

### Mac のアプリ（別のリポジトリ）

- 送り先を表す protocol（接続の確認・登録済みの一覧・送信・状態の照会）を作り、GEOFRAME 用を実装する。Drive への送信と Google の認証は、画面・CLI から外す。
- 設定に GEOFRAME の URL とトークンを足す。トークンは Keychain に置き、Google 用とは項目を分ける。
- 登録済みかどうかは、いつも GEOFRAME の一覧で決める。履歴とキャッシュの `folderId` には送り先の識別子（`geoframe:<URL>`）を入れ、Drive の履歴とは分ける。Drive の履歴ファイルは書き換えない。
- 送り終えたあと、写真ごとに「登録済み」「処理中」「失敗」を表示する。

## インターフェース

### 受け取り API（`geoframe-ingest`）

すべて `Authorization: Bearer <トークン>` が要る。`<md5>` は小文字の 16 進 32 文字。

| 要求 | 内容 | 応答 |
|---|---|---|
| `GET /healthz` | 認証なし | `200 {"ok":true}` だけ |
| `GET /v1/photos` | 登録済み・処理中・失敗の一覧 | `200 {"photos":[{"md5","state","reason"?}]}` |
| `PUT /v1/uploads/<md5>` | 開始。本文は `{"size","name","location"?}` | 新規・途中は `200 {"state":"uploading","offset"}`、届いていれば `{"state":"received"}`、登録済みなら `{"state":"registered"}` |
| `PATCH /v1/uploads/<md5>?offset=N` | 本体の一部（最大 8 MiB） | `200 {"state","offset"}`。`offset` が合わなければ `409` と今の `offset` |
| `GET /v1/uploads/<md5>` | 途中の状態 | `200 {"state","offset"?,"reason"?}`、無ければ `404` |

- 状態は `uploading` → `received`（写真サービスの処理待ち）→ `registered`。取り込みに失敗すると `failed`。
- 最後の一部が届くと、サーバーが MD5 を確かめてから `received` を返す。合わなければ `422 md5_mismatch` を返し、届いた分を捨てる。
- 開始は何度送ってもよい。`size` が前と違うときは `409 size_mismatch`。`failed` の写真を開始し直すと、最初から受け取る。
- `location` は `{"lat","lon","source"}`。`source` は `photos_asset`・`uploader_manual`・`uploader_borrowed` のどれか。
- エラーは `{"error":"<固定の語>"}`。`unauthorized`（401）、`forbidden`（403）、`too_large`（413）、`unsupported_format`（415）、`storage_unavailable`・`catalog_unavailable`（503）、`insufficient_storage`（507）。
- 写真サービスに登録済みの一覧を聞けないときは `503 catalog_unavailable` にする。空の一覧は返さない（全部を未登録と誤らせないため）。

### 写真サービスに足す読み取り API

- `GET /api/admin/ingest/state` → `{"md5":[…],"failed":[{"md5","reason"}]}`。`geoframe-ingest` が loopback で読む。
- 同期の依頼は、今ある `POST /api/admin/ops/sync` を使う。最後の受け取りから 15 秒静かになったら 1 回だけ送る。409 や間隔の制限で断られたら、時間を空けて受付票が残っているあいだだけ送り直す。届かなくても定期の周で取り込まれる。

### 撮影日時と位置

- `taken_at` は `imaging::extract_exif` の値。無ければ空（Drive の写真で日時が無いときと同じ）。
- 位置は、EXIF にあれば `loc_source='exif'`。無くて `location` があれば `loc_source='drive_meta'`（Drive の補完と同じ値。推定の起点の条件を変えないため）。画面の表示名は「DRIVE」から「付属情報」に変える。

### 設定

| 場所 | 項目 |
|---|---|
| `geoframe-ingest` | `--listen`、`--allow`、`--originals-dir`（HDD）、`--state-dir`（SSD）、`--feed-base`（既定 `http://127.0.0.1:8080`）、トークンのファイル |
| 写真サービス | `GEOFRAME_DRIVE_SYNC`、`GEOFRAME_UPLOAD_QUEUE_DIR`、`GEOFRAME_UPLOAD_ORIGINALS_DIR`（どちらも空なら新しい段は飛ばす） |

## データ

| 場所 | 中身 | 権限 |
|---|---|---|
| HDD `<originals-dir>/.geoframe-originals` | 目印。配置のときに作る | 読み取りだけ |
| HDD `<originals-dir>/incoming/<md5>.part` | 受け取り途中 | `geoframe-ingest` だけ |
| HDD `<originals-dir>/originals/<md5 の先頭 2 文字>/<md5>.<拡張子>` | 原本 | `geoframe` グループが読める（0640） |
| SSD `<state-dir>/uploads/<md5>.json` | 途中の送信の大きさ・名前・位置 | `geoframe-ingest` だけ |
| SSD `<state-dir>/queue/<md5>.json` | 受付票。登録が確かめられたら `geoframe-ingest` が消す | `geoframe` グループが読める（0640） |

- 完了の順番: 本体を fsync → MD5 を確認 → `originals/` へ名前を変える → ディレクトリを fsync → 受付票を一時ファイルから名前を変えて置く。どこで止まっても、起動時に `incoming/`・`uploads/`・`queue/` を突き合わせて続きから進める。
- 再開の位置は `.part` の実際の大きさを正とする。
- 7 日間動きのない受け取り途中のファイルは消す。
- スキーマの変更は無い。`photos` の `source` に `upload` が加わる。`schema.rs` のコメントと文書を直す。
- 原本が失われても行と表示用の画像は残る。原本が無いことを理由に行を消さない。

## 安全面

- 待ち受けは tailnet の IP だけ。`0.0.0.0` と空のポートは起動時に断る。送信元は許可した IP だけで、403 を 401 より先に判定する。
- 通信は HTTP。tailnet の中は WireGuard で暗号化される。アプリは tailnet の名前か IP 以外の URL を受け付けず、別のホストへの転送には従わない。
- トークンは 32 文字以上の乱数。`geoframe-export` とは別のものにし、サーバーは `LoadCredential` で受け取ってハッシュだけを持つ。ログ・エラー・コマンドの引数に出さない。
- パスに使うのは検査済みの MD5 と、中身から決めた拡張子だけ。`name` は表示名としてだけ使い、制御文字と 255 バイトを超えるものは断る。
- 形式は先頭のバイトで判定する。1 枚 512 MiB まで、同時の受け取りは 2 枚まで、受け取り途中は合計 20 枚・4 GiB まで。HDD の空きが 50 GiB を切ったら断る。
- ファイルは `O_NOFOLLOW` と `create_new` で開く。
- HDD の確認: 起動時と、書き込みを始めるたびに、目印があることと、`<originals-dir>` がルートのファイルシステムと別のデバイスであることを確かめる。親ディレクトリを開いたまま相対で操作し、途中で外れても SSD に書かないようにする。
- unit: `RequiresMountsFor=`（ingest だけ）、`ReadWritePaths=` は専用の領域だけ、ほかは `geoframe-export.service` と同じ制限。写真サービスの unit には HDD への依存を足さない。
- 画像の解析は、今までどおり写真サービスの上限（512 MiB、約 1.8 億画素）の中で行う。`geoframe-ingest` は画像を解析しない。
- 写真サービスに足す `ingest/state` は、LAN から認証なしで読める。出すのは MD5 と失敗の種類だけで、名前・位置・パスは出さない。

## テスト計画

| 条件 | 確かめ方 |
|---|---|
| AC1・AC2・AC3 | `geoframe-ingest` の結合試験。偽の写真サービスを立て、5 形式、1 バイトの変化、同時送信、offset のずれ、途中の再起動を試す |
| AC2・AC4・AC5 | `register_uploads` の試験。同じ MD5 の Drive の行、EXIF の有無、位置の補完、位置なし、回転・非表示・位置の修正 |
| AC4（日時） | Mac の履歴にある EXIF の日時と、カタログの日時を MD5 で突き合わせる。写真は動かさない |
| AC6 | 待ち受け・401・403 の試験と、本番の待ち受けの確認。写真サービスの POST の経路の一覧が変わっていないこと |
| AC7 | 目印なし・同じデバイス・書き込みエラーの試験。検証用の小さなファイルシステムで外した状態を作る。本番の HDD は外さない |
| AC8 | `GEOFRAME_DRIVE_SYNC=0` で 2 周回し、行数と偽の Drive への要求が 0 件であること |
| AC9・AC10・AC11 | Mac の実機で確かめる。通信の部分は、今ある `URLProtocol` のスタブで単体試験を書く |

## リスクと対策

| リスク | 対策 |
|---|---|
| Drive 由来と EXIF 由来で撮影日時の作り方が違い、並び順がずれる | 切り替えの前に、既存の写真で突き合わせる（AC4） |
| Mac の MD5 と Drive の `md5Checksum` が合わず、既存の写真を二重に登録する | アプリは今も両者の一致で送信を検証している。切り替えの前に、登録済みの数枚が「登録済み」と出ることを確かめる |
| macOS が HTTP の通信を止める（ATS） | tailnet の名前だけに例外を付ける。Mac の実装の最初に、通信できることだけを試す |
| HDD が動作中に外れる・読み取り専用になる | 受け取りは 503 で止まる。登録済みの写真の表示は SSD だけで続く |
| 切り戻し | 前の版でも `upload` の行は表示できる（回転だけできない）。Drive は `GEOFRAME_DRIVE_SYNC=1` に戻せば再開する |
| Drive を止めたあと、Drive から取得済みの写真を持ち続けてよいか | 規約の文言からは決められない。技術的には残る。判断はオーナー |

## 実装の順番

このリポジトリ（PR 1 本）:

1. `geoframe-export` の待ち受け・トークンの部分を共有 crate に移す（動作は変えない）
2. 写真サービス: `register_uploads`、回転、`GEOFRAME_DRIVE_SYNC`、`ingest/state`
3. `geoframe-ingest`（API、保存、再開、同期の依頼）
4. unit・管理スクリプト・`deploy/README.md`・設定リファレンス・取り込みの説明の更新

Mac のアプリ（別のリポジトリ、PR 1 本。1〜3 で API が固まってから Mac 側で進める）:

5. 通信の試し（ATS と tailnet）、protocol と GEOFRAME 用の実装
6. 設定画面・状態の表示・文言、Drive と Google 認証の取り外し、文書の更新

切り替え:

7. 写真サービスと `geoframe-ingest` を配る（Drive の読み取りはまだ動いたまま）
8. 日時と MD5 の突き合わせ、少ない枚数での登録の確認
9. Drive に未処理の写真が無いことを確かめ、`GEOFRAME_DRIVE_SYNC=0` にする
