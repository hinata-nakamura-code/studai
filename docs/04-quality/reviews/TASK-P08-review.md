# TASK-P08 レビュー記録

## 1回目（claude.ai【レビュー】・2026-12-01・PR #10）

対象：docs/TASK-P08-db-access → develop（f9edda0 まで）。判定：マージしてOK（低 3件・参考 1件。どれもマージを止める内容ではなく、E01・P06・P13 で受ける）。PM が作った PR のため、reviewer サブエージェントの確認はない。

| 重要度 | ファイル:行 | 指摘 | 判断 | 反映 |
|---|---|---|---|---|
| 低 | docs/learning/db-access.md:51 | 「本番は Data API のドライバーに差し替える（関数は1つ書けば済む）」は言い過ぎ。node-postgres 用と Data API 用では db の型が別（NodePgDatabase と AwsDataApiPgDatabase）で、Data API は値を型ヒントつきで送るため、uuid・日時・jsonb・numeric の扱いや、生の SQL（db.execute）の戻り値に差が出ることがある | E01 の確認項目に「型の変換（uuid・日時・jsonb・numeric）」「トランザクション」「生の SQL の戻り値」を足す。結果を見てから学習メモのこの一文を直す | PM（E01 の依頼文と学習メモ） |
| 低 | docs/01-product/plan.md:31, 33（E01・P06） | CLAUDE.md と progress.md は「Data API 経由の動作とマイグレーションは E01 で確かめ、ADR は P06 で作る」としているが、plan.md の E01・P06 の説明には入っていない（Notion の E01・P06 のページには申し送りがある） | 次に plan.md を直すときに、E01 に「Drizzle の Data API ドライバーと drizzle-kit のマイグレーション」、P06 に「DB アクセスの方法」を足す | PM |
| 低 | docs/ai-usage.md:24、docs/03-engineering/tasks/TASK-P08-db-access/progress.md:42 | 「Data API に公式に対応しているのは Drizzle だけ」は、比べた3つ（SQL を直接書く・Drizzle・Prisma）の中での話。公開する資料なので範囲を書いたほうが正確。Prisma が Data API に公式に対応していないことは Prisma の公式ドキュメントと合っている | 「比べた3つのうち」を足す。急がない。学習メモの「作者のまとめ」は作者の言葉なので直さない | PM |
| 参考 | — | ローカルは直接接続、本番は Data API なので、Data API でだけ起きる不具合はローカルのテストでは見つからない | TASK-P13（テストの方針）で、Data API 経由の確認をどこで回すか（開発用の Aurora か、ローカルで動く代わりのもの）を決める | PM（P13 への申し送り） |

- 確認できたこと：差分は CLAUDE.md・plan.md・progress.md・ai-usage.md・learning/README.md・learning/db-access.md だけ。決定の内容（Drizzle ORM、ローカルは node-postgres、本番は Data API のドライバー、マイグレーションは drizzle-kit、ADR は P06、動作の確認は E01）は CLAUDE.md・学習メモ・progress.md・ai-usage.md で食い違わない。plan.md は表・図・「今始められるもの」から P08 が外れ、P11 の依存が P07 だけになって表と図が一致している。CLAUDE.md の未決事項から P08 が消え、技術構成に1行入った。理解してから進める手順（解説・質問・3行まとめ・判断・学習メモ）は、Notion のタスクのページと学習メモで追える
- 同意した判断：ADR は P06 でまとめて作る（P06 は E01 の後なので、動作を確かめてから書ける）。requirements.md の 7章と carry-over.md の F9 は、承認・確定した時点の記録として直さない（TASK-P18 と同じ扱い）
- 公開してはいけない内容（個人的な事情、勤務先、ローカルのパス、Notion の ID、メールアドレス、秘密情報の値）はない
- テスト・lint：アプリのコードがまだないため対象外
- PR の外で PM に渡すこと：claude.ai のプロジェクト指示の「技術構成」と「未決事項」に、まだ P08 が未決として残っている。CLAUDE.md と同じ内容にする差し替え文を出す
- マージ：このチャットからはリポジトリに書き込めないため、レビューの「マージしてOK」を受けて、作者の指示で Claude Code がこの記録をコミットし、progress.md を完了にして PR #10 をマージする
