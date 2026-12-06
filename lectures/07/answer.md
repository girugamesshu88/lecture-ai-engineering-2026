# 第7回 解答

## 演習

- 初回plan：Plan: 36 to add, 0 to change, 0 to destroy.
- Lambdaの主な設定：関数名simplechat-chat、Python 3.14、メモリ128MB、タイムアウト30秒、モデルus.amazon.nova-lite-v1:0。
- 初回applyはCloudFrontの作成待ち中に中断した。CloudFrontがDeployed・Enabled=trueであることを確認し、terraform untaintで作り直し対象の印を解除した。
- 残りの計画は1件作成となり、S3バケットポリシーを適用した。
- 完了行：Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
- cloudfront_distribution_id：E1D28663FIGP1G
- ログイン前のAPIの結果：HTTP 401
- 招待メールを再送してログインでき、チャットの回答を確認した。

### 初回のLambdaログで確認した値

- Using model: us.amazon.nova-lite-v1:0
- stopReason: max_tokens
- inputTokens: 16
- outputTokens: 512
- Duration: 4520.99 ms
- Billed Duration: 4847 ms
- Memory Size: 128 MB
- Max Memory Used: 90 MB
- Init Duration: 325.30 ms

## 宿題

- どこまで進んだか：実装
- やったこと：AWSにチャットアプリを公開し、回答方針を1か所変更して再デプロイした。

### 基礎の記録

- 動作：ログイン後、質問するとNova Liteから回答が返った。
- 公開範囲：画面はインターネットからアクセス可能。チャットAPIには認証が必要で、ログインなしではHTTP 401になった。利用者はallowed_emailsに設定したメールアドレスに限定し、画面からのサインアップは無効にした。
- 構成：
  - CloudFrontは画面配信。
  - S3は画面ファイルとTerraform stateの保存。
  - Cognitoは認証。
  - API GatewayはAPIの入口。
  - Lambdaはリクエスト処理とBedrock呼び出し。
  - Bedrockは回答生成。
  - CloudWatch Logsはログ記録。
- 推論の月額試算：
  - 100人×1日10回×20日＝月20,000回と仮定した。
  - 変更後の実測1回分、入力60・出力37トークンを使用した。
  - 入力100万トークン0.06 USD、出力100万トークン0.24 USDとして計算した。
  - 20,000×(60×0.06÷1,000,000＋37×0.24÷1,000,000)＝0.2496 USD／月。
  - 無料枠控除前の推論費用のみ。ほかのAWSサービス料金は別途かかる。会話履歴が増える場合も入力が増える。
  - 単価参考：https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/
  - 料金ページ：https://aws.amazon.com/bedrock/pricing/
  - 確認日：2026年12月6日

### 実装の記録

- 変更したところ：simplechat/lambda/index.pyのrequest_payloadに、次のsystemを追加した。

```python
"system": [{"text": "初心者向けに、専門用語を避け、日本語の短い3文を1文ずつ改行して回答してください。見出しや箇条書きは使わないでください。"}],
```

- 変更理由：最初の回答が長かったため、簡潔で読みやすい説明にしたかった。
- plan：Plan: 0 to add, 1 to change, 0 to destroy.
- 差分：aws_lambda_function.chatのsource_code_hashが更新された。
- 適用結果：Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
- 比較した質問：「クラウドとは何ですか？初心者向けに説明してください。」
- 変更前：種類、利点、欠点まで見出し・箇条書きで説明し、出力上限に到達した。
- 変更後：見出し・箇条書きがなく、短い説明になった。ただし、3文という指定は守られなかった。

| 項目 | 変更前 | 変更後 |
| --- | --- | --- |
| 入力トークン | 16 | 60 |
| 出力トークン | 512 | 37 |
| Lambda Duration | 4520.99 ms | 2416.42 ms |
| Init Duration | 325.30 ms | 321.71 ms |
| 終了理由 | max_tokens | end_turn |

- 戻し方：追加したsystemの1行を削除して保存し、planでLambdaだけの更新を確認してapplyする。元に戻す操作は未実施。
- 気づき：指示の追加で回答を短くできたが、文数など細かい指定は実際の出力で確認する必要がある。各条件1回の観測なので、毎回同じ結果になるかは未確認。
- AIの利用：操作案内、コード変更案、エラー調査、提出文の整理を支援してもらった。自分で実行し、変更計画、回答、HTTP 401、ログを確認した。

### 発展1・発展2

- 未実施。

## 片付け

- 片付けの状況：済
- terraform destroyの最後の行：Destroy complete! Resources: 36 destroyed.
- state用バケットの削除：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
- stateに管理中のリソースがないことを確認し、過去のバージョン19件と削除マーカー10件も削除した。