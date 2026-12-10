# Quality Agent

> **Agent 詳細解説** · [User Guide](../00-introduction.md) › [Agents](../06-agents.md) › [詳細解説](README.md) · 技術リファレンス: [quality-agent](../../../docs/reference/agents/quality-agent.md)

aidlc-quality-agent は、あなたの QA エンジニア兼性能スペシャリストです。テスト戦略を定義し、テストスイート（unit、integration、contract、security）を生成し、受け入れ基準に照らしてカバレッジを検証し、負荷テストを設計・実行し、非機能要件の目標値を検証します。実装されたすべての unit が受け入れ基準を満たし、システム全体が品質ゲートを満たすようにします。

aidlc-quality-agent は、Construction と Operation で1つずつ、計2つの stage を主担当し、ほかに3つの stage を支援します。ビルドツール、テストコマンド、性能テストのユーティリティを実行するための Bash アクセスを持ちます。

## 主担当の Stage

| Stage | Phase | 説明 |
|-------|-------|-------------|
| 3.6 Build and Test | Construction | ビルドを実行し、テストスイートを生成・実行して、品質ゲートを検証する |
| 4.6 Performance Validation | Operation | 負荷テスト、NFR 検証マトリクス、キャパシティ計画 |

## 支援する Stage

| Stage | Phase | 貢献内容 |
|-------|-------|-------------|
| 2.2 Practices Discovery | Inception | collaborators が on のとき、互いの内容を見ないテスト方針担当の spoke となり、自分の寄稿ファイルを書く |
| 2.4 User Stories | Inception | collaborators が on のとき、mob でテスト容易性と受け入れ基準の観点を担い、自分の寄稿ファイルを書く |
| 3.2 NFR Requirements | Construction | テスト可能な品質特性シナリオを定義する |

## 何が起こるか

aidlc-quality-agent が稼働すると、ビルド手順とテストスイートを生成し、実装されたコードに対して実行します。Build and Test では、プロジェクトのビルドシステムを動かし、unit テスト、integration テスト、そのプロジェクトに適した追加の種類のテストを実行します。合否の結果、カバレッジの指標、品質ゲートの状態を報告します。

Operation phase の Performance Validation では、負荷テストを設計・実行し、NFR の目標値（レイテンシのパーセンタイル、スループット、可用性）を検証して、目標と実測を比較する NFR 検証マトリクスを作成します。

## 協働の仕方

aidlc-quality-agent は、aidlc-product-agent から受け入れ基準付きのユーザーストーリーを、aidlc-architect-agent から NFR の目標値を、aidlc-developer-agent から実装済みコードを受け取ります。セキュリティテストの要件では aidlc-devsecops-agent と、CI への組み込みでは aidlc-pipeline-deploy-agent と協働します。テスト結果と性能ベースラインは aidlc-operations-agent に引き渡します。

## 主な原則

- 実装ではなく要件をテストする
- テストピラミッドに従う。高速な unit テストを多く、integration テストは少なめに、end-to-end テストは最小限に
- 欠陥が見つかったら、直す前にそれを再現するテストを書く
- テストは実行順や共有状態に依存してはならない
- カバレッジは目安であって目標ではない。意味のないアサーションによる100%より、よく考えたテストによる70%が勝る
