# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
app/mcp_server.py の TODO の下に server.tool()(tools.get_lecture_summary) を1行書き足し、get_lecture_summary をツールとして公開した。
エージェント側（app/mcp_servers.json、app/mcp_agent.py）は変えていない。git status で、変更されたファイルが app/mcp_server.py だけであることを確認した。
- 結果：
uv run python -m app.mcp_agent --list-tools：表示が「モデルに見えているツール: 2 個」になり、glossary_search_glossary に加えて glossary_get_lecture_summary（引数 lecture: integer）が一覧に増えた。
uv run python -m app.mcp_agent --trace "第2回では何を学びますか？" の [tool call]：【表示された行をそのまま貼る】
回答は第2回「ファインチューニングとLoRA」の要点（事前学習とファインチューニングの違い、LoRA の考え方など）に沿った内容になった。
uv run pytest -q：21 passed で、テストはすべて通った。
- 気づき・疑問：
エージェントは起動するたびにサーバーへツール一覧を問い合わせるので、サーバー側に1行足すだけで、エージェント側を変えずに新しいツールが使えるようになった。ツールを足す作業とエージェント本体を分けられるのが MCP の利点だと感じた。
ツール名には、設定ファイル（mcp_servers.json）のキー glossary が接頭辞として付いていた。複数のサーバーを接続したときに、ツール名がぶつからないようにするためだと思う。
関数の docstring と型ヒントがそのままツールの説明と引数の定義になっていた。モデルは説明文を手がかりにツールを選ぶので、docstring の書き方で、正しく呼ばれるかどうかが変わりそうだと思った。
