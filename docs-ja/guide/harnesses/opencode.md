# opencode での AI-DLC

opencode runtime は、フレームワークの harness 配布物の 1 つで、オープンソースの
**opencode** harness（opencode.ai）向けです。1 つの決定論的な core、多数の
harness という構成です。engine、state machine、audit log、graph、swarm referee、
learnings gate はすべての配布物でバイト単位で同一で、異なるのはシェル部分だけです。
ソース／開発用ツリーは、`bun scripts/package.ts opencode` によって `core/` +
`harness/opencode/` から Git 管理外のローカルな `dist/opencode/` に**生成**されます。
決して手で編集しないでください。

harness 固有のオンボーディングは `.aidlc/onboarding.md` にあり、`opencode.json` の
`instructions` の一覧で読み込まれます。ルートの `AGENTS.md` ブロックは harness に
依存せず、engine ディレクトリが異なる、インストール済みの他の harness と共有
されます。opencode と Copilot は 1 つの `.aidlc/` インストールを共有できません。

## レイアウト: 意図的に 2 つのドットディレクトリ

opencode は `.opencode/tools/` と `.opencode/tool/` 配下のすべての `*.ts` を
カスタム tool の定義として自動的に import します。CLI 形式の engine スクリプト
（最上位のディスパッチ、`process.exit`）を import するとセッションがクラッシュします
（opencode 1.17.18 で実機再現）。そのため、この配布物は次のように分割しています。

- **`.aidlc/`** — AIDLC の engine ツリー（tools、hooks、skills、agents、
  knowledge、scopes、sensors、aidlc-common）。opencode はここを一切スキャン
  しません。配布する `opencode.json` が `skills.paths: [".aidlc/skills"]` を登録
  するため、orchestrator skill と生成されたすべての runner はそこで検出されます。
- **`.opencode/`** — ネイティブに読み込まれる要素だけを置きます。14 個のペルソナの
  subagent（`agents/*.md`、`mode: subagent`）、`/aidlc` コマンド
  （`command/aidlc.md`）、hook adapter の plugin
  （`plugin/aidlc-opencode-adapter.ts`。opencode が自動検出）です。
  このコマンドは、入力されるたびに、インストール済みの skill を自身の中に出力します
  （`aidlc engine skill-text --harness-dir .aidlc`）。そのため agent は skill 全体を
  受け取れます。opencode は、自身の skill tool で読み込んだ skill を 50 KiB で
  打ち切り、残りをプロジェクト外の自身のデータフォルダに保存するためです。

## 前提条件

- **opencode 1.18.29 以降、または OpenCode 2** — adapter の plugin は、両方の系列が
  読み込める 1 つのオブジェクトを default export します。opencode 1 はその
  `server()` を呼び（`tool.execute.before`、`tool.execute.after`、`chat.message`、
  `session.idle`、`experimental.session.compacting`、`shell.env` の各 hook。
  オブジェクトのエントリポイントには 1.18.29 が必要）、OpenCode 2 は `setup()` を
  呼びます（[OpenCode 2 の場合](#on-opencode-2)を参照）。プロジェクトローカルの
  skill と agent の検出は両方で動作します。`opencode --version` で確認して
  ください。
- **bun** は、ソース／開発用の `dist/` 投影、またはバージョン付きの手動コピー
  runtime を生成または実行する場合にのみ必要です。ネイティブインストールは、
  インストール済みの `aidlc` 実行ファイルを通じてディスパッチします。
- **モデルプロバイダー** — 配布するプロジェクトの `opencode.json` と agent の定義は
  モデルを固定しません。グローバルの opencode 設定がプロバイダーとセッションの
  モデルを提供します。balanced の reviewer は、中程度の reasoning variant だけを
  保持します。

## インストール

### ネイティブチャネル（推奨）

```bash
tmp="$(mktemp -d)"
curl -fsSL \
  https://github.com/awslabs/aidlc-workflows/releases/latest/download/install.sh \
  -o "$tmp/install.sh"
sh "$tmp/install.sh"
rm -rf "$tmp"
cd your-project
aidlc config
aidlc doctor
opencode
```

インストーラーは、リリースのメタデータ、実行ファイル、全 harness 分の runtime アーカイブを、公開されている SHA-256 チェックサムと照合して検証します。インストールされた runtime は Bun、Node.js、Git を必要としません。harness の選択は `aidlc config` で行います。

Windows では `install.ps1` をダウンロードし、その PowerShell ウィンドウで
`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force` を実行して
スクリプトを許可してから、`& $installer` を実行します。アカウントの適用範囲、
User PATH への自動登録、`-NoModifyPath` については
[Windows installation](../18-install-and-lifecycle.md#windows-powershell) を
参照してください。
エアギャップ環境向けのパッケージでは、同じ `Set-ExecutionPolicy` の行を
実行した後、Unix では `install.sh --from <release-directory> --offline`、
Windows では `& $installer -From <release-directory> -Offline` を
使います。

`aidlc config` は、`.aidlc/`、`.opencode/`、workspace のシェル、`AGENTS.md`、
管理対象の `.gitignore` と `.gitattributes` のブロック、`opencode.json` の AI-DLC の
エントリを投影します。これらのエントリは skill とメソッドのファイルを検出させ、
AI-DLC 自体の直接の `aidlc engine *` コマンドを確認なしで実行させ、`rm -r...` と
`git push` の前には一度確認します。その他のすべてのシェルコマンドは、あなた自身の
opencode の設定に従います。すでに `opencode.json` があるプロジェクトは、モデル、
プロバイダー、instructions、権限ルール、コメントをそのまま保ちます。AI-DLC は自身の
エントリだけを追加し、2 つの確認ルールは `bash` マップの先頭に置くため、その後に
あるあなた自身のルールが判定します。グローバルの opencode 設定では、シェルのルールを
マップとして書いてください（`"bash": {"*": "ask"}`）。opencode は、グローバルの短縮形
`"bash": "ask"` を、このファイルを含むあらゆるプロジェクトのマップで置き換えます。
グローバルの `"git *": "allow"` があっても、AI-DLC の `git push` の確認には一度
当たります。"Allow always" を選べば以後は出ません。`aidlc config` と `aidlc doctor` は、
グローバル設定に短縮形を見つけた場合、1 行でそのことを伝えます。プロジェクトで
opencode を起動して `/aidlc --doctor` を実行してから、`/aidlc` に続けて作りたいものを
入力します。

### バージョン付き手動コピーという代替手段

[Install and Lifecycle: Copy Channel](../18-install-and-lifecycle.md#copy-channel)
の説明に従って、特定のリリースの `aidlc-copy-runtime-X.Y.Z.tar.gz` をダウンロードして
展開し、`RUNTIME_ROOT` に展開後の `runtime/` ディレクトリを設定します。

手順 2 を AI-DLC 2.11.1 以降で実行したプロジェクトは、手順 1 を省略します。新しい
リリースに移行するには、`RUNTIME_ROOT` にそのリリースの展開後の `runtime/` を
設定して手順 2 を実行します。手順 1 を再実行すると、プロジェクトが記録した plugin の
選択とセットアップの回答が置き換えられ、セットアップが質問を再び尋ねます。それ以外の
コピーしたプロジェクトは
[Copy Channel](../18-install-and-lifecycle.md#copy-channel) に従ってください。

1. 配布物をプロジェクトにコピーします。

   ```bash
   cp -R "$RUNTIME_ROOT/opencode/.aidlc/."    your-project/.aidlc/
   cp -R "$RUNTIME_ROOT/opencode/.opencode/." your-project/.opencode/
   cp -r "$RUNTIME_ROOT/opencode/aidlc/"     your-project/aidlc/      # the workspace shell — a sibling of .aidlc/, not inside it
   ```

   copy runtime には `opencode.json` がないため、コピーであなたのファイルが
   置き換わることはありません。手順 2 は、AI-DLC の動作に不可欠な 3 つの部分を
   そこに追加するか、ファイルがなければ書き出します。`skills.paths`
   （`.aidlc/skills` からの skill の検出）、`instructions`（`.aidlc/onboarding.md` の
   ネイティブのオンボーディングと、メソッドの glob
   `aidlc/.aidlc-engine/active-memory/**/*.md` の両方。後者は
   `/aidlc space <name>` が書き換える、アクティブな space のメソッドを engine が
   git 管理外にコピーしたもの）、および AIDLC の bash のエントリポイントと
   `.aidlc/tools/` と `.aidlc/hooks/` 配下の編集に対する権限ルールです。代わりに
   `opencode.jsonc` を使っている場合、手順 2 はコメントを保ったままそこにこれらを
   追加し、隣に `opencode.json` を作りません。
   adapter は権限の境界を強制します。対象は、パッケージされたツリーに組み込まれた
   エントリポイントか、plugin の同期が `.aidlc/tools/` にインストールしてから変更
   されていない plugin の tool でなければならず、連結、リダイレクト、展開、コマンド
   置換のない直接の 1 コマンドとして呼び出す必要があります。engine のコードの編集は
   承認を求めます。

2. プロジェクトから、コピー版のセットアップを 1 回実行します。

   ```bash
   bun .aidlc/tools/aidlc.ts config --from "$RUNTIME_ROOT" --harness opencode
   ```

   これは、最初の workflow の前に、AI-DLC の行を `AGENTS.md` と `.gitignore` の
   既存の内容すべての後ろと、`.gitattributes` の先頭に追加し、AI-DLC のエントリを
   `opencode.json` に追加します（なければ作成します）
   （クローンごとの audit シャードは意図的にコミットし、カーソルとマシンローカルの
   runtime は無視したままにします）。

3. プロジェクトで opencode を起動して `/aidlc --doctor` を実行してから、`/aidlc` に
   続けて作りたいものを入力します。

opencode には、session-start hook が注入するコンテキストを受け取るチャネルがない
ため、引数なしで呼び出すと、`/aidlc` skill が読み取り専用のステータス確認を 1 回
行います。既存の workflow は、`/aidlc --resume` と同じく中断した箇所から継続
します（別のことをするには、やり直し、stage へのジャンプ、新規開始を依頼します）。
`/aidlc --resume` は確認を省略して直接続行します。

Bun 形式の投影が必要なフレームワーク開発者は、リポジトリをクローンして
`bun install --frozen-lockfile` と `bun scripts/package.ts` を実行し、
Git 管理外のローカル出力 `dist/opencode/` を使えます。

## 更新とバージョンのずれ

`aidlc update` はプロジェクトを書き換えずに、マシンの runtime を更新します。
`aidlc doctor` は、選択中の engine と異なるプロジェクトのスタンプを報告します。
workflow の合間に、更新をプレビューして適用します。

```bash
aidlc config --dry-run
aidlc config
```

config は管理対象のルートブロックとユーザー所有のファイルを保持し、フレームワークへの
ローカル編集を競合として報告します。`opencode.json` では、更新は AI-DLC が書いて
誰も変更していないエントリだけを更新します。あなた自身のエントリと、あなたが編集した
AI-DLC のエントリはそのまま残ります。
workflow が開いている間の更新も、設定の変更（`config
models`、`flags`、`providers`）と同様に実行され、開いている作業がそのまま続くことを
伝えます。アップグレードとロールバックはプロジェクトに触れないため、workflow の
実行中でも安全です。

## この harness での違い

- **質問は番号付きの文章の選択肢として表示されます**（構造化質問のウィジェットは
  ありません）。`[Answer]:` タグを持つ質問ファイルが引き続き正の情報源です。
- **hooks は adapter の plugin に載ります。** opencode には hooks.json や設定の hook
  レジストリがありません。`.opencode/plugin/aidlc-opencode-adapter.ts` が、opencode の
  plugin hook のタイミングを `.aidlc/hooks/` の core の hook 本体（bun の
  サブプロセスとして実行）に対応付けます。tool 実行前の reviewer の読み取り scope と
  AIDLC の bash の境界、write/edit/apply_patch 時の audit + sensors、bash 実行時の
  rebuild-stage-graph（engine のエラーの正確なメッセージも TUI のトーストで表示）、
  todowrite 時のステータス行の同期、task 時の subagent のログ記録、人のターンごとの
  在席の記録、コンパクション前の state の検証です。
- **転送ループの強制は助言にとどまります。** Stop の接点は `session.idle` イベントで、
  反応型でありブロックはしません。core の stop hook が `block` と応答すると、plugin は
  促しのプロンプトを注入してループを再開させます（送ったパートの ID で促しを識別する
  ため、促しがあなたのターンに数えられることはありません）。促しは合成パートで、
  agent は読みますが、あなたのチャットには表示されません。Esc でターンを止めた場合や、
  agent が実行を求めたコマンドを拒否した場合は、あなたが再び書き込むまで促しは
  続きません。雑談中や一時停止中の人は、hook の対話向けの上限によって解放されます。
- **`/aidlc` はあなたが入力したものを表示します。** opencode はコマンドのテンプレート
  全体をあなたのメッセージとして表示してしまいます。plugin はテンプレートを agent 向けに
  保持し、代わりにあなたの `/aidlc ...` の行を表示します。
- **あなたの返答は、あなたが入力したものだけです。** opencode が、エディタで開いて
  いるファイルや選択範囲をメッセージに追加する場合（Zed のターミナル、またはエディタ
  拡張を入れた VS Code のターミナル）、agent は引き続きそれを参照し、AI-DLC はあなたの
  言葉として入力した内容だけを保持します。
- **ペルソナはネイティブの subagent です**（`mode: subagent`）。conductor はほとんどの
  stage ではそれらをインラインで引き受け、`task` tool で委譲します。ネイティブの権限
  マップが `task` を拒否するため、委譲された agent はさらに委譲できません。plugin の
  合成は、plugin のペルソナにも同じ `.opencode/agents/` の対を出力します。
- **space の切り替えは JSONC を保持します。** `/aidlc space <name>` は、コメントや末尾の
  カンマを削除せずに、`opencode.json` または `opencode.jsonc` のメソッドの glob を
  更新し、明示的なペルソナの memory のパスを揃えます。
- **Construction の swarm は task tool のファンアウトとしてのみ実行されます**
  （`AIDLC_USE_SWARM=1` は何もしないことを明示的に通知します。Workflow tool は
  存在しません）。
- **セッション終了のタイミングがありません** — `SESSION_ENDED` の audit イベントは
  出力されません。コンパクション前の検証は発火します
  （`experimental.session.compacting`）。
- **ステータス行やウェルカムメッセージはありません** — `/aidlc --status` と gate の
  進捗行を使ってください。
- **MCP サーバー**: 同梱はありません。必要な場合は `opencode.json` の `mcp:` の下に
  自分で設定してください。

## OpenCode 2 の場合<a id="on-opencode-2"></a>

OpenCode 2 は opencode 1 の plugin 関数を実行しないため、adapter は V2 用の
エントリポイント `setup(ctx)` も持っています。これは V2 の plugin API から同じ hook の
ロジックを駆動します（2.0.24 で実機確認）。

| OpenCode 2 のタイミング | 駆動するもの |
| --- | --- |
| `session.hook("prompt")` | 在席の記録と session-start（`chat.message`） |
| `tool.hook("execute.before")` / `("execute.after")` | bash の境界、guard、reviewer scope、audit、sensors、stage graph、subagent のログ |
| `session.hook("compaction")` | コンパクション前の state の検証 |
| `session.execution.succeeded` イベント | Stop hook とその促し（`session.idle`） |
| `session.execution.interrupted`、`permission.replied` イベント | Esc や拒否されたコマンドの後は促しなし |
| `shell.hook("create.before")` | 各シェルコマンドが自身のチャットの作業に対して動作（`shell.env`） |

V2 は組み込み tool の名前を変更しています（`bash` → `shell`、`task` → `subagent`、
`apply_patch` → `patch`）。adapter はこれらを元に対応付けます。V2 の tool イベントは
呼び出し元の agent の名前を持つため、reviewer の識別はイベント自体から得られます。
促しは合成メッセージとして送られ、V2 はこれをプロンプト hook に渡さないため、人の
ターンに数えられることはありません。subagent のプロンプトはプロンプト hook に届くため、
adapter は親の有無で子セッションを認識して飛ばします。

OpenCode 2 のシェルイベントはコマンドの環境を持ちますが、セッションは持たないため、
adapter は直前のシェル tool 呼び出しからセッションを取得します。opencode 自体の
ターミナルに入力したコマンドにはそのような呼び出しがなく、opencode 1 と同じく、
どのチャットも指定しません。

配布する `opencode.json`、agent ファイル、`/aidlc` コマンドは opencode 1 の形式の
ままで、OpenCode 2 はそのまま読みます。この形式を維持してください。`aidlc doctor` と
`aidlc config` はこの形式を確認します。

opencode 1 と比べた機能の低下は次のとおりです。

- **ステータス行の同期がない。** OpenCode 2 には todo tool がないため、
  `aidlc-sync-workflow-state.ts` を実行する `todowrite` のタイミングが発生しません。
  workflow の state は引き続き engine 自体のコマンドで進みます。欠けるのは todo に
  よるステータス行の反映だけです。`/aidlc --status` を使ってください。
- **`/aidlc` はテンプレートを表示する。** OpenCode 2 には `command.execute.before`
  hook がないため、あなたのチャットには入力した行ではなくコマンドのテンプレートが
  表示されます。adapter はテンプレートからあなたの入力行を読み戻すため、
  `/aidlc --review none` のような切り替えは保たれ、引数なしの `/aidlc` は
  opencode 1 と同じくコマンドとして数えられます。
- **engine エラーのトーストがない。** OpenCode 2 は plugin に TUI のトーストの
  チャネルを提供しません。conductor skill は引き続き engine のエラーメッセージを
  そのまま出力します。
- **デフォルトのシェル方言。** OpenCode 2 は `shell` 設定を plugin に公開しないため、
  bash の境界は、プラットフォームのデフォルトシェル（Linux と macOS では POSIX `sh`）と
  同じようにコマンドを解釈します。

## インストールの確認

```bash
aidlc doctor                               # native install
bun .aidlc/tools/aidlc-utility.ts doctor   # source/development copy
opencode run --command aidlc -- "--status"  # /aidlc --status through the harness
```

doctor の opencode 固有のチェックは、`.opencode/plugin/` に adapter の plugin がある
こと、プロジェクトルートに `opencode.json` または `opencode.jsonc` があること、
`.opencode/command/aidlc.md` があることです。
