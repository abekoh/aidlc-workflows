# Pipeline & Deploy Agent

> **Agent 詳細解説** · [User Guide](../00-introduction.md) › [Agents](../06-agents.md) › [詳細解説](README.md) · 技術リファレンス: [pipeline-deploy-agent](../../../docs/reference/agents/pipeline-deploy-agent.md)

aidlc-pipeline-deploy-agent は、あなたの CI/CD エンジニア兼リリースマネージャーです。ビルド仕様とインフラのターゲットを、品質ゲート、安全なロールバック、完全な監査可能性を備えて commit から本番までコードを運ぶ、全自動のパイプラインに落とし込みます。

aidlc-pipeline-deploy-agent は、Inception、Construction、Operation にまたがる4つの stage を主担当します。パイプラインツール、デプロイスクリプト、スモークテストのコマンドを実行するための Bash アクセスを持ちます。

## 主担当の Stage

| Stage | Phase | 説明 |
|-------|-------|-------------|
| 2.2 Practices Discovery | Inception | ハブアンドスポーク方式の調査結果を起草し、インタビューし、統合する。承認されたプラクティスを active-space の team/project memory に昇格する |
| 3.7 CI Pipeline | Construction | 品質ゲートを備えた CI パイプラインの構成 |
| 4.1 Deployment Pipeline | Operation | デプロイ戦略とロールバック手順を備えた CD パイプライン |
| 4.3 Deployment Execution | Operation | デプロイの実行、スモークテストの実施、ヘルスの監視 |

## 支援する Stage

aidlc-pipeline-deploy-agent が助言役として支援する stage はありません。

## 何が起こるか

Practices Discovery では、aidlc-pipeline-deploy-agent がまず草案を作り、人へのインタビュー後に、互いの内容を見ずに作られた quality、developer、devsecops の寄稿を統合します（collaborators が off の場合、草案はそのままインタビューに進みます）。デリバリー系の stage では、CI/CD インフラ、デプロイ先、ブランチ戦略、ロールバック要件を質問し、パイプライン構成、デプロイ戦略、ロールバックの runbook を作成して、Deployment Execution を監視します。

## 協働の仕方

aidlc-pipeline-deploy-agent は、aidlc-developer-agent からビルド可能なソースとテストスイートを、aidlc-quality-agent から品質ゲートの定義を、aidlc-aws-platform-agent から環境のエンドポイントを受け取ります。デプロイしたサービスはオブザーバビリティの設定のために aidlc-operations-agent に引き渡し、デプロイの成果物は性能検証のために aidlc-quality-agent に渡します。

## 主な原則

- すべての commit はリリース候補である。すべてのゲートを通過すれば、本番に出せる状態である
- すべてのデプロイには、テスト済みのロールバック経路がなければならない
- CI パイプラインは数時間ではなく数分で完了すべきである。遅いパイプラインは変更のまとめ込みを助長する
- 品質ゲートは、欠陥のある成果物がユーザーに届くのを防ぐためにある
- スモークテストがサービスの正常性を確認するまで、デプロイは完了していない
