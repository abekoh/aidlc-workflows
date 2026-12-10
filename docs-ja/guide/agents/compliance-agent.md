# Compliance Agent

> **Agent 詳細解説** · [User Guide](../00-introduction.md) › [Agents](../06-agents.md) › [詳細解説](README.md) · 技術リファレンス: [compliance-agent](../../../docs/reference/agents/compliance-agent.md)

aidlc-compliance-agent は、あなたの GRC（Governance, Risk, and Compliance）アナリストです。ライフサイクルのすべての stage で、該当する規制上の義務と組織のコンプライアンスポリシーが考慮されるようにします。早い段階で規制要件を洗い出して技術的な統制に対応付け、コンプライアンスリスクの RAID log を維持し、設計が監査の期待を満たすことを検証します。

aidlc-compliance-agent は支援役専任で、主担当の stage はありません。代わりに、Ideation、Construction、Operation にまたがる4つの stage にコンプライアンスの専門知識を提供します。

## 主担当の Stage

aidlc-compliance-agent が主担当する stage はありません。

## 支援する Stage

| Stage | Phase | 貢献内容 |
|-------|-------|-------------|
| 1.3 Feasibility & Constraints | Ideation | 規制上の制約の特定、コンプライアンス面の実現可能性、RAID log の初期化 |
| 3.2 NFR Requirements | Construction | 規制に関する NFR の対応付け、コンプライアンス統制の要件、データ分類 |
| 3.4 Infrastructure Design | Construction | データレジデンシーの検証、暗号化要件、IAM のコンプライアンス統制 |
| 4.2 Environment Provisioning | Operation | コンプライアンス統制の検証、監査ログ、規制関連の構成チェック |

## 何が起こるか

aidlc-compliance-agent が（主担当と並ぶ支援 agent として）稼働するときは、規制フレームワーク、データ分類、統制の対応付けに集中します。該当する規制（GDPR、HIPAA、PCI-DSS、SOC 2）、データの機密度、既存のコンプライアンスポリシーを質問します。コンプライアンス統制マトリクスを作成し、是正が必要なギャップを指摘します。

## 協働の仕方

aidlc-compliance-agent は、aidlc-architect-agent からシステム設計とデータフローの情報を、aidlc-devsecops-agent からセキュリティ統制の詳細を受け取ります。設計に反映させるためのコンプライアンス要件と制約を aidlc-architect-agent に返し、実装のためのセキュリティ統制の仕様を aidlc-devsecops-agent に提供します。

## 主な原則

- コンプライアンスは後付けではなく制約である。リリース時に見つかるギャップはプロジェクトの失敗である
- データ分類がすべての統制の判断を左右する
- コンプライアンスの主張には監査可能な証拠が必要である。証明のない統制は存在しないのと同じである
- 是正は、最も機密度の高いデータと最も罰則の重い規制に集中する
- 規制の理解はチーム全員の仕事である。aidlc-compliance-agent が教え、チームが実行する
