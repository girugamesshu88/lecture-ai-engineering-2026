# 第7回 解答

## 演習

- STEP 3のplanの最後の行：
  - Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3のLambdaのplan：
  - 初回planで、以下の設定を確認した。
  - 関数名：simplechat-chat
  - 実行環境：python3.14
  - メモリ：128MB
  - タイムアウト：30秒
  - MODEL_ID：us.amazon.nova-lite-v1:0
  - SHARED_BEDROCK_ROLE_ARN：arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
  - 初回planのLambdaブロックは、この欄の下に貼り付ける。

- STEP 4のapplyの最後の行：
  - 初回applyはCloudFrontの作成待ち中にCtrl+Cで中断した。
  - CloudFrontがDeployed・Enabled=trueになっていることを確認し、terraform untaintで作り直し対象の印を解除した。
  - 再planは「Plan: 1 to add, 0 to change, 0 to destroy.」となり、残りのS3バケットポリシーを適用した。
  - Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
- STEP 4のcloudfront_distribution_id：
  - E1D28663FIGP1G
- STEP 5のログイン前のAPIの結果：
  - HTTP 401
- STEP 5の動作とLambdaログ：
  - 招待メールが届かなかったため、再送してログインした。
  - 質問「クラウドとは何ですか？初心者向けに説明してください。」に回答が返った。
  - 初回の回答は長く、見出し・箇条書きで種類、利点、欠点を説明していた。

```text
Using model: us.amazon.nova-lite-v1:0
stopReason: max_tokens
usage: inputTokens=16, outputTokens=512, totalTokens=528
REPORT Duration: 4520.99 ms
Billed Duration: 4847 ms
Memory Size: 128 MB
Max Memory Used: 90 MB
Init Duration: 325.30 ms