# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::XXXXXX:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：
- STEP 4 の `cloudfront_distribution_id`：
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

https://XXXXXX.cloudfront.net

HTTP/2 401 

2026-12-02T04:25:28.807000+00:00 2026/12/02/[$LATEST]a880f24150b044faaafd1c54cfd82bb7 Using model: us.amazon.nova-lite-v1:0
2026-12-02T04:25:29.554000+00:00 2026/12/02/[$LATEST]a880f24150b044faaafd1c54cfd82bb7 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがあれば、遠慮なく教えてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 29, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T04:25:29.568000+00:00 2026/12/02/[$LATEST]a880f24150b044faaafd1c54cfd82bb7 REPORT RequestId: 2fc168a0-4b82-4ef8-9371-5f1cc64f189a    Duration: 2701.99 ms      Billed Duration: 3056 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 353.96 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：App.cssで使用者の会話吹き出し、AIの会話吹き出し、送信ボタンの色を変えた。さらにindex.pyでシステムプロンプトを書き換えた。WebアプリのUIや挙動をわかりやすく変えて全体像を掴むために、この変更箇所を選択した。

- AI ツールを使った箇所と、自分で確かめた範囲：
　App.cssやindex.pyの内容確認にはAIツールを使った。コードを提案してもらい、自分でコマンドを打って変化を確認した。

- 気づき・疑問：
　今回は、私一人でWebアプリの仕様を変更したので、元に戻すのも容易だった。これが複数人で開発・更新などを行っている場合は、どうやって統合したり戻したり管理するのだろうか、疑問に感じた。gitのbranchやmergeなどを駆使するらしいが、具体的なイメージがまだ湧いていない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：App.cssで使用者の会話吹き出し、AIの会話吹き出し、送信ボタンの色を変えた。さらにindex.pyでシステムプロンプトを書き換えた。WebアプリのUIや挙動をわかりやすく変えて全体像を掴むために、この変更箇所を選択した。

- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 2 to add, 2 to change, 2 to destroy.`
  - 更新されるリソース：
    - `aws_lambda_function.chat`
    - `aws_s3_object.index_html`
  - 追加されるリソース：
    - `aws_s3_object.frontend["assets/index-CYFVKavn.css"]`
    - `aws_s3_object.frontend["assets/index-ClWnAcGB.js"]`
  - 削除されるリソース：
    - `aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`
    - `aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]`
  - index.pyへのシステムプロンプトの追記により、Lambda関数のコードが更新される。
  - App.cssの変更後にフロントエンドを再ビルドしたことで、新しいCSS・JSファイルがS3に追加され、古いファイルが削除される。また、index.htmlの参照先が更新される。
  - IAM、Cognito、API Gateway、CloudFrontなどの設定変更はなく、意図しないリソースの削除も認めなかった。

- 変更の前後の結果（同じ質問での違い）：
　UIの色使いが意図した通りに変更されており、回答も意図した通りに専門用語を使わないよう配慮したわかりやすい言葉遣いでの回答となっていた。

- 戻し方と、戻した結果：
　以下のコードで、変更したファイルをrestoreして戻した。
　git restore --source=HEAD -- ../frontend/src/App.css ../lambda/index.py
　実行後のdiffでは変更が亡くなっており、再ビルドしてterraform planをすると、Webアプリの仕様も元に戻った。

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

- 片付けの状況：済

- `terraform destroy` の最後の行：
Destroy complete! Resources: 36 destroyed.

- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
Versions: 15 件を削除しました。
DeleteMarkers: 9 件を削除しました。
バケット simplechat-tfstate-XXXXXX-us-east-1 を削除しました。
