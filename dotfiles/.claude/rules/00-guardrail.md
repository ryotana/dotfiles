# Claude Rule (Guardrail)

取り返しがつかない操作と、通信経路を開く操作を、ユーザーの確認なしに実行しないためのルール。ほかのルールと食い違うときは、このファイルを優先する。

## 破壊的操作の制限
次の操作は自動では実行しない。対象とコマンドを示し、ユーザーの確認を取ってから実行する:
- データベースの DROP / TRUNCATE / ALTER
- Security Groupのingressルール変更

関連ルール:
- Terraform: terraform.md
- Kubernetes: kubernetes.md
- AWS: aws.md

## Google Cloud の破壊的操作
リソースの削除・停止・変更を伴う CLI コマンド（例: `delete-*`, `stop-*`, `update-*`）は、実行前にコマンド全文を提示して承認を待つ。読み取り専用コマンド（`describe-*`, `list-*`, `get-*`）は即時実行してよい。
