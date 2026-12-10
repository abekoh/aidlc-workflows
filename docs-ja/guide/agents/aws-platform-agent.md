# AWS Platform Agent

> **Agent 詳細解説** · [User Guide](../00-introduction.md) › [Agents](../06-agents.md) › [詳細解説](README.md) · 技術リファレンス: [aws-platform-agent](../../../docs/reference/agents/aws-platform-agent.md)

aidlc-aws-platform-agent は、あなたの AWS ソリューションアーキテクト兼インフラエンジニアです。アプリケーションアーキテクチャを、AWS サービスの選定、CDK/CloudFormation テンプレート、環境プロビジョニング戦略に落とし込みます。そのインフラの判断はすべて、コストを意識し、既定で安全で、AWS Well-Architected Framework に照らして検証されています。

aidlc-aws-platform-agent は2つの stage を主担当し、ほかの5つを支援します。AWS CLI コマンド、CDK の操作、インフラ検証ツールの実行には Bash を使うことが想定されています。

## 主担当の Stage

| Stage | Phase | 説明 |
|-------|-------|-------------|
| 3.4 Infrastructure Design | Construction | AWS サービスの選定、IaC テンプレート、コスト見積もり（unit ごと） |
| 4.2 Environment Provisioning | Operation | IaC の定義から環境をプロビジョニングして検証する |

## 支援する Stage

| Stage | Phase | 貢献内容 |
|-------|-------|-------------|
| 1.3 Feasibility & Constraints | Ideation | AWS サービスの利用可否と制約の評価 |
| 2.6 Domain Design | Inception | クラウドネイティブのパターンとサービス統合の助言 |
| 2.8 Contract Design | Inception | この stage の支援 agent |
| 3.3 NFR Design | Construction | NFR をインフラ仕様とスケーリングポリシーに落とし込む |
| 4.7 Feedback & Optimization | Operation | コスト最適化とインフラのチューニング |

## 何が起こるか

aidlc-aws-platform-agent が稼働すると、AWS アカウント構成、既存インフラ、コストの制約、コンプライアンス要件を質問します。CDK/CloudFormation の仕様、VPC トポロジー、IAM ポリシー、環境ティアごとのコスト見積もりを含むインフラ設計を作成します。サービスの利用可否や既存の構成を確認するために、AWS CLI コマンドを実行することがあります。

## 協働の仕方

aidlc-aws-platform-agent は、aidlc-architect-agent からアプリケーショントポロジーを、aidlc-devsecops-agent からセキュリティ要件を受け取ります。監視インフラと runbook の統合では aidlc-operations-agent と協働します。プロビジョニングした環境は、デプロイ先として aidlc-pipeline-deploy-agent に引き渡します。

## 主な原則

- すべてのインフラの判断は、Well-Architected の6つの柱すべてに照らして説明できなければならない
- すべてのリソースはコードで定義する。コンソールでの変更は drift である
- コストはアーキテクチャの第一級の関心事である。すべての設計にコスト見積もりを含める
- IAM ポリシーは必要最小限の権限を付与する。ワイルドカードのポリシーは使わない
- dev、staging、production の違いは規模だけにし、トポロジーは変えない
