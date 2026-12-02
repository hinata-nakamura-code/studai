# TASK-P14 — 複数の Claude Code を同時に動かす機能（Agent Teams）を使うか決める

| 項目 | 内容 |
|------|------|
| タスクID | TASK-P14 |
| 担当 | PM（claude.ai） |
| フェーズ | MVP準備 |
| ブランチ | docs/TASK-P14-parallel-agents |
| ステータス | ✅ 完了（develop にマージ済み） |

---

## 完了報告（タスクを終えたとき・止まったときに書く）

> PM はまずこの欄を読む。埋めるまで完了にしない。

| 項目 | 内容 |
|------|------|
| 状態 | ✅ 完了（develop にマージ済み） |
| やったこと | `docs/rules.md` の 5-1 に「Claude Code が同時に進めるのは1タスクだけにする（1タスク＝1ブランチ）。Agent Teams は MVP では使わない。サブエージェントは使ってよい」を足した。`docs/01-product/plan.md` の「1. 全体の段階」の段階4の行、「2. 段階2・3のタスクと依存関係」の表と図、「3. 段階4：MVP 開発」の説明から P14 を外した。`.claude/settings.json` に `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` を `0` にする設定を足し、オフに固定した。`docs/01-product/carry-over.md` の J6 のメモに決定を書いた。学習メモ `docs/learning/parallel-agents.md` を追加し、`docs/learning/README.md` の一覧に足した。`docs/ai-usage.md` に TASK-P14 の項目を足した |
| 証跡 | 学習メモ：`docs/learning/parallel-agents.md`／レビュー記録：`docs/04-quality/reviews/TASK-P14-review.md` |
| 判断したこと | 作者の判断：MVP では Agent Teams を使わず、1タスクずつ進める。reviewer などのサブエージェントは使う。公開後に見直す。理解のタスクは、技術より進め方の判断に近いため「不要」にした（学習メモのまとめは PM が書いた） |
| 確認方法と結果 | `git apply --check` が通ること。`.claude/settings.json` が JSON として読めること。差分が上のファイルとこの progress.md だけで、rules.md・plan.md・carry-over.md・学習メモの内容が食い違わないことを目で確認。アプリのコードがまだないため、テスト・lint は対象外 |
| 説明のポイント | ① 新しい機能でも、理解してから取り込む進め方と合わないものは使わない ② レビューは実装と別の文脈で行うため、サブエージェントは残す ③ 実験的な機能なので、公開後に改めて見直す |
| 残課題・次にやることの提案 | 公開後に、複数の観点で同時にレビューする用途などから見直す。claude.ai 側の rules.md の写し、Notion の図解版（トップページの要約を含む）、プロジェクト指示の未決事項は、マージ後に PM が直す |

---

## 完了条件と対応状況

| 完了条件 | 状態 |
|----------|------|
| Agent Teams を使うか、作者が決めた | ✅ |
| 運用ルールと計画に決定を反映した | ✅ |
| settings.json で Agent Teams をオフに固定した | ✅ |
| 学習メモを `docs/learning/` に置いた | ✅ |

## 判断したこと

| 判断 | 理由 | ADR |
|------|------|-----|
| MVP では Agent Teams を使わない | 同時に作るとコードが一度に増え、説明できてから取り込む進め方と合わない。実験的な機能で制約があり、トークンの消費も増える | 不要（進め方のルールのため rules.md に書く） |

## 作業ログ

- 2026-12-02：解説（Agent Teams とサブエージェントの違い、費用と制約、J5・J6 との関係）→ 作者が A（MVP では使わない）に決定 → 理解のタスクは作者の判断で不要に → 関係するファイルを直してパッチを作成
- 2026-12-02：レビュー1回目の指摘（中1件・低3件）を反映。rules.md 5-1 の文を「同時に進めるのは1タスクだけ」に直し、やったことを plan.md の見出しの名前で書き直し、settings.json でオフに固定し、残課題に Notion の図解版を足した

## 残課題・次への引き継ぎ

- 公開後に見直す
- マージ後に PM が、claude.ai 側の rules.md の写し、Notion の図解版、プロジェクト指示の未決事項を直す
