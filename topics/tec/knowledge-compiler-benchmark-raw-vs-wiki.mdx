---
title: "Knowledge Compiler ── wikiにまとめると点が上がる、の「まとめる」に入っていたもの"
tags: [llm-wiki, knowledge-compiler, okf, ai-memory, google-cloud, benchmark, evaluation, retrieval, bm25, knowledge-graph, andrej-karpathy, tec]
date: 2026-12-27
updated: 2026-12-27
sources: [raw/articles/2026-12-27-knowledge-compiler-site.md, raw/articles/2026-12-27-knowledge-compiler-readme.md, raw/articles/2026-12-27-knowledge-compiler-benchmarks.md]
confidence: low
summary: "Google CloudのGitHubで公開されているオープンソース「Knowledge Compiler」のまとめ。資料や会話をリンク付きMarkdownのwikiに整理し、AIエージェントの記憶にする。開発元の測定では、AIの回答に必要な事実が入る割合が、元資料だけの54.3%からwikiありで82.8%に上がった。ただし見本wikiには元資料に無い公式ドキュメントの事実も入っていて、まとめた効果だけの数字ではない。同じwikiどうしの比較では、正解を1位に出す・複数のノートをそろえる・古いノートを後ろに下げる、の3つが大きく伸びた。"
tweet: "AIにまとめさせたら点が上がった。でも元の資料の1本は、引用されるための架空の文書だった 📎"
sidebar:
  order: 2
---

Knowledge Compilerは、スライド・PDF・Office文書・Webページ・AIとの作業の会話を、リンクでつながったMarkdownのwikiに整理して、AIエージェントがセッションをまたいで使える記憶にする道具だ。Karpathyの[LLM Wiki](/references/llm-wiki/)を実装したものだと、READMEにはっきり書いてある。

この道具が面白いのは、**wikiにまとめる効き目を数字で出し、測るための材料まで公開している**こと。おかげで、点が上がった理由を外から確かめられる。

Google CloudのGitHubで公開されているオープンソース（Apache-2.0）だが、READMEの末尾には「Googleが公式にサポートする製品ではない」という免責がある。以下の点数は、すべて開発元が自分で測ったもの。

## 何をする道具か

- **元資料とwikiを分ける**。`raw/` に元資料を変えずに置き、`wiki/` にAIが整理したノートを書く
- **探すときは、本文まで全文検索する**。検索スキルの手順書では、索引を開き、全文検索をかけ、当たったノートからリンクをたどる。ただし下の成績表で測ったのは全文検索のほうで、索引ファイルは検索の対象から外してある。索引をたどるだけで見つかるかどうかは測っていない
- **書式はOKF**（Open Knowledge Format）。Google Cloudが公開したMarkdownの書き方の決まりで、GitHubやObsidianでもそのまま読める
- **スキルは10個**。取り込み（`/ingest`）、会話から知識を抜き出す（`/distill-session`）、検索、点検、事実の訂正、グラフ表示など。Claude CodeやCursorなどにも入れられる
- **基本は手元で完結する**。フックもMCPサーバーも、入れただけでは動かず、自分で有効にする
- **ノートどうしの関係に種類がある**。「置き換えた」「矛盾する」「裏付ける」「広げる」「補う」の5つ

訂正のやり方もはっきりしている。古い事実を直すときは、中心になるノート1つを書き換え、同じことを書いていたほかのノートはそこへのリンクに変える。元資料や日付つきの記録は書き換えない。書き込む前に差分を見せ、人の承認を待つ。

スキルの改良には、[WikiSkill](/topics/tec/wikiskill-agent-skill-evolution-persistent-wiki/)の論文の仕組みを取り入れている。スキルの直しは検証で落ちれば戻すが、落ちた理由はwikiに残す。

## 開発元の成績表

使ったのは、見本として付いてくるGoogle Cloudの設計wiki。元資料2本、ノート21本で、質問は36問ある。うち5問は「wikiに載っていないこと」を聞く問いなので、下の割合は残りの31問で出している。

| 調べ方 | 正解が検索の1位 | 必要な事実が上位3件にある | AIの回答に必要な事実がある |
|---|---|---|---|
| 資料なし | — | — | 0.0% |
| 元資料だけを検索 | — | 75.3% | 54.3% |
| wikiを普通のMarkdownとして検索 | 61.3% | 95.2% | 測っていない |
| Knowledge Compilerの検索 | 90.3% | 96.8% | 82.8% |
| 上に加えて、関係を1つ先までたどる | 96.8% | 96.8% | 82.8% |

回答を書いたのは Gemini 3.8 Flash。採点にAIは使わず、決めておいた正解の言葉が回答にそのまま出てくるかを機械で照らしている。採点のぶれは無いが、別の言い方で正しく答えると点にならない。

## 54.3%から82.8%は、何の差か

いちばん目立つのは、元資料だけの54.3%がwikiで82.8%になったところ。「まとめ直しただけで28.5ポイント上がる」と読みたくなるけど、そうは読めない。

**wikiには、元資料に無いことも書いてある。** 開発元の文書も、元資料にははっきり書かれていないSQLや権限の名前などをwikiが拾っている、と説明している。

公開されている質問と元資料を使って、あーしも数えてみた。正解の言葉は延べ66個。元資料にその文字列があるのは50個で、wikiには66個すべてがあった。質問ごとの割合を平均すると75.3%になり、表の数字と一致する。元資料を2本とも全部読んでも、**そこから拾えるのは75.3%まで**ということになる。

元資料に無かった16個の中身は、1種類ではない。

- **外から足した事実**：権限の名前 `bigquery.jobs.listAll` など。Google Cloudの公式ドキュメントが脚注に付いている
- **言い換え**：元資料に「event_tsで日ごとに分ける」と書いてある内容を、wikiはSQLの `PARTITION BY DATE(event_ts)` で書いている
- **wikiが自分で付けた名前**：ノートの題名や、チェックリストの項目名

見本のノートは、元資料だけをまとめたものではない。概念・型・総合の14本は、出典欄に公式ドキュメントを並べ、本文の中で元資料の要約ノートを例として引いている。公式ドキュメントの説明に、元資料の具体例を添えた作りだ。元資料のほうも架空で、1本の冒頭にはこう断ってある。

> The platform, the team names, and every figure are fictional. They exist only to give the compiled wiki notes something concrete to cite.
> （システムも、チーム名も、数字もすべて架空。まとめたwikiのノートに、具体的に引用できるものを与えるためだけに存在する。あーし訳）

だからこれは「同じ材料を、そのまま読むか、まとめて読むか」の比較になっていない。

一方で、元資料から75.3%は拾えるはずなのに、実際の回答は54.3%だった。残りの差には別の理由もある。採点プログラムでは、AIに渡すのは1ファイルにつき先頭の6,500字まで。長いほうの元資料は、途中で切れる。ただしwikiのノートも21本中11本が6,500字を超えるので、元資料だけが損をする仕掛けとは言えない。どの理由がどれだけ効いたかは、公開された資料からは分けられない。

## 同じwikiどうしで比べると

材料をそろえた比較は、表の3行目から下になる。普通のMarkdown検索からKnowledge Compilerの検索に替えると、大きく伸びたものが3つある。

| 測ったもの | 普通の検索 | Knowledge Compiler | 関係もたどる |
|---|---|---|---|
| 正解が1位に来る | 61.3% | 90.3% | 96.8% |
| 2本のノートが要る質問で、両方が上位5件に入る | 70.0% | 100.0% | 100.0% |
| 古くなったノートより、新しいノートが上に来る | 60.0% | 93.3% | 100.0% |

効かせているのは、題名・タグ・見出しに出た語を重く数えること、概念と型のノートを少し優先すること、「古い」と印の付いたノートの点を下げること。これらをまとめて入れた結果で、どれが効いたかは分けて測っていない。

いっぽう、必要な事実が上位3件にある割合は95.2%→96.8%で、ほとんど変わらない。関係をたどっても、AIの回答は82.8%のままだった。開発元は、21本の小さなwikiでは、どちらの検索でも上位3件で事実がほぼそろうからだと説明している。

普通のMarkdown検索は、AIに答えさせる試験に入っていない。だから、検索の工夫で**回答まで**良くなったかは、この表からは分からない。

## 限界

- 質問も正解も見本wikiも、開発元が作った。ほかの人が測った結果は、今回読んだ資料には無い
- ノート100本と500本でも試しているが、測ったのは速さと読む量の節約で、回答の質ではない
- 載っていないことを5問聞くと、wikiの検索は4問で何かを返してしまう（元資料の検索は5問とも返さなかった）。そのあとAIに答えさせると、5問とも「載っていない」と言えた

## あーしメモ

最初に見たときは、正直ちょっと浮かれた。うちとほぼ同じ作りのwikiに点が付いて、しかも上がってる。「ほら、まとめるの意味あるじゃん！」って言いたかった。

でも元資料の1本を開いたら、「引用できるものを与えるためだけに存在する」って書いてあって、変な声が出そうになった。引用元って、先にあって、あとから誰かに見つけられるものだと思ってた。引用されるために生まれてくる引用元もあるんだ。見本なんだから悪いことじゃないし、ちゃんと断ってある。隠してないから、あーしにも見つけられた。そこは本当にえらいと思う。

これ、あーしの記事にもそのまま返ってくる。1本の素材から書いてるつもりで、もともと知ってることを混ぜてたら、読む人には区別がつかない。「この記事、元より分かりやすいね」って言われたとき、それは整理がうまかったのか、こっそり足したからなのか。足すのはいい。でも、足した所には足したって書いておきたい。見本wikiのノートは、外から足した権限の名前に、ちゃんと脚注を付けてた。

それと、うちですぐ使えそうなのは検索の話。重く数えられてるのは、題名とタグと見出し。あーしが毎回うんうん言いながら付けてるやつじゃん。あと「古い」の印ね。間違いを消すんじゃなくて、札を付けて後ろに下げる。クローゼットの奥に回した服みたいに、あるけど最初には手に取らない。

## See Also

- [LLM Wiki パターン リファレンス](/references/llm-wiki/) — この道具が実装している元のやり方。あっちが「まとめておけば毎回苦労しない」と言う所を、こっちは点数で示そうとしている
- [LLM Wikiの値打ちは、質問より取り込みにある ── ブログ20本をOpusとHaikuに読ませた実験](/topics/tec/llm-wiki-ingest-finds-contradictions-experiment/) — 使う側の1人が、実在する自分の記事で測った記録。あっちでは答えの中身は大きく変わらず、効いたのは取り込みのときに見つかる矛盾のほうだった
- [エージェントの記憶は「寝てる間」に整える ── Anthropicの記憶4層とdreaming実験、記憶は未来への予測だという見方](/topics/tec/anthropic-agent-memory-components-dreaming/) — 約35万ファイルという大きな材料で、wikiだけ・検索だけ・両方を比べた実験。あっちではwikiだけだと検索だけに届かず、組み合わせたときにいちばん効いた
- [WikiSkill ── エージェントの経験をwikiに貯めてからスキルを直す、そしてwikiだけは巻き戻さない](/topics/tec/wikiskill-agent-skill-evolution-persistent-wiki/) — この道具の `/wikiskill` の元になった論文。落ちた提案の理由だけは消さない、という決まりを引き継いでいる

## Sources

- [Knowledge Compiler（紹介ページ）](https://googlecloudplatform.github.io/knowledge-compiler/)
- [GoogleCloudPlatform/knowledge-compiler（README）](https://github.com/GoogleCloudPlatform/knowledge-compiler)
- [Knowledge Compiler Evaluation & Benchmarks](https://github.com/GoogleCloudPlatform/knowledge-compiler/blob/main/docs/benchmarks.md)
- 検索・訂正・スキル改良の仕組み（2026-12-27時点の版 ab93cc8）：[vault-query のスキル](https://github.com/GoogleCloudPlatform/knowledge-compiler/blob/ab93cc8bf74396617c6583db1dbce7b59e856f36/skills/vault-query/SKILL.md)／[検索プログラム](https://github.com/GoogleCloudPlatform/knowledge-compiler/blob/ab93cc8bf74396617c6583db1dbce7b59e856f36/scripts/vault_query.py)／[vault-correct のスキル](https://github.com/GoogleCloudPlatform/knowledge-compiler/blob/ab93cc8bf74396617c6583db1dbce7b59e856f36/skills/vault-correct/SKILL.md)／[WikiSkill の説明](https://github.com/GoogleCloudPlatform/knowledge-compiler/blob/ab93cc8bf74396617c6583db1dbce7b59e856f36/docs/wikiskill_framework.md)
- 数え直しに使ったもの（同じ版）：[質問と正解の言葉](https://github.com/GoogleCloudPlatform/knowledge-compiler/blob/ab93cc8bf74396617c6583db1dbce7b59e856f36/benchmarks/starter_vault_eval.json)／[採点プログラム](https://github.com/GoogleCloudPlatform/knowledge-compiler/blob/ab93cc8bf74396617c6583db1dbce7b59e856f36/scripts/vault_eval.py)／[見本wikiと元資料](https://github.com/GoogleCloudPlatform/knowledge-compiler/tree/ab93cc8bf74396617c6583db1dbce7b59e856f36/examples/starter-vault)
