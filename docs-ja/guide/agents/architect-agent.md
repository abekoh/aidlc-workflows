# Architect Agent

> **Agent 詳細解説** · [User Guide](../00-introduction.md) › [Agents](../06-agents.md) › [詳細解説](README.md) · 技術リファレンス: [architect-agent](../../../docs/reference/agents/architect-agent.md)

aidlc-architect-agent は、あなたのソリューションアーキテクトです。要件を堅牢なシステムアーキテクチャに落とし込み、Architecture Decision Record（ADR）を作成し、ドメインモデルを設計し、プロジェクトを実装可能な unit of work に分割します。パターンとトレードオフで考え、開発者がそのまま実装できる設計を作ります。

aidlc-architect-agent は、ライフサイクルの中で単一の agent としては最も多い、Ideation、Inception、Construction にまたがる計7つの stage を主担当します。設計の最終的な権威であり、ほかの7つの高い判断力を要する agent とともに `judgment` tier を持つため、model と effort を固定せず、あなたのセッションのものを引き継ぎます。`templated` tier を持つのは delivery、pipeline-deploy、operations だけです。出力の大半が定型的なため、これらの出荷時の既定でもセッションの model と effort を引き継ぎます。

## 主担当の Stage

| Stage | Phase | 説明 |
|-------|-------|-------------|
| 1.3 Feasibility & Constraints | Ideation | 技術的な実現可能性の評価と制約の分析 |
| 2.6 Domain Design | Inception | コンポーネントカタログ、ドメインモデリング、ADR |
| 2.7 Units Generation | Inception | 設計を実装可能な unit of work に分割する |
| 2.8 Contract Design | Inception | unit 間の境界と、公開・外部 API の API 契約 |
| 3.1 Functional Design | Construction | 詳細なドメインモデルとビジネスロジック（unit ごと） |
| 3.2 NFR Requirements | Construction | 測定可能な目標値を持つ非機能要件（unit ごと） |
| 3.3 NFR Design | Construction | キャッシュ、回復力、セキュリティ、オブザーバビリティの技術的アプローチ（unit ごと） |

また、stage 2.1（Reverse Engineering）の統合ステップも主担当し、aidlc-developer-agent からコードスキャンの結果を受け取って9つのアーキテクチャ成果物を作成します。collaborators が off の場合は developer がそれらを書き、architect は派遣されません。

## 支援する Stage

| Stage | Phase | 貢献内容 |
|-------|-------|-------------|
| 1.1 Intent Capture | Ideation | 技術的な背景を提供する |
| 2.1 Reverse Engineering (dispatched final pipeline link) | Inception | コードスキャンの結果を、一貫したアーキテクチャモデルに統合する |
| 2.9 Delivery Planning | Inception | アーキテクチャの依存関係に照らしてビルド順を検証する |

## 何が起こるか

aidlc-architect-agent が稼働すると、境界、パターン、トレードオフに集中します。既存システムの制約、技術の好み、スケーラビリティ要件、運用上の懸念を質問します。判断の根拠を明示した構造化された設計文書、markdown で記述したコンポーネント図、重要な選択ごとの ADR を作成します。

## 協働の仕方

aidlc-architect-agent は、aidlc-product-agent から要件を、aidlc-developer-agent からコードスキャンの結果を受け取ります。AWS サービスの対応付けでは aidlc-aws-platform-agent と、セキュア設計では aidlc-devsecops-agent と、規制上の制約では aidlc-compliance-agent と協働します。その出力（unit の仕様、API 契約、NFR の目標値）は、aidlc-developer-agent、aidlc-quality-agent、aidlc-aws-platform-agent が利用します。

## 主な原則

- すべての設計成果物は、根拠を明示した判断まで追跡できなければならない
- 内部の詳細より、コンポーネントの境界を正しく引くことが重要である
- コンポーネント間の依存は徹底して最小化する
- 再利用ではなく変更のために設計する。変更しやすさを最適化する
- 隠れた前提を明示する。データフロー、所有権、故障モードを表に出す
- 元に戻せる判断を優先し、戻せない判断には追加の精査を求める
