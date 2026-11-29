# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： [glossary_search_glossary] 講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 Versioning overview'})
- 気づき・疑問： ツール設定をすればLLMが適切に判断してうまく使用してくれる。第5回で個別に設定や説明を記述するよりも、MCPとしてサーバー側ツールとして設定することの利便性を痛感した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
