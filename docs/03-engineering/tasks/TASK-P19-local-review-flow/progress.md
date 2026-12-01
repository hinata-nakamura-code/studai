# TASK-P19 — 運用ルールを変える：やり取りとレビューはローカル、GitHub への書き込みは Claude Code だけ

| 項目 | 内容 |
|------|------|
| タスクID | TASK-P19 |
| 担当 | PM（claude.ai） |
| フェーズ | MVP準備 |
| ブランチ | docs/TASK-P19-local-review-flow |
| ステータス | ✅ 完了（develop にマージ済み） |

---

## 完了報告（タスクを終えたとき・止まったときに書く）

> PM はまずこの欄を読む。埋めるまで完了にしない。

| 項目 | 内容 |
|------|------|
| 状態 | ✅ 完了（develop にマージ済み） |
| やったこと | `docs/rules.md` の 1.（役割）・5-1・5-2・5-4・6.・7.・8.・10. を、やり取りとレビューをローカル（PC の Studai フォルダ）で行い、GitHub への push・PR・マージは Claude Code だけが行う流れに直した。レビュー用の差分とパッチの置き場所（`docs/private/reviews/`）を 7. に足した。レビュー（1回目）を受けて、claude.ai の役割の変更はパッチにして置くこと、レビューの前に develop を最新にすること、フォルダにつなげないときの手順、progress.md を完了にするのは push のときの Claude Code であることを足した。`CLAUDE.md` の「1タスクの進め方」の 7〜9、`docs/templates/progress.md`（PR の欄を削除）、`docs/04-quality/reviews/README.md` を同じ内容に合わせた。`docs/ai-usage.md` に項目を足した |
| 証跡 | この progress.md、レビュー記録：`docs/04-quality/reviews/TASK-P19-review.md`（レビューが作る） |
| 判断したこと | 作者の判断：claude.ai の役割は GitHub に書き込まず、Studai フォルダにファイルを置く。レビューはローカルで済ませ、OK が出たタスクだけ Claude Code が push・マージする。設計の資料は今までどおり Notion が正本。PM の判断：保護しているブランチは外さず、PR はマージの手続きとして残す。`.claude/agents/reviewer.md` は「PR を作る前に使う」の記述が新しい流れでも意味が通るので直さない |
| 確認方法と結果 | `git diff --stat develop` が rules.md・CLAUDE.md・templates/progress.md・reviews/README.md・ai-usage.md・この progress.md だけ。rules.md と CLAUDE.md の手順の番号と内容が食い違わないことを目で確認 |
| 説明のポイント | ① AI のチャットごとに書き込みの可否がばらつき、作業が止まったため、書き込む役割を1つに絞った ② レビュー（中身の確認）と GitHub への反映（手続き）を分けた ③ 公開リポジトリに設計の記録を残す点は変えていない |
| 残課題・次にやることの提案 | マージ後に PM が claude.ai の写し・Notion の図解版・トップの要約を直す。プロジェクト指示の差し替え文は出し済み |

---

## 完了条件と対応状況

| 完了条件 | 状態 |
|----------|------|
| rules.md・CLAUDE.md・ひな形が新しい流れで食い違わない | ✅ |
| レビューの OK のあと、Claude Code が push・マージする | ✅ |

## 作業ログ

- 2026-12-01：レビュー（1回目）の中3件・低1件を反映。P08（PR #10）のブランチの上に作り直した（P08 を先にマージする前提。ai-usage.md は P19 を P08 の上に置いた）
- 2026-12-01：GitHub への書き込みが claude.ai のチャットごとに止められ、作業が進まなくなったため、作者がルール変更を決定（案 B：やり取りとレビューはローカル、GitHub へはレビュー後に Claude Code が入れる）。PM が下書きを作成
