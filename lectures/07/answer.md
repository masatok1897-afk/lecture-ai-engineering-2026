# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行： Apply complete! Resources: Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`："E2AXCYOQR7Y6ZF"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T03:54:16.405000+00:00 2026/12/03/[$LATEST]6c8923768d9747b8afe97b64e2d8cce9 Using model: us.amazon.nova-lite-v1:0
2026-12-03T03:54:17.181000+00:00 2026/12/03/[$LATEST]6c8923768d9747b8afe97b64e2d8cce9 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いが必要ですか？何か質問があれば、遠慮なく聞いてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 29, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T03:54:17.186000+00:00 2026/12/03/[$LATEST]6c8923768d9747b8afe97b64e2d8cce9 REPORT RequestId: 0e9e51a8-d9d4-4b0e-80ad-fe97e8649540    Duration: 2658.65 msBilled Duration: 3008 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 348.84 ms
```

- 気づき・疑問：
  - 気づき
  ログインしないで API を呼ぶと 401 になり、Lambda や Bedrock までは届かないことを、curl で確かめられた。
  

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装 
- やったこと：Bedrockで「こんにちは」と入力した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

**動作**（STEP 5 で「こんにちは」を送ったときの Lambda のログ）

| 項目 | 値 |
|---|---|
| 時刻 | 2026-12-03 03:54（UTC）＝ 12:54（日本時間） |
| 使ったモデル | `us.amazon.nova-lite-v1:0` |
| トークン数 | 入力 2、出力 29（stopReason：`end_turn`） |
| 実行時間 | 2658.65 ms（REPORT 行の Duration） |


**公開範囲**

| 対象 | 誰が使えるか | 根拠 |
|---|---|---|
| 画面の URL（CloudFront） | URL を知っていれば誰でも開ける。S3 は直接読めず、CloudFront 経由だけ | S3 のパブリックアクセスブロック、OAC |
| サインアップ | 誰もできない。ユーザーは `allowed_emails` の分だけ Terraform が作る | `cognito.tf` の `allow_admin_create_user_only = true` |
| API（POST /chat） | Cognito でログインした利用者だけ | Cognito オーソライザー。トークンなしの curl は `HTTP/2 401` |

ログインしないと、質問を送って回答を得ること（Lambda と Bedrock の呼び出し）ができない。


**構成**（`terraform state list` の 36 個を役割ごとに分けた）

| 役割 | サービス | 個数 | 主なリソース |
|---|---|---|---|
| 画面の配信（CDN） | CloudFront | 2 | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | S3 | 8 | `aws_s3_bucket.website` と、その公開禁止・ポリシー・CORS、`aws_s3_object.*`（画面のファイル 4 個） |
| 利用者の認証 | Cognito | 3 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | API Gateway | 17 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_stage.prod` など（うち 10 個は CORS 用の `options`・`gateway_response`） |
| アプリの処理 | Lambda | 4 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
| 回答の生成 | Bedrock（Nova Lite） | 1 | `aws_iam_role_policy.chat_lambda_bedrock`（呼び出す権限だけ。モデルは Lambda の環境変数 `MODEL_ID`） |
| ログ | CloudWatch Logs | 1 | `aws_cloudwatch_log_group.chat_lambda` |

このほか、Terraform の state を置く S3 バケットを `setup-state-bucket.sh` で作った（Terraform の管理外）


**月額試算**（推論のみ）

| 項目 | 値 |
|---|---|
| 質問数（仮定） | 100 人 × 1 日 10 回 × 20 日 ＝ 20,000 回／月 |
| 単価（Nova Lite、us-east-1、オンデマンド） | 入力 $0.06、出力 $0.24（100 万トークンあたり） |

| ケース | 入力 | 出力 | 1 回あたり | 月額 |
|---|---|---|---|---|
| 「こんにちは」（STEP 5 のログ） | 2 | 29 | 約 $0.0000071 | 約 $0.14 |
| 400 字程度の説明を求める質問（実装のログ、会話の履歴なし） | 25 | 490 | 約 $0.00012 | **約 $2.38** |


- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）を使った箇所：
    - AWS・Terraform の手順の案内と、コマンドの意味の説明
    - `terraform state list` の構成の表の分類
    - 月額試算の下書きの作成と、Nova Lite の単価の取得（AWS の料金API）
  - 自分で確かめた範囲：
    - STEP 4 の apply と、STEP 5 の動作確認（ログ・curl の 401）は自分で実行した
    - 単価は、Amazon Bedrock の料金ページ（On Demand Inference、Nova Lite）で、入力 $0.06・出力 $0.24 と同じであることを自分で確認した

- 気づき・疑問：
 - 気づき
 月額試算：出力トークンの単価は入力の 4 倍で、金額のほとんどが出力で決まる。`maxTokens` は、回答の長さだけでなく、料金の上限にも効く。



### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `inferenceConfig` の `maxTokens` を 512 から 100 に変えた（1 か所だけ）。生成する文章の長さの上限を小さくすると、回答・実行時間・料金がどう変わるかを、同じ質問で比べるため。出力のトークンは入力より単価が高い（Nova Lite で 4 倍）ので、上限が料金に効くかも確かめたかった。

- plan の差分（最後の行と、変わるリソース）：
  # aws_lambda_function.chat will be updated in-place
      ~ last_modified                  = "2026-12-03T03:43:30.008+0000" -> (known after apply)
      ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "m48Vwf/nhazfyxCB4olZ+t8i2kCZz3rHcQ8DM1pwHJI="
Plan: 0 to add, 1 to change, 0 to destroy.

- 変更の前後の結果（同じ質問での違い）：

**質問**
「アプリ開発におけるデプロイとサーバーの基本的な仕組みを教えて」

**前後の結果**
| | 変更前（512） | 変更後（100） | 戻した後（512） |
|---|---|---|---|
| 時刻 | 04:25 | 04:44 | 04:54 |
| stopReason | `end_turn` | `max_tokens` | `end_turn` |
| 入力トークン | 60 | 25 | 25 |
| 出力トークン | 344 | 100 | 490 |
| 実行時間 | 5245.71 ms | 3024.15 ms | 5086.72 ms |

- 戻し方と、戻した結果：
`index.py` の `maxTokens` を、手で 100 から 512 に書き直した。`git diff` で `index.py` の差分が空になったことを確かめ、`terraform plan -out=day7.tfplan` → `terraform apply day7.tfplan` で再デプロイした（0 added, 1 changed, 0 destroyed）。同じ質問を送ると、stopReason は `end_turn` に戻り、最後まで答えた（出力 490 トークン、5086.72 ms）。apply のあとの `terraform plan -detailed-exitcode` は 0（差分なし）だった。
### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
