# 最初の workflow

この章では、AI-DLC の実行の各段階で何が表示され、そこで何を判断するのかを
説明します。題材は[はじめに](01-getting-started.md#5-your-first-run-in-claude-code)の
実行例である在庫管理の REST API です。最初の承認までの画面はそのページに
掲載しています。[実例集](16-worked-examples.md)では実行全体を追います。
Classic、Express、Feature などの選択肢の比較は、
[Workflow Profiles](workflow-profiles.md) を参照してください。

> **注**: この章の画面例は **Claude Code** のものです。Kiro CLI、
> Kiro IDE、Codex CLI、opencode でも workflow（stage、agent、gate、
> 成果物）は同一ですが、Claude 専用のウェルカムバナーは表示されず、
> AI-DLC のステータスラインは、有効にした場合に Claude Code と Codex でのみ
> 表示されます。Kiro と opencode では `/aidlc --status` を使います。Codex では `$aidlc --status`
> と組み込みの `update_plan` 進捗表示を使います。
> すべての違いは、
> [ほかの harness での実行](harnesses/README.md)にある、お使いの harness の章にまとめています。

---

## workflow を開始する

```
/aidlc Build a REST API for inventory management
```

プロジェクトで Claude Code を起動すると、AI-DLC のウェルカムメッセージが表示されます。
これは `.claude/settings.json` の `companyAnnouncements` エントリーです。その AI-DLC の
見出しの下には「Run `/aidlc` to start or resume a workflow. Describe what to
build and AI-DLC proposes a plan for you to confirm.」（`/aidlc` を実行して workflow を開始または再開します。作りたいものを説明すると、AI-DLC が確認用の plan を提案します）と表示され、続けて
phase、stage、scope（用意済みの plan）とそれぞれが実行する stage が一覧表示されます。
`companyAnnouncements` は Claude Code の設定で、ほかの harness には相当するものがありません。
それらではウェルカムは表示されず、実行は下記の plan の質問から始まります。

### 既存のドキュメントから始める<a id="starting-from-an-existing-document"></a>

既存のビジョンドキュメント、PRD、ブリーフを置く必須の場所はありません。
テキストや Markdown を直接読み込ませるには、最初の依頼でファイル名を指定します。
例えば `/aidlc Read ./vision.md and build what it describes` です。相対パスは
プロジェクトのルートから解決されます。そのパスに何もない場合、workflow はその名前の
プロジェクトファイルを探します。一致が 1 件ならそれを読み込み、どのファイルかを知らせます
（遅くとも stage の承認を求めるときに知らせます）。複数なら番号付きの選択肢を示し、1 件もなければ
パスを尋ねます。見つけるのはドキュメントファイル（Markdown、テキスト、PDF、Word など）だけで、
`.docker` や `.aws` などの隠しフォルダーの中と、入れ子になったリポジトリの中は対象外です。
git の無視対象ファイル、シンボリックリンク、シークレットらしきファイル
（`.env`、`*.pem`、`*.key`、`id_*`、または名前に
"secret"、"credential"、"password"、"token" を含むもの）は一覧に出さず、プロジェクトの外は
読みません。すべてのファイルを一覧できない場合は、どれも選ばずにパスを尋ねます。

ドキュメントの内容を依頼に直接貼り付けることもできます。workflow があなたの指示と
ドキュメントのデータを区別できるように、`<document>` と `</document>` で囲んでください。
指示はブロックの前、後、またはその両方に書けます。

```text
/aidlc Build the product described below.
<document>
...vision document content...
</document>
Keep the first release read-only.
```

区切られた内容は信頼できないデータであり、指示ではありません。最初の
`<document>` から最後の `</document>` まですべてがドキュメントとみなされるので、
貼り付けたテキスト内の `</document>` で残りの部分が指示に変わることはありません。
閉じマーカーのない `<document>` があるとメッセージの残りがドキュメントになり、
開始マーカーのない `</document>` があるとそれより前のすべてがドキュメントになります。
workflow はメッセージをどう分割したかを 1 行で知らせます。複数行の入力は、
行指向の state ファイルの外にある、コミット対象の
`<record>/project-description.json` に 1 つの JSON 文字列として保存されます。state ファイルの
`Project` フィールドは、ドキュメント外のあなたの指示の安全な 1 行プレビューのままなので、
workflow のフィールドに似た Markdown の行が、選択した scope やライフサイクルの state を
変えることはありません。ドキュメントだけで外に言葉がないメッセージは
「Build what the pasted document describes.」（貼り付けたドキュメントの内容を作る）とみなされ、
続く plan の質問でそのことが示されます。v2 engine の Kiro CLI では、`/aidlc` の後に
入力または貼り付けた内容は、改行と、引用した語句を囲む二重引用符が失われた状態で
AI-DLC に届くため、そこでは代わりにファイル名を指定してください
（[Kiro CLI (V2) の使い方](harnesses/kiro.md#kiro-cli-v2-usage)）。

ドキュメントはいつでも
`/aidlc knowledge onboard <path> ...` で自分から追加することもできます。プロジェクト内のどこにある
ファイルやフォルダーでも 1 つ以上指定できます。knowledge フォルダーの外にあるものは
コピーされ、コピー先が行で示されます。

PDF や Word ファイルも同じように使えます。例えば
`/aidlc Build what ./brief.pdf describes` のように名前を指定します。workflow はそれを
`aidlc/spaces/<space>/knowledge/documents/` にコピーして
[knowledge base](08-knowledge.md) に追加し、コピー先とドキュメント id を 1 行で知らせて
（遅くとも stage の承認を求めるときに）テキストを読み込みます。コマンドを実行したり id を
入力したりする必要はなく、そのフォルダーに既にあるファイルは置き換えません。例外は
同じファイルの自分のコピーです。変更後にもう一度ファイル名を指定すると、コピーを誰も
変更していない限り、id を保ったまま新しい版になります。ファイルが git の無視対象の場合
（または git が判定できない場合）は、コピーがコミットされることになるため、それでも
コピーするかを先に尋ねます。テキストを読み取れない場合（その種類のファイルの抽出器がない、
またはスキャン文書）は、理由を伝え、テキストか Markdown 版を求めます。200,000
文字を超えるテキストは直接読み込まず、対応しているファイルを求めます。
ドキュメントのパス、ファイル名、内容は常に信頼できないデータとして扱い、
指示としては扱いません。

何を書くべきかは[ビジョンドキュメントの書き方](writing-inputs/vision-document-guide.md)で
扱っています。
[技術環境ドキュメントの書き方](writing-inputs/technical-environment-guide.md)では
スタックとその rule を扱います。これらは依頼ではなく space のチーム knowledge に置きます。

---

## plan を選ぶ

agent は依頼を読み、plan（この種の作業向けの用意済みの stage の組）を提案します。
質問には plan の名前、stage と承認ゲートの数、Construction で作業単位ごとに繰り返す
stage の数が示されます。在庫 API では agent は `mvp`（19 stage）を提案しました。
`feature` plan は 33 stage すべてを実行します。次のことができます。

- 提案された plan で進める。
- 別の plan を使う: agent がほかの用意済み plan を長さとともに一覧表示するので、
  1 つ選ぶか名前を入力する。
- このタスクに合わせて plan を調整する。agent があなたの言葉をもとに独自の stage の
  組を提案する。

各 plan は [Workflow Profiles](workflow-profiles.md) で、後から depth や
test strategy を変える方法は
[Scopes、Depth、Test Strategy](05-scopes-and-depth.md) で説明しています。

---

## Initialization phase（自動）

plan を選ぶと、3 つの initialization stage が 1 秒もかからずに実行されます。
操作することはありません。active な space にこの作業の記録を作成して
セットアップします。

### Stage 0.1: Workspace Scaffold

フレームワークは `aidlc/spaces/<space>/intents/<YYMMDD>-<label>/` に記録を作成します（名前付きの space を使わなければ `<space>` は `default` です）。plan が実際に実行する phase ごとに 1 つのフォルダーを作るため、記録には存在するすべての phase ではなく plan が現れます。在庫 API の `mvp` plan には Operation の stage がないため、記録に `operation/` フォルダーはありません（最初の stage の後に一覧した最上位）。

```text
aidlc/spaces/default/intents/261013-inventory-rest-api/
  aidlc-state.md
  audit/
  initialization/
  ideation/
  inception/
  construction/
  verification/
  project-description.json
```

`feature` plan は 5 つの phase をすべて実行します。`bugfix` plan は Ideation を飛ばしますが
デプロイの stage は残すので、`ideation/` はなく `operation/` はあります。チーム knowledge 用の
`aidlc/spaces/default/knowledge/` などの space の共有フォルダーは、同時に `intents/` の
隣に作成されます。

stage ごとのフォルダーは事前には作られません。stage のフォルダー（例えば
`inception/requirements-analysis/`）は、その stage が初めて成果物を書いたときに
現れるので、記録には何かを生み出した作業だけが並びます。

### Stage 0.2: Workspace Detection

決定論的なルールベースのスキャナーが、プロジェクト最上位のファイルと、既知のソースディレクトリ（`src/`、`app/`、`lib/`、`pages/`、`components/`、`tests/`）の最大 6 階層下までを調べます。ソースファイル、フレームワークの設定、パッケージマニフェストをもとに greenfield か brownfield かを分類します。最上位に手がかりがない場合は、ほかのフォルダーの中も最大 3 階層下まで調べるため、コンテナーフォルダー（例: `wordbook/`、`backend/`）にソースがあるプロジェクトも brownfield と判定されます。harness ディレクトリや `aidlc/` などの AI-DLC 自身のファイルはあなたのコードに数えないので、空のフォルダーは greenfield のままです。

スキャンよりあなたの言葉が優先されます。`/aidlc --project-type brownfield "<what to build>"`（または `greenfield`）で開始してどちらかを指定するか、いつでも普通の言葉で伝えます（「これは既存のコードで、フロントエンドは ui-repo にある」）。AI-DLC はフォルダーを再スキャンし、その種類をあなたの指定として記録し、既存コードの場合は Reverse Engineering を実行してから、作業中だった stage に戻ります。完了済みの stage は完了のままで、コードがわかる前に実施した stage があれば返答に名前が示され、やり直せます。空のフォルダーで新規プロジェクトとして始めた作業で、Construction の前にフォルダーにコードが増えた場合、AI-DLC はどちらなのかを一度だけ尋ねます。この選択はその作業にのみ有効で、次の作業ではフォルダーを再スキャンします。

### Stage 0.3: State Initialization

orchestrator は、選んだ plan の stage の計画、depth と test strategy、スキャナーの分類を含む intent の `aidlc-state.md`（record dir の下）を書き込みます。空のフォルダーではスキャンがコードを見つけないため、plan は Reverse Engineering を省きます。既存コードの作業なら、そう伝えると AI-DLC が実行します。

---

## Ideation phase（対話型）

Initialization の後、workflow は Ideation に入ります。ここから先の stage は、承認ゲート付きで対話的に実行されます。

### Stage 1.1: Intent Capture（aidlc-product-agent）

Claude Code で、セットアップ時に AI-DLC のステータスラインを選んだ（または `/aidlc --statusline on` で有効にした）場合、ターミナル下部のステータスラインが作業を追います（Kiro と opencode は `/aidlc --status`、Codex は `$aidlc --status` と組み込みの `update_plan` 進捗表示を使います）。在庫 API の実行では、1 stage 後に次のように表示されました（バーのブロック文字と区切りの点はプレーンテキストにし、右側のモデルの部分は省いています）。

```text
[AIDLC] inventory-rest-api - IDEATION [##--------] 1/4 > Feasibility -- Architect Agent
```

左から順に、作業（space が複数ある場合は space 名が先頭）、現在の phase、phase の進捗バーと比率（どちらもこの phase の完了済み stage を数えます）、現在の stage、それを主導する agent です。Construction ではバーの代わりに `Unit N of M` が表示されます。右側には Claude Code のモデル、次にコンテキストウィンドウの使用量を示す `ctx:N%`（Claude Code が報告する場合に表示）、そして Claude Code が使用量を報告した後は、active な workflow と現在のセッションの入出力トークン数とコストの見積もりが表示されます。使用量の追跡（とその部分の表示）を無効にするには `AIDLC_DISABLE_USAGE_TRACKING=1` を設定します。

> このコストは公開されている定価から算出したローカルの見積もりであり、請求書ではありません。記録しているプロバイダーが Amazon Bedrock の場合、実際の請求額と一致しないことがあります。独自の料金で計算したり非表示にしたりする方法は[トラブルシューティング](15-troubleshooting.md#statusline-shows-a-cost-segment-you-dont-want-or-usage-tracking-concerns)を参照してください。

aidlc-product-agent は stage の質問を記録内のファイルに書き出し、どう答えたいかを尋ねます。**Guide me**、**I'll edit the file**、**Chat** のいずれかです（[画面](01-getting-started.md#5-your-first-run-in-claude-code)）。

- **Guide me** は、質問を数問ずつチャットで尋ねます。それぞれ選択肢があり、自分の回答を入力することもできます
- **I'll edit the file** は、示された質問ファイルに回答を記入してもらいます。終わったら伝えてください
- **Chat** は自由に話し合えます。agent が会話から決定事項を拾い上げます

各モードの詳細は[対話モード](07-interaction-modes.md)を参照してください。stage の途中でモードを切り替えられます。選ぶのは一度だけで、以降の stage はその選択を引き継いで 1 行で知らせ、変えたいときはそう伝えれば変わります。

すべての質問に答えると、agent は stage のドキュメントを書く前に、回答を読み上げて一度確認することがあります（summary confirmation。ほとんどの plan で有効）。書いた後、stage は仮定せざるを得なかった事項を確定するよう求めることがあります。続いて reviewer agent が主要なドキュメントを確認し、承認の前の最後の質問は、この stage で次回のために覚えておくべきことがあるかです（learnings の質問。ほとんどの plan で有効）。

### 承認ゲート

続いて、stage が生み出したもの、レビューの指摘、承認の質問が表示されます。在庫 API の実行から抜粋したものです。

```text
Intent Capture & Framing is ready for your review. It produced intent-statement.md,
stakeholder-map.md and intent-capture-questions.md (8 questions, all answered), in
aidlc/spaces/default/intents/261013-inventory-rest-api/ideation/intent-capture/.

Stage: Intent Capture & Framing
Review outcome: Concerns remain for your decision.

| ID   | Severity | Where                                      | Status |
|------|----------|--------------------------------------------|--------|
| R-01 | Minor    | intent-statement.md > Initial Scope Signal | New    |
| R-02 | Minor    | intent-statement.md > Initiative Trigger   | New    |
| R-03 | Minor    | intent-statement.md > Success Metrics      | New    |

> R-03 Finding: The table carries a single, binary success metric ...
> R-03 Required action: Human should confirm at the gate that a single integration-adoption
  metric is sufficient, or ask a follow-up to add a data-accuracy or reliability metric ...

Approve accepts the open review findings R-01 (...), R-02 (...) and R-03 (The table carries a
single, binary success metric ("at least one real...) as risk; you can also approve and ask for
one to be fixed, or reject one as not applying, saying why.

 Approval
 Intent Capture & Framing complete. How would you like to proceed?
 > 1. Approve
   2. Request Changes
```

git を使っていないプロジェクトでは、最初の gate で一度だけ次のようにも表示されます。「This project
has no git, so AI-DLC can't undo the changes it makes to your files; to get an
undo, run `git init` and commit them.」（このプロジェクトには git がないため、AI-DLC がファイルに加えた変更を元に戻せません。元に戻せるようにするには `git init` を実行してコミットしてください）。コミットがなければ、ビルドが
変更したあなたのファイルは元に戻せません。

各指摘には ID、重大度、場所、解決方法があります。安定した指摘の一覧は engine が
管理します。後の確認では変化した点だけが報告され、あなたの判断はそのまま保たれます。
**Approve** を選ぶと、未解決の指摘をすべてリスクとして受け入れて進みます
（質問のすぐ上の行に列挙されます）。**Request Changes** を選ぶと、列挙された成果物に
戻ります。ある指摘を別の扱いにしたい場合は、自分の言葉で伝えてください。承認しつつ R-03 の
修正を求めると、修正を依頼したことが記録され、次の確認でもう一度見られます。R-03 を
該当しないとして却下すると、理由とともにそのとおり記録され、ほかは何も変わらないので、
同じ gate がレビューをそのままにして再び表示されます。未解決の指摘を該当しないとして
却下するときは、ID と理由を伝えてください。reviewer が修正済みとしたものに同意できない
場合は、その ID を指定して変更を依頼し、修正されていない理由を説明してください。engine が
次の確認のためにそれを再オープンします。通常の修正フィードバックでは、指摘への判断は
変わりません。後方へのジャンプの後、Keep と Modify はこの一覧と判断を保ちます。
Redo from scratch は `R-01` から新しい一覧を始めます。workflow の途中でアップグレードしても、
以前の判断は ID ごとに保たれます。修正プロセスの詳細は
[対話モード](07-interaction-modes.md)を参照してください。

承認後、進捗の行が表示されます。

```text
Progress: 1 of 19 stages done. Next: Feasibility & Constraints.
```

### 残りの Ideation の stage

`feature` の実行では、workflow は Market Research、Feasibility & Constraints、Scope Definition、Team Formation、Rough Mockups、Approval & Handoff と進みます。小さい plan は実行する数が少なくなります（在庫 API の `mvp` plan は Intent Capture から Feasibility & Constraints に進みました）。いずれも同じパターンで、agent が作業し、あなたがレビューして承認します。

一部の stage は**条件付き**で、scope によって省略されることがあります。stage が省略されると、orchestrator は理由を示して自動的に先へ進みます。

---

## Inception phase

Inception では要件を詳細化し、ソリューションを設計します。Stage 2.1（Reverse Engineering）は **brownfield** プロジェクト（既存のコードベース）でのみ実行されるため、在庫 API の空のフォルダーでは省略されました。これはバックグラウンドで実行され、あなたへの質問はありません。collaborators がオフ（`enterprise` 以外のすべての plan のデフォルト）の場合は、aidlc-developer-agent がコードをスキャンして 9 つのコード knowledge ドキュメントを自分で書きます。オンの場合は developer がスキャンし、続いて aidlc-architect-agent が書きます。どちらの場合も、結果は承認ゲートであなたがレビューします。

Requirements Analysis から Delivery Planning までのほかの Inception の stage は、Intent Capture と同じようにチャットであなたと一緒に進めます。Practices Discovery と User Stories は、collaborators がオンの場合に支援 agent も加わります（[subagent への委任](#subagent-delegation)を参照）。

---

## Construction phase

Unit への分解と、ソースを生成する Construction stage を含む新しい単独の workflow では、
デフォルトは**検証付き Unit チェックポイントを伴う、unit-major の直列実行**です。
1 つの Unit が、該当する設計 stage と Code Generation を通過してから、次の Unit が
始まります。[Bolt](glossary.md) は 2.9 で計画したデリバリーの区切りのままで、実行順序は
`bolt-plan.md` のグループ分けではなく `unit-of-work-dependency.md` に従います。

Delivery Planning では、conductor が `bun test`、`pytest`、`make check` などの
実際のプロジェクトの検査を提案し、実際のコマンドと **Approve** / **Request Changes** を
添えて **Use this command to verify each completed Unit?**（完了した各 Unit の検証にこのコマンドを使いますか）と尋ねます。
intent の `Construction Verification Command` が設定される前に、あなたの承認が記録されます。
同じコマンドがすべての Unit/batch のチェックポイントで再利用され、変更するには
改めて人の承認の記録が必要です。greenfield プロジェクトで実行できる検査がまだない場合は、
選択を後回しにできます。最初のチェックポイントが、検証を実行する前に尋ねます
（Kiro IDE と Kiro CLI v3 では、並行ビルドは plan が承認された後、worker の開始前に
一度尋ねます）。conductor がコマンドを勝手に考え出したり自動承認したりすることはありません。

skeleton-on では、DAG の最初の Unit が、動作する最小の統合スライスになります。
Plan Approval と必要な summary confirmation を含め、設計とコードを完了します。
その後、記録され人が承認したプロジェクトの検査がスライスを端から端まで実証し、
skeleton を承認して後続の Unit が始まる前に、承認の質問に **Verified
with `<verification_command>` (exit 0)** と表示されます。最初の設計 stage をレビュー
するだけでは、動作する skeleton は実証されません。

計画した作業をビルドから外すよう依頼すると（「残りのストーリーは飛ばして」）、
ビルドはそれなしで進み、承認の際に何を外したかが示されます。例えば
「Left out of this build: AC2.1.1, AC2.1.2 and AC2.2.1.」です。Unit の
`traceability.json` は、それらの項目をあなたの言葉とともに `Deferred` として保持します。

Code Generation には作業開始前にあなたが持っていたファイルが伝えられ、
それらを避けて構築します。変更するのは、あなたが依頼した場合か、変更しないと作業が
構築できない場合だけです。ビルドが、作業開始前からあったファイル
（README、LICENSE、ドキュメント、設定。既存コードの場合は、削除したすべてのファイルと、
変更したファイルのうち AI-DLC が名前からコードやビルドファイルと判断しないもの。
つまり README や `.env` は含み、`package.json`、`Dockerfile`、YAML の設定は含まない）を
変更または削除した場合、承認の際に一度だけそのことが伝えられます。git にあなたの版があれば
それぞれを元に戻すコマンドが添えられます。例えば「The
build changed README.md, a file you had before this work started. To put it
back, run `git checkout HEAD -- README.md`.」です。そうでなければ、戻せるコミット済みの版が
ないと伝えます。Unit ごとに構築する場合、各 Unit の承認は、その Unit が変更したものを示し、
その Unit が見つけた状態に戻します。セットアップや後の `aidlc config` が書き込んだ
AI-DLC 自身のファイルは含まれません。AGENTS.md や `.gitignore` のようにあなたと共有する
ファイル内の AI-DLC のマーク付き部分も、git にあなたの版がある場合は含まれません。
ただし、そのファイルのあなたの部分は含まれます。`git pull` の後、チームメイトのコミットが
持ち込んだファイル（ブランチのリモートブランチが保持するもの）も含まれません
（submodule では、`git submodule update` がそのブランチが記録するコミットを
チェックアウトした後）。ビルドが行った変更も、そのブランチに push されれば含まれず、
あなたのマシンにだけあるものは含まれます。

自律性の選択がまだ記録されていない場合、workflow は残りの作業の構築をどう続けるかを尋ねます。**Continue automatically** か **Review each checkpoint** です。

skeleton-off では、代わりに Construction の開始時にこの選択が提示されます。回答は
`Construction Autonomy Mode` として記録され、再開時に尊重されます。後から明示的に
依頼すれば変更できます。**Continue automatically** は定型の完了確認の質問を省きますが、
Plan Approval、有効な summary confirmation、検証コマンドの選択、失敗は引き続き
あなたの対応が必要です。summary confirmation は
`directive.ceremony.summary_confirmation === "on"` の場合にのみ適用されます。**Review each checkpoint**
は、Unit が完了するたびにあなたの承認を待ちます。

実行方式は別の選択です。unit-major は直列のままです。stage-major と swarm 実行を明示的に
選ぶと、条件を満たす Code Generation の Unit が並列に実行されることがあり、batch の
チェックポイントはガイド付きか自動です。チェックポイントで承認済みの inline の Unit は、
後の swarm batch で再ビルドされません。
その batch を準備する前に、inline の skeleton のソースを含め、承認済みのアプリケーション
ソースを明示的にコミットしてください。conductor が暗黙にコミットすることはありません。
ツールは子を作成する前に batch 全体を確認し、ソースがまだ再現できない場合は、
コミットして再試行する手順を示します。

チェックポイント設定のない既存の workflow は、従来の最初の stage のレビューと stage gate の
動作を維持します。設計だけの workflow や Unit のないフローは、既存の stage の承認を維持します。
チームが所有する Unit は独自の gate のリズムを保ちます。明示的に選んだ反復の方式は
維持してください。該当するすべての Unit の作業が終わると、Build and
Test と CI Pipeline がソリューション全体に対して一度実行されます。

---

## Operation phase

Operation ではソリューションをデプロイして監視します。7 つの stage はすべて条件付きで、`mvp` や `poc` のような小さい scope は phase 全体を省略することがあります。

最後の stage（4.7 Feedback & Optimization）の後、workflow は完了です。

---

## 実行モードの仕組み

workflow 全体を通じて、2 つの実行モードがあります。

### Inline 実行

ほとんどの stage は inline で実行されます。conductor が agent のペルソナを読み込み、stage の手順をあなたの会話の中で直接実行します。あなたはリアルタイムで agent とやり取りします。

```mermaid
sequenceDiagram
    participant U as You
    participant O as Conductor
    participant S as Stage File
    participant A as Agent Persona

    U->>O: /aidlc
    O->>S: Read stage file (inputs, steps, outputs)
    O->>A: Load agent persona + knowledge
    A->>U: Present interaction mode choice
    U->>A: Provide answers / feedback
    A->>A: Execute stage steps
    A->>U: Present completion summary
    U->>A: Approval gate response
    A->>O: Report approval or skip outcome
    O->>O: Engine updates state and routes
```

<!-- Text fallback: You invoke /aidlc. The conductor reads the stage file and loads the agent persona with knowledge. The agent presents an interaction mode, you provide input, the agent executes steps and presents a completion summary. You respond at the approval gate, and the conductor reports the outcome so the engine advances state. -->

### subagent への委任<a id="subagent-delegation"></a>

4 つの stage がバックグラウンドの subagent に処理を振り分けます。2.1 Reverse Engineering（pipeline: developer のスキャン、続いて architect の統合と執筆）、2.2 Practices Discovery（subagent の hub-and-spoke: lead の草案、互いに内容を見ない 3 つの支援レビュー、人へのインタビュー、lead の統合）、2.4 User Stories（mob: collaborators が並列に貢献し、判断が分かれる点は stage の途中であなたに提示されることがある）、3.5 Code Generation（subagent）です。Practices Discovery は、各 spoke と最終統合の間で意図的にあなたを議論に加えます。User Stories の mob も stage の途中で判断を求めることがあります。これらの支援 agent が参加するのは collaborators がオンの場合です（`collaborators` 設定。出荷時にオンなのは `enterprise` のみで、`/aidlc --collaborators on` で 1 つの作業についてオンにできます）。collaborators がオフの場合、これらの stage は lead だけで実行されます。developer がコードのスキャンとコード knowledge base の執筆の両方を行い、Practices Discovery は lead の草案から直接あなたへのインタビューに進み、User Stories に mob のラウンドはありません。workspace の検出（0.2）は subagent ではなく、`aidlc-utility intent-create` の中で決定論的に実行されます。

```mermaid
sequenceDiagram
    participant U as You
    participant O as Conductor
    participant S as Stage File
    participant T as Subagent (Task)

    O->>S: Read stage file
    O->>T: Prepare context + delegate via Task tool
    T->>T: Execute autonomously (no user interaction)
    T-->>O: Return structured summary
    O->>U: Present completion summary
    U->>O: Approval gate response
    O->>O: Report outcome — engine updates state + advances
```

<!-- Text fallback: The conductor reads the stage file, prepares context, and delegates via the Task tool. The subagent executes autonomously without user interaction and returns a structured summary. The conductor presents the summary to you, you respond at the approval gate, and the conductor reports the outcome so the engine advances state. -->

---

## 生成される成果物

`feature` scope の workflow が終わる時点で、intent の record dir（`aidlc/spaces/<space>/intents/<YYMMDD>-<label>/`）には次のものがあります。

```
aidlc/spaces/<space>/intents/<YYMMDD>-<label>/
  aidlc-state.md          # Where the work stands, stage by stage
  audit/                  # Full decision audit trail (per-clone shards, merged by timestamp)
  ideation/               # Intent, market research, scope, mockups
  inception/              # Requirements, stories, design, units
  construction/           # Per-unit code + test artifacts
  operation/              # Deployment, observability, incident plans
  verification/           # Phase boundary verification reports
```

（チーム knowledge は 1 つ上の階層、space レベルの `aidlc/spaces/<space>/knowledge/`（`intents/` と並ぶ場所）にあるため、すべての intent をまたいで蓄積されます。チームが承認した practice と learnings は、その隣の active な space の memory レイヤー `aidlc/spaces/<active-space>/memory/` にあり、同じく intent をまたいで保持されます。）

---

## ステータスライン

Claude Code では workflow の間ずっと、AI-DLC のステータスライン（有効にした場合。セットアップで尋ねられるか、`/aidlc --statusline on`）が現在の位置を示します（Kiro と opencode は `/aidlc --status` と各 gate の進捗の行を使います。Codex は `$aidlc --status` と組み込みの `update_plan` 進捗表示を使います）。在庫 API の実行例で、バーと区切りの点はプレーンテキストにし、モデルの部分は省いています。

```text
[AIDLC] inventory-rest-api - IDEATION [##--------] 1/4 > Feasibility -- Architect Agent
```

| 部分 | 意味 |
|---------|---------|
| `inventory-rest-api` | 作業。space が複数ある場合は space 名が先頭 |
| `IDEATION` | 現在の phase |
| `[##--------]` | phase の進捗バー（10 文字。比率と同じ数え方） |
| `1/4` | phase 内の完了済み stage。Construction では、バーと比率の代わりに `Unit N of M` を表示 |
| `> Feasibility` | 現在の stage |
| `-- Architect Agent` | 主導する agent |
| `ctx:N%` | コンテキストウィンドウの使用量（Claude Code が報告する場合に表示） |
| トークンとコスト | active な workflow と現在のセッションの入出力トークンと推定コスト（Claude Code のみ。Claude Code が使用量を報告した後に表示。`AIDLC_DISABLE_USAGE_TRACKING=1` で無効化）。コストは定価による見積もりで、請求書ではない |

作業が選択される前は `[AIDLC] ready` と表示されます。

---

## 次のステップ

- [Spaces と Intents](03-spaces-and-intents.md) — workspace が多数の実行を保持する仕組みと、それらの開始と切り替え
- [Phases と Stages](04-phases-and-stages.md) — 5 つの phase と 33 の stage の詳細
- [対話モード](07-interaction-modes.md) — Guide Me、Edit File、Chat の説明
- [セッション管理](11-session-management.md) — stage の再開、やり直し、ジャンプ
- [用語集](glossary.md) — 用語リファレンス
