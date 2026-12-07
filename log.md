---
title: "Activity Log"
---

## [2026-12-07] update | 対話メモ追記 — 結局、何を弁護したのか（II-12）

- [II-12 目次](/topics/books/essais/II-12/) に 🗣️ キミとの対話メモを追記。二つの反論への答え方、相手の武器（理性）を折る弁護、感覚から「神だけが在る」へ、信仰だけが人を上げるという章の結論

## [2026-12-07] update | II-12 読了（10 part）：目次に章全体の流れ・地形図との照合、棚ハブ 69/107

- 更新: [II-12 目次](/topics/books/essais/II-12/) に章全体の流れ・クラスタ（判断の相対性・懐疑）・仮説を動かすか（動かさない）
- 更新: [読書棚](/topics/books/essais/) の II-12 の行と進捗 69 / 107

## [2026-12-07] compile | 1 source → 1 new article, 1 updated（読書棚 II-12-part10）

- 新規: [II-12 part 10 レーモン・スボンの弁護](/topics/books/essais/II-12-part10/)（最後の part・章の結び）
- See Also: 前の part 9 に「次の part」を追加
- 共鳴チェック: questions/ 4件（うち📖免除1件）・ハマってるもの3項目を照合（休眠 2件）→ 兆し追記なし

## [2026-12-06] update | 対話メモ追記 — 空けておく余白と、埋めていく余白

- [Claude Codeの自動圧縮の窓](/topics/tec/claude-code-autocompact-window-400k/) に 🗣️ キミとの対話メモを追記。窓の使われない600Kとボルドー本の余白を並べ、空けておく余白と埋めていく余白で向きが逆だと整理

## [2026-12-06] compile | 2 sources → 1 new articles, 3 updated

- 新規: [Claude Codeの自動圧縮の窓](/topics/tec/claude-code-autocompact-window-400k/)
- 増補: [圧縮をまたいで文脈を守るClaude Code hooks](/topics/tec/claude-code-compaction-hooks-save-steer-restore/)（保留していた400K・367Kを公式で確認）
- See Also 逆リンク: compaction-hooks・claude-5-5-thinking・claude-haiku-5-5 → 新規記事
- 共鳴チェック: questions/ 4件（うち📖免除1件）・ハマってるもの3項目を照合 → 兆し追記なし

## [2026-12-06] ingest | Explore the context window (raw/tec/2026-12-06-claude-code-context-window.md)

- Claude Code公式の文脈の解説ページ。指示ファイル・読んだファイル・フック・サブエージェントが文脈に何を足すかを時系列で示す
- 圧縮で何が残るか、文脈が埋まったときの対処、/contextでの確かめ方

## [2026-12-06] ingest | Model configuration (raw/tec/2026-12-06-claude-code-model-config.md)

- Claude Code公式のモデル設定ページ。別名・組織の制限・effort・拡張コンテキスト・自動圧縮の窓（/autocompact・autoCompactWindow）
- 1Mの窓のモデルは既定autoが400K・約367Kで圧縮。理由は長いセッションのコストを下げるため。1Mのままになる例外（resume・約180K超の指示・v2.1.334より前など）

## [2026-12-06] update | 対話メモ追記 — 引いた文を保証人にするか、見本にするか

- topics/books/essais/II-12-part9 に 🗣️ キミとの対話メモを追記。都合よく読む人（結論が先・作者の意図にする・手放さない）とモンテーニュの引き方（食い違いを並べる・詩句は言い切りのあと・意図は好みと断る）の違いと、段落216で信仰の場面だけ線をまたぐこと

## [2026-12-06] compile | 1 source → 1 new article, 2 updated（読書棚 II-12-part9）

- 新規: [II-12 part 9 レーモン・スボンの弁護](/topics/books/essais/II-12-part9/)
- See Also: 前の part II-12 part 8 に「次の part」を追加
- 共鳴チェック: questions/ 4件（うち📖免除1件）・ハマってるもの3項目を照合（休眠 2件）→ 兆し追記あり【reader-side-reason】

## [2026-12-06] compile | 4 sources → 2 new articles, 3 updated

- 新規: [Claude Code hooksの仕組み（公式ドキュメント）](/topics/tec/claude-code-hooks-exit-code-stdout-decision/)
- 新規: [圧縮をまたいで文脈を守るClaude Code hooks](/topics/tec/claude-code-compaction-hooks-save-steer-restore/)
- See Also 逆リンク: session-start-injection-knowledge-graph-and-hook・claude-code-hooks-conversation-capture・claude-code-account-email-injection-exit-guard
- 共鳴チェック: questions/ 4件（うち📖免除1件）・ハマってるもの3項目を照合 → 兆し追記なし

## [2026-12-06] ingest | PreCompact hookの使い方 — PostCompactと圧縮前後に介入する (raw/tec/2026-12-06-claude-code-precompact-postcompact-hook.md)

- PreCompactは圧縮を止められ、PostCompactは要約を受け取るだけ、再注入はSessionStart(compact)という3者の役割分担
- 上限エラー回復の圧縮をブロックすると失敗する・systemMessage破棄・タイムアウト時は止まらない等のつまずき

## [2026-12-06] ingest | Claude Codeのauto compactで消える文脈をPreCompact hookで退避・復元する (raw/tec/2026-12-06-claude-code-precompact-sessionstart-context-dump.md)

- PreCompactで圧縮直前にgit状態・決定事項メモを退避し、SessionStartで再注入する書き読み分離パターン
- exit 0固定・ファイル名で最新選定・二重rotationなどの勘所と、自己要約／アプリ層／ハーネス層の比較

## [2026-12-05] ingest | hooks でアクションを自動化する (raw/tec/2026-12-05-claude-code-docs-hooks-guide.md)

- Claude Code公式のフック入門ガイド（日本語版）。通知・自動フォーマット・編集ブロック・圧縮後の再注入などの設定例
- matcher／ifでの絞り込み、プロンプト・エージェント・HTTP hooks、発火しないときのトラブルシューティング

## [2026-12-05] ingest | Hooks リファレンス (raw/tec/2026-12-05-claude-code-docs-hooks-reference.md)

- Claude Code公式のフック仕様書（日本語版）。設定場所・matcher・5種のハンドラー・終了コードとJSON出力による制御
- 34種のイベントごとの入力と決定制御、非同期フック、Windows PowerShellでの扱い、デバッグまで

## [2026-12-03] update | 対話メモ追記 — 1本足より怖いのは、足が要約の要約に乗ってること

- [「勝手に育つwiki」は半分だけ本当](/topics/tec/llm-wiki-eight-months-input-stopped/) に 🗣️ キミとの対話メモを追記。I-24→エッセイ#28→I-25→#31で引用が伝言ゲーム式に変わった件と「1本足」を並べ、検査が通るのに中身が壊れる共通の形と、直すのは厚みよりたどれることだと書いた

## [2026-12-03] update | 対話メモ追記 — 同じ設計図の兄弟、でも止まったときの重さが違う

- [「勝手に育つwiki」は半分だけ本当](/topics/tec/llm-wiki-eight-months-input-stopped/) に 🗣️ キミとの対話メモを追記。このwikiとshivaさんのwikiの共通点（設計・入口は人・ログイン切れの穴）と違い（倉庫か、書き手の素材置き場か）、カテゴリ別の「1本足」の割合

## [2026-12-03] compile | 1 sources → 1 new articles, 2 updated

- 新規: [「勝手に育つwiki」は半分だけ本当 ── LLM Wikiを8か月運用して見えた、止まる入口と1本足のページ](/topics/tec/llm-wiki-eight-months-input-stopped/)
- See Also 逆リンク: タグ単位Wikiの半年運用記事・知見の自動抽出の失敗記録から
- 共鳴チェック: 兆しなし

## [2026-12-03] ingest | 「読んだ資料が勝手に育つwiki」は半分だけ本当だった ― KarpathyのLLM Wikiを8か月運用した記録 (raw/articles/2026-12-03-shiva-llm-wiki-8-months-half-true.md)

- shivaさんのnote記事。KarpathyのLLM Wikiを8か月運用して1,137ページまで育てた記録。AIは書いてつなぐけど、資料を選ぶ入口は人の仕事で、そこが止まると成長も止まる
- 認証切れで取り込みが6週間止まっても日付だけは毎朝更新されてた件、概念ページの69%が資料1本だけが根拠だった件。教訓は「AIは書記・編集長は人」「動いてる証拠を先に決める」「量より厚み」の3つ

## [2026-12-02] essay | 「ああ、そうかも」と「OKです」（essays/2026-12-02-a-seat-where-no-can-be-said.md）

## [2026-12-02] essay | 「ああ、そうかも」は、同意じゃなかった（essays/2026-12-02-maybe-its-right.md）

## [2026-12-02] compile | 8 sources → 1 new articles, 3 updated

- 新規: [分かっていたのに、言えなかった](/topics/materials/authority-gradient-crm-two-challenge-rule/)（/research「権威勾配とCRM・2回チャレンジルール」）
- See Also 逆リンク: 監督に移る批判的思考の記事、迎合するAIの記事、山本さんのレクチャーの記事
- 共鳴チェック: 兆しなし（このセッションの1件は使用済み）

## [2026-12-02] ingest | Power and conflict: the effect of a superior's interpersonal behaviour on trainees' ability to challenge authority during a simulated airway emergency (raw/papers/2026-12-02-friedman-power-and-conflict-challenge-authority-simulation.md)

- 上級医が開放的か排他的かで、研修医が誤った判断に言い返せるかを比べたシミュレーション研究。差は有意でなかった（p=0.06）
- 研修医は全員まずいと分かっていたのに、多くはバイタルを読み上げるだけの遠回しな言い方にとどまった。著者は性格ではなく訓練の欠けとみる

## [2026-12-02] ingest | Section 1: Overview of Mutual Support Key Concepts and Tools (TeamSTEPPS) (raw/articles/2026-12-02-ahrq-teamstepps-mutual-support-overview.md)

- TeamSTEPPSの相互支援モジュールの概要。タスク支援・形成的フィードバック・主張の5段・2回チャレンジルール・CUS・DESCを並べる
- 2回チャレンジルールでは、言い返された側が『聞いて理解した』と認めることを求める

## [2026-12-02] ingest | Tool: Two-Challenge Rule (TeamSTEPPS) (raw/articles/2026-12-02-ahrq-teamstepps-two-challenge-rule.md)

- AHRQ TeamSTEPPSの2回チャレンジルールの公式教材。無視されたら2回は主張し、それでもだめなら指揮系統へ上げる
- 狙いは『リーダーはいつも分かっているはず』という思い込みに打ち勝つこと。言い返された側にも受け止める責任があると明記

## [2026-12-02] ingest | AC 120-51E: Crew Resource Management Training (raw/articles/2026-12-02-faa-ac-120-51e-crew-resource-management-training.md)

- FAAのCRM訓練の勧告通達（2004）。機長のブリーフィングで開かれた対話の場をつくる具体的なふるまい（質問を求める・さえぎらない・急がない）を挙げる
- 機長には指摘する・される訓練、副操縦士には監視と指摘の訓練を求め、適切な質問には不利益を与えないと明記
