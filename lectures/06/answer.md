# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})

- STEP 3 の [tool call]：
fetch_fetch({'url': 'https://modelcontextprotocol.io/'})

- STEP 4 の [tool call]：
aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング とは', 'topics': ['general']})

- 気づき・疑問：
**気づき**

 fetch サーバーとAWSのどちらもエージェントやMCPサーバー経由のツールの呼び出しより入力トークン数が増えていた。ツールが多くなるほどコストがかかると気づいた。

**疑問**

外部MCPの決まった書き方で設定ファイルに書くだけでサーバーを導入できる利点はなにか。


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装 
- やったこと：

make_quiz を追加し、存在しない回では使える回を返すようにした。同じ質問でreturnとraiseを比べた。
- 結果：

returnの場合、tool returnに私が書いた文が出て、使える回を表示した。raiseの場合、tool errorにError executing tool make_quizと出て、使える回を表示しなかった。
- 気づき・疑問：

**気づき**

入力トークンはほぼ同じ（5,466→5,432）で、出力は少し増えた（74→94）。次の行動を伝えたいときは、returnで返す必要があると気づいた。

**疑問**

raiseに変えた後の1回目は、モデルがツールを呼ばずに答えたため、raiseの行が実行されなかった。同じ質問でも、ツールを呼ぶかどうかが変わるのはなぜか。
