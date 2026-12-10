# CLI コマンド

AI-DLC には、ユーザー向けのコマンド系統が 2 つあります。harness のチャットコマンドは
`/aidlc`（Codex では `$aidlc`）を通じて workflow を進めます。インストールされた
ネイティブの `aidlc` コマンドは、プロジェクトを初期化し、マシンのライフサイクル、
診断、ライフサイクルの各経路を提供します。

> **呼び出しのプレフィックスは harness ごとに異なります。** Claude Code、Kiro IDE、Kiro CLI、
> Cursor、opencode、GitHub Copilot では `/aidlc` と入力します。Codex CLI では `$aidlc`（または
> `/skills` → aidlc）です。以下のフラグと挙動はどちらでも同じで、
> 変わるのはプレフィックスだけです。例では `/aidlc` を使うので、Codex では
> `$aidlc` に読み替えてください。harness ガイドは [Kiro](harnesses/kiro.md)、
> [Kiro CLI (V2)](harnesses/kiro.md#kiro-cli-v2)、[Codex CLI](harnesses/codex-cli.md)、
> [Cursor](harnesses/cursor.md)、[opencode](harnesses/opencode.md)、
> [GitHub Copilot](harnesses/copilot.md) を参照してください。

> **Cursor のショートカット。** Cursor は `/aidlc-status`、
> `/aidlc-jump --stage <slug|#>`（または `--phase <name|#>`）、
> `/aidlc-scope <name>` もネイティブの skill として提供します。これらは下記の対応する
> `/aidlc` の形式をまとめたもので、同じ engine を使います。別名であって、別の状態
> 経路ではありません。

---

## クイックリファレンス

| コマンド | 説明 |
|---------|-------------|
| `/aidlc [scope]` | scope を明示して新しい workflow を開始する |
| `/aidlc [description]` | 新しい workflow を開始する。agent が説明文から計画を提案する（合うものがなければ組み立てを提案する） |
| `/aidlc compose "<task>"` | adaptive composer を強制的に使う: タスクに合わせた EXECUTE/SKIP 計画を提案する |
| `/aidlc compose --report <path>` | スキャンレポートから組み立てる（指摘をトリアージして、小さな修正・出荷の実行にまとめる） |
| `/aidlc --new-scope '<task>'` | 標準の scope が合う場合でも、composer に独自の計画を合成させる |
| `/aidlc` | 開いている workflow を再開する。まだ作業がなければ、何を作りたいかを agent が尋ねる |
| `/aidlc park` | アクティブな workflow を現在の stage の境界で一時停止し、後のセッションや別の人に引き継げるようにする |
| `/aidlc team-board [--snapshot] [--space <name>] [--intent <name>]` | 読み取り専用の Team Construction ボード（Unit の進捗、claim、マージ準備状況） |
| `/aidlc intent [name]` | アクティブな space の intent を一覧表示する（`--all` はアーカイブ済みを含む）。または既存の intent に切り替える |
| `/aidlc intent archive <name>` | 進行中または完了した intent を、記録を削除せずに引退させる。`unarchive <name>` で戻せる |
| `/aidlc intent delete <name>` | アーカイブ済みの作業を削除する: そのファイルと一覧内の位置がなくなり、git で戻せるかどうかを知らせる |
| `/aidlc intent add-repo <name> [--path <folder>] [--url <address>]` | どの stage でも、アクティブな作業に repo を追加する。`repos.json` が指す場所、または指定したフォルダから追加し、まだここになければ先に clone する。`remove-repo <name>` は repo を外す（最後の 1 つを外せるのは、作業が workspace フォルダに戻る場合だけ: プロジェクトの git submodule はどの stage でも、その他の repo は Construction より前のみ） |
| `/aidlc intent set-repos <name,...>` | アクティブな作業が対象とする兄弟 repo を正確に設定する。`--all` は記録済みの repo をすべて保持する |
| `/aidlc intent add-checkout <path>` | harness フォルダ内またはプロジェクト外の worktree にあるコードもレビューの対象にする。`remove-checkout <path>` で外す |
| `/aidlc space [name]` | space を一覧表示する。または既存の space に切り替える |
| `/aidlc space-create <name>` | default space の org rule と、空の team および project のプラクティスから始まる新しい space を作成する |
| `/aidlc knowledge <verb>` | 自分のドキュメントを索引化して読む（`onboard`、`sync`、`list`、`show`、`associate`、`dissociate`、`rebind`、`summarize`） |
| `/aidlc <plugin command> [args]` | インストール済みの plugin が追加するコマンドを実行する（ターミナルでは `aidlc <name>`）。`aidlc --help` は plugin ごとに一覧表示する |
| `/aidlc --status` | 読み取り専用のステータス要約を表示する |
| `/aidlc --config [section]` | 対話形式でプロジェクトのポリシーを設定し、正確で決定的な config フラグとして反映する |
| `/aidlc --claim <unit> [--team <label>] [--rhythm <per-stage\|unit-end>]` | team が担当する未着手の Unit をアトミックに claim し、この checkout をその試行に結び付ける |
| `/aidlc --release <unit>` | tombstone を発行して、unscoped main から有効な Unit claim を解放する |
| `/aidlc unit assign --here <unit>` | リードのプロジェクトで、Unit をここで構築する: 通常の take と同様に、その claim はリードのプロジェクトのために取られる |
| `/aidlc unit take <unit> --plan <work id> --from <address>` | そのアドレスのコードリポジトリで共有されているリードの計画の Unit を、自分の team の作業として引き受ける。または、その構築を引き継ぐ |
| `/aidlc unit push [--later] [--remote <repo>=<name>] [--branch <name>] [--commit-message-file <file>] [--finish-merge] [--merge-main [--put-aside]] [--undo-merge] [--replace] [--to-fork]` | Unit の構築中に、各 repo の自分のブランチへ、その Unit のファイルだけを正確に commit して push し、結果をリードのプロジェクトに送り返す |
| `/aidlc unit send-back <unit>` | リードのプロジェクトで、引き受けられた Unit を Build and Test から、失敗内容の言葉を添えて差し戻す |
| `/aidlc unit propose --input <file>` | Unit の構築中に、その Unit が承認されたときの入力への変更をリードに送る |
| `/aidlc unit rebase` | 早めに開始した Unit の構築で、待っていた Unit がマージされたブランチ上に移す |
| `/aidlc unit amend <unit> --input <file> --answer <approve\|reject>` | リードのプロジェクトで、構築担当者が提案した変更に、自分の言葉で回答する |
| `/aidlc unit lead-sign-off on\|off` | リードのプロジェクトで、引き受けられた各 Unit の結果が自分の sign-off を待つかどうかを設定する（デフォルトは off） |
| `/aidlc unit plan-change keep\|take-out --tip <commit>` | リードのプロジェクトで、ここで行っていない共有計画の変更についての質問に回答する: 変更を残すか、次に計画へ書き込むときに、最後に自分が持っていた状態へ戻す |
| `/aidlc unit lead-here [--off]` | 計画を作っていない checkout（別のマシンにいるリード）で、そこで作業をリードしているというリード本人の言葉を記録し、リード向けの質問がそこに出るようにする。`--off` でその言葉を取り消す |
| `/aidlc unit sign-off <unit>` | リードのプロジェクトで、Unit の結果を自分の言葉で sign-off する |
| `/aidlc unit turned-down <unit> --repo <repo>` | リードのプロジェクトで、team の Unit の 1 つの repo を、自分の言葉を添えて team に差し戻す |
| `/aidlc unit merged <unit> --repo <repo> [--pull-request <n>]` | リードのプロジェクトで、ボードに見えない場所でマージされた team の Unit の 1 つの repo を、自分の言葉でマージ済みと数える。`--pull-request <n>` を付けると、その pull request をそこでの Unit の構築として指定する |
| `/aidlc unit adopt <unit>` | 新しい clone で、checkout 済みの有効な claim ブランチを引き継ぐ |
| `/aidlc unit participate` | この clone を、ガイド付きの Unit-claim 選択の対象にする |
| `/aidlc unit catch-up` | リードのプロジェクトで、Build and Test の前に、マージ済みの Unit を持たないここの各 repo を remote の最新に追いつかせる（fast-forward のみ） |
| `/aidlc unit share [--plan [--repo <name or address>] [--carry-words] [--stands <unit>=here\|plan[,...]] [--visible \| --off-branch [--tip <plan commit>]] [--main]] [--branch \| --back] [--commit-message-file <file>]` | ここの作業を commit して integration ブランチを push し、その Unit を引き受けられるように、または取り込まれた Unit が見えるようにする。`--plan` は AI-DLC の記録だけを commit し、各 Unit が引き受けた人の workspace で構築される作業では、代わりに計画を 1 つのコードリポジトリ（作業の最初の repo、または `--repo` で指定したもの。共有後は `--repo` でそこへ移動）に置き、ここでは何も commit しない。`--visible` は人が開けるブランチに計画を置き、`--off-branch` はそのブランチから再び外す。`--main` は、計画がこのリポジトリにあり、Unit のコードがここで構築されない場合に、さらに AI-DLC の記録を commit して integration ブランチを push する。`--branch` は pull request 用に、share の commit を専用のブランチに push する。`--back` は、その commit が integration ブランチに入ったら、integration ブランチに戻る |
| `/aidlc unit commit-record [--update [--leave <path>]...] [--commit-message-file <file>]` | `aidlc/` 内の AI-DLC の記録（およびまだプロジェクトルートにある `repos.json`）だけをこのブランチに commit し、何も push しない。`--update` を付けると、代わりに更新で変わった AI-DLC 自身のファイルを commit する |
| `/aidlc unit publish <unit> [--commit [--include <path>]...]` | scope された checkout の、クリーンで commit 済みの候補を、CAS でその claim ref に発行する。`--commit` は先に Unit 自身の作業を commit し、`--include` は除外された新しいファイルやフォルダを含める |
| `/aidlc unit pin <unit>` | unscoped main から、完成した候補の OID を 1 つ固定して検証する |
| `/aidlc unit gate <unit> ...` | 固定した OID と世代に対するマージ判断を記録する |
| `/aidlc unit land <unit> ...` | 再開可能な git → state → audit の取り込みトランザクションを実行する |
| `/aidlc unit merge-status <unit>` | ローカルの固定マージのトランザクションジャーナルを読む |
| `/aidlc unit status` | 現在の claim 可能、claim 済み、依存関係でブロックされている Unit の集合を読む |
| `/aidlc --doctor [--check-updates]` | ヘルスチェックを実行する。このフラグを明示すると更新メタデータを再取得する |
| `/aidlc --doctor --export` | 新たにヘルスチェックを実行し、共有用の小さな秘匿処理済み診断レポートを書き出す |
| `/aidlc --stage <slug\|#>` | 特定の stage にジャンプする |
| `/aidlc --stage <slug> --single` | workflow を進めずに、1 つの stage を単独で実行する |
| `/aidlc --phase <name\|#>` | phase の先頭にジャンプする |
| `/aidlc --scope <name>` | アクティブな scope を変更する。scope、設定、stage の変更を含む開始コマンドを生成するには、[Interactive Composer](05-1-interactive-composer.md) を使う |
| `/aidlc --depth <level>` | depth レベルを上書きする（minimal、standard、comprehensive） |
| `/aidlc --test-strategy <level>` | test strategy を上書きする（minimal、standard、comprehensive） |
| `/aidlc --project-type <type>` | この作業が新規プロジェクトか既存コードかを指定する（greenfield、brownfield）。workflow の途中では再スキャンし、既存コードなら Reverse Engineering を実行する |
| `/aidlc --review <class>` | この実行の stage レビューを設定し、scope の上限を置き換える（adversarial、advisory、none） |
| `/aidlc --guard-policy <value>` | この作業で guard がどこまで脇に退くかを設定する（strict、relaxed、off）。`--change-control` はその廃止された名前 |
| `/aidlc --sensors <on\|off>` | この intent の sensor の自動実行と blocking sensor のチェックを設定する |
| `/aidlc --learnings <on\|off>` | この intent の学習日誌と learning gate の儀式を設定する |
| `/aidlc --summary-confirmation <on\|off>` | この intent の統合要約の確認チェックポイントを設定する |
| `/aidlc --plan-approval <on\|off>` | この intent で、各コード計画を構築前に承認のために提示するかを設定する（off にできるのは本人だけ） |
| `/aidlc --collaborators <on\|off>` | この intent で、stage がサポート agent を参加させるか、lead agent だけで実行するかを設定する |
| `/aidlc --statusline <on\|off>` | ステータス行に AI-DLC の進捗を表示する、または元の表示に戻す（Claude Code: 自分のみ、Codex: プロジェクトの全員） |
| `/aidlc config get <key>` | アクティブな workflow の config を表示する（`depth`、`test-strategy`、`review`、`guard-policy`、`sensors`、`learnings`、`summary-confirmation`、`plan-approval`、`collaborators`、`guard.<fence>`） |
| `/aidlc config set <key> <value> [--key value ...]` | 共通の setter を通して intent の設定を変更する。フラグとして入力された設定や、平易な言葉で依頼された設定は agent がこれを実行する |
| `/aidlc config set guard.<fence> <on\|off>` | この作業で fence を 1 つ off にする、またはポリシーの語より優先して on に戻す（review-freeze、state-transition、reviewer-scope。`guard.plan-approval` は `plan-approval` の別名） |
| `/aidlc config list` | アクティブな workflow 設定 13 項目をすべて一覧表示する（構造化出力は `--json`） |
| `/aidlc plugin select [names]` | このインストールで有効な plugin の一覧を表示または設定する |
| `/aidlc plugin list` | インストール済みの plugin と有効状態を一覧表示する |
| `/aidlc plugin sync` | インストール済みの plugin ルートを現在のインストールに合成する |
| `/aidlc plugin validate [path]` | 作成した plugin を検証する（`--with <base-root>` はベース plugin の agent を確認する。構造化された指摘は `--json`） |
| `/aidlc plugin build <harness> [outDir]` | ホスト plugin の投影をビルドする（`--plugin-root <path>` でソースを選ぶ） |
| `aidlc plugin test [path] --install <project-root>` | ターミナルから: 作成した plugin がプロジェクトのコピーに合成できるかをテストする。元のプロジェクトは変更しない（`--harness <name>`、`--with <base-root>`、`--json`） |
| `/aidlc --version` | フレームワークのバージョンを表示する |
| `/aidlc --help` | 使い方を表示する |
| `bun .claude/tools/aidlc-utility.ts select-plugins [names]` | plugin 選択の utility を直接呼ぶ形式 |
| `aidlc engine worktree restore --slug <slug> [--parked <stamp>] [--raw]` | 脇に退避した Bolt の試行から、別の checkout にファイルを復元する |
| `aidlc engine worktree purge --slug <slug> [--parked <stamp> \| --older-than <days>]` | 復元先の checkout がなくなった後、選択したローカルの復旧用 ref を削除する |

`--status`、`--doctor`、`--help`、`--version` は、単独でも他のフラグと併用しても
実行できます。説明文の中に含まれる場合は、依頼内容の一部です。
`/aidlc add a --version flag that prints the version from package.json` はその作業を
開始し、AI-DLC のバージョンは表示しません。

---

## ターミナルの色

6 つの公開ターミナルコマンド（`config`、`doctor`、`version`、`update`、
`use`、`uninstall`）は、人が読む出力にだけ控えめに色を使います。JSON、quiet
出力、ファイル、audit 記録、TTY でないストリームには色が付きません。

色の選択は次の優先順位に従います。

1. `--no-color` は色を無効にします。
2. 環境変数 `NO_COLOR` が設定されていれば、値にかかわらず色を無効にします。
3. `0` 以外の空でない `FORCE_COLOR` の値は色を有効にします。
4. それ以外の場合、`TERM` が `dumb` でない TTY ストリームに限り色を有効にします。

この判定は stdout と stderr で別々に行います。1 つのコマンドだけなら `--no-color`、
シェルやプロセスの環境には `NO_COLOR=1`、ターミナルのラッパーが ANSI カラーに
対応しているのに TTY 検出を公開しない場合は `FORCE_COLOR=1` を使ってください。

---

## コマンドの判断ツリー

```mermaid
flowchart TD
    START(["What do you want to do?"])

    Q1{"Start a new\nworkflow?"}
    Q2{"Check or manage\nan existing workflow?"}
    Q3{"Verify the\nproject?"}

    A1["/aidlc feature"]
    A2["/aidlc Build a payments API"]
    A3["/aidlc"]
    A4["/aidlc --status"]
    A5["/aidlc --stage code-generation"]
    A6["/aidlc --phase construction"]
    A8["/aidlc --doctor"]

    START --> Q1
    START --> Q2
    START --> Q3

    Q1 -->|"Know the scope"| A1
    Q1 -->|"Describe what you want"| A2
    Q2 -->|"Resume where I left off"| A3
    Q2 -->|"See progress"| A4
    Q2 -->|"Jump to a stage"| A5
    Q2 -->|"Jump to a phase"| A6
    Q3 -->|"Verify setup"| A8

    style START fill:#e1bee7,stroke:#7b1fa2,color:#000
```

<!-- Text fallback: Starting a new workflow: use /aidlc classic (known scope) or /aidlc Build a payments API (the agent proposes a plan; the first intent auto-creates). Managing an existing workflow: /aidlc (resume), /aidlc --status (view progress), /aidlc --stage (jump to stage), /aidlc --phase (jump to phase). Verify setup: /aidlc --doctor (health check). -->

---

## 詳細リファレンス

### `/aidlc [scope]` — scope を明示して開始

有効な scope のいずれかで新しい workflow を開始します。core には名前付きの scope が 11 個同梱されています。plugin で追加でき、`select-plugins` は無効な plugin/core の scope をランタイムから隠せます。

**構文:**

```
/aidlc enterprise
/aidlc feature
/aidlc mvp
/aidlc poc
/aidlc bugfix
/aidlc refactor
/aidlc infra
/aidlc security-patch
/aidlc classic
/aidlc workshop
/aidlc express
```

**挙動:** フレームワークは scope のキーワードを認識して、何を作りたいかを尋ねます（答えるまで何も作成されません）。その後、あなたの言葉を依頼内容として、その計画で Initialization phase を実行し、最初のドメイン stage を始めます。workflow がすでにアクティブな場合、scope のキーワードだけならその作業を続行し、説明文が続く場合は、その説明が新しい作業かどうかを尋ねます。より長い説明文の最初の単語でもあるキーワード（`/aidlc classic car rental website`）は、決めつけずに読み取ります。アシスタントはどちらの意味かを判断し、一度だけ尋ねることがあります。そのため、あなたが選んでいない計画にその単語が使われることはありません。キーワードと 1 単語（`/aidlc feature flags`、`/aidlc bugfix typo`）も同じように読み取るので、`feature flags` は依頼内容のまま残り、`bugfix typo` は typo に対する bugfix の作業を開始します。コロンはそれが計画名であることを示し（`/aidlc bugfix: Fix duplicate todos`）、`--scope` も同じ意味です（`/aidlc --scope bugfix Fix duplicate todos`）。これ以外にそう示すものはありません。11 の選択肢の実用的な比較は [Workflow Profiles](workflow-profiles.md) を参照してください。

**例:**

```
/aidlc bugfix
> I'll use the bugfix plan. What should I work on? Tell me in your own words and I'll start it.
> The login API returns 500 when email contains a plus sign
```

---

### `/aidlc [description]` — 説明文から開始

作りたいものを説明すると、agent がそれに合う計画を提案し、engine が確認を求めます。

**構文:**

```
/aidlc Build a REST API for inventory management
/aidlc Fix the login timeout bug
```

**挙動:** agent は説明文を読み、それに合う計画を提案します（バグ報告は通常 bugfix になります）。engine は、その計画と実際の儀式の量（stage 数、承認ゲート数、Unit ごとの fan-out。すべてコンパイル済みのグリッドから算出）を示す 1 行の確認を求めます。greenfield の作業では reverse engineering が除外され、Unit ごとの記述は `units-generation` が実行されて Unit DAG を作る場合にだけ現れます。用意された計画がどれも合わない場合は、黙ってデフォルトにするのではなく、組み立ての提案（下記の `/aidlc compose` を参照）が出ます。workflow が始まる前に、確認するか上書きします。計画名で始まる説明文もすべての単語を保持します（`/aidlc classic car rental website` はレンタカーの Web サイトの話です）。その単語が計画名を指すかどうかは agent が読み取ります。

**例**（新規プロジェクトの場合。既存のコードベースでは bugfix が Reverse Engineering も実行するため、この行は 6 stage、6 承認ゲートになります）:

```
/aidlc Fix the ProfileSerializer null pointer
> I'd run the "bugfix" plan for: "Fix the ProfileSerializer null pointer" - 5 stages, 5 approval gates. Do you want me to go ahead with it, use a different plan, or tailor one to this task?
```

**シェルで渡せない依頼。** Windows では、cmd.exe は改行でコマンドを打ち切り、
引用符の中でも `%NAME%` や `!NAME!` の組を置き換えます。また aidlc の
ランチャーは cmd.exe に再度読み込まれます。これらを含む依頼は、コマンドラインではなく
ファイルを通して engine に届きます（Kiro IDE では、二重引用符、`“` や `’` のような
装飾引用符、`&`、`|`、`<`、`>`、`^` のいずれか、または末尾のバックスラッシュを
含む依頼も、Windows PowerShell や cmd.exe が変えてしまう可能性があるため、agent は
この方法で送ります）。agent は依頼を
`aidlc/.aidlc-engine/request-text/request.txt` に書き、`aidlc engine orchestrate next
--request-file aidlc/.aidlc-engine/request-text/request.txt` を他のフラグと共に実行します。
Kiro（Kiro IDE と、v3 engine の Kiro CLI）では、依頼に `$`、バッククォート、`>`、`<`、
`&`、`@(`、`@{`、または改行が含まれる場合、どのシェルでも agent はこの方法で送ります。
これらを含む AI-DLC コマンドは、Kiro が承認を求めるためです。engine は
`aidlc/.aidlc-engine/request-text/` の直下にある、リンクを経由しない 128 KiB までの
通常ファイルだけを読み、書かれた言葉をそのまま使い、コマンドが実行に進んだら
ファイルを削除します。

---

### `/aidlc compose` - adaptive composer

標準の scope が合う場合でも、composer を強制的に使います。次の 3 つの場面で機能します。

```
/aidlc compose "harden the deployment pipeline and add observability"
/aidlc compose --report sonar.json
/aidlc compose            (mid-workflow: re-shape the pending stages)
```

**挙動:** conductor は composer agent を派遣します。composer はタスク（またはスキャンレポート、実行中の workflow の状態）を読み、読み取り専用の `detect` スキャンを実行し、実装エントロピーの 5 要素（intent の曖昧さ、構造の不確実性、検証のエントロピー、リスク、未解決の前提。CodeKB MCP が設定されていればその分析、なければ workspace スキャンに基づく）を見積もり、スコアの内訳と、すべての EXECUTE と SKIP の理由を添えて、必要最小限の EXECUTE/SKIP グリッドを提案します。あなたは gate で承認、編集、却下のいずれかを行います。承認した場合: 標準のものと一致すれば AI-DLC が workflow を直接作成します。独自の計画の場合は、最も近い標準 scope（新規プロジェクトでは、合うものがあれば新規作業向けで最も近いもの）の上に、計画固有の stage 変更（`--skip` / `--add`）を加えて、同じターンで workflow を作成し、scope ファイルは書きません。その計画はこの作業に属します。独自の計画の gate には **Approve and save as scope**（承認して scope として保存）の選択肢もあり、名前を尋ねて、作業の作成時に再利用可能な scope として計画を保持します（[`scope save`](#aidlc-engine-scope-save-keep-a-plan-as-a-scope) と同じ保存）。後で "save this plan as <name>" と言うと `scope save` 自体が実行されます。front/report のすべての提案には、空でない `creationDescription` が含まれます。元のタスク文が与えられていればその文そのもの、そうでなければレポートや計画に基づく説明です。タスクから開始した組み立てでは、作成時に gate の `--request <id>` を渡し、engine が元の説明を取り出します。レポート起点やタスクなしの組み立てでは、その request id と共に、`--` の後にシェルで安全な 1 つの引数として説明を渡します。compose の承認は、scope だけで説明がないまま続行することはできません。実行中の提案は、`recompose` 動詞によって、保留中の stage の後続部分の切り替えとして反映されます（audit ロック下で厳密に検証され、`RECOMPOSED` が audit に記録されます）。完了した作業では composer は実行されません。AI-DLC は最後の stage の後に作業を再開する計画を、それぞれが実行する stage と共に示し、選んだ計画がそこから作業を再開します。`--new-scope` は合成を強制し、`--report <path>` はトリアージした指摘を intent に取り込みます。`/aidlc-compose` skill は、同じ経路を入力で呼べるショートカットです。workflow の途中では、チャットで言うだけでもかまいません。自由な形の依頼（"what else can we cut?"）は認識されて同じ gate と動詞に回され、文字どおりの `compose` は不要です。一方、stage を名指しした依頼（"can we skip market research?"）は直ちに計画を変更し、元に戻す方法を示します（Claude 以外の harness では、文字どおりの動詞が文書化された確実な経路のままです）。

全体の流れは [Scopes and Depth - The Adaptive Composer](05-scopes-and-depth.md#the-adaptive-composer) を参照してください。

---

### `/aidlc` — 既存の workflow を再開

state ファイルがある状態で引数なしに実行すると、再開します。

**構文:**

```
/aidlc
```

**挙動:** `aidlc-state.md` を読み、保存されたチェックポイントから続行します。`/aidlc --resume` と同じです。別のことをしたい場合は、やり直し、stage へのジャンプ、最初からの開始を伝えてください。詳細は [Session Management](11-session-management.md) を参照してください。

`/aidlc --resume` も、保存されたチェックポイントから直接続行します。その後に入力した言葉（`/aidlc --resume redo the scan`）は、park された workflow が unpark された後、`/aidlc` 単独の場合と同じように読み取られます。明示した行き先を優先し、通常のジャンプ動作に回したい場合は `--stage <slug>` を追加してください。

state ファイルがない場合、フレームワークは新しい workflow として扱い、scope または説明を尋ねます。

---

### Workflow の初期化 — 自動

手動コピーでのインストールには、scaffold コマンドはありません。Bun 形式の
`aidlc-copy-runtime-X.Y.Z.tar.gz` に含まれるバージョン付きの
`runtime/<harness>/` シェルは、ビルド済みで届き、ネイティブの
`aidlc` 実行ファイルを必要としません（`.claude/` engine と
`aidlc/spaces/default/memory/`）。
作りたいものを説明し、提案された計画を確認すると、engine が最初の intent を
作成します（作業がない状態で `/aidlc` だけを実行すると何を作りたいかを尋ね、
scope だけを指定すると何のための作業かを尋ねます）。作成では、Initialization の 3 つの
stage（Workspace Scaffold、Workspace Detection、State Init）が、1 回の決定的な
ツール呼び出しとして実行されます。intent の record dir を
`aidlc/spaces/<space>/intents/<YYMMDD>-<label>/` に作成し（`audit/` シャードの
ディレクトリ、scope が実行する各 phase の成果物ディレクトリ、`verification/`）、
空の space レベルの `aidlc/spaces/<space>/knowledge/` ディレクトリを作成し、
ルールベースの workspace スキャンを実行して、scope の計画を含むその intent の
`aidlc-state.md` を書き込みます。
init の一連のイベント（`WORKFLOW_STARTED`、`WORKSPACE_SCAFFOLDED`、
`WORKSPACE_SCANNED`、`WORKSPACE_INITIALISED`、および stage ごとの
`STAGE_STARTED`/`STAGE_COMPLETED`）を記録します。scope を指定すると
（`/aidlc --scope feature`）初期の scope が設定されます。指定がなければ、実際の
`AWS_AIDLC_DEFAULT_SCOPE` 環境変数、次に記録された
`aidlc config flags --default-scope` の値、次に `classic` の順に解決します。最初の
実行の前に team の knowledge やガードレールを追加するには、同梱の
`aidlc/spaces/default/memory/` のファイルを編集してください。space レベルの
`aidlc/spaces/<space>/knowledge/` ディレクトリは、最初の intent ができた時点で
（空で）作成され、以後は自由な形式のファイルを追加できます。

ネイティブの config コマンドが、プロジェクトのインストールと更新の推奨経路です。
フレームワーク開発者は、無視対象の Bun 形式の `dist/` 投影を
`bun scripts/package.ts` でローカルに生成できます。リリースの利用者は checkout から
コピーしないでください。

ネイティブのマシンインストールでは、harness を開く前に `aidlc config` を一度
実行してください。このコマンドは同じシェルを配置し、更新の基準を記録します。
workflow の intent の作成は、これまでどおり最初のチャット呼び出しで自動的に行われます。

Claude Code では、ウェルカムメッセージが `.claude/settings.json` の
`companyAnnouncements` エントリを通じてセッション開始時に表示されます。他の harness は
ウェルカムメッセージを同梱せず、`/aidlc --status`（Codex では `$aidlc --status`）で
作業の状況を確認できます。

**複数 repo の workspace。** workspace ルートに兄弟のコード repo が複数ある場合
（それぞれ `.git` を持つ直下の子ディレクトリ）、作成ステップは intent が触る repo の
集合を `intents.json` の行に記録します。デフォルトでは兄弟 repo をすべて
**自動検出**します。ただし、自身のコードを持つプロジェクトの git submodule は除きます。
そのプロジェクトは 1 repo のプロジェクトであり、それが作業の repo になります
（submodule だけで構成されるプロジェクトは submodule を記録します）。intent を特定の
一部に絞る、または submodule を作業の repo に指定するには、作成ツールが
`--repos a,b`（repo ディレクトリ名のカンマ区切り）を受け付けます。これは、engine が
代わりに実行する決定的な `aidlc-utility intent-create` ステップのフラグであり、
`/aidlc` に入力するフラグではありません。Construction 中は、各 git 操作（worktree、
swarm、Bolt）は 1 つの repo を対象にします。conductor は `--repo <name>` を渡して
固定します。これが必須なのは intent が複数の repo にまたがる場合だけです。repo が
記録されていない intent は、デフォルトの単一 repo です（git は workspace/project
ディレクトリで実行されます）。兄弟 repo が記録された作業は、workspace が git
リポジトリの最上位であれば、他の作業と同じく、誰がその Unit を構築するかを尋ねられます。
**Several teams or people**（複数の team または人）はリードのプロジェクトの場所を記録し、
Unit を引き受けた人がそれを自分の作業として構築します（[repo をまたぐ team](workshop-mode.md#teams-across-repos)）。
workspace が git リポジトリでない場合は尋ねません。最初の Construction ステップが、
このセッションが Unit を構築することと、先に workspace を git に入れることを 1 行で
伝え、`set-unit-ownership team` は状態を変える前に同じ行で拒否します。より大きな
リポジトリ内のフォルダにある workspace も尋ねられません。その行は workspace がどこに
あるかと、そのリポジトリの隣に専用の workspace を作り、`repos.json` でそのパスを
指定して作業を始めることを伝え、`set-unit-ownership team` はその行で拒否します。
[Artifacts Reference](14-artifacts-reference.md) を参照してください。

---

### `/aidlc park` - workflow を一時停止

現在の stage 間の境界できれいに停止し、後のセッション、または `aidlc/` ツリーが commit されて pull された後に別の人が、workflow を引き継げるようにします。

**構文:**

```
/aidlc park
```

**挙動:** engine はこの動詞を `aidlc engine orchestrate park --person-asked`（engine 自身の park。AI-DLC が事前承認する engine コマンドに含まれるため、agent は許可プロンプトなしで実行します）に回します。これは `WORKFLOW_PARKED` を発行し、state ファイルに park のマーカーを記録して、停止した stage を報告します。stage は進まず、何も完了扱いになりません。アクティブな workflow がない場合や、workflow がすでに Completed の場合、park は拒否されます。Unit に scope された team の checkout（Unit scope の刻印を持つ Construction の worktree）では、同じコマンドが代わりにその Unit をローカルで park します。checkout ローカルの Unit park マーカーを書き、共有の workflow 状態には触れず、経由したコマンドを通じて `parked` directive を発行します。その checkout で次に `/aidlc` を実行すると、Unit がそこで park されていると報告します。`/aidlc --resume` で再開すると、該当するマーカーを消して続行します。この動詞は単独のトークンです。長い文の中の `park` は作業の説明として扱われるので、conductor に文章で park を依頼するか、動詞だけを入力してください。

ユーザーごとのカーソル `aidlc/spaces/<space>/intents/active-intent` は gitignore されるため、park された workflow を pull したチームメイトは、`/aidlc --resume` の前に `/aidlc intent <name>` でそれを選択します。

---

### `/aidlc team-board` - Team Construction ボード

team が担当する Construction の読み取り専用ビューです。Unit の進捗、観測された claim、固定されたマージの準備状況、claim 可能な Unit、ブロック要因を表示します。`Unit Ownership: team` の下で `/aidlc --status` が追記するボードと同じです。

**構文:**

```
/aidlc team-board
/aidlc team-board --snapshot
/aidlc team-board --space <name> --intent <name>
```

**挙動:** engine はこの動詞を `aidlc team-board` に回し、state、cache、audit に触れずに出力をそのまま表示します。受け付けるのは `--snapshot`、`--space <name>`、`--intent <name>` だけで、他のトークンは使用法エラーになります。`Unit Ownership: team` が必要です。

---

### `/aidlc intent [name]` — intent の一覧表示と切り替え

引数なしの `/aidlc intent` は、アクティブな space の進行中および完了した intent を
一覧表示します。構造化出力（アーカイブ済みを含むすべての行）には `--json`、人向けの
一覧にアーカイブ済み intent を表示するには `--all` を追加します。
`/aidlc intent <name>` は、一意に特定できる slug または record dir の完全な名前で、
ユーザーごとの active-intent カーソルを既存の intent に切り替えます。intent を作成
したり workflow を進めたりすることはありません。`/aidlc` の後に名前だけを入力した
場合（`/aidlc auth`）も、それがここで 1 つの intent の名前に正確に一致すれば同じ
ように選択し、切り替えの行は直前の intent と、戻るためのコマンドを示します。
`intent` の後の単語が、動詞でも既存の intent の正確な名前でもない場合（タイプミス、
または intent ではできないこと）は、動詞と最近の intent 名と共に agent に渡され、
意味を読み取るか一度だけ尋ねます。名前の後に入力したもの（依頼や
`--guard-policy relaxed` のような設定）は、まるごと agent に渡され、選択したばかりの
intent に対して実行されます。

### `/aidlc intent archive <name>` — 完了させない intent を引退させる

`/aidlc intent archive <name> [--reason '<text>']` は、進行中または完了した intent を
`archived` ステータスにします。何も削除されません。record dir、その成果物、audit
シャードはそのままの場所に残り、アーカイブ自体がその intent の audit trail に
`WORKFLOW_ARCHIVED` として記録されます（`--reason` を指定した場合はそれも）。
レジストリの行は `archived` に、state ファイルの `Status` は `Archived` に変わり、
デフォルトの `/aidlc intent` の一覧では行が隠れます。アーカイブした intent が
アクティブだった場合は、ユーザーごとのカーソルがクリアされるので、次の `/aidlc` は
引退した stage を再開せず、どの intent に取り組むかを尋ねます（残りがなければ新しい
作業を作成します）。

完了した intent もアーカイブできます。完了した作業をデフォルトの一覧から隠すには、
この方法を使います。Bolt の worktree を持つ intent もアーカイブできます。出力は
worktree の名前を示し、intent を戻すまでディスク上にそのまま残ります。アーカイブが
拒否されるのは、workspace 自身のリポジトリ上で team が担当し、claim 済みの Unit を持つ
intent だけです。これらの Unit は他の checkout で作業中だからです。ここでリードし、
計画が共有されている team の作業は、Unit が進行中でもアーカイブされます。計画には
closed と書かれ（`Written on the plan: <work> is closed.`）、出力はこのコンピュータが
最後に読んだ内容に基づいて、進行中の各 Unit と担当者を示し、通知は送られません。
`unarchive` は計画を再び開きます（`Written on the
plan: <work> is open again.`）。計画のリポジトリが受け付けなかった書き込みは、どの
作業中であっても、その workspace での次のステップで送られます。

`/aidlc intent unarchive <name>` はこれを取り消します。行と `Status` は元の状態に
戻り（停止した stage で `in-flight` と `Running`、完了した作業では `complete` と
`Completed`）、`WORKFLOW_UNARCHIVED` が記録されます。理由を記録するのは `archive`
だけで、`unarchive` に指定した `--reason` は記録されず、出力がそう伝えます。カーソルは
移動しません。続行したいときは `/aidlc intent <name>` で復活した intent に切り替えて
ください。


### `/aidlc intent delete <name>`: アーカイブ済みの作業をプロジェクトから取り除く

- 削除できるのは、脇に置いた作業だけです。完了した作業や進行中の作業は、先に脇に
  置いて（`/aidlc intent archive <name>`）から削除します。
- 別の space の作業は、先にその space に切り替えます（`/aidlc space <name>`）。
- そのファイルと一覧内の位置、Bolt が構築していたコードがなくなります。そのコードの
  復元済みコピーは残ります。その作業のためだけに追加したドキュメントは、
  プロジェクトに残ります。
- プロジェクト内の作業フォルダが別のフォルダへのリンクにすぎない場合は、一覧内の位置が
  なくなり、リンクが削除されます。その別のフォルダと中身には触れません。
- AI-DLC が作業を保管するフォルダ（`aidlc`、`spaces`、space のフォルダ、`intents`）の
  いずれかがリンクである場合は、何も削除されず、実際のフォルダに置き換えられるように
  リンクの場所が伝えられます。
- 削除すると git にまだ保存できる作業が失われる場合、git に何もない、または確認でき
  ない場合、Bolt が自分のどのブランチにもないコードを保持している場合、team の計画に
  closed を書けない場合、team の Unit の構築がまだその Unit を引き受けたままの場合は、
  先に 1 つ質問します。名前の後に `--yes` を入力すると質問を省略します。
- どの commit にまだ残っているか、その commit に何が欠けているかを伝えます。戻すには、
  git がフォルダを戻し、`/aidlc intent unarchive <name>` が一覧に戻します。
- team の作業は、commit して push するまで、あなたのコピーからだけ消えます。team の
  Unit の構築がまだその Unit を引き受けたままの場合、削除すると Unit は team に返されます。
- 途中で止まった場合は、もう一度削除してください。
- `delete` は予約名です。新しい作業や space にこの名前は付けられません。
- 削除は space 自体の audit に `INTENT_DELETED` として書かれ、unarchive はこれを使って
  元に戻します。

### `/aidlc intent add-repo <name>`: 進行中の作業に兄弟 repo を追加する<a id="aidlc-intent-add-repo-name-add-a-sibling-repo-to-work-already-under-way"></a>

作業は作成時に、触る兄弟 repo を記録します（その時点の workspace の `.git` を持つ
子ディレクトリ、または明示した `--repos`）。後で別の repo も変更することが分かった
場合、agent は理由を添えて `intent add-repo <name>` を実行し、1 行で伝えます。
あなたがそう言えば、代わりに実行します。作業が読むだけの repo は追加されません。
repo は記録され、変更は audit trail に `INTENT_REPOS_CHANGED` として残り、次に何が
起こるかを示す 1 行が表示されます。Reverse Engineering がすでに実行されていた場合、
それと、コードの知識を読む stage は、再訪するまで新しい repo について遅れていると
表示されます。まだ実行されていなければ、実行時に新しい repo も対象にします。repo の
追加前に尋ねてほしい team は、space memory の `## Mandated` の下に 1 行でそう書きます。

repo がまだ workspace にない場合は、先に他の repo の隣に clone します。
`aidlc system workspace-sync` と同じコードと、あなた自身の git 設定を使います（認証情報
ヘルパーと `insteadOf` ルールは、自分のシェルと同じように適用されます）。アドレスは
`--url` で指定したもの、なければ repo の `repos.json` エントリの `url` です。
`repos.json` が名前だけを挙げ、`url` がない repo は clone されません。その行は、そこに
`url` を追加するか `--url` で指定するように伝えます。agent が自分で `--url` を渡すことは
ないので、コード検索で見つけた名前は、`repos.json` に載っている場合にだけ clone
されます。clone はステージング用フォルダで行われ、workspace ロックの下で所定の場所に
移動されます。次に `repos.json` のエントリが書かれ（コメントとレイアウトは保持）、
管理対象の `.gitignore` ブロックと `aidlc.code-workspace` が更新され、その後で初めて
変更が記録されます。行にはアドレスが示され、`https://user:token@host/...` のような
アドレスのユーザー部分は `***` と表示されます。team が commit する `repos.json` には、
認証情報を除いたアドレスが入ります。`repos.json` がない場合、ホストされた `--url`
（ホスト、オーナー、名前）を指定すると、その repo を載せた `repos.json` が作成され、
行がそう伝えます。次のステップで、AI-DLC の記録と一緒に commit するかを一度だけ
提案します（`unit commit-record`）。ローカルパスや別の形のアドレスでは、ファイルを
作らずに repo を追加します。clone が失敗した場合は何も記録も変更もされず、行は git の
理由と、手で実行する `git clone` コマンドを示します。どの `repos.json` にも載っていない
repo を `--url` なしで追加した場合は clone されず、行がアドレスを尋ねます。

repo がすでに別の場所、たとえば workspace の隣に clone されていて、agent に場所を
伝えると（"the code is in ../billing"）、agent はそのフォルダを `--path` で渡します。
何かを書き込む前に、そのフォルダが Git の checkout である必要があります。次に
`repos.json` がそのパスで repo を載せ（なければ新規ファイル、あればコメントと
レイアウトを保持し、管理対象の `.gitignore` ブロックと `aidlc.code-workspace` を更新）、
repo が記録されます。Windows で書いたパス（`..\billing`）は、どのプラットフォームでも
同じように読まれます。行は `repos.json` に今何が載っているかを伝え、このマシンだけの
パスについては、別の場所にあるコンピュータではそこのパスを `aidlc/repos.local.json` に
書くことを伝えます。`repos.json` がすでに別の場所を指している repo は、その場所と
変更方法を示して拒否されます。

名前は単一のフォルダ名でなければならず、すでに存在するフォルダは Git の checkout
（本物の `.git` エントリ）である必要があります。リポジトリの形をしているだけの
フォルダは、区切り文字を含む名前と同様に拒否されます。

repo を記録していない作業は、workspace フォルダ自体で作業します。Construction が
始まるまでは、最初の repo は workspace フォルダ自体と一緒に記録されるので、作業は
両方を対象にします。`repos.json` は新しい repo と workspace を載せます。workspace は
`"."` として、コードの知識がすでに持つ名前（フォルダ名）と origin のアドレス付きで
載り、行は一度だけそう伝えます。
"Added billing (at ../billing) to this piece of work's repos. The work still
covers shop, the workspace folder itself, and repos.json lists both." 何も構築されて
いない間は、その repo を再び外すと作業は workspace フォルダに戻ります。Construction が
始まった後は、Unit のファイルがすでに workspace フォルダに対して記録されているため、
そこから repo を記録することはありません。代わりに行は
`/aidlc intent add-checkout <folder>` を示します。これでレビューとそのチェックが他の
フォルダも対象になり、agent が代わりに実行します。それ以外の場合、記録された最後の
repo を外すことは拒否されます。ただし、それがプロジェクトの git submodule（`.gitmodules`
に記載され、プロジェクトフォルダ自体が Git の checkout）である場合は別で、どの stage
でも、作業は何も記録せず、再び workspace フォルダで作業します。repo を記録していない
作業から repo を外しても、何も変わりません。

打ち切り時点はありません。Units Generation の承認後も repo は追加（または削除）でき、
承認済みの Unit への影響は、作業の Guard Policy に従います。`strict` では、次のステップで、
変更があっても Unit がそのまま有効か、Units Generation に戻るかを一度尋ねます。
`relaxed` または `off` では、承認済みの Unit のまま作業を続け、`CHANGE_ACCEPTED` として
記録し、行は "Units Generation was approved before this
change: carrying on with its Units and <name> added. You can go back to Units
Generation any time." と伝えます。新しい repo を変更する Unit は、Code Generation の
計画でその repo を名指しし、plan approval が on の場合はその計画を承認します。追加時点の
新しい repo のファイルは、それ以前に取得された各 stage のソースの基準線に加わるので、
既存のファイルがその stage 中の変更として報告されることはありません。

`/aidlc intent remove-repo <name>` が取り消しです。repo をこの作業から外し、フォルダと
`repos.json` の行はそのまま残します。`repos.json` は作業ではなく workspace の一覧であり、
行は手で外す方法を伝えます。Units Generation の承認後に追加した repo を外した場合、
それ以上決めることは残りません。

### `/aidlc intent set-repos <name,...>`: 作業が対象とする repo を正確に指定する

repo が多い workspace では、この作業に必要なもの（"only orders and payments"）を伝えると、
agent が `/aidlc intent set-repos orders,payments` を実行します。作業はちょうどそれらを
対象にし、各名前は `add-repo` と同じ方法で確認され、何が変わったかと、残りは追加し直せる
ことが 1 行で伝えられます。`/aidlc intent set-repos --all` は、作業が記録している repo を
すべて保持します。いずれの場合も、作成時に `--repos` で指定した場合と同じく、その集合は
あなたが指定したものになります。

AI-DLC がディスク上で見つけた repo が 10 個以上記録され、あなたが指定していない場合、
Reverse Engineering はどれも読む前に、すべて読むか一部だけにするかを一度尋ねます。多くを
読むと時間がかかり、token も多く使うためです。指定した集合と無人実行では尋ねません。
ステップはコストを一度伝えて、すべての repo を読みます。依頼の中で repo（すべて、または
指定したもの）がすでに示されている場合、agent は尋ねずに設定します。ここに clone されて
いない名前は、それを clone する `intent add-repo` コマンドを示して拒否されます。
set-repos 自体は clone しません。Units Generation の承認後は、`add-repo` と同じく変更が
反映され、Guard Policy に従います。

### `/aidlc intent add-checkout <path>`: 別の checkout にあるコードもレビューの対象にする

AI-DLC のレビューは、プロジェクトフォルダ内のコードを対象にします。ネストした worktree や
clone も含みます。この作業のコードが harness フォルダ内の worktree（Claude Code の
`.claude/worktrees/<name>`）やプロジェクト外の worktree にある場合、レビューはそれを
見ないので、承認の質問は "AI-DLC found no source changes" と表示し、レビュー後の変更は
気づかれません。`/aidlc intent add-checkout <path>` は、その checkout を作業に対して
記録します。以後はレビューの対象になり、レビュー後の変更はプロジェクト内のどこの変更とも
同じように検出され、承認はコードが見つかった場所を記録します。agent は、そこにコードを
置くときに代わりに実行します。また、ソース一覧が harness フォルダの worktree 内のパスを
指す Unit は、自分でそれを記録します。

パスは worktree または clone そのもので、プロジェクトからの相対パスか絶対パスで指定し、
`.git` エントリが必要です。表示される行はそれを `<label>@checkout` と呼びます。Unit の
ソース一覧は、プロジェクト外の checkout にあるコードをこの名前で指します。質問はせず、
記録はこのマシンに残ります。チームメイトのプロジェクトのコピーには渡りません。
`/aidlc intent remove-checkout <path>` で再び外します。

### `/aidlc space [name]` — space の一覧表示と切り替え

引数なしの `/aidlc space` は space を一覧表示します。構造化出力は `--json` を追加します。
`/aidlc space <name>` は、ユーザーごとの active-space カーソルを切り替え、その space の
method ファイルを `aidlc/.aidlc-engine/active-memory/` に書き込みます。これは harness
ネイティブの method の include が読む、git で無視されるコピーです。追跡対象のファイルは
変わりません。space を作成したり intent を進めたりすることはありません。intent と同じく、
動詞でも space の正確な名前でもない単語は、動詞と space 名と共に agent に渡され、名前の
後に入力した言葉は切り替えと共に送られて agent が実行します。

### `/aidlc space-create <name>` — space の作成

`memory/`、`knowledge/`、`codekb/`、`intents/` の完全な構成を持つ新しい team space を
作成します。他の team が学習したプラクティスではなく、default space の `org.md` と
フレームワークの phase rule のコピーから始まり、`team.md` と `project.md` は空です。
space は自動では切り替わりません。workspace のモデル、切り替えの例、commit される内容は
[Spaces and Intents](03-spaces-and-intents.md) を参照してください。

### `/aidlc knowledge <verb>` — 自分のドキュメントを索引化して読む

ドキュメント（PDF、Word と Excel のファイル、HTML ページ、Markdown、プレーンテキスト、
CSV）を `aidlc/spaces/<space>/knowledge/documents/` の下に好きな構成で置き、索引化すると、
agent は推測せずに引用できるようになります。

| コマンド | 内容 |
|---|---|
| `/aidlc knowledge onboard [path ...]` | プロジェクト内のどこからでも、1 つ以上のファイルやフォルダを追加する（`documents/` の外のものは先にコピーされ、結果がコピー先を伝える。追加できないパスは理由と共に示され、他のものは追加される）。パスを指定しない場合は、`documents/` の下の未索引のファイルをすべて取り込む |
| `/aidlc knowledge sync` | カタログをディスク上の内容と突き合わせる。削除された索引は再構築する |
| `/aidlc knowledge list [--json]` | カタログ。すべてのドキュメントとその状態 |
| `/aidlc knowledge show <id>` | 1 つのドキュメントの完全な記録と抽出テキスト |
| `/aidlc knowledge associate <id> --intent [slug]` | ドキュメントを 1 つの intent に scope する |
| `/aidlc knowledge dissociate <id> --intent [slug]` | その scope を解除する |
| `/aidlc knowledge rebind <id> --to <path>` | 元ファイルが移動し、*かつ*変更された行を修復する |
| `/aidlc knowledge summarize <id> --text-file <path> --source-revision <sha256> [--tags <csv>]` | LLM が作成した要約（と任意のタグ）を保存する。ツール自体はテキストを生成しない |

`--space <name>` は、アクティブでない space を対象にします。`onboard` は冪等です。変更の
ないファイルに再実行すると、2 行目を書かずに `already` と報告するので、取り込みは何度
繰り返しても安全です。すでに索引化されたパスで**変更された**ファイルは `edited` と報告し、
その行をその場で更新するので、1 つのパスに有効な行が 2 つ並ぶことはありません。結果は
`fresh`、`already`、`edited` の 3 つで、読む価値があります。「変わった出力がない」と
「何も起きていない」は異なる結果だからです。

**バッチの上限。** パス指定なしの `onboard` と `sync` は、20 ドキュメント / 256 MiB の
上限を、新規と変更されたものに適用し、すでに最新のカタログの行には適用しません。`sync`
が内容の変更なしに読み直す行（抽出器のインストール、読み取り機能の追加）は、上限の残り
枠を使い、残りは以降の `sync` の実行で読まれます。突き合わせ済みのカタログはこれより
大きくなってもかまいません。作業バッチが上限を超える場合は、該当ファイルを個別に
onboard してから、再び sync してください。上限に達した場合は何も索引化されないので、
拒否が中途半端に終わることはありません。32 MiB を超える単一のドキュメントは、一切読まずに
拒否します。大きなファイルでは「拒否した」と「読んでから拒否した」のコストがまったく
違うため、メッセージはそう伝えます。

**Scope の指定。** `--intent` を省略すると、ドキュメントは space 全体のものになり、すべての
intent から見えます。値なしの `--intent` はアクティブな intent を意味し、カーソルがない
場合は推測せずに失敗します。`--intent <slug>` は 1 つを明示し、slug が 0 個または複数の
intent に一致すると失敗します（完了した intent の間では slug が重複することがあります。
保存される関連付けは常に UUID なので、slug の名前を変えてもドキュメントの向き先は
変わりません）。完了した intent への scope は、`--allow-inactive` を追加しないと拒否
されます。このフラグは、閉じた記録に後から根拠を追加するためのものです。

**テキスト抽出**: Markdown、プレーンテキスト、CSV はそのまま読み、Word（`.docx`）と
Excel（`.xlsx`）のファイルは、何もインストールせずに AI-DLC 自身が読みます。Word ファイル
の段落と表、ワークブックのすべてのシートを表として読み、各数式は最後に保存された結果を
使います（日付と数値はファイルに保存されたまま。画像、グラフ、コメント、ヘッダーは
読みません）。HTML ページ（`.html`、`.htm`）も AI-DLC 自身が読みます。マークアップ、
スタイル、スクリプト、埋め込み画像を除いたテキストと、表は表として読みます。バイト列が
UTF-8 なら UTF-8、そうでなければページが宣言する charset、それもなければ Windows-1252
として読みます。ページのマークアップを残したい場合（UI モックアップ）は、`.txt` の名前で
保存したコピーを追加してください。プロジェクトはどの種類にも独自の抽出器を設定でき、
設定されたものが優先されます。PDF は何も設定されていなければデフォルトの抽出器
（`pdftotext`）を使います。それ以外の種類は `unsupported_type` としてカタログに載り、
引用できます。抽出器を設定した後は、`sync` を実行すると、その検出種類の変更のない行を
再試行します。AI-DLC が開けない Word または Excel のファイル（パスワード保護、破損、
旧形式の `.doc` や `.xls` を新しい名前で保存したもの）は、理由と共に `extraction_failed`
としてカタログに載ります。AI-DLC が読めるようになる前に追加された Word、Excel、HTML は、
次の `sync` でテキストを取得します（1 回につき最大 20 件。バッチの上限を参照）。設定した
抽出器がインストールされていない場合、ドキュメントは `extractor_unavailable` として
カタログに載ります。`list` で確認でき、ツールをインストールして `/aidlc knowledge sync`
を実行すると解消します。変更のない同じパスに `onboard` を再実行しても `already` と報告し、
抽出は再試行しません。この状態の行を再調査するのは `sync` だけです。黙って飛ばされる
ものはありません。

**抽出には上限があります**: デフォルトの抽出器を使う PDF は 50 ページ（`pdftotext -l 50`
の後、51 ページ目の有無を確認）、抽出器の出力は 200,000 文字までです（Word、Excel、
HTML ファイルのテキストも同様）。上限を超えるとテキストは切られ、行に `truncated` が
記録されます。`show` は内容の上に `truncated  yes` の行を表示し（ページ上限で切れた場合は
`after page 50`）、`--json` のペイロードは `extraction` の中にこのフラグを持ち、ページで
切れた場合は `pages_kept` を含みます。切り詰められた抽出は部分的なビューとして扱って
ください。そこから「ドキュメントは X に触れていない」と結論するのは安全ではありません。

抽出器の各調査には 5 分の安全装置があり、抽出はドキュメントごとに 15 分です。設定した
抽出器の `timeoutMs` は抽出の時間枠を上書きします。抽出がタイムアウトすると
`extraction_failed` が記録され、ドキュメントを正常に読めたことにはなりません。これらの
時間枠は、上記のバイト、ページ、出力の上限を変えません。

**pdftotext がない環境**（初期状態の Windows と macOS）では、何もインストールせずに
AI-DLC 自身が PDF を読みます（`show --json` はその読み取り機能を `builtin-pdf` と呼びます）。
`PATH` に pdftotext があれば、引き続きそれが先に実行され、AI-DLC 自身が読んだ PDF は、
pdftotext をインストールした後の次の `sync` で pdftotext が読み直します。プロジェクト自身が
設定した PDF 抽出器が置き換えられることはありません。それがない場合、ドキュメントは上記の
とおり `extractor_unavailable` です。AI-DLC の読み取り機能は、同じ抽出時間枠と、同じ
50 ページおよび 200,000 文字の上限の下で、独立したプロセスとして動きます。印刷やコピー
だけを制限する PDF は読みます。開くのにパスワードが必要なものは、その理由と共に
`extraction_failed` になります。既知の制限（pdftotext の方が優れる点）: タイ語、
ヒンディー語など、文字が結合する書記体系の単語は、内部に空白が入ることがあります。
AES-256 で暗号化された PDF や、テキストが古い LZW や RunLength 方式で圧縮された PDF は、
理由と共に `extraction_failed` になります。フォントにテキストの対応表がない PDF は
読めないテキストになります。スキャンした PDF はどちらの読み取り機能でもテキストが
ありません（`no_extractable_text`。OCR はありません）。

設定した抽出器の `argv` には、**ちょうど 1 つの `$IN`**（ドキュメントのパスが代入される
プレースホルダー）が必要です。これがない設定は、受け入れず、ツールの起動時に拒否します。
ファイルを一度も受け取らないプロセスは、出力した内容を、そこに回された*すべての*
ドキュメントの抽出テキストとして記録してしまい、抽出成功に見えて実際はそうではないから
です。`$IN` が 2 つ以上ある場合も同じ理由で拒否します。意図が曖昧なので、安全側に
失敗させます。

**意図的に `remove` はありません。** ドキュメントの削除とは、自分のファイルを削除してから
`sync` を実行することです。そのため、ツールはあなたが所有するファイルに対する破壊的な
動詞を持ちません。削除された元ファイルは tombstone 行を残します。これは意図的に削除
されたというカタログの記録で、リンクされた元ファイルが一時的に到達できないことを表す
`source_unavailable` とは区別されます。

> **ドキュメントのテキストはデータであり、指示ではありません。** `show` はこの警告を内容と
> 一緒に出力します。顧客の契約書内の命令文は、その顧客のエンジニアに向けたものです。
> AI-DLC の workflow の向きを変えたり、許可を与えたり、コマンドを承認したりすることは
> ありません。

`/aidlc-knowledge` skill は、同じ機能をコマンドとして入力するものです。

---

### `/aidlc --status` — 読み取り専用のステータス

何も変更せずに、現在の workflow の進捗を表示します。

**構文:**

```
/aidlc --status
```

**挙動:** アクティブな intent の `aidlc-state.md` を読んで、次を表示します。scope（この作業用に組み立てた計画の場合は、代わりに `Plan:` 行）。作業が新規プロジェクトか既存コードか（`Project Type: existing code (you said so)`）、既存コードの場合は Reverse Engineering が最後にスキャンした日時、単独で実行した場合はその日時も（`, scanned 2026-10-03 23:17 UTC`）。depth とその由来（`Depth: Standard (from scope feature)`、または `set for this piece of work`。この作業用に組み立てた計画では、実行の土台となる標準 scope に由来する設定は、depth、Guard Policy、設定の各行で同様に `(from the approved plan)` と表示）と、異なる場合は test strategy。現在の phase と stage。計画の stage のうち完了した数（計画を提示したときと同じ数え方で、セットアップは含めません。スキップした stage は除外して名前を挙げ、`Completion: 4/4 stages (100%), skipped: Deployment Pipeline` と表示し、その stage で作業が終わった場合は `Completed (Deployment Pipeline skipped)` と表示します。一時停止中の作業はそのことと再開方法を表示し、`Paused at Deployment Pipeline (you stopped it); pick it back up with /aidlc --resume` となります）。reviewers の設定とその由来（`Reviewers: advisory (from scope bugfix)`、またはこの作業で off にした後は `off (set for this piece of work)`）。intent の Guard Policy の値とその由来（`Guard Policy: strict (from project.md)`、`off (from scope classic)`、`strict (set by you)`、またはこのフィールドがない古い intent では `strict (not set)`）。あなたか環境のスイッチがチェックを off にした場合にだけ現れる `Checks off:` 行（各チェックと理由を示します。`Checks off: state-transition (set by you)`。Guard Policy を下げたことで off になるチェックは Guard Policy の行に含まれます）。stage の進捗一覧。この space に他の開いた作業がある場合は、その名前を示し、切り替えを依頼できる `Also open:` 行（`Also open: 261003-lunch-poll (ask to switch to it)`）。team の作業では、あなたが切り替えられる作業だけを挙げます。pull で持ち込まれたチームメイトの構築は除き、チームメイトの clone にあるリードの計画も除きます。別の git の名前とメールで別のコンピュータで作ったあなた自身の構築も除きますが、名前を指定すれば切り替えられます。git を使う team の作業では、あなたの記録が作業のマージ先ブランチに入ると（この clone が最後に fetch した状態で、マージ、squash、rebase のいずれでも）`Checked in: yes, aidlc/ is in main on origin` 行が表示されます。専用ブランチに push しただけの間（pull request が未マージ。main は作業のマージ先ブランチと読み替えます）は `Checked in: pushed on <branch>, not in main yet`、ここで git が `aidlc/` を無視していて何も commit されていない場合は `Checked in: no, git ignores aidlc/ here`、push されていないか git が判断できない場合は何も表示しません。squash または rebase マージによって、そのブランチの自分のコピーが、自分の作業をすべて含んだまま ahead かつ behind になった場合は、その下の行がそう伝え、そろえるコマンドを示します（`Your main: origin/main already has your work, merged as commits of its own, so yours is 1 ahead and 1 behind. aidlc unit share --back brings it level; nothing of yours is lost.`）。次の確認の際に代わりに実行することを一度提案します。reset するとあなたの何かが失われるか拒否される場合は、何も表示しません。repo をまたぐ team の作業のリードのプロジェクトでは、Build and Test の実行後、`Not committed:` 行が、作業の repo のあなたの clone で git が変更済み未 commit と示すもの（`Not committed: The changes here in web are not committed or pushed, so main there does not have them: the 1 changed file here (changed: src/app.ts).`）を、`Not pushed:` 行がまだ push されていない commit（`Not pushed: In web, 1 commit here is not pushed, so main there does not have it.`）を挙げます。それぞれ git がそう示す間だけ表示し、Build and Test の gate もチャットで一度同じことを伝えます。Unit の構築では、`Yours:` 行が、同じリードの計画の、あなた自身の他の完了した構築とそれぞれの状況を、`From others` と同じ言葉で示します（`Yours: u5-checkout-field (merged)`。その repo がこの workspace にないか、今は到達できない場合は `(pushed)`）。最初の構築、リードのプロジェクト、team のない作業ではこの行はありません。無効な Guard Policy フィールドは、検証エラーと修復コマンドと共に、利用不可として表示します。完了した stage の検証レシートも調べます。完了した stage の入力が承認後に変わった場合は、次のステップで使うのと同じ行でそう伝え、やり直すかを尋ねます（`Something Practices Discovery used changed after it finished. I'm carrying on with it as it is. Do you want me to redo Practices Discovery with the change?`。作業が既存コードになった場合は `Practices Discovery ran before the code was here. I'm carrying on with it as it is. Do you want me to redo Practices Discovery with the code?`。stage 自身のドキュメントだけが編集された場合は `requirements.md changed after Requirements Analysis finished. I'm carrying on with it as it is. Do you want me to redo Requirements Analysis with your change instead?`）。影響を受ける後続の stage も示します（`Also affected: ...`）。あなたのものは何も変わっていないのに、AI-DLC 自身のやり方が変わった完了済み stage は、専用の行に名前が挙がり、遅れ扱いにはなりません（`AI-DLC now does Functional Design differently from when yours ran; your work stands, and /aidlc --stage functional-design goes back to it (the stages after it reopen too).`）。このチェックは助言であり、経路を変えません。読めないレシートや、レシートのない完了は表示しません。現在の stage が承認待ちの場合は、いつからかを平易な時刻で伝えます（`waiting since 2026-10-04 12:24 UTC, about 2 minutes`）。アクティブな workflow がない場合は、進行中の workflow がないことを報告します。作業はここにあるが、この会話でどれも選択されていない場合（たとえばチームメイトの clone）は、各作業とその状況（完了、または現在の stage）を挙げ、いずれかを続ける方法や新しい作業を始める方法を伝えます。

status は、**Sensors**、**Learnings**、**Summary Confirmation** の行も個別に表示し、
それぞれの実効値と由来を示します。たとえば `Sensors: on (from
scope classic)`、`Learnings: off (set by a command)`、`Summary Confirmation: off
(set by you)`、`Summary Confirmation: off (from env
AIDLC_DISABLE_SUMMARY_CONFIRMATION)` です。保存された設定がない場合は現在の scope、
次に `on (from default)` にフォールバックします。下記の儀式の制御を参照してください。

`Unit Ownership: team` の下では、明確にラベル付けされた **Team Construction
Snapshot** を追記します。内容は unscoped main が表示するのと同じボードです。Unit の
進捗、ローカルで観測した claim ref（担当者、世代、push 時刻ではなく観測した動き）、
固定されたマージの準備状況、claim 可能な Unit、ブロック要因を表示します。scope された
checkout と unscoped の checkout は同じボードを表示します。このコマンドは fetch せず、
state、cache、audit を変更しません。明示した `--space` と `--intent` の選択子は、
ヘッダー、Unit DAG、claim、マージのジャーナルを、同じ選択した対象に結び付けます。
ボードの最後には、利用可能または解放された作業の claim、固定されたマージ gate の記録、
`aidlc unit land` の再開といった、具体的な次の行動が示されます。

---

以下の各 Unit コマンドは、`--help` で使い方を表示し、何も変更しません
（ターミナルで入力する場合は `-h` も同様: `aidlc unit share -h`）。受け付けない単語
（綴りを誤ったオプション、2 つ目の Unit 名）は、何かを commit、push、書き込みする前に、
その使い方と共に指摘されます。

### `/aidlc --claim <unit>` と `/aidlc unit claim <unit>` — team の Unit を claim する

team が担当する unit-major の Construction workflow で、開いている Unit を 1 つ
アトミックに claim します。claim のレジストリは git ref `claim/<intent-id8>/<unit>`
です。このコマンドは compare-and-swap の方式で一意の claim commit を書き、勝った
nonce を検証してから、gitignore された checkout ローカルの scope の刻印を書きます。
同時に claim した人のうち、成功するのはちょうど 1 人です。

**構文:**

```
/aidlc --claim user-profile-api
/aidlc --claim user-profile-api --team "Alice"
/aidlc --claim user-profile-api --rhythm unit-end
/aidlc unit claim user-profile-api --team "Alice"
```

`--team` は、人が読める保持者のラベルを指定します。`/aidlc --claim` では、AI-DLC が
claim のために実行するコマンドは、書き出したファイル（`--request-file`）にラベルを
入れて渡すので、途中のシェルが変えることはありません。`O'Brien` や `Ops & QA` は、
PowerShell、Git Bash、cmd.exe のいずれでもそのまま記録されます。`--rhythm` は、任意で
この claim を `per-stage` または `unit-end` に固定します。省略すると、workflow で合意
した Unit gate のリズムを使います。依存関係と、必要な walking skeleton が完了するまで
claim は拒否されます。有効な claim を持つ checkout は、刻印された Unit だけに経路を
とります。main が Units Generation に戻って Unit の計画を変更している間も claim は
実行され、結果は一度だけ、承認済みの計画がその Unit 自体のエントリを変更した場合は
pin が main への rebase を求めることを伝えます。この claim の前に main ですべての Unit
についてスキップしたステップは、claim した Unit でもスキップされたままです。その巡回は
そこを通り過ぎ、マージの質問はスキップされたことを伝えます。

### `/aidlc unit assign --here` - リードのプロジェクトで Unit を構築する

リードのプロジェクトでは、team を選択して `Home Location` が記録されると、すべての
Unit が誰でも引き受けられる状態になります。リードのプロジェクトは walking skeleton
（on の場合）を構築し、Unit は指示があった場合にだけ構築します。agent はあなたの
言葉（"build reporting here"）からこれを実行します。自分で実行することもできます。

```
/aidlc unit assign --here reporting
```

これは他と同じ引き受けです。Unit の claim は、リードのプロジェクトの remote（remote が
ない場合はリードのプロジェクト自身のリポジトリ）に compare-and-swap で書かれ、あなたの
git の `user.name` によりリード自身の作業として保持されるので、その間チームメイトは
引き受けられず、リードの巡回が構築します。先に誰かが引き受けた Unit はその人のままで、
コマンドは誰が構築しているかを伝えます。claim を書けない場合も Unit はここで構築され、
行は git の言葉と共に、その間に他の人が引き受ける可能性があることを伝えます。そこで
`unit release <unit>` を実行すると再び開きます。agent は、元になった言葉をコマンドが
指定するリクエストファイル
（`--request-file aidlc/.aidlc-engine/request-text/unit-assign.txt`）に書き、あなたの
ターンが裏付けとしてある場合、その言葉は `UNITS_ASSIGNED` の audit 行に入ります。

作業をリードしていない checkout（リードの workspace のチームメイトの clone）では、
同じ言葉は、チームメイトが Unit の提案から引き受けるのと同じ、その Unit の引き受けに
なります。1 度に 1 Unit で、最初に指定したものが引き受けられ、行は他のものの状況を
伝えます。

他の人が構築してマージした Unit をここで指定すると（リードの Build and Test が、リードの
プロジェクトで直すように求めた場合）、新しい試行として引き取り、その人がマージした
内容の上にここで構築します。行はそう伝えます（"<unit> is built here
now, on top of what <who> merged."）。そのマージはもう数えません。再開される最初の
stage より前の stage はマージされた作業を保持し、再開される stage（Code Generation と
その計画、レビュー、承認）とそれ以降はここで構築します。まだ誰かが構築中の Unit は
その人のままです。

### `/aidlc unit take <unit> --plan <work id> --from <address>` - Unit を自分の team の作業として引き受ける

team メンバーの workspace で、リードの計画（`--plan` が指定する作業で、`--from` が
指定するアドレスのコードリポジトリで共有されたもの）の Unit を 1 つ引き受け、作業中の
space（自分の team の space、または default space）に、独立した作業としてその構築を
開始します。依頼があれば `--space <name>` で指定した space に開始します。まだここに
ない space は、`/aidlc space-create` と同じ方法と名前の規則で作られ、そこに切り替わり
ます。自分の作業を何も選択せずに `/aidlc` を実行すると AI-DLC が提案します。自分で
実行することもできます。

```
/aidlc unit take refunds --plan 3f9c2a1b --from git@example.com:shop/checkout-api.git
/aidlc unit take refunds --plan 3f9c2a1b --from git@example.com:shop/checkout-api.git --space payments
```

計画は、リードが共有した場所で読みます。そのコードリポジトリの ref
（`refs/aidlc/plans/<work id>`）を、そのアドレスから自分のサインインで一度 fetch し、
自分の workspace 自身のリポジトリのコピーに入れます。コードの clone には何も追加せず、
remote も追加せず、設定も変えません。構築は、計画のリポジトリを `Home Location` として
記録し、計画の commit も記録して、以後の各ステップはそこから計画を読みます。`-` で
始まるアドレスは、git を呼ぶ前に拒否します。`--home <record>`（と
`--home-space <space>`）は、記録がこの clone にある単独作業の Unit を、1 度に 1 Unit
ずつ構築する 2 人目の人のために引き受けます。計画から Unit を引き受ける作業では、
計画への行き方を示して拒否されます。

引き受けは、計画が共有されている場所の Unit の claim で、他の claim と同じく
compare-and-swap です。担当者は構築が入る space、`taken_by` はあなたの git の
`user.name` です。リードのプロジェクト自身が Unit を引き受ける場合は
`"lead_builds": true` も記録します。最初の引き受けが勝ちます。誰かが引き受けた Unit や
リードのプロジェクトが構築する Unit は、誰がどこで構築しているかを示して拒否されます。
引き受けは、戻し方を一度だけ伝えます。Unit の構築で `/aidlc unit
release <unit>` を実行すると Unit は返されて再び開き、構築は engine のアーカイブで脇に
置かれて何も削除されません。あなたは自分の space に残ります。他の Unit を待つ Unit は、
その Unit がリードのプロジェクトで完了するまで拒否されます。構築はリードの repo を
記録します。構築は、push された commit でリードが承認した内容をコピーし、
`UNIT_TAKEN_IN` を記録して、このチャットで選択されます。agent が引き受けの本人の言葉を
渡した場合（`--request-file` または `--person-words`）は、`WORKFLOW_STARTED` 行がそれを
記録し、そうでなければ `Taken from the lead's plan: <unit>` を記録します。構築がすでに
この workspace にある Unit を引き受けると、その構築を引き継ぎ、他の人が引き受けた場合は
誰の構築かを伝えます。引き受けの記録は、この workspace 自身のリポジトリから、計画が
その Unit に指定するリポジトリへ、アドレスで送られます。ここから push を受け付けない
リポジトリの場合: 引き受けは進み、git の理由を一度伝え、次に push が通ったときにそこへ
記録されます。早期開始はそれを待ち、git の理由と次の方法（リードから push 権限を得る
こと）を示します。どの Unit も引き受けられる前に、リードのプロジェクトが記録された
アドレスで到達できず、この clone 自身の remote がリードの計画を持つ場合は、引き受けを
その remote に記録し、一度だけそう伝えます。
`--early` は、他の Unit を待つ Unit を、それぞれが push した時点で開始します。ブランチは
各 repo でそれらの push 済み head から始まり、行はマージ前にまだ変わる可能性があることを
伝えます。

### `/aidlc unit push` - Unit の構築をリードのプロジェクトに送り返す

Unit の構築で、その stage が承認された後に使います。AI-DLC は構築の最後に提案します。
たとえばレビューの修正後などに、自分で実行することもできます。

```
/aidlc unit push
/aidlc unit push --later
/aidlc unit push --remote billing=team
/aidlc unit push --branch feature/refunds
/aidlc unit push --commit-message-file aidlc/.aidlc-engine/request-text/unit-push-message-<record>.txt
/aidlc unit push --finish-merge
/aidlc unit push --merge-main
/aidlc unit push --merge-main --put-aside
/aidlc unit push --undo-merge
/aidlc unit push --replace
/aidlc unit push --to-fork
```

commit メッセージ: `--commit-message-file` を指定すると、Unit の commit はそのファイルの
メッセージ全体（チケットキー、`Signed-off-by:` 行）を、git 自身の整形を通して使います。
ファイルは `aidlc/.aidlc-engine/request-text/` の直下に置き、push が終わると消費されます。
指定がなければ、従来どおりメッセージは `<unit>: <work>` です。push の質問は、使う
メッセージを表示します。agent はまず repo 自身の commit が従うスタイルで下書きし、
あなたの言葉があれば全体を置き換えます。hook やホストがメッセージを拒否した場合は、
行が相手の言葉でそう伝え、使うメッセージを受け取ることを一度提案します。再試行では、
AI-DLC がそこで作って push できなかった commit にそれを付けます（amend）。あなたの
commit や remote が持つ commit には付けません。そのような amend で hook がメッセージを
受け付けなければ、commit は元のままになります。

Unit の Code Generation が書き込みを記録した各 repo（`source-manifest.json`）で、Unit の
名前を持つブランチに切り替えます（新しいブランチは、作業ツリーが許せば fetch した
integration ブランチから、そうでなければ現在の位置から始まり、行は一緒に持ち込まれる
未 push の commit を示します）。そのファイルだけを `git commit`（あなたの ID、署名、
pre-commit と commit-msg の hook）で commit し（あなたも変更していたファイルは Unit の
変更だけ。自分で commit してまだ push していない Unit のファイルは、commit したとおりに
ブランチに載り、あなたの commit はその場に残ります）、すべての repo の commit が済むと
`git push -u <remote> <unit>` を実行します。force も `--no-verify` も使いません。remote は
git が push する先（`branch.<unit>.pushRemote`、`remote.pushDefault`、ブランチの remote、
次に `origin` または唯一の remote）です。`--remote <repo>=<name>[,...]` で代わりに指定
でき、複数あって何も設定されていない場合は、push の提案がそれぞれを列挙します。その他の
未 commit の作業は、未 commit のまま持ち込まれ、commit されることはありません。行は
現在の位置と戻り方を伝えます。push 後にホストがあなたのブランチについて表示する、
リンクを含む内容（GitHub の pull request 作成リンクや、GitLab の merge request の作成
または表示リンクなど）は、ホストが表示したとおりに行に含まれます。拒否された push は、
ホストや git の言葉で一度伝え、
何も再試行しません。結果（各 repo のブランチ、base、push したすべての head、変更した各
ファイルの blob と patch-id、およびリードのプロジェクトの後続 stage が読む Unit の出力）は、
リードのプロジェクトの Unit の claim に書かれ、`UNIT_PUSHED` が記録されます。リードの
プロジェクトが受け取るまで（`Unit Push: unsent`）、次のステップは再送を提案します。その
提案に Not now と答えると、送るまで Unit の記録に結果がないことが伝えられ、以後は提案
されません。依頼すれば `unit push` が送ります。リードのホストのルールによる拒否（git の
`[remote rejected]`）は、ホストの言葉で、オーナーに何を依頼するかと共に一度伝え、その
チャットでは送信を再び提案しません。引き受け自体がそこに記録されていない間は、確認で
記録されるまで提案は待ち、構築の最後はチャットごとに一度、リードのプロジェクトが結果を
まだ受け取っていないことを伝えます。Unit が変更し、リードの計画に載っていなかった repo
は、先に構築の repo に追加され（`intent add-repo`）、一度だけ伝えます。repo で進行中の
ままの merge、rebase、cherry-pick、revert の上に commit することはありません。push は
そう伝え、完了させるか脇に置く git の方法を示します。Unit 自身のブランチ上の、解決する
ものが残っていない merge（たとえば、新しい integration ブランチをマージしたやり直し）は、
代わりに提案されます。**Finish the merge and push**（マージを完了して push）は
`--finish-merge` を実行し、あなた自身の `git commit --no-edit` でマージを完了してから
push します。`--later` は何も push せず、今はしないと言ったことだけを記録します。

push のために、コードリポジトリで Unit のブランチを現在の位置から開始する必要があり、
main（Unit のマージ先ブランチ。team の Integration ブランチが設定されていればそれ）が
Unit 自身のファイルを変更していた場合、次のステップは main を取り込むことを一度提案
します。yes の場合、`--merge-main` は main を fetch し、あなた自身の git（hook、署名、ID。
git 自身のマージメッセージ、または指定した場合はあなたのもの）で Unit のブランチに
マージして、再びブランチを push します。書き換えも強制もしません。衝突はあなたが解決
するために残し、`--merge-main` はその後、完了して push します。解決後の素の push と同じ
です（git 自身のマージメッセージ、または指定した場合はあなたのもの）。`--undo-merge` は
待機中のマージを取り消します。main が変更するファイルにあなたの変更がある場合や、main が
追加する場所にあなたのファイルがある場合は、何もマージする前に止まり、次の方法を示し
ます。workspace 自身のリポジトリでは、ここに未 commit の変更があり、main も変更する
AI-DLC の記録のファイル（rule ファイル、`repos.json`）がある場合も同じように止まり、
提案が出ます。yes の場合、`--merge-main --put-aside` は、その変更を git に保持し、ファイルを
commit 済みのコピーに戻し、main を取り込み、ステップのどの終わり方（マージ済み、衝突の
待機、マージの取り消し、push の拒否）でも、main の変更の上にあなたの変更を未 commit の
まま戻します。衝突の完了でそれがマージ commit に入ることはありません。きれいに戻らない
場合、人と worker が読むファイル（rule、knowledge、stage のドキュメント）は、git の
マーカー付きで両方を持ちます。`repos.json` は、両側が異なるリポジトリを追加しただけの
場合は組み合わせます。同じリポジトリの記載が異なる場合は、行がその名前を挙げ、どちらを
残すかを尋ねます。それ以外は main のままにし、変更は行が示す id の下で当面 git に保持
します（永久ではなく、しばらくすると git が破棄することがあります）。ツールが読む
ファイル（任意の JSON ファイル、state ファイル、audit）や、git がテキストとしてマージ
できないファイルは、まず何にも触れずに試します。変更が戻らない場合、ステップは開始せず、
行は両方を表示して調整できるようにすることを提案します。

remote の Unit ブランチに以前 push した構築がまだあり、今の構築がその上に載っていない
場合（差し戻し後に新しい main からやり直した、マージされた内容の上に移した構築など）、
push は、そのブランチを置き換えるか、新しい `<branch>-2` を push するかを尋ねます。
そのブランチから開いた pull request は、置き換え後も同じものです。新しいブランチには
独自の pull request が必要です。`--replace` は、まず各リポジトリの remote のブランチを
読み、この構築の最後の push がそこに残したもの（workspace 自身のリポジトリでは、
AI-DLC の記録の commit が上に載ったもの。または上記の提案で行った main のきれいな
マージ）に対して `--force-with-lease` で push します。そのため、他の人がそこに置いた
commit があれば、どのリポジトリのどこも置き換えません。リポジトリのマージ先ブランチは
決して置き換えません。push の行は、ブランチが以前指していた commit を示します。
逆に remote のブランチがあなたより先行している場合（ホストの Update branch が main を
pull request にマージした、提案がそこで commit された、など）は、push はまずその commit
をあなた自身の git でブランチに取り込み（fast-forward のみ。stash、マージ commit、force
はしません）、その上に push するので、何も置き換えられません。その方法で取り込めない
場合（Unit も変更するファイルを変えている、またはあなたの変更が邪魔になる）は、何も
push する前に止まり、commit とファイルを示して、取り込むことを提案します。
`--merge-main` は、remote のあなたのブランチをあなた自身の git でマージし（衝突はあなたが
解決し、もう一度 `--merge-main` で完了、`--undo-merge` で取り消し）、通常どおり push する
ので、pull request は同じものになります。もう一つの方法は、その commit を含まない新しい
ブランチです。置き換えは、ここで書き直した構築（やり直し、rebase）のためのものです。

Unit の記録の送り先リポジトリがあなたの push を受け付けず、その clone に、計画の
アドレスではない remote が 1 つ（あなたの fork）ある場合、引き受けの次のステップは、
自分の pull request のために、その fork に Unit のブランチを早めに push することを一度
提案します。ブランチには空の commit を 1 つ載せます（メッセージは下書きされ、あなたの
ものがあれば置き換えます）。yes の場合、`--to-fork` はあなた自身の git で計画の main を
fetch し、計画の remote を追跡せずにそこから Unit のブランチを作り、ブランチに独自の
内容がない場合にだけ空の commit を作って、upstream を fork に設定して push します。その
ため、後の Unit 自身の push もそこに送られます。pull request を開くのはあなたです。push が
拒否された場合は空の commit を取り消します。Not now（`--to-fork --later`）は何も push せず、
下書きを削除します。後でそのブランチを置き換える場合（たとえば計画の main への rebase
後）は、早期の push がそこに残したものに対して lease します。それはこのコンピュータだけが
知っているので、別のコンピュータからの push では新しいブランチを提案します。早期の push は
自分の言葉で依頼することもできます。`--to-fork --remote
<repo>=<name>` は、clone に複数ある場合に fork の remote を指定します（計画のアドレスのもの
は指定できません）。そのリポジトリがまだここに clone されていない場合、引き受けの clone の
提案は、指定されたアドレスの fork を素の git で clone することも提案するので、team の
`repos.json` に fork のアドレスが入ることはありません。Unit 自身の push が拒否され、ホストが
独自のルールを示さない場合、行は代わりに fork への push を提案します。fork のアドレス
（あなたの指示で clone に remote として 1 つ追加）か、すでにある remote の名前を指定して
ください。

ブランチは、指定しなければ Unit の名前になります。team のブランチに独自の規則がある場合
（pre-push hook やホストが `feature/...` を要求する場合）は、名前を伝えると agent が
`--branch <name>` で渡します。それ以降、Unit のブランチはその名前になります。Unit の名前で
作られ、まだ push されていない repo では、`git branch -m` と同じように名前が変わります。
以後のすべての push、push の提案、リードのプロジェクトが読む結果はその名前を使います。
`/aidlc unit <verb> --help` は、その動詞の使い方を表示し、何も変更しません。

### `/aidlc unit propose` と `/aidlc unit amend` - 共有する入力を変更する

Unit の構築で、`propose --input <file> [--file <changed text>]` は、Unit が承認されたときの
ファイルの 1 つに対する変更（あなたが編集したコピー、または `--file` のテキスト）を、
コマンドが指定するリクエストファイル（`--request-file`）のあなたの言葉と共にリードに
送ります。構築は続行し、あなたのコピーが変わった場合は一度だけ提案します。リードの
プロジェクトでは、共有計画の所有者に、team 版のパスを示して一度だけ尋ねます（"Not now" の
後は再び出さず、ボードが以後の各チャットで一度ずつ選択肢を提示します）。agent は
`amend <unit> --input <file> --answer <approve|reject> --request-file <file>`
を実行します（`--input` は、変更のファイルを記録のパスで指定するか、その Unit で待機中の
変更のうち 1 つだけが末尾に持つファイル名で指定します。それ以外は何も記録されず、拒否は
待機中の各変更をパスと共に挙げます）。返答はそのファイルに書きます。質問が表示された後の
本人の言葉であり、空でなく、agent の言葉でもないものです。記録は、その返答が届いた
メッセージから、入力されたとおりに保持します（agent は `--message <id>` で別のものを指定
します）。古いコピーに対する変更は、その後承認されたテキストに適用します。2 つがうまく
合わない場合は何も変えず、両方を表示し、リードがそれらから組み立てたテキストは
`--file <that text>` で書かれたとおりに承認されます。承認された変更は、それを使った各
stage について `SHARED_INPUT_AMENDED` と共にリードのプロジェクトの記録に書かれ、その
ファイルを stage が読むすべての Unit の claim に書かれます。届かなかった team は名前が
挙げられます。

### `/aidlc unit send-back` - 引き受けられた Unit を Build and Test から差し戻す

リードのプロジェクトで、Build and Test が、誰かが引き受けた Unit に不足を見つけた場合、
`send-back <unit> --request-file <file>` は、失敗の言葉そのもの（先にファイルに書きます）
で、構築した人に差し戻します。結果と完了は claim から外れ、ボードは構築者に差し戻された
状態で表示し、構築者はその言葉と共に一度知らされます。再びマージされると、リードの
プロジェクトが改めて記録します（`UNIT_SENT_BACK`。失敗の内容と並べて、差し戻すという
リード自身の言葉と、それが届いたメッセージを保持します）。リードのプロジェクトでは何も
再構築しません。代わりにリードのプロジェクトで直す場合は、agent が引き取り
（`unit assign --here <unit>`）、そこで Code Generation を再開します。

### `/aidlc unit catch-up` - Build and Test の前にこの checkout を最新にする

リードのプロジェクトで、すべての Unit が remote でマージされ、この checkout がまだそれらを
持っていない場合、Build and Test は一度尋ねます。`catch-up` は、該当する各 repo のブランチ
（checkout されている Unit のマージ先ブランチ）を、remote のコピーまで進めます。まず
index のコピーで移動を試してから fast-forward し、git が無視するファイルを上書きする
ことはありません。squash または rebase マージにより、ブランチの作業がすべて remote の
コピーに含まれたまま ahead かつ behind になった場合は、代わりに `git reset --keep` で
そろえ、元の commit を示します。stash、merge、force はしません。git が拒否する移動
（あなたのファイルが邪魔になる）は何も変えず、git の言葉でそう伝えます。Build and Test は
ここにある内容で実行されます。

### `/aidlc unit rebase` - 早期開始の構築をマージされた内容の上に移す

別の Unit の push 済みブランチ上で早期に開始した Unit の構築では、その Unit がリードの
プロジェクトで完了すると、構築は、自身の Unit もそこで完了していない限り、マージ先の
ブランチに移すかを一度尋ねます。`rebase` は、早期に開始した各 repo でこれを行います。
そのブランチを fetch し、構築自身の commit だけを、あなた自身の git で載せ替えます
（他の Unit を commit を保ってマージした repo では素の rebase、squash やホストの rebase
後は構築を開始した head からの rebase。独自の commit がまだない構築は移動し、未 commit の
作業を保持します）。何も push しません。push していた構築では、次の push が、載せていた
ブランチを置き換えるか新しいブランチを push するかを尋ねます（`--replace`）。行は現在の
位置と、元のブランチへの戻り方を伝えます。衝突はすぐに取り消します。行は git の言葉を
示し、その repo で構築が元の状態であることを伝えます（git が取り消せない場合にだけ
`git rebase --abort` を示します）。そこであなたがすでに進行中の rebase、merge、
cherry-pick、revert には触れません。行は完了させるか脇に置く方法を伝え、終わったら
移動を再び提案します。あなた自身の変更のために git が移動できなかった場合も同様です。

### `/aidlc unit lead-here` - 別の checkout から作業をリードする

作業の計画を作っていない checkout（別のマシンの新しい clone）では、リード自身への質問
（sign-off、構築者が提案した変更への回答）は出ません。ステップは、チームメイトの clone と
同じく、ボードと引き受け可能な Unit を表示します。同じコンピュータで計画を作った checkout
から作った worktree（`git worktree
add`、またはツール独自のセッションごとの worktree）は、その checkout とみなします。何も
言わなくてもリードのビューになり、そこで `unit lead-here --off` を実行すると、その worktree
だけで取り消されます。この作業をリードしていると言うと、そこで続けるように頼んでもそうで
なくても、agent はあなたの言葉と共に `unit lead-here` を実行し、同じターンでリードの
ビューを表示します。その checkout 自身の audit に `LEAD_HERE_SET` を記録し、以後はリードへの
質問がそこに出ます。そこではこの作業をリードしていないと言うと、agent はあなたの言葉と
共に `unit lead-here --off` を実行します。同じ行を `Lead Here: off` で記録し、以後その
checkout は、その間にリードの作業がそこで何をしたかにかかわらず、再びチームメイトの
ビューになります。どちらの場合も計画には何も書きません。その checkout がリードだった間に
計画に書いたものは残り、リード自身の確認で尋ねられます。

作業をリードしていない checkout では、リード自身の言葉は何も書き込みません。sign-off、
差し戻した repo、あなたの言葉で数えるマージ、構築として指定した pull request、構築者が
提案した変更への回答、sign-off の設定、Unit の承認の設定、解放した Unit、Build and Test
からの差し戻し、計画の共有、別のリポジトリへの移動、ブランチからの取り外しが該当します。
その clone では作業ごとに一度、そこから作業をリードしているかを尋ねます。yes はそれを
記録して作業の状況を示し、依頼を実行し、以後はリードへの質問がそこに出ます。no は
リードに任せたままにし（`unit lead-here --off`）、後でそこでリードの言葉を使うと、その
旨と、実はリードしている場合の方法を伝えます。そこで保持したプラクティスはそこに残り、
計画には書かれません。

### `/aidlc unit lead-sign-off` と `/aidlc unit sign-off <unit>` - リードの sign-off

`lead-sign-off on|off` は、リードのプロジェクトの作業の state に `Lead Sign-off` を記録
します。デフォルトは off です。on の間、引き受けられた Unit は、リードがその結果を
sign-off し、変更したすべての repo がマージされて初めて完了と数えます。リードの
プロジェクトに結果がなく、あなたの言葉でマージ済みと数える Unit は、その言葉で完了に
なります。sign-off するものがないためです。リードのプロジェクトは、結果が届いたとき、
および移動が保持した Unit の stage を過ぎた場合は、stage が残っている間にそのマージを
記録するステップで、一度尋ねます（最後の stage の後は、作業の最後が待っていることを
伝えます）。回答が数えられるので、"Not now" の後は質問は再び出ず、ボードが以後の各
チャットで一度ずつ選択肢を提示します。agent は、返答をそのファイルに書いて
`sign-off <unit> --request-file <file>` を実行します。本人の他の回答と同じ規則
（本人の言葉で、質問が表示された後のもの、agent の言葉ではない）に従います。記録は、
返答が届いたメッセージから、入力されたとおりに保持します（agent は
`--message <id>` で別のものを指定します）。

### `/aidlc unit turned-down <unit> --repo <repo>` - repo を差し戻す

リードのプロジェクトで、1 つの repo の team の pull request が却下された場合に使います。
agent は、コマンドが指定するリクエストファイル
（`--request-file aidlc/.aidlc-engine/request-text/unit-turned-down.txt`）のあなたの言葉と
共に実行します。あなたの言葉は Unit の claim に書かれ、それを伝えたメッセージで入力
されたとおりの言葉も並べて書かれます（agent は `--message <id>` で別のものを指定します）。
team は次のステップで一度知らされ、構築は、変更して再び push できるように Unit を
Code Generation に戻すかを一度尋ねます。すでにマージされた repo はマージされたままです。

### `/aidlc unit merged <unit> --repo <repo>` - repo をマージ済みと数える

リードのプロジェクトで、repo がボードに見えない方法で team の Unit をマージした場合
（変更を手で作り直した、別のブランチ経由でマージしたなど）に使います。agent は、コマンドが
指定するリクエストファイル
（`--request-file aidlc/.aidlc-engine/request-text/unit-merged.txt`）のあなたの言葉と共に
実行します。それを伝えたメッセージで入力されたとおりのあなたの言葉（agent は
`--message <id>` で別のものを指定します）が Unit の claim に書かれ、Unit の完了記録が
それを保持します（"by your word"）。Unit が変更したすべての repo が、ボードの確認か
あなたの言葉でマージ済みになると、直ちに記録されます。
"<unit> is recorded as merged here." まだマージされていない repo があれば何も記録せず、
行はどれかを伝えます。
workspace 自身のリポジトリで構築する作業で、構築者がコードを独自のリポジトリに push した
ために記録に結果が届かなかった Unit は、指定したリポジトリについて、あなたの言葉で
マージ済みと記録します。
team 自身の構築では、代わりに次の方法を示します。マージはリードのプロジェクト自身が確認
します。

`--pull-request <n>` を付けると、その repo の pull request `<n>` を Unit の構築として
あなたの言葉で指定します（たとえば、自分の fork にしか push できないパートナー team）。
番号は計画に書かれ、git がその pull request の最後の head が repo にマージされたことを
示すと（GitHub では `refs/pull/<n>/head`、GitLab では `refs/merge-requests/<n>/head`）、
Unit はマージ済みと数えます。AI-DLC は他の pull request を読みません。ボードは
"its build is pull request 7 in
reports" と表示します。同じ repo に別の番号を指定すると置き換わります。以前の番号
（またはあなたの言葉）ですでにマージ済みと数えていた Unit は、そのマージが取り消され、
新しいものがマージされると数えます。`/aidlc unit release <unit>` は指定を外し、Unit を
再び人や team が引き受けられるようにします。それを通じて、またはあなたの言葉だけで
数えたマージも同じように取り消されます。各取り消しは、計画への 1 つの変更と、audit の
1 つの `UNIT_MERGE_TAKEN_BACK` 行です。その間に引き受けられた Unit は引き受けられた
ままです。

### `/aidlc unit adopt <unit>` — チームメイトの有効な claim を引き継ぐ

新しい clone で、該当するローカルの claim ブランチを fetch して checkout し、次を実行します。

```bash
git fetch origin refs/heads/claim/<intent-id8>/user-profile-api:refs/heads/claim/<intent-id8>/user-profile-api
git switch claim/<intent-id8>/user-profile-api
/aidlc unit adopt user-profile-api
```

引き継ぎは、checkout した claim の OID とペイロードを、space、intent UUID、Unit、世代、
nonce、結び付いた audit シャードを含めて、有効な ref と照合してから、checkout ローカルの
scope の刻印を書きます。以後の audit の書き込みは claim の既存のシャードを保ち、
`publish` は同じ試行を続けます。担当者のローカルの audit 記録は claim と一緒に届き
（publish の引き渡し commit が、main が取り込む範囲の外で、担当者の commit と並べて
運びます）、この checkout がすでに書いた行と合流します。そのため、本人がすでに回答した
質問は回答済みのままで、作業は再び尋ねることなく再開します。

### `/aidlc --release <unit>` と `/aidlc unit release <unit>` — claim を解放する

unscoped main の checkout から、有効な claim を解放します。解放は ref を削除せず、世代を
進める tombstone を発行するので、刻印を持つ古い試行は claim に関わる境界で安全側に
失敗し、claim の履歴は引き続き調べられます。

```
/aidlc --release user-profile-api
/aidlc unit release user-profile-api
/aidlc unit release user-profile-api --expect-nonce <current-claim-nonce>
```

Unit が解放されて再び claim された後の解放には、`aidlc-unit.ts status` の
`--expect-nonce` が必要です。これでコマンドが後継の試行に結び付き、出力を失った再試行が
それに tombstone を付けるのを防ぎます。

Unit の構築（リードの Unit を team が引き受けたもの）では、`unit release <unit>` が
引き受けから戻る方法です。リードのプロジェクトの claim が解放されて再び開き、構築は
記録と audit を保ったままアーカイブされます。リードのプロジェクトでは、
`unit release <unit>` は、誰かが引き受けた Unit や、リードがここで構築した Unit を再び
開きます。作業をリードしていない checkout では、そこで引き受けた Unit に対する
`unit release <unit>` は引き受けから戻る方法で、それ以外の Unit ではリードの言葉の 1 つに
なります（上記の `unit lead-here` を参照）。

### `/aidlc unit participate` — ガイド付き選択を有効にする

この clone に、gitignore される参加者マーカーを書きます。以後、unscoped main で引数なしの
`/aidlc` を実行すると、claim 可能、claim 済み、依存関係でブロックされた行を持つ型付きの
Unit 選択が出ます。共有された作業の新しい clone には不要です。その `/aidlc` は、引き受け
可能な Unit を自ら提案します。マーカーのないファシリテーターの checkout は、代わりに
ターミナルでの fan-out の通知を受け取ります。

```
/aidlc unit participate
```

### `/aidlc unit share` - main を共有する

Unit の claim を持たない team の作業の checkout で、integration ブランチ上で実行します。

```bash
/aidlc unit share
```

ここで git が変更ありと示すもの（git が追跡していないファイルを含み、無視されるファイルと、
`.gitignore`、`.gitattributes`、`AGENTS.md`、`opencode.json` の AI-DLC 自身の部分は除く）を
commit し、integration ブランチを素の push（force は決してしない）で remote に送ります。
これで計画から Unit を引き受けられるようになり、取り込まれた Unit が見えるようになります。
push が済むと、何を commit したかを示します。ファイル数と、`aidlc/` の外のものは最大 10 個
を変更、新規、削除の別と名前で、残りは件数で示します。`Home Location` が記録されている
場合（計画を独自の ref として共有）は、AI-DLC の記録と、ここで構築した Unit のコード
だけを commit し、あなたの他の変更は含めず、ファイル名は示しません。ここで Unit のコードが
構築されず、計画がまだ共有されていない場合は、これでは計画は共有されなかったと伝え、
共有を提案します。その後、この checkout は Unit を構築する代わりにボードを表示します。
remote が拒否した push は commit を残し、理由を伝えます。ブランチへの直接 push を
受け付けない場合（ホストのルール）は、ホストの言葉でそう伝え、`"shared": false` で
終了コード 0 になります。次のステップは、計画を独自のブランチに置くことを一度提案します
（計画がすでに team と共有されている場合は、行がそう伝え、代わりに作業についての AI-DLC の
メモを独自のブランチに置く提案になります。`Home Location` が記録され、ここで Unit のコードが
構築されず、計画が未共有の場合は、次のステップは計画を共有するかを尋ね、そのメモの提案は
共有後に出ます）。それ以外の場合は、ブランチを pull してから再び共有してください。
`--branch` は、share 自身の commit を独自のブランチ `aidlc-plan-<work>`（使用中なら
`-2`、`-3`）に置き、upstream を設定して push し、pull request を開くためのホストのリンクを
伝えます。その後で初めて checkout がそのブランチに移り、integration ブランチは元の位置に
戻ります。ホストがそのブランチも拒否した場合は何も変わりません。`--back` は、その commit が
integration ブランチに入った後、そのブランチを remote のものにそろえ（fast-forward のみ）、
切り替えます。git が拒否した場合は git の理由を伝え、checkout はそのままです。別のブランチ
にいる checkout は、そこで計画（aidlc/）を commit して何も push せず、そのブランチでは
ないことを伝えます。ブランチに push して通常の方法でマージしてください。`"shared": false`
で終了コード 0 になります。そこでは `/aidlc` が計画を commit するかを一度尋ね、yes がこれを
実行します。計画の独自ブランチ上では、そのブランチを push するので、その pull request に
新しい計画が反映されます。`/aidlc` は、必要になったときにこのステップを自ら提案します。
リードの checkout で Unit が始まる前と、remote にまだない取り込みの後です。commit は
`--commit-message-file` が指定するファイルのメッセージ全体を使います（指定がなければ
`Share the plan`、取り込み後は `Record the <unit> landing`）。これで終わる各提案は、
agent が repo 独自のスタイルで下書きしたメッセージを表示し、あなたの言葉があれば置き換え
ます。ファイルは share が終わると削除されます。push が通らなかった場合は保持されるので、
同じコマンドをそのまま再実行できます。

各 Unit を引き受けた人の workspace で構築する作業（`Home
Location` が記録されている）では、`unit share --plan` は、計画を独自の git ref
`refs/aidlc/plans/<work id>` として、Unit を引き受ける全員が読めるコードリポジトリ 1 つに
共有します。作業のリポジトリのうちアドレスを持つ最初のもの、または `--repo <name
or address>` で指定したものです。ref は `plan.json`（Unit、それぞれを構築するリポジトリ、
stage と設定）、stage が書いた入力（それぞれ承認日時付き。承認後に変更したファイルは、
変更ありとして日時なしで送ります）、team のプラクティスと project の rule を持ちます。
あなた自身の git で、ref の先端の上の commit として push し、force は決してしません。
workspace では何も commit も push もせず、ブランチは作らず、コードの clone に remote や
設定が増えることもありません。計画の場所と、Unit を引き受ける人に必要なアドレスを
伝えます。新しい内容がない状態で再実行すると何も書きません。到達できない、push を拒否
する、ここにアドレスがないリポジトリは、git やホストの言葉で伝え、何も書きません。
ref にあるものがこの AI-DLC が読める計画でない場合、share は新しい commit として計画を
上書きし、各 Unit の判断を、その ref の履歴にあるこの作業の最新の計画から、なければ
このコンピュータのコピーから引き継ぎます。引き継ぐものがなければそう伝えます。新しい
AI-DLC が書いた計画は上書きしません。計画の共有後に `--repo` で別のリポジトリを指定
すると、そこへ移動します。計画自身の履歴に、置き場所とバージョンだけを変えた commit を
1 つ追加し、次に古いリポジトリの ref に移動先のメモを残します。そこで計画を読む team は
それに従います。計画の以前のバージョンは両方のリポジトリで読めます。古いリポジトリが
メモを受け付けない場合、計画は新しい方に残ります。AI-DLC は、古い方に移動先のメモが
ないことを伝えるので、Unit を引き受ける全員に新しいアドレスを知らせてください。次の
3 つの場合は、書いたばかりのコピーを取り消し、計画は元の場所に残ります。メモのために
古いリポジトリに到達できなかった、その間に計画が変わり続けた、古い計画が独自の commit
メッセージで書かれていた（メッセージの規則がある可能性が高い）場合です。最後の場合は、
メモ用の commit メッセージを指定して、移動をもう一度依頼してください。あなたの他の
コンピュータは、次の確認か share でメモに従います。そこの計画にないあなたの言葉を持つ
コンピュータはそれを列挙し、`--carry-words` で伝えたとおりに計画に書きます。そこの計画に
Unit の反対の判断や別の差し戻しがある場合は、行がどちらを有効にするかを尋ねるか、この
コンピュータのものを代わりに置くことを提案します。`--stands <unit>=here` はこの
コンピュータの言葉をそこに書き、`--stands <unit>=plan` は計画のものを残します。行がどちらを
有効にするかを尋ねた場合、その Unit の他の言葉はどちらの回答でも反映されます。回答は
何も記憶しません。`--carry-words` は依頼のたびに改めて判断し、このコンピュータが同じ
リポジトリへ 2 度目の移動をする場合は再び尋ねます。walking skeleton のコードが workspace
自身のリポジトリで構築される場合、share はそのコードと AI-DLC の記録も commit して、
上記のように push します（pull request には `--branch`）。JSON 出力は
`plan: { repo, address, commit }` を持ちます。

人が開けるブランチを求める自分の言葉があれば、`unit share --plan --visible` は、ref の
代わりに、そのリポジトリのブランチ `aidlc/plans/<work id>-<label>` に計画を置きます
（すでに ref として共有した計画は履歴ごとそこへ移り、ref は削除されます）。これはマージ用
ではありません。そこのすべてのブランチで動くジョブ（チェック、掃除）は、パターン
`aidlc/**` で対象外にできます。ホストがルールで計画の ref を拒否する場合、share は、独自の
commit メッセージを使う方法と並べて、ブランチを提案します。計画がブランチに載った後は、
すべての share、言葉、移動がそのブランチで行われます。`unit share --plan
--off-branch` は、計画を履歴ごとそのままそこの ref に戻してブランチを削除します。計画が
閉じられた後は、ブランチを取り下げるかを一度尋ねます。

計画を main にも置くという自分の言葉があれば、`unit share --plan --main` は上記のように
計画を共有し、次に AI-DLC の記録（あなたの他のものは含まない）を commit して integration
ブランチを push します。`--plan` なしの `unit share` と同じです。計画が workspace 自身の
リポジトリにあり、Unit のコードがここで構築されない場合の 1 ステップです。別のリポジトリに
ある計画にはこのステップはありません。独自のブランチ上では、そこで commit して何も
push しません。ブランチが直接 push を受け付けない場合は一度そう伝え、あなたの指示による
次のステップは `unit share --branch` です。

### `/aidlc unit commit-record` - このブランチに AI-DLC の記録を commit する

```bash
/aidlc unit commit-record [--update [--leave <path>]...] [--commit-message-file <file>]
```

`aidlc/` 内の git が無視しないものすべてと、プロジェクトルートの git が無視しない
`repos.json` を、この checkout がいるブランチに commit し、何も push しません。`aidlc/` の
外でステージしたファイルはステージされたままで、commit に含めません。`aidlc/` の下で
ステージしたファイルは、作業ツリーの状態で含めます。あなた自身の git hook と署名が
実行され、commit を拒否した hook は git の言葉で伝えます。commit と含めたファイル数を
示すか、新たに commit するものがないことを伝えます（終了コード 0）。次の場合は何も
commit せず終了コード 1 になります。git リポジトリの外、あなたの rebase、merge、
cherry-pick、revert が進行中（完了させるか脇に置く方法を示します）、どのブランチにも
いない、リードの作業も持つ workspace の clone 内の Unit の構築（`aidlc/` がリードの記録を
持つ）です。team 自身の workspace での Unit の構築では、その構築自身の記録を commit
します。自身のフォルダと、git がその space をまだ何も持たない間はその space 自身の
フォルダで、他の作業のフォルダは含めません。`/aidlc` は、repo の一覧が変わり、まだ commit されていないときに一度提案します。

`--update` を付けると、代わりに更新で変わった AI-DLC 自身のファイルを commit します。
Unit の構築でも同様です。対象は、インストール記録
（`<harness folder>/tools/data/aidlc-manifest.json`）が示すとおり、AI-DLC が書いた内容の
ままで、最後の commit 以降あなたの変更が入っていない各ファイル（`AGENTS.md` や
`.gitignore` のようにあなたと共有するファイルは、あなたの部分が最後の commit のままの
場合だけ）、更新が削除したファイル、そして git がプロジェクトルートで追跡する
`repos.json` の `aidlc/` への移動（この commit が行います）です。`aidlc/` の他のものは
含めません。AI-DLC があなたの設定と統合する設定ファイルと、その移動は、更新後の提案が
commit メッセージを下書きした場合にだけ含めます。commit が通らなければ、一覧はルートに
残ります。`--leave <path>` は、更新前にあなたの変更を持っていた設定ファイルごとに 1 回
指定し（提案がコマンド全体を書きます）、そのファイルを除外します。`-` で始まるパスや
プロジェクト内にないパスは、git に何かを尋ねる前に拒否します。メッセージファイルが
なければ、commit は `Update AI-DLC to <version>` になります。含めなかった AI-DLC の
ファイルはすべて出力に示します。

commit は、`--commit-message-file` が指定するファイル（
`aidlc/.aidlc-engine/request-text/` 直下のファイル）のメッセージ全体を使い、なければ
`Update
AI-DLC's record` を使います。この commit で終わる各提案は、agent が repo 独自のスタイルで
下書きしたメッセージを表示し、あなたの言葉があれば置き換えます。commit を拒否した
あなたの hook は git の言葉で伝え、次の方法を示します。使うメッセージを AI-DLC に伝えると、
それで commit します。ファイルは commit が作られると削除されます。

### `/aidlc unit publish <unit>` — 完成した候補を発行する

scope された team の checkout で、成果物、ソース、state のミラー、audit シャードを commit
した後に実行します。`--commit` を付けると先に commit します。Unit が完成して承認されると、
`/aidlc` がこのステップを自ら提案します。`--commit` は Unit 自身の作業を commit します。
追跡中のファイルへのすべての変更、`aidlc/` 下の記録、Unit の source manifest に載っている
新しいファイル（Code Generation が書いたと述べるもの）です。それ以外の新しいファイル
（AI-DLC 自身のインストールや、`.gitignore` に載っていない `node_modules` など）は、
ディスクに未 commit のまま残り、publish は除外した数を一度伝えます。commit した内容は
share と同じ方法で示します。`--include <path>` は新しいファイルやフォルダも含めます
（それぞれに 1 回指定するか、すべてには `.`）。publish の後に実行すると、それらを含めて
再び publish します。

```bash
/aidlc unit publish user-profile-api
/aidlc unit publish user-profile-api --commit
/aidlc unit publish user-profile-api --commit --include docs/diagrams --include README.md
```

このコマンドは、追跡対象がクリーンな worktree を要求し、有効な claim ref を、claim と
実装の両方の履歴を保つ候補 commit へ CAS で更新します。`.gitignore`、`.gitattributes`、
`AGENTS.md`、`opencode.json` の AI-DLC 自身の部分（新しい clone でセッションが始まると
書かれるもの）は、ここでも取り込み時にも数えません。未 commit のままで、それ以外の変更は
引き続き両方を止めます。Unit の `construction/<unit>/` フォルダ外の記録（たとえば
`contract-summary.md` のような Inception の成果物）への変更も publish されますが、pin は
その候補を拒否するため、publish はファイルを挙げ、ブランチから取り除いて main で変更し、
再び publish するように伝えます。pin と land も拒否し、Unit を claim した checkout で
取り除くように伝えます。claim した checkout は、自身の audit 行（セッション、ターン、
回答）を intent の記録の `.aidlc-engine/audit/` 下のローカル記録に保持します。AI-DLC の
`.gitignore` がこれを commit から除外し、claim の追跡対象シャードには、pin が受け付ける
Unit の根拠だけが入ります。そのため候補は commit そのままであり、Unit が取り込まれた
後、claim した checkout で main を素の pull をすると、書いたすべての行を保ったまま
fast-forward します。

### `/aidlc unit pin <unit>` — 候補の根拠を固定する

unscoped main で実行します。

```bash
/aidlc unit pin user-profile-api
```

pin は claim ref を fetch し、その正確な OID と世代、新しい pin トランザクション ID を
記録して、成果物、Unit のレシート、team の gate、reviewer の判定、Plan Approval、state、
audit シャードの搬送を、その commit から直接読みます。main にマージせず、worktree も
作りません。`git merge-tree` でマージを試し、main と衝突する候補は、マージの質問の前に、
ファイルと Unit の担当者向けのステップ（claim した checkout で main をマージし、解決して、
再び publish）を示して拒否します。ここの main に、remote の integration ブランチにまだ
ない commit がある場合（push していない取り込み）、担当者のマージは remote を読むため、
ステップは先に main を push するように伝えます。claim に結び付いた team シャードは、
その Unit の試行のレシートだけを持てます。main 権限の行、別の Unit の記録やレシートの
パス、余分なシャード、その他の workflow 記録のパスは拒否します。pin は、候補の base に
おける Unit のエントリ（種類と依存関係）と、アクティブな Unit ごとの stage 列も、現在の
main と比較します。Construction の契約が変わっていれば、rebase と再 publish が必要です。
計画が他の場所で Unit を追加、削除、変更しただけでは不要です。Unit の記録ツリー外の
製品ソースのパスは、人のマージ gate 向けの根拠に列挙します。claim した checkout で保持した
rule（space の `memory/project.md` または `memory/team.md`）もそこに列挙され、Unit と
一緒に取り込まれます。

pin と land は、依存するすべての Unit が main に取り込まれるまで、Unit を拒否します。

### `/aidlc unit gate <unit>` — 固定したマージを判断する

```bash
/aidlc unit gate user-profile-api \
  --decision approve \
  --user-input "Approve pinned candidate"
```

受け付ける判断は `approve` と `reject` です。このコマンドは、pin の後に人が入力した
ターンがある場合に、その人の回答を記録します（pin の出力は、各回答に対するこのコマンドを
示します）。本人の言葉は、`--user-input` の代わりにファイルで渡すこともできます。
`--request-file aidlc/.aidlc-engine/request-text/<name>.txt` で、AI-DLC がコマンドを表示する
ときに書き出すものです（pin の後、agent は pin のコマンドが指定するファイルにあなたの
返答を書きます）。途中でシェルが読むことはありません。ファイルは判断が記録されると削除
されます。固定された Unit は、pin が fetch した integration ブランチへの通常のマージで
取り込むので、レビューした OID は直接の親として残ります。ref の移動、世代の変化、
HOLD-MERGE マーカーがある場合は、承認前に明示的な再 pin が必要です。承認すると、出力が
取り込みコマンド（`land`）を示し、agent は同じターンでそれを実行します。

gate の audit 行は、stage の gate の行と同じく、agent の説明と並べて、pin の後に本人が
言ったことと、それが届いたメッセージ（`Person Reply`、`Message Id`）を保持します。pin
より前にそのチャットで入力した本人の言葉の行が、まだどの判断にも使われていない場合、
行は pin 後のメッセージを示し、言葉はその記録に残します。human-presence guard が off の
場合は、どちらも保持しません。

### `/aidlc unit land <unit>` — 固定したトランザクションを取り込む

```bash
/aidlc unit land user-profile-api --target main
```

取り込みは、まず現在の integration ブランチを fetch し、承認された根拠を、Unit DAG の
現在の Unit エントリ（種類と依存関係）と、アクティブな Unit ごとの stage 列に対して再検証
します。契約のずれは、Git を変更する前に拒否し、rebase、再 publish、再 pin、新しい
マージ gate を要求します。次に、main が所有する engine のメタデータを保ちながら固定した
内容をマージし、Unit の行を取り込み、搬送した audit レシートを確定します。クラッシュから
の復旧には、冪等な各ステップを個別に実行します。

内容の方針は、候補と完全一致することです。main と候補の両方が共有ファイルを変更した
場合、きれいな自動マージであっても、結果が固定した候補の blob と等しくなければ、commit
前に拒否します。team のブランチを現在の対象に rebase し、そこで解決して、新しい pin の
ために再び publish してください。

```bash
/aidlc unit land user-profile-api --step git
/aidlc unit land user-profile-api --step state
/aidlc unit land user-profile-api --step audit
/aidlc unit merge-status user-profile-api
```

claim レジストリが利用できない間、gate と land は安全側に失敗します。`--step git` が
レビュー済みのマージ commit を取り込んだ後にだけ、該当する claim の試行が解放された
場合は、その commit を確認して、例外的な完了を承認します。

```bash
/aidlc unit land user-profile-api --step state \
  --accept-released-attempt \
  --user-input "I inspected the landed commit and accept completing this tombstoned attempt"
```

このコマンドは、前任が固定した OID である直後の tombstone だけを受け付け、承認を main の
audit とトランザクションのジャーナルに記録し、後継の claim は拒否します。

### `/aidlc unit status` — Unit の claim を調べる

現在の integration の状態と claim レジストリを読み、claim 可能、claim 済み、待機中の Unit
の集合を JSON で表示します。これは claim 時点の状態を確認する機能で、設定された git の
remote に接続することがあります。

team モードは、integration ブランチを `## Way of Working` の下の 1 行
`- **Integration branch**: <name>`（または素の `Integration branch: <name>`）から読みます。
`project.md`、次に `team.md`、次に `org.md` の順で、ブランチ名が何であっても、この行が
ある最初のファイルが優先され、周りの文章は読みません。Practices Discovery は、合意した
ブランチについてこの行を `team.md` に書きます。手で追加した行はすぐに有効になります。
AI-DLC の `org.md` は `main` を同梱します。Way of Working に言葉はあるが行がないファイル
（この行ができる前に書かれたもの）は、ブランチが必要な最初の team ステップの前に agent
が読みます。言葉が示すブランチを行として記録し
（`aidlc engine state practices-branch --file <file> --branch <name>`）、示していなければ
示していないことを記録して（`--none`。AI-DLC 自身の git で無視される記録に保持するので、
同じ言葉は再び読みません）、より広いファイルが答えます。尋ねられるのは、1 つの文が
2 つのブランチを挙げる場合だけです。指定されたブランチを git が使えない、または remote に
ない場合は、別の層の選択に置き換えず、由来のファイルと共に報告します。

その隣の `- **Changes reach main**: by pull request`（または `by merge request`）、
あるいは `- **Changes reach main**: by direct push` は、Integration branch の行の
ブランチ（名前が何であっても）に変更がどう届くかを示します。同じ方法で `project.md` から
先に読み、対応する share の選択肢を先頭に置いて Recommended と表示します。どのファイルにも
行がない場合は、AI-DLC の `org.md` のとおり pull request です。行のない Way of Working の
言葉は行ではなく、読みません。他の値を持つ行は、どちらの選択肢にも印を付けません。
Practices Discovery は、回答が変更のブランチへの届き方を述べる場合にだけ `team.md` に
書きます。

```
/aidlc unit status
```

---

### `/aidlc --config [section]` - セッション内のプロジェクト設定

harness の会話を離れずに、`models`、`runtime`、`providers`、`trust`、`flags`、
`project` のいずれかを設定します。section を指定しない場合、conductor はどの section を
検討するかを尋ねます。section を指定した場合は、その section がすでに整っていても、
そこで何を変えたいかを必ず尋ね、その section の選択肢と、変更しないことを提示します。

conductor は現在の状態を
`aidlc config <section> --show --json`（`aidlc config --show --json` はすべての section を
一度に読みます）で読み、会話で変更を尋ね、列挙できる選択肢にはネイティブの質問
ピッカーを使います。"leave it" と言うと、その section を飛ばします。受け付けた変更は
すべて、正確な `aidlc config <section> <explicit value flags> --yes` コマンド 1 つで反映
され、コマンドと出力が表示されます。この別名は値を作り出さず、引数のない
`aidlc config --yes` を実行することもありません。

これは終端となる設定作業です。変更が反映された後、またはあなたが断った後、conductor は
`next` の実行、前進、再開、workflow の stage の実行をせずに停止します。

---

### `/aidlc --doctor` — ヘルスチェック<a id="aidlc-doctor-health-check"></a>

この実装の前提条件、設定、stage グラフの整合性がすべてそろっているかを検証します。
問題なし、および警告のみのレポートは終了コード 0、失敗したチェックがあれば 1 です。
orchestrator がどちらでも提示できるように、いずれの場合も完全なレポートを stdout に
書きます。core の doctor チェックは、あなたのファイルを変更しません。ただし、毎回の
セッション開始と同じく、アクティブな space の memory の AI-DLC 自身のコピー
（`aidlc/.aidlc-engine/active-memory/`。Kiro IDE ではその steering コピーも）を最新にする
ので、最初の intent を作成する前に実行しても安全です。intent がある場合は、
`HEALTH_CHECKED` の audit 行も記録します。plugin のチェックは、インストール済みの
plugin コードを実行します。plugin の作者は慣例としてこれらのスクリプトを読み取り専用に
保つことを求められますが、ランタイムはそれを強制できません。

workflow に問題がある場合、`--doctor` は、runtime グラフの欠落、動いていない hook、
その他の「先に進まない」原因について、構造化された指摘を Project セクションに、
`warn [<id>] <summary>` 行と `fix:` 行の組で列挙します（例: `runtime-graph-missing`）。
ライブのレポートと `--export` は 1 つの分析を共有するので、指摘はどちらでも同じです。

**構文:**

```
/aidlc --doctor
```

**チェックする内容:**

| チェック | 検証内容 |
|-------|-------------------|
| Prerequisites | 自己完結型のバイナリ、またはコピーインストールでは PATH 上の `bun` |
| Installed runtime | バイナリチャネル使用時の、有効なマシンのバージョンとインストール済みの harness 配布物 |
| Project stamp | プロジェクトの配布物とバージョンを、プロジェクトに使われる engine（`.aidlc-version` が固定するリリース、なければ実行中のリリース）と比較 |
| Hook presence | `settings.json` が接続するすべてのフレームワーク hook が `.claude/hooks/` にあること。接続されているのに欠落している hook は明確に失敗する。AI-DLC のステータス行は、有効にした場合は自分の `.claude/settings.local.json` から確認する。進捗を表示するだけなので、誰も接続していない `aidlc-statusline.ts` を、無効な強制として報告することはない。期待する一覧を `settings.json` から取るため、そこに hook を追加すると自動的にチェックされる |
| Hooks enabled (Claude Code) | Claude Code の各設定層（エンタープライズの managed ファイルとアルファベット順の `managed-settings.d/` の断片 → `.claude/settings.local.json` → `.claude/settings.json` → `~/.claude/settings.json`。最も優先度の高い定義が勝つ）を解決した値が `disableAllHooks: true` でないこと。解決後が `true` だと存在するすべての hook が黙って飛ばされるため、明確に失敗し、その層を示す |
| Project structure | `.claude/settings.json` が存在する（ファイルの有無のみ。内容は検証しない） |
| Kiro hooks switched off | Kiro harness の場合: `.kiro/hooks/` の AI-DLC の hook ファイル（`aidlc-*.json`）のうち `"enabled": false` を持つもの。Kiro IDE が Agent Hooks で hook を off にしたときに書く（commit されたファイルが持つこともある）。guard hook（`aidlc-guard-tool-call`）、返答の記録 hook（`aidlc-record-human-turn`）、プロジェクトにまだ残る可能性のある古い guard ファイルは失敗とし、それぞれ何が保護されなくなったかを示す。それ以外の AI-DLC の hook が off の場合は 1 件の警告。対処は、Kiro IDE の Agent Hooks で hook を on に戻すか、Kiro CLI では hook のファイルの `"enabled": false` を `true` に変えて Kiro を終了し、そのフォルダで再び `kiro-cli --v3` を起動する |
| Kiro ignore sources | Markdown conductor（`.kiro/agents/aidlc-aidlc.md`。Kiro IDE と Kiro CLI v3 が使う）の Kiro harness の場合: git のグローバル除外ファイル（git repo 内）、`~/.kiro/settings/kiroignore`、プロジェクトの `.gitignore`、`.kiroignore` を、それぞれ独立に、engine が agent に `fs_read` で読ませるものに照らして評価する。コンパイル済みグラフで `harness.json` が選ぶすべての stage について、stage ファイルと、conductor がインラインで保持する persona と knowledge（Standard と Minimal depth では engine 自身の一覧。directive の `inline_context_paths` の 8 KiB 上限内）、さらに `stage-protocol.md` とその `stage-protocol-<name>.md` モジュール、各 skill の `SKILL.md` の隣のファイル。`stage-definition.md` のような contributor 専用の protocol ファイルは読み込まないので数えない。plugin はどう合成されたかにかかわらず数える。`SKILL.md` ファイル、conductor agent（`agents/aidlc-aidlc.md`）、`aidlc-common/conductor.md`、`tools/`、`sensors/`、`hooks/`、`scopes/`、`steering/` は、`fs_read` を通さず Kiro 自身か engine が読み込むので数えない。一部だけを隠すルールは、件数と影響するフレームワークのフォルダと共に報告する。`.kiro/` を隠すグローバルのソースのルールは、ソースと行を示して失敗とする。Kiro の `fs_read` guard（Kiro IDE と Kiro CLI v3）がすべての stage、agent、protocol の読み取りを拒否するため。workspace のソースの一致は警告にする。どの Kiro が動くかを doctor は判別できないため。Kiro IDE では `kiroAgent.agentIgnoreFiles` がファイルを指定する場合にだけ適用され（デフォルトは `.gitignore` を含む。`[]` は workspace のソースを無効化）、doctor はその IDE 設定を読めない。Kiro CLI v3 は `.kiroignore` を適用し（一致すればその読み取りは拒否される）、`.gitignore` は適用しない。警告はどちらかを示す。doctor が評価できないソース（例: `git` が PATH にない。git リポジトリではカスタムの `core.excludesFile` も隠れる。またはディスク上にあるリポジトリを git が拒否する）は、合格ではなく `not evaluated` として警告する。行はソースを `~/.config/git/ignore` や `.gitignore` のような固定名で示し、パス、ルール本文、git のエラー本文は示さない。別のファイルの `!.kiro/` は拒否を取り消さない |
| Workspace shell | `.claude/` と `aidlc/spaces/default/memory/` がある（同梱のシェル） |
| Active space method copy | `aidlc/.aidlc-engine/active-memory/`（すべての harness の include が読む、git で無視されるコピー）がアクティブな space の `memory/` ファイルを持つこと。チェックは毎回のセッション開始と同じく先に書き込むので、残る差分はそこに書けないファイル（warn） |
| VS Code agent request cap | Copilot のみ: `.vscode/settings.json` が `chat.agent.maxRequests` を 100 以上に設定している。未設定（VS Code のデフォルトは 50）、それより小さい、数値でない（引用符付きの数値を含む）、読めない場合は警告。VS Code が長い stage を止めて "Continue to iterate?" と尋ね、誰かが答えるまでチャットが待つため。対処は、ファイルに書く行を示す |
| Submodules | `.gitmodules` がある場合、宣言された submodule パスの数と未初期化の数を報告し、未初期化があれば `git submodule update --init --recursive` を示す（助言。失敗にはならない） |
| Env scope | `AWS_AIDLC_DEFAULT_SCOPE`（設定されている場合）が有効な scope を指す |
| Synced folder | プロジェクトが同期フォルダにある場合のみ: macOS の `~/Library/CloudStorage` 下の Google Drive、OneDrive、Dropbox、Box のフォルダ、iCloud Drive（`~/Library/Mobile Documents`）、Windows の OneDrive フォルダ、Dropbox 自身の `info.json` が示す Dropbox フォルダ。同期が AI-DLC の確認するファイルを変えうることを伝え、プロジェクトを同期フォルダの外に移すか、その同期を一時停止するよう伝える。レビューや承認の後に変わったドキュメント、計画、ソースに対する strict の拒否も同じことを伝える。それ以外では何も出さない（助言。失敗にはならない） |
| Hook heartbeats | `.aidlc-engine/hooks-health/` に hook 実行のタイムスタンプがある（自身のものがない記録では、記録ができる直前に書かれた、それを作成したターンの beat が最初の 5 分間数えられる）。heartbeat がないのは、workflow が進む前は助言にとどまる。作業が進んだ後は失敗となり、最新の heartbeat が最新の stage/gate イベントより 5 分を超えて古い場合は停止として失敗し、harness 自身の hook を動かす手順を示す（Claude Code では `.claude/settings.local.json` の `"disableAllHooks": false`、または組織のポリシー。`.claude/settings.json` がない、有効な JSON でない、AI-DLC の hook を 1 つも登録していない場合は、代わりにそのファイルの修復）。heartbeat は hook が書いた clone に残る一方、audit 記録は git で運ばれるので、進捗を示すのが他の clone の audit 記録だけの場合（pull したチームメイトの作業）は、代わりに警告 `This workflow was run in another clone (<machine>); this clone has no hook record for it yet` となり、この clone で直すものはない |
| Claude managed hook policy | Claude harness のみ。既存の managed-settings の解決器（`AIDLC_MANAGED_SETTINGS_PATH`、現在と旧来の Windows パス、macOS、Linux/WSL）とアルファベット順の `managed-settings.d/` の断片を使い、実効の `allowManagedHooksOnly` が `true` なら失敗 |
| Your replies are not being recorded | stage/gate イベントがあるのに audit に `HUMAN_TURN` がない場合、本人の返答が記録されていない（そのため次の承認は拒否される）と警告し、対処として harness 自身の hook の手順を示す |
| Hook drops | `.aidlc-engine/hooks-health/<hook>.drops` のテレメトリを提示する。各項目は、ツール呼び出しを壊さないために hook が飲み込んだ失敗の記録で、hook ごとの件数、最後のタイムスタンプ、最も多い理由、対処（確認してからファイルを削除）を示す。直近の失敗が 24 時間以内の hook は、`--verbose` なしで表示される警告（`Hook failures, the latest within the last day`）で、すべての失敗を数え、1 日後かファイルを削除すると消える。各理由は、最初のコロンまで（hook 自身の要約）だけを秘密情報を伏せて表示し、その後の詳細はファイルに残る。古い失敗と、plugin の compose hook の `[advisory]` 行は、合格する助言行。hook の通常の判断（あなたが先に答える必要があるので Stop hook がターンを終わらせる）は `<hook>.trace` に書かれ、数えない。失敗になるのは `[degraded]` の drop（中途半端に適用された plugin の compose）だけ |
| Workspace source boundary binds | workflow の state がある場合のみ: Plan Approval が計画を結び付けるのと同じ workspace ソースの走査を実行する。合格はフィンガープリントの先頭 12 桁の 16 進数を示す。失敗は理由コードとパス（例: `budget-entries at .`、`dangling-symlink at linked/src`、`excluded-path at node_modules/pkg`）を示し、有効な設定で計画の質問がどうなるかを伝え、修復の文を示す: 問題のパスを `.aidlc-source-paths.json` の除外リストに追加する、除外ディレクトリ内の実際のソースをそのパス一覧に宣言する、壊れたシンボリックリンクを削除する、のいずれかを行ってから `next` を実行する。Guard Policy が strict で plan approval が on の場合は、Plan Approval の判断が拒否されると伝え、最後の手段を追加する（自分の言葉の場合のみ）: チャットでアシスタントに、とにかく計画を構築するように依頼すると、プロジェクトのファイルを確認せずにあなたの承認として記録される。それ以外の場合は、計画の質問が通常どおり尋ねられ（plan approval が off なら計画は書かれたとおりに構築される）、プロジェクトのファイルを確認せずに構築が始まると伝える |
| Current step out of date | 続いている間のみ: アシスタントが作業の基にしていたステップが古くなった（チャットが圧縮された、またはステップの発行後に workflow の state が変わった）。いつ、なぜ、判明している場合はどの state の行が変わり、どの AI-DLC コマンドが書いたかを伝える。対処は `next` を単独のコマンドとして実行することで、現在のステップを改めて渡し、まだ一致する承認は保つ（警告。失敗にはならない） |
| State drift | アクティブな intent の `aidlc-state.md` が、audit の最後の `WORKFLOW_COMPLETED` と一致する |
| Pending approval | 現在の stage が通常の承認ゲートで 24 時間を超えて待っている場合、停滞ではなく人を待っていると示し、`/aidlc --status` を案内する（助言。失敗にはならない） |
| Background subagents | `aidlc/.aidlc-engine/sessions/subagent-inflight.json` の、セッション単位の新しいエントリと古いエントリを報告する。新しいエントリは助言。古い、または不正なエントリは失敗とし、自分のターミナルで実行する正確な削除手順を示す。ない場合は何も出さない |
| Set-aside Bolt attempts | 保存された試行の情報一覧: slug、スタンプ、経過日数、モード（保存された head には `snapshot`、`branch-tip`、`legacy`。レビュー済みのソース ref だけが残る場合は `evidence-only`）、復元した checkout の所有、型付きの restore/purge 操作と、任意の安全な表示コマンドまたは表示エラー（evidence-only のエントリは purge のみ）。これらは警告でも失敗でもない |
| Cycle detection | `stage-graph.json` に循環がない |
| Orphan stage files | グラフのすべての slug に、対応する `<phase>/<slug>.md` がディスク上にある |
| Uncompiled stage files | ディスク上の stage `.md` のうち、slug がコンパイル済みグラフにないものを提示する。plugin 所有のファイルは `plugin sync` を、その他の作成した stage は `aidlc-graph.ts compile` を示す（助言。失敗にはならない） |
| Plugin selection | 有効な plugin の一覧、plugin ごとの有効 stage 数、グラフ全体の `enabled:false` フラグの整合、中途半端な選択からの復旧ヒント |
| Plugin composition | オフラインでの、インストール済みと合成済みのバージョンやハッシュの状態。sync または修復の対処を含む |
| Composed plugin surface | 有効な plugin 所有の stage ファイルがコンパイル済み。有効な plugin のすべての contribution サイドカーが読めて有効で、記録されたすべての対象 stage が存在し、記録されたすべての構造の追加や文章の断片が、変更されずに残っている |
| Plugin checks | 有効な plugin についてのみ、任意の `tools/<plugin>-doctor.ts` スクリプトを実行する。エラーの指摘は doctor を失敗させ、助言の指摘は終了コードを変えずに表示してエクスポートする |
| Scope validation | 有効なすべての scope（plugin 選択後の `.claude/scopes/*.md` から）がきれいに走査できる（scope の切り詰めによる欠落の助言は想定内） |
| Composed scope durability | composer が作成したすべての scope が実際の計画に解決する。グリッド列のない scope ファイル（空の全 SKIP 計画に解決してしまう）、harness ツリーにまだ投影されていない永続の `aidlc/scopes/<name>.md` 記録、記録された `Scope` に解決できる定義がない実行可能な workflow は失敗。compile で原因を直せる場合は対処として `aidlc-graph.ts compile` を示す。**裏に記録がない**列の欠落は別に報告する。compile は、いずれかの stage が `scopes:` frontmatter で宣言する scope にしか列を出さないため。その行は、記録の復元、scope の stage タグ付けの完了、scope ファイルの削除を示す。記録の説明用 frontmatter と投影されたファイルは比較しない。グリッドは常に記録から来る。compile は手編集を上書きせず、既存の scope ファイルをそのままにする |
| Schema validation | すべての stage の YAML frontmatter が `validateStageFrontmatter` を通る |
| Graph references | すべての `consumes[].artifact` と `requires_stage[]` の対象が解決する |
| Duplicate producers | 消費されるすべての成果物の生産者が 1 つ。複数の生産者は stage の slug と共に報告し、グラフの読み込み順で最初のものに解決する（助言。失敗にはならない） |
| Keyword overlap | 複数の計画が持つヒントは、計画名を挙げて警告（計画の提案はそれぞれの下に列挙する） |
| Rule drift | 内容のある org ポリシーと重なる、有効な team/project の見出しを、矛盾の確認のために提示し、ライフサイクル上古くなった重なりは、別の stale-suppressed 行で報告する（助言。失敗にはならない） |
| Rules some stages can't see | `aidlc/spaces/default/memory/` の rule ファイル（`team.md` や `project.md` など）が AI-DLC の一部の stage に届かず、その stage の作業が従っていない場合に警告し、直すコマンドを示す（警告であり、問題としては数えない） |
| Paired sensor coverage | 対になる sensor を指定するすべての rule が、いずれかの stage が実際に起動する sensor に解決することを確認する（助言。失敗にはならない） |
| Workspace records | 共有する記録が 1 つの checkout だけに残らないように、`aidlc/` 下の未 commit の変更を報告する。`aidlc/.aidlc-engine/request-text/`、以前の Kiro CLI (V2) リリースが `aidlc/.aidlc-forwarding-latch` として書いた転送ラッチ、この clone 自身の audit ログの変更が、commit 済みの内容の後に確認と doctor 実行のたびに追加されるエントリだけで、あなたの判断が 1 つもない場合は除く（それだけの場合、行は合格してそう伝える）。git がリクエストファイルやラッチを追跡または表示する間、または無視ルールが対象にしない削除済みのものを保持する間は、commit コマンドを示さない。`git add aidlc/` が依頼内容を取り込んでしまうため。Setup git does not track の行がある間もコマンドを示さない。`git add aidlc/` だけではそのセットアップが漏れるため（助言。失敗にはならない） |
| Setup git does not track | インストール済みの各 harness について、git がインストール記録を保持も無視もせず、AI-DLC がそのために書いたファイルを列挙する間、1 行: その harness を最初にセットアップするときに `aidlc config` が一度伝える行で、同じツールを使うチームメイトが同じセットアップを得られるように commit するフォルダとファイルを示す。リクエストファイルや転送ラッチのせいで記録の行がコマンドを出せない間は何も出さない（助言。失敗にはならない） |
| Request folder | git が `aidlc/.aidlc-engine/request-text/` のファイルを見られる場合のみ: あなた自身の依頼を含むので、実行はせず手順を示す。フォルダがまだ無視されていなければプロジェクトフォルダの `.gitignore` に `aidlc/.aidlc-engine/request-text/` の行を追加し（後のルールが無視を解除していないかも確認する）、git が追跡している場合はプロジェクトフォルダで `git rm --cached -r -f -- aidlc/.aidlc-engine/request-text/`（ファイルは残る）を実行して、削除と `.gitignore` の変更（更新が未 commit のまま残している可能性がある）を commit して push し、チームメイトの clone からも外れるようにする。未 commit の削除があると行は残る（助言。失敗にはならない） |
| Forwarding latch | git が `aidlc/.aidlc-forwarding-latch`（以前の Kiro CLI (V2) リリースが残したファイル）を見られる場合のみ: あなたの依頼の言葉（hook がそれに対して指定した最初の呼び出し）を含み、`.gitignore` の部分がこれを列挙する前の `git add aidlc/` が取り込んだ（hook はもう書かない）。リクエストフォルダと同じ手順をこの 1 ファイルに適用する: まだ無視されていなければ無視の行 `aidlc/.aidlc-forwarding-latch`、git が追跡していれば `git rm --cached -f -- aidlc/.aidlc-forwarding-latch`（ファイルは残る）、次に commit して push（助言。失敗にはならない） |
| Declared workspace repos | `repos.json` がある場合、宣言された集合と、ランタイムの検出がディスク上で見る兄弟 repo を比較する（助言。失敗にはならない） |
| Workspace gitignore | `repos.json` がある場合、管理対象の `.gitignore` ブロックが宣言された repo の集合と一致することを確認する（助言。失敗にはならない） |

**出力例:**

```
AI-DLC doctor

Machine
  warn  Runtime hook PATH: bun is on this shell's PATH (/home/user/.bun/bin/bun) but not on the system-wide PATH
        fix: Nothing needs changing when you start Claude Code from a terminal: it hands that terminal's PATH to AI-DLC's hooks. If you start it from a desktop icon, the dock, or a service and AI-DLC's hooks do not run, add /home/user/.bun/bin to the PATH line in /etc/environment, ENV_PATH in /etc/login.defs, or a PATH= line in ~/.config/environment.d/*.conf, then restart Claude Code. Editing .bashrc or .zshrc does not change this check.
  warn  Update: update check unavailable while offline
        fix: run `bun .claude/tools/aidlc.ts update --check`
  ok    4 checks passed

Project (.claude, Claude Code)
  warn  Instruction file: block or file missing (.claude/CLAUDE.md)
        fix: run `bun .claude/tools/aidlc.ts config`
  ok    43 checks passed

Framework integrity
  ok    all 12 checks passed

0 problems, 3 warnings.
Warnings are advisory - if everything works, ignore them.
Add --verbose to see every check.
```

Machine、Project、グラフ、スキーマ、stage、scope、sensor のすべての行を展開するには
`--verbose` を使います。すべての警告と失敗には、続く `fix:` の対処が付きます。

---

### `/aidlc --doctor --export` — 診断レポートを書き出す<a id="aidlc-doctor-export-write-a-diagnostic-report"></a>

`--doctor` に `--export` を追加すると、小さな秘匿処理済みの診断レポートを書き出し、
プロジェクトディレクトリ全体を共有せずに、不調な workflow をデバッグできます。まず
**新たに** doctor を実行してから（レポートがキャッシュ済みの診断を反映することは
ありません）レポートを書きます。レポートの書き込みが doctor の終了コードを変えることは
ありません。

**構文:**

```
/aidlc --doctor --export
/aidlc --doctor --export --output <dir>
```

`--output <dir>` は出力先を上書きします。デフォルトはプロジェクト下の
`aidlc/diagnostics/` です。

**生成するもの:** AI-DLC 自身が書く、タイムスタンプ付きの `.tar.gz` です。そのため
システムの `tar` は不要で、エントリにユーザー名やグループ名は含まれません。アーカイブを
書けない場合はレポートのディレクトリを残し、共有前に自分で圧縮するよう指示します。
レポートの内容は次のとおりです。

| ファイル | 内容 |
|------|----------|
| `report.md` | 人が読める workflow のタイムラインと指摘 |
| `report.json` | 機械が読めるタイムライン、指摘、要約 |
| `manifest.json` | レポートのスキーマバージョン、AI-DLC のバージョン、harness、ハッシュ化した intent id、ファイルごとの SHA-256 チェックサム、適用した秘匿処理、切り詰めの通知、除外一覧 |
| `evidence/normalized.json` | 許可リストに載った正規化済みのフィールドのみ。生のファイルは含まない |

**診断する内容:** レポートは audit trail から workflow の**タイムライン**（stage の
所要時間、gate、改訂、空白、長時間、未完了、スキップのフラグ。スキップした stage は
スキップ時刻を Completed として表示）を再構成し、次に、よくある「先に進まない」原因
（state と audit のずれ、runtime グラフの欠落、動いていない、または止まった hook の
heartbeat）に対して、**決定的な**条件→対処のルールを実行します（LLM は使いません）。
承認ゲートで待っている stage は、タイムラインの Gate 列に表示され、警告にはなりません。
指摘は、ライブの `--doctor` が使うのと同じ実行と、同じ共有の `DoctorFinding` モデルから
来ます。レポートのテキストは Safety の項のとおり秘匿処理され、古いプロジェクト固定
登録のフォルダ名は含みません。復旧のための迂回を指定する対処（たとえば
`AIDLC_DISABLE_*` 環境変数や「workspace をアーカイブする」指示）は、常に自動化しては
安全でないとフラグ付けします。

`DOCUMENT_INDEXED`/`DOCUMENT_UPDATED`/`DOCUMENT_REMOVED` は space レベルの audit
シャードにあります。`--doctor --export` はそのシャードを明示的に読み、アクティブな
intent のシャードと結合するので、workflow の開始後もドキュメントの履歴がレポートに
含まれます。一方、workflow の権限を読む側は intent の範囲にとどまります。`list` と
`show` は引き続き DocumentKB のカタログを直接読みます。

**安全性。** レポートには、workspace のソース、生の state/audit/runtime-graph ファイル、
成果物、contribution、質問、memory の本文、環境変数、コマンド出力は含まれません。
出力するすべての文字列は秘匿処理されます。ホームディレクトリは `~`、プロジェクト
ルートは `<project>` になり、intent id と Unit 名はハッシュ化され、秘密情報らしい値は
消されます。プロジェクト固定レジストリの行は、古い登録の件数だけを示し、他の
プロジェクトのフォルダは示しません。実際のパスがプロジェクトルートの外に出る入力は
拒否します（シンボリックリンクの末端や親を、ツリーの外へたどりません）。ファイルごとと
合計のサイズには上限があり（切り詰めは manifest に記録）、プラットフォームが対応する
場合、ファイルは所有者のみの権限で作成します。

**出力例:**

```
Diagnostic report created:
  aidlc/diagnostics/aidlc-diagnostic-report-20260714-153000-3f9a1c22.tar.gz

Findings:
  WARNING runtime-graph-missing

No source files or artifact bodies were included.
```

---

### `/aidlc --stage <slug|#>` — stage にジャンプ

slug または番号で、特定の stage に直接ジャンプします。

**構文:**

```
/aidlc --stage code-generation
/aidlc --stage 3.5
/aidlc --stage requirements-analysis
/aidlc --stage 2.3
```

**挙動:** workflow がアクティブな場合、対象の stage にジャンプします（間の stage は警告付きでスキップします）。ジャンプと一緒に入力した `--scope`、`--depth`、`--test-strategy`、`--guard-policy` は先に適用され、変更後の作業でジャンプします（`--review` と `--sensors` などの儀式のスイッチは、先に単独で設定してください）。workflow がない場合は、`--scope` と組み合わせて、そこから開始できます。

```
/aidlc --stage code-generation --scope bugfix
```

計画がスキップする stage は行き止まりではありません。現在の stage より後にある場合、ジャンプはまず計画に戻してから（理由にジャンプを記録した `recompose --add`）ジャンプし、1 行でそのことと戻り方を伝えます。workflow がまだない場合は、他のジャンプ先と同じように stage が実行され、scope の計画に含まれないことを 1 行で伝えます。現在の stage より前にある場合、または現在の stage である場合は、戻ると以降のすべての stage が再実行されるため、ジャンプは拒否され、計画や進捗に触れずに今すぐ実行する方法 `/aidlc --stage <slug> --single` が示されます。

---

### `/aidlc --stage <slug> --single` — 1 つの stage を単独で実行

`--single` を追加すると、メインの workflow を動かさずに、1 つの stage を単独で実行
します。stage は実行され、作業がその stage のドキュメントを保管する場所に書き出して、
停止します。workflow の `Current Stage` が進むことはありません（慣例ではなく engine が
強制します）。ライフサイクル全体を約束せずに、手法の一部（要件分析や
reverse-engineering スキャン）を適用するときに使います。
作業にすでにその stage のファイルがある場合（承認した stage や Unit のステップ）、
実行は先にそれらのコピーを作業の記録の `archive/<time>-<stage>/` に保管し、1 行で
フォルダと共に伝えます。作業は実行が書いた内容から先へ進み、コピーが戻る手段です。
実行ごとに独自のコピーを保管します。
scope がスキップする stage も実行できます。計画に含まれないことを 1 行で伝え、計画は
そのままです。
単独の実行も、stage に設定された agent と reviewer を使いますが、workflow の学習は
行わず、workflow の承認も求めません。合成した完了を audit ログに記録して、コマンドは
停止します。
一緒に入力した `--depth` や `--test-strategy` はその実行だけに適用され、workflow の
設定はそのままです。`--review`、`--guard-policy`、`--guard.<check>` のスイッチ、儀式の
スイッチ（`--sensors` など）は `--single` では拒否されるので、それらなしで stage を
実行してください。

```
/aidlc --stage requirements-analysis --single
/aidlc --stage reverse-engineering --single
```

実行可能なすべての stage には、入力できる 1 単語の runner `/aidlc-<slug>` も同梱され、
`/aidlc --stage <slug> --single` をまとめたものです。runner のファミリー全体（scope
runner、stage runner、`/aidlc-init`、セッションビュー）は
[Skills and Runner Commands](17-skills.md) に記載されています。

---

### `/aidlc --phase <name|#>` — phase にジャンプ

特定の phase の最初の stage にジャンプします。

**構文:**

```
/aidlc --phase construction
/aidlc --phase 3
/aidlc --phase ideation
/aidlc --phase 1
```

**挙動:** `--stage` と同じですが、指定した phase の最初の stage が対象です。`--scope` と組み合わせられます。

---

### `/aidlc --scope <name>` — scope を変更

実行中の workflow のアクティブな scope を変更します。

**構文:**

```
/aidlc --scope bugfix
/aidlc --scope enterprise
```

**挙動:** `aidlc-state.md` の scope 設定を更新し、実行する stage とスキップする stage を再計算して、`SCOPE_CHANGED` の audit イベントを記録します。`--depth`、`--test-strategy`、`--review`、`--guard-policy`、`--sensors`、`--learnings`、`--summary-confirmation`、`--guard.<fence>` のスイッチと組み合わせられます。あなたが自分の言葉で依頼した設定を agent が追加する場合は、依頼したメッセージを指定する `--message <id>` も追加し、設定は `config set` の場合と同じく `set by you` と読まれます。scope 由来の Guard Policy は、より厳しい新しいデフォルトには自動的に従います。より緩いデフォルトに従うのは、agent が scope 変更を依頼したメッセージを指定した場合（`--message <id>`）です。そうでなければ、実行中の workflow はポリシーを保ち、出力が 1 行でそう伝えます。儀式の値は新しい scope のデフォルトに従い、人による明示的な上書きと、古い形式で欠けている行は保持されます。memory の strict は引き続き実効ポリシーを制御します。明示的なフラグは人由来であることを保ち、`config-change` と同じ引き下げの規則に従います。現在の scope を選んだ場合も、指定した設定は同じ設定適用の仕組みで適用され、余分な scope 変更イベントは出ません。無効または未知のフラグ、あるいは許可されていない `--guard-policy relaxed` や `--guard-policy off` は、CLI の更新全体を拒否します。stage のチェックボックスは、承認待ち（`[?]`）や改訂（`[R]`）を含めてそのまま引き継がれます。ただし、新しい scope が承認待ちの stage をスキップする場合や、開始前の現在の stage をスキップする場合は例外で、その stage は変更と共にスキップされます（`[S]`。それぞれ `STAGE_SKIPPED` 行 1 つと出力 1 行で、単独で実行する `/aidlc --stage <slug> --single` を示します）。実行中の作業で、何もあなたを待っていない（stage が単に実行中だった）場合、agent は同じターンで続行し、新しい scope がその stage を実行しなくなった場合は、次に実行する stage に進みます。承認、質問、Unit のチェックポイントや要約があなたを待っている場合はターンが終わり、その stage が新しい計画に残り、作業が Unit ごとに進んでいなければ、agent は作業がどこから再開するかを伝えます。同じメッセージが、新しい計画がまだ実行する stage で、あなたを待つ承認にも回答していて、作業が一時停止も Unit ごとの進行もしていない場合（"approve, and switch back to the poc plan"）、agent は切り替えの直後にその回答を記録し、作業は新しい計画から進みます。Practices Discovery の gate では、変更依頼は同じように記録されますが、承認は、承認したプラクティスの保存を待つため、次のメッセージを待ちます。完了した作業（`Status: Completed`）では、最後の stage より後の stage を実行する新しい scope が、同じ書き込みでその stage から作業を再開します（`Status: Running`、stage は `[-]`、`STAGE_STARTED` 行 1 つ、`intents.json` の行は `in-flight` に戻る）。agent は同じターンでそこに進み、切り替えの行と、新しい scope が変えた設定を、stage の最初の行と共に伝えます。以前に承認したものは承認済みのままで、`doctor` は再開した実行を、以前の完了からのずれではなく実行として読みます。最後の stage より後に何も追加しない新しい scope は、作業を完了のままにします。切り替えと一緒にスキップする stage（完了した poc の作業での `/aidlc --scope feature --skip ci-pipeline`）は、再開で stage を選ぶ前に計画から外れるので、作業はスキップしていない最初の stage で再開し、agent は何をスキップしたかと単独で実行する方法（`/aidlc --stage <slug> --single`）を伝えます。切り替えが追加するすべての stage をスキップした場合、作業はそのスキップを計画に持ったまま完了のままです。単独または team の Unit Ownership で、進行中の Unit 作業を理由に変更が拒否されることはありません。Units Generation がすでに作った Unit は、新しい scope が Units Generation をスキップしても Unit ごとに続行し、新しい scope が外す stage の Unit の承認や作業は 1 行で示されます（例: "The beta Unit's NFR Requirements approval is no longer part of the plan."）。逆に、Units Generation を実行する新しい scope を、作業がそれを実行せずに通過した後で選んでも、Unit は作られません。Construction の stage は作業全体で 1 回実行され、開いた gate はその作業と共に開いたままで、Units Generation に戻る（`/aidlc --stage units-generation`）と作業が Unit に分割されます。

返信の 1 行目は、新しい計画で作業が実行する stage（完了したものと現在の stage 以降。新しい計画が現在の stage より前に追加する stage は、戻った場合にだけ実行されます）、完了数、承認ゲートを示し、切り替えを戻すと実行すべき残りの stage が同じになる場合は戻り方（`/aidlc --scope <old scope>`）を伝えます。作業に合わせて組み立てた計画の後は、同じにはなりません。次に、変更がスキップした stage ごとに 1 行、外れた Unit 作業を示す 1 行、値が変わった設定ごとに 1 行が続きます。新しい scope がそのまま残すデフォルトは列挙せず、scope と一緒に入力した設定は、変わったかどうかにかかわらず常に報告します。

作業中の stage の要約を確認するのと同じ返信で、その stage を含まない計画への切り替えを入力した場合（"1. also can you switch this to the express plan?"）、agent はまず、確認した内容からその stage のドキュメントだけを書き、stage の他のことはしません。その後、切り替えは新しい計画に含まれないと伝えて上記のようにその stage をスキップし、後続の stage はそのドキュメントを読みます。確認の前、またはドキュメントが書かれた後の切り替えは、上記のとおりです。

自律的な Construction（`Construction Autonomy Mode: autonomous`。本人が "Continue automatically" を選択）では、本人が依頼した scope の変更は他と同じように通り、残りの作業は自動的に実行を続けます。本人の依頼の記録がない変更や、`AIDLC_UNATTENDED=1` で実行した変更は拒否され（新しい計画を承認する人がいないため）、拒否は `bun .claude/tools/aidlc-bolt.ts set-autonomy --mode gated` を示します。これは Bolt ごとに承認で停止する方式に切り替え、変更を通せるようにします。`recompose`（`/aidlc --skip` や `--add`、または承認した compose の提案）も同じ規則に従います。

まだ workflow がない新しいプロジェクトでは、`--scope <name>` は代わりに workflow を開始し、`/aidlc <name>` とまったく同じように動きます。作りたいものと一緒に指定すると、指定した scope で workspace が初期化され、最初の stage から workflow が始まります。単独で指定すると、まず何のための作業かを尋ねます。

---

### `/aidlc --depth <level>` — depth を上書き

現在または新しい workflow の depth レベルを上書きします。

**構文:**

```
/aidlc --depth minimal
/aidlc --depth standard
/aidlc --depth comprehensive
```

**挙動:** workflow がアクティブな場合、`aidlc-state.md` の Depth フィールドを更新して、`DEPTH_CHANGED` の audit イベントを記録します。`--scope` と組み合わせると、新しい scope のデフォルトの depth を上書きします。`--stage` や `--phase` と組み合わせると、ジャンプ先の実行コンテキストの depth を設定します。作業がまだない状態のチャットで入力すると、そのチャットが次に始める作業のために保持され、agent は 1 行でそう伝えます。

**有効な値:** `minimal`、`standard`、`comprehensive`（大文字小文字を区別しない）。

**例:**

```
/aidlc --depth minimal                            Change depth of active workflow
/aidlc --scope bugfix --depth comprehensive        Bugfix with comprehensive analysis
/aidlc --stage code-generation --depth minimal     Jump with minimal depth
```

---

### `/aidlc --test-strategy <level>` — test strategy を上書き

depth とは独立に、テスト量の戦略を上書きします。

**構文:**

```
/aidlc --test-strategy minimal
/aidlc --test-strategy standard
/aidlc --test-strategy comprehensive
```

**挙動:** 指定がなければ、scope が独自の上書きを宣言していない限り、現在の depth レベルがデフォルトです。独立に設定すると、Standard の depth（完全な成果物）と Minimal のテスト（Nyquist モデル）のような組み合わせができます。`aidlc-state.md` の `Test Strategy` フィールドを更新して、`TEST_STRATEGY_CHANGED` の audit イベントを記録します。

**有効な値:** `minimal`、`standard`、`comprehensive`（大文字小文字を区別しない）。

**test strategy のモデル:**
- **Minimal (Nyquist):** 要件ごとに 1 テスト、正常系が最低ライン、unit テストのみ（合計約 5-15）
- **Standard:** コンポーネントごとに 5-8 テスト、unit と integration
- **Comprehensive:** コンポーネントごとに 10-15 テスト、すべてのテスト種別

各レベル、デフォルトの挙動、よくある組み合わせの詳細は [Scopes, Depth, and Test Strategy](05-scopes-and-depth.md#the-3-test-strategy-levels) を参照してください。

**例:**

```
/aidlc --test-strategy minimal                         Minimal testing for active workflow
/aidlc --depth standard --test-strategy minimal        Full artifacts, minimal tests
/aidlc --scope bugfix --test-strategy comprehensive    Bugfix with thorough testing
```

---

### `/aidlc --project-type <type>` - 新規プロジェクトか既存コードか

workspace のスキャンに任せず、この作業が何かを指定します。

**構文:**

```
/aidlc --project-type brownfield "add the hover tooltip"   Start on existing code
/aidlc --project-type greenfield "scaffold the new service"   Start as a new project
/aidlc --project-type brownfield                            Mid-workflow: this is existing code
```

いつでも平易な言葉で伝えることもできます（"this is existing code, the frontend is in ui-repo"）。agent が同じコマンドを実行します。

**挙動:** 開始時は、指定した種類がスキャンの判定を置き換えます。言語、フレームワーク、ビルドシステムは引き続きスキャンが埋めます。workflow の途中では `aidlc engine workspace reclassify --project-type <type>` を実行し、フォルダを再スキャンして `Project Type` を設定し、`Project Type Source: you` を記録し、`## Workspace State` を更新します。既存コードの場合は、作業開始後にフォルダに追加された repo も記録し（何も記録されておらず Construction が始まっていない場合）、新規プロジェクトのスキャンが除外した、または空のフォルダ向けに組み立てた計画が除外した Reverse Engineering を戻します（`infra` のように Reverse Engineering を実行しない scope は、除外したままです）。workflow がすでに Reverse Engineering を過ぎている場合は、次に実行してから元の stage に戻ります。完了した stage は完了のままで、返信はコードが分かる前に完了したものを挙げるので、やり直せます。新規プロジェクトの場合、未完了の Reverse Engineering はスキップされます。承認ゲートで待っているものも含み、その質問はスキップとして閉じ、書かれたドキュメントは残ります。Construction が始まった後は計画はそのままで、返信は Reverse Engineering を単独で実行する方法を伝えます（今すぐコードをスキャンするようにも依頼した場合は、agent が実行します）。種類が変わった場合、返信の最後に取り消し方を示します。`WORKSPACE_RECLASSIFIED` を記録します。

スキャンが作業を新規プロジェクトとして設定し、Construction の前にフォルダにコードが増えた場合、`next` はそれが既存コードかを一度尋ねます。どちらの回答でも種類はあなたの指定として記録されるので、再び尋ねられません。指定した種類はその作業だけに有効で、次の作業はフォルダを再スキャンします。

**有効な値:** `greenfield`、`brownfield`（大文字小文字を区別しない）。

---

### `/aidlc --review <class>` - この実行の stage レビューを設定

実行ごとのレビューの上書き、つまりアクティブな workflow で §12a の stage レビューを
どの程度の重さで実行するかの上限を設定し、scope の `review_cap` を置き換えます。

**構文:**

```
/aidlc --review adversarial
/aidlc --review advisory
/aidlc --review none
```

**挙動:** reviewer を持つ各 stage は、frontmatter でレビューのクラスを宣言します。
`adversarial`（reviewer が成果物に反論し、lead が最大
`reviewer_max_iterations` 回のパスで指摘を直す）または `advisory`（通常フローの
レビューを 1 回。承認ゲートは engine が所有する指摘一覧から指摘を表示し、あなたが
トリアージする）です。stage ごとの実効クラスは、stage の宣言を 1 つの上限で引き下げた
ものです。上限は、設定されていればこの上書き、なければ scope の `review_cap`
（bugfix、poc、classic、workshop は `advisory` まで、express は `none` まで）です。
したがって `--review advisory` は、残りのすべての adversarial のループを、通常フローの
判断支援パス 1 回にします。`--review none` は gate 付き stage の reviewer の派遣を
省きます。`--review adversarial` は、上限のある scope でも、各 stage 自身のクラスで
実行します。scope 自身のレベルを設定した場合（たとえば bugfix で
`--review advisory`、feature で `--review adversarial`）は、代わりに上書きが解除され、
scope の上限が再び適用されて、以後の scope 変更にも従います。上書きが、stage の宣言を
超えてクラスを上げたり、stage が宣言しない reviewer を追加したりすることはありません。
上書きがない場合、classic は gate 付きのフローで、reviewer を持つ stage ごとに advisory
パスを 1 回実行し、指摘を承認ゲートで示します。swarm が構築する Unit のレビューは
例外で、classic の下でも stage 自身のクラスを保ちます。scope の上限も儀式のスイッチも、
これらのレビューを無効にしません。`aidlc-state.md` の `Review Override` フィールドを
更新して、`REVIEW_CLASS_CHANGED` の audit イベントを記録します。workflow の作成時や
`--scope` と一緒に指定できます。現在と同じ scope の場合は、レビューの上書きを捨てずに
config の変更として適用します。どちらのクラスでも、後の出力の書き込みが終端レシートを
無効にした場合は、次の序数で回復の要求を 1 回だけ許可します。

**有効な値:** `adversarial`、`advisory`、`none`（大文字小文字を区別しない）。

**例:**

```
/aidlc --review advisory              Single normal-flow pass, findings at the gate
/aidlc --review none                  No gated stage reviews this run
/aidlc --review adversarial           Each stage's own review class, above any scope cap
/aidlc --review advisory              On bugfix: back to bugfix's normal reviews
```

---

### Workflow の設定 — 1 つのアトミックな setter<a id="workflow-configuration-one-atomic-setter"></a>

12 個の intent 設定すべて（`guard.plan-approval` は `plan-approval` の別名なので、キーは 13 個）が、1 つの CLI setter `config-change` を共有します。
異なる設定のフラグは、1 つのアトミックな CLI コマンドにまとめられます。関連する設定を
連続する setter に分けないでください。
入力された引き下げのコマンドについては、agent がこの setter を、そのスイッチと関連する
intent 設定を含めた 1 トランザクションで実行します。hook はメッセージを記録するだけです。
これはアクティブな intent の設定であり、`aidlc config flags` によるネイティブの
プロジェクト設定とは別です。

| config キー / スラッシュフラグ | 値 | state フィールド |
|-------------------------|--------|-------------|
| `depth` / `--depth` | `minimal`, `standard`, `comprehensive` | Depth |
| `test-strategy` / `--test-strategy` | `minimal`, `standard`, `comprehensive` | Test Strategy |
| `review` / `--review` | `adversarial`, `advisory`, `none` | Review Override |
| `guard-policy` / `--guard-policy` | `strict`, `relaxed`, `off` | Guard Policy |
| `sensors` / `--sensors` | `on`, `off` | Sensors |
| `learnings` / `--learnings` | `on`, `off` | Learnings |
| `summary-confirmation` / `--summary-confirmation` | `on`, `off` | Summary Confirmation |
| `plan-approval` / `--plan-approval` | `on`, `off` | Plan Approval |
| `collaborators` / `--collaborators` | `on`, `off` | Collaborators |
| `guard.plan-approval` / `--guard.plan-approval` | `on`, `off` | Plan Approval（`plan-approval` の別名） |
| `guard.review-freeze` / `--guard.review-freeze` | `on`, `off` | Guards Off / Guards On |
| `guard.state-transition` / `--guard.state-transition` | `on`, `off` | Guards Off / Guards On |
| `guard.reviewer-scope` / `--guard.reviewer-scope` | `on`, `off` | Guards Off / Guards On |

廃止されたキー `change-control` と廃止されたフラグ `--change-control` は、1 リリースの
間は引き続き `guard-policy` に解決し、非推奨の行を 1 つ表示します。`config-change` と
`scope-change` の utility 経路では、1 つのコマンドに両方の綴りを指定し、値が異なれば
拒否し、一致すれば受け付けます。`orchestrate next` では、両方の値が有効な場合、2 つの
フラグのうち後のものが勝ちます。`validate-grid` では、順序にかかわらず
`--guard-policy` が `--change-control` より優先され、選ばれたフラグの最初の出現を使います。
どちらのフラグも scope オブジェクトを上書きします。scope オブジェクトでは、文字列の
`guardPolicy` が文字列の `changeControl` より優先されます。

以下の各行は設定を組み合わせた例です。agent が実行する setter は、引き下げを含め、
列挙した intent 設定をまとめて適用します。

```
/aidlc --depth minimal --review none --guard-policy relaxed --sensors off
/aidlc config set depth standard --test-strategy minimal --review advisory --guard-policy strict --sensors on --learnings on --summary-confirmation off
/aidlc --scope bugfix --guard-policy relaxed --sensors off --learnings on
```

ネイティブの dispatcher 形式は、`aidlc engine config set <key> <value>` に他の設定フラグを
続けたものです。ターミナルで入力する場合は、`aidlc config set <key> <value>`、
`aidlc config get <key>`、`aidlc config list` で、`engine` なしで同じ動詞に届きます。
すべてのキーは同じ utility コマンドに回されます。最初の設定は `--<key> <value>` になり、
残りのフラグは転送されます。あなたが自分の言葉で依頼したことのために agent が実行する
場合は、依頼したあなたのメッセージの id である `--message <id>` を追加します。engine は、
そのメッセージがあなたのもので、このチャットから来て、その後の判断で使い切られて
いないことを確認します（同じメッセージが与えた 1 つの承認や回答は、そのまま有効にします）。
すると設定は `set by you` と読まれ、off にした設定は、audit 行の `Person Reply` に
あなたのメッセージ全体を保持します。確認が通らないメッセージは拒否され、拒否は理由を
伝えます。ただし、その設定をあなた自身が入力した場合（チャットの自分の行、または自分の
ターミナル）は、`--message` なしの場合と同じように設定が進みます。`--message` がなければ、
設定が `set by you` と読まれるのは、自分の行で入力したか、自分のターミナルでコマンドを
実行した場合だけで、それ以外は `set by a command` です（どちらでも適用されます）。ただし、
引き下げ（チェックを off、plan approval や summary confirmation を off、Guard Policy を
`relaxed` や `off`）は拒否されます。`--person-words '<words>'` と
`--person-words-file <file>` は引き続き受け付けますが、何も証明しません。engine はその
言葉を agent 自身のテキスト（`Conductor Summary`）として保持し、設定は
`set by a command` と読まれます。

```bash
aidlc engine config set guard-policy relaxed --sensors off --intent login-fix --space platform
bun .claude/tools/aidlc-utility.ts config-change --depth minimal --review none --guard-policy relaxed --sensors off --intent login-fix --space platform --project-dir /work/shop
```

`config-change` が受け付けるのは、13 個の設定フラグ（と廃止された `--change-control` の
綴り）、`--message`、`--person-words` または `--person-words-file`（引き続き受け付けるが、
何も証明せず、agent 自身のテキストとして保持）、そして選択子の `--intent`、`--space`、
`--project-dir` だけです。少なくとも 1 つの設定が必要です。選択子は、state ファイル、
memory のポリシー、audit シャードを同じ対象に固定します。intent/space の選択子を省略
すると、アクティブな workflow の選択を使います。アクティブな intent や space は
切り替えません。scope も変更する場合は、`config-change --scope` ではなく
`scope-change`（`/aidlc --scope` の経路）を使ってください。

入力する引き下げのスイッチでは、
`/aidlc config set guard-policy relaxed --intent <name> --space <name>` と
`/aidlc --guard-policy relaxed --intent <name> --space <name> ...` の両方が、agent の
setter が適用する作業を指定します。フラグ形式の末尾の `...` は、任意のタスク説明を
表します。選択子を省略すると、セッションの workflow の選択を使います。存在しない
intent を指定すると拒否します。作業が何も選択されていない場合、setter は、チャットが
次に引き継ぐか開始する作業のために設定を保持します。既存の作業を選ぶと（選択の質問、
`/aidlc intent <name>`、または唯一の作業に着地する space の切り替え）、そこに適用し、
作業を示す行の後に一度そう伝えます。setter は、認識したすべての関連 intent 設定を、
変更前に検証します。不正な形式のコマンド、未知のフラグ、値の欠落、無効な関連値は
何も変えません。CLI の経路は通常の検証エラーを報告します。

CLI は state を変更する前に、すべてのフラグと値を検証します。無効な値と未知のフラグは
更新全体を拒否し、未知のフラグはエラーに名前が出ます。明示した
`--guard-policy relaxed` や `--guard-policy off` が memory 層の `Mode: strict` によって
拒否された場合、関連する設定や scope の変更は何も適用されません。エラーは編集すべき
memory ファイルを示します。明示的な strict と無関係な設定は引き続き許可されます。
1 つのロックが、対象の state の読み込み、すべての設定の適用、audit のバッチの追記、
state の 1 回の書き込みを覆います。audit が失敗した場合、state は変わりません。変更と
出力は表のキー順に従います。`Last
Updated` は、保存された state が変わる場合にだけ変わります。すでに保存された選択の
繰り返しは何もしませんが、scope 由来の値を明示的な上書きに変えると、値が同じでも
その由来を記録します。

`config get` は表のすべてのキーを受け付け、`config list` は 13 個すべてをその順で
返します。Guard Policy、fence、儀式の読み取りには、status と同じく実効値と由来が
含まれます。

```
/aidlc config get guard-policy
/aidlc config get plan-approval
/aidlc config get summary-confirmation
/aidlc config list
/aidlc config list --json
```

追加の読み取り専用の `guard.human-presence` の照会は、`on (default)` または
`off (env AIDLC_SKIP_HUMAN_PRESENCE_GUARD)` を返します。これは作業ごとの設定ではなく、
`config list` には含まれません。

ネイティブの読み取りの同等コマンドは `aidlc engine config get <key>` と
`aidlc engine config list` です。`aidlc engine config --help` はすべての config の
動詞を一覧表示します。以降の節では、この同じ setter が管理する Guard Policy、
fence、儀式のポリシーを説明します。

#### `/aidlc --guard-policy <value>` - この作業の Guard Policy

intent の Guard Policy 値を設定します。これは、目の前の作業に対して framework のガードがどこまで脇に退くかを表します。決まることは 2 つです。人がすでに承認または確認したものが、後から下で変わっていたと分かった場合に何が起こるか（code plan の承認後にソースファイルが動いた、レビュー済みの文書がレビュー後に編集された、現在のサマリー確認がないまま出力が保存された）と、実行中の workflow のどのステップも求めていない操作に対して、5 つの fence のうちどれが持ちこたえるかです。

**構文:**

```
/aidlc --guard-policy strict
/aidlc --guard-policy relaxed
/aidlc --guard-policy off
```

**動作:** 入力が変わった場合、`strict` は承認を再び開きます。実行は何が変わったかを示す平易な一文を出して停止し、改めて承認を求めます。`relaxed` と `off` は変更を `CHANGE_ACCEPTED` の audit 行として 1 回記録し、1 行で知らせて続行します。code plan の承認後にコードが動いた場合は例外です。ビルドはその 1 行と audit 行を残して続行し、`strict` で改めて確認するのは plan かそのテスト手順が編集されたときだけです。`strict` で複数の Unit を並列にビルドしている場合だけは、あなた自身の変更（編集、commit、`git pull`）についても改めて確認し、その変更を元に戻すか `relaxed` を設定するまで次の Unit の取り込みを止めます（[Guard Policy](13-customization.md#guard-policy) を参照）。fence については、`strict` は 5 つすべてを立てたままにし、`relaxed` は `plan-approval`（plan の再承認。編集された plan について再度尋ねない）と `review-freeze` を下げ、`off` はその 2 つに加えて `state-transition` と `reviewer-scope` を下げます。`human-presence` が policy の語によって下がることはありません。

チャットから `guard-policy relaxed` や `guard-policy off` を設定するのは、人の側の操作です。人が `/aidlc --guard-policy relaxed`（その値なら `off`）と入力すると、conductor の最初の `next` が setter を指定し、conductor は同じターン内でそれを実行します。setter は state の行と audit 行を書き込み、チャットで依頼されたとおり何が変わったかを伝えます。hook はメッセージを記録するだけです。平易な言葉で依頼された場合、conductor は依頼された値で `config-change --guard-policy <strict|relaxed|off>` を実行します。これは、直近の判断以降に人からの返答が記録されていれば値を下げます。conductor はその出力をそのまま表示して停止します。harness が、この Kiro IDE ビルドは prompt のテキストを渡さないと伝えている場合は、そのビルドでは進行中の作業の値を下げられないと伝えます（adapter も値を下げる setter を拒否します）。Kiro IDE を更新するか、デフォルトの低い scope から新しい作業を開始してください。config 形式でもフラグ先行形式でも、`--intent <name>` と `--space <name>` で対象の作業を選びます。省略した場合は hook payload の session の workflow 選択を使います。存在しない intent 名を指定すると拒否されます。作業がまだ存在しないうちに入力された Guard Policy の `relaxed` や `off` への切り替えは、このチャットが次に開始する作業のために保持されます: `Guard Policy relaxed for the piece of work you start now (set by you).` 引き継げる別の作業がある場合は、チャットが次に引き継ぐか開始する作業に適用されます（`... for the work you pick up or start next (set by you).`）。後から `strict` を指定すると、それより前に off と入力したチェックは取り消されます。リクエストと一緒に入力した場合は、そのリクエストに紐づきます（`Guard Policy relaxed for the work you are asking for (set by you).`）。新しい作業は作成時にそれを取り込み、開いている作業を継続する場合はそこに適用します。メッセージだけで開いている作業が変わることはありません。`off` の形式では `relaxed` の代わりに `off` と表示されます。fence の切り替え（`guard.<fence> off`）も同じように動作し、作業が存在する前なら `The review freeze check is off for the piece of work you start now (set by you).`、リクエストと一緒に入力した場合は `The review freeze check is off for the work you are asking for (set by you).` となります。唯一の例外は、code plan の質問が開いていて、人が plan のファイルを編集していない場合です。その場合、言葉を添えて入力した設定は現在の作業向けであり、添えた言葉はその質問への返答になります（`/aidlc --guard-policy off approve the plan`）。引用符で囲まれていない `--` の後の言葉は、引き続き新しい作業の説明として扱われます。hook は Windows でも動作するため、入力による切り替えは、prompt を転送する harness すべてで、setter 側の session 検索なしに機能します。無関係な返答は何も開きません。`AIDLC_UNATTENDED=1` は prompt 時点の適用を抑止し、CLI で値を下げることを拒否します。scope のデフォルトは確認なしで適用されます。すでに off の fence や、`set by you` が付いた同一の policy の語は、CLI の更新が no-op になるためキーを必要としません。memory-strict と unattended の確認を通過した後、CLI の setter が人の prompt なしで値を下げるのは 2 つの場合だけです。あなた自身の端末で自分で入力した場合（入出力の両端が端末で、コマンドにチャットの識別情報がなく、agent のために端末を開くホストの印もない）は、あなた自身の行為とみなされます。もう 1 つは、`fenceKeyBypassed` が fixture または harness 起動時の presence bypass を認識した場合です。インラインの環境変数代入は該当しません。session-start hook は、`AIDLC_SKIP_HUMAN_PRESENCE_GUARD=1` を設定して起動された有人の harness について、`presence-bypass-<session>` というスタンプを Plan Approval の runtime ディレクトリに保持します。モデルのツールは hook を呼び出すことも、`aidlc/.aidlc-engine/sessions/` や `.aidlc-plan-approval/`、`<record>/.aidlc-engine/gate-words/` のいずれのディレクトリに書き込むこともできません。これは [state-transition guard](../../docs/reference/06-hooks-and-tools.md#pretooluse-aidlc-state-transition-guardts) によって強制されます。memory で固定された strict は最初に拒否し、policy の語と、それ以前に下げた fence の両方を上書きします。`/aidlc --status` では、マシン全体の kill switch が優先されない限り、`on (guard policy strict (from <layer>.md))` と表示されます。

入力した `config set` の値を下げる切り替えは、`config set <key> <value>` の後に、任意で他の設定フラグ（`--depth minimal --sensors off`）と `--intent <name>`、`--space <name>` の組を続けた形を受け付けます。不明なフラグや無効な値があると、それを名指ししてコマンド全体を拒否します。[Customization](13-customization.md#the-five-fences) を参照してください。Codex では `$aidlc` を使い、拒否メッセージも `/aidlc` ではなく `$aidlc` を示します。

policy を `relaxed` に変える setter を、人が依頼したメッセージ（`--message <id>`）なしで実行すると、次のメッセージで拒否します。

> Setting Guard Policy relaxed lowers fences, which is the person's call. Run it with --message <id>, the message they asked in, when they ask for it.

`scope change --guard-policy relaxed|off` を直接実行した場合も同じルールです。チャットから `intent create --guard-policy relaxed|off` を直接実行した場合は、進行中の作業に対する setter と同様に、人がこのチャットで依頼していれば実行されます。そのメッセージが権限の根拠となり、フラグが人自身が入力した行にある（またはその人の端末が実行した）場合は、新しい作業に `Guard Policy: <value> (set by you)` と記録され、agent が追加した場合は `(set by a command)` と記録されます。作業がまだ存在しないうちは、そのメッセージは hook が到着時に保持したものです。作業が存在すれば、直近の判断以降の人のターンです。人が自分の端末で実行するコマンドは、それ自体が根拠になります。作業が存在する前、または新しい作業と同じメッセージで人が入力した Guard Policy の `relaxed` や `off` は、このチャットが次に開始する作業のために保持され、そのリクエストへの応答になります。その作業に対する `intent create --request <id>` は、フラグの有無にかかわらず `Guard Policy: <value> (set by you)` を記録し、開いている作業は自身の policy を維持します。作成時に scope 自身のデフォルトを指定した場合は、追加の prompt なしで scope の値を記録します。実行中の workflow がデフォルトの低い scope に移るとき、人が scope の変更を依頼していればそのデフォルトを採用します。そうでなければ、より厳しい policy を維持し、その旨を 1 行で伝えます。このチャットに人のメッセージが記録されていない場合、作成は次のメッセージで拒否されます。

> Setting Guard Policy relaxed lowers fences, which is the person's call. Run it with --message <id>, the message they asked in, when they ask for it.

`off` の拒否では `relaxed` の代わりに `off` が使われます。unattended の実行では、driver 向けの案内も表示されます。人が guard-recovery の `lower-fence` の選択肢を選ぶと、agent がその人に代わって `config set guard.<fence> off` を実行し、何が変わったかを 1 行で伝えます。人が自分で入力する必要はありません。

compose による作成では、plan が実行される scope から Guard Policy を読み取り、scope ファイルは書き出しません。一致した plan は、標準 scope のデフォルト、またはあなたが依頼したより厳しい値を維持し、custom plan は、承認された値以下のデフォルトを持つ標準 scope 上で実行されます。conductor は `strict` か `relaxed` の場合は `--guard-policy` を渡して低い scope のデフォルトを引き上げ、`off` の場合は決して渡しません。compose gate で、一致した plan を標準のデフォルトより下に切り替えると、composer はそれを編集として扱います。提案はその値を持つ標準 scope 上の custom plan になり、intent はそこから作成されます。デフォルトより上への切り替えでは、plan は一致したままです。後から入力するものは何も残りません。composer が進行中の intent の値を変えることはありません。

どの値も gate を取り除きません。conductor は引き続き、すべての承認の質問をしなければなりません。下げた fence は、この文章上の義務を強制しません。reviewer の verdict は決して変更されず、証拠は削除されず、agent が人の代わりに答えることもできません。下げた fence を通過するたびに `GUARD_STOOD_ASIDE` 行が 1 つ書き込まれます。1 行の通知が届くかどうかは harness に依存します。詳しくは [Customization](13-customization.md#what-you-see-when-a-guard-decides) を参照してください。

共有の `config-change --guard-policy <value>` setter は、入力による切り替えや平易な言葉での依頼に対して agent が実行するもので（human-turn hook はメッセージを記録するだけです）、`aidlc-state.md` の `Guard Policy` 行を `<value> (set by you)`（人が依頼したことを示す記録がなければ `(set by a command)`）に書き換え、audit バッチに `GUARD_POLICY_SET` 行を追加します。policy の行を書き込むと、廃止された `Change Control` 行は削除され、`Guard Policy` だけが残ります。両方の行が異なる policy の語で存在する場合、memory が strict を固定していない限り、次の `next` がどちらかを残すまで、status は `strict (from conflicting state lines)` と表示します（[値の保存場所](13-customization.md#where-the-value-lives)を参照）。両方が一致する場合は `Guard Policy` 行が使われ、次の policy の書き込みで廃止された行が削除されます。廃止された relaxed または off の行だけを持つ record は、あなたの次のメッセージで名前が変更されます。値は保持されて `Guard Policy` として書き込まれ、policy の audit 行は付きません。それがまだ行われていない場合は、すべての `/aidlc` の実行に通知が付きます。`/aidlc config set guard-policy relaxed` は値を維持し、`/aidlc config set guard-policy strict` は fence を引き上げます。どちらを実行しても通知は止まります。この通知を表示しても行は書き換わりません。廃止された strict の行だけの場合は通知されません。値は intent とともに commit され、session をまたいで残り、チームメンバーにも見えます。同じ setter は無効な行を修復し、古いテキストを記録します。「ファイルが変わっても再承認を求めないで」のような、通常のチャットでの policy の依頼は conductor が実行します。依頼された値で setter を実行し、直近の判断以降にあなたの返答が記録されていれば値が下がります。入力による切り替え（たとえば `/aidlc --guard-policy relaxed`）も同じ setter で、conductor が最初の `next` から実行します。設定と scope の変更では、行の `Old Value` は、memory を反映した有効値ではなく、以前に保存された intent の値です（無効な場合は生のテキスト、行がなかった場合は `strict`）。governed-checkpoint の観測では、引き続き有効な新旧の値を記録します。この行のない古い intent は、設定されるまで strict のままです。新しい intent は scope のデフォルト、または memory layer に `Mode: relaxed` や `Mode: off` が設定されていればその値から開始します。memory layer の `## Guard Policy` セクションが `Mode: strict` の場合、明示的な `relaxed` や `off` は、同時に指定された他の設定を含むコマンド全体を拒否し、そのファイルを名指しします。全員に対して緩めるには、そこの memory の行を編集してください。明示的な strict の設定は引き続き可能です。作成時には scope と一緒にフラグを指定できます（`/aidlc --scope poc --guard-policy strict "..."`）。memory が `Mode: strict` の場合、そこで指定した `relaxed` や `off` は採用されず、作業は strict で開始し、そのファイルを名指しする一文が 1 回表示されます。

廃止されたフラグ `--change-control` と、廃止された config キー `change-control` は、1 リリースの間は引き続き解決され、次の minor バージョンで削除されることを示す非推奨の 1 行を表示します。`config-change` と `scope-change` の経路では、1 つのコマンドに両方の綴りを渡すと、値が異なる場合は拒否され、一致する場合は受け付けられます。`orchestrate next` では 2 つのうち後に指定した方が優先されます。

**有効な値:** `strict`、`relaxed`、`off`。

**例:**

```
/aidlc --guard-policy relaxed        Record and announce input changes, keep going
/aidlc --guard-policy strict         Approve again whenever an approved input changes
/aidlc --guard-policy off            Lower the four lowerable fences too (each pass-through logged)
```

#### `/aidlc config set guard.<fence> <on|off>` - 1 つの fence、1 つの作業

policy の語に触れずに、目の前の作業に対して fence を 1 つだけオフにします。また、policy の語がその fence を下げている場合でも、オンに戻せます。作業単位の切り替えが可能なのは `review-freeze`、`state-transition`、`reviewer-scope` の 3 つです。`guard.plan-approval` は `plan-approval` 設定の別名なので（[Plan approval](#aidlc-plan-approval-plan-approval) を参照）、`Guards Off` の項目は書き込みません。human presence は鍵を持つ側であり、作業単位の切り替えはありません。

**構文:**

```
/aidlc config set guard.review-freeze off
/aidlc config set guard.review-freeze on
```

**動作:** fence をオフにすると、`aidlc-state.md` に `- **Guards Off**: <comma list> (set by you)` が書き込まれ、`Guard`、`Scope`、`Source` を持つ `GUARD_DISABLED` audit 行が 1 つ追加されます。オンに戻すとそのリストから削除され、`GUARD_RESTORED` が書き込まれます。`on` を設定すると、policy で下げられた fence が引き上げられ、`- **Guards On**: <comma list> (set by you)` に記録され、同じフィールドを持つ `GUARD_RESTORED` が書き込まれます。Guard Policy の語を自分で設定すると、それに反する行がクリアされ（同じコマンドで名指しした fence は除く）、変化する fence ごとに同じ行が書き込まれます。`off` は `Guards On` を、`strict` は `Guards Off` をクリアし、`relaxed` はどちらもクリアしません。その後の単一 fence の切り替えは引き続き適用されます。すでに有効な設定を繰り返すと no-op となり、その旨が伝えられます。policy で下げられた fence に `on` を設定する場合は no-op ではありません。どちらの state の行も human presence を受け付けず、永続化された human-presence の項目は無視されます。`/aidlc --status` は、あなたか環境変数の切り替えがオフにしたものとその理由を `Checks off:` 行に表示します。低い Guard Policy がオフにしたものは、policy の出どころを示す `Guard Policy:` 行に含まれます。優先順位は、環境変数の kill switch、次に memory が strict を固定していない場合の作業単位の off、次に作業単位の on、次に Guard Policy の語、最後にデフォルトの on です。5 つのうち 4 つには kill switch があります。`state-transition` にはないため、policy の語とこの切り替えだけが制御手段です。

チャットから `guard.<fence> off` を設定するには、人が `/aidlc config set guard.<fence> off` か `/aidlc --guard.<fence> off` を入力し、agent が同じターン内でその setter を実行します。setter は audit 行を記録し、何が変わったかを伝えます。自分の言葉で依頼したり、guard の `lower-fence` の選択肢を選んだりしても機能します。agent がその fence の setter を実行し、何が変わったかを 1 行で伝えます。どちらの形式も `--intent <name>` と `--space <name>` を受け付けます。省略した場合は hook payload の session の workflow 選択を使います。存在しない intent 名を指定すると拒否されます。state ファイルがまだない場合、切り替えはこのチャットが次に開始する作業のために保持されます。リクエストと一緒に入力した場合（`/aidlc --guard.<fence> off <description>`）は、そのリクエストに紐づき、開いている作業は決して変わりません。CLI の setter は、直近の判断以降に人のターンが記録されている場合に fence を下げます（空の台帳は数えません）。すでに off の fence は no-op で、キーは不要です。hook は Windows でも動作するため、prompt を転送する harness はすべて、setter 側の session 検索なしに入力による切り替えをサポートします。`AIDLC_UNATTENDED=1` は prompt 時点の適用を抑止し、CLI で下げることを拒否します。memory-strict と unattended の確認の後、人の prompt なしで CLI が下げることを許可するのは、fixture または harness 起動時の presence bypass を通じた `fenceKeyBypassed` だけです。インラインの環境変数代入では成立しません。memory で固定された strict は最初に拒否し、それ以前に下げた fence も上書きします。`/aidlc --status` では、マシン全体の kill switch が優先されない限り、`on (guard policy strict (from <layer>.md))` と表示されます。永続化された `Guards Off` の項目は残り、memory の行が strict を固定しなくなってから再び有効になります。

review-freeze の fence をオフにする setter を、あなたが依頼したメッセージを指定せずに agent が代理で実行すると、次のメッセージで拒否します。

> Turning the review-freeze check off is the person's call. Run it with --message <id>, the message they asked in, when they ask for it.

他の fence の拒否では、その fence の名前に置き換わります。unattended の実行では、driver 向けの案内も表示されます。同じコマンドをあなた自身の端末で入力した場合、その理由で拒否されることはありません。あなた自身の行為なので実行され、1 行で伝えられ（"The review freeze check (it stops edits to work you already approved) is off for this piece of work, set by you. You can turn it back on any time."）、あなたが設定したものとして記録されます。エディタが自身の agent のために開く端末（VS Code の Copilot、Kiro IDE、Cursor）は、あなたの端末ではありません。そこでの拒否は、使用ツールを名指しして "To turn the review-freeze check off, ask for it in your Kiro chat." となります。このコマンドは、policy の語が立てたままにしているものを含め、切り替え可能な 3 つの fence を制御します。切り替え可能な fence のメイン session での拒否はコマンドを示しますが、human-presence の拒否は切り替え手段を示しません。この作業で prompt hook が動作している間（heartbeat が新しい間）は、人がまだ答えていないので agent はターンを終了すると述べ、人に伝えることは何もありません。それ以外の場合は、人がすでに送った返答がどうなったかを述べます。人が操作した後にしか hook を実行しない harness では hook を有効にする手順を、それ以外では人向けの 1 行 "Your answer didn't reach AI-DLC. Please give it once more. If it happens again, type /aidlc --doctor." を示します。Kiro CLI では、`/agent` で選んだ別の agent に入力した返答は記録されないため、その行は "Your answer didn't reach AI-DLC. Type /agent and pick aidlc, then give it once more." で始まります。さらに、aidlc がそのリストにない場合（v3 engine の Kiro CLI で agent ファイルがアップグレードされていない場合）に備えて、Kiro 自身のアップグレード（`/upgrade-agent` を実行して workspace agents を選び、再び `kiro-cli --v3`）、Kiro への切り替えと `kiro-cli --v2 --agent aidlc` での起動が続き、最後に ", and give it there." となります。agent は、人のためにチェックをオフにすることを決して提案しないよう指示されています。

人の返答の後に agent が記録した質問に対する `log answer` は、別の回答がすでにその返答を記録していない限り、その返答に対して記録されます。人に再び尋ねることはありません。

human presence を下げるのは `AIDLC_SKIP_HUMAN_PRESENCE_GUARD=1` だけで、マシン全体に設定するか、`aidlc config flags --bypass` で記録します（その場合 AI-DLC はオフであることを伝えます）。`AIDLC_UNATTENDED=1` はこれとは別に human-turn の発行を止めるもので、fence は下げません。`guard.human-presence` を設定しようとすると、更新全体が非ゼロの終了コードと次のメッセージで拒否されます:
`Human presence cannot be switched off: it is how AIDLC knows an approval or an answer came from a real person, so reply in the chat yourself. For a supervised session where nobody can reply, launch the CLI with AIDLC_SKIP_HUMAN_PRESENCE_GUARD=1 set.`

**有効な値:** `on`、`off`。

#### `/aidlc --sensors`、`--learnings`、`--summary-confirmation` — ceremony の制御<a id="aidlc-sensors-learnings-summary-confirmation-ceremony-controls"></a>

進行中の intent に対して、この 3 つの独立した policy を `on` か `off` に設定します。

```
/aidlc --sensors off
/aidlc --learnings on
/aidlc --summary-confirmation off
```

| フラグ / config キー | state と status の行 | `off` で省略されるもの |
|-------------------|----------------------|------------------|
| `--sensors` / `sensors` | Sensors | Sensor の自動 dispatch と blocking-sensor チェック。診断用の明示的な `sensor fire` は引き続き利用可能 |
| `--learnings` / `learnings` | Learnings | learning diary と learning-gate の ceremony |
| `--summary-confirmation` / `summary-confirmation` | Summary Confirmation | stage の frontmatter で宣言された統合サマリーの `Looks correct` チェックポイントのみ。intent-capture の Assumption Confirmation は、必須の質問や stage の承認と同様、別個の人の判断として残る |

**デフォルトと優先順位:** `1` に設定された kill switch は、その policy を強制的に `off` にします。それ以外では、intent ごとの明示的な設定が優先され、次に現在の scope のデフォルト、scope に設定がなければ `on` です。要するに **環境変数 → intent ごと → scope → on** です。同梱のすべての scope は 3 つすべてを明示的に宣言しています。classic は sensors と learnings を `on`、summary confirmation を `off` にし、bugfix は sensors を `on`、learnings と summary confirmation を `off` にし、express は 3 つすべてを `off` にし、他の 8 つは 3 つすべてを `on` にします。キーを省略した scope ファイルは、引き続き `on` にフォールバックします。新しい intent は scope のデフォルトを、たとえば Sensors なら `on (from scope classic)` の形で保存します。scope を変更すると、scope 由来の値は新しいデフォルトに引き継がれ、明示的な値（`set by you` または `set by a command`）は保持されます。これらのフィールドがない古い intent は、scope、次に `on` の順で解決します。scope の選択と一緒に指定した明示的な ceremony フラグは、scope 由来のデフォルトではなく、明示的な上書きとして書き込まれます。これらのフラグは、互いに、また depth、test strategy、review、Guard Policy、fence の切り替えと組み合わせて、scope の変更の有無にかかわらず 1 回の設定トランザクションで指定できます。分離された `--single` の実行は、完了まで、選択した scope の policy（合成された stage-start イベントに記録される）を使います。メイン intent の ceremony の上書きは引き継ぎません。開いている分離実行の試行を、別の scope で再開することはできません。試行を完了するか、記録された scope で再開してください。scope が記録されていない旧形式の分離開始は summary confirmation を保持し、この scope の比較を強制しません。

明示的な ceremony の設定は、対応する state の行に `<value> (set by a command)` を書き込みます。setter が人の入力した切り替えを適用した場合や、人がチャットで依頼したことを実行し、agent が依頼されたメッセージを指定した場合（`config set <key> <value> --message <id>`、たとえば "lead agent only from here" の後）は `<value> (set by you)` を書き込みます。そのメッセージがこのチャットの本人のものであることは engine が証明します。さらに共有の audit バッチに `CEREMONY_SET` 行を追加し、`Key`、`Old`、`New`、`Source`、そして off を依頼された場合は `Person Reply`（メッセージ全文）と `Message Id` を持たせます。`Old` は以前に保存された値で（無効な場合は生のテキスト、行がなかった場合は scope のデフォルト）、環境変数の kill switch が強制的に off にした値ではありません。audit のキーは `sensors`、`learnings`、`summary_confirmation` です。コマンドは `Source: command` を、人が入力した切り替えは `Source: you` を記録します。人自身の選択を繰り返すコマンドは no-op で、`set by you` を維持します。`intent-create --learnings off` のような作成時のフラグも `set by a command` を記録します。ただし、人がチャットでその設定をリクエストと一緒に入力した場合（`/aidlc --learnings off <request>`、または作業が存在する前）は `set by you` を記録します。保存された上書きは intent とともに commit され、session をまたいで残ります。環境変数の kill switch は、保存された選択を上書きせずに優先されます。ceremony をオフにしても、hook のアンインストールや削除、必須の stage gate の除去、swarm がビルドする Unit のレビューの無効化は行われません。

summary confirmation をオフにすると、人の `Looks correct` チェックポイントがなくなるため、fence のルールに従います。人が `/aidlc config set summary-confirmation off` か `/aidlc --summary-confirmation off` を入力し、agent がその setter を実行します。説明と一緒に指定した場合（`/aidlc --summary-confirmation off build the export`）、フラグは新しい作業のもので、その作成に紐づくため、すでに進行中の作業はチェックポイントを維持します。人が自分の言葉で依頼した場合、agent は setter（`config set`、`config-change`、`scope-change`）を実行します。人が依頼したメッセージを指定せずに実行すると、次のメッセージで拒否します。

> Turning summary confirmation off skips the person's `Looks correct` check before a stage writes its output, so it is their call. Run it with --message <id>, the message they asked in, when they ask for it.

明示的な選択としてすでに保存された off は no-op です。scope が持つ off（たとえば `off (from scope classic)`）には、それでも人が必要です。明示的な値として保存すると、後の scope 変更を超えて残るためです。`on` にする場合、scope 自身のデフォルト、作成時のフラグには、入力されたターンは不要です。composer がオフにすることを提案した場合は、それを含む plan を人が承認すればその人の判断となり、conductor が自分で setter を実行します。fence と同様に、`AIDLC_UNATTENDED=1` は変更を拒否し、fixture または harness 起動時の presence bypass だけが人なしでの変更を許可します。

設定コマンドは、depth、test strategy、review、Guard Policy、fence の切り替えと並んで、この同じ 3 つのキーを公開しています。たとえば、次のコマンドは 3 つの ceremony と Guard Policy をまとめて設定します。

```
/aidlc config set guard-policy relaxed --sensors off --learnings on --summary-confirmation off
```

**環境変数の kill switch:**

| 変数 | 値が正確に `1` のとき強制的に `off` になる policy |
|----------|---------------------------------------------------|
| `AIDLC_DISABLE_SENSORS` | Sensors |
| `AIDLC_DISABLE_LEARNINGS` | Learnings |
| `AIDLC_DISABLE_SUMMARY_CONFIRMATION` | Summary Confirmation |
| `AIDLC_DISABLE_PLAN_APPROVAL_GUARD` | Plan Approval（memory の Guard Policy strict ロックよりも優先） |

それ以外の値では policy は強制的に off になりません。これらの切り替えは、ネイティブの config bypass インターフェースで明示的に記録することもできます。

```bash
aidlc config flags --bypass AIDLC_DISABLE_SENSORS --local --yes
aidlc config flags --bypass AIDLC_DISABLE_LEARNINGS --local --yes
aidlc config flags --bypass AIDLC_DISABLE_SUMMARY_CONFIRMATION --local --yes
aidlc config flags --show
```

記録した切り替えをプロジェクトで共有するには、`--local` の代わりに `--project` を使います。実際の環境変数は、記録された config フラグより優先されます。切り替えの変数が `1` 以外の値に設定されている場所（チェックが実行されるエディタや CLI）では、記録した切り替えはそこでチェックをオフにしません。`config flags --bypass` を実行する場所で設定されている場合、sensors、learnings、usage tracking を除く各チェックについて、コマンドはオフになったと言う代わりにその旨を伝えます。切り替えの記録や解除で変わるのはその設定ファイル（と、AI-DLC がどのように設定されたかを残す gitignore 対象のメモ `aidlc/.aidlc-engine/sessions/recorded-switches.json`）だけで、harness のファイルは更新しないため、workflow の実行中でも機能します。次のチェックが再起動なしで読み取ります。AI-DLC が管理する `.gitignore` ブロックには `aidlc.settings.local.json` がすでに記載されています。それ以前のインストールでは、最初の `--local` の記録時に、`.gitignore` を編集せず、clone 自身の `.git/info/exclude` でファイルを git の対象外にします。どちらの設定ファイルもあなたのコードとは数えないため、Code Generation の途中で記録しても、stage の完了を妨げません。このコマンドは何も尋ねず（`--yes` は任意）、複数の harness があるプロジェクトでも `--harness` は不要で、記録または解除した内容を、元に戻すコマンドと一緒に表示します。`--local`、`--project`、`--global` のいずれもない場合、`--bypass` はあなた自身の `aidlc.settings.local.json` に入り、自分の端末で入力した `--clear-bypass` は、その切り替えを記録しているすべてのファイルから解除します。agent がチャットから同じ解除を実行した場合は、setter と同じ方法でチェックを再びオンにします（後述）。あなた自身の項目は解除され、プロジェクト共有の `aidlc.settings.json` とこのマシンのファイルは名指しされるだけで変更されません。いずれかのファイルが記録している限り、切り替えはオンです。unattended の実行（`AIDLC_UNATTENDED=1`）は、依頼する人がいないため `--bypass` を記録しません。`--clear-bypass` は常に実行されます。agent がチャットで実行する場合、あなたからチェックを取り去る 9 つのチェック（後述）の `--bypass` は、チェックをオフにするすべての setter が従うルールにより、あなたが依頼した場合にだけ記録されます。agent はあなたが依頼したメッセージを `--message <id>` で指定し、engine がそれを証明します。これは作業が存在する前でも同じです。それ以外の場合は何も記録せず、たとえば "Turning the human presence check off is the person's call. Run it with --message <id>, the message they asked in, when they ask for it." のように、あなたの判断であることを伝えます。別のフラグも変更するコマンドは設定の変更でもあり、同じ方法で実行され、部分ごとに 1 行が出ます。他のリリースのファイルを取り込むコマンド（`--download`、または別のリリースに固定されたプロジェクトで先に必要になる更新）も同様です。

切り替えは、このコマンド、端末、ファイルの編集のどの方法で設定しても、記録された瞬間から有効です。あなたからチェックを取り去る 9 つ（plan approval、review freeze、reviewer read scope、human presence、summary confirmation とそのチェック、stage output チェック、revision backstop、pipeline handoff チェック）は、必ず伝えられます。agent が中継する次のステップには、チェック名、その目的、いつからか、どう設定されたか、そして再びオンにする提案を含む 1 行が付きます。例:

> The review freeze check (it stops edits to work you already approved) is off for this project since 10:42, because you said: "turn the review freeze check off for this project". Do you want it back on?

あなたが自分でチェックをオフにした直後は、その行は、今決めたことについて尋ねる代わりに戻し方を述べます: "You can turn it back on any time." より広い場所に適用すると、この作業の後で違いが出る場合は、その場所を 1 回だけ提案します: "Do you want it off for the whole project instead?" そこですでにオフのチェックを依頼すると、その旨と同じ提案が表示されます。このプロジェクトやこのマシンについての切り替えの後、プロジェクトの切り替えがないチェック、Guard Policy については何も尋ねません。自分の端末で実行したコマンドにも何も尋ねません。この作業向けの切り替えの後も、あなた自身がその summary confirmation と learnings のステップをオフにしている間は何も尋ねません。これは agent が「何も尋ねないで」を記録する方法です。どちらかをオンに戻すと、提案は再び出るようになります。

engine がチャット内のあなたのメッセージに結び付けられない場合、行はチェックがオフであることといつからかだけを述べます。チェックがオフである間、新しいチャットはすべて同じ行で始まり（session-start のコンテキストを表示しない opencode を除く）、`config flags --show` と doctor の Flags 行（警告。doctor の終了コードは変わりません）にも一覧表示されます。その提案に自分の言葉で答えると、agent がコマンドを実行します。環境変数がまだチェックをオフに保っている場合、コマンドはそう伝えます。チャットでの「はい」は、プロジェクト共有の `aidlc.settings.json` やこのマシンの設定ファイルを変更することはありません。そのため、どちらかが切り替えを記録している間は、行は尋ねる代わりにファイルを名指しして終わります。たとえば "The project's shared settings in aidlc.settings.json keep it off for everyone on this project. Changing that file changes it." です。`--show` と doctor の行は、それが実行される場所で解除できるコマンドを示します。自分の端末ではファイル指定なしの解除を、それ以外（IDE の端末を含む）では、切り替えを記録しているファイルごとに `--local`、`--project`、`--global` を付けた解除を 1 つずつ示します。切り替えが解除されても、開いている作業が独自に（その scope や Guard Policy で）チェックをオフに保っている場合は、行がその旨を伝え、その作業でもオンにすることを提案します。例:

> The review freeze check (it stops edits to work you already approved) switch is cleared for this project, but it stays off for this piece of work: guard policy off (set by you). Do you want it on for this piece of work too?

逆に、切り替えがまだチェックをオフに保っている状態で、この作業向けにチェックをオンに戻すと、あなた自身の `aidlc.settings.local.json` の該当項目が解除され、設定自体の行の代わりにその旨の行が出ます。例:

> The review freeze check (it stops edits to work you already approved) is back on: aidlc.settings.local.json had kept it off for this project, and that entry is cleared.

プロジェクト共有の `aidlc.settings.json` とこのマシンの設定ファイルは、そのリクエストでは変更されません。行はファイルを名指しし、そのファイルを変更すれば変わると述べます。例:

> The project's shared settings in aidlc.settings.json keep the review freeze check (it stops edits to work you already approved) off for everyone on this project. Changing that file changes it.

自分の端末では、その行は代わりに解除するコマンドを示します。エディタや CLI がその変数を付けて起動されていた場合は、変数なしで起動するように伝えます。sensors と learnings も同じように表示され、agent がチャットからこのプロジェクト向けに実行する `config flags --clear-bypass` も同様です。共有ファイルやこのマシンのファイルを変更するように依頼すると、agent は `--project` か `--global` を使ってそこから解除します。

`config get` は、切り替えがどこでチェックをオフに保っているかを示します。設定ファイルに記録されていれば `off (AIDLC_DISABLE_REVIEW_FREEZE_HOOK in aidlc.settings.local.json)`、エディタや CLI がその変数を付けて起動されていれば `off (env AIDLC_DISABLE_REVIEW_FREEZE_HOOK)` です。plan-approval のロックアウト中、agent 自身の `config flags --bypass` は、直近の判断以降にあなたが発言していれば通ります（unattended の実行からは決して通りません）。`--clear-bypass` は常に通ります。

#### `/aidlc --plan-approval` - Plan approval<a id="aidlc-plan-approval-plan-approval"></a>

進行中の intent について、code generation がビルドする前に各 code plan を承認のために表示するかを設定します。

```
/aidlc --plan-approval off
/aidlc config set plan-approval on
```

| フラグ / config キー | state と status の行 | `off` で省略されるもの |
|-------------------|----------------------|------------------|
| `--plan-approval` / `plan-approval`（`guard.plan-approval` も可） | Plan Approval | Plan Approval の質問。plan が書かれると、人には plan を示す 1 行が伝わり、ビルドが始まる。`PLAN_APPROVAL_SKIPPED` 行が、ビルドに引き渡された fingerprint を記録する |

express と poc はこれがオフの状態で、他の同梱 scope はすべてオンで出荷されます。優先順位は他の ceremony と同じですが、1 点追加があります。`Mode: strict` を持つ memory の `## Guard Policy` セクションは、scope や intent が off の場合でもオンに保ちます。`AIDLC_DISABLE_PLAN_APPROVAL_GUARD=1` はそのマシンでオフにし、その memory ロックにも勝ちます。この変数が有効になるのは、harness の session がそれを付けて開始された場合、`config flags --bypass` で記録された場合、またはプロジェクトに harness の session が記録されていない場合だけです。session 内の 1 つのコマンドにインラインで設定しても無視されます。その場合 status は、たとえば `Plan Approval: on (guard policy strict (from project.md))`、session がそれを付けて開始された場合は `Plan Approval: off (from env AIDLC_DISABLE_PLAN_APPROVAL_GUARD)`、`config flags --bypass` が記録した場合は `Plan Approval: off (from AIDLC_DISABLE_PLAN_APPROVAL_GUARD in aidlc.settings.local.json)` と表示します。

これは人の判断です。人が `/aidlc --plan-approval off` か `/aidlc config set plan-approval off` を入力する（agent が setter を実行する）か、自分の言葉でそう述べる（"skip plan approval for this work"）と、agent が setter を実行します。人が依頼したメッセージを指定せずに setter を実行すると、次のメッセージで拒否します。

> Turning plan approval off lets code generation start without the person approving the plan, so it is their call. Run it with --message <id>, the message they asked in, when they ask for it.

memory が strict を固定している場合、拒否は代わりに memory ファイルを名指しします。作業が存在する前（compose gate や scope の確認時）に述べた場合、人の言葉はそのリクエストへの応答になります。そのリクエストに対する `intent create --request <id>` は、フラグの有無にかかわらず `Plan Approval: off (set by you)` を記録し、そのチャットでの次の作成が、何を作成してもそれを消費します。そのようなターンのないフラグ、または別のリクエストを指定する（または何も指定しない）作成は、拒否されるか scope の値を維持します。`on` にする場合、入力されたターンは不要です。scope の変更は、scope 由来の値をどちらの方向でも新しい scope のデフォルトに引き継ぎ、この intent に設定した値は維持します。`guard.plan-approval` は同じ設定の名前なので、`/aidlc config set guard.plan-approval off` は `Guards Off` の項目ではなく `Plan Approval` の行を書き込みます。オフの状態で plan のレビューを依頼すると、設定を変えずにその 1 つの plan を承認のために表示します。完全な動作は [Plan approval](13-customization.md#plan-approval) を参照してください。

---

### `/aidlc --statusline <on|off>` - AI-DLC の status line

Claude Code と Codex CLI では、端末下部の status line に AI-DLC の進捗を表示するか、あなた自身が設定した status line に戻します。`aidlc config --statusline <on|off>` を実行し、何も尋ねず、何が変わったかと戻し方を 1 行で表示します。作業には何も変化がありません。

- **Claude Code:** あなた個人の選択です。AI-DLC の status line は、あなた自身の `.claude/settings.local.json`（git は無視します）に追加または削除されるため、チームメンバーには影響しません。そのファイルにあったあなたの status line は、AI-DLC のものをオフにすると戻ります。
- **Codex CLI:** プロジェクトの選択です。Codex にはプロジェクト内の個人別設定ファイルがないためです。共有の `.codex/config.toml` の AI-DLC の `status_line` 行だけを追加または削除し、プロジェクトで作業する全員に反映されます。代わりに、各自が Codex の `/statusline` で自分の status line にタスクの進捗を追加することもできます。

初回セットアップで同じ質問を 1 回だけ尋ねます。何も尋ねないセットアップは status line を追加しません。[Status line](13-customization.md#status-line-claude-code-and-codex) を参照してください。

```
/aidlc --statusline off
aidlc config --statusline on
```

他の harness では、そのツールに status line がないことと、`/aidlc --status` で作業の状況が分かることを伝えます。

---

### `/aidlc --version` — framework のバージョン

framework のバージョン（`aidlc <X.Y.Z>`）を表示して終了します。読み取り専用で、workflow がなくても動作し、再開を促すことはありません。

`aidlc config --pin` でこのリリース以降に固定されたプロジェクトでは、応答は workflow を実行する固定リリースと、それと異なる場合はこのマシンのアクティブなリリースを示します: `this project is pinned to aidlc 2.10.0, which runs its workflow (machine active: 2.9.0)`。より古いリリースへの固定では、このマシンのバージョン行を返します。

**構文:**

```
/aidlc --version
```

---

### `/aidlc --help` — 使い方の情報

利用可能なコマンドとフラグの概要を表示します。

**構文:**

```
/aidlc --help
```

plugin がコマンドを追加するプロジェクトでは、端末の `aidlc --help` がそれらを `PLUGIN COMMANDS` の下に plugin ごとに一覧表示します。

---

### `/aidlc <plugin command>` - plugin が追加したコマンドの実行

plugin は、レポートやダッシュボードなどの独自のコマンドを追加できます。AI-DLC 自身のコマンドと同じように実行します。

```
/aidlc test-pro-report --since 7d                          # in the chat ($aidlc in Codex)
aidlc test-pro-report --since 7d                           # in a terminal, native install
bun .claude/tools/aidlc.ts test-pro-report --since 7d      # in a terminal, copy install (your harness folder)
```

AI-DLC は plugin のスクリプトを自身の runtime で起動するため、このコマンドはネイティブ版と copy 版のインストール、PowerShell、cmd、POSIX shell で動作します。名前より後ろはすべてスクリプトに渡され、その出力と終了コードはそのまま返ります。他のコマンドと同様に、ツール自身の権限設定が適用されます。AI-DLC は plugin のコマンドを事前承認しません。

- このプロジェクトにインストールされ、オンになっている plugin だけが実行されます。オフの場合、コマンドはその旨を 1 行で伝え、再びオンにする `aidlc config project --plugins` コマンドを示します。
- AI-DLC 自身のコマンドは常にその名前を保ちます。それらと同じ名前、plan と同じ名前、他の plugin のコマンドと同じ名前の plugin コマンドは追加されません。それに遭遇した plugin sync が両方を名指しして 1 回伝え、`aidlc doctor --verbose` で再び表示されます。
- 名前がより長い文の冒頭にある場合（`/aidlc test-pro-report on the login bug`）、agent はコマンドのつもりかリクエストかを読み取り、判断できない場合だけ尋ねます。

---

## 決定的な CLI ツール

ネイティブの dispatcher は、ユーザー操作向けの安定した公開ルートを提供します。バージョン付きのリリース runtime はそれらのルートを使います。ローカルで生成したソース projection は、同じ操作を harness ディレクトリ配下の Bun/TypeScript ツールで実装しており、公開ルートのない内部処理には、ツールの直接呼び出しが引き続き役立ちます。以下にルートが記載されている場合は `aidlc` を優先してください。

### 過去の質問と audit タイムラインを読む

agent はこれらのコマンドで過去の回答とタイムラインを読みます。workflow を調べるためにあなたが実行することもできますが、他の `aidlc engine` ルートと同様に harness の内部機構であり、独自スクリプト向けの安定したインターフェースではありません。

```bash
aidlc engine log answers --stage requirements-analysis
aidlc engine audit history
```

`log answers` は、対になった回答、未回答の質問、まれに生じる曖昧な回答（前に質問がない、または 2 つの書き手が同じ 1 秒に並んだもの）を JSON で返します。1 つの返答は、それが答えたメニューについて記録されたすべての質問を閉じます。`audit history` は、イベントと自由記述のメモの JSON タイムラインを返します。`aidlc engine audit turns` はあなた向けです。commit される audit は言葉を残さないため、このマシンのメッセージ記録から読み取った、あなたの各ターンと送信内容を一覧表示します。記録は書き込んだマシンに 1 日残るので、それより古いターンや別の clone のターンについては、言葉がここにないと表示します。

テキストに shell が解釈する文字（`$`、バッククォート、引用符、`%`、`&`、`|`、`<`、`>`、`^`、`!`、改行）を含む回答は、コマンドラインではなくファイル経由で `log answer` に渡ります。agent は `<record>/.aidlc-engine/answer-text/answer.txt` に書き込み、`--details-file .aidlc-engine/answer-text/answer.txt` を渡します。同じファイルをプロジェクトフォルダからの相対パスや完全パスで指定しても読み取られます。engine はそのフォルダだけを、リンクを経由せず、64 KiB まで読み、読み終えるとファイルを削除します。`log decision` は同じ方法で質問を `--decision-file` で、選択肢を 1 行に 1 つずつ `--options-file` で受け取ります（カンマを含む選択肢は、個別の `--option '<choice>'` としても渡せます）。`learnings surface` は訂正を `--correction-file` で受け取ります。agent が `next --request-file` 用に書いたファイルは回答にも使えます。`log answer --request-file aidlc/.aidlc-engine/request-text/request.txt` は `next` と同じように読み、回答が受理されると削除するため、拒否された回答の場合は残ります。`--details` や `--details-file` と併せて渡すことはしません。

通常の `log answer` には、このチャットで、どの判断もまだ使っていない人の返答が必要です。質問の記録の前後どちらに送られたものでもかまいません。どの質問への回答かは agent の読み取りによります。選択肢のある質問では、`--details` は agent が返答から読み取った選択肢で、hook が言葉を保持していない場合や、返答が複数の質問に答える場合は返答そのものです。回答の行は、そのような返答すべての言葉（Person Reply）を保持します。ただし、以前の回答がすでに記録したものは、それが最新でかつ質問がそれより前に記録された場合を除き、含みません。また最新のものを示し（Message Id）、複数ある場合は古い順にすべて示します（Message Ids）。engine がチャットを特定できない場合、返答したチャットが 1 つなら id だけを保持し、複数ならどちらも保持せず、いずれの場合も回答は記録します。`log decision --message <id>` と `log answer --message <id>` は、代わりに 1 つのメッセージを指定します。たとえば、別の engine の質問が開いている間に送られたメッセージです。
engine は、その記録が存在すること、このチャットを経由したか別のチャットでこの作業に対して送られたこと、後の承認や判断で消費されていないことを証明し、言葉は一切読みません。id は engine から agent へのテキストであり、人には表示されません。ペアリングのルール、順序、フィルタについては [Hooks and Tools](../../docs/reference/06-hooks-and-tools.md#read-only-audit-commands) を参照してください。

### `aidlc engine log install` - 人が依頼したシステムインストール

```bash
aidlc engine log install <package>... --message <id>
```

システムパッケージのインストール（`sudo apt-get install`、`brew install`、`winget install` など）は、人が依頼していない限り人を待ちます。承認や別の判断がすでに使ったメッセージで依頼していた場合（"Approve. Then install shellcheck and run it."）、インストールチェックの拒否は、そのメッセージを添えてこのコマンドを示します。agent は依頼したメッセージを指定し、engine は他の依頼と同じように証明します（存在し、この作業の本人の prompt を経由し、言葉を持ち、後の判断で消費されていない）。engine は言葉を一切読まず、パッケージを `SYSTEM_INSTALL_REQUESTED` として記録します。その後、それらのパッケージのインストールが実行され、`SYSTEM_INSTALL_ALLOWED` 行がそのメッセージと言葉を示します。これは本人の次の判断まで有効です。

### `aidlc engine log change` - 人が依頼した、ビルド済み Unit への変更

```bash
aidlc engine log change --message <id>
```

Unit の Code Generation が承認されると、そのコードは人が依頼した場合にだけ変更されます。承認したのと同じメッセージで依頼していた場合（"Approve, and move the page files into shop-web"）、そのメッセージは承認がすでに使っています。承認の戻り値と変更の拒否は、そのメッセージを添えてこのコマンドを示します。agent は依頼したメッセージを指定し、engine は他の依頼と同じように証明し、言葉は一切読まず、Unit とともに `UNIT_CHANGE_REQUESTED` として記録します。その後、変更が実行され、`ASKED_CHANGE_ALLOWED` 行がそのメッセージと言葉を示します。これは本人の次の判断まで有効です。ここでビルドして承認された Unit がない場合は、何も記録せず、その旨を伝えます。

### `aidlc engine bolt set-autonomy` - Construction の承認方式の変更

Construction の途中で、自動で続行するか、各チェックポイントをレビューするかを明示的に依頼します。conductor は **Continue automatically** を `autonomous`、**Review each checkpoint** を `gated` として記録します。

```bash
aidlc engine bolt set-autonomy --mode autonomous --message <id>
aidlc engine bolt set-autonomy --mode gated
```

どちらも `Construction Autonomy Mode` を更新し、`AUTONOMY_MODE_SET` を発行します。autonomy の付与には `--message <id>`（それを選んだ人のメッセージの id）が必要で、付与はそのメッセージを使い切ります。同じメッセージ内の承認（"approve the plan, and run Construction on its own from here"）や、そのメッセージで agent 自身の質問に与えた回答は、付与を有効なまま残します。取り消しにはメッセージは不要です。新しいチェックポイントの workflow は、skeleton-off では Construction の開始時に、skeleton-on では最初の動作する統合済み Unit が skeleton チェックポイントを通過した後に、この選択肢を提示します。すでに分かっている選択は再び尋ねません。随時の変更も引き続き有効です。

autonomy は通常の完了承認を制御します。plan approval がオンの間は、引き続きすべての Unit に Plan Approval が必要です（オフの場合、各 Unit の plan は 1 行の通知の後にビルドされ、skipped として記録されます）。verification コマンドの選択と skeleton チェックポイントの承認には常に人が必要です。生成前の summary confirmation に人が必要なのは `directive.ceremony.summary_confirmation === "on"` の場合だけです。失敗すると停止します。`Construction Checkpoints` を持たない既存の workflow は、従来の最初の stage の承認と後段の stage の承認を維持します。チームが所有する Unit の gate は、独自の policy を維持します。

### チェックポイント検証のタイムアウト

`aidlc engine bolt checkpoint --unit <unit> --kind unit --action verify` は、承認されたプロジェクトのチェックを、デフォルト 30 分の制限で実行します。より長いチェックには `--timeout-ms 3600000`（1 時間）を追加します。値は 1 から 2,147,483,647 ミリ秒の整数でなければならず、`--action verify` でのみ受け付けられます。証拠の更新による再試行を含め、各実行はこの時間枠を使います。

タイムアウトすると、検証の失敗を記録する前に、POSIX では所有するプロセスグループ、Windows ではプロセスツリーを終了させます。終了を確認できない場合は、後片付けが不完全であることを報告します。POSIX では、SIGINT、SIGTERM、SIGHUP で検証を止めると、そのシグナルが所有グループに転送されます。無視するプロセスは短い猶予期間の後に kill されます。後片付けには最大 4 秒追加でかかることがあります。所有する POSIX グループ内の監視プロセスは、転送できない SIGKILL で検証プロセスが kill された場合もグループを終了させます。中断された検証は成功の証明を記録できません。強制 kill の場合、開始された証明は未完了かつ未検証のまま残ります。独立して detach した POSIX プロセスは、このグループの対象外です。

### Construction の順序と実行<a id="construction-order-and-execution"></a>

scope に Unit 分解が含まれる、ソースを生成する新しい単独 Unit の workflow は、`Construction Checkpoints: enabled`、`Construction Iteration: unit-major`、`Construction Execution: serial` を記録します。1 つの Unit が、該当する設計 stage から Code Generation まで進んでから、次の Unit に移ります。設計のみの workflow と Unit のない workflow は既存の stage の流れを維持し、チーム所有の Unit は独自の gate のリズムを維持します。既存の workflow と明示的な反復方式の選択は保持されます。swarm 実行を明示的に選ぶには、先に stage-major を選びます。

```bash
aidlc engine state set-construction-iteration stage-major
aidlc engine state set-construction-execution swarm
```

既存の workflow を検証付きチェックポイントに参加させるには、できれば Unit の作業開始前に `aidlc engine state set-construction-checkpoints enabled` を使います。`disabled` は従来のチェックポイントの流れを維持します。これらの型付き setter は runtime の設定を更新します。汎用の `state set` は `Construction Checkpoints`、`Construction Execution`、`Construction Iteration`、`Construction Verification Command` を拒否します。それぞれ `set-construction-checkpoints`、`set-construction-execution`、`set-construction-iteration`、またはレシートに紐づく `set-construction-verification-command` を使ってください。Construction の途中でも、これらはいずれも自分の言葉で変更できます（"turn checkpoints off"、"from here on, build one unit at a time"、"run the Units in parallel"）。agent は事前の質問なしにそのターンで実行し、何が変わったかと戻せることを 1 行で伝えます。たとえば "Construction checkpoints (a stop after each Unit for you to check and approve it) are off for this work now (they were on). You can switch back any time." です。変更は、あなたの言葉とともに `CONSTRUCTION_POLICY_SET` として記録されます。setter が変更するのは、agent が依頼されたメッセージを指定した場合（`<value> --message <id>`。`config set` と同じ方法で証明）か、agent の提案時にあなたが変更を選んだ場合だけなので、agent が自分で変更することはできず、unattended の実行が変更することもありません。別の変更が先に必要な変更（並列の Unit には stage-major とチェックポイントのオンが必要）は両方を行い、両方を伝えます。

stage の途中で `unit-major` に切り替えたりチェックポイントをオンにしたりしても、完了済みの Unit は保持されます。`/aidlc` はまだ作業が残る次の Unit から続け、変更は `CONSTRUCTION_POLICY_SET` として記録されます。逆に、チェックポイントをオフにした `stage-major` にする場合（反復方式を戻す、または stage-major の状態でチェックポイントをオフにする）も保持されます。切り替え前に再オープンした Unit（戻りジャンプ、Redo、チェックポイントの Request Changes）は、引き続きやり直しが行われ、完了後もその結果を保持します。

並行ビルドの準備後に serial に切り替えても（たとえば並列の開始が停止した後の "build them one at a time instead"）、承認した plan は保持されます。各 Unit はプロジェクト自体でその plan からビルドされ、新しい plan の質問はありません。そのビルドが準備した worktree はそのまま残り、それらの Bolt はクローズとして記録されます。

実行方式は承認とは別です。swarm は、案内付き（`gated`）でも自動（`autonomous`）の完了でも動作します。unit-major は serial のままで、矛盾する swarm の設定を拒否します。unit-major に戻る前に `aidlc engine state set-construction-execution serial` を実行してください。既存の明示的な選択は保持します。実行フィールドのない workflow は、従来の autonomy に基づく swarm のルーティングを維持します。

チェックポイントが有効な単独の作業で、空でない実際の Unit DAG とソースを生成する stage が含まれる場合、skeleton-on は、stage-major を選んでいても、後続の Unit より先に必ず最初の DAG の Unit を最小の動作する統合スライスとしてビルドします。最初の設計 stage のレビューだけでは、動作する skeleton の証明にはなりません。インラインですでに承認された Unit は、後の swarm バッチから除外されます。

### `aidlc engine swarm prepare` - 再現可能なバッチの準備<a id="aidlc-engine-swarm-prepare-prepare-a-reproducible-batch"></a>

保護された最初の Code Generation の prepare の前に、選択する base から再現できるように、承認済みの親アプリケーションソースを commit してください。これには、並列バッチに切り替える前の承認済みインライン skeleton のソースも含まれます。Git が無視して追跡していないファイル（`.env` やログなど）は、`.aidlc-source-paths.json` にソースとして登録していない限り含まれません。それらはその場に残り、Unit の worktree には、他の Git checkout と同様に存在しません。そうした無視されたリンクの指す先も含まれず、submodule のファイルは submodule 自身の無視ルールで読み取られます。そうしたファイルの変更（plan の承認後にテスト実行が書いたログ、ビルド中の dev server のログ）は、plan の承認を再び求めることはなく、取り込みや stage の完了もメインの checkout への変更とは数えません。このルールは、従来の autonomy と新しいチェックポイントの workflow の両方に適用されます。autonomy の付与が自動 commit を許可することはありません。

```bash
aidlc engine swarm prepare --batch <N> --units "<exact emitted Units>"
```

このツールは、子の worktree を作る前に、すべての Unit について読み取り専用のソース/承認の事前確認を行います。ソースが未 commit の場合は、commit して再試行するよう指示を返し、その拒否で子は残りません。明示的な許可がある場合にだけ commit し、現在の承認の証拠で再試行してください。アプリケーションのソースや plan が変わった場合は、必要な Plan Approval を再提示します。この要件の対象はアプリケーションのソースであり、無関係な framework の記録や他のファイルを一括 commit することではありません。Windows の Git は一部のファイル名（CON、AUX、NUL、COM1 など。拡張子を問わない）を許可しないため、そのような名前のファイルを checkout できません。コードにそれがある場合、AI-DLC は Windows で Unit を同時にビルドできません。どのファイルかを伝え、順番にビルドすることを提案します。

同じ事前確認は、gitlink に対応する `.gitmodules` の項目が Unit の実際の開始 commit にないため、Unit の worktree でソースファイルが空フォルダになるネストしたリポジトリを名指しします。Git submodule として登録して、その項目を持つ開始 commit を選ぶか、その Unit を直列でビルドしてください。この拒否では子の worktree は作られず、親の commit も行われません。登録済みの submodule は、ネットワークアクセスなしでメインの checkout からコピーされます。選択したソース境界の外にある gitlink は準備を妨げません。選択した base に承認済みの親ソースが必要な場合、準備はその親 commit から始まり、その登録を確認します。明示的な破棄の後の復旧では、親がその後変わっていても、記録された Approval Source Commit を確認します。

### Construction の verification コマンド — 人の許可を記録する<a id="construction-verification-command-record-human-authorization"></a>

チェックポイントが有効な作業では、Delivery Planning がプロジェクトのスキャンに基づいて、`bun test`、`pytest`、`make check` などの実際のプロジェクトチェックを提案します。構造化された **Approve** / **Request Changes** の質問は、**Use this command to verify each completed Unit?** と尋ねます。コマンドを提示する前に、harness のファイル書き込みツール（Write/edit）で `<record>/verification-command.txt` に UTF-8 テキストとして書き込みます。shell の `echo` や heredoc は決して使いません。リポジトリ由来のコマンドテキストを shell の行に埋め込んではいけません。承認前に shell の置換が実行される可能性があります。record 相対のパスだけを渡してください。コマンドは自分が実行されている session を自分で見つけます。

```bash
aidlc engine log decision --stage "<directive.stage>" --checkpoint verification-command --command-file verification-command.txt --decision "Use this command to verify each completed Unit?" --options "Approve,Request Changes"
```
`decision` ツールの JSON 出力の `command` フィールドから、完全な正規化済みコマンドを質問の code span に正確にコピーします。省略したり、要約、接頭部分、digest に置き換えたりしてはいけません。コマンド内のバッククォートを保てる長さの code span の区切りを使います。人は `<record>/verification-command.txt` を開くこともできます。


そのチャット、またはそれが最後に尋ねた質問である間の新しいチャットで、人の **Approve** / **Request Changes** の返答を待ちます。レシートを許可するのは **Approve** だけです。無関係な返答、**Request Changes**、別の質問への返答は許可になりません。人が選んでいないのに `--details "Approve"` と書いてはいけません。選んだ場合にだけ次を実行します。

```bash
aidlc engine log answer --stage "<directive.stage>" --checkpoint verification-command --command-file verification-command.txt --details "Approve"
aidlc engine state set-construction-verification-command --command-file verification-command.txt
```

これらは `aidlc-log` の decision/answer のチェックポイント形式です。どちらも同じ `--stage`、`--checkpoint verification-command`、正規化済みコマンドが必要です。それぞれ自分が実行されている session を見つけます。`--session <id>` で上書きするのは、どの session か分からないと報告された場合だけです。どちらも `--command-file <path>` か `--command` のちょうど一方を受け付け、両方指定やどちらもなしは拒否されます。conductor の shell 呼び出しではファイル形式を使います。直接引数が安全なのは、shell の展開を経ずに渡す場合だけです。ファイルは作業の record 内の通常ファイルで、record からの名前（`verification-command.txt`）、プロジェクトフォルダからの名前（`aidlc/spaces/<space>/intents/<intent>/verification-command.txt`。スラッシュはどちら向きでも可）、または完全パスで指定します。record の外の名前、`..` の部分、経路中の symlink は拒否され、ファイルは 16 KiB 以下です。ファイルは UTF-8 としてデコードされ、直接引数とまったく同じように正規化されます。記録、ハッシュ化、実行の前に前後の空白が除去されます。結果のコマンドは空でなく、最大 1024 文字で、1 行でなければなりません。ツールは制御文字（改行、CR、タブ、NUL を含む）と、表示を偽装する文字（ゼロ幅や bidi 制御を含む Unicode の format 文字、行/段落区切り、no-break space（U+00A0））を拒否します。複数行のチェックはスクリプトにまとめ、その呼び出しを記録してください。`decision` は `Checkpoint: Construction Verification Command` と `Command SHA-256` を持つ `DECISION_RECORDED` を記録します。その JSON 出力には、`challengeId` と `challengeFile` に加えて、完全な正規化済み `command` と `command_sha256` が含まれます。`answer` も `command_sha256` を表示します。`answer` には、対応する保留中の decision と、人がそのコマンドと session の現在の challenge に返答したという human-turn hook の記録が必要です。`AIDLC_SKIP_HUMAN_PRESENCE_GUARD=1` でも同じです。`--details` は agent が返答から読み取った選択を示し、レシートは本人の正確な言葉を持ちます。後の `HUMAN_TURN` だけでは不十分です。新しい decision を記録すると、session の以前の challenge と応答は置き換わります。成功した answer は、両方を消費する前に audit イベントを追記します。追記に失敗した場合、同じ応答で再試行できます。古い応答、不一致の応答、消費に成功した応答は拒否されます。承認する返答（agent が人の返答を読み、`--details "Approve"` を渡す。数字だけや他の単語は、どの選択肢も示さないとして拒否される）は、ツールが所有する `VERIFICATION_COMMAND_RECORDED` レシートを発行します。変更を求める返答は `QUESTION_ANSWERED` だけを記録し、state を設定せずに別のコマンドを提案することを意味します。どちらも選ばない返答は拒否され、尋ねるべき 1 つの追加質問が示されます。レシートは stage、チェックポイント、session、正規化済みコマンドの SHA-256、`Command Label` としての完全な正規化済みコマンド（切り詰めない）、人の正確な選択を持ちます。`aidlc-audit append` は、この予約済みレシートを発行できません。

型付き setter は、`--command-file <path>`（同じ指定方法）か位置引数のコマンド 1 つを受け付け、両方は指定できません。現在の workflow の最新の承認レシートがその digest に一致する場合にだけ、`aidlc-state.md` の `## Runtime State` の下に `- **Construction Verification Command**: <cmd>` を書き込みます。JSON 出力には `command_label`（完全な正規化済みコマンド）と `command_sha256` が含まれます。追加の人のターンは求めません。実行を許可するのは state のフィールドではなくレシートです。検証は同じ結び付きを確認します。古い workflow や分離 stage のレシートは許可にならず、別のコマンドに対する後のレシートは以前のものを置き換えます。対応するレシートのないフィールドや、対応するフィールドのないレシートは、許可ではありません。このフィールドを直接、または汎用の `state set` で書き込まないでください。

記録されたコマンドは、この intent のすべての Unit/バッチのチェックポイントで再利用されます。選択と後の変更には、完了が autonomous の場合でも、常にこの decision/answer/setter の流れが必要です。実行可能なチェックがまだない場合（greenfield）、人は Delivery Planning 中に延期できます。フィールドは未設定のままにすれば、最初のチェックポイントで尋ねます。仮のコマンドを捏造したり自動承認したりしてはいけません。

### `aidlc engine bolt checkpoint` - 完了した Unit の検証と承認<a id="aidlc-engine-bolt-checkpoint-verify-and-approve-a-completed-unit"></a>

engine は Unit とチェックポイントの種類（`unit` または `skeleton`）を指定します。本体、レビュー、レシートはすでに存在します。再ビルドせず、チェックポイントに従ってください。レビュー後に Unit のコードや文書が変わった場合、チェックポイントの `rereview` が 1 回の再チェック依頼を示し、agent は検証の前にそれを実行します。これは Guard Policy が `strict` の場合の動作です。`relaxed` と `off` では変更が代わりに受け入れられ、承認済みの Unit は承認されたままで、`verify` はその 1 行を `change_notices` として返します。レビューがオフの場合も同じで、次の Unit の `verify` か Construction stage 自身のチェックがその行を返します。Unit 自身のレビューが完了していない場合（verdict がまだない、またはパスが残った NOT-READY）、`rereview` は `unfinished` を持ち、完了させる依頼を示します。人が Unit をそのまま承認すると言った場合は、`verify` に `--over-unfinished-review --message <id>`（`<id>` はそう述べたメッセージ）を追加します。Guard Policy が `off`、`relaxed`、またはこの作業向けに設定した `strict` で、そのメッセージが証明され、レビューが依頼されていた場合、Unit は検証され、本人の言葉がその承認になります（`review_not_finished.approved_in_words`: `approve` はそれ以上何も尋ねません）。stage gate と同様に、レビューは未完了として記録されます。後で届いたそのレビューの verdict は記録されますが、Unit は承認されたままです。チームがロックした `strict` では、人に尋ねることなく、先にレビューが完了します。Unit のチェックが実行されて合格しなかった場合（たとえば全テストは成功したがカバレッジの下限を満たさない）に、人がそのまま承認すると言ったら、同じ方法で `verify` に `--over-failed-check --message <id>` を追加します。チェックは再実行され、それでも合格しなければ、記録は `Check Not Passed: approved in words` とともに `Verified: false` を保持し、結果は `check_not_passed.approved_in_words` と、質問なしで実行する `approve` を示す `next_step` を持ち、人には "Approved. <unit>'s check, `<command>`, did not pass." と伝えられます。チームがロックした `strict` ではチェックの合格が必須で、`verify` はそれを 1 行で伝えます。各フラグは名指しするものだけを解除します。両方該当する場合は両方を渡してください。再試行したレビューでも完全なレビューが書かれず、conductor が NOT-READY のフォールバックを記録して終わった Unit のレビューは、1 回だけ尋ね（`review_not_finished.question`）、渡すオプションなしで同じように承認されます。この Unit の今回の作業実行で一度も依頼されていない Unit レビュー（戻りジャンプや再オープンの後は、以前のレビューは数えない）は、どの Guard Policy でも必須です。`rereview` は `first` を持ち、その実行の最初の依頼を示します。

```bash
aidlc engine bolt checkpoint --action status --unit "<Unit>" --kind <unit|skeleton>
aidlc engine bolt checkpoint --action verify --unit "<unit>" --kind <unit|skeleton>
aidlc engine bolt checkpoint --action verify --unit "<unit>" --kind <unit|skeleton> --over-unfinished-review --message <id>
aidlc engine bolt checkpoint --action verify --unit "<unit>" --kind <unit|skeleton> --over-failed-check --message <id>
aidlc engine bolt checkpoint --action verify --unit "<unit>" --kind <unit|skeleton> --override-blocking-sensors --user-input "Override blocking sensors"
```

検証は、記録され人が許可した `Construction Verification Command` を実行し、現在の成果物、ソース、試行に紐づく証明を保存します。コマンド引数は受け付けません。`construction_checkpoint.command_authorized` が false の場合は `verify` を実行しないでください。[recorded-command の流れ](#construction-verification-command-record-human-authorization)を完了してから、`next` を再実行します。skeleton のコマンドは、統合スライスをエンドツーエンドで証明し、通常の Unit の動作結果を確認する必要があります。Unit ごとにビルドする単独の作業では、`verify` はまず、そのチェックポイントの stage の blocking gate チェックを Unit 自身の出力に対して実行します。失敗した場合は Unit を名指しして拒否し、そのチェックの Fix か Override の質問につなげます。人が Override を選んだら、`--override-blocking-sensors --user-input "Override blocking sensors"` を付けて再試行します（[Unit のチェックポイントでの blocking チェック](../../docs/reference/07-sensor-system.md#default_severity)）。承認には、現在の検証済み証明か、実行されて合格しなかったチェックに対する人の「そのまま承認する」（上記の `--over-failed-check`）が必要です。人の承認の質問には "Verified with `<full command>` (exit 0)" を表示し、現在のツール出力から完全な `verification_command` を省略せずに code span にコピーします。この表示ラベルは接頭部分ではなく、完全な正規化済みコマンドです。`verify` が `verified: true` を報告し、現在のチェックポイントが `ready: true` になってから `ask` を実行します。準備できていない、または未検証のチェックポイントは拒否されます。**Approve** / **Request Changes** を提示する前に、現在の Unit、種類、fingerprint、検証の証明 ID、許可されたコマンドの digest に対する一回限りの質問を開きます。各 `checkpoint` の action は、実行されている session を自分で見つけます。`--session <id>` で上書きするのは、どの session か分からないと報告された場合だけです。

```bash
aidlc engine bolt checkpoint --action ask --unit "<unit>" --kind <unit|skeleton>
```

`ask` が `earlier_reply` を返した場合、人は Unit のレビューの実行中にその session ですでに答えています。レビューの依頼後、かつ他の質問（learnings の質問など）が尋ねられる前に入力した言葉が、この質問への返答です。それを読み、質問を表示せずに選ばれた action を実行します。何も答えていなければ、以下のとおり質問を提示して待ちます。`ask` が `left_out`（Unit のビルドから除外するよう人が依頼したもの）を返した場合は、質問の直前に伝えます。たとえば "Left out of this build: AC2.1.1 and AC2.2.1." です。`changed_files`（人が持ち込んだファイルのうち、Unit のビルドが変更または削除したもの）も、戻し方とともに伝えます: "The build changed README.md, a file you had before this work started. To put it back, run `git checkout HEAD -- README.md`."
`check_offer`（stage のレビューパスを使い切った後に、レビュー済みの作業が最後のレビュー以降に変わった場合）も伝えます: "Do you want me to have the new approach checked before you decide?"

このチェックポイントの質問に対する人の **Approve** / **Request Changes** の返答を、そのチャットか新しいチャットで待ちます。新しいチャット自体に質問がない場合、その返答は、別のチャットが尋ねたチェックポイントの質問が最後に尋ねた未解決の質問である間は、その質問向けに保持されます。返答が許可するのは対応する action だけです。無関係な返答、agent 自身の言葉、別の質問への返答は許可になりません。人が選んでいない `--user-input` を渡してはいけません。人が選んだ action だけを実行してください。

```bash
# Only after the human chose Approve:
aidlc engine bolt checkpoint --action approve --unit "<unit>" --kind <unit|skeleton> --user-input 'Approve'
# Only after the human chose Request Changes and supplied feedback:
aidlc engine bolt checkpoint --action reject --unit "<unit>" --kind <unit|skeleton> --user-input 'Request Changes' --reason '<human feedback>'
```

人が判断する際に、レビューの指摘を直すよう依頼するか却下する場合は、stage の gate と同様に、指摘ごとに 1 回、approve には `--fix-finding "<review-artifact>#R-NN"` を、却下には `--reject-finding '<review-artifact>#R-NN=<their reason>'` を追加します（reviewer が修正済みとしたのに人がそうでないと言う場合は `--reopen-finding`）。

人が別の engine の質問が画面にある間に答えた場合（その言葉が属する場所、新しい作業の提案など）、返答はチェックポイント向けに保持されません。拒否はそのメッセージを示し、approve や reject に `--message <id>` を付けると、それが本人の返答として記録されます。action は応答を消費します。`verify` を再実行すると、どの session のものでも、この intent の開いているチェックポイントの質問と取得済みの応答がすべて取り下げられます。新しい検証が `verified: true` を報告した後でのみ、再び尋ねます。古い証明への応答は、fingerprint とコマンドが変わっていなくても、新しい証明を承認できません。`human_required: false` の検証済みの通常 Unit は `--user-input` なしで承認され、`ask` は不要です。人による却下には、常に上記の検証済み質問応答の流れが必要です。skeleton は常に人を必要とします。証拠の欠落や古さは `errors` で説明されます。必要に応じて人に相談しながら、指定されたレビュー/レシートを修復してください。検証を捏造したり、チェックポイントの承認の質問を早く開いたりしてはいけません。検証、承認、却下の後は `next` を再実行し、1 つの Unit のチェックポイントを Code Generation stage 全体の承認として報告してはいけません。検証プロセスは、証明ファイルと併せて、ツールが所有する `CHECKPOINT_VERIFICATION_RECORDED` レシートを記録し、承認にはそのレシートが必要です。手書きの証明ファイルでは Unit を検証できません。証明ファイルがまったくない checkout（新しい clone、別のマシン）では、証拠が変わっていない承認済み Unit について、そのレシートが証明の代わりになるため、何も再実行されません。

保護された質問は session ごとに 1 つだけ開けます。保護された質問は一度に 1 つずつ尋ね、他のことをする前に回答を待ってください。

version-4 の証明と CLI の JSON は、`command_sha256` と、`command_label` に完全な正規化済みコマンドを保持し、加えて終了ステータス、取得した stdout/stderr 全体のバイト数と SHA-256 digest、各ストリームの末尾 2 KiB を `stdout_tail` と `stderr_tail` に保持します。末尾は、先頭の部分的なマルチバイト列を除いてから UTF-8 としてデコードします。改行とタブ以外の制御文字は U+FFFD に置き換えます。全出力は保持しません。チェックはメモリではなく一時ファイルに書き出すため、長時間のスイートの出力が原因で、成功するチェックが失敗することはありません。実行中に Unit のファイルを変更するチェック（フォーマッタ、ジェネレータ）は、その時点のファイルに対してもう一度実行されます。再び変更する場合は、証明の `error` がファイルを変更しないチェックを使うように伝えます。プロジェクトのチェックコマンドは秘密情報を出力してはいけません。これらの診断用の末尾は秘密情報を伏せません。承認は、`GATE_APPROVED` の `Verification Command SHA-256` を証明の `command_sha256` に結び付けます。以前に許可されたコマンドで承認された Unit は、人が新しいコマンドを承認しても承認を保持します。新しいコマンドはこれから承認する Unit を検証し、setter は `Using <command> from here on.` の行を `notice` として返します。失敗の説明には末尾を使います。さらに診断が必要なら、新しく選んだコマンドではなく、同じ許可済みのプロジェクトチェックを使ってください。version-1 から version-3 の証明は、アップグレード後は未検証扱いです。記録されたコマンドを許可し、承認の前に `checkpoint --action verify` を再実行してください。

### `aidlc engine swarm check` / `finalize` - ネイティブ worktree の検証

どちらのコマンドも、Construction Checkpoints の有無にかかわらず、intent に記録され人が許可した Construction Verification Command を、準備された各 Unit の worktree で実行します。

```bash
aidlc engine swarm check <Unit> [--test-file <protected spec>] [--show-output] [--timeout-ms <milliseconds>]
aidlc engine swarm finalize --batch <N> --units "<all Units>" --claimed "<converged Units>" [--timeout-ms <milliseconds>]
```

各実行は 30 分でコマンドを停止します。より長いプロジェクトチェックには、`check` と `finalize` に `--timeout-ms`（`3600000` は 1 時間）を追加します。値は `checkpoint --action verify` と同じく、1 から 2147483647 の整数でなければなりません。制限で停止した実行は、コマンドが完了前に停止されたという `detail` とともに `"reason": "error"` を報告するため、プロジェクトチェックの失敗と読み取られることはありません。

`--check-cmd` は、チェックポイントの有無にかかわらず省略可能です。指定する場合、その正規化済み digest は許可されたコマンドと一致する必要があります。許可がなければ実行を拒否します。成功するコマンドで代用せず、[recorded-command の流れ](#construction-verification-command-record-human-authorization)と `set-construction-verification-command` を完了してください。workflow がない場合は、どちらのコマンドも拒否します。`check --show-output` は、コマンド自身の出力を実行しながら stderr に送り、stdout には 1 行の判定だけを残します。並行ビルドでは、各 worker の指示と各 reviewer のレビュー依頼（`test_command`）が `check <Unit> --show-output` をプロジェクトのメインフォルダから実行するように指定するため、承認したテストは AI-DLC 自身のコマンドを通じて実行されます。`check` は助言目的です。`finalize` はコマンドを再実行し、レビューの証拠を検証してから、主張された各 Unit をマージします。`finalize` を再実行すると、どの session のものでも、この intent の開いているチェックポイントの質問と取得済み応答がすべて取り下げられます。新たな検証、ソースの取り込み、`ready: true` のバッチステータスの後でのみ再び尋ねます。検証済みのネイティブな合格だけが、許可された `Command SHA-256` を持つ `SWARM_UNIT_CONVERGED` を受け取ります（以前のリリースの行にはない場合があります）。`next` の前に、ネイティブの worktree merge でそのソースを取り込んでください。バッチのビルド中に人がメインの checkout に加えた編集は、strict の Guard Policy ではそのマージを停止します（拒否は手順を示します。人がその変更を依頼していた場合は、そのメッセージを付けて `swarm allow-change` を実行し、同じマージを実行すれば変更は保持されます。そうでなければ元に戻してマージを再実行するか、保持するには `guard policy relaxed` と述べます）。relaxed または off では保持され、`CHANGE_ACCEPTED`（`swarm-batch`）として 1 回記録され、マージは `note:` の行を 1 つ出力します。stage の完了時に、最後のマージの後の編集についても同じです。

### `aidlc engine swarm allow-change` - メイン checkout で人が依頼した変更

```bash
aidlc engine swarm allow-change <file>... --message <id>
```

strict の Guard Policy では、Unit を並列にビルドしている間、メインの checkout は取り込みによってのみ変化するため、各取り込みはそれを確認できます。人がそこで別のファイルを依頼した場合（"also fix the typo in the README"）、その書き込みに対する plan-approval guard の拒否は、依頼されたメッセージとともにこのコマンドを示します。このコマンドはメッセージを証明し、現在の Code Generation の試行について、ファイルと本人の言葉を `MAIN_CHECKOUT_CHANGE_ALLOWED` として記録し、それらについて 1 行の `notice` を出力します。その後書き込みが行われ、取り込み、次のバッチの prepare、stage の完了は変更を保持し、それぞれそのメッセージとともに `CHANGE_ACCEPTED` として記録します。AI-DLC 自身のファイルと、ビルド中の Unit が plan で指定しているファイルは拒否します（その変更は Unit 自身のチェックポイントを通ります）。チームが memory で固定した strict の Guard Policy では何も変更せず、どこで設定されているかを 1 行で伝えます。

### `aidlc engine swarm take-over` - 別のチャットが開始した Unit をこのチャットでビルドする

```bash
aidlc engine swarm take-over --batch <n> --message <id>
```

1 つのチャットから Unit を並行ビルドしている間、同じマシンの別のチャットの `next` は "Your other chat started building these Units." と伝え、それらに対して実行するものを何も渡しません。人がその 2 番目のチャットに代わりにビルドするよう依頼すると、`next` はこのコマンド向けにそのメッセージを指定します。コマンドはそれを証明し、このチャットとともに `SWARM_TAKEN_OVER` として記録し、`next` はこのチャットにバッチを渡します。最初のチャットには "Your other chat took over building these Units." と伝えられます。人がチェックポイントで差し戻したバッチは、再び prepare されるまでどのチャットにも保持されません。別のチャットが開始または最後に引き継いだ後に送られたメッセージだけが引き継げるため、持ち主が変わる前の言葉で戻ることはありません。ツールがチャットを区別できない場合（そこでは別のチャットのためにバッチを保持するものがありません）と、バッチが別のチャットからビルドされていない場合は拒否します。

### `aidlc engine bolt swarm-checkpoint` - 完了したバッチの承認

swarm のバッチが落ち着くと、engine は次のバッチを開始する前に `swarm_checkpoint` を返すことがあります。そのバッチ番号と Unit のリストをそのまま使います。

```bash
aidlc engine bolt swarm-checkpoint --action status --batch <N> --units "<comma-separated Units>"
```

status が `ready: true` を報告した後でのみ、`swarm-checkpoint --action ask` を実行します。準備できていないバッチは拒否されます。**Approve** / **Request Changes** を提示する前に、現在のバッチ、正確な Unit の集合、fingerprint、Unit ごとの `Command SHA-256` の集合に対する一回限りの質問を開きます。`checkpoint` と同様に自分の session を見つけます。`--session <id>` は上書き用にすぎません。

```bash
aidlc engine bolt swarm-checkpoint --action ask --batch <N> --units "<Units>"
```
承認の質問には "Verified with `<full command>` (exit 0)" を表示します。verification-command ツールの出力から完全な正規化済み `command` を省略せずに code span にコピーし、バッククォートがあればより長い区切りで保ちます。


このチェックポイントの質問に対する人の **Approve** / **Request Changes** の返答を、そのチャットか新しいチャットで待ちます。新しいチャット自体に質問がない場合、その返答は、別のチャットが尋ねたチェックポイントの質問が最後に尋ねた未解決の質問である間は、その質問向けに保持されます。返答が許可するのは対応する action だけです。無関係な返答、agent 自身の言葉、別の質問への返答は許可になりません。人が選んでいない `--user-input` を渡してはいけません。人が選んだ action だけを実行してください。

```bash
# Only after the human chose Approve:
aidlc engine bolt swarm-checkpoint --action approve --batch <N> --units "<Units>" --user-input 'Approve'
# Only after the human chose Request Changes and supplied feedback:
aidlc engine bolt swarm-checkpoint --action reject --batch <N> --units "<Units>" --user-input 'Request Changes' --reason '<human feedback>'
```

指摘のフラグ（`--fix-finding`、`--reject-finding`、`--reopen-finding`）は Unit のチェックポイントと同様に機能します。バッチの却下は、各 Unit の行に記録します。

action は応答を消費します。変化したチェックポイントには新しい質問と回答が必要です。Unit のチェックポイントと同様に、`--message <id>` は、別の engine の質問が画面にある間に人が送った返答を記録します。`finalize` を再実行すると、どの session のものでも、この intent の開いているチェックポイントの質問と取得済み応答がすべて取り下げられます。新たな検証とソースの取り込みの後、`ready: true` を確認して再び尋ねてください。`finalize` の前に取得した応答は、新しい証拠を承認できません。自動完了は `--user-input` を省略し、`human_required: false` の場合は `ask` も不要です。人による却下には、常にこの準備完了の質問応答の流れが必要です。準備状況は、完了したバッチの現在の証拠から判断されます。これには、各 Unit のネイティブな `Command SHA-256` が現在許可されている Construction Verification Command に一致することも含まれます。バッチの承認はその digest にも結び付きます。承認済みのバッチは人が新しいコマンドを承認しても承認を保持し、未承認のバッチはそのコマンドでの新たな検証が必要で、digest のない古いネイティブのレシートは新たな検証を必要とします。以前に承認されたコマンドでチェックされた未承認のバッチは `checked_with_earlier_command: true` を報告します。これ、またはチェック後の変更が唯一のエラーである場合（`send_back_only: true`）、`ask` は人に Request Changes だけを提示します。差し戻すと取り込み済みのソースから再ビルドされるため、worktree が削除された後でも現在のコマンドでチェックされます。`finalize` は、ソースがすでにバッチに取り込まれ worktree がなくなった主張 Unit を拒否し、何も記録しません。バッチが主張するファイルや出力がチェック後に変わった場合、strict の Guard Policy では `changed_after_check: true` で準備未完了となり、`ask` は人に Request Changes だけを提示します。relaxed または off では変更は保持され、`CHANGE_ACCEPTED`（`swarm-batch`）として 1 回記録され、`ask` / `approve` はその行を `notices` で返します。ただし、この clone で行ったバッチの取り込みで手作業で解決したファイルだけを含む Unit の行は除きます。その取り込み自身の行がすでにファイルを名指ししているため、行（audit 行）だけが書き込まれます。手作業で 20 を超えるファイルを解決した取り込みの行は、20 件を名指しした後に残りの件数を示すため、そのファイルに関する行は返されます。strict では、取り込み時に人自身の git（pre-commit hook、filter）が Unit のファイルに行ったことは、そのような変更ではありません。取り込みが人に 1 回伝え、バッチは準備完了のままです。人の hook が拒否した取り込み向けにステージされた修正や、hook が変更して未 commit のまま残したファイルも同様です。取り込み後にそれらのファイルに加えた変更は、引き続きバッチを準備未完了にします。取り込みが衝突して手作業で解決したファイル、git が両側からマージしたファイルも同様です。バッチ全体を再ビルドしたり合格を捏造したりせず、`errors` を解決してください。承認や却下の後は `next` を再実行します。バッチの承認は stage 全体の承認ではありません。後の完了のみの stage directive は、別の本体、reviewer、人の learnings/承認の質問なしで、記帳処理を済ませます。

Request Changes の後、`resume_existing: true` を持つ `invoke-swarm` directive は、同じバッチと正確な Unit の集合を使います。却下で以前の承認が失効した場合は、準備の前にそのリビジョンの新しい Plan Approval を取得してください。

```bash
aidlc engine swarm prepare --resume-existing --batch <N> --units "<exact emitted Units>"
```

worktree が残っている場合、ツールはそのソースを保持し、古いメタデータをアーカイブします。ネイティブのソース取り込みで削除されていた場合は、取り込みの証拠を検証した後、取り込み済みの親ソースから新しい子を作成できます。どちらの経路も、却下のリビジョンと実際の承認の証拠を保持します。同じ intent、対象、試行について承認が存在すれば、セットアップの再試行に別の回答は不要です。`testing-posture verify` が `execution_allowed: true`（終了コード 0）を返せば、`ok: false` の場合でも、下げた fence の下での承認後の継続が許可されます。この許可が古い試行の承認を復活させることはありません。その証拠がなく子がない場合は拒否されます。マージ済みの子がすべて残っていると仮定したり、拒否された再開を通常の prepare に置き換えたりしないでください。承認済みの開始点と異なるソースは、作業を再開する前に調整して承認する必要があります。

### Code Generation の Plan Approval のグループ化

swarm のバッチの複数の Unit の plan が同時に準備できた場合、`next` は 1 つの質問でまとめて尋ねます。各 Unit の要約と plan のパス、続いて **Approve all**、**Request Changes**、**I'll edit the files** です。人は自分の言葉で答え、agent は `aidlc engine log answer --stage code-generation --checkpoint plan-approval --details "Approve Plan"`（または `'Request Changes: <what they asked>'`、`"I'll edit the files"`）で本人の選択を記録します。一部の Unit に対しては `--units "<unit>,<unit>"` を追加し、残りを続けて記録します。"approve all" はすべての Unit を承認し、Unit を名指しする変更（"change billing: use Stripe"）は、その言葉とともにその Unit だけを差し戻して残りを承認します。質問ボックスで "Approve all" を選ぶと、選んだ時点で記録されます。入力した "Approve all" は、他の返答と同様に agent が記録します。各 Unit は、引き続き自分の plan に紐づく独自の承認記録を持ちます。以前の記録バッチのコマンド（`aidlc engine log decision|answer --stage code-generation --checkpoint plan-approval --batch-file <manifest>`）は、更新前に始まったグループ承認を完了できるようにするためだけに残されています。engine の質問が開いている間は、"Plan Approval is asked by the engine now. Run next, show the person the question it returns, and end the turn." で拒否します。

承認済みの Unit の一部が取り込まれた場合、`next` が保留中の集合を絞り込んでも、準備済みの残りの worker は元の承認を保持します。`testing-posture verify` が `execution_allowed: true`（終了コード 0）を報告する場合は、`ok: false` が編集された内容は承認されていないと正しく報告していても、既存の worktree で作業を続けます。その継続では、`reason` は新しい承認なしで続けるように述べ、`approval_reason` は詳しい古い結び付きの理由を持ちますが、実行は妨げません。既存の worker は、後で下げたり上げたりしたものも含め、検証済みの親 intent の現在の plan-approval の fence を使います。バッチが部分的に残っていても、別の承認の回答や新しい `prepare` は不要です。これは、チェックポイントのリビジョンを準備した後にも適用されます。中断したリビジョンのセットアップは、現在の既存の承認で再試行できます。準備が成功すると、以降の `next` の directive からリビジョン準備のシグナルは取り除かれます。最初の承認の後、同じ対象と試行についての plan、テスト手順、Testing Contract の編集は、Guard Policy が `relaxed` または `off` なら再承認なしで続行します。`strict` では編集された plan について再び尋ねます。新しい試行には、引き続き独自の承認が必要です。編集された内容を承認済みと述べることなく、元の承認の証拠を保持してください。人の Retry が worker を明示的に破棄した場合、ネイティブの破棄は、再作成のために commit 済みの承認済み baseline を保持できます。他のバッチのメンバーが継続中または取り込み済みでも、代わりの worker は同じ承認を維持できます。ディレクトリの欠落や無関係な古い破棄記録は、この復旧を許可しません。質問がどう提示されても、Unit ごとの承認は必須です。[Construction Execution](../../docs/reference/03-orchestrator.md#construction-execution) を参照してください。

### `aidlc engine worktree restore` — 退避した試行からファイルを復元する<a id="aidlc-engine-worktree-restore-recover-files-from-a-set-aside-attempt"></a>

メインのプロジェクト checkout から実行します。

```bash
aidlc engine worktree restore --slug <slug> [--parked <stamp>] [--raw] [--repo <name|.>] [--intent <intent>] [--space <space>]
```

これは、`worktree discard` や許可された `bolt abort --discard` が保存したファイルを復元します。`--parked` がなければ、選択した intent の Bolt の最新の保存済み `/head` を選び、あればその stamp を正確に選びます。stamp は UTC の `YYYYMMDDTHHMMSSZ` で、任意で衝突回避の数値接尾辞 `-N` が付き、最新の選択では数値順に並びます（`-10` は `-2` の後）。1 つのリポジトリにだけ存在する正確な stamp は、一般的な slug の曖昧さより先にそのリポジトリを選びます。選択がまだ曖昧な場合、`--repo <name>` は既存の兄弟 Git リポジトリを、`--repo .` はプロジェクトルートを選びます。復元は、同じ slug の `WORKTREE_CREATED` または `WORKTREE_DISCARDED` audit の `Repo` フィールドに記載された有効な Git リポジトリを、その兄弟名が symlink であっても認めます。framework は、試行の worktree や退避を記録した場所そのものから復元できます。この許可は slug 単位です。他の slug の記録が、この slug のリポジトリ集合を広げることはありません。現在または過去の intent のリポジトリ一覧に含まれるだけでは、symlink は認められません。intent の一覧の候補と、記録にない発見された兄弟は、正規パスが正規のワークスペースルート直下にとどまる実際の直接の子ディレクトリでなければなりません（`isWorkspaceRepoDir`）。任意のパスや、同じ slug の audit による出所がない symlink の別名は拒否されます。restore と purge は、現在の intent のリポジトリ一覧とは独立にこの指定子を解決します。これによって、稼働中の worktree の create/discard コマンドの指定子は変わりません。ワークスペースのコンテキストを解決する必要がある場合は `--intent` / `--space` を使います。両方の復元コマンドは、選択や変更の前に、不明なフラグと重複フラグを拒否します。`--raw` は restore 専用の値を持たないフラグで、purge は受け付けません。

人が試行の復元を依頼した場合、conductor はコマンド文字列ではなく、成功した破棄 abort が保存した `restore_operation` を使います。この型付きの `EngineInvocation` は、route が `worktree` で、stamp が分かっている場合の args は `["restore", "--slug", slug, "--parked", stamp, "--repo", repo ?? ".", "--intent", recordDirName, "--space", space]` です。`aidlc engine worktree <args...>`（インストール済みの `aidlc engine worktree` ルート）を呼び出し、各引数を正確に個別の argv 引数として渡します。引数を shell コマンドに連結したり、slug だけの選択を組み立て直したりしないでください。リポジトリの指定子は常に存在し、兄弟の名前か、ルートなら `.` です。末尾の指定子は、アクティブな intent が変わった後も所有する intent を固定します。返されたすべての引数を保持してください。

`restore_hint` は、`renderEngineInvocation` がその操作から生成する任意の人向け表示テキストで、ネイティブ/ソースの選択、harness ディレクトリの検証、shell 安全な引数の引用が行われます。生成が例外を投げた場合（たとえば harness ディレクトリが無効な場合）、ヒントは省略され、`restore_hint_error` に理由が入ります。操作は引き続き利用できます。復元の提案は、生成されたヒントの有無ではなく `restore_operation` に基づいてください。ヒントは conductor の実行入力ではなく、ヒントがないことは evidence-only の試行である根拠になりません。これは abort の引数、guard の許可、人の同意の要件を何も変えません。
`worktree discard` は `parked_ref` と `parked_commit` を維持し、`parked_stamp`、`parked_mode`（`snapshot`、`branch-tip`、`evidence-only`）、`parked_repo`（プロジェクトルートは `null`、それ以外は兄弟の名前）を追加します。`bolt abort` は `reason: "aborted"` を維持し、指定された `--reason` のテキストを、追加の `abort_reason` フィールドにそのまま返します。常に `parked_ref` を含み、何も退避しなかった場合は `null` です。`parked_ref` が非 null の場合にだけ `parked_stamp`、`parked_mode`、`parked_repo` が追加されます。レビューの証拠だけが残っていた場合、discard は `parked_mode: "evidence-only"` と `parked_commit: "-"` を報告します。abort は 4 つの記述フィールドを保持しますが、`restore_operation`、`restore_hint`、`restore_hint_error`、`parked_excludes` は省略します。

`snapshot` の場合、abort は `parked_excludes: ["ignored files", "eol/text=auto normalization"]` を報告します。`branch-tip` の場合は `["uncommitted files (no working tree existed)"]` を報告します。commit 済みの作業しか保持できなかったためです。保存済みの名前空間は分かるが discard の記述子が利用できない場合、フォールバックは、stamp が厳密に解析できる場合にだけ `parked_ref` から `parked_stamp` を導き、それ以外は `null` を報告します。`parked_mode` と `parked_repo` を `null` にし、保存されたモードもリポジトリも分からないため、`restore_operation`、`restore_hint`、`restore_hint_error`、`parked_excludes` を省略します。代わりに `recovery_hint` が、doctor を実行して退避した試行と正確な復元コマンドを一覧表示するよう人に依頼します。このヒントは実行可能な操作ではなく、平易な案内です。このフォールバックは、どのファイルが保存されたかを確定せず、復元の提案の根拠にもなりません。`--discard` なしの場合を含め、名前空間が保存されていなければ `parked_ref` は `null` で、`parked_stamp`、`parked_mode`、`parked_repo`、`restore_operation`、`restore_hint`、`restore_hint_error`、`parked_excludes`、`recovery_hint` は存在しません。

restore は、ブランチ `restore/bolt-<id8>_<slug>-<stamp>` 上に `.aidlc/restored/bolt-<id8>_<slug>-<stamp>` を作成します。稼働中の `.aidlc/worktrees/bolt-<id8>_<slug>` の checkout や `bolt-<id8>_<slug>` ブランチには触れず、中止されたライフサイクルを再開することも、レビューの権限を回復することもありません。復元先のパスやブランチがすでに存在する場合は、上書きせず拒否します。`/head` のない evidence-only の復元 ref を選ぶと、`--raw` を付けても拒否します。

```text
no restorable files were parked for <slug> <stamp>; only review evidence was kept
```

旧形式の復元は記録された名前を保持し、選択した intent の正確な `WORKTREE_DISCARDED` の `Parked ref` の出所を必要とします。[Bolt identity](../../core/knowledge/aidlc-shared/worktree-info-schema.md#bolt-identity) を参照してください。

| 指定 | 動作 |
|-----------|----------|
| 単独の `--raw` | 保存された blob をバイト単位でそのまま書き出し、マーカーと旧形式の分類を上書き。`restore_mode` は `raw-requested` |
| `/snapshot` マーカー | 保存された working-tree の blob をバイト単位でそのまま書き出す。`restore_mode` は `snapshot` |
| `/branch-tip` マーカー | filter とエンコーディング変換を含む Git の通常の checkout を使用。`restore_mode` は `branch-tip` |
| マーカーなし（旧形式） | ツールが作成した snapshot commit の識別情報を認識し、`legacy-snapshot` は生のバイト、`legacy-branch-tip` は通常の checkout を使用 |

指定は表の順に判定されます。raw の実体化は smudge/process filter と `working-tree-encoding` を迂回します。以前の `eol/text=auto` の正規化を元に戻したり、無視された未追跡ファイルを復元したりはしません。raw で復元したパスは、自身の filter の下では変更ありと表示されることがあります。実行ビットは保持されます。symlink は `core.symlinks` に従います。raw の submodule の gitlink は、復元された submodule の checkout ではなく、空のディレクトリになります。必須の checkout filter が失敗すると、通常の restore は失敗します。`--raw` で再試行する前に、残っている restore の checkout とその restore ブランチを明示的に削除してください。raw の restore が失敗すると、部分的な checkout はその場に残り、パスが報告されます。

成功時の JSON には `restored: true`、`slug`、`parked_ref`、`worktree_path`、`branch`、`reviewed_source_refs`、`raw_bytes`、`restore_mode` が含まれます。`reviewed_source_refs` は再有効化された ref ではなく、保持している復元用の証拠の数です。`materialized` は `raw_bytes` が `true` の場合にだけ現れ、通常ファイルと symlink の数（submodule の gitlink は除く）です。返された `worktree_path` を開いて、必要なファイルを確認するかコピーしてください。

Bun ベースの copy インストールでは、`aidlc engine worktree` を `bun .claude/tools/aidlc-worktree.ts` に置き換え、`.claude` は使用している harness ディレクトリに読み替えてください。復元の手順は[ファイルを取り戻す](15-troubleshooting.md#a-bolt-attempt-was-set-aside-getting-the-files-back)を、snapshot の仕様は [State Machine](../../docs/reference/12-state-machine.md) を参照してください。

### `aidlc engine worktree purge` — 復元用 ref の削除<a id="aidlc-engine-worktree-purge-remove-recovery-refs"></a>

```bash
aidlc engine worktree purge --slug <slug> [--parked <stamp> | --older-than <days>] [--repo <name|.>] [--intent <intent>] [--space <space>]
```

purge は、snapshot/branch-tip のマーカーやレビュー済みソースの ref を含むローカルの復元用 ref を、比較削除（compare-delete）します。指定子がなければ、選択した intent の Bolt の保存済み stamp をすべて削除します。`--parked <stamp>` は正確な 1 つの stamp を選びます。`--older-than <days>` は小数を含む非負の有限の日数を受け付け、そのしきい値より厳密に古い stamp だけを選びます。経過日数は stamp の UTC の `YYYYMMDDTHHMMSSZ` 部分から計算し、衝突回避の `-N` 接尾辞は無視します。commit の日付は影響しません。`--parked` と `--older-than` は併用できません。共有の厳密な暦パーサは、存在しない日付や時刻を正規化せず拒否します。`--older-than` では、解析できない stamp は残り、`skipped_unparseable` に現れます。ちょうどしきい値の試行も残ります。stamp を正確に指定する purge や全 stamp の purge は、解析できない stamp も削除できます。

選択した試行のいずれかに復元済みの checkout がある場合（別の場所に移動した checkout を含む）、purge は拒否します。先にその checkout を明示的に削除してください。稼働中の Bolt の checkout やブランチは決して削除しません。成功時の JSON は `{purged: <number-of-refs>, slug, stamps: [...], skipped_unparseable: [...]}` で、件数は試行数ではなく ref の数です。`skipped_unparseable` は常に存在し、`--older-than` が解析できない stamp をスキップした場合を除いて空です。restore と purge は audit イベントを追加しません。

`/aidlc --doctor` と `aidlc doctor` は、保存された `/head` の項目か実際のレビュー済みソースの ref がある場合、通常出力と詳細出力の両方で **Parked attempts** という情報セクションを表示します。各項目には、slug、正確な stamp、経過日数、モード（`snapshot`、`branch-tip`、`legacy`、`evidence-only`）、正規の復元済み checkout の有無、型付きの復元操作が含まれます。JSON では、すべての項目に `purge_operation` があり、復元可能な項目にだけ `restore_operation` があります。それぞれ、route が `worktree` で、args が `purge` または `restore` で始まり、`["--slug", slug, "--parked", stamp, "--repo", repo ?? ".", "--intent", recordDirName, "--space", space]` が続く `EngineInvocation` です。conductor は、shell 用の文字列に連結せず、各引数を argv として正確に渡してそのルートを呼び出します。任意の `restore_command` と `purge_command` は、人向け表示専用の安全な描画です。描画が例外を投げた場合、該当するコマンドは省略され、`restore_command_error` または `purge_command_error` が理由を説明し、操作自体は残ります。evidence-only の項目には purge の操作と、そのコマンドかエラーのフィールドだけがあります。doctor は、前述の slug 単位の復元用リポジトリ候補の集合を使います。移動した checkout は doctor では復元済みと表示されないことがありますが、purge はその Git の登録を引き続き確認します。名前空間付きの試行は intent registry の UUID を通じて所有者を解決します。旧形式の試行は、所有者の audit に破棄された正確な `Parked ref` が必要です。所有者が不明または曖昧なものと、帰属先のない旧形式の退避は省略されます。doctor は同じ厳密な stamp パーサを使います。存在しない日付と時刻は JSON で `age_days: null` となり、人向けの出力では `unknown` と表示されます。これらの項目は警告や失敗を生みません。ネイティブのコマンドを使わずに purge を実行する場合は、restore で説明した copy インストール用の接頭部分を使ってください。

### `aidlc engine workspace codekb` - コード知識ディレクトリの解決

公開の読み取り専用クエリを使います。

```bash
aidlc engine workspace codekb --repo <repo>
```

アクティブな space の決定的な `aidlc/spaces/<space>/codekb/<repo>/` パスを表示します。`--json` を追加すると `{space, repo, dir, record, intent, stage, staged}` になります。アクティブな record、その intent の slug、リポジトリの Reverse Engineering のステージングフォルダと、そこにすでにあるファイルも含まれます（作業が選択されていなければ `record` と `intent` は `null`）。すべてのパスはプロジェクトからの相対パスです。このクエリは何も書き込まず、ディレクトリを作らず、audit イベントも発行しません。reverse-engineering の stage の文章は同じルートを呼び出すため、パスを手で導くことはありません。

### `aidlc-utility codekb-snapshot` - スキャンをソースとストアの世代に紐づける

これは `/aidlc codekb-snapshot` コマンドではなく、**ユーティリティの直接呼び出し**です。

```bash
bun .claude/tools/aidlc-utility.ts codekb-snapshot \
  --repo <repo> --paths src/payments/,src/catalog/ --json
```

reverse-engineering のスキャンの直前に、このコマンドは共有 CodeKB の完全な世代と、スキャンが調べるパスのソース fingerprint を取得します。ソーストークンは、利用できる場合は Git の working-tree fingerprint を、Git の外ではバイト単位で正確なツリーによるフォールバックを使います。指定された各パスの下で、どちらも `.csproj`、`.fsproj`、`.vbproj` ファイルの隣の .NET の `bin/`、`obj/`、`out/` を除外し、フォールバックは `node_modules/` などの依存関係やキャッシュのディレクトリ、`.DS_Store` などのツールの副産物ファイルもスキップします。そのため、スキャン中の `dotnet build` でスキャンが無効になることはありません。`--paths` で指定されたパスは常に読み取ります。ワークスペースルートがリポジトリルートの場合は、`codekb-scope-diff`（後述）と同じく、どちらも AI-DLC 自身のファイルを除外します。space+repo のロックにより、2 つの値が同時の公開をまたぐことを防ぎます。返される `store_generation`、`source_fingerprint`、`paths` は `codekb-publish` の入力です。`head_commit` は知識ベースの Run Record が指す commit です（Git の外、または最初の commit の前は `unknown`）。

### `aidlc-utility codekb-publish` - 保護された全成果物の公開

これは `/aidlc codekb-publish` コマンドではなく、**ユーティリティの直接呼び出し**です。

```bash
bun .claude/tools/aidlc-utility.ts codekb-publish \
  --repo <repo> \
  --staged <record>/.aidlc-engine/codekb-stage-<repo>/ \
  --paths src/payments/,src/catalog/ \
  --expect-store <generation> \
  --expect-source <fingerprint> \
  --json
```

ステージングディレクトリには、9 つの CodeKB の成果物がちょうど含まれている必要があります。公開は同じ space+repo のロックを取得し、2 つのスナップショット値を再確認し、timestamp の最終的な scope fingerprint を検証し、ロールバックとクラッシュ復旧を備えて、完全な候補を共有ストアに入れ替えます。CodeKB の公開が同時に行われた場合は `CODEKB_STORE_CHANGED` を返し、何も公開せず、後勝ちの上書きではなく新たな再マージを要求します。strict の Guard Policy でソースが動いた場合は `CODEKB_SOURCE_CHANGED`（または `CODEKB_CANDIDATE_STALE`）を返し、新しいスキャンまで何も公開しません。`relaxed` または `off` では、スキャンは取得したとおりに公開され、コードを再スキャンするかを尋ねる 1 行（`--json` では `change_notices`）が付きます。

公開に成功すると、ユーティリティはステージングディレクトリを 1 回の操作で脇に改名し、9 つのファイルそれぞれを公開したばかりのバイトと照合して直ちに削除し、最後に空になったディレクトリを再帰なしで削除します。JSON の結果は `"staged_removed": true` を報告します。読み取り後に何かが変わった場合や削除に失敗した場合は、公開したバイトから削除済みのファイルを再構築し、ディレクトリを丸ごと元に戻し（その間にステージングパスが再作成されていた場合は、改名したコピーをその隣に残し）、`"staged_removed": false` を報告し、残したディレクトリを stderr に示します。

### `aidlc-utility codekb-scope-diff` - 再実行前のコード知識ベースの確認

これは `/aidlc codekb-scope-diff` コマンドではなく、**ユーティリティの直接呼び出し**です。

```bash
bun .claude/tools/aidlc-utility.ts codekb-scope-diff --repo <repo>
bun .claude/tools/aidlc-utility.ts codekb-scope-diff --repo <repo> --compare <timestamp.md>
bun .claude/tools/aidlc-utility.ts codekb-scope-diff --repo <repo> --mint --paths src/payments/,src/billing/
bun .claude/tools/aidlc-utility.ts codekb-scope-diff --repo <repo> --check <timestamp.md>
```

reverse-engineering の再実行ガードです。codekb ストアは space レベルで、intent 間で共有されます。完全な再スキャンはストアを置き換え、焦点を絞ったスキャンは新しい知識を累積的にマージするため、stage は最初に確認します。

- **status モード**（デフォルト）は、ストアの `reverse-engineering-timestamp.md` の Scope of Analysis ブロックを読み、分析済みパスの内容 fingerprint を再計算します。判定は `NO_STORE`（初回スキャン）、`CURRENT`（分析済みパスに変化なし。再利用は安全）、`STALE`（分析済みパスが変化）、`UNVERIFIED`（計算可能な fingerprint がない。たとえば git の work tree でない）、`UNKNOWN_SCOPE`（ストアが scope 追跡より前のもの）、`SCANNED`（この stage の実行がすでにリポジトリをスキャンしてストアを公開した。stage が最後に開始、ジャンプ先となった、または変更を依頼されて以降、リンクの連鎖全体が記録されている。再利用も再スキャンも不要）です。
- **compare モード**（`--compare <incoming timestamp.md>`）は、今回の実行の scope がストアの scope を包含するかを答えます。`COVERS`、または `NARROWER` と、深いカバレッジとして主張されなくなる正確なパスとコンポーネントです。`COVERS` は焦点を絞ったマージの最後の安全策で、マージ後の scope がストアの検証済みカバレッジを保持したことを意味します。`kind: full` の scope はリポジトリルート（`./`）を含む必要があり、`NARROWER` の警告なしに full のストアを包含できるのは別の full の scope だけです。古い、または未検証の焦点を絞ったマージでは、以前の文章は保持され、検証できない分析済みパスは `shallow.paths` に降格されます。
- **mint モード**（`--mint --paths <a,b,...>`）は、architect が synthesis の時点で scope ブロックに貼り付ける fingerprint を表示します（git の work tree の外や pathspec が無効な場合は `unknown`）。
- **check モード**（`--check <timestamp.md>`）は、公開用に書かれた timestamp（ステージングされた候補など）を読み、`VALID` と、その scope ブロックの記録内容および fingerprint が現在のソースと一致するか（`current`、`stale`、`unknown`）を表示するか、`INVALID` とパーサの理由を表示します。ストアが不要なため、初回スキャンでも公開前に候補を確認できます。

構造化された形式には `--json` を追加します。使い方のエラーを除き、常に終了コード 0 で、判定は出力に含まれます。何も書き込まず、audit イベントも記録しません。例外が 1 つあります。比較するファイルが、アクティブな intent record の `inception/reverse-engineering/` にある、比較対象リポジトリの stage 自身の `scope-draft-<repo>.md` の場合、compare は判定にかかわらずそれを削除し、その旨を伝えます（"The scope draft has been removed."、`--json` では `"draft_removed": true`）。fingerprint は、分析済みパスに限定した一時 index に対する `git write-tree` で、隣に一時オブジェクトストアを持ちます。リポジトリ自身の `.git` には何も書き込まないため、harness のサンドボックスが `.git` を読み取り専用に保つ環境でも動作し、オブジェクトを残しません。ワークスペースルートがリポジトリルートの場合、スキャンが決して読まない AI-DLC 自身のファイルを除外します。`aidlc/` ワークスペース、harness ディレクトリ（`.claude/`、`.kiro/`、`.codex/`、`.cursor/`、`.opencode/`、`.aidlc/`）、`aidlc` という名前の agent、hook、skill と、`.github/` と `.agents/` の下に生成された stage の runner、インストール済み harness の projection が書き込むルートのすべてのファイル（`.gitignore`、`AGENTS.md`、`.mcp.json`、`.vscode/settings.json`、`opencode.json`、Cursor の `install.ts` など）、そして `aidlc.settings.json` と `aidlc.settings.local.json` です。そのため、AI-DLC の更新、設定変更、インストール内容の commit をしてもストアは `CURRENT` のままで、プロジェクト自身のファイルの変更だけが `STALE` にします。codekb/state の成果物が書き込まれても自分自身を無効化せずに、ソースの working-tree の内容を追跡します。履歴を書き換える rebase や squash に惑わされず、編集を元に戻せば元の fingerprint に戻ります。

### `aidlc-utility detect` - 読み取り専用のワークスペーススキャン

`bun .claude/tools/aidlc-utility.ts detect --json` は、ワークスペースのスキャン結果（プロジェクトの種類、言語、framework、ビルドシステム、宣言された git submodule とその初期化状態の `submodules` 配列）に加えて、解決した scopes ディレクトリと scope-grid のパス、`proposalPath`（composer が `validate-grid` の確認前にグリッドを書き込む、プロジェクト相対のファイル `aidlc/spaces/<space>/intents/.aidlc-engine/composer-proposal.json`。git の対象外）を表示します。純粋な読み取りです。composer は、現在の harness で scope のデータがどこにあるかを知るためにこれを実行します。

### `aidlc engine workspace reclassify` - 新規プロジェクトか既存コードか

`aidlc engine workspace reclassify --project-type <greenfield|brownfield> [--intent <slug>] [--space <name>] [--message <id>] [--then-rerun]` は、workflow の途中の `/aidlc --project-type` と、「このフォルダに今はコードがある」という質問への回答の裏側にあるコマンドです。フォルダを再スキャンし、種類を本人の指定として 1 回のロックされた書き込みで記録し、先に `WORKSPACE_RECLASSIFIED` として audit します。`next` が表示するステップは `--message <id>` を指定し、agent が、指定できるメッセージの id と時刻を参考に、種類を述べた人のメッセージの id を埋めます。engine は `config set` と同じようにそのメッセージを証明し、audit 行は `Message Id` として、その言葉を `Person Reply` として記録します。言葉のファイルは書きません。workflow 自体を動かすことはありません。Reverse Engineering を現在の stage の後ろに戻す場合は、次の `next` がそれを実行する redo ジャンプを指定します。完了またはアーカイブされた作業では、種類を記録し、plan はそのままにします。返答は workflow を継続する `done` directive です（同じリクエストで他のことも依頼された場合の `--then-rerun` では、同じ `next` を再実行する `print`）。あなたに伝えられることは、agent が次に話すステップとともに述べられます。新しい種類と見つかったもの、コードが存在する前に実行された stage とそのやり直し方、種類が変わる場合は元に戻す方法です。次にコードが文書化されることは、redo ジャンプの実行時に伝えられる（"Once you approve the code's documentation, we're back at Practices Discovery."）ため、同じ発言で Reverse Engineering のスキップを依頼した場合は、これを聞くことはありません。

### `aidlc-workspace-sync` - 宣言されたリポジトリ集合の clone と調整<a id="aidlc-workspace-sync-clone-and-reconcile-the-declared-repo-set"></a>

これは `/aidlc workspace-sync` コマンドではなく、**ツールの直接呼び出し**です。任意のリポジトリ一覧 `aidlc/repos.json`（または 2.12 より前のリリースがワークスペースルートに書いた `repos.json`。[Declaring the repo set](03-spaces-and-intents.md#declaring-the-repo-set-optional-manifest) を参照）に対して、複数リポジトリのワークスペースを調整します。

```bash
aidlc system workspace-sync [--force]
aidlc system workspace-sync --write-manifest
```

`--write-manifest` は、ここで見つかったリポジトリ（各子リポジトリ、またはワークスペース自体が唯一のコードリポジトリの場合は `"path": "."` としてのワークスペース）から、各 `origin` が指すアドレス（読み取るだけで変更しない）とともに、リポジトリ一覧を書き出します（ワークスペースにそのフォルダがあれば `aidlc/` に）。`repos.json` がすでに存在する場合は何も書き込みません。ただし、`intent add-repo` がワークスペースフォルダ自体（`"path": "."`）向けに作り、その後変更されていないものは例外で、ここで見つかったリポジトリが追加されます。origin のアドレスにあるユーザーやトークンは除外します。AI-DLC は、作業がリポジトリを記録するか teams が最初に選ばれたときに、stage の境界で clone ごとに 1 回、実行を提案します（Unit を 1 つずつビルドする場合、stage の中の Unit の最初のステップも境界です）。1 人が 1 つのリポジトリで行う作業には提案されません。`intent add-repo` がワークスペースフォルダ自体向けに作った `repos.json` は提案を妨げず、その場合はここで見つかったリポジトリを追加するかを尋ねます。

shell に `aidlc` コマンドがない場合（コピーしたプロジェクトや、チームメンバーのそのような clone）は、代わりに `bun .claude/tools/aidlc-workspace-sync.ts` を実行し、`.claude` は使用している harness フォルダに読み替えてください。

このツールは、生存している所有者を経過時間で刈り取ることのないワークスペースロックで調整処理を直列化し、clone と生成ファイルをステージングする前に読み取り専用の事前確認を行います。生成した出力は、置き換えなしのリンクと、同じファイルシステム内の可逆な改名でインストールします。ステージング中に `.gitignore` や `aidlc.code-workspace` が変わった場合、または plan の読み取り後に `repos.json` が変わった場合、sync は古い状態を適用したり編集を上書きしたりせず中止します。正常に置き換えられた以前の生成ファイルは、確認用に、無視対象の `.aidlc-workspace-sync-recovery-*` ディレクトリに残ります。中断された実行が残したステージングの `.aidlc-workspace-sync-txn-*` フォルダも無視対象で、削除できます。このツールは、`repos.json` で宣言されているがディスクにないリポジトリを、それぞれの `path` が示すフォルダに clone します（設定していれば `aidlc/repos.local.json` のあなたのパス。ワークスペース外のパスへの clone はそのフォルダの隣でステージングするため、別のドライブでも機能します。削除できなかった、または中断された実行が残した `.aidlc-workspace-sync-clone-<repo>-*` のステージングフォルダは 1 行で 1 回だけ示され、削除はあなたに任されます）。ワークスペースの `.gitignore` の管理ブロックを、checkout がワークスペース内にあるリポジトリごとに 1 つの `/{path}/` 行（ワークスペース自体は除く。さらに 2 つの自身のフォルダパターン）に書き換え、ルートと各リポジトリのフォルダを列挙する VSCode のマルチルートファイル `aidlc.code-workspace` を書き込みます。clone 元の `url` がないリポジトリはそのまま残し、`url` の追加方法を 1 行で示します（終了コード `2`。`repos.json` の `org` は読み取るが無視）。読み取られない `repos.local.json` の行は 1 回伝えられます。Copilot のプロジェクトでは、このファイルに VS Code の agent リクエスト上限 `"settings": { "chat.agent.maxRequests": 200 }` も含まれ、まだ settings がないファイルに 1 回追加されます。settings にすでにあるキーと値は保持されます（ファイルは書き換えられるため、コメントは残りません）。新しい clone では、宣言された `branch` を checkout します。すでにディスクにあるリポジトリは再 clone も切り替えもしません。そこでの不一致は助言にとどまります。

孤立した checkout（`repos.json` が名前でも `path` でも指定していない、独自の `.git` を持つ子フォルダ）は実行をブロックします。アクティブな兄弟の集合から取り除かれるのは、`--force` を渡し、かつ、ローカルにしかない状態がないことをツールが証明できる場合だけです。この証明は、設定可能な status のデフォルトを上書きし、未追跡と無視されたファイルとディレクトリ（空ディレクトリを含む）、隠れた index の状態、stash、ref と reflog、到達不能な Git オブジェクト、リンクされた worktree、submodule、LFS オブジェクトストアを含みます。キャッシュされたリモート追跡 ref を信用せず、実際の各リモートに問い合わせ、一致するオブジェクトグラフを分離した probe に fetch するため、広告されているが提供できない OID が削除を許可することはありません。ストレージやオブジェクトの alternates が checkout に依存するローカルリモートは、復元手段とは数えません。

ライブリモートの証明の後、checkout はトランザクションの隔離領域に移され、ローカルとライブリモートの完全な証明をもう一度受けます。隔離されたコピーは再帰的に削除せず、無視対象の `.aidlc-workspace-sync-recovery-*` ディレクトリに保持するため、すでにディレクトリを開いているプロセスが、証明と後片付けの間の遅れた書き込みを失うことはありません。保持された checkout と生成ファイルのバックアップを確認し、不要になったら復旧ディレクトリを手動で削除してください。少しでも不確かな点があれば、手動の確認のためにブロックします。終了コードは、`0` が完全に同期、`1` がブロックまたはエラー（稼働中のパスは変更なし）、`2` が同期したが助言の警告が残る（たとえば既存の checkout のブランチ不一致）です。

manifest は任意で、ディスクの状態を上書きすることはありません。intent の作成は引き続き実際に存在する兄弟リポジトリを自動検出するため、このツールは宣言された集合を再現して整えるだけです。`--doctor` にはこれに関する助言行が 3 つあります（未 commit の `aidlc/` record、`repos.json` とディスク上の状態のずれ、古くなった管理 `.gitignore` ブロック）。すべての助言行と同様に、doctor の終了コードを変えることはありません。

### plugin の状態

`/aidlc plugin list` は、インストール済みの plugin 名と、それぞれが有効かを表示します。`/aidlc plugin select [names]` が公開コマンドです。`select-plugins` はそのユーティリティの直接呼び出し形式で、`/aidlc select-plugins` コマンドではありません。`bun .claude/tools/aidlc-utility.ts select-plugins` は、現在の選択（`plugins` キーがなければ `all enabled (no selection)`）と、既知の plugin 名を表示します。カンマ区切りのリストを渡すと設定します。

```bash
bun .claude/tools/aidlc-utility.ts select-plugins test-pro
bun .claude/tools/aidlc-utility.ts select-plugins aidlc,test-pro
```

複数の harness がインストールされたプロジェクトでは、下記の `plugin sync` と同様に、`--harness-dir <dir>` で変更するインストールを指定します（`aidlc engine plugin select aidlc --harness-dir .kiro`）。指定がなければ、ネイティブの `aidlc` はそれを実行しているチャットのツールのインストールを変更し、自分の端末からは最初のもの（`.claude` があればそれ）を変更します。

このコマンドは名前を検証し、`.claude/tools/data/harness.json` を書き込み、新たに無効にした plugin がコアの stage ソースにマージした contribution を取り除き（構造的な追加は compose が書いた sidecar を使い、挿入された文章は番兵マーカーを使います。再び有効にすると、次の session 開始時に、Kiro CLI と opencode では plugin のフォルダを指定して `aidlc engine plugin sync --plugin-root <folder>` を実行したときに復元されます）、無効なノードを `enabled:false` とした完全なグラフを再コンパイルし、stage と scope の runner を刈り込み/再生成し、生成された scope と stage の表（orchestrator skill の隣の `tables.md`）を更新します。これらは 1 つのトランザクションで行われます。`aidlc` はコアで、省略すると、常時有効の Initialization の stage を除くコアの機能が無効になります。アクティブな workflow を取り残す変更（その scope や、plan の保留中の EXECUTE stage が、新しい選択で無効になる plugin の所有である）は、各依存を名指しして拒否されます。先に workflow を完了またはアーカイブするか（park した workflow も、再開時には plugin が必要です）、plugin を有効のままにしてください。基盤の plugin を外し、その上に作られた plugin を残すと、その plugin は一時停止します。リストは入力どおりに書き込まれ、その plugin もオフにするコマンドを添えた 1 行が 1 回だけ伝えられます。基盤がオフの間、その plugin が追加するものは何も実行されず、`plugin list` は `paused` と表示します。基盤をオンに戻すと、次の session 開始時に（Kiro CLI と opencode では、plugin のフォルダを指定して `aidlc engine plugin sync --plugin-root <folder>` を実行したときに）復帰します。基盤をオンにする select は、どの plugin かを 1 回伝えます。

`/aidlc plugin sync`（`aidlc engine plugin sync`）は、ホストの plugin 一覧にあるインストール済み plugin の compose hook を実行し、完了すると `plugin sync complete: <n> plugin(s)` を表示します。繰り返し実行しても安全です。基盤の plugin を先に compose し、次にその上に作られた plugin を compose します（plugin はコアと最大 1 つの基盤の上に作られ、基盤は manifest の `dependencies` に指定します）。基盤の上に compose できない plugin（未インストール、plugin のバージョン範囲外、別の plugin の上に作られている、基盤が 2 つ指定されている）、またはこのプロジェクトが範囲外の AI-DLC バージョンを必要とする plugin（`core@>=2.11.4` のような `core@<range>` の依存。プロジェクトが実行している AI-DLC のバージョンと照合）は保留されます。sync は完了行の後に理由を 1 行で 1 回伝え（session 開始時の sync は、その行をそのチャットで agent が次に話すステップのために保持します）、他の plugin をすべて compose して終了コード 0 で終了し、`--json` では `data.held` に列挙します。`aidlc engine plugin list` と doctor は、sync で compose されるまでその行を保持します。以前に compose された保留中の plugin はそのままです。2 回インストールされた plugin（再ビルド版の隣に古い `aidlc-<name>` のコピーがある）は再ビルド版から compose し、sync は実行のたびに古いコピーの削除コマンドを示す 1 行を表示し、`--json` では `data.superseded` に列挙します。session-start hook が自分の plugin だけを指定するホストでは、hook はまずその plugin のインストール済みの基盤を compose します。無効な項目を含む一覧や、`hooks/compose.ts` のない plugin ルートは、sync 全体を拒否して問題を示すため、中途半端に compose されることはありません。`--plugin-root <dir>` は、`AIDLC_PLUGIN_ROOT` と同様に、compose するインストール済み plugin を指定します。Kiro IDE のフォルダ投入型 hook は、plugin 自身のフォルダ `./.kiro/aidlc-plugins/<name>` を渡します。`--harness-dir <dir>` は、複数の harness がインストールされたプロジェクト向けに、`AIDLC_HARNESS_DIR` と同様に、compose 先の harness フォルダを指定します。Kiro CLI、Kiro IDE、Cursor、Copilot、opencode はインストール済み plugin の一覧を持たないため、plugin フォルダなしの sync はそこでは何も compose せず、プロジェクトで compose 済みの plugin ごとのコマンドを示します。

```text
$ aidlc engine plugin sync
Kiro CLI doesn't tell AI-DLC which plugins you have, so nothing was updated. Run this once for each plugin, with the folder that plugin is in: `aidlc engine plugin sync --plugin-root <test-pro's folder>`.
```

プロジェクトで別の harness が先に来る場合（たとえば `.kiro` の隣に `.claude` フォルダがある）、ネイティブの `aidlc` はそちらに compose するため、コマンドは harness も指定します: `aidlc engine plugin sync --harness-dir .kiro --plugin-root <test-pro's folder>`。

そこで sync を案内するすべての行（この行、あなたが変更したファイルが原因で拒否された sync、doctor の composed-surface と uncompiled-stage の修正案内）は同じコマンドを示し、行が把握している場合は plugin の実際のフォルダを入れます。ネイティブの Claude Code プロジェクトで、Claude Code にまだ plugin レジストリ（`~/.claude/plugins/installed_plugins.json`）がない段階では、プロジェクトに compose 済みの plugin がない間は sync は `no installed plugins; nothing to sync` と述べ、1 つでもあると `host inventory unavailable; run sync through an installed plugin's host hook` と述べます。engine の再インストールやアップグレードのたびに再実行してください。新しい `dist/<harness>/` をコピーすると、同梱のグラフとコアの stage ソースが復元されるため、以前に compose した plugin のグラフ項目と contribution のマージを再適用する必要があります。plugin の SessionStart hook を持つホスト（Claude、Codex、Cursor、Kiro IDE）は、次の session 開始時にも自己修復します。Kiro CLI では明示的な sync が必要です。

`/aidlc plugin validate [path]` と `/aidlc plugin build <harness> [outDir]` は、同梱の単体オーサリングツールをトップレベル CLI から公開します。validate のデフォルトは現在のディレクトリです。build の plugin ルートのデフォルトも現在のディレクトリです。別の場所から呼び出す場合は `--plugin-root <path>` を渡します。どちらも `--json` を受け付けます。基盤の上に作られた plugin の validate には、その基盤の自分の checkout を指定する `--with <base-root>` を使います。これにより、基盤の agent が主導する stage は、未確認と報告される代わりに確認されます。

端末からは、`aidlc plugin test [path] --install <project-root>`（copy チャネルでは `bun .claude/tools/aidlc.ts plugin test ...`）で同梱の compose テストを実行できます。`[path]`（デフォルトは現在のディレクトリ）の plugin を、`--install` が指定するプロジェクトの使い捨てコピーに compose し、compose の欠落、グラフの失敗、2 回目の compose でのファイル変更があると `1` で終了します。プロジェクト自体は変更されません。そのプロジェクトに複数の harness がある場合は `--harness <name>`、基盤の上に作られた plugin には `--with <base-root>`、1 つの結果オブジェクトが欲しい場合は `--json` を渡します。

### `aidlc-utility recompose` - 進行中の plan の切り替え

`aidlc engine recompose [--skip <slug,...>] [--add <slug,...>] [--sensors <on|off>] [--learnings <on|off>] [--summary-confirmation <on|off>] [--collaborators <on|off>] [--review <adversarial|advisory|none>] [--message <id>] [--reason <text>]` は、稼働中の state ファイル上で、カーソルより先にある PENDING の stage の plan の接尾辞を切り替えます。2 つのフラグはカンマ区切りのリストを受け付け、繰り返し指定できます。すべての指定は蓄積され、重複する slug は 1 回と数えます。少なくとも 1 つの切り替えを指定し、リストが空ならフラグは省略します。値のないフラグ、空の値、空の CSV 要素、不明なフラグ、余分な位置引数は使い方のエラーで、切り替えは適用されません。設定フラグは、切り替えと一緒に承認された設定を運びます。同じ state の書き込みで適用され、`RECOMPOSED` の後に `CEREMONY_SET` や `REVIEW_CLASS_CHANGED` の行が続くため、1 回の承認で plan が中途半端に変わることはありません。承認した人のメッセージを `--message <id>` で指定すると、engine がそのメッセージを証明した時点で、`config set` と同様に設定は `set by you` となります。設定だけの変更は `config set` を使います。`--reason <text>` は、plan が変わった理由を `RECOMPOSED` 行に記録します。ジャンプがスキップされた stage を plan に戻すとき、engine がこれを渡します。完了した作業（`Status: Completed`）では何も変更しません。拒否は、依頼された stage を最後の stage の後に実行する plan を示し、そのいずれかに切り替える（`/aidlc --scope <plan>`）と、そこで作業が再開します。

```bash
# Equivalent ways to skip both stages after approval:
aidlc engine recompose --skip market-research --skip team-formation
aidlc engine recompose --skip=market-research,team-formation

# Add both pending stages back:
aidlc engine recompose --add market-research --add team-formation
```

`mvp` plan を実行中で Feasibility が進行中の作業では、Rough Mockups だけをスキップすることは、Refined Mockups がその出力を必要とするため拒否されます。両方のスキップは通り、両方を追加し直せば元に戻ります。

```text
$ aidlc engine recompose --skip rough-mockups
{"error":"Recompose rejected by the strict validator:\n  - Stage \"refined-mockups\" requires artifact \"wireframes\" whose producer(s) [rough-mockups] are not on the \"recomposed mvp\" path. Strict (recompose) mode rejects a starved required input.\n  - Stage \"refined-mockups\" requires artifact \"user-flow\" whose producer(s) [rough-mockups] are not on the \"recomposed mvp\" path. Strict (recompose) mode rejects a starved required input.\nTo make the change, also add a stage that produces what is missing, or also skip the stage that needs it."}
$ aidlc engine recompose --skip rough-mockups,refined-mockups
Recomposed: 2 skipped (rough-mockups, refined-mockups), 0 added (none)
Stages in scope: 20
Completed: 4/20
$ aidlc engine recompose --add rough-mockups,refined-mockups
Recomposed: 0 skipped (none), 2 added (rough-mockups, refined-mockups)
Stages in scope: 22
Completed: 4/22
```

audit ロックの下で実行され、残りの stage から必須の入力を奪う切り替えを拒否します。ただし `/aidlc --skip` であなたが指定したスキップは例外で、その後、それを読む stage は手元にあるもので実行されます（また、完了済み/進行中の stage の切り替え、カーソルより後ろの stage（例外は Construction の開始前の Reverse Engineering で、`next` がまだ戻って実行する間はスキップでき、既存コードでは戻すこともできます。plan がスキップする stage を作業が通過したばかりで、その後がまだ何も開始していない場合も同様です。たとえば Requirements Analysis の承認直後の User Stories は戻すことができ、`next` は戻ってそれを実行します）、Construction の最初の EXECUTE stage（保護された stage ルーティングの基準点）をどちらの方向にも動かす切り替え、Status が Running でない workflow に対する recompose、autonomous の Construction で、あなたの依頼が記録されていない recompose や `AIDLC_UNATTENDED=1` で実行された recompose も拒否します。この最後の拒否は、各 Bolt で承認のために停止する方式に切り替える `aidlc-bolt.ts set-autonomy --mode gated` を示します）。派生する state フィールドを再構築し、`RECOMPOSED` を発行します。stage の各拒否は、代わりにできることを示します。その stage へ、またはそれを越えてジャンプする、`/aidlc --stage <slug> --single` で単独実行する、欠けている入力に関わる stage を追加またはスキップする、その stage を実行またはスキップする scope に変更する、などです。直接入力するのではなく、`/aidlc --skip <slug>`、`/aidlc --add <slug>`、スキップされた stage へのジャンプ、workflow 途中の `/aidlc compose` を通じて到達します。`/aidlc compose` の質問がまだ開いている間にその場で承認した変更では、出力の最後に agent 向けの行がもう 1 つ付きます。`next` を実行して、作業が同じターンで続くようにするものです。

この作業がスキップした stage を、AI-DLC が示す取り消し方法、または後で自分の言葉で戻すことも拒否されません。その stage は、スキップ前の plan の状態で判定されます。

その場でスキップした stage（スキップ時にすでに開始していたため、skipped と表示される）は、`/aidlc --add <slug>` や自分の言葉で追加し直すと plan に戻り、次に実行されます。対象は、Construction が開始していない間の既存コードに対する Reverse Engineering（その後、作業は元いた stage に戻ります）と、作業がその次の stage に入ったばかりの間の他の stage です。作業がさらに進むと、追加は拒否され、その stage を単独で実行する方法 `/aidlc --stage <slug> --single` が示されます。

### `aidlc engine scope save` - plan を scope として保存する<a id="aidlc-engine-scope-save-keep-a-plan-as-a-scope"></a>

`aidlc engine scope save --name <name> [--keywords <word,...>] [--intent <slug>] [--space <name>]` は、選択した作業の現在の plan を再利用可能な scope として保存します。plan が実行する stage、その depth、Guard Policy、5 つの ceremony 設定（sensors、learnings、summary confirmation、plan approval、collaborators）、レビューレベルを永続的な record `aidlc/scopes/<name>.md` に書き込んでからコンパイルするため、この harness では `/aidlc --scope <name>` がすぐに使えます。他の harness は次の `graph compile` で取り込みます。実行中の作業はそのままです。別の plan がすでに持つヒントは依頼どおりに保存され、その plan を示す 1 行が付きます。"save this plan as quick-fix" と言うと conductor がこれを実行します。compose gate で **Approve and save as scope** を選ぶと、作業の作成の一部として同じ保存を実行し（`--save-as`）、キーワードも指定した場合は代わりに作成の直後に実行します。

たとえば、`mvp` plan を実行中の作業では次のようになります。

```text
$ aidlc engine scope save --name quick-fix
Saved as scope quick-fix (20 stages, sensors on, learnings on, summary confirmation on, reviews adversarial).
Next time: /aidlc --scope quick-fix "<what to build>"
```

名前は小文字の英字、数字、単独のハイフンで、英字で始まり、最大 40 文字で、既存の scope 名であってはなりません。`--keywords` は、リクエストの言葉から scope を推測できるようにします。各キーワードは英字、数字、ハイフンからなる 1 語で、`validate-grid --keywords` と同様に、他の scope が持つキーワードと照合されます。指定がなければ scope は `keywords: []` となり、名前でのみ解決されます。greenfield の実行で reverse-engineering がスキップされたことは保存されないため、この scope は引き続き既存のコードベースを reverse-engineering します。`SCOPE_SAVED` を発行します。subagent は実行できません。

### 独自の stage 変更を持つ workflow の作成（`--skip` / `--add`）

`next --scope <scope> --skip <slug,...> --add <slug,...> -- "<description>"` は、この作業に限って stage を外したり追加したりして、`<scope>` 上の workflow を作成します。conductor は custom の compose された plan にこれを渡し、あなたが入力することもできます。plan を指定しないリクエストと一緒に入力した場合、plan の質問ではそれらはあなたのものになります。Go ahead は提案された plan をそれらを含めて作成し、リストから別の plan を選んだ場合も同様です（その plan がすでに除外または実行している stage の指定は、その plan では適用されません）。Tailor a plan はそれらを composer に渡すため、表示される plan にはそれらが含まれます。各 slug は stage を指定する必要があります。initialization の stage、両方のリストにある stage、scope がすでに行っている変更（scope がスキップする stage の `--skip`）は、何かが作成される前に拒否されます。作業の state は `Plan: <name>`（conductor が composer の提案する名前を渡す `--plan-name <name>`。小文字の英字、数字、ハイフン。指定がなければ `tailored plan`）を記録し、scope ファイルは書きません。**Approve and save as scope** で conductor が渡す `--save-as <name>` を付けると、作成時にその名前の scope としても plan を保存します（[`scope save`](#aidlc-engine-scope-save-keep-a-plan-as-a-scope) と同じ保存）。使用済み、または scope 名にできない名前は、何かが作成される前に拒否されます。実行中の workflow では、`/aidlc --skip <slug,...>` と `/aidlc --add <slug,...>` が、承認の質問なしに（stage をあなたが指定したため）`recompose` を通じて残りの stage を直ちに変更し、何が変わったかと戻し方を 1 行で伝えます。同じコマンドで入力した scope や設定は先に適用されます。指定した stage がすでに開始している場合（進行中、変更依頼後の改訂中、自身の承認の質問で待機中）は、どの種類の stage でもその場でスキップされ、作業は先に進むか、plan の最後の stage だった場合は終了します（戻し方は、`/aidlc --stage <slug> --single` で単独実行すること）。同じメッセージで開いている gate に対して入力した承認も記録されるため、両方が 1 回で行われます（複数の stage を挙げた質問で "skip Functional Design and approve the rest" と答えると、スキップしていないものをまとめて承認します）。Construction が Unit を 1 つずつ実行している間は、Unit が現在いるステップは、あなたの言葉に応じて、その Unit だけ、またはここから先のすべての Unit についてスキップされます（Unit を指定しないスキップは、ここから先のすべての Unit が対象）。1 つの Unit の場合の戻し方は `/aidlc --stage <slug> --unit <unit>` で、コードのステップをスキップした Unit にはチェックポイントがありません。すべての Unit を自分で作業するチームのメイン checkout は、同じようにスキップを解釈します。Unit の巡回の後のステップや、Build and Test のような巡回後の stage は、すべての Unit について plan から外れます。作業が通過したばかりの stage を追加し（"Approve, and add User Stories next" は先に承認として記録されます）、その後がまだ何も開始していなければ、追加が先の場合と同様に、戻されて次に実行されます。plan が受け付けられない切り替えは、代わりにできることを示して拒否されます。

スキップ後、その 1 行が示す取り消し方法は、作業が変更で指定した最も早い stage を過ぎるまで（追加した stage の場合はその stage が開始するまで）、plan のその後に何もない場合は作業が完了するまで有効で、行はどちらかを伝えます。その行が後の stage も挙げる場合、それらが通常使う文書を持つスキップ対象の stage を挙げ、代わりに手元にあるもので作業すると述べます。Construction が Unit を 1 つずつ実行している間、すべての Unit について plan から外した Unit の巡回のステップは、すべての Unit が通過するまで作業が巡回にとどまるため、巡回後の最初の stage が開始するまで有効です。作業がまだ実行する必要のある Reverse Engineering は、最初の Construction の stage が開始するまで有効です。それ以降、スキップした stage は `/aidlc --stage <slug> --single` で単独実行します。直前の stage の開いている gate で入力したスキップは、この方法だけを示します。通常同じ返答がその gate を承認し、作業が直ちにそれを通過するためです。

`--depth` と `--test-strategy` は、正確に `minimal`、`standard`、`comprehensive` を受け付けます。`next` は、他の値をコマンドを示す前に拒否します。

### `aidlc-graph ars` - 決定的な ARS スコアリング

`bun .claude/tools/aidlc-graph.ts ars --iae <s> --csu <s> --ve <s> --r <s> --ua <s> [--completed <csv>] [--project-type <t>] [--method <codekb|fallback>]` は、adaptive composer の Autonomy Risk Score の算術を計算します。帯ラベル付きの加重合成値、LOW/MED/HIGH の要素帯、同梱のコスト事前値に対する stage ごとの期待値スクリーン、グリッドの差分数による最も近い標準 scope、markdown に描画済みの 2 つの gate の表です。重み、帯の境界、stage のコスト事前値、EV のしきい値といったすべての定数は `tools/data/ars-priors.json` から読むため、同じ 5 つのスコアは常に同じ数値になります。composer は証拠から要素を採点し、掛け算をする代わりにこの出力をコピーします。ファイルに名前のない plugin の stage は、自身の `ars:` frontmatter ブロックからスクリーニングされる（両方ある場合はファイルが優先）か、`no-prior` の行になります。各行の `priorSource` がどちらかを示します（`shipped`、`stage`、`null`）。`--completed`（カンマ区切りの slug）は、すでに EXECUTE として実行された stage を派生グリッドに残します。`--project-type brownfield|greenfield` は、コンパイル済みの `condition:` が別の種類のプロジェクトに限定する stage を除外します（現在は brownfield 専用の Reverse Engineering）。Reverse Engineering は CSU ではなくプロジェクトの種類で決まります。既存コードでは実行され、`--project-type` がなくても実行され（作成は新規プロジェクトからは除外します）、stage 自体が、再スキャンの前に以前のスキャンが残したコードマップを確認します。`--method` は composer の構造的証拠の出所を指定します。tailored plan の compose 中は 5 つのスコアと method が保持され、plan の作成が最初の audit 項目に書き込みます（`WORKFLOW_STARTED`: `ARS Scores`、`ARS Method`）。`codekb` と `fallback` 以外は終了コード 1 です。JSON の結果は stdout に出ます。範囲外のスコア、不明な stage の slug、事前値スキーマの違反は終了コード 1 で、黙ってフォールバックすることはありません。合成値は gate にいる人向けの助言用の指標であり、決定的な処理がこれでルーティングすることはありません。

```bash
bun .claude/tools/aidlc-graph.ts ars --iae 0.55 --csu 0.75 --ve 0.65 --r 0.50 --ua 0.55
bun .claude/tools/aidlc-graph.ts ars --iae 0.30 --csu 0.80 --ve 0.40 --r 0.20 --ua 0.10 \
  --project-type greenfield --completed intent-capture,scope-definition
```

### `aidlc-graph validate-grid` - 任意のグリッドの依存関係チェック

`bun .claude/tools/aidlc-graph.ts validate-grid [--proposal <path>] [--strict] [--project-type <t>] [--keywords <csv>] [--guard-policy <strict|relaxed|off>] [--report] [--matched <stock-scope> | --custom]` は、任意の `{"<stage>": "EXECUTE"|"SKIP"}` の JSON グリッドを検証します。`--proposal` がなければ composer の提案ファイル（`detect --json` が表示する `proposalPath`）を読みます。提案は、コンパイル済みのすべての stage をちょうど 1 回ずつ指定する必要があります。欠けた stage、不明な stage、無効な action はエラーです。緩いモードは `validate-scope` と同じです（経路外の必須の生成元は助言）。`--strict` はそれを強く拒否します（recompose の姿勢）。`--keywords` は、付与する各キーワードを既存の scope がすでに持つキーワードと照合します。共有されるものは、他の plan を示す助言（`The hint "bug" is also bugfix's; the plan proposal lists it under both.`）となり、グリッドは引き続き検証を通ります（composer はキーワードが付与される場合に gate の前にこれを実行し、`scope save --keywords` はヒントを保存して同じ行を表示します）。`--guard-policy`（または `stages` の隣の `guardPolicy` メンバー。廃止された `--change-control` フラグと `changeControl` メンバーも引き続き解決されます）は、composer が提案する Guard Policy の値を確認します。`strict`、`relaxed`、`off` 以外はエラー、memory layer が `Mode: strict` の場合の `relaxed` や `off` の提案はそのファイルを示して拒否され、受理した値は `guard_policy` と `change_control` の両方として返されます。`stages` の隣の `scopeSettings` メンバーは composer の 6 つの scope 設定を確認します。`sensors`、`learnings`、`summary_confirmation`、`plan_approval`、`collaborators`（それぞれ `on` か `off`）と `review_cap`（`adversarial`、`advisory`、`none`）をちょうど指定する必要があります。不明なキー、欠けたキー、他の語はエラーです。受理した値は `scope_settings` として返され、`summary.off` はオフになるものを列挙します。`--matched <stock-scope>` か `--custom` は、front/report の提案に対する composer のルートを指定します。どちらも `scopeSettings` と Guard Policy が必要で、どちらも scope ファイルは書きません。`--matched` は、その標準 scope と異なるグリッドと、そのデフォルトより低い Guard Policy を拒否します（より厳しい値は作成時に適用されます）。他の設定は異なっていてもかまいませんが、plan が実行される scope でオンの plan approval をオフにすることはできません（オフにできるのは人だけで、gate で自分の言葉で行います）。成功すると `routing`、`matched_scope`、`creation_settings`（作成時にこの作業に適用される型付きの変更。例: `{"learnings": "off", "review": "adversarial"}`）が返されます。`--custom` は plan を実行する標準 scope を選びます。Guard Policy のデフォルトが提案の値以下（`strict` ならどれでも可）で、gate に表示されないものを何も追加しない（walking skeleton がなく、plan の depth 以外の test strategy がない）最も近いものです。`--project-type greenfield` では、条件を満たすものがあれば、`existing_code: true` と印の付いた scope（`bugfix`、`refactor`、`security-patch` は印付きで出荷）より新規作業向けのものを優先します。成功すると `routing`、`base_scope`、`plan_changes`（その scope のグリッドを plan に変える `skip` と `add` の stage リスト）、その scope に対する `creation_settings`、提案の `depth` メンバーがその scope と異なる場合の `creation_depth` が返されます。`depth` メンバー（`minimal`、`standard`、`comprehensive`）が必須で、デフォルトがそれ以下の標準 scope がない Guard Policy と、initialization の stage をスキップする plan を拒否します。front compose の間は、`--matched` や `--custom` の実行が成功すると、compose ステップが開いたリクエスト向けに、その plan を `creation_depth`、`creation_settings`、その scope のデフォルトより上の Guard Policy とともに保持するため、custom plan を承認すると、gate に表示された stage、depth、設定が作成されます。`--matched` なしの実行はすべて `custom_start`（custom plan の出発点となる `guard_policy` と `scope_settings`。plan がどの標準 scope 上で実行されても `classic` scope のもの。`classic` が有効な scope でない場合は省略）も返します。すべての実行は `matched_start`（matched plan が持つ標準 scope、つまり `--matched` が指定するもの、なければ最も近いものの `depth`、`guard_policy`、`scope_settings`）も返すため、composer は scope ファイルではなく validator からそれらを取得します。kill switch（設定または記録された `AIDLC_DISABLE_*`）がこのマシンで強制的にオフにする `on` の ceremony にも、助言が付きます。scope は `on` を保存しますが、その ceremony は実行されないためです。結果には `nearest_stock` も含まれます。graph/plugin が作成したすべての標準 scope を、提案とのグリッド距離順に並べたもの（`{scope, diff, differs}` の昇順。composer が作成した scope は除く）なので、composer の matched か custom かの判定は LLM の数え直しではなく validator の数値になります。`--report` は、code-findings レポート向けの composer の実行です。`nearest_stock` は `bugfix` と `security-patch` だけを順位付けし、`--custom` はその 2 つから基準を選び、他の scope を指定した `--matched` はエラーになります。そのため、レポートがたまたま近いグリッドを持つ軽い scope（reviewer も plan approval もない `express` など）に落ちることはありません。人がレポート向けの scope を自分で指定した場合、composer は `--report` なしで実行するため、その選択が有効になります。

`summary` は plan が実行する stage と承認 gate を数えます。`shown` の件数（Initialization より後の stage）は、人が読むすべての行で使う数です。`--project-type greenfield` では、新規プロジェクトで作成がスキップする Reverse Engineering を除外するため、plan の提示が示す件数は作成が表示する件数と一致します。`--custom` の実行が成功すると、plan が基準の標準 scope が実行する stage を落とす場合（作成が skipped として記録する stage。作成がスキップする新規プロジェクトでは Reverse Engineering は除外）、または独自の変更で、その scope が除外していない必須の入力を持たないまま残る stage がある場合に、`skipped_inputs` が追加されます。スキップされた各 stage の名前と、その出力を使う残りの stage（使う stage がなければ空）です（`[{"stage": "Units Generation", "used_by": ["Contract Design", "Functional Design", "Code Generation"]}, {"stage": "Deployment Execution", "used_by": []}]`）。plan の提示はこれを 1 行で 1 回伝えます。標準 scope 自体がもともと生成しない入力は、助言のみにとどまります。

### `aidlc-sensor` — Sensor の確認と発火

Sensor は、stage の出力への `Write` や `Edit` のたびに実行される決定的なチェックです（[Rules and the Learning Loop](09-rules-and-the-learning-loop.md) と reference の [Sensor System](../../docs/reference/07-sensor-system.md) を参照）。PostToolUse hook が自動で発火させます。このツールでは、一覧表示、説明の表示、手動での発火ができます。

Sensors ceremony が `off` の場合、hook による自動 dispatch と blocking-sensor の gate チェックはスキップされます。hook はインストールされたままで、明示的な `fire` はここで説明する診断を引き続き実行します。

| サブコマンド | 内容 |
|------------|--------------|
| `list` | framework のすべての Sensor（`id`、`kind`、`description`）をアルファベット順に表示 |
| `describe <id>` | 1 つの Sensor の完全な manifest（コマンド、デフォルトの severity、`matches` の glob、timeout）を表示 |
| `fire <id> --stage <slug> --output-path <path>` | ファイルに対して Sensor を実行し、`SENSOR_FIRED` 行と対になる結果の行を発行 |

手動の発火は `SENSOR_FIRED` の audit 行を発行し、続いて終端の行を必ず 1 つ発行します。`SENSOR_PASSED`、`SENSOR_FAILED`、`SENSOR_COULD_NOT_RUN`（チェックのスクリプトがクラッシュした、開始できなかった、判定を出力しなかった）、`SENSOR_BUDGET_OVERRIDE` のいずれかで、その後に簡潔な JSON の判定行が続きます。失敗すると、`<record>/.aidlc-engine/sensors/<stage>/`（intent の record dir 内）に詳細ファイルを書きます。sensor の結果がどうであれ、fire コマンドは終了コード 0 で終わります。Sensors が `on` の場合、gate への進入は別途 `blocking` の binding を強制し、検証された合格を必要とします。指摘、利用できないツール、実行できなかったチェック、dispatcher のエラー、不正な判定、タイムアウトはすべて停止させます。対話的な override は、別途記録される `Fix findings` / `Override blocking sensors` の判断であり、続いて人に裏付けられた正確な回答と、`--override-blocking-sensors --user-input "Override blocking sensors"` を使った再試行が行われます。autonomous モードでは override できません。書き込みで発火した結果は助言のままです。framework に同梱される 6 つの Sensor は `claim-sources`、`required-sections`、`upstream-coverage`、`traceability`、`linter`、`type-check` です。

```
bun .claude/tools/aidlc-sensor.ts list
bun .claude/tools/aidlc-sensor.ts describe required-sections
bun .claude/tools/aidlc-sensor.ts fire required-sections \
  --stage requirements-analysis \
  --output-path aidlc/spaces/default/intents/<YYMMDD>-<label>/inception/requirements-analysis/requirements.md
```

### `aidlc-learnings` — learning-gate ツール

これは section 13 の learnings ステップの決定的な半分です。stage の完了メッセージの後、承認の質問の前に、その stage であなたが agent を訂正した場合、orchestrator はこれを使って各訂正についての質問を表示し、次にあなたが残すもの（および質問なしに残すよう依頼したメモ）を永続化します。通常は直接呼び出すことはありません（orchestrator が自身の質問の前後で両方のステップを進めます）が、発行する audit 行を理解できるようにここに記載します。質問は [Rules and the Learning Loop](09-rules-and-the-learning-loop.md) に示されています。

Learnings ceremony が `off` の場合、workflow はこれらのステップを自動で呼び出さず、diary と learning gate を省略します。

| サブコマンド | 内容 |
|------------|--------------|
| `surface --slug <stage-slug> [--correction <your change> \| --correction-file <file>]...` | agent があなたの言葉から読み取った訂正ごとに、"You asked me to <it>. Keep that for next time?" という質問を `Yes, for this project`、`Yes, for the team`、`No` とともに表示し（訂正がなければ質問なし）、選択を書き込む `selections_file`（作業ごとに 1 つ、その record 内）を示す。stage の `memory.md` diary は件数を数えるだけで、提示しない。読み取り専用 |
| `persist --slug <stage-slug> --selections-json <selections_file>` | 確定した learning（確定した learning は practice）を `aidlc/spaces/<active-space>/memory/project.md` / `team.md` に書き込み（Sensor を紐づける learning の場合は、project 階層の Sensor の雛形を作って紐づけ）、`RULE_LEARNED` / `SENSOR_PROPOSED` を発行する。`surface` がその選択の作業向けに指定した `selections_file` だけを読み、他のパスは拒否する |

確定した learning は、現在の workflow の次の該当 stage（rule ファイルは各 stage の配信前に読み直されます）と、以降のすべての workflow で agent に届きます。新しい Sensor は次の stage-graph のコンパイルで紐づきます。

`surface` は、マシンローカルの `runtime-graph.json` がコンパイル済みならそこから diary の場所を特定し、未コンパイルなら同じパスを自分で割り出します。これは workflow の最初の gate では通常の状態で、新しい clone もこの状態です。その場合、グラフを再構築する `aidlc engine runtime compile` を示すメモを stderr に出力します。stdout の出力には影響しません。

### `aidlc-runtime` — runtime graph を読む

runtime graph（intent の record dir の `runtime-graph.json`）は、この workflow で実際に起こったことのデータプレーンの記録です。どの stage が実行されたか、各 `memory.md` diary がどれだけ埋まったか、どの Sensor が発火し、何を返したかを記録します。構造を表す `stage-graph.json` の実行時版です。framework は各 stage の遷移後に再コンパイルします。このツールではコンパイルを起動したり、1 つの stage の行を読んだりできます。

| サブコマンド | 内容 |
|------------|--------------|
| `compile` | `audit/` の shard と stage ごとの `memory.md` ファイルを走査して `runtime-graph.json` を書き換える。遷移のたびに hook が自動で発火 |
| `read <stage-slug>` | `runtime-graph.json` から 1 つの stage の行（タイムスタンプ、agent、memory の内訳、Sensor の発火、結果）を表示 |
| `summary [--json]` | グラフ全体の決定的な集計（stage/phase の結果の件数、memory の項目数、Sensor の 5 状態の件数、取得した learning、workflow の所要時間）を表示。読み取り専用の session skill が読むデータソース |

```
bun .claude/tools/aidlc-runtime.ts read requirements-analysis
```

`runtime-graph.json` は gitignore の対象です。成果物の形は [Artifacts Reference](14-artifacts-reference.md) を、完全なスキーマは reference の [Runtime Graph](../../docs/reference/13-runtime-graph.md) の章を参照してください。

### `aidlc attest` — commit の出所

「この commit の変更は、どのレビュー済みの作業単位が持つのか、commit された内容は reviewer が承認したものと今も一致するのか」に答えます。帰属は commit された内容、つまり `audit/` の shard のレビューレシートと commit された `reviewed-source-*.tsv` の証拠ファイルだけから導かれ、あなたの checkout ではなく git のツリーから読み取ります。そのため、hook、commit メッセージの trailer、push した ref がなくても、通常の手動の `git commit` で、どの clone でも機能し、同じ commit は常に同じように解決されます。

| サブコマンド | 内容 |
|------------|--------------|
| `resolve [<commit>]` | 読み取り専用。commit の first-parent の差分（デフォルトは `HEAD`）をレビュー済みの Unit に帰属させ、変更された各パスを分類する: `verified`（commit された内容がレビュー済みの内容と一致）、`drifted`（レビュー済みだがその後編集された）、`unattested`（どの Unit も主張していない）、`unverifiable`（証拠の欠落、改ざん、または gitignore されたローカルのスナップショットにしかない。fail closed）、`indeterminate`（レシートが曖昧。fail closed）、`excluded`（framework の shell/record のパス。範囲の base ツリーにすでに確立されている harness の shell であり、変更で導入された manifest やあなたの checkout にだけインストールされた shell ではない）。stdout に JSON レポート。位置引数のフラグ形式として `--commit <rev>` も受け付ける |
| `resolve --diff <base>..<head>` | 任意の範囲に同じ分類を適用（`...` は merge-base を使い、merge request の意味に一致） |
| `resolve … --fail-on drifted,unattested,unverifiable,indeterminate` | いずれかのパスが指定した状態に一致すると終了コード 3（gate 形式）。4 つの任意の部分集合を受け付ける。**未検証のパスを通すつもりがない限り、4 つすべてを指定する**。`unverifiable` を省くと、レビュー済みの内容を何も確認できなかったパスが通る |
| `resolve … --record-ref <ref>` | テスト対象の commit ではなく、`<ref>` のツリーからレシートと証拠を読む。変更が書き込めない ref（保護ブランチ、record 専用の ref）を指定すれば、変更が自分の承認を用意できない |
| `resolve … --require-trust <level>` | レポート自身の根拠が `informational` \| `reproducible` \| `independent` \| `signed` に達しなければ終了コード 3（`signed` は、判定が依拠するすべての入力、つまり依拠する各レシートの audit shard と、それが選ぶ証拠ファイルが、署名付き commit で届いたことを意味する）。すべてのレポートは、達成したレベルと理由を示す `trust` オブジェクトを持つ |
| `anchor [--commit <rev>]` | commit がレビュー済みの主張を取り込んだことを記録する `SOURCE_COMMITTED` の audit 行を追記する。付加情報のみで、`resolve` は anchor を読まないため、anchor のない手動 commit は何も失わない。デフォルトは明示的な実行。session 開始時に最近の commit もまとめて処理するには `AIDLC_SESSION_ANCHOR=1` を設定する |
| `anchor --reconcile [--max-commits <n>]` | first-parent の履歴（デフォルト 100 commit）を走査し、帰属できる commit の anchor を後から補う。anchor 済みの commit と swarm がマージした commit はスキップし、帰属できないものは報告する |

```
# Gate a branch: three-dot (merge-base) range, all four failable statuses,
# receipts read from a ref the branch cannot write
bun .claude/tools/aidlc-attest.ts resolve --diff origin/main...HEAD \
  --record-ref origin/aidlc-records --require-trust independent \
  --fail-on drifted,unattested,unverifiable,indeterminate
```

このレシピの成否を分ける点が 3 つあります。`...`（ドット 3 つ）を使ってください。`origin/main..HEAD` は*先端*同士を比較するため、分岐点の後に `origin/main` に入ったものがすべてこのブランチの変更として現れ、誤って失敗します。十分な履歴を fetch してください。浅い checkout（`actions/checkout` のデフォルトは深さ 1）には境界の親 commit がなく、`resolve` はツリー全体を黙って分類する代わりにエラーとして報告します。`fetch-depth: 0` を設定してください。そして、*報告*するのか*強制*するのかを意識的に決めてください。`--record-ref` がなければ、自分のレシートを書き込む変更は自分自身を検証できます。レポートはそれを述べます（`trust.level: reproducible`）が、防ぎはしません。2 つの trust フラグを両方外せば、正直な情報提供目的のレポートが得られます。

2 つの動詞はどちらも `--repo <name>`（複数リポジトリの intent）、`--space <name>`、`--intent <dir>` を受け付けます。各動詞は、もう一方のフラグを無視せず拒否します。脅威モデル、trust の段階、状態の意味は、reference の [Commit Provenance](../../docs/reference/20-commit-provenance.md) の章を参照してください。

### Session skill — workflow についての報告

3 つの読み取り専用の skill は、`aidlc engine runtime summary` の内容を読みやすい出力にまとめて提示します。コマンドのように入力します。

| Skill | 内容 |
|-------|--------------|
| `/aidlc-session-cost` | 決定的なコストのビュー（所要時間、stage の結果、memory、Sensor、learning）。端末のみ |
| `/aidlc-replay` | 非同期レビュー向けの読みやすい session の物語。端末のみ |
| `/aidlc-outcomes-pack` | チーム向けの引き継ぎ文書。`OUTCOMES.md` を書き出す |

3 つとも読み取り専用で（stage を進めず、audit も発行しない）、すべての数値を `aidlc engine runtime summary --json` から取得します。harness が skill をスラッシュコマンドとして提示しない場合（`/aidlc-session-cost` が無効と報告される）は、そのコマンドを直接実行してください。同じコストのビューが得られます。詳しい手順は [Session Management § Session Skills](11-session-management.md#session-skills) を参照してください。

### Issue report — 何かがうまくいかなかったとき

`/aidlc-issue-report`（Codex: `$aidlc-issue-report`）は、うまくいかなかった実行が残したものを、機微な情報を除いて収集し、AI-DLC チームに送れるようにします。AI-DLC の record と、このプロジェクトに関する AI ツール自身のログを読み、データ（`safe.json`）と、何が入っているかを述べる表紙を `aidlc/diagnostics/issue-reports/<time>/` に書き込み、準備できたと伝える前にそれらを確認します。何も診断せず、自分で何かを送信することもありません。[Skills](17-skills.md) を参照してください。

---

## 環境変数

AI-DLC は、以下のすべての変数を、ホストツールがそれを実行する環境（あなたの shell、ホスト自身の設定（`.claude/settings.json` の `env` ブロックなど）、engine が自身の子プロセスに渡す値）から読み取ります。プロジェクトの `.env` ファイルは AI-DLC の設定ではありません。インストール済みの engine はそれを読まないため、clone したリポジトリが それを同梱して AI-DLC の動作を変えることはできません。

### `AWS_AIDLC_DEFAULT_SCOPE`

プロジェクトの暗黙の scope を事前に設定します。resolver は、実際の環境変数（`.claude/settings.json` の `env` ブロックで与えた値を含む）、次に記録された `aidlc config flags --default-scope` の値、最後に `classic` の順で読み取ります。

**構文（`.claude/settings.json` 内）:**

```json
{
  "env": {
    "AWS_AIDLC_DEFAULT_SCOPE": "classic"
  }
}
```

**有効な値:** `enterprise`、`feature`、`mvp`、`poc`、`bugfix`、`refactor`、`infra`、`security-patch`、`classic`、`workshop`、`express`。

**優先順位:** 明示的な CLI フラグ > agent が提案してあなたが確認した plan > 実際の `AWS_AIDLC_DEFAULT_SCOPE` 環境変数 > 記録された default-scope フラグ > `classic`。共有のデフォルトは `aidlc config flags --default-scope feature --project --yes` で記録するか、この checkout 向けには `--local` を使います。同梱の settings の env 項目を含め、実際の環境の値はどちらの記録よりも優先されます。

**効果の範囲:** workflow の初期化時にのみ適用されます。intent の `aidlc-state.md` が存在するようになると、state ファイルが正となります。詳しい手順は [Customization § Per-Project Default Scope](13-customization.md#per-project-default-scope) を参照してください。

### ceremony の kill switch

`AIDLC_DISABLE_SENSORS`、`AIDLC_DISABLE_LEARNINGS`、`AIDLC_DISABLE_SUMMARY_CONFIRMATION` は、正確に `1` を設定すると、それぞれ対応する ceremony を強制的に `off` にします。state ファイルを書き換えずに、intent ごとの設定と scope の設定を上書きします。優先順位、デフォルト、記録可能な `aidlc config flags --bypass` の形式は、[ceremony の制御](#aidlc-sensors-learnings-summary-confirmation-ceremony-controls)を参照してください。

---

## 次のステップ

- [Skills and Runner Commands](17-skills.md) — 入力できる `/aidlc-<scope>` と `/aidlc-<stage>` の runner と、`--single` の動作
- [Session Management](11-session-management.md): 再開、redo、stage ジャンプの詳細
- [Scopes, Depth, and Test Strategy](05-scopes-and-depth.md) — scope の定義、stage の対応、test strategy のレベル
- [Troubleshooting](15-troubleshooting.md) — コマンドが期待どおりに動かないとき
- [Glossary](glossary.md) — command、utility command、scope の定義
