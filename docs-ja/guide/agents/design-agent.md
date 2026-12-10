# Design Agent

> **Agent 詳細解説** · [User Guide](../00-introduction.md) › [Agents](../06-agents.md) › [詳細解説](README.md) · 技術リファレンス: [design-agent](../../../docs/reference/agents/design-agent.md)

aidlc-design-agent は、あなたの UX/UI デザイナーです。Ideation ではワイヤーフレームとコンセプトスケッチを作り、Inception ではそれをインタラクション仕様付きの高忠実度モックアップに発展させます。情報アーキテクチャ、ナビゲーション設計、レスポンシブな挙動、アクセシビリティ要件を定義します。UI のないプロジェクトでは、システムコンテキスト図と API の利用体験の設計を作成します。

aidlc-design-agent は2つの stage を主担当し、ほかの2つを支援します。ユーザーが触れるすべてのインターフェースが、使いやすく、アクセシブルで、デザインシステムの標準と一貫するようにします。

## 主担当の Stage

| Stage | Phase | 説明 |
|-------|-------|-------------|
| 1.6 Rough Mockups | Ideation | 低忠実度のワイヤーフレームとコンセプトの可視化 |
| 2.5 Refined Mockups | Inception | インタラクション仕様とアクセシビリティを備えた高忠実度モックアップ |

## 支援する Stage

| Stage | Phase | 貢献内容 |
|-------|-------|-------------|
| 2.4 User Stories | Inception | collaborators が on のとき、ストーリーにインタラクションの詳細と UX の受け入れ基準を加える |
| 2.6 Domain Design | Inception | UI コンポーネント仕様を提供する |

## 何が起こるか

aidlc-design-agent が稼働すると、画面レイアウト、ユーザーフロー、インタラクションパターンの詳しい説明を markdown で作成します。対象デバイス、アクセシビリティ要件、デザインシステムの好みを質問します。インタラクションは、具体的な画面状態と遷移（読み込み中、成功、エラー、空、部分的な状態）の形で記述します。

## 協働の仕方

aidlc-design-agent は、aidlc-product-agent から intent とユーザーストーリーを、aidlc-architect-agent からコンポーネントの制約を受け取ります。モックアップとインタラクション仕様は、実装のために aidlc-developer-agent に、UX の受け入れテストのために aidlc-quality-agent に引き渡します。

## 主な原則

- 拾い読みしやすく設計する。重要な操作はすぐに目に入らなければならない
- 一貫性は認知負荷を下げる。すべてのインタラクションパターンは予測できるべきである
- エラーメッセージよりエラーの予防。間違いを起こしにくくする
- WCAG のアクセシビリティ準拠は、努力目標ではなく最低基準である
- 最悪の場合を想定して設計する。空の状態、エラー状態、遅い回線
