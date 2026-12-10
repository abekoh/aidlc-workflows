# はじめに

このページでは、何もない状態から最初の stage の承認までを順に進めます。AI-DLC をインストールし、
`aidlc config` でプロジェクトをセットアップし、`aidlc doctor` で確認してから、
Claude Code で `/aidlc` を実行して最初の承認まで進みます。以下の画面はすべて、まっさらなホームフォルダーで
実際に実行したときのものです（省略した箇所はその旨を記しています）。サンプル中の
`X.Y.Z` はインストールしたリリース、`/home/you` はあなたのホームフォルダーを表し、
Claude Code の描画文字（枠、矢印、チェックマーク）はプレーンテキストにするか省いています。
ほかのツールではいくつかの手順が異なります。
[ほかのツールの場合](#on-the-other-tools)を参照してください。

## 始める前に

- **harness がインストールされ、サインイン済みであること。** このページでは Claude Code を使います。次の 3 つの
  ツールについては、AI-DLC が動作する最も古いバージョンを確認しており、お使いのものが古い場合は
  `aidlc doctor` が知らせます。

  | ツール | 最も古いバージョン |
  | --- | --- |
  | Codex CLI | 0.145.0 |
  | GitHub Copilot CLI | 1.0.74（VS Code のみのインストールでは CLI がなくてもよい） |
  | Kiro CLI | Kiro CLI (V2) は 2.6.0、Kiro は 2.24.1 |

- **Codex CLI と Cursor では Git。** Codex CLI はプロジェクトの hook を Git リポジトリ内でしか
  見つけず、Cursor もリポジトリ外では読み飛ばすことがあるため、新しいフォルダーでは
  `aidlc config` の前に `git init` を実行してください。
- **ほかには何も不要です。** ネイティブインストーラーが AI-DLC の実行に必要なものをすべて用意します。
  Bun も Node.js も必要ありません。

## 1. AI-DLC をインストールする

macOS、Linux、WSL の場合:

```bash
curl -fsSL https://github.com/awslabs/aidlc-workflows/releases/latest/download/install.sh | sh
```

Windows PowerShell の場合:

```powershell
irm https://github.com/awslabs/aidlc-workflows/releases/latest/download/install.ps1 | iex
```

インストーラーは AI-DLC に必要なものをすべてセットアップします。ネイティブの `aidlc` コマンドと
すべての harness ランタイムです。Bun や Node.js をインストールする必要はありません。ネイティブ
インストールは hook やコマンドを `aidlc` 経由で実行し、`bun` を呼び出しません。Windows では
現在のアカウント向けにインストールし、bin ディレクトリを永続的なユーザー PATH に登録して、
現在の PowerShell プロセスも更新します。通常の PowerShell ウィンドウから実行してください。
「Run as administrator」で開いたウィンドウでは、管理者としてのインストールは安全性が下がるため、
警告と確認のプロンプトが表示されます。すでに開いていたターミナルアプリや IDE（Kiro、VS Code、Cursor）は起動時の PATH を保持し続けるので、そこで `aidlc` を使う前にいったん終了して開き直してください。中で新しいタブを開くだけでは不十分です。
両方の PATH 変更を省き、表示される直接コマンドを使いたい場合は、
[`-NoModifyPath`](18-install-and-lifecycle.md#windows-powershell) を指定します。macOS、
Linux、WSL では、`aidlc` が見つからない場合はインストーラーが示す PATH の手順を適用してください。

macOS と Linux では、`~/.local/bin` がすでに PATH にあれば、次のように終了します。

```text
PASS installed AI-DLC X.Y.Z with all harness runtimes
Plugin marketplace for Claude Code and Codex: /home/you/.local/share/aidlc/plugins (add it once; updates keep it current)
Next: aidlc config
```

PATH にない場合は次のようになります。

```text
PASS installed AI-DLC X.Y.Z with all harness runtimes
Plugin marketplace for Claude Code and Codex: /home/you/.local/share/aidlc/plugins (add it once; updates keep it current)
Add AI-DLC to PATH for this shell:
  export PATH="/home/you/.local/bin:$PATH"
Then run: aidlc config
```

表示された `export` の行を実行し（残しておくにはシェルの起動ファイルに追加します）、
コマンドを確認します。

```text
$ aidlc version
aidlc X.Y.Z (runtime X.Y.Z)
```

これらの行の前に、ダウンロードではリリースファイルごとに `Downloaded <file>` の行が 1 行ずつ表示されます。
また、新しい GitHub CLI がないマシンでは
`WARN GitHub CLI attestation verification is unavailable; continuing with SHA-256 release checksums.`
も表示されます。SHA-256 の検査は常に実行され、GitHub CLI があると署名付き provenance の検査が追加されます
（[リリースの認証](18-install-and-lifecycle.md#release-authentication)）。
Windows ではインストーラー自体の結果が `Installed AI-DLC X.Y.Z` で始まり、
後の画面のパスは `.claude\` のように Windows の区切り文字を使います。
plugin marketplace の行は AI-DLC 自身の plugin 用です。Claude Code か Codex でそのパスを一度追加するか
（[Plugins](18-install-and-lifecycle.md#plugins)）、使わなければ
無視してください。

プロジェクトのファイルを自分で管理したい、あるいはネイティブ実行ファイルをインストールできない場合は
どうすればよいでしょうか。Bun が必要になるのは手動コピーの方式だけです。
[Bun](https://bun.sh/) をインストールし、
[release](https://github.com/awslabs/aidlc-workflows/releases/latest) から `aidlc-copy-runtime-X.Y.Z.tar.gz` をダウンロードして、
`runtime/<harness>/` ディレクトリ全体をプロジェクトにコピーし、
[コピーチャネル](18-install-and-lifecycle.md#copy-channel)に示すとおり、そのランタイム自身のセットアップを一度実行します。
Kiro では、代わりにガイドの手動コピー手順でインストールしてください。
[Kiro](harnesses/kiro.md#versioned-manual-copy-alternative) は
`runtime/kiro-ide/` を、
[Kiro CLI (V2)](harnesses/kiro.md#kiro-cli-v2-versioned-manual-copy-alternative)
は `runtime/kiro/` をコピーします。どちらにも、プロジェクト自身の Kiro 設定を保つ方法が書かれています。
コピーが `.gitignore`、`.gitattributes`、`AGENTS.md` を置き換えることはありません。
AI-DLC はそれらに自分の行を追加します。手動コピーの方式ではネイティブの `aidlc`
コマンドは不要です。

コピーしたプロジェクトを新しいリリースに移すには、プロジェクトにもう一度上書きコピーするのではなく、
[コピーチャネル](18-install-and-lifecycle.md#copy-channel)に示すとおり、そのリリースの
copy runtime にあるセットアップコマンドを実行してください。2 回目のコピーは、
プロジェクトが記録したセットアップの回答と plugin の選択を置き換えてしまいます。

## 2. プロジェクトをセットアップする<a id="2-set-up-your-project"></a>

プロジェクトのフォルダーで `aidlc config` を実行します。AI-DLC は git のルートを上位に
探しに行かないため、このフォルダーが `aidlc/` の置き場所になります。複数のリポジトリがある場合は、
[`aidlc/` の置き場所](03-spaces-and-intents.md#where-aidlc-lives)を参照してください。この実行例では
新しい空のフォルダーを使います。

```text
$ mkdir inventory-api && cd inventory-api && git init -q
$ aidlc config

  AI-DLC setup - first run in this project.

  Checked your machine and this repo:

    Harness    Claude Code detected  (2.1.296 on your PATH)
    Project    git repo, no AI-DLC files yet
    AWS        credentials not found
    Runtime    aidlc on this shell's PATH only: start Claude Code from a terminal

  Set up AI-DLC for Claude Code with recommended defaults?

    1. Yes, use recommended defaults   MCP servers on, all plugins, current model provider
                                       preserved
                                       Records balanced (default): medium project agent effort for
                                       deciding, reviewing, and writing up; your session
                                       (conductor) effort stays unchanged.
    2. No, customize step by step      harness, provider, preset, plugins, MCP, record layer
    3. Exit, nothing written

  Choice [1]:
```

回答するまで何も書き込まれません。確認している内容は次のとおりです。

- **Harness**: PATH 上で見つかったツール。そのツール向けにセットアップします。複数ある
  場合はまずどれにするかを尋ねます。1 つもない場合は
  [harness をインストールする前にセットアップする](#set-up-before-you-install-a-harness)を参照してください。
- **Project**: ここが Git リポジトリかどうか、AI-DLC がすでにセットアップされているかどうか。
  セットアップ済みのプロジェクトでは、`aidlc config` はこれらの質問をせずに現状を確認します
  （[プロジェクトの設定と更新](18-install-and-lifecycle.md#configure-or-refresh-a-project)）。
- **AWS**: AWS 認証情報が見つかったかどうか。モデルプロバイダーに Amazon Bedrock を
  選ぶ場合にのみ関係します。
- **Runtime**: AI-DLC の hook が `aidlc` コマンドを見つけられるかどうか。ターミナルから起動した
  Claude Code はそのターミナルの PATH を hook に引き継ぐため、シェルの PATH に `aidlc` があれば
  十分で、この行はターミナルから起動するように伝えます。ここで数えた PATH の修正は
  セットアップの最後に表示されます。デスクトップアイコンから Claude Code を起動する場合は、
  手順 4 の `aidlc doctor` が何を追加すべきかを知らせます。

Enter を押すと推奨のデフォルトになります。記録される内容は次のとおりです。

- **MCP servers on**: 5 つの
  [同梱サーバー](#mcp-servers-optional)を含む `.mcp.json`。
- **All plugins**: インストール済みの plugin をすべて有効化。
- **Current model provider preserved**: AI-DLC はプロバイダー設定を書き込まないため、
  Claude Code は今お使いのプロバイダーとログインをそのまま使います。
- **balanced プリセット**: `aidlc.settings.json` に、AI-DLC 自身の agent が使う effort を記録します。
  あなた自身のチャットのモデルと effort はそのままです
  （[モデルと effort の選択](18-install-and-lifecycle.md#choosing-a-model-and-effort)）。

続いて、Claude Code のステータスラインについてもう 1 つ質問されます。

```text
  Show AI-DLC's progress in your status line? It takes the place of your own while you work in this
  project.

    1. Yes  (recommended)
    2. No, keep mine

  Choice [1]:

  AI-DLC's status line shows in this project; /aidlc --statusline off turns it off.

  Writing project files ... done  (.claude/ and aidlc/, 316 files)
  Recording model preset ... done  (aidlc.settings.json in this project)
  Note: git does not track AI-DLC's setup for Claude Code in this project yet: .claude/, aidlc/,
        .gitattributes, .gitignore, .mcp.json and aidlc.settings.json. Commit them so teammates who
        use Claude Code get the same setup.

  Setup complete. Start your first workflow:

    claude                         open Claude Code in this repo
    /aidlc "what you want built"  describe your first intent
```

回答は `.claude/settings.local.json` と
`aidlc.settings.local.json` に保存されます。どちらもあなただけのものです（両方とも git の無視対象です）。

### 代わりにカスタマイズする

選択肢 2 は 6 つの手順を順に進めます。Enter を押すと毎回 `[default]` が選ばれます。この実行例では、
プロバイダーで Amazon Bedrock を選んだ以外はすべてデフォルトのままにしました。

```text
  Customize setup - 6 steps, Enter accepts the [default].

  Step 1 of 6 - Harness
  Detected on this machine: Claude Code.

    1. Claude Code     (detected, default)
    2. Codex CLI
    3. GitHub Copilot
    4. Cursor
    5. Kiro CLI (V2)
    6. Kiro            Kiro IDE and Kiro CLI on its v3 engine
    7. opencode
  Harness [1]:
  Using Claude Code.

  Step 2 of 6 - Model provider
  No AWS credentials were detected.
    1. keep current     inherit the provider already configured in the harness (default)
    2. amazon-bedrock   write the AWS region and profile to settings.local.json, just for you
  Provider [1]: 2
  AWS region [us-east-1]:
  AWS profile [default credential chain]:
  Using amazon-bedrock in us-east-1 with the default credential chain.

  Step 3 of 6 - Model effort preset
    1. balanced    medium effort for deciding, reviewing, and writing up (recommended, default)
    2. thorough    session effort for deciding and writing up, extra-high reviewing
    3. minimal     medium deciding and reviewing, low writing up
    4. unchanged   records no preset and keeps existing settings; new projects use shipped defaults
                   where agents inherit your session's model and effort
  Preset [1]:
  Using the balanced preset.

  Step 4 of 6 - Plugins
    1. all installed   (default)
    2. none optional   core AI-DLC only
    3. choose          comma-separated installed names
  Plugins [1]:
  Using all installed plugins.

  Step 5 of 6 - MCP servers
    1. on
    2. off
  MCP [1]:
  MCP servers on.

  Step 6 of 6 - Where to record the model preset
    1. this project, committed     aidlc.settings.json - shared with your team  (default)
    2. this project, just for you  aidlc.settings.local.json - gitignored
    3. this machine                every project you set up here
  Preset in [1]:
  Recording the model preset in this project, committed.

  Your choices - Enter to apply, or a number to change:
    1. Harness      Claude Code
    2. Provider     amazon-bedrock, us-east-1, default credential chain
    3. Preset       balanced
    4. Plugins      all installed
    5. MCP          on
    6. Preset in    this project, committed
  Apply? [Y/n]:
```

各手順で書き込まれる内容は次のとおりです。

| 手順 | 書き込み内容 |
| --- | --- |
| 1. Harness | どのツールのファイルをセットアップするか（Claude Code なら `.claude/`）。 |
| 2. Model provider | `keep current` は何も書き込まない。`amazon-bedrock` は `CLAUDE_CODE_USE_BEDROCK` と `AWS_REGION`（名前を指定した場合は profile も）を、あなた自身の `.claude/settings.local.json`（git の無視対象）の `env` ブロックに追加する。共有の `.claude/settings.json` には書き込まない。プロジェクトが残す回答の記録には profile は含まれない。 |
| 3. Model effort preset | 手順 6 で選んだファイルにプリセット名。`unchanged` は何も記録しない。 |
| 4. Plugins | インストール済みのどの plugin を有効にするか。 |
| 5. MCP servers | 同梱サーバーを含む `.mcp.json`、または何もなし。 |
| 6. Where to record the preset | `aidlc.settings.json`（コミット対象）、`aidlc.settings.local.json`（git の無視対象）、またはこのマシンの全プロジェクト向け設定。 |

`Apply?` では手順番号を入力するとその回答を変更でき、`n` で何も書き込まずに中止します。
ステータスラインの質問の後、Bedrock の場合はあなたにしかできない手順が
1 つ残ります。

```text
  One thing needs you - it can't be done automatically:

    Verify Amazon Bedrock model access in the recorded region and confirm the AWS principal has
    bedrock:InvokeModel permission.
    fix: aidlc config providers --check
```

### 質問なしで実行する

スクリプト、CI、プロンプトのないターミナルではウィザードは表示されません。すべての harness
ランタイムがインストールされているので、使うものを指定してください。`--yes` は確認を与えるもので、
MCP サーバーを有効にはしません（有効にするには `--mcp defaults` を追加します）。

```text
$ aidlc config --harness claude --mcp defaults --yes
  Note: git does not track AI-DLC's setup for Claude Code in this project yet: .claude/, aidlc/, .gitattributes, .gitignore and .mcp.json. Commit them so teammates who use Claude Code get the same setup.
configured /home/you/ci-demo for Claude Code X.Y.Z; next: open Claude Code in this project (if it is already open in this folder, exit it and start it again) and run `/aidlc --doctor`
```

Kiro IDE では、`--yes` は、そのセットアップがすべてのプロジェクトに及ぶ Kiro 設定について尋ねる質問にも
推奨の回答を適用します。Kiro IDE と Kiro CLI の Workflows 機能をオフにし（オンの間は AI-DLC の
レビューやヘルパーが実行されません）、Windows で Kiro のターミナルが Command Prompt の場合は
PowerShell に設定します。Workflows をオンに戻すには、
`aidlc config trust --harness kiro --kiro-workflows on --yes`（Kiro IDE）または
`aidlc config trust --harness kiro --kiro-cli-workflows on --yes`（Kiro CLI）を実行します。

`--harness` を指定しないと、何も書き込む前に停止します。

```text
$ aidlc config < /dev/null
error: multiple harnesses are installed; pass --harness <claude|codex|copilot|cursor|kiro-v2|kiro|opencode>
fix: aidlc config --harness <name>
```

config が何かを書き込む前に何をするかを見るには、プレビューを使います。ターミナルでは
harness と MCP の選択を尋ね、それ以外の環境では harness を指定します。

```text
$ aidlc config --harness claude --dry-run
config plan for /home/you/ci-demo: create=330 update=0 merge=0 preserve=1 remove=0 conflict=0
```

質問なしのセットアップではモデルプリセットが記録されないため、AI-DLC の agent は
同梱のデフォルトを使います。すべての質問に対応するフラグがあります。
[Config のオプション](18-install-and-lifecycle.md#config-options)と `aidlc config <section> --help` を参照してください。

### harness をインストールする前にセットアップする<a id="set-up-before-you-install-a-harness"></a>

対応するツールが PATH に 1 つもない場合、ウィザードはまずどれをセットアップするかを尋ねます。
デフォルトはありません。

```text
  No supported harness CLI was detected. Choose one to configure:

    1. Claude Code
    2. Codex CLI
    3. GitHub Copilot
    4. Cursor
    5. Kiro CLI (V2)
    6. Kiro            Kiro IDE and Kiro CLI on its v3 engine
    7. opencode
  Harness [1-7]:

  That's not one of the choices - enter 1, 2, ... or 7.
  Harness [1-7]: 1
  Using Claude Code.
```

以降は同じで、`detected` の代わりに `Claude Code selected` と表示されます。

## 3. config がプロジェクトに残したもの

```text
$ git status --short
?? .claude/
?? .gitattributes
?? .gitignore
?? .mcp.json
?? aidlc.settings.json
?? aidlc/
```

| パス | 内容 | コミットするか |
| --- | --- | --- |
| `.claude/` | Claude Code 用の AI-DLC ファイル: `/aidlc` skill、agent、stage、hook、ツール、`settings.json`（hook、権限、ウェルカムメッセージ） | する |
| `aidlc/` | AI-DLC の記録: `aidlc/spaces/default/memory/` に rule（フレームワークのデフォルトと、チームおよびプロジェクト独自のもの）があり、各作業の記録もここに置かれる | する |
| `.gitignore` | AI-DLC 独自のマーク付きブロック。既存のファイルがあればそこに追加 | する |
| `.gitattributes` | AI-DLC 独自のマーク付きブロック。既存のファイルがあれば先頭に追加。`aidlc/spaces/*/intents/` 配下の各作業の記録を生成物としてマークするため、pull request や merge request では記録が折りたたまれ、コードは開いた状態で表示される。その下にある自分の行があれば、そちらが優先される | する |
| `.mcp.json` | MCP サーバー（選んだ場合） | する |
| `aidlc.settings.json` | モデルプリセット | する |
| `aidlc.settings.local.json`, `.claude/settings.local.json` | あなた個人の選択（ここではステータスライン） | しない（git の無視対象） |

チーム全員が同じセットアップになるように、最初の 6 つをコミットしてください（git リポジトリでは、
ある harness で初めて `aidlc config` を実行すると、`Note:` の行にそれらが列挙されます）。
`git add .claude aidlc .gitattributes .gitignore .mcp.json aidlc.settings.json && git commit -m "Set up AI-DLC"`
インストール済みのリリースからファイルを更新するには、いつでも `aidlc config` をもう一度実行してください。
あなたが編集した内容は保持されます
（[プロジェクトの設定と更新](18-install-and-lifecycle.md#configure-or-refresh-a-project)）。

## 4. 確認する

次の出力では、修正を示す行を 1 つ省略しています。

```text
$ aidlc doctor
AI-DLC doctor

Machine
  warn  Runtime hook PATH: aidlc is on this shell's PATH (/home/you/.local/bin/aidlc) but not on the system-wide PATH
        fix: Nothing needs changing when you start Claude Code from a terminal: it hands that terminal's PATH to AI-DLC's hooks. If you start it from a desktop icon, the dock, or a service and AI-DLC's hooks do not run, add /home/you/.local/bin to the PATH line in /etc/environment, ENV_PATH in /etc/login.defs, or a PATH= line in ~/.config/environment.d/*.conf, then restart Claude Code. Editing .bashrc or .zshrc does not change this check.
  ok    9 checks passed

Project (.claude, Claude Code)
  warn  AIDLC hooks have not run in this project yet
        fix: This is expected before your first Claude Code chat in this folder. ...
  warn  Workspace records: 8 uncommitted change(s) under aidlc/ (advisory - the shared records travel by git; commit & push so teammates get them)
        fix: add --verbose to see the details, correct the named condition, then run doctor again
  warn  git does not track AI-DLC's setup for Claude Code in this project yet: .claude/, aidlc/, .gitattributes, .gitignore, .mcp.json and aidlc.settings.json. Commit them so teammates who use Claude Code get the same setup.
        fix: add --verbose to see the details, correct the named condition, then run doctor again
  ok    49 checks passed

Framework integrity
  ok    all 12 checks passed

0 problems, 4 warnings.
Warnings are advisory - if everything works, ignore them.
Add --verbose to see every check.
```

新しいプロジェクトでは、この 4 つの警告は想定どおりのものです。1 つ目はデスクトップアイコンから
Claude Code を起動する場合にだけ関係し、2 つ目は最初のチャットの後に消え、3 つ目と 4 つ目は
コミットすると消えます。`fail` の行は実際の問題で、修正方法が添えられます。
Claude Code の中では `/aidlc --doctor` が同じ確認を実行します。

## 5. Claude Code で初めて実行する<a id="5-your-first-run-in-claude-code"></a>

プロジェクトで Claude Code を起動します。

```text
$ claude
```

新しいフォルダーで初めて起動すると、Claude Code はそのフォルダーを信頼するかを尋ね、
AI-DLC の設定が確認なしで実行を許可するコマンドを一覧表示します。

```text
 Accessing workspace:

 /home/you/inventory-api

 Quick safety check: Is this a project you created or one you trust? (Like your own code, a
 well-known open source project, or work from your team). If not, take a moment to review what's in
 this folder first.

 Claude Code'll be able to read, edit, and execute files here.

 ! This folder pre-approves 46 tool permissions in .claude/settings.json:
   WebSearch, Edit(/**), Bash(aidlc engine *), Bash(aidlc doctor), Bash(aidlc doctor --verbose),
 Bash(aidlc version), Bash(aidlc --doctor), Bash(aidlc --doctor --verbose), and 38 more
 These will apply without asking. Only proceed if you trust this configuration.

 > No, exit
   Yes, I trust this folder
```

自分のプロジェクトなら **Yes, I trust this folder** を選びます。MCP サーバーが有効な場合、
Claude Code は続いて `.mcp.json` の 5 つのサーバーのうちどれを有効にするかを尋ねます。認証情報を
持っているものを有効にするか、Esc ですべて飛ばしてください。どちらでも AI-DLC は動作します。

起動時に Claude Code は AI-DLC のウェルカムメッセージを表示します。その AI-DLC の見出しの下には
「Run `/aidlc` to start or resume a workflow. Describe what to build and
AI-DLC proposes a plan for you to confirm.」（`/aidlc` を実行して workflow を開始または再開します。作りたいものを説明すると、AI-DLC が確認用の plan を提案します）と表示され、続けて phase、stage、
scope（用意済みの plan）とそれぞれが実行する stage が一覧表示されます。
最初の起動では、Claude Code が代わりに独自のお知らせを表示して
`1 more notice hidden` と示すことがあります。ウェルカムは後の起動で表示されます。

では、作りたいものを説明します。

```text
> /aidlc Build a REST API for inventory management
```

agent はあなたの言葉を読み、この種の作業向けの用意済みの stage の組である plan を
提案します。この例では `mvp` が選ばれました。あなたの言葉によっては別の plan になることがあります。

```text
 Plan
 I'd run the "mvp" plan for: "Build a REST API for inventory management" - 19 stages, 19 approval
 gates, 5 stages repeat per unit of work in Construction. Do you want me to go ahead with it, use
 a different plan, or tailor one to this task?
 > 1. Go ahead with the "mvp" plan
      19 stages: skips operations and ships the core API.
   2. Use a different plan
      Pick another ready-made plan (e.g. classic, feature, express, poc).
   3. Tailor a plan to this task
      Have a plan composed specifically for this work.
   4. Type something.
   5. Chat about this
```

Go ahead を選ぶと作業が始まります。**Use a different plan** は、ほかの plan を長さとともに一覧表示するので、
1 つ選ぶか名前を入力します。

```text
 Plan
 Which plan would you like for the inventory REST API?
 > 1. classic (14 stages)
      V1-style ceremony through Inception and Construction - the implicit default.
   2. feature (29 stages)
      Full lifecycle for new features, practical depth.
   3. express (6 stages)
      Lightest run: requirements to deploy, no design pass, no reviewers.
   4. poc (4 stages)
      Prove feasibility fast.
   5. Type something.
   6. Chat about this
```

この実行例ではそこで「mvp after all」と入力し、`mvp` で進めました。
各 plan は [Workflow Profiles](workflow-profiles.md) で説明しています。**Tailor** を選ぶと、
agent があなたの言葉をもとに独自の plan を提案します。

どの質問にも **Type something**（自分の言葉で回答）と **Chat
about this** があります。以下の画面では、stage の最初の質問を除いて、この 2 つを
省いています。

続いて AI-DLC はこの作業の記録を作成し、最初の stage である Intent Capture を開始します。
最初の質問は、その stage の質問にどう答えたいかです。

```text
 Answer mode
 I've created 8 questions at
 aidlc/spaces/default/intents/261013-inventory-rest-api/ideation/intent-capture/intent-capture-questions.md.
 How would you like to answer them?
 > 1. Guide me
      Walk through each question interactively here
   2. I'll edit the file
      Fill in the answers in the file directly
   3. Chat
      Discuss freely; I'll extract the decisions from the conversation
```

選ぶのは一度だけです。以降の stage は同じ回答を使い、1 行でそれを知らせます
（「Answering the way you chose earlier: Guide me. Say if you'd rather edit the
file or chat.」）。**Guide me** では、質問が数問ずつ出され、それぞれに選択肢と、
本文の前に通常誰が答えるかが示されます（この画面は AI-DLC がそのラベルを表示する前に
撮ったもので、ラベルの位置を示すために `[Product owner]` を書き加えています）。
上の行には質問が並び、最後の質問の後で **Submit** が回答の確認画面を表示し、
**Submit answers** で送信します。

```text
 < [ ] Q1 Problem  [ ] Q2 Users  [ ] Q3 Success  [ ] Q4 Trigger  Submit >
 Q1. [Product owner] What business problem should the inventory API solve first? (If it's not
 defined yet, pick "Type something" and say so.)
 > 1. Stock counts drift
      A. We don't know accurately what stock we have (counts drift, spreadsheets go stale)
   2. Stock-outs / overstock
      B. Levels aren't visible in time to reorder
   3. Shared source of truth
      C. Other systems (shop, ordering, warehouse tools) need one reliable source of stock data
   4. Multi-location tracking
      D. Tracking stock across several locations is manual and error-prone
   5. Type something.
   6. Chat about this
```

矢印キーと Enter で選択肢を選ぶか、**Type something** を選んで自分の言葉で
答えます。「Select all that apply」と書かれた質問は複数選べます。すべての質問に答えると、
agent は何かを書き込む前に、回答を読み上げて一度だけ確認を求めます。

```text
 Confirm
 - Problem: other systems need one shared, reliable source of stock data (Q1)
 - Callers: internal staff tools and an online store / ordering system (Q2)
 - Success: at least one real consumer system integrated and using the API in daily work (Q3)
 - Trigger: a new business or product line that needs inventory tracking from day one (Q4)
 - Stakeholders: just you; you decide scope and priority; no progress reporting needed (Q5-Q7)
 - Out of the first version: supplier purchasing / automatic reorder, and any user interface (API
 only) (Q8)

 Does this all look correct before I generate the artifact?
 > 1. Looks correct
      Generate the artifact from these answers
   2. Request changes
      Revise one or more answers before generation
```

続いて、その stage のドキュメントを書きます。回答で決まらなかった仮定に基づく部分がある場合は、
仮定のまま残すか質問にするかを尋ねます。reviewer agent が主要なドキュメントを読みます。
途中で agent を訂正していた場合は、ここでその訂正を次回以降も残すかを尋ねます。
今回は何も訂正していないので、次は承認です。

そして最初の承認です（省略しています。情報源の確認の行、レビューファイルのパス、3 件の指摘のうち
2 件を除いています）。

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

> R-03 Finding: The table carries a single, binary success metric ("at least one real consumer
  system integrated and uses the API in daily work") with no accuracy, timeliness, or
  adoption-breadth dimension, ...
> R-03 Required action: Human should confirm at the gate that a single integration-adoption
  metric is sufficient, or ask a follow-up to add a data-accuracy or reliability metric before
  inception begins.

Review: aidlc/spaces/default/intents/261013-inventory-rest-api/ideation/intent-capture/

The two wording points (R-01, R-02) are things I added that you didn't confirm, and they're easy
to remove. R-03 is your call: one success measure is enough, or you may want to add one for stock
accuracy. After you approve, the next step is Feasibility & Constraints.

Approve accepts the open review findings R-01 (...), R-02 (...) and R-03 (The table carries a
single, binary success metric ("at least one real...) as risk; you can also approve and ask for
one to be fixed, or reject one as not applying, saying why.

 Approval
 Intent Capture & Framing complete. How would you like to proceed?
 > 1. Approve
      Continue to Feasibility & Constraints
   2. Request Changes
      Provide revision feedback
```

ドキュメントは表示されたフォルダーにあります。判断する前に開いてください。
**Approve** は次へ進み、未解決の指摘を受け入れます。**Request Changes** は指摘に対応するために
stage を差し戻します（何を変えるか、または追加の質問がほしい旨を伝えます）。
この実行例では承認しました。

```text
Progress: 1 of 19 stages done. Next: Feasibility & Constraints.
Now working on Feasibility & Constraints, wearing the architect hat.
```

この作業の記録には、現時点で次のものがあります（主なファイルに絞っています）。

```text
aidlc/spaces/default/intents/261013-inventory-rest-api/
  aidlc-state.md                 where the work stands
  audit/                         every question, answer and approval, as it happened
  project-description.json       your request, word for word
  ideation/intent-capture/       intent-statement.md, stakeholder-map.md,
                                 intent-capture-questions.md, reviews/review-01.md
  ideation/feasibility/          the next stage, under way
```

ここからは、どの stage も同じリズムで進みます。質問、ドキュメント、レビュー、
あなたの承認です。[最初の workflow](02-your-first-workflow.md) ではそのリズムの各部分を
説明し、[実例集](16-worked-examples.md) では実行全体を追います。

## ほかのツールの場合<a id="on-the-other-tools"></a>

手順はどこでも同じですが、次の点が異なります。

| harness | config の値 | 開き方 | 呼び出し |
| --- | --- | --- | --- |
| Claude Code | `claude` | `claude` | `/aidlc` |
| Kiro（Kiro IDE、v3 の Kiro CLI） | `kiro` | プロジェクトを開いてチャットパネルの agent ピッカーで **aidlc** を選ぶか、プロジェクトで `kiro-cli --v3` を実行する（Kiro がフォルダーを信頼するか尋ね、中身がわかっている場合は **Trust, continue** を選ぶ） | `/aidlc` |
| Kiro CLI (V2) | `kiro-v2` | `kiro-cli --v2`（Kiro CLI 2.21.4 以降。古い場合は [Kiro CLI (V2) の前提条件](harnesses/kiro.md#kiro-cli-v2-prerequisites)を参照） | `/aidlc` |
| Codex CLI | `codex` | `codex` | `$aidlc` |
| Cursor | `cursor` | Cursor を開くか `agent` を実行する | `/aidlc` |
| opencode | `opencode` | `opencode` | `/aidlc` |
| GitHub Copilot CLI / VS Code | `copilot` | Copilot CLI または VS Code | `/aidlc` |

config の後は、config がお使いのツール向けに示す手順を 1 つ実行します。

| harness | 一般的な操作 |
| --- | --- |
| Claude Code | このフォルダーで Claude Code がすでに開いている場合は、終了して起動し直す |
| Kiro（Kiro IDE、v3 の Kiro CLI） | 設定したプロジェクトを開いてチャットパネルの agent ピッカーで **aidlc** を選ぶか、プロジェクトで `kiro-cli --v3` を起動する（Kiro がフォルダーを信頼するか尋ね、中身がわかっている場合は **Trust, continue** を選ぶ） |
| Kiro CLI (V2) | `kiro-cli --v2` を起動する（Kiro CLI 2.21.4 以降。古い場合は [Kiro CLI (V2) の前提条件](harnesses/kiro.md#kiro-cli-v2-prerequisites)を参照）。プロジェクトが AI-DLC agent を選択する |
| Codex CLI | hook の信頼を求めるプロンプトを承認するか、生成された trust seed を適用する |
| Cursor | 設定したプロジェクトを開くか `agent` を実行する |
| opencode | プロジェクトで `opencode` を起動する |
| GitHub Copilot | プロジェクトのフォルダーを信頼する |

ウェルカムメッセージは Claude Code だけのものです。AI-DLC は Claude Code では独自のステータスラインを
描画します。Codex ではセットアップが Codex 組み込みのステータスラインを提案し、AI-DLC が
最新に保つタスクの進捗を表示します。Kiro CLI 2.24.1 以降で Kiro の v3 engine を使う場合は、
`kiro` を指定して `kiro-cli --v3` を起動してください（フォルダーを信頼するか尋ねられ、
中身がわかっている場合は **Trust, continue** を選びます）。`kiro-v2` は Kiro CLI (V2) です
（既存の Kiro CLI (V2) プロジェクトの切り替え方は
[Kiro CLI (V2)](harnesses/kiro.md#kiro-cli-v2) を参照してください）。

Kiro IDE では、**aidlc** agent は、フォルダーを信頼してウィンドウを再読み込みした後にだけ
agent ピッカーに現れます。Restricted Mode のバナーが表示されている場合は、
バナーの **Manage**、次に **Trust** を選び、**Developer: Reload Window** を実行してください
（[初回の実行](harnesses/kiro.md#first-run)を参照）。まだ信頼していないフォルダーで
Kiro IDE 自身のターミナルを使う場合、Kiro はまず信頼するかを尋ねます。
**Trust Folder & Continue** は、自分のプロジェクトか中身を確認したプロジェクトでのみ選んでください。
信頼すると、そのフォルダーの `.kiro` hook があなたのマシンでコマンドを実行できるようになります。

残りは、[ほかの harness での実行](harnesses/README.md)にある各ツールの章で
説明しています。

## AWS Bedrock のセットアップ

Claude Code、Codex、opencode の配布物は、ユーザーが設定済みのプロバイダーを
そのまま使います。Amazon Bedrock は明示的に選ぶオプションです。

### プロバイダー非依存のデフォルト

同梱の Claude Code、Codex、opencode のプロジェクト設定では、AI-DLC はモデル
プロバイダーを選びません。harness は、ユーザーが設定済みのプロバイダー、認証、モデル、
コンテキストの設定を保ちます。balanced の reviewer agent は推論の effort に上限を
設けることがありますが、プロバイダー固有のモデルを固定することはありません。

### Bedrock を設定する（任意）

上記のカスタマイズセットアップの手順 2 で `amazon-bedrock` を選ぶか、後から
`aidlc config providers` で設定します。次に以下を行います。

1. Amazon Bedrock のモデルカタログで、設定した Anthropic モデルへのアクセスを
   有効にする。
2. 通常の SDK 認証情報チェーンで AWS 認証情報を指定する。例えば
   `aws configure` や `aws sso login --profile <profile>`。
3. それらのモデルが利用できるリージョンを使う。
4. `aidlc config providers --check` を実行して、残っている作業を確認する。

認証情報と個人用の上書き設定は、共有の `.claude/settings.json` に入れないでください。
`.claude/settings.local.json` か標準の AWS 認証情報ファイルに置きます。

Claude Code で選択済みのプロバイダーを保つには、`aidlc config providers` で
`keep current` を選びます（または `--provider current` を渡します）。Claude Code が対応する
別のプロバイダーを明示的に記録するには、`aidlc config providers
--provider other --yes` を実行します。これは AI-DLC が所有する古い Bedrock の上書き設定を
共有のプロジェクト設定から削除し、手動のセットアップ手順を未完了のまま残します。
そのプロバイダーの認証フローを完了してから、`aidlc config providers
--acknowledge --yes` を実行して手順を完了にします。
[Claude Code の認証ガイド](https://code.claude.com/docs/en/authentication)を参照してください。

IAM の詳細、モデルアクセス、SSO、リージョンのトラブルシューティングについては、
[Claude Code on Amazon Bedrock](https://community.aws/content/2tXkZKrZzlrlu0KfH8gST5Dkppq/claude-code-on-amazon-bedrock-quick-setup-guide)
と [Amazon Bedrock のドキュメント](https://docs.aws.amazon.com/bedrock/)を参照してください。

## MCP サーバー（任意）<a id="mcp-servers-optional"></a>

推奨のデフォルトでは、Claude Code のプロジェクトで同梱の MCP サーバーが有効になります。
質問なしのセットアップでは `--mcp defaults` で追加します。

```bash
aidlc config --harness claude --mcp defaults
```

省くには `--mcp none` を使います。コピーチャネルのインストールはサーバーなしで始まります。追加するには
`bun .claude/tools/aidlc.ts config project --harness claude --mcp defaults --yes` を実行します。
デフォルトの構成は次のとおりです。

| サーバー | 提供する機能 | 認証情報 |
| --- | --- | --- |
| `context7` | ライブラリと SDK のドキュメント | `CONTEXT7_API_KEY` |
| `aws-mcp` | AWS API アクセス | AWS 認証情報チェーン |
| `aws-pricing` | AWS 料金の照会 | AWS 認証情報チェーン |
| `aws-iac` | Infrastructure-as-code ツール | AWS 認証情報チェーン |
| `aws-serverless` | サーバーレス開発ツール | AWS 認証情報チェーン |

4 つの AWS サーバーは `uvx` が必要で、標準の AWS 認証情報チェーンを使います。

Claude のセッション内のすべての agent は、利用可能な MCP サーバーを引き継ぎます。認証情報が
ないとそのサーバーは使えませんが、workflow は止まりません。コミットする `.mcp.json` に
シークレットを入れないでください。

## 更新

`aidlc update` はマシンのランタイムを更新し、各プロジェクトは次に開いたときに
追いつきます。進行中の作業はそのまま続きます。

```bash
aidlc update
```

プロジェクトで `aidlc doctor` を実行すると、実行中のリリースに揃っているかがわかります。
コピーしたプロジェクト（コピーチャネル）は、新しいリリースのファイルから config を実行すると
更新されます。

config はプロジェクトが所有する内容を保持し、workflow が開いている間の更新も実行して、
その作業が続けられるかを知らせます。plugin を使うプロジェクトは、engine の更新後に
`/aidlc plugin sync` を実行してください。

バージョンの選択、プロジェクトの固定、オフラインインストール、ミラー、カスタム CA、
リリースの認証、自動化、アンインストールについては、
[インストールとライフサイクル](18-install-and-lifecycle.md)を参照してください。

## トラブルシューティング

まず次を実行します。

```bash
aidlc doctor
```

そのうえで、hook、プロバイダーへのアクセス、承認ゲート、古くなった state、診断については
[トラブルシューティング](15-troubleshooting.md)を参照してください。harness 固有の
セットアップの問題は、対応する [harness ガイド](harnesses/README.md)にあります。

## 次のステップ

- [オンボーディング: ガイド付きの最初の 1 週間](onboarding.md) - 初めてのチーム向けのメンタルモデルと、5 回の実行を案内する道筋
- [Workflow Profiles](workflow-profiles.md) - 適切な workflow を選ぶ
- [最初の workflow](02-your-first-workflow.md) - 実行の各部分が何を意味するか
- [Spaces と Intents](03-spaces-and-intents.md) - プロジェクトの state を理解する
- [対話モード](07-interaction-modes.md) - 質問と gate を使って作業する
- [インストールとライフサイクル](18-install-and-lifecycle.md) - ネイティブランタイムを管理する
