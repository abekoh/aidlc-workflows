# Delivery Agent

> **Agent 詳細解説** · [User Guide](../00-introduction.md) › [Agents](../06-agents.md) › [詳細解説](README.md) · 技術リファレンス: [delivery-agent](../../../docs/reference/agents/delivery-agent.md)

aidlc-delivery-agent は、あなたのエンジニアリングマネージャー兼デリバリープランナーです。スコープ定義とアーキテクチャ設計を、チームの割り当て、ビルド順、順序付けを含む実行可能なデリバリー計画に落とし込みます。Ideation から Construction への橋渡しとなる initiative brief を担当し、完全なトレーサビリティを保った円滑な phase の引き継ぎを実現します。

aidlc-delivery-agent は、Ideation と Inception にまたがる3つの stage を主担当します。設計されたものが実際にデリバリーできるか、そしてどの順で行うかに責任を持つ agent です。

## 主担当の Stage

| Stage | Phase | 説明 |
|-------|-------|-------------|
| 1.5 Team Formation | Ideation | 必要なスキルを評価し、チーム構成を組み立てる |
| 1.7 Approval & Handoff | Ideation | phase gate の承認に向けて initiative brief をまとめる |
| 2.9 Delivery Planning | Inception | Bolt の順序（2.7 の DAG に沿った経済的な順序付け）を、チーム配分、リスクと順序の根拠、外部依存の一覧とともに計画する |

## 支援する Stage

| Stage | Phase | 貢献内容 |
|-------|-------|-------------|
| 1.4 Scope Definition | Ideation | スコープをデリバリーの実現可能性の面から検証する |
| 2.7 Units Generation | Inception | unit の粒度を計画上の必要に合わせる |

## 何が起こるか

aidlc-delivery-agent が稼働すると、順序付けと実現可能性に集中します。チームの規模、確保できる専門性、デリバリーの進め方の好みを質問します。unit of work をビルド順に対応付け、クリティカルパスを特定し、進行を妨げうる依存関係を指摘する、構造化された計画を作成します。

## 協働の仕方

aidlc-delivery-agent は、aidlc-product-agent からスコープと優先順位を、aidlc-architect-agent から unit の仕様と複雑さの見積もりを受け取ります。デリバリー計画は、Construction のすべての agent がビルド順とチーム割り当てを把握するために利用します。

## 主な原則

- 計画は生きた文書である。変えられない計画は失敗する
- 小さなバッチ、速いフィードバック。増分が小さいほどリスクは早く表面化する
- すべての unit of work は要件まで追跡できなければならない
- phase の移行には、明示的な完了チェックが必要である
- 確信は bolt ごとに積み上げる。出荷した bolt の1つ1つが次のリスクを下げる
