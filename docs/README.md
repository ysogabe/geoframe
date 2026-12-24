# ドキュメント

このディレクトリには、プロジェクト全体に関係する文書を置きます。ビルドや運用など、
特定コンポーネントだけに関係する説明は、そのコンポーネントの近くに配置します。

## はじめに読む文書

| 文書 | 状態 | 内容 |
|---|---|---|
| [使い方](USAGE.md) | 現行 | ビルドと起動、外部との通信、設定とデータの扱い、試験の回し方 |
| [写真パイプライン](architecture/photo-pipeline.md) | 現行 | 写真の取り込みから配信APIまでの流れ |
| [写真カタログ](architecture/photo-catalog.md) | 参照 | SQLiteとメタデータ分離の設計・設計履歴 |
| [写真フィードの契約](architecture/photo-feed-contract.md) | 現行 | 表示クライアント（miharashi）へ渡す写真一覧と画像 |
| [ADR 0008: 写真管理基盤への転換](decisions/0008-photo-platform-and-miharashi-display.md) | 現行 | 表示をmiharashiへ移し、GEOFRAMEを写真管理基盤にした経緯 |
| [Rust写真管理APIと外部AI Providerの設計案](architecture/rust-api-and-ai-providers-proposal.md) | 履歴 | Rust単一バイナリ化の設計判断。範囲はP0〜P5bで実装済み（共有crateなど未導入の案も残る）。現行の仕様は上の文書と`rust-migration/`の実装記録 |
| [Rust移行の実装記録](rust-migration/plan.md) | 履歴・実装記録 | 計画（plan.md）、タスク表、フェーズごとの受入、本番切替の記録（cutover.md）。現行の仕様ではなく、当時の判断と検証の記録 |
| [紹介ページ（LP）の管理](LP.md) | 現行 | `site/`の静的な紹介ページと、GitHub Pagesの手動公開の手順 |
| [公開準備チェックリスト](public-release-checklist.md) | 現行 | 2026-10-30にPublicにしたときの監査の結果と判断の記録 |
| [管理画面の整え直し（A）](admin-rework/prd.md) | 計画 | 3ページの管理画面を「状況 / 写真 / 設定」の3タブに統合する PRD と[設計](admin-rework/design.md)（2026-10-30） |
| [運用コンソール（C）](admin-ops/prd.md) | 実装中（PR ① マージ済み） | 同期・品質解析・AI ジョブの再試行・停止の解除・大量削除の保留の解除を稼働中の `serve` の「運用」タブから行う PRD と[設計](admin-ops/design.md)（2026-11-01） |
| [ライブラリの見直し](admin-library-browse/prd.md) | 計画 | ライブラリタブのカードの横並び・選んで見る・検索（日付の言葉・場所の候補）・場所と地図の統合の PRD と[設計](admin-library-browse/design.md)（2026-11-02） |
| [国・地域別の場所表示](international-places/prd.md) | 実装済み | 海外写真の国・州/県相当の分類、既存写真の再分類、国・地域のカードと検索の[設計](international-places/design.md)（2026-11-04） |
| [note 記事用の写真書き出し](note-photo-export/prd.md) | 計画 | 日付を指定して表示用 JPEG と manifest を Google Drive へ書き出す別プロセス（`geoframe-export`）の PRD と[設計](note-photo-export/design.md)（2026-11-20。判断 U1〜U7 は 2026-11-22 に反映、U8 は判断待ち） |
| [Mac からの写真の直接登録](photo-direct-upload/prd.md) | 計画 | Drive を通さず、Mac のアプリから tailnet 経由で原本を受け取る別プロセス（`geoframe-ingest`）の PRD と[設計](photo-direct-upload/design.md)（2026-12-24） |
| [設定リファレンス](reference/configuration.md) | 現行 | 環境変数の一覧（手で保ち、コードとの照合を`cargo test`が検査） |
| [デプロイ](../deploy/README.md) | 現行 | systemd、更新、バックアップ |

## ディレクトリ構成

### `admin-library-browse/` — ライブラリの見直し

2026-11-02 開始。ライブラリタブのカードを横に並べ、選ぶと下に写真を出し、旅・日付・場所に探す手段を足し、場所と地図を 1 つの画面にする計画。

- [PRD](admin-library-browse/prd.md) / [設計](admin-library-browse/design.md)

### `admin-ops/` — 運用コンソール（C）

2026-11-01 開始。サービスを止めずに、同期・品質解析・AI ジョブの再試行・停止の解除・Drive の大量削除の保留の解除を画面から行う計画。

- [PRD](admin-ops/prd.md) / [設計](admin-ops/design.md)

### `admin-rework/` — 管理画面の整え直し（A）

2026-10-30 開始。3 ページの管理画面を 1 枚の 3 タブに統合し、旅行ブログを設定で無効にし、設定タブを足す計画。旅行ブログは「作り直す予定」で残していたが、2026-11 に機能ごと削除した（書き出しは `geoframe-export` が引き継いだ）。

- [PRD](admin-rework/prd.md) / [設計](admin-rework/design.md)

### `architecture/` — 設計

コードを変更するときにも参照する、システム設計と実装上の契約です。

- [写真カタログとメタデータ分離](architecture/photo-catalog.md)
- [現行の写真パイプライン](architecture/photo-pipeline.md)
- [写真フィードの契約（表示クライアント向け）](architecture/photo-feed-contract.md)
- [Rust写真管理APIと外部AI Providerの設計案（履歴。範囲は実装済み）](architecture/rust-api-and-ai-providers-proposal.md)

### `decisions/` — 意思決定記録

アーキテクチャ上の意思決定記録（ADR）です。判断が変わった場合は過去の記録を黙って
書き換えず、置き換える新しいADRを追加します。

- [ADR 0001: 旅行ブログ生成](decisions/0001-travel-blog-generation.md)（2026-11 に機能を削除）
- [ADR 0002: 画面電源の手動オーバーライド](decisions/0002-screen-power-override-via-ha.md)（廃止）
- [ADR 0003: 画面制御の状態機械](decisions/0003-screen-control-state-machine.md)（廃止）
- [ADR 0004: 表示モードのアービトレーション](decisions/0004-frontend-display-mode-arbitration.md)（廃止）
- [ADR 0005: エージェント稼働データのHAバス](decisions/0005-agent-status-via-ha-bus.md)（廃止）
- [ADR 0006: 実装順序（Wave構成）](decisions/0006-implementation-sequencing.md)（廃止）
- [ADR 0007: 管理画面のキーマップ保存](decisions/0007-admin-keymap-write-path.md)（廃止）
- [ADR 0008: GEOFRAMEを写真管理基盤にし、表示はmiharashiへ移す](decisions/0008-photo-platform-and-miharashi-display.md)

### `note-photo-export/` — note 記事用の写真書き出し

2026-11-20 開始。日付（または期間）を指定すると、その期間の全写真（非表示を除く）の表示用 JPEG と manifest を Google Drive へ書き出す別プロセス（`geoframe-export`）を作る計画。別 VM のエージェントが tailnet 経由で呼ぶ。写真サービスには読み取り専用の一覧 API を 1 つだけ足す。

- [PRD](note-photo-export/prd.md) / [設計](note-photo-export/design.md)

### `photo-direct-upload/` — Mac からの写真の直接登録

2026-12-24 開始。Drive を通さず、Mac のアプリから tailnet 経由で写真の原本を受け取って登録する計画。

- [PRD](photo-direct-upload/prd.md) / [設計](photo-direct-upload/design.md)

### `reference/` — リファレンス

コードと照合できる一覧です。手で保ちますが、コードが読む名前が載っていないと
`cargo test`（`crates/geoframe/tests/env_reference.rs`）が失敗します。

- [設定リファレンス（環境変数）](reference/configuration.md) — Rustのコードが読む`GEOFRAME_*`の一覧

### `rust-migration/` — Rust移行の実装記録

PythonからRustの単一バイナリへ移した作業（Issue #54、P0〜P5b）の計画、タスク表、フェーズごとの
設計・受入の記録です。**全体が履歴・実装記録**で、現在のコードの仕様書ではありません。移行中の
検証環境、日付付きの手順、当時のPython版との比較を含みます。現行の仕様は`architecture/`と
`reference/`を見てください。読み始めの文書:

- [実装計画](rust-migration/plan.md) / [タスク表](rust-migration/tasks.md)
- [サーバーの設計](rust-migration/server.md) / [ビルド](rust-migration/build.md)
- [本番切替の記録](rust-migration/cutover.md)
- AI: [設定](rust-migration/ai-config.md) / [Provider](rust-migration/ai-provider.md) / [クラウド](rust-migration/ai-cloud.md)

### `archive/` — 履歴資料

設計の経緯を残すための過去資料です。現在と異なるパス、ハードウェア、前提条件を含む
可能性があるため、セットアップ手順としては使用しないでください。表示系（キオスク・3D・
外部連携）の資料はADR 0008で削除したコードを前提にしています。削除前のコードは
`display-final`タグで参照できます。

- [初期スマートディスプレイ構想](archive/smart-display-concept.md)
- [Raspberry Pi 400 / Cog-WPE構成案](archive/rpi-cog-display-design.md)
- [Raspberry Pi 400 キオスク移行の基準値](archive/rpi400-kiosk-migration-baseline.md)
- [ネイティブ表示の企画案（実装前の概要設計）](archive/native-display-concept.md)
- [3D PHOTO JOURNEY Lite（Navara）の実装契約](archive/3d-photo-journey-lite.md)
- [3D PHOTO JOURNEY の奥行きとサイバー地形](archive/3d-depth-and-cyber-display.md)
- [Home Assistant連携](archive/home-assistant.md)
- [国土交通省の地理空間MCP](archive/geospatial-mcp.md)
- [Google連携と追加表示コンテンツ](archive/content-integrations.md)
- [表示モード拡張の実装プラン（Wave構成）](archive/display-mode-expansion-plan.md)

## 文書作成ルール

- 本文と見出しは日本語を基本とします。API名、識別子、製品名などは原表記を維持します。
- ファイル名はリンクの安定性を優先して英小文字とハイフンを使用します。
- セットアップコマンドは操作対象の近く（`deploy/`など）に置き、
  `docs/`には横断的な文書を置きます。
- 実ホスト名、プライベートIP、エンティティID、デバイス名、個人パス、センサー実測値、
  認証情報、本番環境の台帳はコミットしません。
- 日付付き進捗メモや機体固有runbookは、Git管理外の`local-notes/`へ置きます。
- 過去資料には履歴資料であることを明記し、計画上の挙動を現行仕様として説明しません。
- 新しい文書を追加したら、この索引（`docs/README.md`）の該当節にも追加します。
- 索引に載せた文書の状態（現行・参照・履歴・計画）は、実装の進行に合わせて更新します。
- 相対リンクはCIの`tools/check_markdown_links.py`で検査されます。文書を移動したら、索引と
  参照元のリンクも同じ変更で更新します。
