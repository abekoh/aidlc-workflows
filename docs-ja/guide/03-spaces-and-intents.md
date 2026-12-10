# Spaces と Intents

[最初の workflow](02-your-first-workflow.md) では、1 回の実行を最初から最後まで
追いました。しかし実際の仕事が一度に 1 つだけということはまれです。進行中の機能があるところに
緊急のバグが入り、2 つ目のチームがリポジトリを共有します。この章では、AI-DLC が
**多数の**作業を **1 つの**場所（*workspace*）でどう整理するか、そしてそこを
移動するための 2 つの概念、**space** と **intent** を説明します。

手短に言うと、**intent** は 1 つの作業（ライフサイクルの 1 回の実行）で、
**space** は 1 つのチームの intent、knowledge、practice の世界です。ほとんどの人は
単一の space（`default` と呼びます）で作業し、space を意識することはありません。
intent を開始して切り替えるだけです。この章の残りでは、その仕組みと、すべてが
どこにあるかを説明します。

---

## 1 つの workspace を、取り組んでいる内容で整理する

`aidlc config` を実行すると、選んだ engine が harness 独自のディレクトリ
（Claude Code では `.claude/`、Kiro では `.kiro/`、Codex では `.codex/`、
Cursor では `.cursor/`、opencode と GitHub Copilot では `.aidlc/`）に投影され、
加えてその harness 自身が読むフォルダー（Codex の `.agents/skills/`、
opencode の `.opencode/`、GitHub Copilot の `.github/`）も作られます。レイアウトのうち
harness によって異なるのはこれらの部分*だけ*です。以後、AI-DLC が生み出すものはすべて
プロジェクトのルートにある 1 つの中立な `aidlc/` ディレクトリに置かれます。
どの harness で実行しているかではなく、*何に取り組んでいるか*で整理されます。
見るのは `aidlc/` で、engine ディレクトリを開く必要はありません。

次は、2 つのチームといくつかの進行中の intent がある完全な workspace です
（engine ディレクトリは `.claude/` と表記しています。該当する harness では
`.kiro/` や `.codex/` と読み替えてください）。上から下へ読んでください。これが
この章の残りの土台になるメンタルモデルです。

```
my-project/
│
├── .claude/                      THE ENGINE — tools, hooks, skills, agents.
│                                 (or .kiro/ / .codex/ — the one harness-specific dir)
│                                 You never browse this; it just runs /aidlc.
│
├── aidlc/                        EVERYTHING AI-DLC — neutral, browsable, committed to git
│   ├── active-space              ← cursor: which space you're in (gitignored, per-user)
│   └── spaces/
│       ├── default/              ★ the only space most people ever see
│       │   ├── memory/           THE METHOD — how this team works (committed)
│       │   │   ├── org.md          framework defaults
│       │   │   ├── team.md         your team's practices  (adds to org)
│       │   │   ├── project.md      project-specific practices (adds to org and team)
│       │   │   ├── phases/         phase-scoped rules
│       │   │   └── templates/      your output-format overrides, one per artifact
│       │   │
│       │   ├── knowledge/        DOMAIN KNOWLEDGE — standards an agent reads (committed)
│       │   │   │                   free-form; empty until you add files
│       │   │   ├── documents/      YOUR ORIGINALS — PDFs, Word, Markdown (you own this)
│       │   │   │                     nest them however you like; never reorganised
│       │   │   └── documentkb/     THE CATALOG — derived from documents/ (tool-owned)
│       │   │       ├── index.json     every indexed document, with its state
│       │   │       └── <doc-id>/      metadata.json + extracted content.md
│       │   ├── codekb/           CODE KNOWLEDGE — what each repo is (committed, per-repo)
│       │   │   └── <repo>/          architecture, component inventory, freshness marker
│       │   │
│       │   └── intents/          THE RECORD — one subdir per piece of work
│       │       ├── active-intent   ← cursor: which intent is current (gitignored)
│       │       ├── intents.json    the registry: every intent + its scope/repos/status
│       │       ├── 260620-inventory-api/        ✓ a completed intent
│       │       └── 260624-export-bug/           ◷ an in-flight intent
│       │           ├── aidlc-state.md             where this intent is in the lifecycle
│       │           ├── audit/                     the decision trail
│       │           └── inception/requirements-analysis/requirements.md   …artifacts
│       │
│       └── payments-team/        another SPACE (another team) — identical shape
│           └── memory/  knowledge/  codekb/  intents/
│
├── repo-a/                       YOUR CODE REPOS live as siblings (each its own git)
└── repo-b/                       an intent can span more than one
```

このツリーは、複数のコードリポジトリを持つプロジェクトを示しています。リポジトリが 1 つの
プロジェクトは、リポジトリそのものが workspace になる同じ形です
（[`aidlc/` の置き場所](#where-aidlc-lives)）。

このツリーから取り上げるべき点は 3 つです。これが考え方のすべてです。

- **`aidlc/spaces/<space>/`** は 1 つのチームの自己完結した世界です。method
  （`memory/`）、knowledge、コード knowledge、すべての intent の記録を持ちます。
  `spaces/default/` は最初から用意され、一人の開発者や単一のチームであれば、
  その先を見ることはありません。
- **`intents/<YYMMDD>-<label>/`** は 1 つの作業で、
  [最初の workflow](02-your-first-workflow.md) で埋まっていった実行ごとの記録です。
  `<YYMMDD>` は記録が時系列に並ぶようにするための短い UTC 日付で、`<label>` は短く
  人が読める名前です。識別そのものはディレクトリ名ではなくレジストリ内の UUIDv7 が担うので、
  同じ日に同じ label を持つ 2 つの intent も区別されます。
- **2 つのカーソル**（`active-space` と `active-intent`）は、*今どこにいるか*を記録します。
  ユーザーごと（gitignore 対象）なので、2 人のチームメイトは共有ファイルを奪い合うことなく、
  同時に別々の intent にいられます。

> **古いバージョンからのアップグレードですか。** 以前のリリースは、プロジェクトの
> ルートにある 1 つの平坦なディレクトリに単一の workflow を保持し、新しい実行が上書きして
> いました。workspace モデルはこれを上記の intent ごとの record dir に置き換えるため、
> ほかを潰すことなく多くの作業を並べて保持できます。

---

## Intent — 作業ごとに 1 つ

**intent** は、1 つのタスクに絞った AI-DLC ライフサイクルの 1 回の実行です。
各 intent は、space の `intents.json` レジストリの 1 行（`{uuid, slug, dirName,
scope, repos, status}`）と、その実行の state、監査証跡、成果物を保持する
**record dir** を持ちます。チームが 1 つの Unit を構築する場合は、その行を自身の
record dir に `aidlc-intent.json` として保持するので、1 つの space で同時に始めた
2 つのビルドがファイルを共有することはありません（[Unit を引き受ける](workshop-mode.md#take-a-unit-as-your-teams-own-work)）。`uuid`（UUIDv7）は衝突しない正式な
識別子で、`dirName` は人が読める record dir 名をそのまま記録します。
手作業の編集で末尾のカンマ、コメント、BOM が残っても、すべての行として読み取られます。
何も読み取れない一覧が上書きされることはありません。次の新しい作業が始まると、
そのバイト列を `intents.json.unreadable-<UTC time>` として新しい一覧の隣に残し、
一度だけ知らせます。

行の `status` は intent のライフサイクルです。作成時から `in-flight`、
対象内の最後の gate が閉じると `complete`、完了させない作業を引退させるか
完了した作業を隠すと `archived` です（`/aidlc intent archive
<name>`）。アーカイブは何も削除しません。record dir、監査証跡、Bolt の worktree は
そのまま残り、デフォルトの一覧にその行が表示されなくなるだけです
（`/aidlc intent list --all` では表示されます）。`/aidlc intent unarchive <name>` で、
進行中か完了かを含めて元の状態に戻ります。アーカイブした作業がもう不要になったら、
`/aidlc intent delete <name>` でプロジェクトから取り除き、git で復元できるかを知らせます。

intent を作る専用のコマンドはありません。作業を初めて説明すると、agent がその plan を
提案します。

```
/aidlc Build a REST API for inventory management
```

plan を確認すると、AI-DLC は intent とその record dir を作成し（
[はじめに](01-getting-started.md)の実行例では
`aidlc/spaces/default/intents/261013-inventory-rest-api/`）、それを active な
intent にして、前の章と同じように最初の stage を開始します。

### 2 つ目の作業を始める

ここが workspace の本領です。機能の開発中に、無関係なバグの対応が必要になったと
します。何かをアーカイブしたり init コマンドを実行したりする必要はなく、
新しい作業を説明するだけです。

```
/aidlc Fix the timeout on the export endpoint
```

すでに active な intent がある場合、AI-DLC は、これが現在の機能の続きではなく
*新しい無関係な*作業かもしれないと認識し、最初の intent と並行して 2 つ目の intent を
開始する前に**尋ねます**。

```text
 New request
 Work is already in progress on: "Build a REST API for inventory management". You said: "Fix the
 timeout on the export endpoint". What should I do?
 > 1. Part of the active work
      Continue the current workflow
   2. Separate new piece of work
      Set it up alongside the current one as "bugfix" work (6 stages, 6 approval gates) without changing it
   3. Reshape the active work
      Change how the remaining plan is shaped
   4. Type something.
   5. Chat about this
```

- **2** を選ぶと、AI-DLC は最初の intent の隣に、その選択肢に示された plan と
  規模で 2 つ目の intent を作成します（ここでは agent が `bugfix` を提案しました）。
  選択肢に plan が示されていない場合は、次に新しい作業の plan を選びます。この実行では
  agent は次のように述べました。「I've set up the export timeout fix as a separate piece of
  work using the bug-fix plan, and it's waiting at Requirements Analysis. Your
  inventory API work is unchanged at the feasibility stage.」最初の intent の
  record dir、state、進捗は、離れた時点のまま保たれます。
- **1** を選ぶと、AI-DLC はあなたのメッセージを active な intent の一部として扱います。
- **3** を選ぶと、AI-DLC は active な intent の残りの plan をどう組み直すかを
  あなたと一緒に考えます。

作業を続けてほしいとだけ伝える場合（`/aidlc carry on`、「proceed」、「keep
going」など、自分の言葉で）は何も尋ねません。AI-DLC は言葉を読み取って active な
作業を続けます。作業の現状を尋ねる場合（`/aidlc how far along are
we?` など）も同様で、AI-DLC は status をもとに質問に答えます。プロジェクトに作業が
あるのにまだ何も選択されていない場合は、どれを引き継ぐかを尋ねます。言葉で作業を
指定すると（`/aidlc continue auth`）、その作業を引き継いですぐに続けます。

新しい作業と一緒に入力した設定は、選んだ作業に適用されます。
`/aidlc --depth minimal --learnings off Fix the timeout on the export endpoint`
は同じ質問をします。**2** を選べば新しい intent がその depth と learnings オフで始まり、
**1** か **3** を選べば active な intent に適用されます（**3** では plan を組み直す前に
適用されます）。この方法で下げた Guard Policy も選んだ作業に適用され、AI-DLC は
一度だけそれを伝えます。チームが Guard Policy を strict に固定している場合、
新しい intent は strict で作成されます。plan の名前を先に指定すると
（`/aidlc bugfix Fix the timeout`）、その plan を提案して同じ質問をします。
plan の名前があなた自身の最初の言葉でもある場合（`classic car rental website`）、
アシスタントはどちらの意味かを読み取り、一度尋ねることがあるので、
選んでいない plan のためにあなたの言葉が消費されることはありません。
active な intent と異なる scope を説明付きで入力した場合
（`/aidlc --scope express "add a health endpoint"`）も同様で、新しい作業が先に示されます。
**1** を選べば説明をもとに新しい express の作業が始まり、active な intent はそのまま残ります。
**2** を選べば active な intent が express に変わります。
説明なしの `--scope`（`/aidlc --scope express`）は、尋ねずに active な intent の
scope を変更します。別の plan の名前だけを入力した場合（`/aidlc workshop`）は、
その plan で新しい作業を始める意味かもしれないし、active な intent をそれに移す意味かも
しれません。アシスタントはどちらかを読み取り、判断できない場合は一度尋ねます。
その plan で新しい作業を始める場合は、何かを始める前に作業の目的を尋ねます。

AI-DLC は尋ねずに 2 つ目の intent を作ることはありません。プロンプトが本当に現在の作業の
続き（gate への回答、要件の訂正など）であれば、active な intent にとどまります。
この提案が現れるのは、作業が明らかに別のものである場合だけです。

### intent を切り替える

space 内の intent を一覧表示し、名前（slug）を指定して切り替えます。同じ実行例で、
エクスポートの修正が active な状態からの例です。

```text
> /aidlc intent
Intents in space "default":
  261013-inventory-rest-api  [in-flight]
* 261013-export-timeout-fix  [in-flight]

> /aidlc intent inventory-rest-api
Now working on inventory-rest-api. You were on export-timeout-fix: /aidlc intent export-timeout-fix goes back.
```

`*` は active な intent を示します。

切り替えると、呼び出したセッションの binding が更新され、`active-intent` カーソルにも
書き込まれます。そのセッションの次の `/aidlc` は、止まった場所（同じ stage、同じ state、
同じ監査証跡）から intent を再開します。いくつの intent でも同時に抱えて自由に行き来でき、
それぞれは独立した実行です。

> 引数なしの `/aidlc intent` は読み取り専用で、一覧を表示するだけです。機械可読な出力には
> `--json` を追加します。フラグの全一覧は [CLI コマンド](12-cli-commands.md)を
> 参照してください。

### 1 つのチェックアウトでの同時セッション

稼働中の各セッションは、マシンローカルな binding を
`aidlc/.aidlc-engine/sessions/<session-id>.binding.json` に保持します。binding はその
セッションの space と intent を記録するので、別のターミナルや IDE ウィンドウが共有カーソルを
動かしても、このセッションの workflow が黙って移ることはありません。

binding は intent がどう選ばれたかも記録します。記録を見つけることと、それに参加することは
同じではありません。チームメイトの intent の記録はコミットされているが、あなたの
`active-intent` カーソルはない、というまっさらなクローンでは、唯一の記録が解決されても、
どのセッションも参加していません。最初の `/aidlc` がどの intent で作業するかを尋ね、
セッションが `/aidlc intent <slug>` を実行する（または自分の intent を作成する）か、
このマシンがその記録を選ぶ（別のチャットやターミナルから、`active-intent` カーソルが
その記録を指す）まで、AI-DLC の hook はその記録に触れません。選ばれると、そのチャットは
次のターンで、選択後に開いたチャットと同じように黙って参加します。参加していないチャットに
入力した内容も、intent の記録の外にある、そのチャット自身のメッセージ記録に保持されます。
以前のバージョンが bind したセッションは、カーソルが同じ記録を指していればその intent の
作業を続けます。そうでなければ、その intent への再 bind が提案されます。以前のバージョンが
stamp だけして bind していないセッションは、再開時に stamp に従うので、アップグレードを
またいで開いたままのチャットは自分の intent を続けます。
AI-DLC の worktree コマンドを使わずに作った素の `git worktree`（またはホストがチャットごとに
作るもの）は独自のカーソルを持たずに始まるため、このマシンのメインのチェックアウトが持つ
カーソルを読みます。メインのチェックアウトがいる space を開き、worktree にその intent の
記録があれば intent も開くので、そこのチャットは次の段落のとおりその作業に就きます。
worktree で intent を切り替えると独自の intent カーソルができ、以後メインのチェックアウトの
カーソルは影響しません。就いている intent をアーカイブすると、メインのチェックアウトと
同様に、そこでもその intent は解決されなくなります。メインのチェックアウトにもカーソルが
ない場合は、`/aidlc intent <slug>` で intent を選びます。このマシンで claim した Unit は、
その Unit の intent に数えます。Unit の participant マーカーはチェックアウト全体のもので
intent を指さないため、特定の記録への参加には数えません。

カーソルが作業を指している間に開いたチャットは、その作業に就きます。そこでの `/aidlc` は、
何も尋ねずに現状から作業を続けます。Claude Code、Codex CLI、Kiro CLI (V2)、opencode では、
その作業の検査（Code Generation 中の Plan Approval、レビューの凍結）は、チャットが
そこで最初の AI-DLC の操作（`/aidlc`、回答、依頼したレビュー、設定の変更）をした
時点からチャットに適用されます。そのため、別の用事で同じフォルダーに開いたチャットは、
workflow のないフォルダーと同じように依頼を実行します。Cursor、GitHub Copilot、
Kiro（Kiro IDE、または `kiro-cli --v3` で起動した Kiro CLI）では、コマンドがどのチャットで
実行されているかを AI-DLC に伝えられないため、検査は最初からチャットに適用されます。
AI-DLC がその作業のために作った worktree や、このマシンで claim した Unit は、
どのホストでも最初からチャットに適用されます。

セッションの識別は、次の順序で決まります。

1. hook に渡されるホストのセッション id。
2. harness プロセスから引き継いだ有効な `AIDLC_SESSION_OVERRIDE`、または
   AI-DLC の opencode plugin がチャットで実行する各シェルコマンドに与えるもの
   （opencode の `shell.env` hook）。これにより、1 つの opencode ウィンドウの 2 つの
   チャットはそれぞれ自分の作業を操作します。
3. agent 自身のシェルでホストが指し示すチャット: Codex の `CODEX_THREAD_ID`、
   `CLAUDE_PID` が指すプロセスが生きている間の Claude Code の `CLAUDE_CODE_SESSION_ID`、
   または Kiro CLI の `KIRO_SESSION_ID`。チャット終了後も開いたままのシェルには変数が
   残るため、Claude Code の id はそのチャットのプロセスが生きている間だけ読み、
   pid が終了しているか存在しなければ読みません。唯一の例外は Linux の Claude Code の
   サンドボックスで、実行するコマンドからそのプロセスを隠します。サンドボックスとして
   マークされたコマンド（`SANDBOX_RUNTIME=1`）は、プロセスが見つからなくても、
   Claude Code 自身のそのチャットの記録（設定フォルダーの `sessions/<pid>.json`）が
   残っていれば id を読みます。Kiro CLI はシェルに pid を入れないため、Codex と同様に
   id 単独で成立します。ほかの harness はそこでチャットを指し示しません。
4. 最も近い、生きている PID の祖先エントリー。
5. セッション識別なし。

この方法で見つかった id と、すべての hook ペイロードのセッション id は、チャットや作業の
記録を読む前に、1 つの関門を通ります。ヘルパー自身の id（生成された Codex agent や
レビュースレッド、Kiro CLI の委任、Copilot の subagent のもの）は、それが属するチャットに
対応付けられます。adapter が、両方を示す最初の hook ペイロードからその組を記録します。
これは engine が自力では知り得ない唯一の事実です。次にそのチャットの binding を読み、
まだ binding のないチャット（SessionStart を実行しなかったホスト、またはチャットを開いた後に
hook をインストールした場合）は、最初の接触で、SessionStart が新しいチャットに適用するのと
同じルールで bind されます。このマシンが参加していれば共有カーソルが指す作業に、
そうでなければ記録なしに、黙って bind します。以後チャットはその作業にとどまります。
別のウィンドウで入力した切り替えは、チャットではなくカーソルを動かします。ここの唯一の
記録がまだ選ばれていないというだけで記録なしに bind されたチャットは、入るたびに
読み直されます。カーソルが記録を指すと、同じように黙ってその作業に参加します。
セッション識別がまったくないコマンド（あなた自身のターミナル）は、引き続きカーソルに従います。

識別がわかると、明示的な space や intent の指定が優先され、次にそのセッションの binding、
次に共有の `active-space` と `active-intent` カーソル（既存の唯一の intent と空の workspace の
フォールバックを含む）となります。

ヘッドレス自動化では、個々のツールコマンドではなく harness プロセスに
`AIDLC_SESSION_OVERRIDE` を設定してください。生成されるすべてのツールが同じ識別を
引き継ぎます。この上書きが PID の祖先から見つかったセッションと食い違う場合、
AI-DLC はどちらの workflow も書き込む前に拒否し、所有する会話か、再 bind 用の intent と
space の切り替えコマンドを案内します。
`AIDLC_SESSION_OVERRIDE_SOURCE=payload` は同一ユーザー内の内部的な取り決めであり、
認証されたセキュリティ境界ではありません。両方の変数を意図的に設定することは、
意図した正規のセッション切り替えと同様に扱われます。

カーソルは、互換性のための write-through の state として残ります。そのため、binding のない
古い環境や未対応の環境は、以前とまったく同じように動作します。

セッションの binding は space をまたいで workflow の選択を分離しますが、harness ネイティブの
method の include は依然としてチェックアウト全体で 1 つの面です。すべての include は、
active な space の memory ファイルの git 無視対象のコピー 1 つ、
`aidlc/.aidlc-engine/active-memory/` を読みます。SessionStart と space 切り替えコマンドが、
選択した space のためにこれを書き込みます。そのため、異なる space の 2 つの同時セッションは、
harness が次に配信する space の常駐 rule を互いに上書きすることがあります。この段階では
1 つの space 内の同時 intent をサポートします。複数 space の常駐 method の同時配信は
今後の課題です。

space を切り替えても追跡対象のファイルは変わりません。include はどのチームメイトにも
同じで、`aidlc config` はほかの同梱ファイルと同じように更新します。以前のリリースの
切り替えで include が別の space を指しているインストールは、次の更新で競合なく
同梱ファイルに揃います。

Codex の adapter は、検証した hook ペイロードのセッションをすべての core-hook の子に固定し、
Codex は実行するすべてのコマンドに `CODEX_THREAD_ID` としてセッションを渡します
（0.145.0 以降、AI-DLC が対応する最小バージョン。hook はこれを受け取りません）。
そのためツールはそこから id を読み、すべてのコマンドは agent が書いた言葉のままになります。
macOS のサンドボックスが `ps` を拒否しても Codex の workflow 選択は弱まらず、
同梱の `.codex/rules/default.rules` の接頭辞は agent が実行するものと一致します。
Windows x64 と arm64 では、ネイティブのプロセスハンドル、作成時刻、親 PID が、
Linux や macOS と同じ 2 秒 / 64 祖先の制限内で所有セッションを特定します。
再利用された PID の世代や検証できない祖先は、セッションを選びません。
プロセスを共有する harness は、1 つのプロセスを使うチャット（Kiro IDE のマルチチャットを
含む）を依然として区別できません。複数セッションの opencode では、シェルコマンドが
自分のチャットを持ち（項目 2）、ファイル書き込みの監査行、sensor、to-do リストの同期も
同様です。ペイロードを持つ hook の子はペイロードのセッションに従います。そのような親を
持たないツールは、harness プロセスに有効な `AIDLC_SESSION_OVERRIDE` がない限り、
祖先が利用できないときは共有カーソルにフォールバックします。

既知の制限: これらのプロセス共有チャットでの hook の書き込みと intent や space の
切り替えコマンドは、以前からの v2 の共有カーソルと `.current-session` の動作を保ちます。
そのため、あるチャットが別のチャットの移動や hook の帰属に影響することがあります。
これらの経路のセッションごとの分離は今後の課題です。例外は、Kiro IDE のチャットに
入力した intent や space の切り替えで、どちらの形式でも
（`/aidlc intent switch <name>` や `/aidlc intent <name>`、`space` も同様）、
prompt hook がそのチャットのセッションで実行するため、そのチャットだけを bind します。

---

## Space — チームごとに 1 つ

**space** は 1 つのチームの完全な世界で、独自の `memory/`（method）、`knowledge/`、
`codekb/`、`intents/` を持ちます。この章のここまでの話はすべて、自動的に作成される
`default` という単一の space の中の出来事でした。**一人の開発者や単一のチームであれば、
話はここで終わりです。space に名前を付けることはなく、すべてがそのまま動きます。**

space があるのは、**複数のチームが 1 つのプロジェクトを共有し**、それぞれが衝突せずに
独自の method、knowledge、記録を持ちたい場合のためです。チームの追加は純粋に加算的です。
同じ形の新しい `spaces/<name>/` が `default/` の隣に現れ、何も移動せず、何も
移行しません。

space の作成、一覧、切り替えは、intent のコマンドとそのまま対になるコマンドで行います。

```
/aidlc space                      List all spaces
/aidlc space create payments-team Create a new space, starting from the default space's org rules
/aidlc space switch payments-team Switch the active space to "payments-team"
```

作成すると、何を用意したかが表示されます。

```text
> /aidlc space create payments-team
Space created: payments-team
  memory/org.md (copied from default), team.md, project.md, phases/, templates/, codekb/, knowledge/
Switch to it with /aidlc space payments-team.
```

短い形の `/aidlc space-create <name>` と、引数だけの `/aidlc space <name>` も
使えます。

新しく作った space は、default の space の
`aidlc/spaces/default/memory/org.md`（チームがそこに加えた変更を含む）のコピー、
フレームワーク自身の phase rule、空の新しい `team.md` / `project.md` の practice
ファイルから始まります。新しいチームは別のチームから引き継ぐのではなく、自分の
practice を積み上げます。`knowledge/` と `codekb/` も空で始まります。コピーは一度だけで、
後で default の space の `org.md` を変えても新しい space には反映されません。
[引き継がれるものと引き継がれないもの](#what-carries-over-and-what-doesnt)に、
共有されるものとされないものを一覧しています。

space を切り替えると、次の 2 つが自動的にカーソルに追従します。

1. **AI-DLC 自身の解決処理**: 次に開始する intent と、agent が読み込む practice と
   knowledge は、すべて切り替え先の space のものになります。
2. **harness がコンテキストに読み込む rule**: 切り替えると、新しい space の `memory/`
   ファイルが、harness ネイティブの rule include が読む git 無視対象のコピー
   `aidlc/.aidlc-engine/active-memory/` に書き込まれます（Claude の `@` インポート、
   Kiro CLI の resources、Cursor の rules、opencode の instructions、Copilot の
   `AGENTS.md`。Kiro IDE の steering ファイルは本文そのものを持ち、Codex では engine が
   各ステップに rule を渡します）。そのため次のターンはそのチームの method のもとで
   作業します。

追跡対象のファイルは変わらないので、切り替えがコミット済みのツリーを乱すことはなく、
pull したチームメイトがあなたの space を引き継ぐこともありません。コピーはセッション単位では
なくチェックアウト全体で共有されるため、workflow の記録の選択は bind されたままでも、
異なる space の同時セッションは常駐 method の配信で競合することがあります。

### 今どの space にいるかを知る

Claude Code で AI-DLC のステータスラインを有効にすると、行は現在の作業で始まり、
space が複数になるとその前に space が付きます。シェルのプロンプトが現在のディレクトリを
示すのと同じように、常時表示される「現在地」です（バーと区切りの点はプレーンテキストで
示し、行はウィンドウの端で切れています）。

```text
[AIDLC] default - inventory-rest-api - IDEATION [##--------] 1/4 > Feasibility -- Architect Age...
```

`default` しかない単一チームのユーザーには、space 名はまったく表示されません。どの harness
でも、`/aidlc space` と `/aidlc intent` が現在地を `*` を付けて一覧表示します。

---

## `aidlc/` の置き場所<a id="where-aidlc-lives"></a>

**`aidlc/` は `aidlc config` がインストールするフォルダーに置かれ、そのフォルダーが
workspace になります。** それは実行したフォルダーか、`--project-dir` で指定した
フォルダーです。AI-DLC は git のルートを上位に探しに行きません。サブフォルダーに
インストールすると、そのサブフォルダーは独自の harness フォルダーと独自の `aidlc/` を持ち、
独自の space と intent を持ちます。harness も同じフォルダーで開いてください。

ほとんどのチームは 2 つのレイアウトでまかなえます。

### 1 つのリポジトリ、またはモノレポ

```
inventory-api/        ← run `aidlc config` here; this is the git repo
├── .claude/          the harness files (committed)
├── aidlc/            rules, knowledge, and the record of each piece of work (committed)
├── .gitignore        AI-DLC adds its own marked block
└── src/              your code
```

すべてがコードと一緒に、同じリポジトリ、同じ pull request で移動します。
モノレポも同じレイアウトです。リポジトリのルートで `aidlc config` を実行すると、すべての
パッケージが 1 つの `aidlc/` を共有します。このレイアウトの作業はリポジトリを記録しないので、
生成コードと git 操作はそのフォルダー内にとどまります。ただし、独自の `.git` を持つ直下の
子フォルダー（初期化済みの submodule や入れ子のリポジトリは持ちます）がリポジトリにない
場合に限ります。ある場合、AI-DLC は次のレイアウトと同様に、それらのフォルダーをリポジトリと
して扱います。代わりに 1 つのパッケージのサブフォルダーにインストールすると、そのパッケージは
独自の記録を持つ別の `aidlc/` を持ちます。git は分離されません。git はサブフォルダーから
リポジトリを解決するので、ブランチと worktree はリポジトリ全体のものです。複数のチームが
リポジトリを共有する場合は、チームごとの space（上記の Spaces を参照）の方が適しています。
サブフォルダーへのインストールは、パッケージが本当に独立したプロジェクトである場合にだけ
使ってください。

### 1 つの `aidlc/` の横に複数のリポジトリ

```
my-project/           ← run `aidlc config` here
├── .claude/          the harness files
├── aidlc/            records for work that spans the repos, and repos.json, the optional list of repos to clone (see below)
├── .gitignore
├── checkout-api/     its own git repo
└── checkout-web/     its own git repo
```

コードリポジトリは、`aidlc/` の隣にある、独自の `.git` を持つフォルダーです。
AI-DLC が自分で見つけます（[1 つの intent で複数のリポジトリ](#multiple-repos-in-one-intent)）。
`repos.json` でそれぞれに `path` を指定すれば、workspace フォルダーの横や別のドライブなど、
ディスク上のどこにでも置けます
（[リポジトリの組を宣言する](#declaring-the-repo-set-optional-manifest)）。その場合、
workspace には AI-DLC とその記録だけがあり、コードの pull request にはコードだけが
含まれます。
作業の記録はリポジトリごとではなく `aidlc/` に 1 つだけあるので、両方のリポジトリに
またがる変更は、1 組の要件と 1 つの監査証跡を持ちます。それらのリポジトリの中や、
workspace 内のそれ自体はセットアップされていないフォルダーから実行したコマンドも、
workspace の `aidlc/` を対象にするので、AI-DLC のものがリポジトリのファイルに
書き込まれることはありません。チーム作業では、AI-DLC は各 Unit を誰が取ったかと
共有の plan も、コードリポジトリのリモートに、ブランチと並ぶ独自の git ref として保持します
（ホストがそのような ref を拒否する場合はブランチとして）。
[AI-DLC がコードリポジトリに保持するもの](workshop-mode.md#teams-on-github-flow)を参照してください。

それらを収めるフォルダーは git リポジトリである必要はなく、AI-DLC がリポジトリにする
こともありません。`.git` やプロジェクトファイルがないため、`aidlc config` はフォルダーの
確認を求めることがあります（スクリプトでは `--project-dir` を渡します）。
`aidlc/` にとっての意味は次のとおりです。

- **あなた一人の場合:** 何もする必要はありません。`aidlc/` は追跡されないまま
  ディスクに残ります。
- **チームの場合:** フォルダーで `git init` を実行し、小さな独自の workspace リポジトリと
  して push します。コードリポジトリは独自のリモートを持つ別のリポジトリのままで、
  workspace リポジトリはそれらを追跡してはいけないので、先に除外してください。
  `repos.json` に列挙されたリポジトリは、
  [`aidlc-workspace-sync`](12-cli-commands.md#aidlc-workspace-sync-clone-and-reconcile-the-declared-repo-set)
  ツールが代わりに行います。それ以外はそれぞれに ignore 行を追加します。その後、
  `aidlc/`（リポジトリ一覧 `aidlc/repos.json` はこの中にあります）、チームが持つ場合は
  `aidlc.settings.json`、`aidlc config` が書き込んだ `.claude/` や `.codex/` などの
  harness フォルダーを、ほかのプロジェクトと同様にコミットします。チームメイトは
  workspace リポジトリをクローンし、リポジトリに自分の harness がまだなければそこで
  `aidlc config` を実行し、sync ツールを実行してコードリポジトリを横にクローンします。
- **Codex CLI と Cursor:** Codex は git リポジトリ内でしか hook を見つけず、
  Cursor もリポジトリ外では読み飛ばすことがあります
  （[はじめに](01-getting-started.md)）。どの共有方法でも、フォルダーで `git init` を
  実行してください。

### どのレイアウトを選ぶか

| 状況 | 使うもの |
|---|---|
| コードが 1 つのリポジトリにある | 1 つのリポジトリ: その中にインストールする |
| 1 つの作業が複数のリポジトリを変更する | 1 つの `aidlc/` の横に複数のリポジトリ |
| 複数のチームが同じリポジトリを共有する | 1 つの workspace に、チームごとの space（上記の Spaces を参照） |
| 無関係なプロジェクト | それぞれに別のフォルダーと `aidlc/`。記録、rule、knowledge は共有せず、両方に及ぶのはマシン全体の設定と active なリリースだけ（[引き継がれるもの](#what-carries-over-and-what-doesnt)） |

**途中でリポジトリを分割する場合。** リポジトリの一部が独立したリポジトリになったら
（外の横に移した、または中にクローンした）、agent に新しいリポジトリの場所を伝えてください。
作業の Construction が始まる前なら、agent が `/aidlc intent add-repo` で作業に追加し、
以後すべてのステップが両方のリポジトリを挙げ、各変更は属するリポジトリに入ります。
Construction が始まった後は、一人が構築する作業は
`/aidlc intent add-checkout <folder>` で続けられます。agent がこれを実行し、レビューと
その検査が新しいリポジトリも対象にするようにします。チームが構築する作業は、始めた
リポジトリにとどまります。Unit の push は、Unit が新しいリポジトリで変更した内容を
運ばず、そのことを伝えます。そのコードは構築者がそこでコミットして push します。
分割する時期を選べるチームは、作業と作業の間か、Construction が始まる前に行います。

各レイアウトで何をコミットするかは、
[コミットするものとしないもの](#whats-committed-and-whats-not)を参照してください。

---

## 1 つの intent で複数のリポジトリ<a id="multiple-repos-in-one-intent"></a>

intent は 1 つのリポジトリに限られません。コードリポジトリは workspace フォルダー内の
`aidlc/` の横にある（どれかの中に入れ子になっていない）ため、intent は必要なだけの
リポジトリにまたがれます。

リポジトリの組は **intent の作成時に**確定します。追加で何かを入力する必要はありません。
デフォルトでは、AI-DLC は兄弟のリポジトリ（独自の `.git` を持つ workspace ルート直下の
子すべて）を自動検出し、その組を intent の `intents.json` の行に記録します。以後
Construction では、各 git 操作が自動的に正しいリポジトリに固定されます。

git submodule は、それを持つプロジェクトに独自のコードがある場合（例えば
`git submodule add` で追加した共有ライブラリ）、組には含まれません。そのプロジェクトは
1 リポジトリのプロジェクトで、workspace フォルダーが作業のリポジトリであり、submodule には
手を付けません。submodule だけで構成されるプロジェクトは submodule を記録します。
この動作より前に始めた作業は submodule を記録しています。コードがプロジェクト本体に
書かれる場合、Code Generation は submodule を作業のリポジトリから外すかを一度尋ねます
（フォルダーはそのままです）。

各リポジトリは、あなたが付けたフォルダー名で記録されます。空白、アクセント記号、
アポストロフィ、その他の文字も使えます（`my lib`、`C# lib`、アクセント付きの名前）。
一部の文字は AI-DLC が依存する何かを壊すため、名前にそれを含むフォルダーは作業から
除外され、最初のステップがどのフォルダーかとその理由を伝えます。`<` `>`
`:` `"` `|` `?` `*`（Windows はフォルダー名に使えません）、`&` `^` `%`
（Windows の AI-DLC のコマンド）、カンマ（リポジトリ名の区切り）、`!`、`$`、バッククォートと
併用されたアポストロフィ（Windows の PowerShell と Git Bash の両方で同じように読める
引用の仕方がありません）、`-` という名前や `--` で始まる名前、`@checkout` で終わる名前、
空白で始まるか終わる名前です。

```
my-project/
├── aidlc/          # AI-DLC's records
├── checkout-api/   # repo-a   ┐ both auto-discovered as siblings;
└── checkout-web/   # repo-b   ┘ an intent here can touch either or both
```

リポジトリを記録しない intent は、通常の単一リポジトリの場合です。record dir の詳細は
[成果物リファレンス](14-artifacts-reference.md)を、用語集の
[Multi-repo intent](glossary.md) を参照してください。

### リポジトリの組を宣言する（任意の manifest）<a id="declaring-the-repo-set-optional-manifest"></a>

自動検出には、兄弟のリポジトリがすでにクローンされている必要があります。共有 workspace を
新しくチェックアウトした状態ではクローンされていないため、チームメイトはどのリポジトリを
どこにクローンするかを知らなければなりません。**任意の**リポジトリ一覧
`aidlc/repos.json` はチームの記録とともに保持され、想定されるその組を記録して、
1 つのコマンドで再現できるようにします。2.12 より前のリリースが書き込んでいた
workspace ルートの `repos.json` も引き続き読み込まれます。次の更新で、git が追跡して
いないものは `aidlc/` に移動し、追跡しているものは、更新のコミットに同意したときに
移動します
（[プロジェクトの設定と更新](18-install-and-lifecycle.md#configure-or-refresh-a-project)）。

```json
{
  "repos": [
    { "name": "checkout-api", "url": "git@github.com:your-github-org/checkout-api.git", "branch": "main" },
    { "name": "checkout-web", "url": "https://github.com/your-github-org/checkout-web.git" },
    { "name": "billing", "url": "https://gitlab.example.com/platform/billing.git", "path": "../billing" }
  ]
}
```

- `path` はリポジトリのチェックアウトの場所を示します。workspace からの相対パス
  （`../billing` のように外を指せます）、絶対パス、または workspace フォルダー自体を表す
  `"."` です。`path` がなければ、リポジトリは同じ名前の workspace の子フォルダーです。
  `path` にすでにチェックアウトがあればそのまま使い、空か存在しないフォルダーには
  `url` からクローンします。リポジトリのフォルダーは workspace の中（`"src/billing"`）に
  置くこともでき、workspace 自体がそのフォルダーを gitlink として記録する独自の
  リポジトリである場合も可能です。その場合、各ファイルは自分のリポジトリの下で
  一度だけ数えます。作業が変更する workspace フォルダー自身のファイル（例えば `docs/`
  フォルダー）がある場合は、workspace も `"."` として列挙してください。中のリポジトリだけを
  列挙すると、レビューと変更の確認は workspace のフォルダーを除外します。workspace
  フォルダーにコードを置いていた作業での最初の `intent add-repo` は、そのエントリーを
  代わりに書き込みます。
- `url` は git がクローンできる任意のアドレスです（GitHub の https や SSH、GitLab、
  その他何でも）。空の `url` は未設定とみなします。`url` のないリポジトリはクローンされず、
  sync ツールが `url` の追加方法を示します。
- `org` キー（2.12 より前のリリースが `url` のないリポジトリを
  `git@github.com:<org>/<name>.git` からクローンするのに使っていたもの）は、
  読み込んで無視します。
- `branch` は新しいクローンのチェックアウトを選び、ディスク上にすでにあるリポジトリには
  参考となる期待値です。省略するとリポジトリ自身のデフォルトを使います。
- リポジトリ名は 1 つのフォルダーの名前で、検出されるフォルダーに使える文字
  （上記）を使います。

**あなた自身のパス: `aidlc/repos.local.json`。** ディスクの構成がチームのレイアウトと
異なる場合（例えばクローンが `C:/src` にある）は、`aidlc/` の `aidlc/repos.json` の隣に
`repos.local.json` を置きます。AI-DLC はそこでだけ読み込みます。同じ形式で、
`repos.json` が列挙するリポジトリの `path`、`url`、`branch` だけを読みます。
`repos.json` にない名前は無視され、`--doctor` と sync ツールがそのことを 1 行で伝えます。
コミットされることはありません。AI-DLC 自身の `.gitignore` のブロックに含まれています。

```json
{ "repos": [ { "name": "checkout-api", "path": "C:/src/checkout-api" },
             { "name": "billing", "path": "C:/src/billing" } ] }
```

Windows では、パスはスラッシュで書いてください。ドライブレターを含めたり、別のドライブに
置いたりできます。

リポジトリがどこにあっても、AI-DLC はプロジェクトの一部として扱います。ビルドはそこに
書き込む前に承認済みの plan を待ち、その中の Code Generation の対象は
`<repo>/<path>` と表記されます。リポジトリがファイルの示す場所にない場合、AI-DLC は
どこを探したかと対処方法を伝えます。「billing is not at ../billing, where
repos.json puts it. Clone it there, or give its path in aidlc/repos.local.json.」

**現状から書き出す。** チームが構築する作業がリポジトリを記録し、workspace に
`repos.json` がない場合、AI-DLC は stage の境目で一度だけ（Unit を 1 つずつ構築する
場合は、Unit の stage の最初のステップも境目です）、見つけたリポジトリから書き出すことを
提案します。各リポジトリのフォルダーと、その `origin` が指すアドレス（読むだけで
変更しません。なければ空欄）を書きます。回答は保持され、このクローンでは再び尋ねません。
この一覧はチームメイトのクローン用なので、唯一のリポジトリが workspace フォルダー自体
である作業には尋ねず、1 つのリポジトリでの一人の作業にも尋ねません。チームを選んだとき、
または作業に 2 つ以上のリポジトリがあるときに提示されます。

[CLI コマンド](12-cli-commands.md#aidlc-workspace-sync-clone-and-reconcile-the-declared-repo-set)の
ガイドは、このファイルを読んで不足しているリポジトリをクローンし、gitignore のブロックを
最新に保ち、VSCode のマルチルート workspace を生成する `aidlc-workspace-sync`
ツールを説明しています。

[`/aidlc intent add-repo <name>`](12-cli-commands.md#aidlc-intent-add-repo-name-add-a-sibling-repo-to-work-already-under-way)
もこのファイルを書き込みます。作業に必要だがここで誰もクローンしていないリポジトリは、
そのエントリーからクローンします。エントリーのないリポジトリは、指定したアドレスから
クローンしてエントリーを追加し（ファイルのコメントとレイアウトは保ちます）、アドレスが
なければ尋ねます。`repos.json` に名前だけで列挙されたリポジトリはクローンされません。
行がその `url` を求めるので、エントリーに追加するか `--url` で指定します。
まだ `repos.json` がない場合、ホスト型の `--url`（ホスト、owner、名前）はリポジトリを
列挙したファイルを作成するので、一覧をチームと共有するためにコミットしてください。
ここに書き込まれるアドレスに認証情報が残ることはありません。

manifest は便利のためのもので、第 2 の信頼できる情報源ではありません。**実行時は
ディスクが優先されます。** intent の作成では、`path` がどこを指していてもディスクに
ある宣言済みのリポジトリと、実際に存在するほかのすべての子リポジトリを記録します。
そのためリポジトリはクローンした時点から使え、一度もクローンしていない宣言済みの
リポジトリは単に組に含まれません。唯一のリポジトリが自分自身である workspace
（`"path": "."`）は、1 リポジトリの workspace が常にそうであったように、何も記録しません。
manifest は sync ツールと、宣言した組とディスクがずれたことを知らせる参考情報の
`--doctor` の行も駆動します。（この「workspace manifest」は、パッケージング用ファイルである
harness の `manifest.ts` とは無関係です。）

---

## 引き継がれるものと引き継がれないもの<a id="what-carries-over-and-what-doesnt"></a>

AI-DLC が知っていることはすべてファイルにあるので、共有はフォルダーに従います。
space は 1 つの境界、workspace も境界で、git がファイルを人やマシンの間で運びます。

| 対象 | 同じ space の intent 間 | space 間 | プロジェクト間（別々の `aidlc/` フォルダー） |
|---|---|---|---|
| rule: `org.md`、`team.md`、`project.md`、`phases/` | 共有。各 stage は現在のファイルを読む | 新しい space は default の space の `org.md` とフレームワークの phase rule を一度だけコピーし、`team.md` と `project.md` は空で始まる。以後は何も流れない。ただし lead の rule にも従うチームの Unit ビルドは、自分のものより前に、lead の `team.md` と `project.md` をその場所で読む | ファイルをコピーするか、テンプレートリポジトリから始める（下記）。lead のアドレスで取得した、lead の rule に従うチームの Unit ビルドは、lead のプロジェクトから rule を読み、新しいチャットと新しい stage のたびに読み直す。チームの `memory/` には何もコピーしない（Kiro CLI (V2) では、専門家の brief が、読んだ内容を保持するビルドの記録内の git 無視対象ファイルを示す） |
| 保持する learnings | active な space の `project.md`、昇格させた場合は `team.md` に入る | 共有しない。space ごとに独自のものを持つ | 欲しい行をコピーする |
| あなたのドキュメント（`knowledge/`） | 共有。`associate` はドキュメントの一覧に intent を追加し、繰り返し実行できる。intent のないドキュメントは space 全体のもの | 共有しない。space ごとに独自のフォルダーを持つ | `onboard` はファイルをコピーして取り込み、プロジェクト外のパスは拒否するので、ファイルを相手のプロジェクトにコピーする |
| コード knowledge（`codekb/`） | 共有、リポジトリごと。現在のスキャンは選択して再利用できる | 共有しない。別の space は改めてスキャンする | 各プロジェクトが自分でスキャンする。同じリポジトリのチームメイトのクローンはスキャンを再利用できる |
| 保存した scope（`aidlc/scopes/`） | 共有 | workspace のすべての space で共有 | ファイルをコピーする |
| 出力形式の上書き（`memory/templates/`） | 共有 | space ごと。自分のファイルは新しい space にコピーされない。plugin が同梱するものは自動で届く | ファイルをコピーする |
| 追加した agent（harness フォルダー内） | 共有 | すべての space で共有 | ファイルをコピーする |
| リポジトリ一覧（`repos.json`） | workspace ごとに 1 つ | workspace ごとに 1 つ | プロジェクトごと |
| モデルとフラグのポリシー | 共有 | 共有 | マシンの設定ファイルに一度設定すると、そのマシンのすべてのプロジェクトに適用される。プロジェクト自身の `aidlc.settings.json` は値ごとに上書きするが、bypass はファイル間で積み重なる（[階層](18-install-and-lifecycle.md)）。モデルと effort のポリシーは Cursor と GitHub Copilot には適用されず、すべての agent がツールで選んだモデルを使う。Kiro IDE では 1 つの agent 自身のモデルと effort だけが適用され、プリセットやグループの effort は適用されない。 |
| Kiro CLI のセッションモデルと、プリセットが設定する effort | 共有 | 共有 | 個人の Kiro 設定に保存されるため、すべての Kiro CLI プロジェクトが使う。agent やグループのポリシーの変更は、これを行わない |
| 更新、オフライン、ミラー、CA バンドルの設定 | 共有 | 共有 | マシン専用。プロジェクトのファイルでは設定できない |
| Kiro IDE の Workflows スイッチと、Windows では既定のターミナル | 共有 | 共有 | プロジェクト外の Kiro のユーザー設定に保持する。セットアップは一度尋ね（`aidlc config --yes` は推奨の回答を採用）、`aidlc config trust` が依頼に応じて変更する。その IDE で開くすべてのプロジェクトに適用される |
| Kiro CLI の Workflows スイッチ | 共有 | 共有 | プロジェクト外の自分の Kiro CLI 設定に保持する。Kiro IDE プロジェクトではセットアップが一度尋ね、回答は Kiro IDE のものと別に保持し（`aidlc config --yes` は推奨の回答を採用）、`aidlc config trust --kiro-cli-workflows off|on --yes` が依頼に応じて変更する。Kiro CLI を実行するすべてのプロジェクトに適用される |
| AI-DLC のリリース自体 | 共有 | 共有 | リリースを固定していない（`.aidlc-version` のない）ネイティブプロジェクトは、マシンで active なリリースを実行するので、`aidlc update` はそのようなすべてのプロジェクトを変える（プロジェクト自身のファイルは次の `aidlc config` で追いつく）。コピーしたプロジェクトは、コピーした自分のリリースを実行する |

これらのマシン全体の設定、IDE の選択、active なリリースを除けば、AI-DLC には
2 つのプロジェクトをつなぐものはありません。
チームメイトはリポジトリを pull して共有ファイルを受け取り、
[コミットするものとしないもの](#whats-committed-and-whats-not)にあるユーザーごとの
ファイルが移動することはありません。

### 多数のプロジェクトのための標準

多くのプロジェクトに同じ出発点の rule を与えるには、組織がどこでも使いたい `org.md`、
`team.md`、knowledge ファイルを持つ `aidlc/` を収めたテンプレートリポジトリを用意します。
新しいプロジェクトはそのコピーから始め、独自の `project.md` を追加します。変更を展開する
には、テンプレートを変更し、ほかの変更と同じように pull request で各プロジェクトに
取り込みます。

新しいリリースを上書きコピーしてプロジェクトを更新すると、コピーは default の space の
`org.md` と `phases/` の rule を同梱のものに置き換え、`team.md` と `project.md` は
保ちます。コミット前に git diff を確認してください
（[コピーチャネル](18-install-and-lifecycle.md#copy-channel)）。ネイティブの
`aidlc config` の更新は、すべての space の memory ファイルを保ちます
（[プロジェクトの設定と更新](18-install-and-lifecycle.md#configure-or-refresh-a-project)）。

---

## コミットするものとしないもの<a id="whats-committed-and-whats-not"></a>

`aidlc/` は git にチェックインされ、チームは作業を**共有**します。method、intent の
レジストリ、各 intent の state、監査証跡、成果物はすべてリポジトリと一緒に移動します。
一方、2 種類のファイルは意図的に **gitignore** されます。

| gitignore 対象（ユーザーごと、マシンローカル） | 理由 |
|---|---|
| `aidlc/active-space`、`…/intents/active-intent` | カーソル（「今どこにいるか」）。コミットするとユーザーごとの移動が共有リポジトリの state になり、intent の作成やカーソルの切り替えでチームメイトが衝突する。 |
| `.../intents/<id>/runtime-graph.json`、`.aidlc-*`、`aidlc/.aidlc-engine/sessions/`、`aidlc/.aidlc-active-space-*.tmp` | 派生したマシンローカルな実行時の state。セッションごとの binding と PID の祖先エントリーを含む。 |
| `aidlc/.aidlc-engine/request-text/` | engine に読ませるために agent がファイルに書いた依頼。コマンドが進むと削除される。進まずに残ったものはあなたの言葉であり、共有する作業ではない。 |
| `aidlc/repos.local.json` | ディスクの構成が `repos.json` のチームのレイアウトと異なる場合の、workspace のリポジトリの*あなたの*クローンの場所（[リポジトリの組を宣言する](#declaring-the-repo-set-optional-manifest)を参照）。あなただけのもの。 |
| `.aidlc/worktree-meta.json`、`.aidlc/base-source-listing.tsv` | Unit を並行して構築している間に、その Unit のチェックアウト内に AI-DLC が書くメタデータ。このマシンのものなので、worker の `git add -A` はこれを除外し、Unit の取り込みでもあなたのブランチに運ばれない。 |
| `…/knowledge/documentkb/.journal/` | 進行中のドキュメントのトランザクションごとに 1 つのディレクトリ。一時的でクローンごと。コミットすると、同時に `sync` するたびにマージ競合になる。 |
| `…/knowledge/.sources.local.json` | *このマシン*がリポジトリ外のドキュメントを見つける場所。パスは本質的にマシン固有なので、コミットするとすべてのチームメイトのチェックアウトが壊れる。現在このようなリンクを作るコマンドはない（`onboard` はファイルを `documents/` にコピーする）ため、通常このファイルは目にしない。 |

`aidlc/.aidlc-engine/` はこのコンピューター自身のファイル（セッション、クローン id、
active memory）を持ち、各作業の `.aidlc-engine/` フォルダーはその作業の作業用データ
（レビュー、ローカルの監査ログ、待機中の質問）を持って、作業とともに移動します。
git はどちらも無視します。

space の下のそれ以外のもの（`memory/**`、`knowledge/**`、`codekb/**`、
`intents.json`、各記録の `aidlc-state.md`、`audit/` のシャード、成果物）はコミットされます。
目安は、**カーソルと実行時の作業用データはローカル、共有する作業はコミット**です。

pull、rebase、stash pop で記録の `aidlc-state.md` に git の競合が残った場合
（2 つのクローンが同じ作業を進めた）、次のステップはあなた側の内容から続行し、
git のマーカーなしで記録を書き戻します。相手側がどこにあるかと、そちらを採用する
git コマンドを一度だけ伝えます。git は add するまでファイルを競合状態と表示します。

`knowledge/documents/` と `knowledge/documentkb/` はどちらもコミットされますが、
所有者が異なり、その違いが設計の要です。`documents/` にはあなたの原本があります。
そこでファイルを追加、移動、削除するのはあなたで、フレームワークが整理し直すことは
ありません。`documentkb/` はツールが派生するカタログで、workspace のロックの下で
トランザクションとして書き込まれます。その**インデックス**は再構築できます。
`documentkb/index.json` だけを削除すると、`/aidlc knowledge sync` が、残っている
ドキュメントごとの `metadata.json` から、tombstone を含めて再構築します。
`documentkb/` ツリー全体の削除は別の、復元できない操作です。すべての `metadata.json` も
壊れるため、ドキュメント id と tombstone は失われ、`sync` は残った原本を新しい id を持つ
新しい行として取り込み直します。これが、`documentkb/` の手作業の編集が近道ではなく
誤りである理由でもあります。次の `sync` が、`documents/` の実際の内容に合わせて
戻してしまいます。

---

## 次のステップ

- [Phases と Stages](04-phases-and-stages.md) — 1 つの intent の実行内で何が起こるか
- [Knowledge](08-knowledge.md) — space の `knowledge/` にチームの標準を追加する
- [Rules と学習ループ](09-rules-and-the-learning-loop.md) — space の `memory/` の method をどう作成し、学習するか
- [成果物リファレンス](14-artifacts-reference.md) — intent ごとの record dir の詳細
- [CLI コマンド](12-cli-commands.md) — `space` / `intent` コマンドの全リファレンス
- [用語集](glossary.md) — Space、Intent、Record dir、Multi-repo intent の定義
```
