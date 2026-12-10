# Developer Agent

> **Agent 詳細解説** · [User Guide](../00-introduction.md) › [Agents](../06-agents.md) › [詳細解説](README.md) · 技術リファレンス: [developer-agent](../../../docs/reference/agents/developer-agent.md)

aidlc-developer-agent は、あなたのシニアソフトウェア開発者です。アーキテクチャ設計と unit の仕様を、本番品質のコードに落とし込みます。reverse engineering では詳細なコードスキャンを行い、その結果を aidlc-architect-agent が統合します。

aidlc-developer-agent は、Reverse Engineering のコードスキャンと Code Generation を主担当し、Inception の2つの ensemble の両方に派遣される協力者でもあります。Practices Discovery のハブアンドスポークではコードパターンの根拠を調べ、User Stories の mob では実装可能性の観点を提供します。Code Generation は、専念する subagent として実行されます。ビルドツール、パッケージマネージャー、テストコマンドの実行には Bash を使うことが想定されています。

Workspace Detection を含む Initialization は決定論的なツールとして実行され、aidlc-developer-agent は関与しません。

## 主担当の Stage

| Stage | Phase | 説明 |
|-------|-------|-------------|
| 2.1 Reverse Engineering (code scan) | Inception | architect が統合するための構造化された分析を生む詳細なコードスキャン。collaborators が off の場合は、9つの成果物も自分で書く |
| 3.5 Code Generation | Construction | 設計仕様から unit of work を実装する（unit ごと） |

## 支援する Stage

| Stage | Phase | 貢献内容 |
|-------|-------|-------------|
| 2.2 Practices Discovery | Inception | collaborators が on のとき、互いの内容を見ないコードパターン担当の spoke となり、自分の寄稿ファイルを書く |
| 2.4 User Stories | Inception | collaborators が on のとき、mob ensemble で実装可能性の観点を担い、自分の寄稿ファイルを書く |
| 3.1 Functional Design | Construction | API 契約とデータモデルへの意見 |
| 4.3 Deployment Execution | Operation | データベースマイグレーション |

## 何が起こるか

Code Generation の間、aidlc-developer-agent は subagent として動くため、直接やり取りすることはありません。進行状況の表示が出て、完了すると結果が表示されます。orchestrator がまずコード生成計画を提示して承認を求め、その後 subagent が各ステップを実装します。

アプリケーションコードは（intent の record dir ではなく）workspace root に直接書き込まれます。intent の record dir にある成果物 `code-summary.md` に、作成・変更された内容が記録されます。

## 協働の仕方

aidlc-developer-agent は、aidlc-architect-agent から unit の仕様と設計パターンを、aidlc-quality-agent からテスト要件を受け取ります。CDK/インフラの整合では aidlc-aws-platform-agent と、セキュアコーディングでは aidlc-devsecops-agent と協働します。コードスキャンの結果は統合のために aidlc-architect-agent に渡り、実装したコードはテストのために aidlc-quality-agent に引き渡されます。

## 主な原則

- 動作し、テストされた実装を届ける。Testing Contract にそのステップが含まれる場合（TDD、BDD、ATDD、custom）は、最初の生成の中でリファクタリングする
- プロジェクトの既存のパターンと規約に従う
- 読みやすくデバッグしやすいコードを書く。凝りすぎた抽象化は避ける
- 入力は早めに検証し、意味のあるエラーを投げ、例外を握りつぶさない
- 生成するすべての unit に、少なくとも happy path のテストを含める
- reverse engineering では、スキャンの徹底度が統合の品質を決める
