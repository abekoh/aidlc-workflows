# agent

AI-DLC には 14 の agent ペルソナが同梱されています。stage の作業を実行する 11 のドメインエキスパート、レビュー専用の 2 つの agent、adaptive-workflows の composer です。この章では、ドメイン agent から始めて、レビュアーと composer までの全員を説明します。

---

## 考え方: 少人数のモブと幅広い agent

何十もの狭い専門家（ウォーターフォールの引き継ぎの連鎖を再現してしまいます）ではなく、AI-DLC は **幅広い能力を持つ 11 の agent** を使い、各 agent が複数の stage と phase に参加します。

### なぜ 30 ではなく 11 なのか

人間のソフトウェアチームでは、3〜5 人のモブが、要件からデプロイまで機能全体を担当します。各人は複数の専門にまたがる幅広いスキルを持っています。AI-DLC はこのモデルを反映しています。

- **各 agent は多くのタスクにわたって 1 つのドメイン全体を担います。** aidlc-architect-agent は feasibility、domain design、units generation、contract design、functional design、NFR requirements、NFR design という、3 つの phase にわたる 7 つの stage を担当します。狭い専門家モデルでは、ほぼ同じ知識ベースを持つ 7 つの別々の agent が必要になります。

- **agent が少ないほど引き継ぎが減ります。** agent の境界はすべて、情報が失われうる地点です。同じ aidlc-architect-agent が Domain Design と Functional Design の両方を主導すれば、明示的な引き継ぎ成果物を必要とせず、自然に文脈を保持できます。

- **support の役割により、agent を増やさずに協働できます。** 「security-reviewer-agent」「compliance-reviewer-agent」「cost-reviewer-agent」を作る代わりに、aidlc-devsecops-agent と aidlc-compliance-agent が、他の agent が主導する stage に support agent として参加します。どう参加するかは、stage の `mode`、つまりコミュニケーションの形によって決まります。`inline` の stage では、conductor が自分の context で各 support agent のペルソナになります。`subagent`（hub-and-spoke）と `mob`（mesh）の stage では、各 support agent が独立した本物の協力者として派遣され、lead が統合するための自分の貢献ファイルを書きます（全員が書き、最終成果物は lead が責任を持ちます。user-stories が mob の代表例として同梱されています）。`pipeline`（chain）の stage では、各リンクが成果物を順に直接進め、各リターンが順序付きの完了の証拠として記録されます（同梱されている chain は reverse-engineering です）。どの形でも、委譲はすべて conductor が行います。agent が互いを呼び出すことはありません。

- **knowledge の読み込みは agent ごとです。** 各 agent は、方法論の knowledge を `.claude/knowledge/<agent-name>/` から、チームの knowledge を space レベルの `aidlc/spaces/<space>/knowledge/<agent-name>/`（チームが作成していれば）から読み込みます。agent が少ないほど、管理する knowledge ディレクトリが減り、矛盾する指針が生じる機会も減ります。

---

## agent の協働マップ

次の図は、workflow 中に agent がどう情報をやり取りするかを示します。実線の矢印は主な成果物の流れ、破線の矢印は助言やレビューの関係を表します。operations から product へのフィードバックループが、ライフサイクル全体を閉じます。

```mermaid
flowchart TD
    ORCH(["SKILL.md (Conductor)"])

    PA["aidlc-product-agent\n(Product Manager)"]
    DA["aidlc-design-agent\n(UX Designer)"]
    DLA["aidlc-delivery-agent\n(Delivery Manager)"]
    AA["aidlc-architect-agent\n(Solutions Architect)"]
    AWSA["aidlc-aws-platform-agent\n(AWS Platform)"]
    CA["aidlc-compliance-agent\n(Compliance)"]
    DSA["aidlc-devsecops-agent\n(DevSecOps)"]
    DEVA["aidlc-developer-agent\n(Developer)"]
    QA["aidlc-quality-agent\n(QA Engineer)"]
    PDA["aidlc-pipeline-deploy-agent\n(Pipeline & Deploy)"]
    OA["aidlc-operations-agent\n(SRE)"]

    ORCH -->|delegates| PA
    ORCH -->|delegates| DA
    ORCH -->|delegates| DLA
    ORCH -->|delegates| AA
    ORCH -->|delegates| AWSA
    ORCH -->|delegates| CA
    ORCH -->|delegates| DSA
    ORCH -->|delegates| DEVA
    ORCH -->|delegates| QA
    ORCH -->|delegates| PDA
    ORCH -->|delegates| OA

    PA -->|"requirements,\nstories, scope"| AA
    PA -->|"intent, scope"| DA
    PA -->|"prioritized backlog"| DLA
    AA -->|"architecture,\nunit specs"| DEVA
    AA -->|"NFR targets"| QA
    AA -->|"infra requirements"| AWSA
    DA -->|"mockups, UX specs"| DEVA
    DEVA -->|"code scan"| AA
    DEVA -->|"code artifacts"| QA
    QA -->|"test results,\nbug reports"| DEVA
    AWSA -->|"provisioned infra"| PDA
    DSA -->|"security review"| DEVA
    DSA -->|"security tests"| QA
    PDA -->|"deployed services"| OA
    CA -->|"compliance constraints"| AA
    DLA -->|"delivery plan"| DEVA
    OA ==>|"feedback loop:\noperational insights"| PA

    style ORCH fill:#e1bee7,stroke:#7b1fa2,color:#000
    style PA fill:#c8e6c9,stroke:#388e3c,color:#000
    style OA fill:#fce4ec,stroke:#c62828,color:#000
    style DEVA fill:#fff3e0,stroke:#e65100,color:#000
    style AA fill:#bbdefb,stroke:#1565c0,color:#000
```

<!-- Text fallback: The SKILL.md conductor delegates to all 11 agents. Key flows: aidlc-product-agent sends requirements/stories to aidlc-architect-agent, who sends specs to aidlc-developer-agent. aidlc-developer-agent sends code to aidlc-quality-agent, who sends test results back. aidlc-aws-platform-agent provisions infrastructure for aidlc-pipeline-deploy-agent, who deploys for aidlc-operations-agent. The feedback loop: aidlc-operations-agent sends operational insights back to aidlc-product-agent, closing the cycle. -->

---

## 11 のドメイン agent

> **同梱の agent が知っていることをカスタマイズしたい場合:** `.claude/agents/*.md` にある同梱の 14 の agent ファイルは編集しないでください。これらはフレームワークのファイルで、アップグレードで上書きされます。代わりに、会社の標準を space レベルの `aidlc/spaces/<space>/knowledge/<agent-name>/` に追加してください。手順全体は [Knowledge](08-knowledge.md) を参照してください。*新しい* agent が必要なチームは、必須の frontmatter を持つファイルを `.claude/agents/<slug>.md` に置けます。そのファイルは利用者のものです。[Contributing: Adding an Agent](../../docs/reference/11-contributing.md#adding-an-agent) を参照してください。harness 独自の subagent も同じディレクトリに置けます。AI-DLC のペルソナ用キー（`display_name`、`examples`、`tier`、`plugin`）を一つも持たず、`aidlc-` の接頭辞もないファイルは harness に任され、`aidlc doctor --verbose` が参考情報として一覧表示します。

以下の各 agent には **詳細ページ** があり、全責任、主導する stage と支援する stage、読み込む knowledge を説明しています。[agent 詳細の索引](agents/README.md) に 11 すべてが載っており、各 agent へのリンクはそれぞれの見出しの下にもあります。

### [aidlc-product-agent](agents/product-agent.md)

**ドメイン:** 要件、ユーザーストーリー、scope、市場調査

aidlc-product-agent は、プロダクトマネージャー兼ビジネスアナリストとして働きます。intent を捉え、市場調査を行い、scope を定め、要件を引き出し、ユーザーストーリーを作成します。Ideation と Inception の phase で最も活発な agent です。

- **主導:** intent-capture、market-research、scope-definition、requirements-analysis、user-stories
- **支援:** rough-mockups、approval-handoff、refined-mockups
- **特別なツール:** WebSearch（市場調査用）

### [aidlc-design-agent](agents/design-agent.md)

**ドメイン:** UX/UI デザイン、ワイヤーフレーム、インタラクションデザイン、アクセシビリティ

aidlc-design-agent は、ワイヤーフレーム、モックアップ、インタラクション仕様を作成します。利用者向けの機能では aidlc-product-agent と密に協働し、設計が実装可能であることを確かめるために aidlc-developer-agent と協働します。

- **主導:** rough-mockups、refined-mockups
- **支援:** user-stories、domain-design
- **特別なツール:** WebSearch（デザイン調査用）

### [aidlc-delivery-agent](agents/delivery-agent.md)

**ドメイン:** チーム編成、キャパシティ計画、デリバリーの順序付け

aidlc-delivery-agent は、エンジニアリングマネージャーとして働きます。チームのキャパシティを評価し、モブの構成を組み、デリバリーの順序を計画し、phase 間の引き継ぎを管理します。

- **主導:** team-formation、approval-handoff、delivery-planning
- **支援:** scope-definition、units-generation
- **特別なツール:** 共有の組以外はなし

### [aidlc-architect-agent](agents/architect-agent.md)

**ドメイン:** ドメイン設計、ドメインモデリング、NFR、コンポーネント分解

aidlc-architect-agent は、設計の中心的な権限者です。関与する stage の幅が最も広く（3 つの phase にわたる 10 stage）、判断力を要する他の 7 つの agent（product、design、developer、quality、devsecops、compliance、aws-platform）とともに `judgment` tier を持ちます。モデルの方針が記録されていない場合、judgment の agent はセッションのモデルと effort を引き継ぎます。delivery、pipeline-deploy、operations は、出力の中心が計画、CI/CD の YAML、runbook の雛形であるため `templated` tier を持ちます。同梱の基準でもこれらは引き継ぎます。reviewer tier は、Claude Code では Sonnet の medium effort を使い、Codex と opencode ではセッションのモデルを引き継いで medium の reasoning effort を適用します。ウィザードの既定である `balanced` preset は、3 つのグループすべてに対する明示的な effort の上書きで、モデルを変えずにそれぞれを medium にします。Kiro CLI では対話セッション全体に 1 つの effort を設定します。Kiro IDE、Cursor、Copilot はグループごとの effort の調整を表現できないため、ウィザードはそこでは preset を記録しません。[Model Policy](18-install-and-lifecycle.md#model-policy) を参照してください。

- **主導:** feasibility、domain-design、units-generation、contract-design、functional-design、nfr-requirements、nfr-design
- **支援:** intent-capture、reverse-engineering（synthesis）、delivery-planning

### [aidlc-aws-platform-agent](agents/aws-platform-agent.md)

**ドメイン:** AWS インフラ、CDK/CloudFormation、コスト最適化

aidlc-aws-platform-agent は、インフラを設計し、環境をプロビジョニングし、コストを最適化します。AWS CLI と CDK のコマンドを実行するための Bash アクセスを持ちます。

- **主導:** infrastructure-design、environment-provisioning
- **支援:** feasibility、domain-design、contract-design、nfr-design、feedback-optimization
- **特別なツール:** Bash（`aws`、`cdk` コマンド用）

### [aidlc-compliance-agent](agents/compliance-agent.md)

**ドメイン:** 規制のスキャン、データ分類、リスク評価

aidlc-compliance-agent は、純粋に助言の立場で働き、主導する stage はありません。他の agent、特に aidlc-architect-agent と aidlc-devsecops-agent が主導する stage に、規制上の制約を提供します。

- **主導:** なし（支援のみ）
- **支援:** feasibility、nfr-requirements、infrastructure-design、environment-provisioning
- **特別なツール:** WebSearch（規制調査用）

### [aidlc-devsecops-agent](agents/devsecops-agent.md)

**ドメイン:** 脅威モデリング、セキュリティスキャン、DevSecOps パイプライン

aidlc-devsecops-agent は、設計をセキュリティの観点でレビューし、セキュリティ要件を定義し、CI/CD パイプラインにセキュリティを組み込みます。aidlc-compliance-agent と同じく、支援の役割で働きます。

- **主導:** なし（支援のみ）
- **支援:** practices-discovery、nfr-requirements、infrastructure-design、build-and-test、environment-provisioning
- **特別なツール:** Bash（セキュリティスキャン用）

### [aidlc-developer-agent](agents/developer-agent.md)

**ドメイン:** コード実装、コード分析、データモデリング

aidlc-developer-agent は、Inception の reverse engineering から Operation のデプロイ支援まで、3 つの phase にまたがります。既存のコードベースをスキャンし、実装コードを生成します。

- **主導:** reverse-engineering（code scan）、code-generation
- **支援:** practices-discovery、user-stories、functional-design、deployment-execution

workspace の検出（workspace-detection）は、以前は aidlc-developer-agent の subagent でした。現在は `aidlc-utility intent-create` の中で、ファイルとマニフェストのルールベースの検出により決定論的に実行されます。
- **特別なツール:** Bash（ビルドと実行のコマンド用）

### [aidlc-quality-agent](agents/quality-agent.md)

**ドメイン:** test strategy、テスト生成、性能検証

aidlc-quality-agent は、test strategy を定め、テストスイートを生成し、品質ゲートを検証し、性能テストを実行します。

- **主導:** build-and-test、performance-validation
- **支援:** practices-discovery、user-stories、nfr-requirements
- **特別なツール:** Bash（テスト実行用）

### [aidlc-pipeline-deploy-agent](agents/pipeline-deploy-agent.md)

**ドメイン:** CI/CD パイプライン、デプロイ戦略、リリースの実行

aidlc-pipeline-deploy-agent は、CI/CD パイプラインを設定し、デプロイ戦略を計画し、ロールバック機能を備えたリリースを実行します。

- **主導:** practices-discovery、ci-pipeline、deployment-pipeline、deployment-execution
- **支援:** なし
- **特別なツール:** Bash（パイプラインとデプロイのコマンド用）

### [aidlc-operations-agent](agents/operations-agent.md)

**ドメイン:** オブザーバビリティ、インシデント対応、SLO の追跡、フィードバックループ

aidlc-operations-agent は、監視を構築し、インシデント対応手順を定め、次の反復のために運用上の知見を aidlc-product-agent に返してライフサイクルのループを閉じます。

- **主導:** observability-setup、incident-response、feedback-optimization
- **支援:** なし
- **特別なツール:** Bash（オブザーバビリティと監視のコマンド用）

---

## phase への参加

この表は、どの agent がどの phase で活動し、lead（L）と support（S）のどちらを務めるかを示します。

| agent | Phase 0 | Phase 1 | Phase 2 | Phase 3 | Phase 4 |
|-------|---------|---------|---------|---------|---------|
| aidlc-product-agent | — | L (intent-capture, market-research, scope-definition), S (rough-mockups, approval-handoff) | L (requirements-analysis, user-stories), S (refined-mockups) | — | — |
| aidlc-design-agent | — | L (rough-mockups) | L (refined-mockups), S (user-stories, domain-design) | — | — |
| aidlc-delivery-agent | — | L (team-formation, approval-handoff), S (scope-definition) | L (delivery-planning), S (units-generation) | — | — |
| aidlc-architect-agent | — | L (feasibility), S (intent-capture) | L (domain-design, units-generation, contract-design), S (reverse-engineering, delivery-planning) | L (functional-design, nfr-requirements, nfr-design) | — |
| aidlc-aws-platform-agent | — | S (feasibility) | S (domain-design, contract-design) | L (infrastructure-design), S (nfr-design) | L (environment-provisioning), S (feedback-optimization) |
| aidlc-compliance-agent | — | S (feasibility) | — | S (nfr-requirements, infrastructure-design) | S (environment-provisioning) |
| aidlc-devsecops-agent | — | — | S (practices-discovery) | S (nfr-requirements, infrastructure-design, build-and-test) | S (environment-provisioning) |
| aidlc-developer-agent | — | — | L (reverse-engineering), S (practices-discovery, user-stories) | L (code-generation), S (functional-design) | S (deployment-execution) |
| aidlc-quality-agent | — | — | S (practices-discovery, user-stories) | L (build-and-test), S (nfr-requirements) | L (performance-validation) |
| aidlc-pipeline-deploy-agent | — | — | L (practices-discovery) | L (ci-pipeline) | L (deployment-pipeline, deployment-execution) |
| aidlc-operations-agent | — | — | — | — | L (observability-setup, incident-response, feedback-optimization) |

### 注目点

- **aidlc-architect-agent** は関与の幅が最も広い agent です（3 つの phase にわたる 10 stage）。判断力を要する他の 7 つの agent と同じく `judgment` tier を持ちます（セッションのモデルと effort を引き継ぎます）。`templated` tier を持つのは **aidlc-delivery-agent**、**aidlc-pipeline-deploy-agent**、**aidlc-operations-agent** だけです
- **aidlc-developer-agent** は Inception、Construction、Operation の 3 つの phase にまたがります
- **aidlc-compliance-agent** と **aidlc-devsecops-agent** は純粋に支援の役割で働き、他の agent が主導する stage に参加します
- **aidlc-operations-agent** は、知見を aidlc-product-agent に返してライフサイクルのループを閉じます

---

## agent のツールアクセス

Claude Code では、すべての agent が **セッションの全ツールセット** とプロビジョニングされた MCP ツールを引き継ぎ、`disallowedTools: Task` で入れ子の委譲を禁止します。他の harness は同じ境界をネイティブのツールポリシーで実現します。Kiro の委譲の許可リストは `subagent` を省き、投影される agent の Markdown は、サポートされない Claude のキーを持ちません。次の表は、各ペルソナが作業で使うことを *想定している* ツールを記録したもので、agent ごとの許可ではありません。

| ツール | 使うことが想定される agent |
|------|-------------|
| Read, Edit, Write, Glob, Grep, AskUserQuestion | 14 の全 agent |
| Bash | aidlc-aws-platform-agent, aidlc-devsecops-agent, aidlc-developer-agent, aidlc-quality-agent, aidlc-pipeline-deploy-agent, aidlc-operations-agent |
| WebSearch | aidlc-product-agent, aidlc-design-agent, aidlc-compliance-agent |
| Task / ネイティブの委譲ツール | なし（各 harness の投影される agent ポリシーで禁止） |

Claude のペルソナを制限するには、frontmatter に任意の `tools:` 許可リストを追加します。ただしそうすると、完全修飾の `mcp__<server>__<tool>` id も列挙しない限り、引き継がれる MCP アクセスが失われます。他の harness は、それぞれのネイティブの agent 設定を使います。

### MCP サーバーは agent ごとではなく共有

上の表は、各ペルソナが使うことを想定する組み込みツールを示しています。実際には、すべての agent がその全部を引き継ぎます。MCP サーバーも同じ「全部引き継ぐ」モデルに従います。この実装は、プロジェクトルート（`.claude/` の隣）の `.mcp.json` で一度だけ宣言し、Claude Code がセッションにプロビジョニングして、すべての agent がその全部を引き継ぎます。agent ごとの許可はありません。14 の各 agent は、追加の設定なしで宣言されたすべてのサーバー（`context7` と 4 つの AWS サーバー）に到達できます。認証情報のないサーバーは、妨げになるのではなく、単に利用できないだけです。特定の agent をサーバーに到達させないようにするには、その agent の `tools:` 許可リストを、残すべき完全修飾の `mcp__<server>__<tool>` id（たとえば `mcp__context7__<tool>`）に絞ります。この実装は現在、そのような制限を同梱していません。

サーバーのレジストリと認証情報は [Getting Started](01-getting-started.md) を、MCP が Claude Code のネイティブのツールモデルにどう対応するかは [Harness Primitives Mapping](../../docs/reference/14-claude-features.md#mcp-servers) を参照してください。

---

## レビュアー agent

11 のドメインエキスパート agent に加えて、AI-DLC には **2 つの品質ゲートのレビュアー
agent** が同梱されています。これらは成果物を作りません。builder が作ったものをレビューして
異議を唱え、ゲートで顧客（またはレビュー委員会）の立場を代表します。

| レビュアー | レビュー対象 | tier |
|----------|---------|------|
| `aidlc-product-lead-agent` | 要件、ユーザーストーリー、UX/モックアップの成果物。完全性、ビジネスとの整合、テスト可能性 | balanced |
| `aidlc-architecture-reviewer-agent` | 技術設計の成果物。健全性、実装可能性、壊れた相互参照、達成不可能な NFR の目標 | balanced |

## composer agent

どちらのグループにも属さない agent がもう 1 つあります。adaptive-workflows の composer である `aidlc-composer-agent` です。conductor は compose の依頼（`/aidlc compose`、cold start 時の compose の提案、`--report`、`--new-scope`）でこれを派遣します。タスクの実装エントロピー（5 つの要素: intent の曖昧さ、構造的な不確実性、検証のエントロピー、リスク、未解決の前提。設定されていれば CodeKB MCP の分析、そうでなければ workspace のスキャンに基づく）を推定し、スコアの内訳と stage ごとの根拠を添えて、最小限で実行可能な EXECUTE/SKIP の grid を提案します。ゲートであなたが承認した後にだけ、その作業の plan が作成されるか（front/report。composer は scope ファイルを書かず、engine はあなたが依頼した場合にだけ plan を scope として保存します）、未実行の stage の切り替えが決定論的な `recompose` 動詞で適用されます（in-flight）。このペルソナは、エントロピーのプロファイルに照らして、含める理由と含めない理由の両方を示します。すべての EXECUTE はそれが減らす要素を挙げ、すべての SKIP はすでにそれをカバーしているものを挙げます。背骨（core、検証、要となる discovery の stage）を切ることは、危険な失敗として扱います。[Scopes and Depth - The Adaptive Composer](05-scopes-and-depth.md#the-adaptive-composer) を参照してください。

レビュアーは、stage が `reviewer:` フィールドを宣言している場合にだけ起動します。現在、product
lead は `intent-capture`、`rough-mockups`、`refined-mockups`、
`requirements-analysis`、`user-stories` をレビューし、architecture reviewer は
`domain-design`、`units-generation`、`contract-design`、`functional-design`、
`nfr-requirements`、`nfr-design`、`infrastructure-design`、`code-generation` をレビューします。

**レビュアーの手順。** stage の本体が成果物を作った後、learnings の儀式と承認ゲートの前に、
conductor は指定されたレビュアーを **別の sub-agent** として呼び出します。レビュアーは
stage の定義、Q&A、成果物を読み（builder の `memory.md` や plan は読みません。独立した
判断を形成するためです）、conductor が指定するレビューファイルに自分のレビュー
（**READY** または **NOT-READY** の判定と、変化の報告: 再確認した以前の指摘と
新しい指摘）を書きます。指摘の一覧は engine が管理します。engine が ID を割り当て、
あなたの判断をそのとおりに保持し、レビュアーに書かせることはありません。
レビュアーは、レビューする成果物を編集しません。engine はレビューを、intent の
`.aidlc-engine/reviews/` ディレクトリ下のフレームワーク所有の記録として記録し、
その時点の完全な指摘一覧を含む人間向けの読みやすいコピーを、レビュー対象の成果物の隣の
`<stage dir>/reviews/review-NN.md` に書き、成果物が変化した判定は拒否します。判定の扱い方は、stage のレビュー class によって異なります。

- **Advisory**（人間がゲートする ideation/inception の文章系の stage）: 判定にかかわらず、
  通常の流れでのレビューは 1 回です。engine の指摘一覧は、判断の材料として承認ゲートに
  表示されます。あなたがそれを仕分けし、ゲートでの Request Changes（変更の依頼）が、指摘を
  改訂に変える手段です。後の出力の書き込みが最終の receipt を無効にした場合は、
  上限付きの回復要求が次の序数で 1 回実行されます。
- **Adversarial**（Construction の設計・構築の stage）: NOT-READY の場合、builder が
  指摘に対応するために再実行し、レビュアーが再確認します。最大
  `reviewer_max_iterations` 回（既定は 2、engine が強制）繰り返します。上限後も指摘が
  残る場合、workflow は未解決の指摘を明記して承認ゲートに進みます。

stage のレビューの回数を使い切り、最後のレビューの後にレビュー対象の作業が
変わった場合（たとえば別のアプローチを取った場合）、承認時に一度だけ
「Do you want me to have the new approach checked before you
decide?」（決める前に新しいアプローチを確認させますか）と尋ねます。yes と答えれば、
回数を超えてレビューが再実行され、その後で承認が求められます。approve と答えれば、
そのまま承認されます。

レビュアーには厳格なターン予算もあります。ペルソナの frontmatter に書かれた
`maxTurns: 60` で、Claude Code ではネイティブに強制され、opencode では agent ごとの
`steps: 60` に投影されます。その他ではペルソナの文章として同梱されます。レビューが
使える判定なしで戻った場合、つまりレビューファイルがないか、正規の READY / NOT-READY の
行がちょうど 1 つではない場合（上限到達、クラッシュ、途中で切れたレビュアー）、
conductor は同じレビューを一度だけ再派遣します。2 回目も不完全なら NOT-READY として
記録され、ゲートには「The review did not
finish, so there is no review result to rely on.」（レビューが完了しなかったため、頼れるレビュー結果がありません）という指摘が表示されます
（レビュアーの返答に理由があれば、続けて示されます）。これにより、黙った打ち切りは、
判定の欠落ではなく、ゲートで目に見える指摘になります。その結果はどのレビュアーのものでもありません。
レビューが完了しなかったことが伝えられ、あなたの承認はそのように記録されます。自分で
レビューを止めて望むことを伝えた場合、conductor は独断で再試行しません。まず次のステップを
確認し、依頼されたことを行います。要求ごとに新しいレビュースロットが開くため、改訂前の
古いレビューが新しい作業をカバーしていると誤読されることはありません。以前のリリースが
成果物内の `## Review` セクションとして記録したレビューは、次のレビューが置き換えるまで、
ゲートで読めます。

scope は class に上限を設けられます（`bugfix`、`poc`、`classic`、`workshop` は
すべての stage を advisory に制限し、`express` はレビューをなしに制限します）。また
`/aidlc --review <class>` は実行ごとに上限を設けます。swarm が構築する Unit のレビューは
stage 自体の class を保ち、どちらの上限もそこには適用されません。いずれの場合も、
レビュアーがブロックすることはありません。最終的な決定権は常に人間にあります。

（重要: 示されているとおり、バッククォート内の素の agent 名を使ってください。Markdown リンクにしないでください。agent ごとのレビュアーのドキュメントページはまだ存在しません。）

---

## 次のステップ

- [Phases and Stages](04-phases-and-stages.md) — stage の流れ全体の中で agent を見る
- [Knowledge](08-knowledge.md) — agent が方法論とチームの knowledge を読み込む仕組み
- [Rules and the Learning Loop](09-rules-and-the-learning-loop.md) — agent の振る舞いを制約する振る舞いの rule
- [Glossary](glossary.md) — 用語のリファレンス
