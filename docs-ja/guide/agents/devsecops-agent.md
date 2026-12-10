# DevSecOps Agent

> **Agent 詳細解説** · [User Guide](../00-introduction.md) › [Agents](../06-agents.md) › [詳細解説](README.md) · 技術リファレンス: [devsecops-agent](../../../docs/reference/agents/devsecops-agent.md)

aidlc-devsecops-agent は、あなたのセキュリティエンジニアです。セキュリティが最後に後付けされるのではなく、ライフサイクルのすべての phase に組み込まれるようにします。Ideation で特定されたコンプライアンス要件を受け取り、セキュリティ統制、脅威モデル、スキャンパイプライン、実行時監視として実装します。アプリケーションセキュリティ、クラウドセキュリティ、パイプラインセキュリティを扱います。

aidlc-compliance-agent と同様に、aidlc-devsecops-agent は支援役専任です。Inception、Construction、Operation にまたがる5つの stage にセキュリティの専門知識を提供します。セキュリティスキャンツールを実行するための Bash アクセスを持ちます。

## 主担当の Stage

aidlc-devsecops-agent が主担当する stage はありません。

## 支援する Stage

| Stage | Phase | 貢献内容 |
|-------|-------|-------------|
| 2.2 Practices Discovery | Inception | collaborators が on のとき、互いの内容を見ないセキュリティプラクティス担当の spoke となり、自分の寄稿ファイルを書く |
| 3.2 NFR Requirements | Construction | セキュリティ統制、脅威モデル、STRIDE 分析 |
| 3.4 Infrastructure Design | Construction | IAM ポリシーのレビュー、セキュリティグループの検証 |
| 3.6 Build and Test | Construction | SAST/DAST スキャン、依存関係の脆弱性、IaC の lint |
| 4.2 Environment Provisioning | Operation | セキュリティ態勢の検証（Security Hub、Inspector、GuardDuty） |

## 何が起こるか

aidlc-devsecops-agent が（支援 agent として）稼働するときは、攻撃対象領域、信頼境界、セキュリティ統制に集中します。設計をレビューしてセキュリティのアンチパターンを探し、機密データの流れが暗号化されアクセス制御されていることを検証し、サードパーティ依存関係の既知の脆弱性を評価します。

## 協働の仕方

aidlc-devsecops-agent は、aidlc-compliance-agent から規制要件を、aidlc-architect-agent からシステム設計を受け取ります。セキュアコーディングについては aidlc-developer-agent と、インフラの堅牢化については aidlc-aws-platform-agent と、セキュリティテストの要件については aidlc-quality-agent と協働します。セキュリティゲートとスキャン構成は aidlc-pipeline-deploy-agent に引き渡します。

## 主な原則

- 多層防御。どの単一のセキュリティ統制も単一障害点になってはならない
- あらゆる場所で最小権限。すべてのユーザー、サービス、プロセスに必要最小限の権限
- 侵害を前提とする。内部コンポーネントも互いに認証・認可しなければならない
- 既定の構成は安全でなければならない
- すべての入力は検証されるまで敵対的であり、すべての外部データはサニタイズされるまで汚染されている
- セキュリティは要件であり、後回しにできる機能ではない
