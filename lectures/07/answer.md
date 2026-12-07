# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-7353af6dc9e21c9f342ef70f28"
- STEP 4 の `cloudfront_distribution_id`：E2HRQFBI8HJJRY
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T02:47:40.156000+00:00 2026/12/07/[$LATEST]1c3c0c050b714037b71474fc4fd5330b Using model: us.amazon.nova-lite-v1:0
2026-12-07T02:47:44.809000+00:00 2026/12/07/[$LATEST]1c3c0c050b714037b71474fc4fd5330b Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話題があれば、遠慮なく教えて下さいね。元気に過ごしていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 36, "totalTokens": 38, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T02:47:44.817000+00:00 2026/12/07/[$LATEST]1c3c0c050b714037b71474fc4fd5330b REPORT RequestId: 98d8f54a-695d-4c0e-b3ef-fa7cecf23cab    Duration: 6729.72 ms    Billed Duration: 7107 ms     Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 376.93 ms
```

- 気づき・疑問：AWSがコードで利用できた

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：基礎の記録
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
・動作（ログで確かめたこと）
時刻：2026-12-07T02:47:44.809000+00:00
使ったモデル：us.amazon.nova-lite-v1:0
トークン数："inputTokens": 2, "outputTokens": 36, "totalTokens": 38
実行時間：Duration: 6729.72 ms    Billed Duration: 7107 ms

・公開範囲（画面の URL・API・サインアップを、誰が使えるか。ログインしないと何ができないか）
terraform.tfvarsに書いたアカウントのみ利用できる。ログインしないと、APIが利用できない。

・構成
＜CloudFront＞
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudfront_cache_policy.caching_optimized
aws_cloudfront_response_headers_policy.security_headers
＜S3＞
aws_s3_bucket.website
aws_s3_object.index_html
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
＜Cognito＞
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_cognito_user.allowed[0]
aws_api_gateway_authorizer.cognito
＜API Gateway＞
aws_api_gateway_rest_api.chatbot
aws_api_gateway_resource.chat
aws_api_gateway_method.chat_post
aws_api_gateway_integration.chat_post
aws_api_gateway_deployment.chatbot
aws_api_gateway_stage.prod
＜Lambda＞
aws_lambda_function.chat
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_policy_attachment.chat_lambda_basic
aws_cloudwatch_log_group.chat_lambda
＜Bedrock＞
data.aws_iam_policy_document.chat_lambda_bedrock
aws_iam_role_policy.chat_lambda_bedrock

・月額試算
利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
モデル：us.amazon.nova-lite-v1:0
入力「こんにちは」の場合のトークン数："inputTokens": 2, "outputTokens": 36, "totalTokens": 38
Amazon Nova models	Price per 1M input tokens	Price per 1M output tokens
Amazon Nova Lite	USD 0.06	USD 0.24
入力・出力は「こんにちは」の10倍と仮定
推論の月額 
= 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）
= 20000 ×（10 × 0.30/100万　＋ 360 × 2.50/100万）
= 1.752

- AI ツールを使った箇所と、自分で確かめた範囲：
AI ツールを使った箇所：構成、月額試算の計算
自分で確かめた範囲：構成、月額試算の計算以外

- 気づき・疑問：
手元で動いているアプリを公開するには、単にコードを書く以外に、デプロイや認証、URLの設定が必要になることに気づきました。


### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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
