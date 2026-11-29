# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary（宿題で1行足したあとに実行したため、glossary_get_lecture_summary も表示された）
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})（続けて glossary_search_glossary({'query': 'MCP'}) も呼ばれた）
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})（1回目の結果が的外れだったため、'Using versioning in S3 buckets' で2回目の検索が行われた）

- 気づき・疑問：
  - 設定ファイルに fetch と aws を足す前に同じ質問をしたところ、URL の要約は「取得するツールがない」と断られた。一方、S3 の質問はツールを呼ばず（[tool call] なし）、モデル自身の知識で答えていた。それらしい回答でも、ツールを通していなければ出典を確かめられないと分かった。
  - glossary と fetch はコマンドで起動し、aws は URL で接続していた。aws では質問の内容が外部（AWS）に送られる。
  - fetch_fetch の説明文には、サーバーの作者が書いた「以前はインターネットに接続できなかったが、このツールで接続できるようになった」という趣旨の英文が入っており、それがそのままモデルに渡っていた。ツールの説明文はモデルへの指示としても働くので、出所の分からないサーバーを足すとモデルの振る舞いを変えられてしまう。導入前に信頼できるサーバーか確認すべき理由が実感できた。
  - サーバーを足すと、入力トークンが約900（STEP 2）から約1万（STEP 3・4）に増えた。ツールの説明文と取得した本文がすべて入力になるので、ツールを足しすぎるとコストが増え、ツールの選択も迷いやすくなりそうだと思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

-- やったこと：
  - `app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行書き足し、`get_lecture_summary` をツールとして公開した。
  - エージェント側（`app/mcp_servers.json`、`app/mcp_agent.py`）は変えていない。
- 結果：
  - `uv run python -m app.mcp_agent --list-tools`：「モデルに見えているツール: 2 個」になり、`glossary_search_glossary` に加えて `glossary_get_lecture_summary`（引数 `lecture`: integer）が一覧に増えた。
  - `uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"` の [tool call]：`glossary_get_lecture_summary({'lecture': 2})`
  - モデルは「第2回」を整数の 2 として渡し、ツールが返した要点をもとに、第2回「ファインチューニングとLoRA」の内容（事前学習とファインチューニングの違い、SFT、PEFT と LoRA、Colab での演習）を答えた。モデルの応答は2回（ツールを呼ぶ → 結果をもとに回答）だった。
  - `uv run pytest -q`：すべて通った。
- 気づき・疑問：
  - エージェントは起動するたびにサーバーへツール一覧を問い合わせるので、サーバー側に1行足すだけで、エージェント側を変えずに新しいツールが使えるようになった。ツールを足す作業とエージェント本体を分けられるのが MCP の利点だと感じた。
  - ツール名には、設定ファイル（`mcp_servers.json`）のキー `glossary` が接頭辞として付いていた。複数のサーバーを接続したときに、ツール名がぶつからないようにするためだと思う。
  - 関数の docstring と型ヒントが、そのままツールの説明と引数の定義になっていた。「第2回」という文章から整数の 2 が正しく渡されたのも、型ヒント（integer）と説明文（1始まりの整数）のおかげだと思う。docstring の書き方で、ツールが正しく呼ばれるかどうかが変わりそうだと思った。