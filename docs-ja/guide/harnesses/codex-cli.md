# Codex CLI での AI-DLC

Codex runtime は、フレームワークの harness 配布物の 1 つで、OpenAI の
**Codex CLI** harness 向けです。1 つの決定論的な core、多数の harness という
構成です。engine、state machine、audit log、graph、swarm referee、learnings
gate はすべての配布物でバイト単位で同一で、異なるのはシェル部分だけです。
ソース／開発用ツリーは、`bun scripts/package.ts codex` によって `core/` +
`harness/codex/` から Git 管理外のローカルな `dist/codex/` に**生成**されます。
決して手で編集しないでください。

プロジェクトの `.codex/config.toml` は、
[Codex configuration reference](https://developers.openai.com/codex/config-reference/)
に記載のとおり、`developer_instructions` に Codex 向けのオンボーディングを設定します。
信頼されたプロジェクトの Codex セッションは、ファイルを読まなくてもこの
オンボーディングを受け取ります。`.codex/onboarding.md` は同じ内容を人が読める
コピーとして保持します。harness に依存しないルートの `AGENTS.md` ブロックは
そのコピーを案内し、engine ディレクトリが異なる、インストール済みの他の harness と
共有されます。

新しい Codex セッションで、この harness の AI-DLC コマンドを尋ねてください。回答は
`.codex/onboarding.md` を読まずに `$aidlc` と `.agents/skills/` を挙げるはずです。
`$aidlc --doctor` は読める形のコピーを検証します。

### ルート指示の上書き

Codex は各ディレクトリで `AGENTS.md` より先に `AGENTS.override.md` を確認し、
最初に存在するファイルを選びます
（[Codex のファイル選択](https://github.com/openai/codex/blob/rust-v0.163.0/codex-rs/core/src/agents_md.rs)を参照）。
空、または空白のみの上書きファイルは何の指示も与えず、`AGENTS.md` にも
フォールバックしません。`AGENTS.override.md` という名前のディレクトリは選ばれず、
指示ファイルへのシンボリックリンクは選ばれます。

doctor は Codex が選ぶルートファイルを確認し、上書きファイルが優先される場合は
その名前を示します。AI-DLC ブロックが欠けているか変更されている場合は、助言の
警告を出します。Codex が上書きファイルを読み込む場合でも、config や更新を止める
原因となる `AGENTS.md` 内の壊れたブロックを報告します。doctor はどちらのファイルも
編集しません。

`AGENTS.override.md` はあなたのものです。AI-DLC は決して書き込まず、config と
セッション開始は AI-DLC のブロックを `AGENTS.md` に保ちます。そのブロックを
上書きファイルにコピーするかは任意です。どちらの場合も Codex は
`.codex/config.toml` から AI-DLC 自体の指示を受け取るためです。Codex にブロックも
読ませたい場合は、`AGENTS.md` の `<!-- BEGIN AI-DLC:agents -->` から
`<!-- END AI-DLC:agents -->` までのブロックを、あなた自身の文章を残したまま
上書きファイルにコピーし、更新で内容が変わったら再びコピーしてください。ブロックが
壊れていたり重複していたりする場合は、コピーを追加するのではなく、そのブロックと
壊れたマーカー行を置き換えてください。

## 前提条件

- **Codex CLI >= 0.145.0** - これより前のリリースは、ターン途中の自動コンパクション後の
  compact ソースの `SessionStart` を後回しにするため、モデルの継続が 1 回、復元された
  workflow の使命なしで実行されることがあります。0.139.0 より前のリリースには、
  信頼できる subagent の役割の帰属と、ハイフン付きの agent TOML の解決もありません。
  `/aidlc --doctor` がこの固定バージョンについて助言します。`codex --version` で
  確認してください。
- **bun** は、ソース／開発用の `dist/` 投影、またはバージョン付きの手動コピー
  runtime を生成または実行する場合にのみ必要です。ネイティブインストールは
  自己完結しています。
- **対象プロジェクトの Git リポジトリ** — Codex はプロジェクトの
  `.codex/hooks.json` を Git リポジトリ内でのみ検出します。ネイティブインストーラーと
  AI-DLC runtime 自体は Git に依存しません。
- **モデルプロバイダー** — 配布するプロジェクトの `config.toml` はプロバイダーを
  選びません。Codex はプロバイダー、認証情報、モデル、コンテキストウィンドウ、
  reasoning effort を `~/.codex/config.toml` から継承します。agent の役割は
  選択されたモデルを継承します。balanced の reviewer は、中程度の reasoning effort
  の上限だけを保持します。
  モデルプロバイダーはそのユーザーレベルのファイルで設定してください。Codex は
  プロジェクトレベルの `model_provider` と `model_providers` を無視します。信頼
  されたプロジェクトの `.codex/config.toml` にある `model` などの他の設定は
  ユーザー設定より優先されるため、プロジェクトレベルのモデルのキーは、意図して
  共有で上書きする場合にのみ追加してください。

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
codex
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

`aidlc config` は Codex のシェル部分を投影し、`.gitignore` と `AGENTS.md` の
AI-DLC ブロックをマージして、`.codex/config.toml`、hooks、権限ルール、対応する
`.codex/trust-seed.toml` を書き込みます。Codex では、これらの hooks が実行される前に、
プロジェクトごとの hook の信頼操作が 1 回必要です。

- `codex` を起動し、hooks のダイアログで **Trust all and continue** を選びます
  （ダイアログを通り過ぎた場合は、Codex で `/hooks` と入力し、`t` を押してすべて
  信頼してから Esc を押します。同じチャットの次のメッセージから有効になります）。
  または、
- `.codex/trust-seed.toml` の `<PROJECT_DIR>` をプロジェクトの絶対パスに置き換え、
  その `[hooks.state]` の一式全体を `$CODEX_HOME/config.toml` にマージします。
  その hooks のパスに対する既存の一式がある場合は、重複する TOML テーブルを
  追記せず、置き換えてください。

生成された `.codex/config.toml` はプロジェクト単位のままにしてください。
`developer_instructions` がこのプロジェクトの AI-DLC オンボーディングを持つため、
`~/.codex/config.toml` にマージしないでください。プロバイダーとモデルの設定は
ユーザー設定に置きます。その後、Codex で `$aidlc --doctor` を実行します。

生成される `sandbox_mode = "workspace-write"` は最上位の TOML 設定で、
`[shell_environment_policy]` のメンバーではありません。AI-DLC は、これを
`developer_instructions` とともに自身のエントリの 1 つとして追跡します。
プロバイダーの回答では変更されません。更新は、あなたが設定した値を保持し
（リリースが異なる値を配布する場合は注記します）、キーが削除されていた場合は
配布値を戻します。ファイルの残りはあなたのものです。現在のプロバイダーを選択
すると、由来を特定できるレガシーの Bedrock デフォルトだけが削除されます。
サンドボックスのポリシーは変わりません。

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

1. 配布物をプロジェクトにコピーします（プロジェクトは **git リポジトリ**である
   必要があります。Codex はプロジェクトの `.codex/hooks.json` を git リポジトリ内で
   のみ検出します）。

   ```bash
   mkdir -p your-project/.codex/before-aidlc
   # The copy replaces .codex/config.toml, hooks.json and rules/default.rules; keep the project's own first.
   if [ -f your-project/.codex/config.toml ]; then
     cp your-project/.codex/config.toml your-project/.codex/before-aidlc/config.toml
   fi
   for f in hooks.json rules/default.rules; do
     if [ -f "your-project/.codex/$f" ] && [ ! -f "your-project/.codex/before-aidlc/$(basename "$f")" ]; then
       cp "your-project/.codex/$f" "your-project/.codex/before-aidlc/$(basename "$f")"
     fi
   done
   cp -R "$RUNTIME_ROOT/codex/.codex/." your-project/.codex/
   if [ -f your-project/.codex/before-aidlc/config.toml ]; then
     cp your-project/.codex/before-aidlc/config.toml your-project/.codex/config.toml
   fi
   cp -R "$RUNTIME_ROOT/codex/.agents/." your-project/.agents/
   cp -r "$RUNTIME_ROOT/codex/aidlc/"   your-project/aidlc/      # the workspace shell (spaces/default/memory) — a sibling of .codex/, not inside it
   ```

   コピーは `.codex/config.toml`、`.codex/hooks.json`、
   `.codex/rules/default.rules` を置き換えるため、このブロックはまずプロジェクト独自の
   ものを `.codex/before-aidlc/` に保存します（`.codex/` の中なので、`.codex/` を git の
   管理外にしているプロジェクトではコピーも管理外になります。以前の実行で保存された
   `hooks.json` や `default.rules` は保持されるため、再コピーで上書きされることは
   ありません）。次に `config.toml` を元に戻します。手順 2 がそこに AI-DLC の設定を
   追加し、あなたの設定は保持します。`hooks.json` と `default.rules` は Codex
   プロジェクトでは AI-DLC のものです（どちらかが配布版と異なる間、手順 2 は競合として
   停止します）。そのため、保存したコピーに独自の hooks や rules が含まれていた場合は
   移してください。Codex は `~/.codex/hooks.json` と `.codex/config.toml` の `[hooks]`
   テーブルにある hooks も実行し（1 つのフォルダに両方あると起動時に警告します）、
   `.codex/rules/` と `~/.codex/rules/` の rules を読むため、`.codex/rules/project.rules`
   のように別の名前のファイルにすれば、あなたのものは保たれます。新規インストールでは
   保存するものはありません。続いて `cp -R <src>/. <dst>/` という形式は、
   Linux、macOS、Git Bash のいずれでも、`your-project/.codex` の有無にかかわらず
   フォルダの中身をコピーします。

   `aidlc/` ディレクトリは workspace のシェルで、engine が読む構築済みの
   `aidlc/spaces/default/memory/` メソッドツリーを含んでいます。これは `.codex/` と
   **同じ階層**にあるため、別にコピーしてください（または `$RUNTIME_ROOT/codex/`
   ツリー全体を一度にコピーします）。これがないと、`$aidlc --doctor` の
   「workspace shell ready」チェックが失敗します。

2. プロジェクトから、コピー版のセットアップを 1 回実行します。

   ```bash
   bun .codex/tools/aidlc.ts config --from "$RUNTIME_ROOT" --harness codex
   ```

   これは、最初の workflow の前に、AI-DLC の行を `AGENTS.md` と `.gitignore` の
   既存の内容すべての後ろと、`.gitattributes` の先頭に追加します（なければ作成
   します）。各 intent の `audit/` にあるクローンごとの audit シャードは意図的に
   コミットし（各クローンは自分の `<host>-<clone>.md` を書くため、並行する追記が
   git の競合を起こすことはありません）、ユーザーごとのカーソルとマシンローカルの
   runtime の state は無視したままにします。

3. プロジェクトを信頼し、hook の信頼を事前に登録します。Codex は信頼されていない
   hooks を決して実行しません（`--dangerously-bypass-hook-trust` フラグでも
   実行されません）。対話型の TUI セッションを 1 回実行して、hooks のダイアログで
   "Trust all and continue" を選ぶか、AI-DLC のソースのチェックアウトから
   決定論的に事前登録します。固定バージョンの開発依存関係を一度インストールしてから、
   エントリを生成します。

   ```bash
   bun install --frozen-lockfile
   bun scripts/package.ts codex trust --project "/abs/path/to/your project"
   ```

   このコマンドは、`$CODEX_HOME/config.toml` にそのまま貼り付けられる
   `[hooks.state]` のエントリを出力します（各ハッシュは、Codex のハッシュ方法と
   同じく、hook のイベント、matcher、コマンド、タイムアウトを対象とし、パスは
   含みません。出力されるエントリは、コピーした `hooks.json` と正確に一致します）。
   このコマンドは出力全体を TOML としてシリアライズするため、引用符付きのパス、
   空白、Windows のバックスラッシュは保持されます。hook の manifest が
   `<project>/.codex/hooks.json` にない場合は、正確なパスを明示して渡します。

   ```bash
   bun scripts/package.ts codex trust \
     --project "/abs/path/to/your project" \
     --hooks-json "/abs/custom path/hooks.json"
   ```

   両方の引数はシェルで引用符で囲んでください。`--hooks-json` はそのまま Codex の
   信頼の識別子として使われます。エントリを生成した後で正規化したり置き換えたり
   しないでください。コマンドの stdout 全体をユーザー設定に貼り付けます。同じ
   `hooks.json` パスのエントリが既にある場合は、その一式全体を置き換えてください。
   TOML テーブルの重複は設定全体を無効にするため、2 つ目のコピーを追記しないで
   ください。

   AI-DLC のアップグレードで `.codex/hooks.json` が変わったとき（新しい matcher を
   追加するアップグレードを含む）は、この信頼コマンドを再実行してください。新しい
   Codex セッションを開く前に古いテーブルを置き換えます。そうしないと、Codex は
   起動時に、変更された hooks について改めて尋ねます（Codex 0.160.0 で確認）。

4. `your-project/` に戻り（手順 3 は AI-DLC のソースのチェックアウトから実行しました）、
   配布された設定は、信頼されたプロジェクトの `.codex/config.toml` に置いたままに
   します。`~/.codex/config.toml` にマージしないでください。その
   `developer_instructions` はこのプロジェクトの AI-DLC オンボーディングを持って
   います。次で確認します。

   ```bash
   cd your-project
   bun .codex/tools/aidlc-utility.ts doctor
   ```

Bun 形式の投影が必要なフレームワーク開発者は、リポジトリをクローンして
`bun install --frozen-lockfile` と `bun scripts/package.ts` を実行し、
Git 管理外のローカル出力 `dist/codex/` を使えます。ソースのチェックアウトの
信頼生成ツールは、その Bun 形式の hook コマンド専用で、ネイティブの runtime では
使いません。

## 更新とバージョンのずれ

`aidlc update` はマシンの runtime を更新しますが、プロジェクトは書き換えません。
`aidlc doctor` はプロジェクトの runtime スタンプを選択中の engine と比較します。
workflow の合間に、プロジェクトの更新をプレビューして適用します。

```bash
aidlc config --dry-run
aidlc config
```

config はユーザー所有の内容を保持し、フレームワークへのローカル編集を競合として
報告します。workflow が開いている間の更新も実行され、開いている作業がそのまま
続くことを伝えます。アップグレードとロールバックはプロジェクトのファイルに
触れないため、workflow の実行中でも安全です。更新によって Codex の hook の識別子が
変わることがあるため、config の後に Codex が求めた場合は、新しい信頼ダイアログを
承認するか、対応する trust-seed のエントリを置き換えてください。

## 使い方

`$aidlc`（または `/skills` → aidlc）に続けて scope か説明を入力して、orchestrator を
呼び出します。コマンドは Claude の harness と同じです（`$aidlc --status`、
`$aidlc --config [section]`、`$aidlc --help` などの形式）。stage の runner は明示的な
呼び出しのみです。`$aidlc-domain-design`、`$aidlc-bugfix` などです（37 個の runner の
説明が索引を汚さないように、暗黙の skill マッチングから除外しています）。

## Claude Code との harness の違い

- **gate** は、配布する設定フラグが有効にしている場合は `request_user_input` tool で
  表示し、それ以外は番号付きの文章にフォールバックします（番号か自由記述で回答）。
  どちらの場合も gate の意味論は engine にあります。Codex はこのピッカーをまだ開発中と
  位置付けているため、配布する `.codex/config.toml` はこれをオンにし、これに関する
  Codex の起動時警告をオフにします。このプロジェクトで作業する間は、他の開発中機能の
  警告も非表示になります。1 つのセッションで番号付き文章の gate を使うには、
  `codex -c features.default_mode_request_user_input=false` で Codex を起動します。
- **ステータス行はプロジェクトの選択**: workflow の現在位置は `update_plan` tool
  （`task-progress` ステータス行項目）と `$aidlc --status` で示します。AI-DLC の
  ステータス行は、誰かが選ぶまでオフです。セットアップが一度尋ね、
  `$aidlc --statusline on|off`（または `aidlc config --statusline
  on|off`）が、共有の `.codex/config.toml` の AI-DLC の `[tui]` `status_line` 行を
  追加または削除します。これはプロジェクトで作業する全員に適用されます。Codex には
  プロジェクト内の個人別設定ファイルがないため、各自は代わりに Codex の
  `/statusline` で自分のステータス行にタスクの進捗を追加できます。
- **時間切れになる質問ボックス**: Codex は、回答がないまま約 2 分経つと質問ボックスを
  閉じます。代わりに何かが回答されることはありません。戻ってくると、同じ質問が
  チャットで待っています。
- **サンドボックス下の Git**: `workspace-write` は、設計上サンドボックス内で `.git` を
  読み取り専用に保ちます。対話型セッションは自動的に昇格し、配布する
  `.codex/rules/default.rules` は `git worktree`/`commit`/`add` を事前に許可します。
  ヘッドレス実行（CI）には
  `writable_roots = ["<main repo>/.git"]` が必要です。テンプレートは配布する
  `config.toml` にあります（リンクされた worktree は `<main>/.git/worktrees/*` に
  解決されるため、メインリポジトリの `.git` でなければなりません）。
- **サンドボックス下のネットワーク**: 配布する `.codex/config.toml` は
  `[sandbox_workspace_write]` の下で `network_access = true` を設定するため、この
  プロジェクトで Codex がサンドボックス内で実行するコマンドは、あなた自身の Codex の
  デフォルトにかかわらず、ネットワークに到達できます（パッケージのインストールや
  依存関係の取得のため）。このプロジェクトで閉じたままにするには、そこで
  `network_access = false` を設定してください。更新はあなたが設定した値を保持します。
  1 つのセッションだけの場合は、
  `codex -c sandbox_workspace_write.network_access=false` で Codex を起動します。
- **workspace の隣のリポジトリ**: `workspace-write` では、Codex は起動したフォルダの
  内側にしか書き込めません。引き受ける Unit が、`repos.json`（または
  `repos.local.json`）で workspace の外に置いたリポジトリを変更する場合、take は
  Codex 側の手順を一度だけ伝えます。workspace で
  `codex --add-dir ../checkout-api --add-dir ../billing` のように Codex を起動して
  ください（フォルダごとに 1 つの `--add-dir`。Codex CLI 0.166.0 の `--help` で確認）。
  AI-DLC はそのためのサンドボックス設定を書きません。Codex が書き込めるフォルダは
  あなたが選びます。
- **swarm の最低限の形 = developer の subagent**: 出力された Construction の Unit ごとに
  1 つの `aidlc-developer-agent` subagent を並行して実行し、それぞれがその Unit の
  Bolt 用の分離された worktree で作業します。決定論的な referee は同じです。これらは
  あなたの承認設定のもと、サンドボックス内で実行されます。あなたが承認したテスト
  コマンドは AI-DLC 自体の `swarm check` を通じて実行し、配布するルールがこれを許可する
  ため、確認なしでサンドボックスの外で実行されます。`AIDLC_USE_SWARM=1` には対応する
  Workflow tool がここにないため、明示的に縮退します（`SWARM_DEGRADED` が audit に
  記録されます）。
- **あなたの返答として数えるのは、メインチャットで入力したものだけです。** Codex は、
  subagent への指示と agent が送るすべての追加指示を、あなたのメッセージと同じ
  プロンプト hook を通して送ります。独自の reviewer（`/review`、auto-review）にも同様で、
  subagent の ID か自身のスレッドのトランスクリプトで印が付きます。AI-DLC はそれらを
  あなたのターンに数えません。承認を満たすことはなく、あなたの回答や変更依頼として
  読まれることもありません。subagent 自体のスレッドに切り替えて（`/subagents`）そこで
  入力した場合、そのメッセージは worker 向けなので、メインチャットの質問にも回答
  しません。
- **セッションのライフサイクル**: Codex には SessionEnd イベントがありません。閉じられて
  いないセッションは、次のセッション開始時に、推定の `SESSION_ENDED` の audit 行として
  整合させます。コンパクション後、Codex は `source=compact` の SessionStart を発行
  します。このサポートされたイベントが、コンパクション後の最初の継続の前に workflow の
  使命を再注入します。この即時の処理があるため、AI-DLC は Codex >= 0.145.0 を
  要求します。
- **成果物の audit の忠実度**: ヘッドレスの `codex exec` 実行では、モデルがシェルの
  ヒアドキュメントでファイルを書くことが多く、`apply_patch` の hook matcher を
  迂回します。そのため `ARTIFACT_*` の行がまばらになることがあります。忠実度の高い
  audit のモードは、対話型の TUI セッション（システムプロンプトが `apply_patch` を
  必須とする）です。
- **AIDLC の rule の層**は、workspace ルートの `aidlc/spaces/<active-space>/memory/` に
  あります（手で編集できる 1 つの情報源で、すべての harness で同一）。Codex には
  これらを常時取り込む仕組みがありません。engine がアクティブな space のファイルを
  読み、各ステップにその rule を渡します（`config.toml` は `AIDLC_RULES_DIR` を空で
  配布し、engine はこれをなしと解釈するため、2.11.0 からコピーしたプロジェクトは自身の
  tool で更新できます。以前のリリースの行が指定する space は、次の `aidlc config` で
  空になります）。Codex ネイティブの `.codex/rules/` ディレクトリは Starlark の権限
  ルールを保持するもので、AIDLC のメソッドとは別物です。
- **ウェルカムメッセージなし**: Claude の harness は、セッション開始時に
  `settings.json` の `companyAnnouncements` から Phases/Stages/Scopes の
  オンボーディングバナーを表示します。Codex には相当する機能がありません。
  session-start の経路は workflow のコンテキストだけを注入します。
- **MCP サーバー**: Codex は MCP の定義を `config.toml`（プロジェクトの
  `.codex/config.toml` または `~/.codex/config.toml`）の `[mcp_servers.<name>]`
  テーブルから読みます。必要なサーバーはそこに追加してください。配布する設定は
  **何も**宣言しません（Claude の harness は `.mcp.json` で 5 つを配布しますが、
  Codex のデフォルトはゼロです）。

## 再生成

```bash
bun scripts/package.ts codex          # regenerate dist/codex from core/ + harness/codex/
bun scripts/package.ts --check        # build twice and byte-compare (every harness)
```

core の `.ts` ファイルは、`core/tools/` と `core/hooks/` のソースとバイト単位で
同一です（`tests/unit/t150-codex-packaging.test.ts` で固定）。文章は、packager が
`.codex` に置換する `{{HARNESS_DIR}}` トークンを持ちます（加えて `rules/` →
`aidlc-rules/` のリネーム）。これは許可された唯一の変換の種類です。実機の
エンドツーエンドのジャーニーテストは `tests/e2e/t-exec-codex-status.serial.test.ts`
です（有効化条件: `AIDLC_CODEX_EXEC_LIVE=1`）。

## 次のステップ

インストールと信頼の設定は終わりましたか。方法論はどの harness でも同じです。
harness に依存しない章を読み進めてください。

- [Your First Workflow](../02-your-first-workflow.md) — 注釈付きのエンドツーエンドの実行例。
- [Phases and Stages](../04-phases-and-stages.md) — 5 つの phase と 33 個の stage。
- [Scopes, Depth, and Test Strategy](../05-scopes-and-depth.md) — 実行を適切な規模にする。
- [Glossary](../glossary.md) — すべての用語の定義。

その他の harness: [Kiro で AI-DLC を実行する](kiro.md) · [Cursor での AI-DLC](cursor.md) · [harness ファミリーの索引](README.md)。
