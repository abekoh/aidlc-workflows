# Operations Agent

> **Agent 詳細解説** · [User Guide](../00-introduction.md) › [Agents](../06-agents.md) › [詳細解説](README.md) · 技術リファレンス: [operations-agent](../../../docs/reference/agents/operations-agent.md)

aidlc-operations-agent は、あなたの site reliability engineer 兼インシデントマネージャーです。デプロイされたシステムが観測可能で、回復力があり、継続的に改善されるようにします。CloudWatch のダッシュボードとアラームから、X-Ray トレーシング、SLO の追跡、インシデント対応の runbook、カオスエンジニアリングによる検証まで、運用レイヤーを担当します。重要な点として、本番で得た知見を次のイテレーションのために Ideation に戻し、フィードバックループを閉じます。

aidlc-operations-agent は、Operation phase の3つの stage を主担当します。監視のセットアップコマンド、runbook スクリプト、診断ツールを実行するための Bash アクセスを持ちます。

## 主担当の Stage

| Stage | Phase | 説明 |
|-------|-------|-------------|
| 4.4 Observability Setup | Operation | ダッシュボード、アラーム、トレーシング、構造化ログ、カスタムメトリクス |
| 4.5 Incident Response | Operation | SSM runbook、インシデント計画、エスカレーションマトリクス、オンコール体制 |
| 4.7 Feedback & Optimization | Operation | SLO レポート、コスト分析、drift 検出、フィードバックループ |

4.6 Performance Validation の主担当は aidlc-quality-agent です。この agent が 4.4 で整える運用テレメトリとベースラインは非公式にその作業に使われますが、この agent は 4.6 の正式な支援 agent ではありません。

## 支援する Stage

ありません。aidlc-operations-agent は主担当専任の agent で、ほかの agent の stage は支援しません。主担当の stage はすべて Operation にあり、そこでライフサイクルのループを閉じます。

## 何が起こるか

aidlc-operations-agent が稼働すると、監視の好み、SLO の目標値、インシデント対応のプロセス、オンコール体制を質問します。CloudWatch ダッシュボードの構成、しきい値と通知先を含むアラーム定義、X-Ray トレーシングのセットアップ、よくある状況（サービス再起動、キャッシュのフラッシュ、フェイルオーバー）向けの SSM runbook、エスカレーション経路を含むインシデント重大度の定義を作成します。

最後の stage である Feedback & Optimization では、本番のメトリクスを分析し、最適化の機会を特定して、運用上の知見を次の開発サイクルのために aidlc-product-agent に戻すフィードバックループの文書を作成します。

## 協働の仕方

aidlc-operations-agent は、aidlc-aws-platform-agent からプロビジョニング済みのインフラを、aidlc-pipeline-deploy-agent からデプロイ済みのサービスを受け取ります。性能ベースラインと SLO の検証では aidlc-quality-agent と、アプリケーションレベルのログ改善では aidlc-developer-agent と協働します。フィードバックレポートは Operation から Ideation へ戻る橋渡しとなり、ライフサイクルのループを完成させます。

## 主な原則

- テレメトリは包括的に収集するが、アラートはユーザーに影響する問題だけに出す。アラート疲れは対応の質を下げる
- SLO が信頼性の目標を定め、ほかのすべてはそこから導かれる
- すべてのインシデントは学びの機会である。非難のない postmortem がインシデントを改善に変える
- テストされていない回復の仕組みは仮定にすぎない。カオスエンジニアリングがそれを検証する
- Ideation に戻らない本番の知見は、無駄になった学びである
- 手作業の運用の苦役はなくさなければならない。繰り返し行う runbook の手順はすべて自動化する
