# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：簡単に外部のMCPサーバーを利用できることで、サーバーが信頼できるかどうかが大切であることに気づきました。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyに、server.tool()(tools.get_lecture_summary)を書き足しました
- 結果：一覧にglossary_get_lecture_summary が増えました
- 気づき・疑問：MCPサーバーを利用することで、エージェントのプログラムを変更せずに、ツールを追加することができ、便利であることに気づきました。
