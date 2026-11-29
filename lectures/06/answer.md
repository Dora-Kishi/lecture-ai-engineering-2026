# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：live, with cost
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング とは'})
- 気づき・疑問：jsonに情報を追加していくにつれて、使えるツールは増加していく。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：problem.mdに従って、server.tool()(tools.get_lecture_summary)をmcp_server.pyに追加した。
- 結果： uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"とすると、get_lecture_summaryが呼ばれ、第二回の要点が5つにまとめられて表示された。
- 気づき・疑問：エージェント側で適切にツールを切り替えることができている。ツールを増やしたときにどのような挙動を示すのかも気になった。
