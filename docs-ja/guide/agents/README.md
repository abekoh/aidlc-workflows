# Agent 詳細解説

ドメイン agent ごとに1ページを設け、担当ドメイン、主担当・支援する stage、
読み込む knowledge、協働の仕方を説明します。全14 agent の内訳は、
11のドメイン agent、2つのレビュー専用 agent、adaptive-workflows の composer です。
この索引では、stage の作業を実行する11のドメイン agent を扱います。

レビュー専用 agent は、プロダクトとアーキテクチャの独立したチェックを行います。
composer は adaptive な stage 計画を提案し、組み替えます。3つの役割グループの
すべてと、30の狭い agent ではなく11の広いドメイン agent を置く考え方については、
[Agents の章](../06-agents.md) を参照してください。frontmatter の仕様、
ツールの allowlist、完全な比較表については、Developer Reference の
[Agent Reference](../../../docs/reference/agents/README.md) を参照してください。

| # | Agent | ドメイン |
|---|-------|--------|
| 1 | [aidlc-product-agent](product-agent.md) | 要件、スコープ、ユーザーストーリー、市場調査 |
| 2 | [aidlc-design-agent](design-agent.md) | UX/UI、ワイヤーフレーム、インタラクションデザイン、アクセシビリティ |
| 3 | [aidlc-delivery-agent](delivery-agent.md) | チーム編成、キャパシティ計画、デリバリーの順序付け |
| 4 | [aidlc-architect-agent](architect-agent.md) | ドメイン設計、ドメインモデリング、NFR、分割 |
| 5 | [aidlc-aws-platform-agent](aws-platform-agent.md) | AWS インフラ、IaC、FinOps、環境プロビジョニング |
| 6 | [aidlc-compliance-agent](compliance-agent.md) | GRC、規制とのマッピング、データ分類、リスク |
| 7 | [aidlc-devsecops-agent](devsecops-agent.md) | 脅威モデリング、セキュリティパイプライン、セキュア設計レビュー |
| 8 | [aidlc-developer-agent](developer-agent.md) | コード生成、リバースエンジニアリング、実装ガイダンス |
| 9 | [aidlc-quality-agent](quality-agent.md) | テスト戦略、受け入れ基準、性能検証 |
| 10 | [aidlc-pipeline-deploy-agent](pipeline-deploy-agent.md) | CI/CD パイプライン、デプロイ戦略、リリース実行 |
| 11 | [aidlc-operations-agent](operations-agent.md) | オブザーバビリティ、インシデント対応、フィードバックループ |

---

← [User Guide](../00-introduction.md) に戻る · [Agents の章](../06-agents.md)
