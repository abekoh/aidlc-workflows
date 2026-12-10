# Phases と Stages

AI-DLC のライフサイクルは、33 の stage を含む 5 つの phase で構成されます。この章では各 phase を説明し、その stage を一覧して、つながりを示します。

> **harness についての注。** このガイドが説明する method（phase、stage、agent、gate）は、
> すべての harness で同一です。harness によって仕組みが異なる点（gate の表示方法、subagent の
> 振り分け方、設定の場所）は明記し、お使いの harness の章に表でまとめています。
> [ほかの harness での実行](harnesses/README.md)を参照してください。特に断りがない限り、
> ここの例は Claude Code を使います。

---

## ライフサイクルの概要

```mermaid
graph LR
    subgraph INITIALIZATION["INITIALIZATION (0.1-0.3)"]
        Z1["Workspace Scaffold"]
        Z4["State Init"]
        Z1 -.->|"3 stages"| Z4
    end

    subgraph IDEATION["IDEATION (1.1-1.7)"]
        I1["Intent Capture"]
        I7["Approval & Handoff"]
        I1 -.->|"7 stages"| I7
    end

    subgraph INCEPTION["INCEPTION (2.1-2.9)"]
        N1["Reverse Engineering"]
        N7["Delivery Planning"]
        N1 -.->|"9 stages"| N7
    end

    subgraph CONSTRUCTION["CONSTRUCTION (3.1-3.7)"]
        C1["Functional Design"]
        C7["CI Pipeline"]
        C1 -.->|"3.1–3.5 per Unit in the recorded order; 3.6–3.7 once after all Units"| C7
    end

    subgraph OPERATION["OPERATION (4.1-4.7)"]
        O1["Deployment Pipeline"]
        O7["Feedback & Optimization"]
        O1 -.->|"7 stages"| O7
    end

    Z4 -->|"auto-proceed"| I1
    I7 -->|"Verification Gate 1"| N1
    N7 -->|"Verification Gate 2"| C1
    C7 -->|"Verification Gate 3"| O1
    O7 -.->|"Feedback Loop"| I1

    style INITIALIZATION fill:#f3e5f5,stroke:#9c27b0,color:#000
    style IDEATION fill:#e8f5e9,stroke:#4caf50,color:#000
    style INCEPTION fill:#e3f2fd,stroke:#2196f3,color:#000
    style CONSTRUCTION fill:#fff3e0,stroke:#ff9800,color:#000
    style OPERATION fill:#fce4ec,stroke:#e91e63,color:#000
```

<!-- Text fallback: Linear flow: INITIALIZATION (0.1-0.3) auto-proceeds to IDEATION (1.1-1.7), which passes through Verification Gate 1 to INCEPTION (2.1-2.9), through Verification Gate 2 to CONSTRUCTION (3.1-3.7), through Verification Gate 3 to OPERATION (4.1-4.7). A feedback loop returns from 4.7 back to 1.1. -->

phase は順に実行されます。各 phase の境界（Initialization → Ideation を除く）では、**verification gate** が自動のトレーサビリティ検査を実行し、下流の stage がそれを土台にする前に、欠けたリンク、孤立した成果物、不整合を検出します。

### 順番に実行されるものと、並行して実行されるもの<a id="what-runs-in-order-and-what-runs-in-parallel"></a>

**stage は 1 つずつ順に実行されます。** stage が完了すると、engine はライフサイクルの順で、scope が実行し、まだ完了も省略もされていない次の stage に進みます（Construction は下記のとおり Unit ごとに stage を繰り返します）。1 つの workflow 内では、前の phase の stage が開いている間に後の phase が始まることはありません。

- それでも先に進むには、ジャンプします。`/aidlc --stage <name>` または `/aidlc --phase <name>` です。飛び越した stage は skipped（`[S]`）とマークされ、後で自動的に実行されることはありません。前の stage に戻ると、その stage と、plan 内のそれ以降のすべての stage が再び開きます。ファイルは残り、以前のファイルを見つけた再オープン stage は、保持するか、修正するか、最初からやり直すかを尋ねます。[stage の省略と移動](07-interaction-modes.md#skipping-and-navigating-stages)を参照してください。
- workflow を動かさずに 1 つの stage を実行するには、`/aidlc --stage <name> --single` を使います。その stage の成果物を書き、workflow の gate なしで停止します。workflow は元の位置のままです。作業にその stage のファイルがすでにある場合は、先に記録の `archive/` フォルダーにコピーを残し、場所を 1 行で知らせます。

**Construction は Unit ごとに stage を繰り返します。** 進め方は次の 2 つのどちらかです。

- **Unit-major**（Unit を持ちソースを生成する、新しい単独の作業のデフォルト）: 1 つの Unit が設計 stage と Code Generation を通過してから、次の Unit が最初の設計 stage から始まります。各 Unit は検証付きの Unit チェックポイントで承認します。チームのブロッキング検査は、その Unit 自身のファイルに対してチェックポイントで実行されるので、失敗した検査は、次の Unit がその上に構築される前にそこで提示されます（修正するか、その Unit について上書きします）。そのファイルと検査の設定が変わらない限り、最後に再検査されることはありません。最後の Unit の後に続く stage gate は、記録上の手続きとして残ります。古いものなど Unit チェックポイントのない workflow では、代わりにそれらの stage の承認について質問が 1 つ出ます。Approve 1 回ですべてを承認し、変更依頼はどれも承認しません。1 つの Unit の stage への変更（「beta の NFR design で、失敗した呼び出しはキュー経由で再試行して」）は、あなたの言葉に基づいて、その Unit についてのみ、その stage とそれ以降をやり直します。ほかの Unit には何も尋ねず、1 つの質問が一度だけ戻ってきます。[Construction がこのように動く理由](#why-construction-works-the-way-it-does)を参照してください。
- **Stage-major**: すべての Unit が 1 つの stage を通過してから次の stage が始まり、その stage の gate は最後の Unit の後に 1 回だけ来ます。walking skeleton がオンの場合も、最初の Unit はほかの Unit が始まる前に Code Generation を含むすべての stage を通過します。

**並行して実行できるもの**（stage 内、または Construction の Unit 間）:

- **Construction の Unit。** `Construction Execution: swarm` の stage-major の進め方では、依存先が完了した Unit が 1 つの batch でまとめて構築され、1 つの batch チェックポイントを共有します。Unit-major は直列のままです。[Unit の並列 batch](#parallel-unit-batches) を参照してください。
- **Unit ごとの設計パス。** stage-major の進め方では、設計 stage が互いに依存しない Unit のまとまり（wave）を提示することがあります。各 Unit の質問はまず Unit ごとに順にチャットで尋ね、その後あなたの回答をもとに Unit を並行して設計します。
- **チームモードの人。** `Unit Ownership: team` では、各人が Unit を claim し、自分のチェックアウトで他の人と同時に構築します。各チェックアウトは自分の位置を保つので、2 人が同時に別々の Construction stage にいることもあります。claim は、その Unit の依存先と、必要な walking skeleton が完了するまで拒否されます。
- **stage 内の agent。** User Stories（2.4）は mob で、design、developer、quality の agent が同時に貢献します。Practices Discovery（2.2）は inspector が草案を独立して確認します。harness が並列に振り分けられる場合、agent と設計の wave は同時に実行され、できない harness では同じ brief で順に実行されます。[stage の実行モード一覧](#stage-execution-modes-reference)を参照してください。

**必ず止まる場所と、設定で変わるもの。**

- Initialization を除き、scope が実行するすべての stage は承認ゲートで終わります。どの stage を実行するかは scope が決め、省略する stage に gate はありません。Construction では、上記の進め方によって Unit ごとに承認するか stage ごとに承認するかが決まります。チームモードでは、claim 時に選ぶ gate のリズム（`per-stage` または `unit-end`）がレビューの位置を決めます。[複数チームでの Construction](workshop-mode.md) を参照してください。
- Construction で **Continue automatically** を選ぶと、通常の完了チェックポイントは省かれます。それでも Plan Approval（その作業で plan 承認がオフでない限り）、有効な summary confirmation、検証コマンドの選択、skeleton の承認、すべての失敗は提示されます。
- ceremony のスイッチは、名前が示すものだけを取り除きます。sensor、learnings、summary confirmation、plan approval、collaborators（stage が呼び込む支援 agent）です。[ceremony スイッチ](13-customization.md#ceremony-switches)を参照してください。Guard Policy は guard がどれだけ強く適用されるかを変えるもので、表示される gate は変えません。
- あなたに提示された gate の承認には、あなたからの実際のメッセージが必要です。scope、作業ごとの設定、Guard Policy のいずれもこれを下げません。下げるのは `AIDLC_SKIP_HUMAN_PRESENCE_GUARD=1` だけで、マシン全体に設定するか `aidlc config flags --bypass` で記録します。オフの間は AI-DLC が知らせます。自動実行を選んだチェックポイントは、尋ねずに記録されます。

**後の stage が前の stage にどう依存するか。** 各 stage は、読む成果物（`consumes`）と書く成果物（`produces`）を宣言します。engine は stage に必要なパスを渡します。必須の入力がない場合、それが想定どおりか（作る stage が scope にない）、本当の欠落か（ジャンプで飛ばした stage など）が stage に伝えられます。想定どおりの欠落では、stage はファイルをでっち上げず、存在するものから作業します。本当の欠落はあなたに提起されるので、ファイルを作る stage を実行するか、自分でファイルを置けます。各 phase の境界の verification gate が、phase 間のリンクが保たれていることを検査します。

---

## Phase 0: Initialization

**目的:** workspace を立ち上げます。intent の record dir を作成し、workspace を検出し、state を初期化します。ウェルカムメッセージは、`settings.json` の `companyAnnouncements` エントリーによってセッション開始時に表示されます（stage ではありません）。

Initialization の stage は承認ゲートなしで**自動的に**実行されます。3 つすべてが、1 秒もかからずに完了する 1 回の決定論的なツール呼び出し（`aidlc-utility intent-create`）の中で実行されます。

| # | Stage | Lead | 主な成果物 | 条件 |
|---|-------|------|---------------|-----------|
| 0.1 | Workspace Scaffold | orchestrator | 最初の intent の record dir（`aidlc/spaces/<space>/intents/<YYMMDD>-<label>/`） | ALWAYS |
| 0.2 | Workspace Detection | orchestrator | `aidlc-state.md`（workspace の state） | ALWAYS |
| 0.3 | State Initialization | orchestrator | `aidlc-state.md`、`audit/` のシャード | ALWAYS |

**実行に関する注:**
- 3 つの stage はすべて `aidlc-utility intent-create` の中で inline に実行されます。LLM の subagent への委任も、stage ごとのプロンプトもありません。
- workspace の検出はルールベースのスキャナー（ファイル拡張子、既知の設定ファイル名、パッケージマニフェスト）です。
- この phase ではユーザーの操作は不要です。

---

## Phase 1: Ideation

**目的:** 取り組みを検証します。intent を捉え、実現可能性を評価し、scope を定義し、チームを編成して、進める承認を得ます。

```mermaid
flowchart TD
    S11["1.1 Intent Capture & Framing\n(aidlc-product-agent)"]
    S12["1.2 Market Research\n(aidlc-product-agent)"]
    S13["1.3 Feasibility & Constraints\n(aidlc-architect-agent)"]
    S14["1.4 Scope Definition\n(aidlc-product-agent)"]
    S15["1.5 Team Formation\n(aidlc-delivery-agent)"]
    S16["1.6 Rough Mockups\n(aidlc-design-agent)"]
    S17["1.7 Approval & Handoff\n(aidlc-delivery-agent)"]
    VG1{{"Verification Gate:\nIdeation → Inception"}}

    S11 ==>|ALWAYS| S12
    S11 -.->|"mvp: no Market Research"| S13
    S12 -.->|CONDITIONAL| S13
    S12 -.->|"skip if no\nfeasibility needed"| S14
    S13 -.->|CONDITIONAL| S14
    S14 ==>|ALWAYS| S15
    S14 -.->|"mvp: no Team Formation"| S16
    S15 -.->|CONDITIONAL| S16
    S15 -.->|"skip if no UI"| S17
    S16 -.->|CONDITIONAL| S17
    S17 ==>|ALWAYS| VG1

    style S11 fill:#c8e6c9,stroke:#388e3c,color:#000
    style S14 fill:#c8e6c9,stroke:#388e3c,color:#000
    style S17 fill:#c8e6c9,stroke:#388e3c,color:#000
    style S12 fill:#fff9c4,stroke:#f9a825,color:#000
    style S13 fill:#fff9c4,stroke:#f9a825,color:#000
    style S15 fill:#fff9c4,stroke:#f9a825,color:#000
    style S16 fill:#fff9c4,stroke:#f9a825,color:#000
    style VG1 fill:#ef9a9a,stroke:#c62828,color:#000
```

<!-- Text fallback: 1.1 Intent Capture (ALWAYS) flows to 1.2 Market Research (CONDITIONAL); mvp goes from 1.1 to 1.3. 1.2 flows to 1.3 Feasibility (CONDITIONAL) or to 1.4. 1.3 flows to 1.4 Scope Definition (ALWAYS). 1.4 flows to 1.5 Team Formation (CONDITIONAL); mvp goes from 1.4 to 1.6. 1.5 flows to 1.6 Rough Mockups (CONDITIONAL, skip if no UI) or to 1.7. 1.6 flows to 1.7 Approval & Handoff (ALWAYS), then Verification Gate 1. poc leaves Ideation after 1.1, mvp after 1.6, and the other plans except enterprise and feature skip Ideation. -->

| # | Stage | Lead | 支援 | 主な成果物 | 条件 |
|---|-------|------|-----------|---------------|-----------|
| 1.1 | Intent Capture & Framing | aidlc-product-agent | aidlc-architect-agent | Intent statement、stakeholder map | ALWAYS |
| 1.2 | Market Research | aidlc-product-agent | — | 競合分析、build-vs-buy | CONDITIONAL |
| 1.3 | Feasibility & Constraints | aidlc-architect-agent | aidlc-aws-platform-agent、aidlc-compliance-agent | 実現可能性評価、制約一覧、RAID log | CONDITIONAL |
| 1.4 | Scope Definition | aidlc-product-agent | aidlc-delivery-agent | Scope 定義、intent backlog | ALWAYS |
| 1.5 | Team Formation | aidlc-delivery-agent | — | チーム評価、mob 構成計画 | CONDITIONAL |
| 1.6 | Rough Mockups | aidlc-design-agent | aidlc-product-agent | ワイヤーフレーム、ユーザーフロー | CONDITIONAL |
| 1.7 | Approval & Handoff | aidlc-delivery-agent | aidlc-product-agent | Initiative brief、decision log | ALWAYS |

そもそも Ideation に入る plan は次のとおりです。`enterprise` と `feature` は 7 つの stage すべてを実行し、`mvp` は Intent Capture、Feasibility & Constraints、Scope Definition、Rough Mockups を実行し、`poc` は Intent Capture だけを実行して、ほかの plan はすべて Ideation を省略します。

**stage の色:** 緑 = ALWAYS（選択した scope が含む限り必ず実行）。黄 = CONDITIONAL（scope、プロジェクトの種類、plan によって省略されることがある）。scope ごとの正確な stage の構成は、[Stage と Scope の対応表](05-scopes-and-depth.md#stage-by-scope-matrix)を参照してください。

Intent Capture は、最初の説明、workflow が選んだ scope、使用した memory の rule を
質問ファイルに記録します。intent statement と stakeholder map の主張には
情報源タグがインラインで付き、両方の成果物は仮定と未解決の質問を明示します。
残す仮定は、Product Lead の reviewer と承認ゲートが実行される前に、明示的な確認が
必要です。

---

## Phase 2: Inception

**目的:** 要件を詳細化します。コードベースを分析し、要件を引き出し、アーキテクチャを設計し、作業単位に分解し、デリバリーを計画します。

```mermaid
flowchart TD
    S21{{"`**2.1 Reverse Engineering**<br/>    (aidlc-developer-agent + aidlc-architect-agent)<br/>    pipeline: 2-link`"}}
    S2P["2.2 Practices Discovery\n(aidlc-pipeline-deploy-agent)"]
    S22["2.3 Requirements Analysis\n(aidlc-product-agent)"]
    S23["2.4 User Stories\n(aidlc-product-agent)"]
    S24["2.5 Refined Mockups\n(aidlc-design-agent)"]
    S25["2.6 Domain Design\n(aidlc-architect-agent)"]
    S26["2.7 Units Generation\n(aidlc-architect-agent)"]
    S2C["2.8 Contract Design\n(aidlc-architect-agent)"]
    S27["2.9 Delivery Planning\n(aidlc-delivery-agent)"]
    VG2{{"Verification Gate:\nInception → Construction"}}

    BF_CHECK{"Brownfield?\n(from Initialization 0.3)"}
    BF_CHECK -->|Yes| S21
    BF_CHECK -->|No| S2P
    S21 -.->|CONDITIONAL| S2P
    S2P -.->|CONDITIONAL| S22

    subgraph RE_DETAIL["Two-Link RE Pipeline"]
        direction LR
        DEV_SCAN["Step 1: Developer\nCode Scan"]
        ARCH_SYNTH["Step 2: Architect\nSynthesis"]
        DEV_SCAN --> ARCH_SYNTH
    end

    S21 -.-> RE_DETAIL

    S22 ==>|ALWAYS| S23
    S22 -.->|"skip if no user-facing\nfeatures"| S25
    S23 -.->|CONDITIONAL| S24
    S23 -.->|"skip if no UI\nor mockups skipped"| S25
    S24 -.->|CONDITIONAL| S25
    S25 -.->|"if in scope"| S26
    S22 -.->|"if 2.6 skipped"| S26
    S26 -.->|CONDITIONAL| S2C
    S26 -.->|"if 2.8 skipped"| S27
    S2C ==>|ALWAYS| S27
    S27 ==>|ALWAYS| VG2

    style S21 fill:#bbdefb,stroke:#1565c0,color:#000
    style S2P fill:#fff9c4,stroke:#f9a825,color:#000
    style S22 fill:#c8e6c9,stroke:#388e3c,color:#000
    style S26 fill:#c8e6c9,stroke:#388e3c,color:#000
    style S27 fill:#c8e6c9,stroke:#388e3c,color:#000
    style S23 fill:#fff9c4,stroke:#f9a825,color:#000
    style S24 fill:#fff9c4,stroke:#f9a825,color:#000
    style S25 fill:#fff9c4,stroke:#f9a825,color:#000
    style S2C fill:#fff9c4,stroke:#f9a825,color:#000
    style VG2 fill:#ef9a9a,stroke:#c62828,color:#000
    style RE_DETAIL fill:#e8eaf6,stroke:#3f51b5,color:#000
```

<!-- Text fallback: Brownfield check (from stage 0.3). If yes, 2.1 Reverse Engineering runs as a two-link pipeline (developer code scan then architect synthesis-and-write). Then 2.2 Practices Discovery runs as a hub-and-spoke on every included scope (lead draft, mutually blind quality/developer/devsecops spokes, human interview, lead integration) and promotes affirmed work to active-space memory. Next are 2.3 Requirements Analysis (ALWAYS), optional 2.4 User Stories mob, optional 2.5 Refined Mockups, optional 2.6 Domain Design, 2.7 Units Generation (ALWAYS), optional 2.8 Contract Design, and 2.9 Delivery Planning (ALWAYS), followed by Verification Gate 2. -->

支援 agent が参加するのは collaborators がオンの場合です（`collaborators` 設定。出荷時にオンなのは `enterprise` のみで、`/aidlc --collaborators on` で 1 つの作業についてオンにできます）。そうでなければ、各 stage は lead agent だけで実行されます。

| # | Stage | Lead | 支援 | 主な成果物 | 条件 |
|---|-------|------|-----------|---------------|-----------|
| 2.1 | Reverse Engineering | aidlc-developer-agent | aidlc-architect-agent | 9 つの RE 成果物 | Brownfield プロジェクト |
| 2.2 | Practices Discovery | aidlc-pipeline-deploy-agent | aidlc-quality-agent、aidlc-developer-agent、aidlc-devsecops-agent | `team-practices.md`、`discovered-rules.md`、`evidence.md`（承認すると `aidlc/spaces/<active-space>/memory/team.md` / `project.md` に昇格） | CONDITIONAL |
| 2.3 | Requirements Analysis | aidlc-product-agent | — | `requirements.md` | ALWAYS |
| 2.4 | User Stories | aidlc-product-agent | aidlc-design-agent、aidlc-developer-agent、aidlc-quality-agent | `stories.md`、`personas.md` | ユーザー向け機能 |
| 2.5 | Refined Mockups | aidlc-design-agent | aidlc-product-agent | 高精細モックアップ、インタラクション仕様 | UI プロジェクト |
| 2.6 | Domain Design | aidlc-architect-agent | aidlc-aws-platform-agent、aidlc-design-agent | `components.md`、`decisions.md`（ADR） | 実行計画による |
| 2.7 | Units Generation | aidlc-architect-agent | aidlc-delivery-agent | `unit-of-work.md`、`unit-of-work-dependency.md`（DAG）、`unit-of-work-story-map.md` | ALWAYS |
| 2.8 | Contract Design | aidlc-architect-agent | aidlc-aws-platform-agent | `contract-summary.md` | CONDITIONAL |
| 2.9 | Delivery Planning | aidlc-delivery-agent | aidlc-architect-agent | `bolt-plan.md`、`team-allocation.md`、`risk-and-sequencing-rationale.md`、`external-dependency-map.md` | ALWAYS |

**主な動作:** Stage 2.1 は **pipeline** として実行されます。collaborators がオンの場合は 2 段の連鎖（まず aidlc-developer-agent のコードスキャン、次に成果物を書く aidlc-architect-agent の統合）で、オフの場合は developer が一人でスキャンして書きます。それぞれの戻りは順序付きの永続的な receipt を作り、複数リポジトリの作業では、承認の前にリポジトリごとに 1 本の完全な連鎖が必要です。実行されるのは brownfield プロジェクトだけです。Stage 2.2 は、greenfield と brownfield の作業で **subagent の hub-and-spoke** として実行されます。lead が草案を作り、quality/developer/devsecops が独立して確認し、人へのインタビューが不足を解消し、lead が統合します。Stage 2.4 は **mob** として実行されます。lead が草案を作り、design、developer、quality の agent が寄稿ファイルを通じて並列に貢献します。

---

## Phase 3: Construction

**目的:** ソリューションを、レビュー可能な区切りで構築（設計、実装、テスト）します。

### Construction がこのように動く理由<a id="why-construction-works-the-way-it-does"></a>

Unit への分解と、ソースを生成する Construction stage を含む新しい単独の workflow は、
デフォルトで**検証付き Unit チェックポイントを伴う、unit-major の直列実行**になります。
各 Unit は、該当する設計 stage と Code Generation を完了してから次に進みます。実行順序は
`unit-of-work-dependency.md` に従います。`bolt-plan.md` はデリバリーのグループ分けと
その理由を記録するもので、その DAG を置き換えません。

skeleton-on では、DAG の最初の Unit が、動作する最小の統合スライスになります。
そのコードは実際の端から端までの検査を通る必要があり、後続の Unit が始まる前に
あなたが skeleton を承認します。これは stage-major の順序を明示的に選んでも行われます。
検査が最後まで実行されて合格しなかった場合も、チームが Guard Policy を strict に
固定していない限り、
[skeleton をそのまま承認](12-cli-commands.md#aidlc-engine-bolt-checkpoint-verify-and-approve-a-completed-unit)
できます。最初の設計 stage のレビューだけでは、動作する skeleton にはなりません。

検査は、intent に記録され人が承認した `Construction Verification
Command` で、すべての Unit/batch のチェックポイントで再利用されます。Delivery Planning は
プロジェクトのスキャンからそれを提案し、承認を求めます。その質問への承認
（自分の言葉で、または **Approve** を選んで）がコマンドを設定します。尋ねたチャットで、
またはそれが最新の質問である間は新しいチャットで行えます。**Request
Changes** やほかの質問への回答では設定されません。実行できる検査がまだなければ
後回しにできます。その場合は最初のチェックポイントが検証の前に尋ねます
（Kiro IDE と Kiro CLI v3 では、並行ビルドは plan が承認された後、worker の開始前に
一度尋ねます）。承認の欠如や後からのコマンド変更には、常に
[記録されたコマンドの手順](12-cli-commands.md#construction-verification-command-record-human-authorization)
が必要で、検証時にコマンドを選ぶことはありません。承認の質問には **Verified
with `<verification_command>` (exit 0)** と表示されます。
verifier は、証明ファイルと併せてツールが所有する `CHECKPOINT_VERIFICATION_RECORDED`
receipt を記録し、承認にはその receipt が必要です。手書きの証明ファイルでは Unit を
検証できません。証明ファイルがまったくないチェックアウト（新しいクローンや別のマシン）では、
証拠が変わっていない承認済みの Unit について、その receipt が証明の代わりになるため、
何も再実行されません。

Unit や skeleton のチェックポイントでは、**Approve** か **Request
Changes** を尋ねられます。自分の言葉で答えるか選択肢を選んでください。そのチェックポイントの
質問への返答が決定になります。尋ねたチャットで、またはそれが最新の質問である間は
新しいチャットで答えられ、選んだ選択肢が記録されます。別の質問への返答は数えません。
尋ねた後に作業が変わったチェックポイントは、もう一度尋ねられます。自動実行を選んだ
チェックポイントは、質問なしで記録されます。

自律性の提案は **Continue automatically** / **Review each checkpoint** です。
条件を満たすチェックポイント workflow では、skeleton-off は Construction の開始時に、
skeleton-on は実際の skeleton チェックポイントの後に提案します。既存の選択は繰り返し
尋ねません。随時の付与や取り消しの依頼は引き続き可能です。どちらの選択でも、Plan Approval、
有効な summary confirmation、検証コマンドの選択、失敗は引き続き人の対応が必要です。
summary confirmation は
`directive.ceremony.summary_confirmation === "on"` の場合にのみ適用されます。

新しいデフォルトは、既存の workflow、設計だけの作業、Unit のないフローを変換しません。
それらの既存の stage の承認はそのままです。チームが所有する Unit は、独自の per-stage
または unit-end の gate のリズムを保ちます。明示的に選んだ反復の方式は維持してください。

### Construction の流れ

この図は、ソースを生成し条件を満たす単独の workflow のデフォルトの経路を示します。
ほかの workflow は、記録された実行と承認の方針を保ちます。

```mermaid
flowchart TD
    START(["Begin eligible solo Unit workflow"])
    STANCE{"Skeleton-on?"}
    FIRST["First DAG Unit: applicable design and Code Generation<br/>Human Plan Approval and enabled summary confirmation"]
    INTEGRATED["Real integrated project check passes"]
    SKELETON{{"Human approval of verified skeleton"}}
    OFFER["When offered and no choice is recorded:<br/>Continue automatically / Review each checkpoint"]
    MORE{"Another Unit owed?"}
    UNIT["Next Unit: applicable design and Code Generation<br/>Human Plan Approval and enabled summary confirmation"]
    VERIFY["Verify the completed Unit"]
    CHECKPOINT{{"Ordinary Unit checkpoint<br/>Human if gated; automatic under an explicit grant"}}
    BOOK["Settle completion-only stage bookkeeping"]
    S36["3.6 Build and Test — once across the solution"]
    S37["3.7 CI Pipeline — once, if included"]
    VG3{{"Construction-to-Operation verification"}}
    START --> STANCE
    STANCE -->|Yes| FIRST --> INTEGRATED --> SKELETON --> OFFER
    STANCE -->|No| OFFER
    OFFER --> MORE
    MORE -->|Yes| UNIT --> VERIFY --> CHECKPOINT --> MORE
    MORE -->|No| BOOK --> S36
    S36 --> S37 --> VG3
    S36 -.->|CI skipped| VG3
```

<!-- Text fallback: An eligible solo source-producing workflow completes and verifies the first integrated Unit with human skeleton approval when skeleton-on. When offered, choose Continue automatically or Review each checkpoint unless a choice already exists. Complete remaining Units serially with human Plan Approval and any enabled summary confirmation, verify each, and approve ordinary checkpoints according to the recorded policy. Completion-only stage gates are bookkeeping; Build and Test and optional CI Pipeline run once across the solution. -->

### Unit の並列 batch<a id="parallel-unit-batches"></a>

Unit-major は直列のままです。条件を満たすチェックポイント workflow で swarm 実行を使うには、
stage-major と `Construction Execution: swarm` を明示的に選びます。自分の言葉で、例えば
「Unit を並列で実行して」と伝えれば、AI-DLC が必要な変更を行い、それぞれを 1 行で
知らせます。
実行と承認は別の選択です。batch の完了はガイド付きにも自動にもできます。依存関係の
整った Unit はまとめて実行されることがあります。チェックポイントで承認済みの inline の
Unit は、後の batch で再ビルドされません。
最初の保護された prepare の前に、承認済みの親のアプリケーションソースがコミットされ、
再現可能でなければなりません。特に、並列の Unit を準備する前に、承認済みの inline の
skeleton のソースをコミットしてください。これは明示的な操作です。ツールが自動で
コミットすることはなく、子を作成する前にすべての Unit を確認します。
[Swarm prepare](12-cli-commands.md#aidlc-engine-swarm-prepare-prepare-a-reproducible-batch) を参照してください。

ガイド付きの batch は、batch に対する 1 つの **Approve** / **Request Changes** の質問で
終わり、同じように読み取られます。その batch の質問への返答が決定になります。
自動の batch 承認は何も尋ねません。

```mermaid
flowchart LR
    READY["Explicit stage-major + swarm<br/>Eligible skeleton checkpoint already approved"]
    COMMIT["Approved application source committed<br/>Only with explicit authorization"]
    PLANS{{"Human Plan Approval for each named Unit<br/>Grouped presentation where supported"}}
    B["Build Unit B"]
    C["Build independent Unit C"]
    EVIDENCE["Current checks and review evidence for the batch"]
    BATCH{{"Batch checkpoint<br/>Human if gated; automatic under an explicit grant"}}
    NEXT["Continue to the next emitted work"]
    READY --> COMMIT --> PLANS
    PLANS --> B --> EVIDENCE
    PLANS --> C --> EVIDENCE
    EVIDENCE --> BATCH --> NEXT
```

<!-- Text fallback: After explicit stage-major/swarm selection and any required skeleton approval, ensure the approved application source is committed with explicit authorization, then obtain Plan Approval for the exact emitted Units. Build dependency-independent Units in parallel, collect current verification and review evidence, then resolve that batch's guided or automatic checkpoint before the next work. -->

設計 stage は、stage-major の経路で出力される Unit ごとの wave を使えます。conductor は
Bolt-plan のグループ分けから並列性を導くのではなく、出力された Unit の集合に従います。
`BOLT_STARTED` / `BOLT_COMPLETED` は swarm/worktree の経路に適用されます。直列の inline の
Unit の作業は、そのライフサイクルとチェックポイントの receipt を使います。

### 失敗時は停止して尋ねる

失敗は、自律モードであっても常に Construction を停止します。Build-and-Test の loop-back の rung 4 も人を待って停止します。必須の Plan Approval、summary confirmation、検証コマンドの選択は、引き続き別々の人の判断です。

- 単独の Unit の Code Generation が失敗すると、Construction は直ちに停止し、**retry**（その Unit だけを再実行）、**skip**（`[S]` とマークして続行。依存する Unit もおそらく失敗する）、**abort** を提示します。
- 並列 batch のうち 1 つの Unit が失敗し、ほかが成功した場合、conductor は batch 全体の完了を待ち、成功した Unit の成果物をディスクに保存して、失敗した Unit についてのみ同じ retry / skip / abort の選択を提示します。

### stage の一覧

| # | Stage | Lead | 支援 | 主な成果物 | 実行 |
|---|-------|------|-----------|---------------|------|
| 3.1 | Functional Design | aidlc-architect-agent | aidlc-developer-agent | `entities.md`、`rules.md`、`functional-spec.md` | Unit ごと（実行計画により CONDITIONAL） |
| 3.2 | NFR Requirements | aidlc-architect-agent | aidlc-devsecops-agent、aidlc-compliance-agent、aidlc-quality-agent | 性能、セキュリティ、拡張性、信頼性、可観測性の NFR | Unit ごと（CONDITIONAL） |
| 3.3 | NFR Design | aidlc-architect-agent | aidlc-aws-platform-agent | NFR 設計仕様 | Unit ごと（CONDITIONAL） |
| 3.4 | Infrastructure Design | aidlc-aws-platform-agent | aidlc-devsecops-agent、aidlc-compliance-agent | インフラ仕様、IaC 設計 | Unit ごと（CONDITIONAL） |
| 3.5 | Code Generation | aidlc-developer-agent | — | アプリケーションコードとコードドキュメント | Unit ごと（ALWAYS） |
| 3.6 | Build and Test | aidlc-quality-agent | aidlc-devsecops-agent | テスト結果、品質レポート | ALWAYS、最後に 1 回 |
| 3.7 | CI Pipeline | aidlc-pipeline-deploy-agent | — | CI 設定、quality gate | CONDITIONAL、最後に 1 回 |

**主な動作:**

- 条件を満たす、ソースを生成する新しい単独の Unit workflow は、デフォルトで unit-major の直列実行になります。従来のもの、設計だけ、Unit なし、チーム所有の workflow は、既存の経路を保ちます。
- 実際の skeleton は、最初の完全に統合された Unit です。そのチェックポイントが検査を実行し、後続の Unit の前にあなたの承認が必要です。チームが Guard Policy を strict に固定していない限り、最後まで実行されて合格しなかった検査があっても承認できます。従来の最初の stage の gate は、stage のレビューにすぎません。
- 通常の完了は、記録された自律性の方針に従います。`completion_only` の stage の directive は、本体、reviewer、人への完了確認の質問を繰り返さずに、既存の承認を確定します。
- 自律性の回答は swarm を選ぶものではなく、反復の順序も変えません。stage-major/swarm を明示的に選ぶと、ガイド付きまたは自動の batch チェックポイントに対応します。
- その作業で Plan Approval がオンの間は、各 Unit の plan が承認されます。まとめて提示しても、個別の承認 receipt がなくなることはありません。有効な summary confirmation、検証コマンドの選択、失敗は引き続き人の対応が必要です。
- Build and Test はすべての Unit のコードを読みます。一部の Unit の Code Generation が終わっていない場合（例えば先へのジャンプで飛ばした）、gate で、または gate が表示される前に承認する場合は承認とともに（今は止めたいと依頼した場合も同様）、どの Unit かを 1 行で知らせます。「Code Generation has not finished for units beta and gamma, so their code may be missing from Build and Test.」承認を止めることはありません。

---

## Phase 4: Operation

**目的:** デプロイして運用します。デプロイパイプラインを構築し、環境をプロビジョニングし、可観測性を設定し、フィードバックループを確立します。

```mermaid
flowchart TD
    S41["4.1 Deployment Pipeline\n(aidlc-pipeline-deploy-agent)"]
    S42["4.2 Environment Provisioning\n(aidlc-aws-platform-agent)"]
    S43["4.3 Deployment Execution\n(aidlc-pipeline-deploy-agent)"]
    S44["4.4 Observability Setup\n(aidlc-operations-agent)"]
    S45["4.5 Incident Response\n(aidlc-operations-agent)"]
    S46["4.6 Performance Validation\n(aidlc-quality-agent)"]
    S47["4.7 Feedback & Optimization\n(aidlc-operations-agent)"]

    S41 -.->|CONDITIONAL| S42
    S42 -.->|CONDITIONAL| S43
    S43 -.->|CONDITIONAL| S44
    S44 -.->|CONDITIONAL| S45
    S45 -.->|CONDITIONAL| S46
    S46 -.->|CONDITIONAL| S47

    S47 -->|"Approve"| DONE(["Workflow Complete"])

    style S41 fill:#fce4ec,stroke:#c62828,color:#000
    style S42 fill:#fce4ec,stroke:#c62828,color:#000
    style S43 fill:#fce4ec,stroke:#c62828,color:#000
    style S44 fill:#fce4ec,stroke:#c62828,color:#000
    style S45 fill:#fce4ec,stroke:#c62828,color:#000
    style S46 fill:#fce4ec,stroke:#c62828,color:#000
    style S47 fill:#fce4ec,stroke:#c62828,color:#000
    style DONE fill:#a5d6a7,stroke:#2e7d32,color:#000
```

<!-- Text fallback: All Operation stages are CONDITIONAL. 4.1 through 4.7 flow sequentially. On approval of Stage 4.7 the workflow is complete. -->

| # | Stage | Lead | 支援 | 主な成果物 | 条件 |
|---|-------|------|-----------|---------------|-----------|
| 4.1 | Deployment Pipeline | aidlc-pipeline-deploy-agent | — | CD 設定、デプロイ戦略、ロールバック runbook | CONDITIONAL |
| 4.2 | Environment Provisioning | aidlc-aws-platform-agent | aidlc-devsecops-agent、aidlc-compliance-agent | 環境一覧、検証レポート | CONDITIONAL |
| 4.3 | Deployment Execution | aidlc-pipeline-deploy-agent | aidlc-developer-agent | デプロイログ、スモークテスト、ヘルスチェック | CONDITIONAL |
| 4.4 | Observability Setup | aidlc-operations-agent | — | ダッシュボード、アラーム、SLO 設定 | CONDITIONAL |
| 4.5 | Incident Response | aidlc-operations-agent | — | SSM runbook、インシデント計画、エスカレーション表 | CONDITIONAL |
| 4.6 | Performance Validation | aidlc-quality-agent | — | 負荷テスト結果、NFR 検証表 | CONDITIONAL |
| 4.7 | Feedback & Optimization | aidlc-operations-agent | aidlc-aws-platform-agent | SLO レポート、コスト分析、フィードバックループの文書 | CONDITIONAL |

**主な動作:**
- 7 つの stage はすべて**条件付き**です。`classic`、`mvp`、`poc` はどれも実行しません
- Stage 4.7 は**最終 stage** です。承認すると workflow は完了します

---

## phase の移行と verification gate

各 phase の境界（Ideation → Inception、Inception → Construction、Construction → Operation）で、フレームワークは **phase 境界の検証**を実行します。この自動検査は次を確認します。

- 完了する phase の必須の成果物がすべて存在する
- 成果物間のトレーサビリティのリンクが保たれている（例: すべての要件がストーリーに対応する）
- 孤立した成果物や欠けた参照がない
- 関連する成果物の間に整合性がある

検証が失敗すると、conductor は問題を報告し、先に進むか戻って修正するかを尋ねます。

---

## stage の実行モード一覧<a id="stage-execution-modes-reference"></a>

| モード | Stage | ユーザーの操作 | 説明 |
|------|--------|-----------------|-------------|
| Inline（自動進行） | 0.1、0.2、0.3 | なし | `aidlc-utility intent-create` の中で決定論的に実行。承認ゲートなし |
| Inline | 26 の stage | 全面的 | agent が会話の中で作業し、最後に承認ゲート |
| Subagent | 2.2、3.5 | 2.2 は practices のインタビューと最後の gate、3.5 は承認ゲート | hub-and-spoke の Practices Discovery、集中した Code Generation |
| Pipeline | 2.1 | 承認ゲートのみ | developer のスキャン、次に architect の統合と執筆（collaborators がオフなら developer のみ） |
| Mob | 2.4 | stage 途中の判断の質問と承認ゲート | lead が草案を作り、design/developer/quality が寄稿ファイルを通じて並列に協働 |

33 の stage 全体で、構成の内訳は **29 inline / 2 subagent / 1 pipeline / 1 mob** です。

---

## 次のステップ

- [Scopes、Depth、Test Strategy](05-scopes-and-depth.md) — scope がどの stage を実行するかを制御する仕組み。完全な [Stage と Scope の対応表](05-scopes-and-depth.md#stage-by-scope-matrix)を含む
- [Agents](06-agents.md) — 14 の agent の一覧と、その専門領域、レビュー、構成の役割
- [最初の workflow](02-your-first-workflow.md) — 注釈付きのウォークスルー
- [用語集](glossary.md) — 用語リファレンス
