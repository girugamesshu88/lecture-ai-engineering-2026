# 第6回 解答

## 演習

- STEP 1 のツールの名前：
  - 通常のエージェント：search_materials
  - MCP経由：glossary_search_glossary
- STEP 2 の [tool call]：
  - glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  - fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning S3 developer guide', 'topics': ['general']})
- 気づき・疑問：
  - 設定ファイルにサーバーを追加すると、エージェントが使えるツールが増えた。
  - commandはCodespaces内でサーバーを起動し、urlは外部で動いているサーバーへ接続する設定だと分かった。
  - traceを見ると、AIがどのツールにどんな引数を渡したか確認できた。
  - 最初の質問では503エラーが出たが、再実行すると回答を取得できた。

## 宿題

- 取り組んだレベル：基礎
- やったこと：
  - app/mcp_server.pyに次の1行を追加し、既存の講義要約関数をMCPツールとして公開した。

    ```python
    server.tool()(tools.get_lecture_summary)
    ```

  - ツール追加のための変更はサーバー側で行い、エージェント本体のコードは変更しなかった。
- 結果：
  - ツール一覧にglossary_get_lecture_summaryが増え、演習後の7個