# Mac からの写真の直接登録 タスク

- PRD: [prd.md](prd.md) / 設計: [design.md](design.md)

## PR ①「Drive を止められるようにする」

- ブランチ: t3/workspace-ai-drive-access-audit
- 受け持つ受け入れ条件は AC8 だけ。ほかの AC は PR ② と Mac のアプリで満たす。

| ID | 内容 | AC | 依存 | 種類 | 状態 | 開始 SHA | コミット | メモ |
|---|---|---|---|---|---|---|---|---|
| T1 | 推定の取り消しで `display` を残す | AC8（表示用の画像が残る） | - | quick | 完了 | b3f4d8f | 24293f2..e5cef9d | レビュー（Opus 5.6）指摘なし。取り消したローカルの写真は、管理画面の AI 検索・品質解析の対象に残る（Drive の写真と同じ扱い） |
| T2 | `GEOFRAME_DRIVE_SYNC`（定期・保留の解除・CLI・dry-run を止める）と運用タブの表示 | AC8 | T1 | full | 実装中 | e5cef9d | | |

PR ②「直接登録」のタスクは、Mac との通信の方式を決めてから分ける。
