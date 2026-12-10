# はじめに

> [AI-DLC ドキュメント](../../docs/README.md) の一部 · **User Guide** · [Harness Engineer Guide](../../docs/harness-engineering/00-overview.md) · [Developer Reference](../../docs/reference/00-overview.md)

## AI-DLC とは

AI-DLC（AI-Driven Development Life Cycle）は、AI を活用したソフトウェア開発を、繰り返し可能で追跡可能な phase に構造化する方法論です。[AWS の AI-DLC 方法論](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/) を起源としています。このリポジトリは、harness に依存しない1つの core からそれをネイティブに実装しているため、普段使っている CLI harness（現時点では Claude Code、Kiro CLI、Kiro IDE、Codex CLI、Cursor、opencode、GitHub Copilot）の中で動きます。このガイドは harness に依存しない内容です。harness によって異なる点はその旨を記し、対応する harness の章を案内します（[ほかの harness で実行する](harnesses/README.md) を参照）。特に断りがない限り、例は Claude Code のものです。

呼び出しは1つのコマンドで行います。

```
/aidlc Build a REST API for inventory management
```

すると AI-DLC は、intent の把握から、要件、設計、実装、テスト、デプロイまでの構造化された workflow を案内します。すべての判断のポイントで、主導権はあなたにあります。

## 考え方: 少人数の mob と幅広い agent

AI-DLC は、何十もの狭い専門家（ウォーターフォールの引き継ぎの連鎖を再現してしまうやり方）ではなく、**11の幅広い能力を持つ agent** を使います。各 agent は複数の stage と phase に参加します。agent が stage をまたいで文脈を持ち続けるため、引き継ぎがなくなり、調整の負担が減ります。

これは、うまく機能する人間のチームの働き方と同じです。3〜5人の mob が1つの機能全体を受け持ち、それぞれが単一の狭い専門ではなく幅広いスキルを持ち寄ります。

## Orchestrator の仕組み<a id="how-the-orchestrator-works"></a>

AI-DLC の中核は単純なループです。決定論的な **engine** が次に何をするかを決め、**conductor**（`/aidlc` セッション、`SKILL.md`）がそれを実行してから、engine に次の一手を尋ねます。このループの中で、フレームワークは次のことを行います。

1. **stage ファイルを読む**: 5つの phase にわたる33の stage 定義があり、それぞれが入力、手順、出力、主担当 agent を指定します
2. **agent のペルソナを読み込む**: 専門 knowledge を持つドメイン専門家の視点（architect、developer、product manager など）を有効にします
3. **state と audit を管理する**: 進捗を `aidlc-state.md` で追跡し、トレーサビリティのためにすべての判断を intent の `audit/` shard に記録します
4. **stage のトポロジーに応じて委譲する**: 集中した自律作業や複数 agent の協働では、hub-and-spoke、pipeline、mob の形で subagent を派遣します
5. **承認ゲートを提示する**: Ideation 以降の各 stage の後に、あなたがレビューして承認するまで workflow は先に進みません（Construction では、定型的な checkpoint を止まらずに通すことを選べます）

routing（次の stage、どの scope、いつ止まるか）は engine が担い、実行の品質（stage をうまく進める、良い質問をする、判断すべきことをあなたに示す）は conductor が担います。ほとんどの stage は **inline** で実行されます。conductor が agent の視点を引き受け、会話の中であなたと直接作業します。4つの stage は派遣型のトポロジーを使います。Practices Discovery と Code Generation は `subagent` の hub、Reverse Engineering は `pipeline`、User Stories は `mob` として実行されます。トポロジー全体の内訳は、inline 29 / subagent 2 / pipeline 1 / mob 1 です。支援 agent は collaborators が on のときに参加します（既定で on にするのは `enterprise` だけです）。off の場合、これらの stage は主担当 agent だけで実行され、Reverse Engineering の pipeline は2段ではなく1段になります。アーキテクチャの全体は、Developer Reference の [Engine and Skill System](../../docs/reference/17-skill-system.md) を参照してください。

## このガイドの対象読者

このガイドは、ソフトウェアを作るために AI-DLC を **使う** すべての人向けです。

- **新しいユーザー**: [Getting Started](01-getting-started.md) から始め、[ガイド付きの Onboarding](onboarding.md)、[Workflow Profiles](workflow-profiles.md)、[Your First Workflow](02-your-first-workflow.md)、[Spaces and Intents](03-spaces-and-intents.md) の順に読んでください
- **日常的に使うユーザー**: [CLI Commands](12-cli-commands.md)、[Scopes, Depth, and Test Strategy](05-scopes-and-depth.md)、[Troubleshooting](15-troubleshooting.md) を参照してください
- **チームリード**: AI-DLC をチームの標準に合わせてカスタマイズするには、[Knowledge](08-knowledge.md) と [Rules and the Learning Loop](09-rules-and-the-learning-loop.md) を参照してください

AI-DLC の *振る舞い方* を作り替える（stage や agent の追加、scope の定義、rule や sensor の作成、team knowledge の追加。すべて設定で、コードは不要）には、[Harness Engineer Guide](../../docs/harness-engineering/00-overview.md) を参照してください。AI-DLC のコードベース自体を変更するには、[Developer Reference](../../docs/reference/00-overview.md) を参照してください。

## 主な数値

| 指標 | 値 |
|--------|-------|
| Phase | 5（Initialization、Ideation、Inception、Construction、Operation） |
| Stage | 33 |
| Agent | 計14: ドメイン専門家11、reviewer 2、composer |
| Scope | 11（enterprise から express まで、加えて workshop）+ あなたの言葉から agent が提案する計画 |
| Depth のレベル | 3（Minimal、Standard、Comprehensive） |
| Test strategy のレベル | 3（Minimal、Standard、Comprehensive） |
| Audit イベントの種類 | 145 |

## ガイドの構成

| 章 | 学べること |
|---------|------------------|
| [Getting Started](01-getting-started.md) | 前提条件、インストール、最初のヘルスチェック |
| [Onboarding: ガイド付きの最初の1週間](onboarding.md) | 初めてのチーム向けのメンタルモデルと、5回の実行で進む道筋 |
| [Workflow Profiles](workflow-profiles.md) | Classic、Express、そのほかの workflow の選択肢の解説 |
| [Your First Workflow](02-your-first-workflow.md) | 1回の実行全体の注釈付き解説 |
| [Vision Document の書き方](writing-inputs/vision-document-guide.md) と [Technical Environment Document の書き方](writing-inputs/technical-environment-guide.md) | 大きめの作業やワークショップの前に書く2つのメモ |
| [Spaces and Intents](03-spaces-and-intents.md) | workspace の構成: space と intent をまたいで多くの作業を進める |
| [Phases and Stages](04-phases-and-stages.md) | 5つの phase と33の stage の解説 |
| [Scopes, Depth, and Test Strategy](05-scopes-and-depth.md) | scope/depth/test strategy の選び方と上書きの方法 |
| [Interactive Composer](05-1-interactive-composer.md) | 任意の scope、設定、stage で作業を開始する `/aidlc` コマンドを生成する |
| [Agents](06-agents.md) | 14 agent の一覧: ドメイン専門家11、reviewer 2、composer |
| [Agent 詳細解説](agents/README.md) | agent ごとのリファレンス: 責務、stage、knowledge |
| [Interaction Modes](07-interaction-modes.md) | Guide Me / Edit File / Chat と承認ゲート |
| [Knowledge](08-knowledge.md) | 会社の標準の追加と、チーム文書のカタログ化 |
| [Rules and the Learning Loop](09-rules-and-the-learning-loop.md) | 自己学習する行動ルール |
| [State and Audit](10-state-and-audit.md) | 進捗と判断の追跡の仕組み |
| [Session Management](11-session-management.md) | resume、redo、jump、リカバリー、セッションレポートの skill |
| [CLI Commands](12-cli-commands.md) | 例を含む全フラグのリファレンス |
| [Customization](13-customization.md) | 設定、scope の構成、agent の調整 |
| [Artifacts Reference](14-artifacts-reference.md) | intent ごとの record dir（`aidlc/spaces/<space>/intents/<YYMMDD>-<label>/`）の解説 |
| [Troubleshooting](15-troubleshooting.md) | 症状から引く問題解決 |
| [Worked Examples](16-worked-examples.md) | bugfix と feature の一連の流れ |
| [Skills and Runner Commands](17-skills.md) | stage・scope の runner コマンド `/aidlc-*` と、独自の runner を作る方法 |
| [Install and Lifecycle](18-install-and-lifecycle.md) | native インストール、init、アップグレード、ロールバック、pin、オフラインパッケージ、アンインストール、プロジェクトからの AI-DLC の削除 |
| [Multi-Team Construction and Workshop Mode](workshop-mode.md) | clone や兄弟 worktree を使うチーム向けの claim、build、固定した merge-back、release、ワークショップの流れ |
| [ほかの harness で実行する](harnesses/README.md) | Kiro CLI、Kiro IDE、Codex CLI、Cursor、opencode、GitHub Copilot でのインストールと実行、および harness ごとの違い |
| [Glossary](glossary.md) | すべての用語の定義 |
