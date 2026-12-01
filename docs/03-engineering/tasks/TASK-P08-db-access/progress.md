# TASK-P08 — DB アクセスの方法を決める（ORM か SQL を直接書くか）

| 項目 | 内容 |
|------|------|
| タスクID | TASK-P08 |
| 担当 | PM（claude.ai） |
| フェーズ | MVP準備 |
| ブランチ | docs/TASK-P08-db-access |
| PR | https://github.com/hinata-nakamura-code/studai/pull/10 |
| ステータス | ✅ 完了（PR #10 で develop にマージ済み） |

---

## 完了報告（タスクを終えたとき・止まったときに書く）

> PM はまずこの欄を読む。埋めるまで完了にしない。

| 項目 | 内容 |
|------|------|
| 状態 | ✅ 完了（PR #10 で develop にマージ済み） |
| やったこと | 学習メモ `docs/learning/db-access.md` を追加し、`docs/learning/README.md` の一覧に足した。`CLAUDE.md` の技術構成に Drizzle ORM の1行を足し、未決事項から P08 を消した。`docs/01-product/plan.md` の段階2の表・図・「今始められるもの」から P08 を外し、P11 の依存から P08 を外した。`docs/ai-usage.md` に TASK-P08 の項目を足した |
| 証跡 | 学習メモ：`docs/learning/db-access.md`／PR：https://github.com/hinata-nakamura-code/studai/pull/10 ／レビュー記録：`docs/04-quality/reviews/TASK-P08-review.md`（レビューが作る） |
| 判断したこと | 作者の判断：DB アクセスに Drizzle ORM を使う（ローカルは node-postgres、本番は Data API のドライバー、マイグレーションは drizzle-kit）。ADR は TASK-P06 でまとめて作るため、この PR では作らない |
| 確認方法と結果 | `git diff --stat develop` が上のファイルとこの progress.md だけ。CLAUDE.md・plan.md・学習メモの内容（Drizzle、ADR は P06、確認は E01）が食い違わないことを目で確認。アプリのコードがまだないため、テスト・lint は対象外 |
| 説明のポイント | ① ローカル（直接接続）と本番（Data API）の両方に公式に対応しているかを決め手にした ② ORM でも SQL に近い書き方を選び、生成された SQL を確認することで SQL の学びを残す ③ 採用は決めたが、Data API 経由の動作はスパイク（E01）で確かめてから ADR にする |
| 残課題・次にやることの提案 | E01 で Drizzle の Data API ドライバーとマイグレーションを確かめる。P06 の ADR に DB アクセスの方法を入れる |

---

## 完了条件と対応状況

| 完了条件 | 状態 |
|----------|------|
| 作者が理解済みになり、DB アクセスの方法を決めた | ✅ |
| 学習メモを `docs/learning/` に置いた | ✅ |
| CLAUDE.md・plan.md・ai-usage.md を決定に合わせた | ✅ |

## 判断したこと

| 判断 | 理由 | ADR |
|------|------|-----|
| Drizzle ORM を使う | 本番の Data API に公式に対応しているのが Drizzle だけ。型安全で、SQL に近い書き方なので SQL の学びも残る | TASK-P06 で作る |

## 作業ログ

- 2026-12-01：解説（SQL を直接書く・Drizzle・Prisma の比較、マイグレーション）→ 作者の3行まとめを確認して理解済み → Drizzle ORM に決定。学習メモと関係するファイルを直して PR を作成

## 残課題・次への引き継ぎ

- E01：Amplify の SSR から Drizzle の Data API ドライバーで読み書きできるか、drizzle-kit のマイグレーションを Data API 経由で当てられるか、再開待ちを再試行で包めるか
- P11：テーブル定義は Drizzle のスキーマ（TypeScript）で書く前提で進める
