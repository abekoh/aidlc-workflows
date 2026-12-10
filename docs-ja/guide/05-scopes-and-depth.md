# scope、depth、test strategy

scope は **どの stage を実行するか** を制御します。depth は各 stage が **どれだけ詳細に** 出力するかを制御します。test strategy は **テストをいくつ** 生成するかを制御します。この 3 つを組み合わせることで、包括的な enterprise 向け機能から手早い bugfix まで、ライフサイクルをタスクに合わせられます。

この章は、ルーティングの詳細なリファレンスです。どの種類の workflow を実行するかを選んでいる段階なら、
同じ scope を利用者向けの言葉で説明している [Workflow Profiles](workflow-profiles.md) から
読み始めてください。

フラグを手で組み立てずに `/aidlc` コマンドを生成するには、
[Interactive Composer](05-1-interactive-composer.md) を使います。scope を選び、その
設定と stage を調整して、コマンドをコピーします。

---

## 11 の core scope<a id="the-11-core-scopes"></a>

core には名前付きの scope が 11 個同梱されています。各 scope は、stage の組、既定の depth レベル、既定の Guard Policy の値（`enterprise` では strict、それ以外では off。値の働きと設定方法は [Guard Policy](13-customization.md#guard-policy) を参照）を定義します。plugin のインストールで scope を追加でき、`aidlc engine plugin select <names>` で、そのインストールで見える plugin の scope を絞れます。`plugins` の選択で core が無効になっている場合（`aidlc` を省いた場合）、core の scope ファイルはインストールされたまま残りますが、core を再び有効にするまで実行時の有効な scope にはなりません。Initialization の stage は、有効なすべての scope で引き続き実行されます。

以下の各 scope の stage 数は、すべての scope が最初に実行する Initialization の 3 つのセットアップ stage の後に実行する stage の数です。これは `/aidlc --help` が示す数であり、既存コードに対する plan の提示と各 stage の開始時に示される数でもあります。新規プロジェクトでは提示から Reverse Engineering が除かれるため、Reverse Engineering を実行する scope では、提示される数が 1 つ少なくなります。

### enterprise

**使う場面:** 完全な監査証跡、コンプライアンスレビュー、本番品質の運用を必要とする、規制対象の enterprise 向け機能を構築するとき。

- **stage:** 30 すべて
- **既定の depth:** Comprehensive
- **含むもの:** コンプライアンス、セキュリティ、運用の stage すべて

### feature

**使う場面:** 規模を問わず、33 stage の完全なライフサイクルで新機能を構築するとき。`--scope feature` または `/aidlc-feature` で明示的に選びます。

- **stage:** 30 すべて
- **既定の depth:** Standard
- **含むもの:** すべての stage、標準的な詳しさの成果物

### mvp

**使う場面:** greenfield の minimum viable product を構築するとき。後半の運用系はスキップしますが、設計と construction はすべて残します。

- **stage:** 30 中 20
- **既定の depth:** Standard
- **スキップ:** Operation の 7 stage すべて（deployment pipeline、environment provisioning、deployment execution、observability、incident response、performance validation、feedback）に加え、Ideation の Market Research、Team Formation、Approval Handoff（10 をスキップ、20 を実行）

### poc

**使う場面:** 実現可能性を素早く証明したいとき。Ideation と Inception の stage の大半をスキップし、早くコードに到達することに集中します。

- **stage:** 30 中 5
- **既定の depth:** Minimal
- **スキップ:** Market Research、Feasibility、Team Formation、Mockups、User Stories、すべての Operation stage
- **plan の承認:** off。コードの plan が書かれると、その plan を示す 1 行が表示され、コード生成が始まります。その行には、いつでも plan の確認を依頼できることが書かれています。構築前に plan を見せてもらうことや、すべての plan について確認を求めてもらうことも依頼できます

### bugfix

**使う場面:** 特定のバグを修正するとき。コード生成とテストを通る簡素な経路です。

- **stage:** 30 中 6
- **既定の depth:** Minimal
- **含むもの:** 検証済みの修正を出荷できるように、Deployment Pipeline と Deployment Execution
- **スキップ:** Market Research、Feasibility、Team Formation、Mockups、設計とアーキテクチャの stage、environment provisioning、より広い運用準備
- **儀式:** stage の日記と、修正指示の後の「Keep that for next time?」（次回のために残しますか）という質問はなく、成果物を書く前の要約の確認もありません。sensor、各 stage の承認、plan の承認は on のままで、各 stage は lead agent だけで実行されます。この作業で戻したい場合は、`/aidlc --learnings on`、`/aidlc --summary-confirmation on`、`/aidlc --collaborators on` を入力します

### refactor

**使う場面:** 機能を変えずに、既存コードを整理または再構成するとき。

- **stage:** 30 中 7
- **既定の depth:** Minimal
- **含むもの:** Functional Design と、Deployment Pipeline および Deployment Execution
- **スキップ:** bugfix と同様。コード分析、設計、実装、既存の経路でのデプロイに集中します

### infra

**使う場面:** インフラを変更するとき（新しい環境、CDK/CloudFormation の更新、コスト最適化）。

- **stage:** 30 中 12
- **既定の depth:** Standard
- **スキップ:** 利用者向けの stage（stories、mockups、user flows）。アーキテクチャ、インフラ、デプロイに集中します
- **IaC を書く場所:** Code Generation で、Plan Approval の下で、Infrastructure Design から書きます。その後 Build and Test が IaC のチェックを実行し、Environment Provisioning が適用します

### security-patch

**使う場面:** CVE やセキュリティ脆弱性に対応するとき。セキュリティに関係する stage を通る高速な経路です。

- **stage:** 30 中 7
- **既定の depth:** Minimal
- **スキップ:** Market Research、Team Formation、Mockups、セキュリティ以外の設計 stage

### classic

**使う場面:** v1 風の儀式がほしいとき。Inception と Construction を実行し、各 stage で人間が承認します（Construction では、作業に Unit がある場合は Unit ごと）。条件付き stage は実行時にプロジェクトに合わせて調整されます。Operation はプレースホルダーのままです。stage が宣言する実行モードは変わりません。collaborators は off なので、各 stage は lead agent だけで実行されます（`/aidlc --collaborators on` で support agent を参加させられます）。

- **stage:** 30 中 15
- **既定の depth:** Standard
- **既定の test strategy:** Standard
- **スキップ:** Ideation の全 stage（1.1-1.7）、CI Pipeline（3.7）、Operation の全 stage（4.1-4.7）
- **キーワード:** なし。明示的に選ぶか、暗黙の既定として使われます
- **儀式:** walking skeleton と summary confirmation は off。sensor は実行され、learnings の儀式も行われます。レビューは助言扱いです（stage ごとに 1 回、指摘は承認ゲートで提示）。swarm が構築する Unit のレビューは、stage 自体の class を保ちます。

intent ごとに儀式を上書きするには、`/aidlc --sensors on|off`、`/aidlc --learnings on|off`、`/aidlc --summary-confirmation on|off`、`/aidlc --plan-approval on|off`、`/aidlc --collaborators on|off` を使います。グローバルな kill switch である `AIDLC_DISABLE_SENSORS=1`、`AIDLC_DISABLE_LEARNINGS=1`、`AIDLC_DISABLE_SUMMARY_CONFIRMATION=1`、`AIDLC_DISABLE_PLAN_APPROVAL_GUARD=1`、`AIDLC_DISABLE_COLLABORATORS=1` は、それぞれを強制的に off にします。あなただけが off にできる plan の承認を除き、承認ゲート、人間の発言に基づく権限、監査、チームの書き込み保護は引き続き適用されます。[儀式のカスタマイズ](13-customization.md#ceremony-switches) を参照してください。

#### workshop や小さな作業で停止を減らす<a id="fewer-stops-for-a-workshop-or-small-work"></a>

長い実行では、stage ごとの 2 つの確認が停止を増やすことがあります。修正指示の後の
learnings の質問と、summary confirmation です。これらなしで plan を始めるには、
依頼と一緒に両方のスイッチを入力します。新しい作業は両方 off の状態で作成されます。

```
/aidlc workshop --learnings off --summary-confirmation off <the work>
```

| スイッチ | 各 stage で取り除くもの | 失うもの |
|--------|-------------------------------|---------------|
| `--learnings off` | agent を修正した stage の承認ゲート前に出る「Keep that for next time?」の質問と、stage の日記（`memory.md`） | この作業の内容は `memory/project.md` にも `memory/team.md` にも書かれないため、次の実行は今回の教訓を引き継ぎません。memory にすでにある practices は引き続き読み込まれます |
| `--summary-confirmation off` | stage が成果物を書く前に、あなたの回答の要約に対して行う `Looks correct`（正しいように見えます）の確認 | stage はあなたの回答から直接書きます。回答の読み違いは承認ゲートの成果物に現れ、そこで直すと改訂が 1 回必要になります |

どちらのスイッチも、stage の質問や承認ゲートは取り除きません。`bugfix` と
`express` は最初から両方 off で、`classic` は summary confirmation が
off です。すでに進行中の作業では、どちらも自分の言葉で依頼するか、
`/aidlc --learnings off` または `/aidlc --summary-confirmation off` を入力します。summary
confirmation は、あなたが依頼したときにだけ off になります。

#### 進行中の classic intent のアップグレード

保存された stage plan は保持されます。Operation の stage が `EXECUTE` と記録されている
古い classic intent は、引き続きそれらを実行し、ルーティング、次の stage の検索、
status は記録された plan に従います。新しい classic intent は小さい grid を使います。
古い intent に儀式のフィールドが保存されていない場合、儀式の既定値は直ちに変わります。
Sensors と Learnings は `on` に解決され、Summary Confirmation は classic により
`off` に解決されます。summary confirmation を有効にするには `/aidlc --summary-confirmation on` を使うか、
自分の言葉で依頼してください。
intent ごとに保存された儀式の選択は、そのまま有効です。
環境変数の kill switch は引き続き優先されます。

classic のレビュアー上限も直ちに変わります。レビュアーを持つ stage は、上書きしない限り
助言扱いのレビューを 1 回実行します。作業ごとの `--review` レベルは scope の上限を
置き換えますが、stage 自体のレビュー class を超えることはできません。`--review adversarial` は
adversarial を宣言する stage で adversarial レビューを復活させ、助言と宣言された stage は
助言のままです。`--review none` はさらに下げます。以前の classic のグラフ（CI
Pipeline と Operation の stage を含む）を実行するには、
`aidlc engine scope change --scope workshop` で intent を workshop に変更します。workshop は
Inception から Operation までの完全な plan を保持し、既定では Minimal の test strategy を使います。
本番向けの Standard の test strategy を保つ必要がある場合は、その scope 変更に
`--test-strategy standard` を追加します。

### workshop

**使う場面:** 確立された Inception から Operation までの完全なライフサイクルと、
教育向けの軽めのテスト下限で、ファシリテーター付きの workshop やトレーニングラボを実施するとき。

- **stage:** 30 中 23
- **既定の depth:** Standard
- **既定の test strategy:** Minimal
- **スキップ:** Ideation の全 stage（1.1-1.7）
- **キーワード:** `workshop`、`lab`、`training`

### express

**使う場面:** 設計工程もレビュアーの派遣もなしで、要件からコードとテストを経て条件付きのデプロイに至る、最も軽い経路がほしいとき。

- **stage:** 30 中 7
- **既定の depth:** Minimal
- **レビュー上限:** なし
- **含むもの:** Initialization、条件付きの Reverse Engineering、Requirements Analysis、Code Generation、Build and Test、条件付きの Deployment Pipeline、Deployment Execution、Observability Setup の各 stage
- **スキップ:** Ideation、設計、Units Generation、Delivery Planning、CI Pipeline、environment provisioning、後半の運用 stage
- **plan の承認:** poc と同様に off。各コード plan は、その plan を示す 1 行の後、書かれたとおりに構築されます。その行には、いつでも確認を依頼できることが書かれています

---

## scope のルーティング表

正となるデータは、`.claude/scopes/aidlc-<name>.md` ファイル（scope の定義）、plugin の scope ファイル、各 stage の `scopes:` frontmatter（所属）にあり、`.claude/tools/data/scope-grid.json` にコンパイルされます。コンパイル後の grid には、現在の plugin 選択で有効な scope だけが含まれます。最新のコンパイル済みの表は `aidlc engine gen scope-table` で表示できます（利用者向けの workflow と scope の 1 行説明は `aidlc engine orchestrate help`）。

| scope | EXECUTE / 合計 | Depth | Test Strategy | 用途 |
|-------|-----------------|-------|---------------|----------|
| `enterprise` | 33 / 33 | Comprehensive | Comprehensive | 規制対象の enterprise 向け機能、完全な監査証跡 |
| `feature` | 33 / 33 | Standard | Standard | 新機能の完全なライフサイクル |
| `mvp` | 23 / 33 | Standard | Standard | greenfield、後半の運用をスキップ |
| `poc` | 8 / 33 | Minimal | Minimal | 実現可能性を素早く証明 |
| `bugfix` | 9 / 33 | Minimal | Minimal | 特定のバグを修正してデプロイ |
| `refactor` | 10 / 33 | Minimal | Minimal | 既存コードを整理してデプロイ |
| `infra` | 15 / 33 | Standard | Standard | インフラの変更 |
| `security-patch` | 10 / 33 | Minimal | Minimal | CVE への対応 |
| `classic` | 18 / 33 | Standard | Standard | V1 風の Inception + Construction。暗黙の既定 |
| `workshop` | 26 / 33 | Standard | Minimal | 教育向けテストを持つ、ファシリテーター付きのライフサイクル |
| `express` | 10 / 33 | Minimal | Minimal | 要件から条件付きデプロイまで、設計もレビュアーもなし |
| (proposed) | さまざま | さまざま | さまざま | agent があなたの自由記述の intent から提案し、あなたが確認 |

scope によって儀式の量は 1 桁違います。`poc` は狭い 1 回通しの経路を実行しますが、`feature` は Initialization の後に 30 の stage と 30 の承認ゲートを実行し（Reverse Engineering がスキップされる新規プロジェクトではそれぞれ 29）、Construction では 5 つの stage（4 つの設計 stage と Code Generation）を Unit of Work ごとに繰り返します。scope の確認行は、実際に効く数値、つまり stage 数、承認ゲート数、Unit ごとの展開があればそれを示します。これらはコンパイル済みの grid とワークスペースのスキャンから計算され、推定されることはありません。greenfield の作業は reverse engineering を除外し、`units-generation` をスキップする scope は Unit の DAG が存在しないため、Unit ごとの句を省きます。workflow が始まる前に、何に同意するのかが分かります。

> **プロジェクトごとの既定 scope:** チームは `.claude/settings.json` に `AWS_AIDLC_DEFAULT_SCOPE` を設定することで、プロジェクトの既定 scope を事前に決められます。[Customization § Per-Project Default Scope](13-customization.md#per-project-default-scope) を参照してください。

---

## stage と scope の対応表<a id="stage-by-scope-matrix"></a>

上のルーティング表は数を示します。この対応表は、標準の各 scope で **どの** stage が実行されるかを正確に示すので、workflow を始める前に何を通るかを確認できます。✓ はその scope で stage が EXECUTE であることを、空欄は SKIP を意味します。stage の番号と名前は [Phases and Stages](04-phases-and-stages.md) と一致します。

<!-- BEGIN scope-stage-matrix: derived from each stage's `scopes:` frontmatter via the compiled scope-grid.json — kept in sync by tests/unit/t244-scope-matrix-doc-sync.test.ts; do not hand-edit cells without re-checking that test -->
| # | Stage | `enterprise` | `feature` | `mvp` | `poc` | `bugfix` | `refactor` | `infra` | `security-patch` | `classic` | `workshop` | `express` |
|---|-------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0.1–0.3 | Initialization（全 3 stage） | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 1.1 | Intent Capture & Framing | ✓ | ✓ | ✓ | ✓ |  |  |  |  |  |  |  |
| 1.2 | Market Research | ✓ | ✓ |  |  |  |  |  |  |  |  |  |
| 1.3 | Feasibility & Constraints | ✓ | ✓ | ✓ |  |  |  |  |  |  |  |  |
| 1.4 | Scope Definition | ✓ | ✓ | ✓ |  |  |  |  |  |  |  |  |
| 1.5 | Team Formation | ✓ | ✓ |  |  |  |  |  |  |  |  |  |
| 1.6 | Rough Mockups | ✓ | ✓ | ✓ |  |  |  |  |  |  |  |  |
| 1.7 | Approval & Handoff | ✓ | ✓ |  |  |  |  |  |  |  |  |  |
| 2.1 | Reverse Engineering | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  | ✓ | ✓ | ✓ | ✓ |
| 2.2 | Practices Discovery | ✓ | ✓ | ✓ |  |  |  | ✓ |  | ✓ | ✓ |  |
| 2.3 | Requirements Analysis | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 2.4 | User Stories | ✓ | ✓ | ✓ |  |  |  |  |  | ✓ | ✓ |  |
| 2.5 | Refined Mockups | ✓ | ✓ | ✓ |  |  |  |  |  | ✓ | ✓ |  |
| 2.6 | Domain Design | ✓ | ✓ | ✓ |  |  |  |  |  | ✓ | ✓ |  |
| 2.7 | Units Generation | ✓ | ✓ | ✓ |  |  |  |  |  | ✓ | ✓ |  |
| 2.8 | Contract Design | ✓ | ✓ | ✓ |  |  |  |  |  | ✓ | ✓ |  |
| 2.9 | Delivery Planning | ✓ | ✓ | ✓ |  |  |  |  |  | ✓ | ✓ |  |
| 3.1 | Functional Design | ✓ | ✓ | ✓ |  |  | ✓ |  |  | ✓ | ✓ |  |
| 3.2 | NFR Requirements | ✓ | ✓ | ✓ |  |  |  | ✓ | ✓ | ✓ | ✓ |  |
| 3.3 | NFR Design | ✓ | ✓ | ✓ |  |  |  | ✓ |  | ✓ | ✓ |  |
| 3.4 | Infrastructure Design | ✓ | ✓ | ✓ |  |  |  | ✓ |  | ✓ | ✓ |  |
| 3.5 | Code Generation | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 3.6 | Build and Test | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 3.7 | CI Pipeline | ✓ | ✓ | ✓ |  |  |  | ✓ |  |  | ✓ |  |
| 4.1 | Deployment Pipeline | ✓ | ✓ |  |  | ✓ | ✓ | ✓ | ✓ |  | ✓ | ✓ |
| 4.2 | Environment Provisioning | ✓ | ✓ |  |  |  |  | ✓ |  |  | ✓ |  |
| 4.3 | Deployment Execution | ✓ | ✓ |  |  | ✓ | ✓ | ✓ | ✓ |  | ✓ | ✓ |
| 4.4 | Observability Setup | ✓ | ✓ |  |  |  |  | ✓ |  |  | ✓ | ✓ |
| 4.5 | Incident Response | ✓ | ✓ |  |  |  |  |  |  |  | ✓ |  |
| 4.6 | Performance Validation | ✓ | ✓ |  |  |  |  |  |  |  | ✓ |  |
| 4.7 | Feedback & Optimization | ✓ | ✓ |  |  |  |  |  |  |  | ✓ |  |
| | **stage 合計** | **33** | **33** | **23** | **8** | **9** | **10** | **15** | **10** | **18** | **26** | **10** |
<!-- END scope-stage-matrix -->

✓ は scope への静的な所属を示します。stage がその scope の plan に含まれるという意味であり、無条件に実行されるという意味ではありません。CONDITIONAL の stage は、条件が成り立たなければ実行時にスキップされることがあり（たとえば Reverse Engineering は brownfield のプロジェクトでのみ実行されます）、未実行の stage は承認された composer の提案で組み替えられます（[composer](#the-adaptive-composer) を参照）。composed（カスタム）scope はここには載っていません。その grid は標準のものと並んで `scope-grid.json` にあります。

---

## agent が plan を提案する

scope を明示的に指定する必要はありません。やりたいことを説明すれば、agent が
あなたの言葉から plan を提案します。

```
/aidlc Build a REST API for inventory management
```

engine は依頼を保持し、このプロジェクトで AI-DLC が提供するすべての plan と一緒に agent に渡します。
各 plan がここで何 stage 実行するか、何のためのものか、そして plan の作者が plan ファイルに
書いたヒント語（`scopes/aidlc-<name>.md` の `keywords:`）です。
ヒントは、あなたの他の言葉と同じように agent が読みます。
ツールがそれを照合することはありません。agent は説明に合う plan を提案し、
コンパイル済みの grid からそのまま、その plan についての質問が 1 つ提示されます。
新規プロジェクトで `/aidlc Fix the timeout on the export endpoint` を実行すると、
次のように表示されました。既存のコードベースでは bugfix は Reverse Engineering も実行するため、
この行は 6 stages と 6 approval gates になります。

```text
 Plan
 I'd run the "bugfix" plan for: "Fix the timeout on the export endpoint" - 5 stages, 5 approval
 gates. Do you want me to go ahead with it, use a different plan, or tailor one to this task?
 > 1. Go ahead with the "bugfix" plan
      5 stages focused on fixing this specific bug.
   2. Use a different plan
      Pick another ready-made plan.
   3. Tailor a plan to this task
      Have a plan composed specifically for this fix.
   4. Type something.
   5. Chat about this
```

そのまま進める、別の plan を使う（agent が他の plan を長さとともに一覧表示し、
あなたが選ぶか名前を入力します）、または workflow が始まる前に軌道修正するために plan を
仕立てる、のいずれかを選びます。説明に合う既製の plan がない場合、agent は代わりに
仕立てることを提案し（「None of the ready-made plans is an obvious
fit for ...」）、直接選べる plan も並べて表示します。依頼と一緒に入力した設定
（`--depth minimal`、`--learnings off`）は質問の回答に引き継がれ、作業はその設定で始まります。
どの plan が提案されても、自分の intent に合うか確認してください。選ぶのは質問に答えるあなたです。

---

## Adaptive Composer<a id="the-adaptive-composer"></a>

plan が指定も提案もされないときに使われる既定の plan は `classic` です（プロジェクトは
`AWS_AIDLC_DEFAULT_SCOPE` で変更できます）。利用者向けの流れでは、
agent が依頼を読み、既製の plan を提案するか、合うものがなければ仕立てることを
提案します。あなたが回答するまで何も始まりません。composition を強制することもできます。

```
/aidlc compose "harden the deployment pipeline and add observability"
/aidlc-compose "same thing, as a typeable shortcut"
/aidlc compose --report sonar.json     # compose from a scan report
/aidlc --new-scope "..."               # force a custom plan even on a stock match
```

composer agent はタスクを読み、実装のエントロピーの 5 つの要素（intent の曖昧さ、コードベースの構造的な不確実性、検証のエントロピー、リスク、未解決の前提）を推定して、最小限で実行可能な workflow を組み立てます。つまり、成果が依存するすべての成果物を引き続き生み出す、必要最小限の EXECUTE/SKIP の grid です。CodeKB サーバー（任意の外部ツールで、AI-DLC には何も同梱されていません）が設定され索引化されている場合、構造の推定は CodeKB MCP のコールグラフとコンポーネント分析に基づきます。それ以外の場合、composer は範囲を限定したワークスペースのスキャン（brownfield/greenfield、言語）を使います。提案は短い申し出として提示されます。どんな種類の変更に見えるか、composer がどの程度のプロセスを勧めるか、平易な言葉での手順を 2、3 文で述べ、続いて plan の名前、stage 数、承認の質問数を 1 行で示し、さらに承認前に変更できる Guard Policy と scope 設定の行を示します。仕立てた plan が、実行の土台となる標準 scope なら実行する stage や、残す stage が使う stage（その scope が設計上除いているものを超える分）をスキップする場合、提案はそれをすべて挙げた 1 行で一度だけ伝えます（「This plan skips Units Generation, which Contract Design, Functional Design and Code Generation use, and Deployment Execution」）。尋ねれば、agent はスコアの内訳（各要素の LOW/MED/HIGH の区分と根拠）と、すべての EXECUTE と SKIP の理由を示します。既存コードに対しては、仕立てた plan には常に Reverse Engineering が含まれ、再スキャンの前に以前のスキャンが残したコードマップを確認します。ただし composer が CodeKB の根拠を持ち、除外を提案する場合は別です（後述の CodeKB grounding を参照）。plan が作成されると、そのスコアと根拠の取得方法が、作業の最初の監査エントリに残ります。あなたは承認、編集、却下ができます。明示的に承認するまで、何も書き込まれず、workflow は始まりません。plan は承認された作業にだけ適用されるため、依頼しない限り composition が scope 一覧に追加することはありません。承認すると次のようになります。

- 提案が標準 scope に MATCHED した場合、AI-DLC はその scope で直接 workflow を作成します（コードレベルの指摘が多いスキャンレポートは、この形で `bugfix` か `security-patch` に振り分けられるのが普通です）。
- CUSTOM plan の場合、AI-DLC は最も近い適切な標準 scope（walking skeleton がなく、plan の depth 以外の test strategy を持たないもの。そうすることで plan はゲートで示したとおりに実行されます。新規プロジェクトでは、合うものがあれば `bugfix`、`refactor`、`security-patch` ではなく新規作業向けのもの）の上に、plan 独自の stage 変更と depth で、同じターン内に workflow を作成し、scope ファイルは書きません。作業の state には `Plan: <name>`（composer が提案しゲートで示した名前。名前がなければ `tailored plan`）が記録され、`/aidlc status` に表示されます。plan が土台とする scope の名前はそこには出ません。custom plan のゲートには 2 つ目の承認 **Approve and save as scope**（承認して scope として保存）があります。名前を尋ね（composer が提案します）、plan を再利用可能な scope としても保存します。
- 後から plan を保存するには、平易な言葉で依頼します（「save this plan as quick-fix」）。AI-DLC は `aidlc engine scope save --name quick-fix` を実行し、実行中の作業の現在の plan を設定と Guard Policy とともに scope として書き出し、再利用するコマンド（`/aidlc --scope quick-fix "..."`）を示します。保存した scope は標準 scope と同じように解決され、グラフの再コンパイルや engine の再インストールを経ても残り、harness 間で持ち運べます（[保存した scope の格納場所](#where-a-saved-scope-is-stored) を参照）。
- front/report の提案はすべて、空でない `creationDescription` を持ちます。compose の依頼にタスクの本文が含まれていた場合は、その本文をそのまま使います。1 ステップには長すぎる依頼は、派遣時に保存したコピーの名前で示され、composer は作業の短い要約を自分の言葉で書きます。これにより、どんな長さの概要でも 1 ステップに収まり、作成時には元の言葉が保たれます。report のみ、またはタスクのない提案では、承認された指摘や plan から導きます。report のみ、またはタスクのない同一ターン内の作成では、作業をそのゲートに結び付ける composition の `--request` id とともに、リテラルの `--` 区切りの後に、シェルに安全な 1 つの argv 値（シェルで表現するときは POSIX の単一引用符）として渡します。これにより、シェルのメタ文字を含む説明やフラグで始まる説明も、state の Project フィールドと intent-record の slug に保たれます。compose の承認は、scope だけで説明がない状態では続行できません。
- 他の作業がすでにあり、どれも選択されていないプロジェクト（たとえば intent の record がコミットされたリポジトリを新しく clone した場合）では、AI-DLC はまず、承認した plan がその作業の一部なのか、別の新しい作業なのか、その作業への変更なのかを尋ねます。別の新しい作業を選ぶと、承認した plan が stage の変更と設定とともに作成されます。そこで別の標準 plan を指定すると、承認した plan 独自の stage 変更なしで、同じ設定でその plan が始まります。いずれの場合も作業は 1 回だけ始まり、ゲートで言った「skip plan approval」は引き続き適用されます。

**ゲートでの設定:** front/report の提案は、stage の grid に加えて、plan の Guard Policy と 6 つの scope 設定（`sensors`、`learnings`、`summary_confirmation`、`plan_approval`、`collaborators`、`review_cap`）を、グループごとに別の行で 1 行の理由を添えて示します。これにより、composed plan は stage そのものだけでなく、stage 内の儀式も削れます。小さくてよく理解された修正なら、sensors と learnings を off、レビューを助言までに制限して実行するかもしれません。matched の提案は標準 scope の値から始まります。custom plan は stage を独自に選びますが、儀式は `classic` scope、つまり composition なしで得られる workflow の値から始まります。Guard Policy は off、summary confirmation と collaborators は off、レビューは助言、sensors、learnings、plan の承認は on です。composer は、タスクに理由があるときにだけ設定を変え（summary confirmation が on に戻るのは、タスクが非常に曖昧なときだけです）、memory の層が strict に固定していない限り Guard Policy を off に保ちます。ゲートで引き上げることはできます。いずれの場合も、plan が土台とする標準 scope と異なる値は、この作業にだけ適用され、新しい scope ファイルは作られません。保存する plan はその値を frontmatter に格納します。承認前に変更を依頼すれば反映されます。標準 plan の Guard Policy を下げると、その値を持つ標準 scope を土台とする custom plan になります。plan の承認はゲートに表示された値を保つため、土台の標準 scope が確認なしで構築する場合でも、custom plan は on を保ちます。ゲートで「skip plan approval for this work」と言えば、作業はそれを off にした状態で、あなたが設定したものとして作成されます。他の設定が承認ゲートを取り除くことはありません。workflow の途中では、平易な言葉で依頼すれば（「turn sensors off」「give this full reviews」）、ゲートなしで実行中の作業に変更が適用されます（[Ceremony Switches](13-customization.md#ceremony-switches) を参照）。作業に設定したレビューレベルは scope の上限を置き換えるので、レビューを強化しても stage は変わりません。scope 自体のレベルを設定すれば、通常のレビューに戻ります。workflow 途中の compose で composer が自ら提案する設定は、ゲートに表示され、承認した場合にだけ適用されます。workflow の途中で summary confirmation を off にするのは、あなた自身が行う変更です。平易な言葉で依頼するか（「skip the looks correct check from now on」）、ゲートで承認すると、agent は off にして、あなたの言葉と元に戻す方法を 1 行で伝えます。plan の承認を off にできるのは、自分の言葉で依頼するか `/aidlc config set plan-approval off` を入力する、あなただけです。composer が workflow の途中で off を提案することはありません。

**CodeKB grounding（任意）:** CodeKB は、コードベースの事前計算された構造分析（コールグラフ、コンポーネント一覧、パッケージ間の結合）を提供する外部の MCP サーバーです。AI-DLC は同梱も必須にもしていません。なければ composer は範囲を限定したワークスペースのスキャンから構造を評価し、これが通常の経路です。接続した場合、composer はそれを唯一の構造的な根拠とし、提案で引用します（`method: codekb`）。接続方法は harness によって異なります。Claude Code ではプロジェクトの `.mcp.json` にサーバーを追加します（subagent はセッションの MCP サーバーを引き継ぎます）。Codex では `config.toml` に `mcp_servers` のエントリを追加します。opencode では opencode の設定に追加します。Copilot CLI では `~/.copilot/mcp-config.json` に、VS Code では `.vscode/mcp.json` に追加します。Kiro では `.kiro/settings/mcp.json`（または自分の `~/.kiro/settings/mcp.json`）に、`"disabled": true` を付けずに追加します。Kiro CLI の v2 engine ではその後 config をもう一度実行すると composer agent に許可され、v3 engine と Kiro IDE では composer はそのまま利用できます。CodeKB を、フレームワーク自体の「codekb」ディレクトリ（`aidlc/spaces/<space>/codekb/`）と混同しないでください。こちらは Reverse Engineering stage が書き出すローカルの成果物置き場で、MCP サーバーとは無関係です。なお、CodeKB の根拠がある場合、composer は Reverse Engineering のスキップを提案することがあります。提案は、その場合下流の stage がローカルの置き場なしで実行されることを開示しなければならず、あなたがゲートで判断します。

**キーワードの衛生:** 保存した scope は `keywords: []` で作られるため、保存した plan は agent の plan 提案の手順にヒントを持ち込みません。将来の依頼向けにヒントを与えるのは、保存時の明示的な選択です（`scope save --keywords <word,...>`、単語 1 つずつ。他の plan がすでに持つヒントも保存され、保存時に、plan の提案が両方に載せることを 1 行で伝えます）。副作用で付くことはありません。

**進行中の recompose:** workflow の途中で `/aidlc compose` を使うと、実行中の workflow の PENDING の stage を組み替える提案がされます。不要になったものはスキップし、必要だと気づいた未実行の stage は追加します。composer は、完了した stage が実際に解決した内容からエントロピーの要素を再推定するため、提案する切り替えのそれぞれが、スコアを動かした根拠を示します（「feasibility settled the integration questions - risk re-scores MED」）。切り替えは未実行でカーソルより先の stage にだけ適用され（完了した stage と進行中の stage は固定）、残りの stage が必要な入力を欠かないよう厳格に検証され、監査ロックの下で決定論的な `recompose` 動詞を通じて、`RECOMPOSED` 監査イベントとともに反映されます。1 つの承認が stage の変更と設定の両方を含む場合、同じ `recompose` が 1 回の書き込みで両方を適用するので、plan が中途半端に変わった状態になることはありません。summary confirmation の off は専用の設定を通じて行われ、承認した直後に agent が適用します。Construction の最初の EXECUTE stage は、recompose で切り替えられません。これは stage ルーティングの基点を守るものであり、最初の設計 stage のレビューが、動作する統合済み skeleton の証明になるわけではありません。完了した作業は、自身の plan に stage を追加できません。追加を依頼すると、最後の stage より後にそれを実行する plan の名前が示され、選んだ plan に切り替える（`/aidlc --scope <plan>`）と、完了分を保ったまま作業がそこで再開します。

リテラルの動詞は必須ではありません。「what else can we cut? we already know this market」のような普通の会話は、workflow の途中では組み替えの依頼と認識され、同じゲートと同じ `recompose` 動詞を通ります。stage を自分で指定した場合（「can we skip market research?」「drop market-research and team-formation」）は、ゲートなしで直ちに plan が変わり、返答には取り消し方が示されます。`recompose` は、plan が受け付けられない変更は引き続き拒否し、理由を述べます。代わりに plan を指定した場合（「switch this to the express plan」）は、`/aidlc --scope express` と同じように、ゲートなしでその場で作業が切り替わります。完了したものは完了のままで、返答には何が変わったかが示されます。貼り付けた文書内のテキストは、stage を指定したとは決して見なされません。Claude 以外の harness では、リテラルの `/aidlc compose "<request>"` 動詞が、引き続き文書化された確実な経路です。

### 保存した scope の格納場所<a id="where-a-saved-scope-is-stored"></a>

標準 scope は engine のものです。ビルドのたびに harness のツリーに再生成されます。composed plan から保存した scope は *あなたのもの* です。engine は何もこれを生成しないため、他の作業と一緒に格納されます。

| | パス | 役割 |
|---|---|---|
| **Record** | `aidlc/scopes/<name>.md` | 永続的な原本。scope ファイルと、EXECUTE/SKIP の plan を持つ生成された grid 領域を 1 つのファイルにまとめたもの。`aidlc/` ツリーの他のものと一緒にコミットする |
| **Projection** | `<harness>/scopes/aidlc-<name>.md` と `scope-grid.json` の列 | 実行時が読むもの。`aidlc engine graph compile` が record から再生成する |

ここから 2 つのことが言えます。どちらも以前は失敗していたものです。

- **engine の再インストールで scope が失われません。** harness のツリーを置き換えると projection は破棄されますが、次の `graph compile` が record から再構築します。これは特に copy channel で重要です。`scope-grid.json` は生成ファイルで、上書きコピーのたびに置き換わるためです。
- **保存した scope は harness 間で持ち運べます。** record は共有される、ツールに依存しない `aidlc/` ツリーにあるため、`.kiro/` や `.codex/` で作業する協力者は、`graph compile` を 1 回実行すれば、あなたが `.claude/` で保存した scope を解決できます。

以前のリリースで作った composed scope は harness のツリーにしかありません。アップグレード後の最初の `graph compile` が、一度だけその record を書き出します。以降は record が原本です。

#### record の形

センチネルコメントより上は、frontmatter も本文も、自分の Markdown 見出しやコードブロックを含めて自由に編集できます。センチネルの間はすべて生成されます。この領域をファイルの **末尾** として扱ってください。本文はその上に書きます。`graph compile` が harness のツリーに投影するのはその部分だからです。END センチネルより *下* に追記したものは record に残りますが（既存の record を書き換えるものはありません）、harness の scope ファイルには引き継がれません。

````markdown
---
name: my-lean-feature
depth: Standard
keywords: []
---

# my-lean-feature

Whatever you want to write, including a "## Stage Grid" heading of your own.

<!-- BEGIN aidlc composed-scope-grid: generated by `aidlc engine graph compile` — reshape the plan through /aidlc compose, not by editing here -->

```json
{ "stages": { "intent-capture": "EXECUTE", "units-generation": "SKIP" } }
```

<!-- END aidlc composed-scope-grid -->
````

plan の組み替えは、この領域を編集するのではなく `/aidlc compose` で行ってください。手で編集した grid は stage グラフに対して検証されないため、stage が必要な入力を欠く可能性があります。

センチネルより上の編集は問題ありませんが、`graph compile` が harness の scope ファイルを書くのは、それが **存在しない** ときだけで、編集済みのものは上書きしないことに注意してください。そのため record の `depth` や `description` を変えた場合は、`<harness>/scopes/aidlc-<name>.md` を削除して再コンパイルし、再投影してください。plan 自体は常に record から取られるので、影響を受けるのは説明用のフィールドだけです。

#### record が読めないとき

frontmatter、`name`、生成された grid 領域のいずれかを欠く record は、ファイルパスと必要な編集を示して `graph compile` と `aidlc update` を **停止** させます。これはコミットされた作業なので、黙ってスキップされることはありません。指定されたファイルを修復するか、削除してください。harness の projection がまだ残っていれば、次のコンパイルがそこから新しい record を補完します。`/aidlc --doctor` の **Composed scope durability** チェックは、grid の列がない scope ファイル、まだ投影されていない record、scope が解決できなくなった実行可能な workflow を報告します。

---

## 3 つの depth レベル<a id="the-3-depth-levels"></a>

depth は、各 stage が生成する成果物の詳しさを制御します。scope が既定の depth を設定しますが、上書きできます。

| Depth | 成果物の詳しさ | 使う場面 |
|-------|----------------|-------------|
| **Minimal** | 本質的な内容のみ。短い文書、主要な決定、最小限の補足分析。 | 手早い修正、パッチ、概念実証 |
| **Standard** | バランスの取れた詳しさ。完全な要件、根拠を伴うアーキテクチャの決定、十分なテスト計画。 | ほとんどの機能と MVP |
| **Comprehensive** | enterprise 向けの完全な詳しさ。網羅的な要件、コンプライアンスの対応表、詳細な NFR 仕様、完全な監査文書。 | 規制対象の機能、enterprise の導入 |

### depth が stage に与える影響

各 stage で、agent は有効な depth に応じて出力を調整します。

- **Minimal:** 1〜2 ページの成果物、主要な決定のみ、任意のセクションは省略
- **Standard:** 完全な成果物、必須のセクションすべて、簡潔な根拠
- **Comprehensive:** 拡張した成果物、任意のセクションも含む、詳細な正当化、コンプライアンスの相互参照

### depth の上書き

depth は 3 つの時点で変更できます。

1. **`--depth` CLI フラグで** — 呼び出し時に depth を上書きします。
   ```
   /aidlc --depth comprehensive
   /aidlc --scope bugfix --depth standard
   /aidlc --stage code-generation --depth minimal
   ```
2. **scope の確認時** - engine が提案した plan の確認を求めたら、単に確認する代わりに `--depth <level>` を返します
3. **任意の承認ゲートで** — フィードバックの一部として別の depth レベルを依頼します

agent は、セッションごとに一度、最初の完了メッセージで、現在の depth（各文書にどれだけ詳しく
書くか）と test strategy（テストをいくつ書くか）、そしてどの承認ゲートでもどちらの変更も
依頼できることを知らせるよう指示されています。いつでも、自分の言葉か
`/aidlc --depth <level>` で依頼できます。

---

## scope を直接指定する

### scope の明示

```
/aidlc feature
/aidlc bugfix
/aidlc enterprise
```

### 説明を付けた scope

```
/aidlc bugfix Fix the login timeout issue
/aidlc poc Build a quick prototype for the search feature
```

### ユーティリティコマンドで scope を上書き

```
/aidlc --scope bugfix
/aidlc --scope enterprise --stage code-generation
```

`--scope` フラグは、ジャンプ操作のために `--stage`、`--phase`、`--depth` と組み合わせられます。

### depth の上書き

```
/aidlc --depth minimal
/aidlc --scope bugfix --depth comprehensive
/aidlc --scope enterprise --depth standard --stage code-generation
```

`--depth` フラグは、scope の既定の depth レベルを上書きします。有効な値は `minimal`、`standard`、`comprehensive` です（大文字小文字は区別しません）。

### test strategy の上書き

```
/aidlc --test-strategy minimal
/aidlc --depth standard --test-strategy minimal
```

`--test-strategy` フラグは、depth とは独立に test strategy を上書きします。詳しい説明は、下の [3 つの test strategy レベル](#the-3-test-strategy-levels) を参照してください。

---

## 3 つの test strategy レベル<a id="the-3-test-strategy-levels"></a>

test strategy は、**テストをいくつ** 生成するかと **どの種類のテスト** を含めるかを制御します。depth とは独立しています。depth は成果物の詳しさ（文書、図、質問）を制御し、test strategy はテストの量だけを制御します。この分離により、テストの網羅性より速さが重要なときは、Standard の depth の完全な workflow を Minimal のテストで実行できます。

### Minimal — Nyquist モデル

信号処理の Nyquist レート（信号を復元するのに必要な最小の標本化周波数）に着想を得ています。Minimal の test strategy は、すべての要件を検証するのに必要な最小限のテストを、過不足なく生成します。

- **特定した要件ごとにテスト 1 件**（コンポーネント駆動ではなく要件駆動）
- **happy-path の下限:** 対応する要件がなくても、すべてのコンポーネントに少なくとも 1 件の happy-path の単体テストを付ける
- **既定は単体テスト。** bugfix/security-patch の対象を絞った回帰テストは、
  欠陥を再現できる最も狭いレベルがそうであれば、統合テストや E2E を
  使うことがある。無関係なテストの量は Minimal のまま。
- 一般的なプロジェクトで **合計およそ 5〜15 件**
- 緩い指針。安全上重要な文脈で必要なら agent は超えられる

**適した場面:** workshop、トレーニング、概念実証、手早い bugfix。完全なテストスイートに投資せずに正しさを確認したい場面全般。

### Standard — コンポーネントごとのモデル

コンポーネント間の境界を検証する、バランスの取れたテスト網羅です。

- **コンポーネントごとに 5〜8 件**
- **単体テスト + 統合テスト**（コンポーネント間の主要な境界）
- E2E、性能、セキュリティのテストは、NFR 要件が明示的に求める場合のみ
- **テストピラミッドの比率:** 単体 約 75% / 統合 約 20% / E2E 約 5%
- 緩い指針

**適した場面:** ほとんどの機能と MVP。テストに過剰投資せず、十分な網羅性を得られます。

### Comprehensive — 完全網羅モデル

すべてのテスト種類にわたる徹底した網羅です。

- **コンポーネントごとに 10〜15 件**
- **すべてのテスト種類:** 単体 + 統合 + E2E + 性能（NFR がある場合）+ セキュリティ（NFR がある場合）
- **テストピラミッドの比率** はすべての種類にわたって適用
- 緩い指針

**適した場面:** enterprise 向け機能、規制対象のシステム、テスト網羅の監査証跡が必要な場面全般。

### test strategy の既定値の仕組み

ほとんどの core scope は、test strategy を depth から引き継ぎます。そのため `classic` は
本番向けの Standard のテスト下限を、`express` は要件駆動の Minimal の下限を使います。
`workshop` は、教育セッション向けに、Standard の depth で Minimal を明示的に
上書きした設定を保ちます。`--test-strategy` でいつでも上書きできます。

### test strategy の上書き

test strategy は 3 つの時点で変更できます。

1. **`--test-strategy` CLI フラグで** — 呼び出し時に上書きします。
   ```
   /aidlc --test-strategy minimal
   /aidlc --depth standard --test-strategy minimal
   /aidlc --scope bugfix --test-strategy comprehensive
   ```
2. **workflow の途中で** — 実行中の workflow の test strategy を変更します。
   ```
   /aidlc --test-strategy comprehensive
   ```
3. **任意の承認ゲートで** — フィードバックの一部として別の test strategy を依頼します

### よく使う depth と test strategy の組み合わせ

| Depth | Test Strategy | 効果 | 使う場面 |
|-------|--------------|--------|-------------|
| Standard | Standard | 完全な成果物、バランスの取れたテスト | feature、classic などの本番向け scope |
| Standard | Minimal | 完全な成果物、Nyquist テスト | workshop、時間を区切ったセッション |
| Minimal | Minimal | 簡潔な成果物、要件駆動のテスト | express、手早い bugfix、パッチ |
| Comprehensive | Comprehensive | すべて完全 | 規制対象の enterprise 向け機能 |
| Comprehensive | Standard | 完全な成果物、バランスの取れたテスト | 実用的なテストを行う enterprise |
| Minimal | Comprehensive | 簡潔な成果物、徹底したテスト | 確信が必要な重大な bugfix |

---

## 適切な scope の選び方

| 状況 | 推奨 scope |
|-----------|------------------|
| 本番アプリケーションの新機能 | `feature` |
| ゼロからの greenfield の製品 | `mvp` または `feature` |
| 方針の手早い検証 | `poc` |
| 修正すべき既知のバグ | `bugfix` |
| 振る舞いを変えないコードの整理 | `refactor` |
| 新しい AWS 環境や CDK の変更 | `infra` |
| CVE やセキュリティ脆弱性への対応 | `security-patch` |
| コンプライアンスが必要な規制対象の機能 | `enterprise` |
| 最小限の儀式の V1 風 Inception + Construction | `classic` |
| 軽量な要件からデプロイまでの実行 | `express` |
| AI-DLC の workshop やトレーニングラボ | `workshop` |

迷ったら、変更の大きさで plan を選びます。小さくてよく理解された変更なら、
すべての stage を実行する `feature` から始めるのではなく、`express`
（既知のバグなら `bugfix`）から始めて、必要な stage を 1 つ追加します。

```
/aidlc express --add functional-design <the change>
/aidlc bugfix --add functional-design <what is broken>
```

`--add` は、この作業の plan にだけ stage を追加し、scope の残りはそのままにします。
そのため Functional Design を加えた `express` は、引き続きレビュアー、sensor、
learnings の質問、summary confirmation、plan の承認なしで実行されます。
変更でまずコンポーネントに名前を付ける必要がある場合は、代わりに `domain-design` を追加します。
すでに進行中の作業では、`/aidlc --add <stage>` がまだ実行されていない stage を追加します
（[CLI Commands](12-cli-commands.md) の `--skip` / `--add` を参照）。
完全なライフサイクルが必要な本番向けの機能には `feature` を、Ideation や Operation のない
v1 風の Inception と Construction の体験には `classic` を選びます。

---

## 次のステップ

- [Interactive Composer](05-1-interactive-composer.md) — 任意の scope、設定、stage の `/aidlc` コマンドを生成する
- [Phases and Stages](04-phases-and-stages.md) — 各 stage が行うこと
- [Agents](06-agents.md) — どの scope にどの agent が参加するか
- [Skills and Runner Commands](17-skills.md) — bugfix、express、feature、mvp、security-patch 向けの 1 語の `/aidlc-<scope>` runner
- [CLI Commands](12-cli-commands.md) — コマンドの完全なリファレンス
- [Glossary](glossary.md) — 用語のリファレンス
