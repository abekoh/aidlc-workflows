# 成果物リファレンス

AI-DLC の各 workflow は、その **intent の record dir** の下に成果物を作ります。場所は
`aidlc/spaces/<space>/intents/<YYMMDD>-<label>/` です（`<space>` は、デフォルト以外の
space を使っていない限り `default` で、`<YYMMDD>-<label>` が intent のディレクトリです。
以下では `<record>/` と表記します）。この章は、ディレクトリ構造、成果物ごとの説明、
ライフサイクル、git の方針をまとめた完全なリファレンスです。

---

## ディレクトリツリー

これは成果物が置かれうる場所をすべて示したもので、作りたての record がこう見えるわけではありません。
intent の作成時には、scope が実行する phase ごとにフォルダが 1 つ（加えて
`verification/`）作られます。残りは作業が進むにつれて現れ、stage ごとのフォルダは
その stage が最初に書き込むときに作られます。

フレームワークのファイルは、人が読む成果物の隣にある 1 つの `.aidlc-engine/` ディレクトリにまとまっています。
アップグレード後も、既存の監査行は記録されたパスでレビューを引き続き検証します。
sensor の指摘と要約の承認は、対応する新しいディレクトリが存在しない場合に限り、
旧ディレクトリを使います。新しい書き込みは `.aidlc-engine/` を使い、その他の
一時ファイルや派生ファイルはそこに再作成されます。

```
aidlc/spaces/<space>/intents/<YYMMDD>-<label>/   # one record dir per intent
  aidlc-state.md                    # Workflow state (commit)
  project-description.json          # Your first request, exactly as given (commit)
  audit/                            # Audit trail — per-clone shards (commit)
    <host>-<clone>.md               # this clone's shard; readers glob + merge by timestamp
  .aidlc-engine/                    # Framework state (gitignore)
    sensors/                       # Advisory findings and type-check cache
    reviews/                       # Digest-bound review records and drafts
    summary-authorization/         # Active summary confirmations
    source-review/                 # Local reviewed-source snapshots
    hooks-health/                  # Hook heartbeats and drop counters
    plan.json                      # Derived scope plan
    state-writes.json              # Recent state writes, for doctor
    stop-hook/                     # No-progress guard counters
    human-turn                     # Last human prompt marker
    engine-touch                   # Last engine advance marker
    turn-end                       # Last step that ended the turn, until the person replies
    reviewer-dispatch.json         # Active per-unit reviewer scope
    document-input-path            # Document input handoff
    active-directive.json           # Transient execution cursor
    active-directive.lock/          # Cursor coordination
    guard-refusals/                 # Repeated refusal counters
    steering-token-key             # Local continuation signing key
    codekb-stage-<repo>/            # Temporary CodeKB candidates
  runtime-graph.json                # Execution telemetry view (gitignore)

  verification/                     # Phase boundary checks (commit)
    phase-check-ideation.md         # written by Approval and Handoff
    phase-check-inception.md        # written by Delivery Planning
    phase-check-construction.md     # written by CI Pipeline

  initialization/                   # Phase 0: stays empty (state and audit only)

  ideation/                         # Phase 1 artifacts
    intent-capture/
    market-research/                (conditional)
    feasibility/                    (conditional)
    scope-definition/
    team-formation/                 (conditional)
    rough-mockups/                  (conditional)
    approval-handoff/

  inception/                        # Phase 2 artifacts
    practices-discovery/            (conditional)
    requirements-analysis/
    user-stories/                   (conditional)
    refined-mockups/                (conditional)
    domain-design/             (conditional)
    units-generation/
    contract-design/           (conditional)
    delivery-planning/

  construction/                     # Phase 3 artifacts
    {unit-name}/                    (per unit of work, repeated)
      functional-design/            (conditional)
      nfr-requirements/             (conditional)
      nfr-design/                   (conditional)
      infrastructure-design/        (conditional)
      code-generation/
    build-and-test/
    ci-pipeline/                    (conditional)

  operation/                        # Phase 4 artifacts
    deployment-pipeline/            (conditional)
    environment-provisioning/       (conditional)
    deployment-execution/           (conditional)
    observability-setup/            (conditional)
    incident-response/              (conditional)
    performance-validation/         (conditional)
    feedback-optimization/          (conditional)

  archive/                          (created on-demand)
    {ISO-date}-{stage-name}/
```

stage フォルダの中には、その stage の成果物、質問ファイル、learnings が有効な場合は
`memory.md` の日誌、そして `reviews/review-NN.md` が入ります。`reviews/review-NN.md` は
その stage の各レビューの読みやすいコピーで、判定が出た順に番号が振られます。`mvp` の
plan で Intent Capture が終わり、Feasibility を開始した時点で、ある record には
次のものがありました（実際の取得結果で、`.aidlc-engine/` は省略しています）。

```text
aidlc/spaces/default/intents/261013-inventory-api/
  aidlc-state.md
  project-description.json
  runtime-graph.json
  audit/
    <host>-<clone>.md
  construction/
  ideation/
    feasibility/
      feasibility-questions.md
      memory.md
    intent-capture/
      intent-capture-questions.md
      intent-statement.md
      memory.md
      reviews/
        review-01.md
      stakeholder-map.md
  inception/
  initialization/
  verification/
```

**reverse-engineering の 9 つの成果物は record dir にはありません。** これら
（`architecture.md`、`code-structure.md`、`technology-stack.md` など）は 1 つ上の階層、
space レベルのリポジトリ別 CodeKB である
`aidlc/spaces/<space>/codekb/<repo>/` に置かれます。intent ごとのコピーではなく、
リポジトリごとに 1 つのストアです。プロジェクトフォルダ自体がリポジトリである場合、
`<repo>` は最初はフォルダ名（リンクされた git worktree ではメインチェックアウトの名前）になり、
英字、数字、`.`、`_`、`-` 以外の文字はそれぞれハイフンに置き換えられます（`portal app` は `portal-app` になり、
フォルダ名は変わりません）。この名前はストアに残るため、プロジェクトフォルダを移動、改名、コピーしても
同じストアを読み続けます。例外は、どの intent もリポジトリとして記録していないストアが 2 つ以上ある
space です。この場合は現在のフォルダ名が使われ、次のステップで、完了済み stage の結果がずれていると
警告されることがあります。対象となる brownfield の intent ごとに、この stage はまず
ストアに記録された scope と作業ツリーのフィンガープリントを確認します。最新であることが検証済みで、
カバー範囲が intent に合うストアは、人の選択により再利用できます。そうでない場合、完全な
再スキャンはこの 9 ファイルを置き換え、範囲を絞ったスキャンは新しく分析した領域を
ファイルにマージして、その外側の既存の記述は保持します。最新と検証されたカバー範囲は
和集合として蓄積されます。古い、または検証できない過去の深いカバー範囲は、
文章としては保持されたうえで shallow に格下げされます
（`reverse-engineering-timestamp.md` は、最後のスキャンがいつ実行され、何を
カバーしたかを記録します）。スキャン前のソースとストアの世代管理と、ロックした状態での
全成果物の一括公開により、ソースの変更が誤って最新と表示されることや、
同時に走る範囲を絞ったスキャン同士が黙って上書きし合うことを防ぎます。そのため intent は、
自分の record dir が作られた時点のスキャンではなく、リポジトリの最新のスキャンを
読みます。learnings の手順が有効な場合、record dir にはその stage 自身の `memory.md` 日誌が
置かれます。これは engine が run-stage の directive を発行するときに作るもので
（下の **stage ごとのメモリ日誌** を参照）、そのため
`inception/reverse-engineering/`
ディレクトリがそこに現れ、日誌だけを持つことがあります。Codekb への書き込みは
`codekb > <repo> > <name>` のパンくず付きで監査ログに記録されるため、
intent ごとの証跡にも、何がいつ変わったかが残ります。

**チームの knowledge は record dir にはありません。** 1 つ上の space レベル、
`aidlc/spaces/<space>/knowledge/`（`intents/` の兄弟）にあります。そのため、
1 つの intent の record に閉じ込められず、space 内のすべての intent にわたって
蓄積されます。engine はこれを空の状態で作り、チームは任意の
`aidlc-shared/` と agent ごとのサブディレクトリの下に自由形式のファイルを追加します。
[Knowledge](08-knowledge.md) を参照してください。

**stage ごとのメモリ日誌。** learnings の手順が有効な場合、実行された各 stage は、
成果物の横にコミット対象の `memory.md` も持ちます（例:
`<record>/inception/requirements-analysis/memory.md`）。これは stage の
観察日誌です。engine が run-stage の directive を発行するときにテンプレートから作成し、
stage の実行中は orchestrator が、agent の推論の記録として維持します。
その中身が、保存するかどうかの提案としてあなたに示されることはありません。
手で編集することもありません。あなたの修正を保持する学習ループについては、
[Rules and the Learning Loop](09-rules-and-the-learning-loop.md) を参照してください。

**コードは record dir ではなく、兄弟のリポジトリにあります。** `aidlc/` ツリーが持つのは
method、state、監査、成果物だけで、アプリケーションコードは含みません。生成されたコードは
ワークスペースの **コードリポジトリ** に置かれます。一般的な単一リポジトリの場合は
プロジェクトディレクトリそのもの、マルチリポジトリのワークスペースでは、
ワークスペースルートの直下にある兄弟のリポジトリディレクトリ（それぞれが自分の
`.git` を持ちます。独自のコードを持つプロジェクトの git submodule は該当しないため、
そのプロジェクトは単一リポジトリの扱いです）です。intent は、作成時に
扱うリポジトリ（自動検出、または `--repos a,b` で指定）を
`intents.json` の行（`repos: [...]`）に記録し、Construction は各 git 操作を
そのうちの 1 つに固定します。`repos` が記録されていない intent は、単一リポジトリがデフォルトです。
[CLI Commands](12-cli-commands.md) を参照してください。

---

## 成果物のライフサイクル

成果物は、作成されてから下流の stage に使われるまで、予測可能なライフサイクルをたどります。

```mermaid
flowchart LR
    CREATE["Stage creates\nartifact"]
    REVIEW["Reviewed at\napproval gate"]
    COMMIT["Committed to\nversion control"]
    CONSUME["Consumed by\ndownstream stages"]
    VERIFY["Verified at\nphase boundary"]

    CREATE --> REVIEW --> COMMIT --> CONSUME --> VERIFY

    style CREATE fill:#e3f2fd,stroke:#2196f3,color:#000
    style REVIEW fill:#fff3e0,stroke:#ff9800,color:#000
    style VERIFY fill:#fce4ec,stroke:#e91e63,color:#000
```

<!-- Text fallback: Stage creates artifact, reviewed at approval gate, committed to version control, consumed by downstream stages, verified at phase boundary. -->

1. **作成** — lead agent が stage の実行中に成果物を作り、intent の record dir の該当するサブディレクトリに書き込む（上で述べた space レベルの例外あり: Reverse Engineering はリポジトリ別の codekb ストアに、チームの knowledge は `knowledge/` に書き込まれる）
2. **レビュー** — あなたが承認ゲートで成果物をレビューし、承認するか変更を依頼する
3. **コミット** — 承認後、成果物はバージョン管理に入れられる状態になる（下の git の方針を参照）
4. **利用** — 下流の stage が成果物を入力として読む（下の入力の説明を参照）
5. **検証** — phase 境界の検証で、phase 内の全成果物のトレーサビリティを確認する

---

## phase ごとの成果物

### Initialization（stage 0.1-0.3）

| Stage | 残るもの | 備考 |
|-------|-----------|-------|
| 0.1 Workspace Scaffold | record dir（plan が実行する phase ごとに 1 フォルダと `verification/`）、および space の `knowledge/` | 決定的（`aidlc-utility intent-create` の内部で実行） |
| 0.2 Workspace Detection | `aidlc-state.md` の `Project Type` と `Workspace State` の根拠となるスキャン、および監査行 `WORKSPACE_SCANNED` | 決定的なルールベースのスキャナ |
| 0.3 State Init | 完全な `aidlc-state.md` | 決定的 |

この 3 つはいずれも独自の文書を書かないため、`initialization/` は空のままです。

ウェルカムメッセージは、`settings.json` の `companyAnnouncements` によってセッション開始時に表示されます。これは stage ではなく、成果物も作りません。

### Ideation（stage 1.1-1.7）

| Stage | 主な成果物 | 条件 |
|-------|--------------|-----------|
| 1.1 Intent Capture | `intent-capture-questions.md`（情報源の登録簿と確認済みの回答）、`intent-statement.md`、`stakeholder-map.md`（インラインの出典タグと必須の前提セクション） | 常に |
| 1.2 Market Research | `competitive-analysis.md`, `build-vs-buy.md` | 条件付き |
| 1.3 Feasibility | `feasibility-assessment.md`, `constraint-register.md`, `raid-log.md` | 条件付き |
| 1.4 Scope Definition | `scope-document.md`, `intent-backlog.md` | 常に |
| 1.5 Team Formation | `team-assessment.md`, `mob-composition.md` | 条件付き |
| 1.6 Rough Mockups | `wireframes.md`, `user-flow.md` | 条件付き |
| 1.7 Approval & Handoff | `initiative-brief.md`, `decision-log.md` | 常に |

### Inception（stage 2.1-2.9）

| Stage | 主な成果物 | 条件 |
|-------|--------------|-----------|
| 2.1 Reverse Engineering | `architecture.md`、`code-structure.md`、`technology-stack.md` を含む 9 ファイル（space レベルの `aidlc/spaces/<active-space>/codekb/<repo>/` に書き込まれる。リポジトリごとの共有ストア 1 つで、最新と検証されれば再利用し、完全な再スキャンで置き換えるか、範囲を絞ったスキャンで累積的に拡張する。intent の record に置かれるのは、learnings の手順が有効な場合の stage の `memory.md` 日誌のみ） | brownfield のみ |
| 2.2 Practices Discovery | `team-practices.md`、`discovered-rules.md`、`evidence.md`、`practices-discovery-timestamp.md`、および quality/developer/devsecops の寄稿ファイル（承認後に `aidlc/spaces/<active-space>/memory/team.md` と `project.md` へ昇格） | 条件付き |
| 2.3 Requirements Analysis | `requirements.md` | 常に |
| 2.4 User Stories | `stories.md`, `personas.md` | ユーザー向け機能 |
| 2.5 Refined Mockups | `mockups.md`, `interaction-spec.md`, `accessibility-checklist.md` | UI のあるプロジェクト |
| 2.6 Domain Design | `components.md`（統合コンポーネントカタログ）、`decisions.md`（ADR ログ） | 新しいコンポーネントが必要な場合 |
| 2.7 Units Generation | `unit-of-work.md`, `unit-of-work-dependency.md`, `unit-of-work-story-map.md` | 常に |
| 2.8 Contract Design | `contract-summary.md`（Unit 間の契約、および公開または外部向けの API） | Unit が 2 つ以上ある、またはシステム外から使う API を持つ Unit がある場合 |
| 2.9 Delivery Planning | `bolt-plan.md`, `team-allocation.md`, `risk-and-sequencing-rationale.md`, `external-dependency-map.md` | 常に |

### Construction（stage 3.1-3.7）

stage 3.1-3.5 は unit of work ごとに繰り返します。成果物は `construction/{unit-name}/{stage-name}/` に置かれます。stage 3.6-3.7 は、すべての Unit が終わった後に 1 回実行します。

4 つの設計 stage（3.1-3.4）は、各 Unit の **kind**（2.7 のエッジブロックで `service`、`spec`、`ui`、`packaging`、`library` のいずれかをタグ付け）に合わせて成果物を絞り込みます。`spec` の Unit はスケーラビリティの文書が不要で、`packaging` の Unit は機能仕様が不要です。タグを付けていない Unit には、下の表のすべてが適用されます。どの成果物がどの kind に適用されるかは、stage の frontmatter のデータです（`produces_kinds`、[Stage definition](../../docs/reference/15-stage-definition.md) を参照）。ある stage の成果物がどれも当てはまらない Unit は、ファイルなしでその stage を完了した扱いになります。

| Stage | 主な成果物 | 条件 |
|-------|--------------|-----------|
| 3.1 Functional Design | `entities.md`, `rules.md`, `functional-spec.md` | plan に従い、Unit ごと（kind による） |
| 3.2 NFR Requirements | `security-requirements.md`, `performance-requirements.md` | plan に従い、Unit ごと（kind による） |
| 3.2 NFR Requirements | `observability-requirements.md` | plan に従い、service の Unit のみ |
| 3.3 NFR Design | `security-design.md`, `performance-design.md` | plan に従い、Unit ごと（kind による） |
| 3.3 NFR Design | `observability-design.md` | plan に従い、service の Unit のみ |
| 3.4 Infrastructure Design | `infrastructure-specification.md`, `monitoring-design.md`, `cicd-pipeline.md` | plan に従い、Unit ごと（kind による） |
| 3.5 Code Generation | `code-generation-plan.md`、`code-generation-questions.md`、`unit-test-instructions.md`、`code-summary.md`、`traceability.json`、および engine が必須とする `source-manifest.json`（コードはワークスペースルートに置かれる） | 常に、Unit ごと |
| 3.6 Build and Test | `build-instructions.md`, `test-results.md` | 常に、全 Unit の後 |
| 3.7 CI Pipeline | `ci-config.md`, `quality-gates.md` | 条件付き、全 Unit の後 |

### Operation（stage 4.1-4.7）

| Stage | 主な成果物 | 条件 |
|-------|--------------|-----------|
| 4.1 Deployment Pipeline | `cd-config.md`, `deployment-strategy.md`, `rollback-runbook.md` | 条件付き |
| 4.2 Environment Provisioning | `environment-inventory.md`, `validation-report.md` | 条件付き |
| 4.3 Deployment Execution | `deployment-log.md`, `smoke-test-results.md` | 条件付き |
| 4.4 Observability Setup | `dashboards.md`, `alarms.md`, `slo-config.md` | 条件付き |
| 4.5 Incident Response | `runbooks.md`, `incident-plan.md`, `escalation-matrix.md` | 条件付き |
| 4.6 Performance Validation | `load-test-plan.md`, `nfr-validation-matrix.md` | 条件付き |
| 4.7 Feedback & Optimization | `slo-report.md`, `cost-analysis.md`, `feedback-loop.md` | 条件付き |

---

## 質問ファイル

ユーザーの入力を集める stage はすべて、`{stage-name}-questions.md` という名前の質問ファイルを同じ場所に作ります。質問は、アルファベット付きの選択肢（A-E。質問ボックスに表示できるのが Claude Code は 4 つ、Codex は 3 つのため、それぞれ A-D、A-C）に必須の `X. Other (please specify)` を加えた形式で、回答は `[Answer]:` タグに記録します。agent が作るファイルでは、通常の質問の見出しに、普通は誰が回答するかが示されます（`## Q3. [Developer] ...`）。ある人の回答を待つ必要がある場合を除き、同じ人への質問はまとめて配置されます。後から追加する質問は末尾に置きます。確認、変更依頼、承認のセクションにはラベルが付きません。既存のファイルの質問は、そのまま保たれます。ただし stage を最初からやり直すよう依頼した場合は、新しいファイルに置き換わります。

各 stage で、回答の方法を選びます。

| モード | 仕組み |
|------|-------------|
| **Guide me** | agent がこの場でまとめて質問する（Claude Code は一度に最大 4 問を表示） |
| **I'll edit the file** | 質問ファイルを直接編集し、終わったら agent に伝える |
| **Chat** | 自由な会話。決定事項が抽出されてファイルに書き込まれる |

以降の stage の質問も、agent に任せることができます。自分の言葉でそう伝えると、agent は後の各 stage で推奨の回答を選び、何を選んだかを伝えます。

以降の stage では、選んだ方法が引き続き使われます。stage の途中で切り替えることもできます。常に質問ファイルが正となります。[Interaction Modes](07-interaction-modes.md) を参照してください。

---

## コミットするものと gitignore するもの<a id="what-to-commit-vs-gitignore"></a>

同梱の `.gitignore` は、この区分を反映しています。共有する成果（method、レジストリ、
state、監査、成果物）はコミットし、ユーザーごとのセッションカーソル、個人の
設定、マシンローカルの派生状態は無視します。

| コミット | gitignore |
|--------|-----------|
| `aidlc-state.md` | `aidlc/active-space`、`intents/active-intent`（ユーザーごとのカーソル） |
| `audit/*.md`（クローンごとのシャード） | `.aidlc-engine/`（フレームワークの状態） |
| すべての stage 成果物 | `runtime-graph.json`（監査シャードから再導出できる） |
| `verification/` の phase チェック結果 | `aidlc/.aidlc-engine/clone-id`（このクローンのシャード名を決める。マシンローカルのままにする必要がある） |
| space レベルの `aidlc/spaces/<space>/knowledge/` にあるチームの knowledge ファイル | `aidlc/.aidlc-engine/sessions/`（セッションごとの UUID スタンプ、workflow の紐付け、PID の祖先マップ） |
| stage ごとの `memory.md` 日誌、space の `memory/` 層 | `.aidlc-engine/hooks-health/`、`.aidlc-engine/sensors/`（ハートビート、参考情報の指摘） |
| レビュー済みの各 stage の `reviews/` コピー | `.claude/settings.local.json`、`aidlc.settings.local.json`（個人の設定） |
| `repos.json`（ワークスペースのリポジトリとその所在） | `aidlc/repos.local.json`（それらのリポジトリの自分のクローンがある場所） |
| Unit のビルド: `approved-inputs.md`（lead がどの内容で承認したか）と `aidlc-intent.json`（そのレジストリ項目。専用のフォルダに保持） | |
| | `aidlc/.aidlc-engine/active-memory/`（アクティブな space の `memory/` の engine によるコピーで、すべての harness の include がこれを読む。セッション開始時と space の切り替え時に書き込まれるため、切り替えで追跡対象ファイルは変わらない。コピーされた各ファイルは、編集すべきファイル名を示すコメントで始まる。コピー側に加えた編集は、次の更新で置き換えられる） |
| | `aidlc/.aidlc-engine/request-text/`（engine に読ませるために agent がファイルに書いた依頼。コマンドが実行されると削除され、実行されなかった場合は残る） |
| | `.aidlc/worktree-meta.json`、`.aidlc/base-source-listing.tsv`（並行して進める Unit のチェックアウト内のメタデータ。マシンローカルで、Unit の取り込みに含まれることはない） |

---

## 入力と依存関係

各 stage は、前の stage の成果物を入力として読みます。主な依存の連鎖は次のとおりです。

- **Intent Capture** の成果物は、Market Research、Feasibility、Scope Definition、Rough Mockups へ流れる
- **Requirements Analysis** の成果物は、User Stories、Domain Design、すべての Construction stage へ流れる
- **Domain Design** と **Units Generation** の成果物は、Unit ごとのすべての Construction stage へ流れる
- **すべての Construction の成果物** は、Build and Test と CI Pipeline へ流れる
- **Infrastructure Design** の成果物は、Operation の stage へ流れる

各 stage 固有の入力は、Developer Reference の phase ページに一覧があります: [Initialization](../../docs/reference/04-stages/initialization.md)、[Ideation](../../docs/reference/04-stages/ideation.md)、[Inception](../../docs/reference/04-stages/inception.md)、[Construction](../../docs/reference/04-stages/construction.md)、[Operation](../../docs/reference/04-stages/operation.md)。

---

## phase 境界の検証<a id="phase-boundary-verification"></a>

3 つの stage は、phase の終わりにトレーサビリティのチェックを行い、`verification/` に書き込みます。その stage をスキップする plan では、その phase のチェックは行われません（例えば `mvp` は Approval and Handoff をスキップします）。

| チェックファイル | 書き込む stage | 検証内容 |
|-----------|-----------|-------------------|
| `phase-check-ideation.md` | 1.7 Approval and Handoff | intent から scope、intent バックログまでの一貫性 |
| `phase-check-inception.md` | 2.9 Delivery Planning | 要件、ストーリー、アーキテクチャの整合 |
| `phase-check-construction.md` | 3.7 CI Pipeline | 全 Unit のビルドとテストの完了、CI の設定 |

---

## 次のステップ

- [State Tracking and Audit Trail](10-state-and-audit.md) — state ファイルと監査証跡の詳細
- [How a Stage Runs](04-phases-and-stages.md) — stage の実行と成果物の生成
- [Glossary](glossary.md) — artifact、phase boundary verification、question file の定義
