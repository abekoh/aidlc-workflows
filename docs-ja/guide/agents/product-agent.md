# Product Agent

> **Agent 詳細解説** · [User Guide](../00-introduction.md) › [Agents](../06-agents.md) › [詳細解説](README.md) · 技術リファレンス: [product-agent](../../../docs/reference/agents/product-agent.md)

aidlc-product-agent は、あなたのプロダクトマネージャー兼ビジネスアナリストです。生のビジネスニーズ、ユーザーの要望、ドメイン知識を、構造化された要件、優先順位付きのユーザーストーリー、明確なスコープ境界に変換します。下流のすべての成果物が検証済みの要件まで追跡できるようにし、ステークホルダーが望むものと開発者が作るものの間を橋渡しします。

aidlc-product-agent は、Ideation と Inception にまたがる5つの stage を主担当します。workflow の初期にあなたが主にやり取りする agent で、intent について確認の質問をし、スコープの内と外を定め、以降のすべての設計と実装を導く要件とストーリーを作成します。

## 主担当の Stage

| Stage | Phase | 説明 |
|-------|-------|-------------|
| 1.1 Intent Capture & Framing | Ideation | プロジェクトの intent とステークホルダーの状況を捉える |
| 1.2 Market Research | Ideation | 競合分析と、作るか買うかの評価 |
| 1.4 Scope Definition | Ideation | スコープ境界と、優先順位付きの intent backlog を定義する |
| 2.3 Requirements Analysis | Inception | 構造化された機能要件と非機能要件を作成する |
| 2.4 User Stories | Inception | ペルソナから、受け入れ基準付きのユーザーストーリーを作成する |

## 支援する Stage

| Stage | Phase | 貢献内容 |
|-------|-------|-------------|
| 1.6 Rough Mockups | Ideation | 捉えた intent に照らしてモックアップを検証する |
| 1.7 Approval & Handoff | Ideation | initiative brief の完全性を検証する |
| 2.5 Refined Mockups | Inception | ユーザーストーリーに照らしてモックアップを検証する |

## 何が起こるか

aidlc-product-agent が稼働すると、プロジェクトの目標、対象ユーザー、優先順位、制約について構造化された質問が届きます。3モードの質問フロー（Guide Me、Edit File、Chat）を使い、曖昧さを洗い出して抜けを埋める的を絞った質問をします。優先順位付けは容赦なく行い、必須のものと、あれば嬉しいものを区別できるよう助けます。

## 協働の仕方

aidlc-product-agent は、実現可能性と依存関係では aidlc-architect-agent と、UX の整合では aidlc-design-agent と、キャパシティとスコープの検証では aidlc-delivery-agent と密に協働します。その出力（要件、ストーリー、スコープ）は、下流のほぼすべての agent が利用します。

## 主な原則

- すべての要件はステークホルダーのニーズまで追跡できなければならない。要件を創作しない
- テストで検証できない要件は、要件ではない
- 曖昧さは敵である。当たり前に思えることほど確認する
- 量より価値。大きくて漠然とした backlog より、少数のよく定義されたストーリーが勝る
- ストーリーは水平にではなく、すべてのレイヤーを縦に貫くように切る
