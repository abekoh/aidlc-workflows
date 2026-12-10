# Kiro で AI-DLC を実行する<a id="running-ai-dlc-on-kiro"></a>

このページは Kiro（`aidlc config --harness kiro`）を扱います。対象は Kiro IDE と、
v3 engine で動かす Kiro CLI（`kiro-cli --v3`）です。Kiro CLI (V2)（`aidlc config --harness
kiro-v2` で設定し、`kiro-cli --v2` で起動する）については、このページの末尾に専用の
セクション [Kiro CLI (V2)](#kiro-cli-v2) があります。

フレームワークの harness の 1 つとして、この Kiro runtime は同じ AI-DLC の
方法論を [Kiro](https://kiro.dev/) 内で実行します。Kiro IDE 1.x と Kiro CLI v3 は
1 つの agent harness を動かし、同じ `.kiro/` ツリーを読みます。1 つの決定論的な core
（tools、33 個の stage ファイル、protocols、knowledge、sensors、scopes、rules）が、
すべての harness でバイト単位で共有されます。異なるのはシェル部分（skills、agent の
提示面、hook の配線、有効化方法）だけです。

harness 固有のオンボーディングは `.kiro/steering/aidlc-onboarding.md` にあり、
その `inclusion: always` frontmatter によって自動的に読み込まれます。ルートの
`AGENTS.md` ブロックは harness に依存せず、インストール済みの他の harness と共有されます。
ただし engine ディレクトリは別々である必要があります（Kiro CLI (V2) と Kiro の配布物は `.kiro/` を共有できません。
Kiro CLI (V2) を使っているプロジェクトで `aidlc config --harness kiro` を実行すると、`.kiro/` がその場でこの配布物に切り替わります。ターミナルでは
先に確認を求め、`--yes` を付ければ切り替え、ターミナルがない場合や `--quiet` または `--json` を指定した場合は、何も変更せずに
`--yes` を付けたコマンドを出力します）。
AI-DLC 2.11.3 以前と、2026-11-04 および 2026-11-05 の 2.11.4 プレビューは、2 つの Kiro の名前を逆に解釈します。Kiro は `--harness kiro-ide`、Kiro CLI (V2) は `--harness kiro` であり、`kiro-v2` は認識しません。`--harness kiro-ide` は、それらのリリースでも今回のリリースでも Kiro を指します
（[Root Integrations and Ownership](../18-install-and-lifecycle.md#root-integrations-and-ownership)）。

> [!IMPORTANT]
> **Kiro で AI-DLC を実行するときは Claude Opus 5.5 を使ってください。** conductor は
> stage ごとに複数ステップの手順を進めます。確認の質問、成果物の生成、
> reviewer のパス、learnings の手順、そして承認ゲートです。Opus 5.5 は
> この手順を最後まで守り、すべての gate で正しく停止します。能力の低いモデルは
> 任意のステップ（reviewer のパスと learnings の手順）を飛ばし、gate を
> 急いで通過することがあります。workflow を始める前に、チャットのモデルを
> **Claude Opus 5.5** に設定してください。

## 前提条件<a id="prerequisites"></a>

- **Kiro IDE 1.1.70 以降**（サインイン済み）、または **Kiro CLI 2.24.1 以降**
  （`kiro-cli --version`、サインイン済み）。これらは、この配布物の動作を
  確認した中で最も古いビルドです。PATH 上の `kiro-cli` がこれより古い場合、
  `/aidlc --doctor` が警告します。Kiro IDE のバージョンは読み取れません。
- チャットのモデルとして **Claude Opus 5.5** を選択（上の注記を参照）
- **bun** は、ソース／開発用の `dist/` 投影、またはバージョン付きの手動コピー
  runtime を生成または実行する場合にのみ必要です。ネイティブインストールは
  自己完結しています。

> [!TIP]
> ソースから生成した `dist/` をインストールする場合、IDE が hooks と tools に
> 渡す PATH に bun が含まれている必要があります。ターミナルから IDE を開くと、
> IDE はそのターミナルの PATH を渡すため、そこで `bun --version` が動けば
> 十分です。dock やデスクトップアイコンから開いた場合はそうならないことが
> あります。hooks が bun を見つけられないときは、そのようなターミナルで
> `bun .kiro/tools/aidlc.ts doctor` を実行してください。`Runtime hook PATH` の
> 行に、追加すべきディレクトリと追加先が表示されます。その後 IDE を再起動して
> ください。それまでは、そのターミナルから IDE を開いてください。

## インストール<a id="install"></a>

### ネイティブチャネル（推奨）<a id="native-channel-recommended"></a>

まだ信頼していないプロジェクトフォルダで、Kiro IDE 自体のターミナルから
これらのコマンドを実行すると、Kiro は最初にそのフォルダを信頼するかを
尋ねます。**Trust
Folder & Continue** を選ぶのは、自分のプロジェクトか、中身を確認した
プロジェクトだけにしてください。それ以外は **Cancel** を選びます
（[初回実行](#first-run)を参照）。

```bash
tmp="$(mktemp -d)"
curl -fsSL \
  https://github.com/awslabs/aidlc-workflows/releases/latest/download/install.sh \
  -o "$tmp/install.sh"
sh "$tmp/install.sh"
rm -rf "$tmp"
cd your-project
aidlc config --harness kiro
aidlc doctor
```

インストーラーは、リリースのメタデータ、実行ファイル、全 harness 分の runtime アーカイブを、公開されている SHA-256 チェックサムと照合して検証します。インストールされた runtime は Bun、Node.js、Git を必要としません。harness の選択は `aidlc config` で行います。

Windows では `install.ps1` をダウンロードし、その PowerShell ウィンドウで
`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force` を実行して
スクリプトを許可してから、`& $installer` を実行します。インストール中に Kiro を
開いていた場合（Kiro 自体のターミナルでインストーラーを実行した場合を含む）は、
最初の `/aidlc` の前に Kiro を完全に終了して開き直してください。Kiro は起動時の
PATH を保持し続けるため、再起動するまで hooks も agent も他のターミナルも
`aidlc` を見つけられません。**Developer: Reload Window** では不十分です。
アカウントの適用範囲、User PATH への自動登録、`-NoModifyPath` については
[Windows installation](../18-install-and-lifecycle.md#windows-powershell) を
参照してください。
エアギャップ環境向けのパッケージでは、同じ `Set-ExecutionPolicy` の行を
実行した後、Unix では `install.sh --from <release-directory> --offline`、
Windows では `& $installer -From <release-directory> -Offline` を
使います。

`aidlc config` は、プロジェクトを開く前に Kiro のシェル部分を投影します。ネイティブの
`aidlc engine *` の信頼許可と、後述のコピーしたプロジェクト向けに挙げる
読み取り専用コマンドおよびチェックを再び有効にするコマンドそのものは、conductor
（`.kiro/agents/aidlc-aidlc.md`）の permissions に含まれて配布されます。conductor が
作業を引き渡すすべての agent では、これらのコマンドは拒否されます。一部のコマンドは
conductor にも許可していません。`aidlc engine config set *` はあなたの作業の設定を
変更し、`aidlc engine adapter *` は IDE 自体の hooks が実行する入口です。また、
`$`、バッククォート、`>`、`<`、`&`、`@(`、`@{`、改行のいずれかを含む AI-DLC
コマンドは、その 1 コマンド以上のものを実行、展開、リダイレクトできます。agent が
これらを実行しようとすると、Kiro IDE はまずあなたに確認します。以前のリリースは
これを `.vscode/settings.json` の `kiroAgent.trustedCommands` にもマージして
いました。Kiro IDE 1.x はこのキーを読まなくなったため、そのエントリは削除できます。
最初の workflow の前に[初回実行](#first-run)の手順に従ってください。Kiro IDE で
`your-project/` を開き、フォルダを信頼してウィンドウを再読み込みし、チャットパネルの
agent ピッカーで **aidlc** を選び、`/aidlc --doctor` を実行します。Kiro CLI の
場合は、代わりにプロジェクト内で `kiro-cli --v3` を実行します。これは `aidlc`
agent で開きます。初回は、Kiro CLI 2.33.0 以降がこの workspace を信頼するかを
尋ねます。フォルダの中身を把握しているなら **Trust, continue** を選んでください。
Kiro CLI はその場合にのみフォルダの hooks と agents を読み込みます
（**Don't trust** を選ぶと終了します）。

### バージョン付き手動コピーという代替手段<a id="versioned-manual-copy-alternative"></a>

[Install and Lifecycle: Copy Channel](../18-install-and-lifecycle.md#copy-channel)
の説明に従って、特定のリリースの `aidlc-copy-runtime-X.Y.Z.tar.gz` をダウンロードして
展開し、`RUNTIME_ROOT` に展開後の `runtime/` ディレクトリを設定します。

```bash
mkdir -p your-project/.kiro your-project/aidlc
# Safe on fresh installs; required over an install from v2.5.56 or earlier.
for retired_hook in \
  audit-logger block mint runtime-compile stop sync-statusline \
  enforce-approval-gate plan-approval-guard review-freeze state-transition-guard \
  terminal-command-guard rebuild-stage-graph sync-workflow-state \
  after-shell write-audit-log terminal-command
do
  rm -f \
    "your-project/.kiro/hooks/aidlc-${retired_hook}.json" \
    "your-project/.kiro/hooks/aidlc-${retired_hook}.kiro.hook"
done
rm -f \
  your-project/.kiro/agents/aidlc.json \
  your-project/.kiro/agents/aidlc-*-agent.json \
  your-project/.kiro/hooks/aidlc-*.kiro.hook
# The copy replaces .kiro/settings/cli.json; keep the project's own first.
if [ -f your-project/.kiro/settings/cli.json ] && [ ! -f your-project/cli.json.before-aidlc ]; then
  cp your-project/.kiro/settings/cli.json your-project/cli.json.before-aidlc
fi
cp -R "$RUNTIME_ROOT/kiro-ide/.kiro/." your-project/.kiro/
cp -R "$RUNTIME_ROOT/kiro-ide/aidlc/." your-project/aidlc/     # the workspace shell (spaces/default/memory) — a sibling of .kiro/, not inside it
cd your-project && bun .kiro/tools/aidlc.ts config --from "$RUNTIME_ROOT" --harness kiro
```

この方法で設定したプロジェクトを新しいリリースに移行するときは、このブロックを
再実行しないでください。コピーによって、プロジェクトが plugin の選択とセットアップの
回答を保持している `.kiro/tools/data/harness.json` と、コピー対象ファイルに加えた
変更が置き換えられ、しかもリセットしたことは通知されません。`RUNTIME_ROOT` に
新しいリリースの展開後の `runtime/` ディレクトリを設定し、プロジェクトフォルダから
セットアップコマンドだけを実行してください。

```bash
bun .kiro/tools/aidlc.ts config --from "$RUNTIME_ROOT"
```

このコマンドは、プロジェクトの AI-DLC ファイルをそのリリースに更新し、plugin の
選択とセットアップの回答は保持します。そのリリースで配布されなくなった AI-DLC
ファイルは削除してその名前を表示するため、コピーブロックにある削除処理は不要です。
AI-DLC ファイルに加えた変更が更新と競合する場合は、何も変更せずにそのファイル名を
表示します。`--harness` を指定しなければ、プロジェクトが持つ唯一の harness を
更新します。Claude Code など別の harness も持つプロジェクトでは、何も変更せずに
指定を求めます。`--harness kiro-ide` を追加してください。2.11.4 より前のリリースも
これを Kiro と解釈します。この方法には、セットアップコマンドを AI-DLC 2.11.0 以降で
実行したプロジェクトが必要です。2.11.0 の場合、プロジェクトを初期化するかと
尋ねられたら `y` と答え、その後もう一度実行して、新しいリリース自体のツールに
セットアップを確認させてください。それより前のリリースからコピーしたプロジェクトや、
セットアップコマンドを一度も実行していないプロジェクトでは、ブロック全体を実行します。
このコピーはすべての plugin を有効に戻すので、無効にしていたものは改めて
無効にしてください。

コピーブロックの最初の削除ループは、v2.5.57 での hook 名の移行です。2 番目の削除は、
古い配布物に含まれていた Kiro CLI 形式の agent JSON と、IDE 0.x の
`.kiro.hook` 登録（Kiro IDE 1.x は決して実行しない）を取り除きます。上書きコピーでは
廃止されたファイルを削除できないためです。コピーは `.kiro/settings/cli.json` も
置き換えます。このファイルは Kiro CLI に v3 engine と `aidlc` agent を要求します
（どの Kiro CLI リリースがここから engine を読むかは後述のリストを参照）。この
ファイルは `.kiro/` の他の部分と同様に AI-DLC が管理します。配布版と内容が異なる
場合、`aidlc config` は上書きせずに競合として停止し、`--force` を指定すると
置き換えます。自分の Kiro CLI 設定は、代わりにユーザーレベルの
`~/.kiro/settings/cli.json` に置いてください。Kiro CLI はそのファイルも読み、
プロジェクトのファイルが優先されるのはそこで設定しているキーだけです。
プロジェクトが `.kiro/settings/cli.json` に設定を保持していた場合、コピーブロックは
それを `cli.json.before-aidlc` として保存するので、そちらに移せます。以前の実行で
保存されたコピーは保持されるため、ブロックを再実行しても上書きされることは
ありません。ブロックを実行するたびに AI-DLC の `.kiro/settings/cli.json` が
書き戻されるので、以後の変更はユーザーレベルのファイルに行ってください。
どちらの削除処理も、新規インストールでは何もしません。この後始末の後、
`cp -R <src>/. <dst>/` という形式は、`your-project/.kiro` が既に存在するかどうかに
かかわらず、ツリーの**中身**をコピーします。単純な
`cp -r "$RUNTIME_ROOT/kiro-ide/.kiro" your-project/.kiro` では、既存の `.kiro/` の
中に 2 つ目の `.kiro` が入れ子になり、IDE は新しいファイルをまったく認識しません。

`aidlc/` ディレクトリは workspace のシェルで、engine が読む構築済みの
`aidlc/spaces/default/memory/` メソッドツリーを含んでいます。これは `.kiro/` と
**同じ階層**にあるため、別にコピーしてください。これがないと、`/aidlc --doctor` の
「workspace shell ready」チェックが失敗します。

コピーしたプロジェクトでは、`aidlc` agent は AI-DLC の engine コマンド
（`bun .kiro/tools/aidlc.ts engine ...`）、tool スクリプト、読み取り専用コマンド
（`--verbose` の有無を問わず `doctor` と `--doctor`、`version`、
`--version`、`status`、`--status`、`config --help`、`config --show`、
`--json` の有無を問わず `config <section> --show`、および
`config <section> --help`）と、チェックを再び有効にする操作
（`config flags --clear-bypass <switch> --yes`）を、カードを出さずに実行します。
ネイティブインストールでも、同じコマンドを `aidlc ...` の形でカードなしに実行します。
それ以外の `config` による変更（ガイド付きセットアップである引数なしの `config` を
含む）、マシン上の AI-DLC インストールを変更するコマンド（`use`、
`update`、`rollback`、`uninstall`、`system`）、および `$`、
バッククォート、`>`、`<`、`&`、`@(`、`@{`、改行のいずれかを含む AI-DLC コマンドは、
先に Kiro のカードを表示します。AI-DLC に開始を依頼する作業や、計画への変更依頼に
これらの文字が含まれる場合、agent は代わりに
`aidlc/.aidlc-engine/request-text/` に書き出すファイルを通じてあなたの言葉を
渡すため、その言葉のせいでカードが表示されることはありません。

Bun 形式のソース投影が必要なフレームワーク開発者は、リポジトリをクローンして
`bun install --frozen-lockfile` と `bun scripts/package.ts` を実行し、
代わりに Git 管理外のローカル出力 `dist/kiro-ide/` を使えます。

配布される `.gitignore` は、workspace のコミット対象と除外対象の区分を持っています。
ユーザーごとのカーソル（`aidlc/active-space`、`aidlc/spaces/*/intents/active-intent`）と
マシンローカルの runtime（`aidlc/.aidlc-engine/clone-id`、`runtime-graph.json`、sensor の
キャッシュ、`spaces/*/knowledge/.sources.local.json`）は追跡されず、共有する記録
（メソッドの memory、state、audit シャード、成果物）は git で持ち運ばれます。
コピーブロックの最後の行であるコピー版のセットアップは、これらの行と `AGENTS.md` の
AI-DLC 部分を、あなたのファイルにある既存の内容すべての後ろに追加します。
プロジェクトにファイルがなければ作成するので、最初の workflow の前に AI-DLC の
rule が配置されます。

インストールされる内容は次のとおりです。

- `.kiro/skills/aidlc/SKILL.md` と `workflow.md`: aidlc agent に対する AI-DLC の
  指示。agent は、隣にある `question-rendering.md` と `composer.md` と合わせて、
  すべてのチャットの最初の行からこれらを持っているため、依頼に取りかかる前に
  ファイルを読みません。
- `.kiro/agents/aidlc-aidlc.md` — 同じ conductor を workspace の agent セレクターに
  公開したもの（専門家である `aidlc-*-agent.md` より前に並ぶ名前にしています。
  Kiro は agent をファイル名順に一覧するため、ピッカーと `/` メニューで `aidlc` が
  先頭になります）。`invoke_sub_agent`（Kiro IDE）または
  `orchestrate_subagent`（Kiro CLI）を通じて委譲します。これらのディスパッチ用
  tool は、各ペルソナをそれ自身の tools と拒否ルールの下で実行します。
- `.kiro/agents/aidlc-*-agent.md` — 14 個すべての委譲用ペルソナで、`tools:` の
  許可と `permissions.rules` を持ちます。委譲された呼び出しでは、Kiro はペルソナの
  拒否ルールを適用する一方、コマンドは conductor の許可の下で実行します。そのため
  各ペルソナは、委譲先が実行してよい AI-DLC コマンドを除いて、その許可を拒否
  しています。委譲先は、コマンドをどのように引用符で囲んだり空白を入れたりしても、
  workflow を進めたり、stage の state を変更したり、intent や space を切り替えたり
  作成したりすることはできません。Bolt の worktree を作成、マージ、破棄、復元
  するのは pipeline-deploy ペルソナだけです。agent-v1 の JSON は配布されません。
  これらのシェルルールは、AI-DLC 自体のコマンドと `bun --version` を確認なしで
  実行します。プロジェクト自体のテストやビルドのコマンドは引き続き確認を求めます。
- `.kiro/settings/cli.json` — `"chat.agentEngine": "v3"` と
  `"chat.defaultAgent": "aidlc"` を設定します。Kiro CLI の v2 engine は
  `.kiro/hooks/` の登録を一切実行せず、hook は内側からそれを検出できないため、
  Kiro CLI は `kiro-cli --v3` で起動してください。Kiro CLI 2.33.0 は engine を
  コマンドラインか、あなた自身の Kiro CLI 設定からのみ受け付けます。プロジェクト
  ファイルの engine の値は無視し、`kiro-cli settings --workspace
  chat.agentEngine` は拒否します。Kiro CLI 2.24.1 から 2.32.x はこのファイルから
  engine を読みます。Kiro IDE はこのファイルを読みません。`kiro-cli acp` は
  このファイルの `chat.defaultAgent` は読みますが engine の値は読まないため、
  ACP クライアントは `kiro-cli acp --agent-engine v3` で起動し、
  `initialize` リクエストで
  `clientCapabilities._meta.kiro.hooks` を `{ enabled: true, v2: true }` として
  宣言する必要があります。そうしないとセッションは hooks を一切実行しません
  （[Kiro CLI hooks not running](../15-troubleshooting.md#kiro-cli-hooks-not-running)
  を参照）。
- `.kiro/steering/aidlc-active-memory.md`: 常に読み込まれる steering で、
  conductor と委譲先 agent のために、アクティブな space の memory の本文を
  保持します。AI-DLC はチャットごとに
  `aidlc/spaces/<active-space>/memory/` からこれを書き出し、git の管理外に
  置きます。編集するのは memory ファイルであり、このファイルは決して編集しないで
  ください。チャットは開始時点のコピーを保持するため、memory を編集した後は、
  新しいチャットを始めるまで stage の rule が各ステップと一緒に届きます。
- `.kiro/steering/aidlc-onboarding.md` — 常に読み込まれる harness のセットアップとコマンド。
- `.kiro/hooks/aidlc-*.json` — Kiro の v2 hook 形式で書かれたフレームワークの hooks。
  どちらの利用環境もセッション開始時にこれらを登録します。Kiro IDE では Agent Hooks
  パネルに表示されます。そこで 1 つをオフにすると、そのファイルに `"enabled": false`
  が書き込まれます。その状態でコミットされたファイルは、そのようなパネルがない
  Kiro CLI でもオフになります。`/aidlc --doctor` はこれを報告し、次の AI-DLC の
  ステップが変更ごとに 1 回だけ知らせます。また `aidlc-record-human-turn` がオフの
  間は、承認時に、フォルダを信頼するようにではなく、Kiro IDE では Agent Hooks で
  再びオンにするように、Kiro CLI ではそのファイルの `"enabled": false` を `true` に
  変更してから、Kiro を終了してそのフォルダで `kiro-cli --v3` を起動し直すように
  伝えます（このファイルはセッション開始時に読まれるためです）。AI-DLC が代わりに
  hook を再びオンにすることはありません。IDE 0.x の `.kiro.hook` 形式は配布されなく
  なりました。Kiro IDE 1.x はこれを決して実行しません。

## 初回実行<a id="first-run"></a>

Kiro IDE は、フォルダを信頼してウィンドウを再読み込みした後にはじめて、その
フォルダの hooks を実行し、`aidlc` agent を読み込みます。信頼していないフォルダは
Restricted Mode で開き、ウィンドウ上部にバナーが、ステータスバーに
"Restricted Mode" が表示されます。それまでは AI-DLC の hooks は実行されず、
`aidlc` agent は agent ピッカーに現れず、最初の承認の質問はあなたの返答を
確認できません。

信頼するのは、中身を把握しているフォルダだけにしてください。自分のプロジェクトか、
中身を確認したプロジェクトです。信頼すると、そのフォルダの `.kiro` hooks が
あなたのマシンでコマンドを実行できるようになるため、他人から受け取った
プロジェクトは、レビューするまで Restricted Mode のままにしてください。

Kiro はこの信頼をもっと早い段階で尋ねることがあります。信頼する前にそのフォルダで
Kiro IDE のターミナルを開くと（たとえばそこで `aidlc config` を実行するため）、
Kiro はまず "Do you trust the authors of the files in this folder?" と尋ねます。
把握しているフォルダなら **Trust Folder & Continue** を選びます。これは手順 1 と
同じ方法でフォルダを信頼するので、`aidlc config` が完了したら手順 2 に進んで
ウィンドウを再読み込みしてください。それ以外は **Cancel** を選びます。

1. Kiro IDE で `your-project/` を開きます。ウィンドウ上部に Restricted Mode の
   バナーが表示され、フォルダの中身を把握している場合は、バナーの **Manage** を
   選び、開いた Workspace Trust ページで **Trust** を選びます。
2. Command Palette（Ctrl+Shift+P、macOS では Cmd+Shift+P）を開き、
   **Developer: Reload Window** を実行します。
3. チャットパネルの agent ピッカーで **aidlc** agent を選びます
   （[Kiro IDE のチャットで AI-DLC を開始する](#start-ai-dlc-in-a-kiro-ide-chat)を参照）。
4. チャットで `/aidlc --doctor` を実行してセットアップを確認し、続いて
   `/aidlc <description>` で workflow を開始します。

Kiro CLI では、`your-project/` で `kiro-cli --v3` を起動します。Kiro がこの
workspace を信頼するかを尋ね、フォルダの中身を把握している場合は **Trust,
continue** を選びます。その後、手順 4 に進みます。

Kiro CLI 2.24.1 以降が PATH にあり、セットアップを Kiro IDE の外（IDE の
ターミナル以外）で実行すると、セットアップはこの Kiro CLI の手順を先に、
Kiro IDE の手順をその後に表示します。doctor の "AIDLC hooks have not run in this project yet" に対する
修正案も同じです。

`kiro-cli` が PATH にある場合、セットアップは Kiro CLI のセッションモデルも
提案し、個人の Kiro 設定（`~/.kiro/settings/cli.json`）に保存します。これは
Kiro CLI の設定です。Kiro IDE は自身のモデルピッカーで選んだモデルを使います。
この行でセットアップが保存するのはモデルだけで、effort は保存しません。また
Kiro auto より特定のモデルを推奨することはありません。Enter を押すと Kiro auto の
ままになります。Kiro IDE 自体のターミナルでは、推奨セットアップはこれを尋ねず、
Kiro auto の場合は各ホストがどこでモデルを選ぶかを表示します（Customize では
手順 2 で引き続き尋ねます）。
後から `aidlc config models --session-model <id>` で保存できます。

チャットメッセージを送った後でも doctor が "AIDLC hooks have not run in this project yet" を
報告する場合は、手順 1 から 3 を繰り返してください。
[Troubleshooting: Kiro IDE hooks not running](../15-troubleshooting.md#kiro-ide-hooks-not-running) を参照してください。

## 使い方<a id="usage"></a>

Claude Code の harness と同一です。`/aidlc <description>` で workflow を開始し、
`/aidlc --status` で現在位置を報告します。`/aidlc --doctor`、`--stage`、
`--phase`、`--depth`、`--test-strategy`、`--config [section]` もすべて動作し、
stage ごと（`/aidlc-domain-design`）と scope ごと（`/aidlc-feature`）の runner
skill もインストールされます。配布されるシェル部分が workspace の骨組みを作り、
AI-DLC は最初の `/aidlc` で自動的に最初の intent を作成します。

### Kiro IDE のチャットで AI-DLC を開始する<a id="start-ai-dlc-in-a-kiro-ide-chat"></a>

Kiro IDE は、新しいチャットをすべて `aidlc` ではなく独自の **Default** agent で
開始します。`.kiro/settings/cli.json` の `"chat.defaultAgent": "aidlc"` の行は
Kiro CLI の設定です。`kiro-cli` のセッションに限って `aidlc` をデフォルト agent に
するもので、Kiro IDE はそのファイルを読みません。そのため、Kiro IDE で新しい
チャットを開くたびに次のようにします。

1. チャットパネルの agent ピッカーを開き、**aidlc** を選びます（そこに並ぶ
   AI-DLC の agent の先頭で、説明は "AI-DLC. Choose this agent in
   the agent picker" で始まります）。この
   agent では、AI-DLC のコマンドが確認なしで実行され、AI-DLC が専門の agent を
   呼び込めます。また、チャット開始時点で AI-DLC の指示を持っているため、
   最初の入力に取りかかる前にファイルを読みません。
2. 依頼全体を入力してから Enter を押します。たとえば `/aidlc --doctor` や
   `/aidlc build a to-do app` です。引数なしの `/aidlc` でも動きます。`/` メニューが
   開いている間に Enter を押すと、行が先頭の項目（`/aidlc` 自体）に補完され、
   次の Enter で送信されます。
3. `/` メニューから `aidlc` を選んでも、チャットが使う agent は変わりません。
   チャットが **Default** のままだと、最初の依頼に対する AI-DLC の最初の動作は
   自身のコマンドの実行で、Kiro はその承認を求めます。以後も、Kiro の
   **Approve for me** モードがオンでない限り、実行するコマンドごとに確認されます。
   これを避けるには、先に agent ピッカーで **aidlc** を選んでください（手順 1）。
   **Default**（または **Default v2**）では、`/aidlc` の依頼を入力すると、AI-DLC が
   チャットでこのことを 1 回だけ伝えます。ただし、Kiro の承認カードで AI-DLC の
   コマンドに対して既に **Always allow** を選んでいる場合や、Approve for me が
   オンの場合は伝えません。
   `/` メニューの `aidlc-...-agent` という項目は、AI-DLC が workflow 中に呼び込む
   専門の agent です。自分で起動するものではありません。

`aidlc` agent を選んでいれば、普通の言葉で依頼することもできます。たとえば
"start an AI-DLC workflow for a to-do app" や "continue my AI-DLC workflow" です。
Kiro のウェルカムパネル（Spec、Plan、Bug Fix、Quick Spec）は Kiro 独自の
workflow を一覧表示します。AI-DLC はそこに表示されないので、上記のように
チャットから開始してください。

### Supervised、Autopilot、Approve for me<a id="supervised-autopilot-or-approve-for-me"></a>

Kiro IDE では、チャット入力欄の右下にある **Autopilot** スイッチ
（**Settings > Agent > Agent Autonomy** にもあります）で、agent の操作を Kiro
自体がどのくらいの頻度で承認を求めるかを設定します。Kiro が **Approve for
me** を提供するチャット（Kiro IDE 1.4.154 以降）では、このスイッチの代わりに
**Supervised**、**Accept file changes**（旧 Autopilot）、**Approve for me** の
3 モードのメニューになります。モードは workflow の途中でも、いつでも変更
できます。どの AI-DLC のチェックポイントであなたを待つかは変わりません。

- **Supervised**（スイッチはオフ）: ファイルを変更したターンの後に毎回、Kiro が
  **Review changes** カードを表示し、**Accept** か **Reject** を選ぶまで待ちます。
  AI-DLC は質問、stage の文書、計画をファイルに保持するため、workflow では
  AI-DLC 自体の質問に加えて、このカードが何度も表示されます。
- **Accept file changes**、またはスイッチが表示される Kiro では **Autopilot**
  （スイッチはオン）: ファイルの変更はカードなしで反映されます。何が変わったかは、
  チャットの **View changes** を選んで確認します。
- **Approve for me**: ファイルの変更はこちらもカードなしで反映されます。コマンドや
  その他の操作については、まずあなたの deny、ask、allow ルールと、AI-DLC が
  インストールするルールが判定します。したがって AI-DLC のルールが止めるものや
  確認するものは、他のモードと同じように止められるか確認されます。どのルールでも
  決まらない操作は、あなたに尋ねる代わりに Kiro のモデルが判断します。安全と
  判断すれば承認し、安全でないと判断すればブロックし、確信がなければあなたに
  尋ねます。
- Kiro CLI 2.36 以降（v3 engine）では、Kiro が提供する場合、同じ選択肢が
  `/permissions` → **Policies** にあります。**approve for me** は Kiro IDE と同じ
  ように動作し、Kiro はこの選択をこのプロジェクトで保持し、オンの間は
  ステータス行に **approve for me** と表示されます。
- Supervised と Accept file changes（Autopilot）では、`aidlc` agent がまだ許可して
  いないコマンド（プロジェクトのテストコマンド、`git push`、再帰削除など）に
  ついて、Kiro が **Allow** を求めます。あなた自身のコマンドには AI-DLC のルールが
  適用されないため、一度 **Always allow** を選ぶと、Kiro はリダイレクトや連結を
  含めてそれを記憶します。
- どのモードでも、AI-DLC 自体のコマンドにリダイレクト、連結、置換（`>`、`&&`、
  `$(...)`）が含まれる場合は確認されます。そのため、許可された AI-DLC コマンドを
  別のコマンドへ拡張することはできません。また、意図的に許可していない 2 つの
  AI-DLC コマンドについても、Kiro は事前に確認します
  （[ネイティブチャネル](#native-channel-recommended)を参照）。
- Kiro CLI（v3 engine）では、並列ビルドの worker や reviewer が確認を求めると、
  Kiro はそれらの要求を "tool approval pending" のボックスにまとめます。
  (f) **Approve all pending and auto-approve future subagent requests** を選ぶと、
  後から開始する reviewer を含め、要求されたものをあなたに尋ねずに実行します。
  ただし Kiro CLI 3.1.0 では、同じチャットの後のほうで（たとえば AI-DLC の質問に
  答えた後に）このボックスが再び表示されることがあります。再び表示された場合は、
  もう一度 (f) を選べます。メインのチャットからの要求は引き続き確認され、Kiro は
  (f) について設定を一切書き込みません。
- Kiro CLI 3.1.0（v3 engine）では、あなた自身のコマンドに対するメインチャットの
  承認カードに **Always allow** の項目はありません。**Allow
  once** と **Create allow rule to approve future similar actions** があります。
  Kiro が最初に提示するルールは、そのコマンドに対する **exact match · session**
  です。これを選ぶと同じコマンドはカードなしで再実行できますが、別のテスト
  ファイルのように引数が異なるコマンドは、そのルールの対象外です。

どのモードでも、AI-DLC は各質問、すべての承認ゲート、そして plan approval が
オンの場合の Code Generation の **Approve Plan**（express と poc を除くすべての
配布 scope でデフォルトでオンで、切り替えはあなた次第。
[Plan approval](../13-customization.md#plan-approval) を参照）で停止し、あなたの
入力した返答を待ちます。Kiro のモードでこれらを省略することはできません。
AI-DLC の hooks はすべてのモードで実行されます。ある hook は、計画が承認される
まで、または plan approval がオフの場合は確認なしで計画を実装することを AI-DLC が
記録するまで、コードの変更を拒否します。また AI-DLC は、あなたが質問への返答を
入力した後にのみ、回答や承認を受け付けます。定型の承認を省略する AI-DLC の
設定は、Construction での独自の選択肢 **Continue automatically** です
（[Your First Workflow](../02-your-first-workflow.md#construction-phase) を参照）。
Kiro の Accept file changes や Approve for me ではありません。

ファイルの変更を起きるたびにすべて読みたい場合（初めての workflow や、あらゆる
変更が重要なコードなど）は Supervised を使います。クリックを大幅に減らしたい
場合は Accept file changes（Autopilot）を使います。AI-DLC のチェックポイントには
引き続きすべてチャットで答え、変更は後から確認できます。Approve for me では、
コマンドの承認も Kiro のモデルが代わりに答えることがあります。モデルに確信が
ないものと、あなたのルールや AI-DLC のルールが確認するものは、引き続きあなたに
届きます。

### チャットがいっぱいになったとき<a id="when-the-chat-fills-up"></a>

Kiro はチャットがどのくらい埋まっているかをあなたに表示しますが、作業中の AI-DLC
には数値を渡しません。Kiro IDE と Kiro CLI の v3 engine は、チャットが 80% に
達すると自動的に要約し、以後 agent はその要約をもとに作業します。AI-DLC は
Kiro 自体のチャット記録（`~/.kiro/sessions/`、読み取り専用）を読み、Kiro が
チャットを要約した後の最初の承認の質問または Unit のチェックポイントで、そのことを
1 行で伝え、一時停止して新しいチャットで続けることを提案します。Kiro の自動
コンパクションをオフにしている場合は、チャットが 80% 埋まった時点で同じ提案を
します。作業の最初のターンの時点でチャットが半分以上埋まっていて、かつ埋めた
ときと同じモデルで動き続けている場合、そのモデルで新しいチャットを始めても
同じくらい埋まった状態で始まるため、提案する代わりにそのことを伝えます。決めるのは
あなたの回答です。勝手に一時停止することはなく、この行はチャットごとに 1 回だけ
表示されます。

この行は stage の途中には現れません（もともと尋ねられる質問と一緒にだけ表示
されます）。このマシンに記録がないチャットや、Kiro の更新でチャットの記録方法が
変わった場合も表示されません。Kiro IDE で 1 つのウィンドウに AI-DLC のチャットを
2 つ開いている場合は、最後に開始したチャットについての内容になることがあります。
同じことはいつでも手動で行えます。

1. stage の区切りで停止します。承認すると同時に今はここで止めたいと同じ返答で
   伝えるか、`/aidlc park` と入力します。`/aidlc --status` には
   `Paused at <stage> (you stopped it); pick it back up with /aidlc --resume` と
   表示されるようになります。
2. 新しいチャットを開始します。Kiro IDE では新しいチャットを開き、agent ピッカーで
   **aidlc** を選びます（新しいチャットは Kiro の Default agent で始まります。
   [Kiro IDE のチャットで AI-DLC を開始する](#start-ai-dlc-in-a-kiro-ide-chat)を参照）。
   Kiro CLI では `/chat new` と入力します。
3. `/aidlc --resume` と入力します。`/aidlc --status` は Paused と表示しなくなります。

古いチャットで話し合ってもファイルに書かなかった内容は引き継がれません。そのため
stage の終わりが最適なタイミングです
（[Changing Model Mid-Workflow](../11-session-management.md#changing-model-mid-workflow) を参照）。

## Kiro での hooks の仕組み<a id="how-hooks-work-on-kiro"></a>

Kiro IDE と Kiro CLI v3 は、`.kiro/hooks/` 配下の v2 hook JSON ファイル
（`{"version":"v1","hooks":[{name,trigger,matcher,action}]}`、PascalCase の
trigger）を通じて hooks を登録します（agent JSON 内に `hooks` ブロックを持つ
Kiro CLI (V2) の配布物とは異なる仕組みです）。ネイティブの hook コマンドは
`aidlc engine adapter kiro-ide` を経由し、ソース／開発用コピーは投影された
`aidlc-kiro-adapter.ts` shim を経由します。どちらも IDE のイベントを、共有の
core hooks が期待する形に正規化します。どの Kiro tool が書き込み、シェル、委譲、
読み取りに当たるかは、adapter の隣にある `aidlc-kiro-tool-names.ts` の 1 つの表で
定義しています。adapter はこれを読みます。hook の登録は手書きの JSON で、
matcher には同じシェル、委譲、監査対象の書き込みの名前を列挙しています。

Kiro IDE 1.x と Kiro CLI v3 は hook のコンテキストを **stdin の JSON** として
渡します（snake_case:
`{ session_id, tool_name, tool_input, tool_response }`。古い 0.12 ビルドは代わりに
同等の camelCase の内容を `USER_PROMPT` 環境変数に設定し、adapter は両方を
受け付けます）。以前のビルドは PostToolUse の書き込み／シェル tool の入力を空の
ままにしていたため、入力にパスがない場合、adapter は結果テキストから書き込み先の
パスを復元します。また audit の末尾を扱う hooks（`rebuild-stage-graph`、
`sync-workflow-state`）は audit trail を起点に実行されます。グラフ再構築の経路は
シェルの結果とセッション ID も保持するため、成功した `intent-create` は呼び出した
セッションに紐付きます。現行のイベントは正確な `session_id` を持ちます。一方
レガシー経路では、実測した `VSCODE_IPC_HOOK`/`VSCODE_PID` 環境変数から安定した
ホストインスタンス ID を導出し、SessionStart で保持します。現行の Stop も同様に
イベント固有の `session_id` を優先し、intent の作成や選択の後に、並行する別の
チャットの引き継ぎを消費してしまうことを防ぎます。レガシーの agentStop は保持した
ID にフォールバックします。後の 1.x ビルドは一部の PreToolUse と委譲の入力を
埋めるようになり、adapter はそのフィールドを保持します。Windows では、決定論的な
ユーティリティはこれらの接点を使って IDE のシェル結果の転送を回避します。送信
されたプロンプトを公開するビルドは UserPromptSubmit でユーティリティを実行し、
1.0.242 のようなビルド（プロンプトのフィールドが空）は、正確な `execute_pwsh` の
PreToolUse コマンドにフォールバックします。ユーティリティはターンごとに 1 回だけ
実行され、その UTF-8 テキストはターミナルのプロトコル／制御バイトなしで中継され、
重複するシェル呼び出しは拒否されます。現行のチャットはターンと出力の状態を
`session_id` ごとに保存し、セッション ID のないコンテキストは 1 つのレガシー互換
バケットを使います。1.0 より前の camelCase ペイロードは `toolArgs.command` を
通じて同じフォールバックを取ります。生のプロンプトテキストは新しい世代向けの
互換形式にすぎません。

ペイロードの取得は、**ペイロードに依存する対象に限定**されます
（`audit-and-sensors`、`log-subagent`、
`plan-approval-guard`、`rebuild-stage-graph`、`review-freeze`、
`state-transition-guard`、およびそれらを実行する `guard-tool-call`、
`person-message`、`after-shell` カード）。これに加えて、ターミナルコマンドの接点、
現行の `session_id` のための `session-start` と `continue-workflow`、正確な承認の
応答のための `record-human-turn` が対象です。空でない `USER_PROMPT` は 0.12
ビルドでは直ちに消費されます（このビルドは stdin を開くものの何も書き込みません）。
それ以外の場合、adapter は Kiro が閉じるまで 1.x の stdin チャネルを読むため、
負荷の高いマシンで遅れて渡されたメッセージも全体が記録されます。閉じない
チャネルに備えて 60 s の安全上限があります。何も届かなかった場合、あなたの
ターンは記録されず（何も入力しなかったとはみなしません）、agent には、この
チャットの最後のメッセージが AI-DLC の記録に届かなかったため、それが AI-DLC の
質問への回答だった場合はもう一度同じ質問をする、と伝えるよう指示されます。
その他の対象はどちらのチャネルにも触れず、遅延ゼロの経路を保ちます。

| Hook | Trigger（matcher） | 目的 |
|------|-------------------|---------|
| `aidlc-session-start` | `SessionStart` | 新しいセッションが最初のプロンプトを受け取ったときに、workflow 再開のコンテキストを注入する（両方の利用環境。既存セッションの再開では発火しない）。Kiro IDE 1.1.14 は新しいチャットで SessionStart hook を実行しないため、代わりに `aidlc-record-human-turn` がこの処理を行う |
| `aidlc-record-human-turn` | `UserPromptSubmit` | メッセージごとに 1 枚のカード。まず直前の書き込みやコマンドが残した処理を完了し（下の "after a write" と "after a command" の 2 行）、次にすべてのプロンプトで human-turn イベントを記録し（人の在席を確認する gate）、その後、プロンプトテキストが利用できる場合は、コマンドを入力したチャットのために status、doctor、help、ナビゲーションなどのターミナルユーティリティをモデルより先に実行する。直前に確認したチャットとは別のチャット、またはまだ開始していないチャットからのプロンプトでは、`aidlc-session-start` と同様に、まずそのチャットのセッションを開始するため、チャットは `AIDLC Runtime Session:` の行または再開コンテキストを受け取る。Kiro 自身が作るプロンプト（Workflows のステップの指示、workflow が完了した通知）はあなたのターンに数えない。`HOST_TURN` として記録し、セッションを開始せず、どの質問にも回答しない |
| `aidlc-continue-workflow` | `Stop` | 転送ループの監査（助言のみ。IDE では Stop trigger はブロックできないため、強制は conductor 自身の Stop プロトコルに依存する） |
| `aidlc-guard-tool-call` | `PreToolUse`（読み取り以外のすべての tool） | 1 枚のカード。まず直前の書き込みやコマンドが残した処理を完了し（下の "after a write" と "after a command" の行）、次に下の 4 つのチェックをこの順で同じ呼び出しに対して実行する。各チェックは横に示した tool に対してのみ実行する。どれかが拒否しても全チェックを実行し、いずれかが拒否すれば呼び出しは拒否され、各理由は 1 回ずつ示す。読み取り（`read_file`、`list_directory`、検索）はカードなしで実行する。承認に回答することも workspace を変更することもできないため。helper agent が回答を返す操作（`subagent_response`）も同様で、その回答に基づいて動く呼び出しがチェックされる |
| `plan-approval-guard` | `aidlc-guard-tool-call` 内（読み取り以外のすべての tool） | 引数がある場合は対象を正確に分類して、Code Generation の Plan Approval を強制する。シェル tool は IDE の 3 つの名前 `execute_bash`、`execute_pwsh`（Windows）、`shell` のすべてで認識する。いずれも `Bash` として共有 guard に転送し、レガシー復旧にも同じように振り分ける。アクティブな workflow がなければシェル呼び出しは拒否しない。`execute_pwsh` は PowerShell として扱うため、計画が承認待ちの間も、読み取り専用の cmdlet（`Get-Content`、`Select-Object`、`ConvertFrom-Json` など）、`2>$null`、`aidlc.cmd` やインストール済み engine のフルパスは実行できる。`Out-File`、`Set-Content`、`Add-Content`、`Tee-Object`、ファイルへの `>` は実行できない。引数のないレガシーペイロードは、この hook に関する限り、実測した `fs_write`/`str_replace` による plan-question の書き込みだけを許可する。`review-freeze` と `state-transition-guard` はそのような書き込みを拒否するため、実行されない。0.12 は出力を破棄するので PostToolUse は何も出力しない。呼び出し元の Code Generation の `next`／最後の `continue` directive が、保護された選択権限を 1 つ持つ。復旧には、まず平易な復旧の質問に対する人の「はい」が必要で、agent がそれを記録する。別の稼働中ウィンドウは復旧を開始できないが、所有者の PID が終了するか IPC のみのエンドポイントが消えた後は、置き換わったウィンドウが復旧できる。引き継ぎでは、チャレンジをローテーションする前に古い応答の証拠を消去する。書き込み前に中断されたウィンドウは、PostToolUse が実行されなくても復旧ラッチのままになる。明確な `toolSuccess:false` や認識できる失敗の文言は、変更が起きていないためラッチを解除し、結果が不明な場合はラッチしたままにする。adapter が所有する復旧は、再発行に成功した後、人への質問を保持しつつ違反／ウィンドウの状態だけを消去する。`UserPromptSubmit` は正確な復旧／承認ラベルを送信できるが、それを開示したり移譲したりはできない。未知の変更系 tool はフェイルクローズし、共有ファイル／audit に平文の秘密情報は残らない。 |
| `review-freeze` | `aidlc-guard-tool-call` 内（書き込みとシェル） | 新しい終端レビュー receipt が対象にしている間、gate の前に、stage のレビュー済み出力への書き込みやシェルによる変更を拒否する。書き込み tool は対象パス付きの Write/Edit として、シェル tool は Bash として、チャットのセッションとともに共有 hook に届く。委譲された agent 自身の書き込みも同じように判定する。`execute_pwsh` のコマンドは、ここと `state-transition-guard` では PowerShell として読む（バックスラッシュのパス、`Set-Location`）。入力を読み取れない呼び出し（Kiro IDE 1.1.70 または Kiro CLI 2.24.1 より古いビルドは引数なしの呼び出しを送ることがある）は、workflow の内外を問わず、また `AIDLC_DISABLE_REVIEW_FREEZE_HOOK=1` でも、hook を実行する前に拒否し、サポート対象ビルドを示す行を表示する。 |
| `state-transition-guard` | `aidlc-guard-tool-call` 内（書き込みとシェル） | AIDLC の hooks、セッション制御、runtime の記録、audit trail への tool 呼び出しによる書き込みを拒否する。state tool は、`aidlc-state.ts` のライフサイクル操作を直接呼ぶことを自ら拒否し、`aidlc-orchestrate.ts report` を案内する。Kiro IDE は呼び出しに委譲先 agent の名前を含めないため、委譲先の呼び出しには conductor の rule が適用される。入力を読み取れない呼び出しは、`review-freeze` と同じように拒否する。 |
| `terminal-command-guard` | `aidlc-guard-tool-call` 内（`execute_bash\|execute_pwsh\|shell`） | プロンプトが空になる IDE バージョン向けのフォールバック。分類したユーティリティを 1 回実行し、重複する Windows のシェル呼び出しを拒否する。チャットのターンでターミナルコマンドを実行した後は、同じターン内のそのチャットの他のシェル呼び出しも、内容にかかわらず拒否する（ペイロードがチャットを指定する場合）。これにより `/aidlc --status` のターンが次の stage を渡すことはない。Windows では、cmd.exe が分割してしまう値を持つ `aidlc` コマンドも拒否する（下の Windows の引用符の行を参照）。すべてのシェルで、応答をファイルに送る AI-DLC engine コマンド（`>`、`>>`、または `Out-File`、`Set-Content`、`Add-Content`、`Tee-Object`、`tee` へのパイプ）を拒否するため、agent はコマンドを単独で実行し、Kiro が全体を返す結果から応答を読む。agent が応答を結果以外の場所へパイプしたり取り込んだりするステップコマンド（`orchestrate next` または `continue`。任意のプログラムへのパイプ、`$(...)`、`$x = ...`、ストリームの破棄）は拒否しない。次のカードが、そのステップの rule をチャットに渡したことを忘れるため、agent の次のステップに rule が再び含まれる |
| after a write（`fs_write\|str_replace\|fs_append`） | カードなし: 次のカードが実行 | 成果物の作成／更新をログに記録し、該当する sensors を起動する。`aidlc-guard-tool-call` は通過させた書き込みの対象ファイルを控えておく。次にいずれにせよ実行されるカード（次の guard、あなたの次のメッセージ、またはターンの終了）が、ファイルが変化していた場合に、書き込みを行ったチャットとともに、何よりも先に記録する。ファイルが変化しない書き込みは何も記録しない |
| `aidlc-log-subagent` | `PostToolUse`（`^(?!subagent_response$)(subagent_.+\|invoke_sub_agent\|orchestrate_subagent)$`） | 委譲先の ID とともに `SUBAGENT_COMPLETED` を記録する。`orchestrate_subagent` のパイプラインでは stage ごとに 1 行。どの委譲先の名前も adapter に届くように matcher は広くしている。補助的な `subagent_response` シェルは除外し、adapter も他のすべての入口でこれを捨てる。各委譲先を送り出した記録（`SUBAGENT_DISPATCHED`）は、guard カードが呼び出しを通した時点で書く |
| after a command（`execute_bash\|execute_pwsh\|shell`） | カードなし: 次のカードが実行 | 下の 2 つの hook を、この順で、コマンドごとに 1 回、次にいずれにせよ実行されるカードが、他の何よりも先に実行する。コマンドが新しい作業を作成した場合は、再構築にその名前が渡り、実行したチャットがその作業に参加する |
| `rebuild-stage-graph` | コマンドの後 | runtime グラフを再コンパイルする（audit の末尾を条件とする） |
| `sync-workflow-state` | コマンドの後 | audit の最新の `STAGE_STARTED` から `Current Stage` を前方向にのみ同期する（IDE は解析できるタスクのペイロードを公開しない）。その開始より後の Unit の再オープンは、`Current Stage` を再オープンが置いた位置のままにする |

`aidlc-session-end` には**登録がありません**。どちらの利用環境でも、Kiro の
`Stop` trigger は会話の終了時ではなく、アシスタントの各ターンの終わりに発火する
ため、登録すると同じセッション内のプロンプトの合間に誤った `SESSION_ENDED` が
追記されてしまいます。Kiro が本当のセッション終了イベントを公開するまで、
`SESSION_ENDED` は記録されません。

Kiro は、これらの登録が実行されるたびに "Run Command Hook" カードを表示します。ファイル変更、コマンド、別の agent への引き渡しの前に 1 枚、その後はなし、読み取りや helper が回答を返す場合もなし、あなたが送るメッセージごとに 1 枚、各ターンの終わりに 1 枚（ターン最後の書き込みやコマンドの後処理も行う）、helper が完了したときに 1 枚です。hook ファイルが古いプロジェクトでは、`config` で更新するまで、書き込み後のカード、コマンド後のカード、メッセージごとの 2 枚目のカードが残ります。更新すると `aidlc-write-audit-log.json`、`aidlc-after-shell.json`、`aidlc-terminal-command.json` が削除されます。

### hooks のデバッグ<a id="debugging-hooks"></a>

hook が期待どおりに動かない場合はデバッグログを有効にすると、各 hook が判断の
経路（どの gate を通ったか、解決されたパス、終了した理由）を
`<record>/.aidlc-engine/hooks-health/hook-debug.log` に追記します。**デフォルトは
オフ**で、通常の実行ではログは書かれず、オーバーヘッドもありません。有効化の
方法は 2 つあり、どちらでも構いません。

- **ファイルシステムのマーカー（Kiro IDE では最も簡単）:** プロジェクトで
  `touch aidlc/.aidlc-hook-debug`
  （PowerShell では `New-Item -ItemType File aidlc/.aidlc-hook-debug`）を実行します。
  次の hook 発火からすぐに有効になり、IDE の再起動は不要です。
  `rm aidlc/.aidlc-hook-debug` で再びオフになります。
- **環境変数:** `export AIDLC_HOOK_DEBUG=1`。hooks は IDE 起動時の環境を参照する
  ため、IDE を終了してから、変数を export したターミナルから開き直してください。
  Windows では代わりに PowerShell でユーザー変数として設定し
  （`[Environment]::SetEnvironmentVariable("AIDLC_HOOK_DEBUG", "1", "User")`）、
  IDE を終了して開き直します（オフにするには、`"1"` の代わりに `$null` を指定して
  もう一度実行します）。

## Kiro での違い<a id="whats-different-on-kiro"></a>

| 領域 | Claude Code | Kiro IDE と Kiro CLI |
|------|-------------|----------|
| hook の登録 | `settings.json` の `hooks` ブロック | `.kiro/hooks/aidlc-*.json` の v2 hook ファイル（Kiro IDE 1.x、Kiro CLI v3 engine） |
| gate と質問 | `AskUserQuestion` ウィジェット | 番号付きの文章の選択肢（番号で返答）。`[Answer]:` タグを持つ質問ファイルが引き続き正の情報源 |
| ステータス行 | 現在の stage + モデル + コンテキスト % | 利用不可。`/aidlc --status` と各 gate の進捗行を使う。チャットが埋まってきた場合は[チャットがいっぱいになったとき](#when-the-chat-fills-up)を参照 |
| ディスパッチする stage（2.1 pipeline、2.2 subagent、2.4 mob、3.5 subagent） | `Task` tool | `invoke_sub_agent`（Kiro IDE）または `orchestrate_subagent`（Kiro CLI）→ 14 個すべての Markdown ペルソナ。それぞれ自身の frontmatter の `tools:` と拒否ルール、および conductor のコマンド許可の下で実行 |
| Construction の swarm | 並列 `Task` を最低限とし、任意で ultracode Workflow | subagent のファンアウトのみ。`AIDLC_USE_SWARM=1` は何もしないと通知される |
| セッションの audit イベント | `SESSION_STARTED/RESUMED/ENDED`、`SESSION_COMPACTED` | 新しいセッションが最初のプロンプトを受け取ると `SESSION_STARTED`。Kiro IDE では、プロンプトが以前のチャットに戻ると `SESSION_RESUMED`（本当のセッション終了 trigger がないため `SESSION_ENDED` はなし。コンパクション前イベントもなし） |
| MCP サーバー | 5 つを同梱（`.mcp.json`: `context7` + AWS サーバー 4 つ） | 同梱なし。AI-DLC 自体のチャット、14 個の委譲用ペルソナ、plugin が追加する agent は、workspace とユーザーの `.kiro/settings/mcp.json` にあるすべてのサーバーを利用でき、呼び出しごとにまずあなたに確認する（Kiro CLI ではペルソナの 2 ステップ目から）。 |
| Windows で記録されるテキストの引用符 | 入力どおりに記録 | Kiro IDE は agent のコマンドを Windows PowerShell 5.1 で実行する。これは空の引数を落とし、値の中の二重引用符は `\"` と書かないと取り除く。agent は引用符をそのように書くため、回答やフィードバックは引用符付きで記録される。値に `&`、`<`、`>`、`^`、パイプ記号も含まれる場合は、代わりに内側を単一引用符にする。`aidlc` コマンドは cmd.exe を経由し、cmd.exe がこれらの文字に反応するためである。引用符の外でこれらが cmd.exe に届くコマンドは hook が拒否する。それでも質問や回答が 2 つに分割されて届いた場合、AI-DLC は記録を拒否して渡し方を示すため、audit trail に一部だけが残ることはない |
| workflow の途中で guard、summary confirmation、plan approval をオフにする | 自分の言葉で依頼して agent に設定コマンドを実行してもらうか、チャットで切り替えを入力する（例: `/aidlc config set summary-confirmation off`） | 同じ。ただし、hooks に空のメッセージを渡す Kiro IDE ビルド（1.0.242 など）は例外で、設定コマンドも拒否される。その場合、summary confirmation や plan approval については、拒否メッセージが示すターミナルコマンドを実行して、実行中の作業を含むすべての作業で今すぐオフにする（ネイティブインストールでは `aidlc config flags --bypass AIDLC_DISABLE_SUMMARY_CONFIRMATION --local --yes` または `--bypass AIDLC_DISABLE_PLAN_APPROVAL_GUARD`。`--clear-bypass` で再びオン）。他の guard については、Kiro IDE を更新して切り替えを入力する |

それ以外のすべて（state machine、audit trail、intent ごとの record dir
（`aidlc/spaces/<space>/intents/<YYMMDD>-<label>/`）配下の成果物、learnings の
手順、sensors、scopes、depth／test-strategy）は同じように動作します。実際に
同一だからです。ネイティブインストールは `aidlc` を通じてディスパッチし、
ソースコピーは `.kiro/tools/` の対応する tool を実行します。

プロジェクトの `aidlc/` workspace は harness に依存しません。harness 間で
プロジェクトを移すこと（または両方を併用すること）はサポートされていますが
未テストです。アクティブな workflow がある状態で競合する harness の設定を
検出すると、`/aidlc --doctor` が警告します。

### Unit の reviewer はその Unit だけを読む<a id="a-units-reviewer-reads-only-that-unit"></a>

Unit のレビュー中、reviewer はその Unit のファイルと、渡された共有の契約だけを
読むことになっています。Claude Code や他の harness では hook がそれを守らせ
ますが、Kiro では hook が reviewer の読み取りを区別できないため、代わりに Kiro が
reviewer に守らせます。Unit のレビューごとに、AI-DLC は reviewer のコピー
`.kiro/agents/aidlc-scoped-review-<id>.md` を書き出します。このコピーの
permissions は、他のすべての Unit の `construction/` フォルダ（別の作業にある
同名の Unit を含む）の読み取りを拒否します。AI-DLC はこのコピーをディスパッチ
します。Kiro はそのような読み取りを拒否し、該当ファイルを検索結果から除外します。
`cat` のようなシェルでの読み取りは対象外ですが、まずあなたに確認します。このコピーは
他の Unit のファイルを一切開きません。Unit の設計が統合点として名前を挙げている
ものでも同じで、reviewer はその点を指摘事項として記録します。レビューの実行中、
コピーは Kiro の agent 一覧と `/` メニューに表示されます。ディスパッチするのは
AI-DLC なので、選ぶ必要はありません。判定が記録されるとコピーは削除されます。
判定なしでレビューが終わったコピー（分離した `--single` 実行の外で、判定を
待たずにあなたが Unit や stage を承認した場合）は後で削除されます。その作業が
フォルダの現在の作業である間に、AI-DLC がその作業の記録を読める状態になっていれば、
その作業のチャットが開始するとき、またはその作業でレビューが依頼または記録される
ときに削除します。差し戻したレビューのコピーは、その Unit または stage を承認する
まで残ることがあります。閉じたチャットが残し、その後何も行われていないコピーは
残ります。AI-DLC は別のチャットで実行中のレビューと区別できないためで、あなたが
削除して構いません。AI-DLC の `.gitignore` ブロックにより、コピーはコミットされ
ません。書くべきコピーを AI-DLC が書けない場合や、Kiro にコピーの名前の agent が
ない場合（古い Kiro ビルドは読み込まないことがあります）、AI-DLC はコピーがない
ときと同じように reviewer 本体をディスパッチし、このレビューはチェックなしで
実行されることを 1 行で伝えます。その場合 doctor は hook drop を数えます。
AI-DLC が書けなかったコピーは `reviewer-scope` の下に原因を示し、Kiro が読み
込まなかったコピーは `kiro-adapter` の下に数え、そのファイル
（`<record>/.aidlc-engine/hooks-health/kiro-adapter.drops`）にコピー名が記載
されます。Kiro CLI 2.31.0 と Kiro IDE 1.3.0、および Kiro CLI 2.31.1 での
workflow 全体で測定しました。Unit を並列ビルドする場合や、reviewer の読み取り
scope チェックがオフの場合は、コピーを作りません。オフになるのは、Guard Policy
`off`（enterprise 以外のすべての plan のデフォルト）、`guard.reviewer-scope off`、
または `AIDLC_DISABLE_REVIEWER_SCOPE_HOOK=1` の場合です。その場合、reviewer は
指示だけによって自分の Unit に限定されます。そのような plan でコピーを使うには、
その作業で reviewer の読み取り scope チェックをオンにするようチャットで依頼して
ください（または `/aidlc config set guard.reviewer-scope on` と入力します）。
コピーは書き出された時点の permissions を保持するため、チェックをオフにした
場合は次の Unit レビューから適用されます。

### 特定の agent に専用のモデルと effort を割り当てる<a id="one-agent-on-its-own-model-and-effort"></a>

Kiro では、agent にモデルや effort を設定しない限り、すべての AI-DLC agent が
チャットのモデルと effort（Kiro IDE で選んだモデル、または Kiro CLI のセッション
モデル）で動作します。Kiro は委譲された agent を専用のモデルと effort で実行
できます。たとえば reviewer を別のモデルファミリーで実行します。

```bash
aidlc config models --agent architecture-reviewer --model gpt-5.6-terra --effort high --project --yes
```

AI-DLC はモデルと effort を `aidlc.settings.json` に記録し、その agent の
`.kiro/agents/aidlc-architecture-reviewer-agent.md` に `model:`（引用符付き
文字列）と `effortLevel:` を書き込みます。Unit の reviewer コピーもこれらを
保持します。Kiro は次にその agent をディスパッチするときに読むため、既に開いて
いるチャットにも反映されます。モデルは、あなたの Kiro が提供するもの
（`kiro-cli chat --list-models`、または Kiro IDE のモデルピッカー）で
なければなりません。Kiro は、提供していないモデルを指定した agent を、チャットの
モデルとその agent の effort で実行し、警告を表示しません（Kiro CLI 3.3.0 と
Kiro IDE 1.4.178 で測定）。`aidlc config models`、`aidlc config models --check`、
`aidlc doctor` は、agent のモデルを `kiro-cli` がサインインしているアカウントの
一覧と照合し、一覧にないものを名指しします。一覧を読めない場合（`kiro-cli` が
見つからない、サインインしていない、オフラインである）、`config models` は
確認できなかったと表示し、doctor は `--verbose` を付けるとそう表示します。
`config models` はそのような行を `Note:` として、`--quiet` では `Warning:` 行
として出力します。`--json` では、チェックは `agentModels` で、その行は `notes`
にあります。実行がファイルを書く、または書く予定の場合（`--dry-run`）は `models`
の下に、`--check` と変更のないポリシーの場合は `data` の最上位にあります。
モデルが受け付けない effort は、そのモデル自体のデフォルトで実行されます。モデルを
指定して effort を指定しない agent は、チャットの effort ではなく、そのモデルの
デフォルト effort で実行されます。`--model default` と `--effort default` で
指定を取り除けます。プリセットやグループの effort（`--preset`、
`--reviewing-effort`）は、Kiro では引き続き何も変更しません。セットアップは
プリセットを記録せず、conductor はチャットのモデルを使い続けます。

AI-DLC は、Claude Code の場合と同じく、配布する agent ファイルのモデルと effort の
行（`model:`、`effortLevel:`、および他の tool が使う `effort:`、`variant:`、
`tier:` キー）を所有します。`aidlc config` は設定がある agent のこれらの行を
書き込むため、手で編集せず `aidlc config models` で変更してください。
`aidlc config models --check` は、手で追加したものを含め、設定と一致しない
`model:` や `effortLevel:` の行を報告します。あなた自身が追加した agent ファイルは
変更されません。

agent の effort はすべての tool で共有され、モデルは tool ごとに記録されます。
そのため、別の tool 向けにある agent に記録した effort は Kiro にも適用されます。
`aidlc config` の実行が、Kiro の agent ファイルに元の内容と異なるモデルや effort の
値を書き込む場合（その実行自体が変更する値を除く）、1 行でそのことを伝え、
各値がどこで設定されているかを表示する `aidlc config models --show --harness kiro`
を案内します。その agent に `--effort default`（または `--model default`）を、
値があるファイルに応じて `--project`、`--local`、`--global`（マシン設定）とともに
指定し、プロジェクトに別の harness がある場合は `--harness kiro` も付けると、
値が取り除かれます（この方法で取り除いた effort は、すべての tool から消えます）。
`effortLevel` は Kiro のドキュメントにありません。Kiro CLI 2.31.1 の v3 engine と
Kiro IDE 1.3.0 で測定しました。

### Kiro の Workflows 機能は AI-DLC のレビューと helper を止める<a id="kiros-workflows-feature-stops-ai-dlcs-reviews-and-helpers"></a>

Kiro IDE の **Workflows** 機能（Settings > **Kiro Agent > Workflows:
Enabled**、または **Enable Workflows** コマンド）は、作業をバックグラウンドの
workflow として実行します。これがオンの間、チャットは AI-DLC がレビューと helper に
使う subagent tool を失います。`aidlc` agent では、それらは一切実行されず、
メインチャットが代わりに作業します。Default agent では、バックグラウンドで実行され、
完了する前にチャットのターンが終わり、実行するすべてのコマンドが **Approval
needed in agent-aidlc-...** パネルで確認を求めます。また Kiro は `/aidlc` の依頼を
AI-DLC ではなく独自の workflow に渡すことがあります。Workflows は、自分でオンに
しない限りオフです。

このスイッチは、すべてのプロジェクトに適用される Kiro の設定です。Kiro はユーザー
設定からのみ読むため、workspace の `.vscode/settings.json` の値は効果がありません。
オンになっていて、このコンピューターでまだ回答していない場合、AI-DLC は
オフにするかを 1 回だけ尋ねます（`aidlc config` の実行中、または最初の Kiro IDE
チャット）。`aidlc config --yes` は推奨の回答を採用してオフにします。
「はい」と答えると、AI-DLC はその 1 つの設定だけを変更します。その後、開いている
チャットに反映するため、Command Palette（Ctrl+Shift+P）から **Developer: Reload
Window** を実行してください。「いいえ」と答えるとオンのままになり、AI-DLC は
再び尋ねません。

後で変更するには、Kiro Workflows をオフにする、または再びオンにするよう agent に
依頼するか、次を実行します。

```bash
aidlc config trust --kiro-workflows off --yes   # or: on
```

Kiro 自体の **Disable Workflows** と **Enable Workflows** コマンドでも同じことが
できます。`/aidlc --doctor` は、Workflows がオンの間、および Kiro の設定ファイルに
AI-DLC が読み飛ばせないエラーがある間、警告を表示します（Kiro はそのファイルから
Workflows をオンと読み取る可能性があります。次のチャットで 1 回だけ伝えます。
修正方法は、そのファイルのエラーを直すことです）。

Kiro CLI には独自の Workflows スイッチがあります（`/settings` > Features >
**Workflows**、Kiro CLI 設定 `~/.kiro/settings/cli.json` の
`chat.enableWorkflows`）。これがオンの間、Kiro CLI は `aidlc` agent から両方の
subagent tool を取り上げるため、Kiro CLI のチャットでは AI-DLC のレビューと
helper が実行されません。"Workflows: sub-agent tool" の設定では復活しません
（Kiro CLI 2.31.1 と 2.32.0 で測定）。Kiro CLI のチャットはこのスイッチをあなた
自身の Kiro CLI 設定からのみ読むため、プロジェクトの `.kiro/settings/cli.json` の
値ではオフになりません。AI-DLC はこれについても同じ方法で尋ね、回答は別に
保持します。尋ねるのは `aidlc config` の実行中、または最初の Kiro CLI チャットで
1 回だけです。`aidlc config --yes` は推奨の回答を採用してオフにします。AI-DLC は
Kiro CLI 自体の `kiro-cli settings` コマンドで変更します。その後 Kiro CLI を
終了して `kiro-cli --v3` を起動し直してください。後で変更するには、agent に
依頼するか、次を実行します。

```bash
aidlc config trust --kiro-cli-workflows off --yes   # or: on
```

オンの間は `/aidlc --doctor` が警告を表示します。

### Windows で Kiro のターミナルが Command Prompt の場合<a id="command-prompt-as-kiros-terminal-on-windows"></a>

Kiro IDE は、agent のコマンドをデフォルトのターミナルプロファイルで実行します。
それが **Command Prompt** の場合、Kiro は、コマンドが 1 秒以内に終了したときに
だけコマンドの応答を AI-DLC に渡します（Command Prompt にはシェル統合がないため、
Kiro はコマンドを送ってから 1 秒後に結果を読み、すべての実行で終了コード -1 を
表示します）。AI-DLC のステップの大半はそれより時間がかかります。そのため
Command Prompt では、すべての AI-DLC コマンドが最初に 1 行
`AI-DLC reply: aidlc/.aidlc-engine/sessions/replies/<id>.txt` を出力し、応答を
ターミナルに加えてそのファイルにも書き込みます。Kiro がその行または応答の途中で
結果を打ち切った場合、agent はコマンドを再実行せず、ファイルをもとに先へ進みます
（git が無視するフォルダに、最新 20 件の応答を保持します）。時間のかかるコマンドが
終わっていない場合、agent はそのことと、Kiro のターミナルパネルであなたの回答を
待っている可能性があることを伝えます。次のターンになっても応答が届かない場合、
agent はそのことを伝え、コマンドが変更するはずだったものを確認します。agent が
PowerShell 流に単一引用符で書いた値は、Command Prompt からは引用符が付いたままの
複数の単語として届きます。AI-DLC はそれらを 1 つの値に結合し直します。それでも
ステップには余分なターンがかかるため、Kiro 自体も PowerShell を推奨しています。

Kiro のターミナルが Command Prompt で、このコンピューターでまだ回答していない
場合、AI-DLC は PowerShell に設定するかを 1 回だけ尋ねます（`aidlc config` の
実行中、または最初の Kiro IDE チャット）。`aidlc config --yes` は推奨の回答を
採用して設定します。「はい」と答えると、AI-DLC は Kiro の 1 つの設定
（`terminal.integrated.defaultProfile.windows`、すべてのプロジェクトに適用）だけを
変更します。チャットに反映するため、その後 Kiro を再起動してください。「いいえ」と
答えるとそのままになり、AI-DLC は再び尋ねません。

後で設定するには、agent に依頼するか、次を実行します。

```bash
aidlc config trust --kiro-terminal powershell --yes
```

Kiro 自体の **Terminal: Select Default Profile** コマンドでも同じことができます。
Kiro のターミナルが Command Prompt の間、`/aidlc --doctor` は警告を表示します。

ターミナルが Command Prompt の間は、すべての Kiro IDE チャットに、そのターミナルの
挙動と、依頼されたときに PowerShell に設定する方法が伝えられるため、どのチャットでも
"set Kiro's terminal to PowerShell" を実行できます。Command Prompt のままにした
場合、ステップの応答が初めて失われたときに、agent は何が起きたかと PowerShell なら
避けられることを 1 回だけ伝えます。再び尋ねることはありません。

### Windows で Kiro のシェル統合がない PowerShell<a id="powershell-without-kiros-shell-integration-on-windows"></a>

Kiro の PowerShell ターミナルは、Kiro のシェル統合（ターミナル起動時に Kiro が
読み込むスクリプト）を通じて、コマンドの終了を Kiro に伝えます。このスクリプトが
読み込まれないと、ターミナルは Command Prompt のように振る舞います。すべての
コマンドが、成功した場合でも終了コード -1 を表示し、Kiro はコマンドが約 1 秒以内に
出力した内容だけを渡します。原因の 1 つは PowerShell の実行ポリシーです。
`Restricted` や `AllSigned` は、Kiro の未署名スクリプトをメッセージなしで止めます。
Kiro の設定 `terminal.integrated.shellIntegration.enabled` をオフにしても同じ
結果になります。

AI-DLC は自身のコマンドからこの状態に気付きます。そのようなターミナルでは、
`aidlc/` フォルダを持つプロジェクトで agent が実行するすべての AI-DLC コマンドが、
Command Prompt の場合と同じく、最初に `AI-DLC reply:` の行を出力し、応答をその
ファイルに保持します（パイプへ送る出力にはこの行は付きません）。結果がその行で
止まったり、その後の応答が途切れたりした場合、agent はコマンドを再実行せず、
そのファイルをもとに先へ進みます。チャットで初めて起きたときに、agent は
ターミナルがシェル統合なしで動いていることを 1 行で伝え、依頼の作業を続けます。
Kiro のターミナルで実行した `aidlc doctor` は、変更すべき内容を示す
`Kiro terminal` の警告を表示します。チャットに入力した `/aidlc --doctor` は
ターミナルの外で実行されるため、これを検出できません。

確認するには、Kiro の PowerShell ターミナルで次を実行します（Windows PowerShell と
PowerShell 7 は別々のポリシーを持ちます）。

```powershell
Get-ExecutionPolicy -List
$ExecutionContext.SessionState.LanguageMode
```

`MachinePolicy` や `UserPolicy` が設定されている場合、または言語モードが
`FullLanguage` でない場合（組織のアプリケーション制御）は、組織が管理しています。
IT チームに相談してください。`Process` が設定されている場合、Kiro は起動元から
それを引き継いでいます。代わりにスタートメニューから Kiro を起動してください。
有効なポリシーが `CurrentUser` または `LocalMachine` に由来し、`Restricted` か
`AllSigned` の場合は、自分のアカウントで Kiro のスクリプトの読み込みを許可してから
Kiro を再起動できます。

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

AI-DLC がポリシーを変更することはありません。これはあなたのコンピューターの
セキュリティ設定だからです。

### Windows でコマンドカードの末尾に "dministrator: ...powershell.exe" が表示される<a id="command-cards-end-with-dministrator-powershellexe-on-windows"></a>

Windows では、Kiro IDE のコマンドカードの末尾に
`dministrator: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` のような
行が 1 回か 2 回表示されることがあります。これはターミナルウィンドウのタイトルで、
Kiro が出力を表示するときに切り詰めたものです。コマンドの実行内容や AI-DLC の
記録には影響しません。

Kiro の設定に `"terminal.integrated.windowsUseConptyDll": false` を追加している
場合は、削除して Kiro を再起動してください。この設定があると Kiro がコマンド出力を
折り返すようになり、Code Generation が止まることがあります。

### Kiro の memories が古い AI-DLC の助言を保持している<a id="kiro-memories-carry-old-ai-dlc-advice"></a>

Kiro IDE は、プロジェクトの外にあるホームフォルダの `.kiro/memories/memories.db`
（Windows では `%USERPROFILE%\.kiro\memories\memories.db`）に memories を保持し、
開くすべての workspace に読み込むことがあります。以前の AI-DLC の実行中に agent が
保存した memory には、そのプロジェクトとバージョンにしか当てはまらず、他では
誤りや危険となる診断や回避策が含まれていることがあります。たとえば、
`record-human-turn` のような hook コマンドを手で実行する、
`AIDLC_SKIP_HUMAN_PRESENCE_GUARD=1` を設定する、summary confirmation をオフに
する、Kiro IDE を "sessionless" な harness と呼ぶ、といったものです。AI-DLC は、
そのような助言を保存せず、それに従わないよう agent に指示していますが、それ以前に
保存された memory は引き続き読み込まれます。

agent が "per my memory" と言ってこれらのどれかを提案したり、すでに Kiro IDE に
いるのに「Kiro IDE から」再開するよう指示したりした場合は、次のようにしてください。

1. その memory を無視して、今の `/aidlc` が示す内容に従うように伝えます。guard と
   チェックポイントを切り替えるのはあなたです。agent がコマンドを示し、あなたが
   入力します。
2. 次のような助言をする memory だけを削除します。AI-DLC の hook コマンドを手で
   実行する、guard を省略する変数を設定する、チェックポイントをオフにする、
   Kiro IDE を "sessionless" と呼ぶ、すでに Kiro IDE にいるのに Kiro IDE から
   再開するよう指示する、といったものです。残りは保持してください。正確な
   Kiro IDE のメモ（たとえばステータス行がないこと）、他の AI-DLC のメモ、
   `AIDLC_HOOK_DEBUG` のようなデバッグのヒントも含みます（memories の管理方法は
   Kiro のドキュメントを確認してください）。
3. 何かを削除する前に `memories.db` のコピーを保管し、ファイルを直接編集する場合は
   先に Kiro IDE を閉じてください。このファイルには AI-DLC のものだけでなく、
   Kiro のすべての memories が入っています。

## フレームワーク開発者向け<a id="for-framework-developers"></a>

`dist/kiro-ide` は、`bun scripts/package.ts kiro-ide` によって `core/` +
`harness/kiro-ide/` から**生成**されます（`{{HARNESS_DIR}}` トークンを `.kiro` に
置換し、`rules/` → `steering/` にリネームした core のコピー）。出力は Git 管理外の
ローカルなものです。`bun scripts/package.ts --check` は、独立した一時ルートで
2 回ビルドし、結果をバイト比較することで、CI の決定性ガードとします。手書きの
Kiro IDE 向けの要素は `harness/kiro-ide/` にあります。orchestrator skill
（`skills/aidlc/`）、常に読み込まれる active-memory の steering（`steering/`）、
conductor の Markdown（`agents/aidlc-aidlc.md`）、hook adapter と v2 hook JSON
ファイル（`hooks/`）、ペルソナの委譲先シェル拒否（`delegate-shell-deny.ts`）、
オンボーディングの fills です。これら（または `core/`）を編集し、生成された
`dist/kiro-ide` は決して手で編集しないでください。

この harness は、Kiro CLI (V2) の harness（`harness/kiro/`）と 4 つの点で異なります。
`/aidlc` skill と Markdown の `agents/aidlc-aidlc.md` が conductor の提示面である
こと（`settings/cli.json` もこの agent を Kiro CLI のデフォルトにします）。v2 hook
JSON ファイルを配布すること（Kiro CLI (V2) の harness は agent JSON の `hooks`
ブロックに依存します）。常設の rule を CLI agent の resources ではなく、常に
読み込まれる steering で事前読み込みすること。共有の Kiro 投影が core ペルソナの
Claude 専用の `disallowedTools` キーを削除し、その manifest が、両 harness が追加する
`tools:` 行に加えて、すべてのペルソナに `permissions.rules` の frontmatter を
追加することです（stage がインラインで読む各ペルソナは、これらを除いた形でも
`.kiro/aidlc-common/personas/<agent>.md` として配布され、lead は自身のチャットで
このファイルを読みます）。Kiro CLI (V2) の harness の agent-v1 JSON は配布しません。
[Porting to a New Harness](../../../docs/harness-engineering/09-porting-to-a-new-harness.md) を参照してください。

## Kiro CLI (V2)

> [!NOTE]
> Kiro CLI 上の AI-DLC は **Claude Opus 5.5** で最もよく動作します。これには
> **有料の Kiro プラン**が必要です。能力の低いモデルでは、conductor が stage の
> 任意のステップ（reviewer のパス、learnings の手順）を飛ばしたり、承認ゲートを
> 急いで通過したりすることがあります。Kiro の配布物については
> [このページの前半](#running-ai-dlc-on-kiro)で説明しています。

> [!IMPORTANT]
> このセクションは Kiro CLI (V2) の harness（`aidlc config --harness
> kiro-v2`）を扱います。この harness は Kiro の engine を固定しないので、
> `kiro-cli --v2` で起動してください（Kiro CLI 2.21.4 以降。それより古い場合は
> [Kiro CLI (V2) の前提条件](#kiro-cli-v2-prerequisites)を参照）。
> 対話形式の `aidlc config` は、これを Kiro CLI (V2) として一覧表示します。
> Kiro CLI 2.24.1 以降を検出した場合は Kiro をこれより優先するデフォルトにし、
> Kiro CLI (V2) は番号で選びます。Kiro CLI 2.24.1 以降の Kiro の v3 engine には、
> Kiro として一覧される Kiro harness（`--harness kiro`）を使ってください。
> これは Kiro IDE に加えて Kiro CLI（`kiro-cli --v3` で起動）でも動作します。
> 既存の Kiro CLI (V2) プロジェクトで `aidlc config --harness kiro` を実行すると、
> `aidlc/` を保持したまま `.kiro/` がその場で切り替わります（ターミナルでは先に
> 確認を求め、`--yes` を付ければ切り替え、ターミナルがない場合や `--quiet` または
> `--json` を指定した場合は、何も変更せずに `--yes` を付けたコマンドを出力します）。
> 単なる `aidlc config` の更新や `--harness kiro-v2` では Kiro CLI (V2) のままです。
> AI-DLC 2.11.3 以前と、2026-11-04 および 2026-11-05 の 2.11.4 プレビューは、
> 2 つの Kiro の名前を逆に解釈します。そこでは Kiro CLI (V2) が `--harness kiro`、
> Kiro が `--harness kiro-ide` で、`kiro-v2` は認識しません。`--harness kiro-ide` は、
> それらのリリースでも今回のリリースでも Kiro を指します。

フレームワークの harness の 1 つとして、Kiro CLI (V2) runtime は同じ AI-DLC の
方法論を [Kiro CLI](https://kiro.dev/docs/cli/) 上で実行します。1 つの決定論的な
core（tools、33 個の stage ファイル、protocols、knowledge、sensors、scopes、rules）が、
すべての harness でバイト単位で共有されます。異なるのはシェル部分（skills、
agent の設定、hook の配線、有効化方法）だけです。

harness 固有のオンボーディングは `.kiro/steering/aidlc-onboarding.md` にあり、
conductor agent の `resources` を通じて読み込まれます。ルートの `AGENTS.md`
ブロックは harness に依存せず、インストール済みの他の harness と共有されます。
ただし engine ディレクトリは別々である必要があります（Kiro CLI (V2) と Kiro の
行は、1 つの `.kiro/` インストールを共有できません）。

### Kiro CLI (V2) の前提条件<a id="kiro-cli-v2-prerequisites"></a>

- **Kiro CLI ≥ 2.6**（`kiro-cli --version`）、ログイン済み（`kiro-cli login`）。この
  セクションのコマンドは `--v2` で Kiro CLI を V2 engine で起動します。これには
  Kiro CLI 2.21.4 以降が必要です。それより古い場合は、`kiro-cli chat --help` の
  内容を確認してください。
  - `--agent-engine` がある場合（2.19.2 にはあります）、`--v2` の代わりに
    `chat --agent-engine v2` を指定します。`kiro-cli --v2 --agent aidlc` は
    `kiro-cli chat --agent-engine v2 --agent aidlc` に、`kiro-cli chat --v2 …` は
    `kiro-cli chat --agent-engine v2 …` になります。
  - ない場合は、engine のフラグなしで `kiro-cli chat` で起動します（例:
    `kiro-cli chat --agent aidlc`）。
- **bun** は、ソース／開発用の `dist/` 投影、またはバージョン付きの手動コピー
  runtime を生成または実行する場合にのみ必要です。ネイティブインストールは
  自己完結しています。

### Kiro CLI (V2) のインストール<a id="kiro-cli-v2-install"></a>

#### Kiro CLI (V2) のネイティブチャネル（推奨）<a id="kiro-cli-v2-native-channel-recommended"></a>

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

`aidlc config` は、最初のチャットセッションの前に Kiro のシェル部分を投影します。
その後、プロジェクトルートから Kiro を起動します。

```bash
kiro-cli --v2
```

ネイティブの投影は、`aidlc engine *` の engine コマンドと、読み取り専用コマンドおよび
チェックを再び有効にするコマンドそのもの（`aidlc doctor`、
`aidlc config <section> --show --json`、および後述のセッション開始の項に挙げる
その他のもの）を許可します。また `chat.defaultAgent: "aidlc"` を持つ
`.kiro/settings/cli.json` も配布するため、agent のフラグなしで `/aidlc` が
有効になります。最初の workflow の前に、チャットで `/aidlc --doctor` を実行して
ください。

#### Kiro CLI (V2) のバージョン付き手動コピーという代替手段<a id="kiro-cli-v2-versioned-manual-copy-alternative"></a>

[Install and Lifecycle: Copy Channel](../18-install-and-lifecycle.md#copy-channel)
の説明に従って、特定のリリースの `aidlc-copy-runtime-X.Y.Z.tar.gz` をダウンロードして
展開し、`RUNTIME_ROOT` に展開後の `runtime/` ディレクトリを設定します。

```bash
mkdir -p your-project/.kiro your-project/aidlc
# The copy replaces .kiro/settings/cli.json; keep the project's own first.
if [ -f your-project/.kiro/settings/cli.json ] && [ ! -f your-project/cli.json.before-aidlc ]; then
  cp your-project/.kiro/settings/cli.json your-project/cli.json.before-aidlc
fi
# Leave .kiro/settings/mcp.json to config, which merges it.
if kiro_copy="$(mktemp -d)"; then
  cp -R "$RUNTIME_ROOT/kiro/.kiro/." "$kiro_copy/"
  rm -f "$kiro_copy/settings/mcp.json"
  cp -R "$kiro_copy/." your-project/.kiro/
  rm -rf "$kiro_copy"
fi
cp -R "$RUNTIME_ROOT/kiro/aidlc/." your-project/aidlc/    # the workspace shell (spaces/default/memory) — a sibling of .kiro/, not inside it
cd your-project && bun .kiro/tools/aidlc.ts config --from "$RUNTIME_ROOT" --harness kiro-v2
```

この方法で設定したプロジェクトを新しいリリースに移行するときは、このブロックを
再実行しないでください。コピーによって、プロジェクトが plugin の選択とセットアップの
回答を保持している `.kiro/tools/data/harness.json` と、コピー対象ファイルに加えた
変更が置き換えられ、しかもリセットしたことは通知されません。さらにターミナルでは、
セットアップが Models の質問をもう一度尋ねます。`RUNTIME_ROOT` に新しいリリースの
展開後の `runtime/` ディレクトリを設定し、プロジェクトフォルダからセットアップ
コマンドだけを実行してください。

```bash
bun .kiro/tools/aidlc.ts config --from "$RUNTIME_ROOT"
```

このコマンドは、プロジェクトの AI-DLC ファイルをそのリリースに更新し、plugin の
選択とセットアップの回答は保持します。そのリリースで配布されなくなった AI-DLC
ファイルは削除してその名前を表示します。AI-DLC ファイルに加えた変更が更新と
競合する場合は、何も変更せずにそのファイル名を表示します。`--harness` を指定
しなければ、プロジェクトが持つ唯一の harness を更新します。Claude Code など別の
harness も持つプロジェクトでは、何も変更せずに指定を求めます。プロジェクトが
AI-DLC 2.11.4 以降なら `--harness kiro-v2` を、2.11.3 以前、または 2026-11-04 か
2026-11-05 の 2.11.4 プレビューなら `--harness kiro` を追加してください。この方法には、
セットアップコマンドを AI-DLC 2.11.0 以降で実行したプロジェクトが必要です。
2.11.0 の場合、プロジェクトを初期化するかと尋ねられたら `y` と答え、その後もう一度
実行して、新しいリリース自体のツールにセットアップを確認させてください。それより
前のリリースからコピーしたプロジェクトや、セットアップコマンドを一度も実行して
いないプロジェクトでは、ブロック全体を実行します。このコピーはすべての plugin を
有効に戻すので、無効にしていたものは改めて無効にしてください。

コピーブロックは `chat.defaultAgent` を `aidlc` に設定する
`.kiro/settings/cli.json` を置き換え、ブロックを実行するたびに AI-DLC のファイルが
書き戻されます。自分の Kiro CLI 設定は、代わりにユーザーレベルの
`~/.kiro/settings/cli.json` に置いてください。Kiro CLI はそのファイルも読み、
プロジェクトのファイルが優先されるのはそこで設定しているキーだけです。
プロジェクトが `.kiro/settings/cli.json` に設定を保持していた場合、コピーブロックは
それを `cli.json.before-aidlc` として保存するので、そちらに移せます。以前の実行で
保存されたコピーは保持されるため、ブロックを再実行しても上書きされることは
ありません。ブロックは `settings/mcp.json` を除いた一時フォルダを経由して
`.kiro/` をコピーするため、プロジェクト独自の `.kiro/settings/mcp.json` は
`config` に任されます。
そこではあなたのサーバーとそれらへの変更が保持され、まだない AI-DLC のサーバーが
オフの状態で追加されます。このファイルがないプロジェクトには
AI-DLC のものが入ります。

`aidlc/` ディレクトリは workspace のシェルで、engine が読む構築済みの
`aidlc/spaces/default/memory/` メソッドツリーを含んでいます。これは `.kiro/` と
**同じ階層**にあるため、別にコピーしてください。
これがないと、`/aidlc --doctor` の「workspace shell ready」チェックが失敗します。

Bun 形式のソース投影が必要なフレームワーク開発者は、リポジトリをクローンして
`bun install --frozen-lockfile` と `bun scripts/package.ts` を実行し、
代わりに Git 管理外のローカル出力 `dist/kiro/` を使えます。

配布される `.gitignore` は、workspace のコミット対象と除外対象の区分を持っています。
ユーザーごとのカーソル（`aidlc/active-space`、`aidlc/spaces/*/intents/active-intent`）と
マシンローカルの runtime（`aidlc/.aidlc-engine/clone-id`、`runtime-graph.json`、sensor の
キャッシュ、`spaces/*/knowledge/.sources.local.json`）は追跡されず、共有する記録
（メソッドの memory、state、audit シャード、成果物）は git で持ち運ばれます。
コピーブロックの最後の行であるコピー版のセットアップは、これらの行と `AGENTS.md` の
AI-DLC 部分を、あなたのファイルにある既存の内容すべての後ろに追加します。
プロジェクトにファイルがなければ作成するので、最初の workflow の前に AI-DLC の
rule が配置されます。

次に、プロジェクトでセッションを開始します。

```bash
cd your-project && kiro-cli --v2
```

インストールには `chat.defaultAgent: "aidlc"` を持つ `.kiro/settings/cli.json` が
含まれるため、AI-DLC の conductor agent がデフォルトで有効になり、`/aidlc` が
そのまま使えます。**この workspace 設定は、あなたが設定しているかもしれない
グローバルのデフォルト agent より優先されます。** 自分のデフォルトを使いたい
場合は、この設定を削除して、代わりに `kiro-cli --v2 --agent aidlc` を使って
ください。

Kiro CLI は、`api.subagentTimeout` 秒の間進捗を示さない helper（reviewer、
ペルソナ、Unit のビルダー）をキャンセルします。そのデフォルトは 3600 で、AI-DLC は
この値を設定しません。起動しない helper が stage を 1 時間止めてしまう場合は、
自分の Kiro CLI 設定（`~/.kiro/settings/cli.json`。`900` は 15 分）で値を下げられます。
出力は進捗とみなされますが、無音は進捗とみなされません。コマンドがそれより長く
何も出力しない helper もキャンセルされ、コマンド自体は単独で動き続けます。
そのため、期限は最も長く無出力になるコマンド（デプロイや、最後にだけ出力する
テスト実行）より長くしてください。

配布される agent はモデルを固定しません。固定した ID は、ユーザーの Kiro
インストールでそのモデルが有効な場合にしか解決できないためです。チャットと、
conductor がディスパッチする 14 個の各ペルソナは、セッションモデル、つまり Kiro
設定に保存されたモデル（保存していない場合は Kiro auto）で開始します。`/model` は
現在のチャットだけを変更するため、conductor はそれに従いますが、ペルソナは引き続き
保存されたモデルで開始します。ペルソナも切り替えるには、
`/model set-current-as-default` で切り替えを保存するか、
`aidlc config models --session-model <id>` でモデルを選んでください。

#### Kiro CLI (V2) のセッションモデルと effort<a id="kiro-cli-v2-session-model-and-effort"></a>

Kiro CLI は各 AI-DLC セッションを 1 つのモデルで実行し、agent ごとの effort の
設定手段がありません。そのため AI-DLC は、セッションのモデルと effort を
あなたの**個人の** Kiro 設定（`~/.kiro/settings/cli.json`。Kiro 自体の
`/model set-current-as-default` が書き込むファイル）に保持し、プロジェクトには
決して置きません。モデルの一覧は Kiro アカウントごとに異なり、チームメイトの
アカウントにないモデルをプロジェクトで指定すると、その人が送るすべての
プロンプトが失敗します。また、プロジェクトの `chat.modelDefaults` は、プロジェクト
内で個人のマップ全体を置き換えてしまうため、配布する `cli.json` には含めて
いません。

初回セットアップの手順 2「Session model」は、あなたの Kiro アカウントが提供する
モデルを Kiro の順序で一覧し、各モデルのクレジット倍率と `preview` または
`internal` のタグを表示します。Kiro auto（Kiro 自体のデフォルトで、Kiro が
タスクごとにモデルを選ぶ）の場合、AI-DLC はモデルを選ぶことを推奨します。そうすれば
effort プリセットがそのモデルに適用されます。プリセットは対話セッション全体に
1 つの effort を設定します（Kiro CLI 2.28.0 は、保存した effort を
`kiro-cli chat --v2 --no-interactive` の実行には適用しません。そこでは `--effort`
を渡してください）。

| プリセット | セッションの effort |
|--------|----------------|
| `minimal` | `low` |
| `balanced` | `medium` |
| `thorough` | `xhigh`（extra-high） |

そのレベルがないモデルには 1 つ下のレベルを適用し、effort 設定のないモデルは
モデルだけを保持します。推奨デフォルトは、あなたのモデルに effort を保存して
いない場合にのみ effort を埋めます。保存済みの effort はそのまま残り、プリセットと
異なる場合はセットアップが 1 行でそう伝えます。自分でプリセットを選んだ場合
（手順 3 または `aidlc config models`）や、`aidlc config models` でセッションモデルを
選んだ場合は、プリセットの effort が設定されます。agent やグループの設定は
これに影響しません。`aidlc config models` は後で同じ選択肢
（"1 session model, 2 preset"）を提示し、
`aidlc config models --session-model <id>` は、アカウントの一覧にあるモデルを
確認なしで保存します。アカウントが提供しなくなった保存済みモデルはすべての
プロンプトを失敗させるため、セットアップはそれを保持せず別のモデルを尋ねます。
`--dry-run` は個人の Kiro 設定の変更も表示し、何も書き込みません。Kiro が書き込みを
拒否した場合、AI-DLC は何が保存されたかを正確に伝え、`config models` は終了コード
5（対応が必要）で終了します。`aidlc doctor` は現在の設定を確認します。モデルが
まだ提供されていること、保存された effort がそのモデルの提供するものであること
（プリセットが記録され、Kiro がモデルの effort レベルを一覧する場合）、そして
どのプロジェクトファイルも上書きしていないことです。プリセットと異なる、あなたが
保存した effort はあなたのものです。doctor はプリセットのレベルとそれを適用する
コマンドを示すだけで、警告はしません。以前のリリースで設定したプロジェクトを
更新すると、AI-DLC の古い effort マップ（`claude-opus-4.8` を extra-high）を
`.kiro/settings/cli.json` から削除してそのことを伝えます。セッションモデルを選ぶには
`aidlc config models` を実行してください。
1 つのセッションだけを上書きするには、チャットで `/effort <level>` を使うか、
`kiro-cli chat --v2
--effort <level>`（low|medium|high|xhigh|max。古い Kiro CLI の場合は [Kiro CLI (V2) の前提条件](#kiro-cli-v2-prerequisites)を参照）を使います。Kiro IDE は `cli.json` を読みません。

### Kiro CLI (V2) の更新とバージョンのずれ<a id="kiro-cli-v2-refresh-and-version-skew"></a>

`aidlc update` はマシンの runtime を更新しますが、プロジェクトのファイルは
変更しません。`aidlc doctor` は、選択中の engine と異なるプロジェクトの
スタンプを報告します。workflow の合間に、次で更新をプレビューして適用します。

```bash
aidlc config --dry-run
aidlc config
```

config はユーザー所有の内容を保持し、フレームワークへのローカル編集を競合として
報告します。workflow が開いている間の更新も実行され、開いている作業がそのまま
続くことを伝えます。アップグレードとロールバックはプロジェクトを変更しないため、
workflow の実行中でも安全です。

### Kiro CLI (V2) の使い方<a id="kiro-cli-v2-usage"></a>

プロジェクトで `kiro-cli --v2` を起動し、`/aidlc <description>` で conductor を
呼び出します。`/aidlc --status` は現在位置を報告します。
`/aidlc --config [section]` はプロジェクト設定の変更をセッション内で収集します。
`/aidlc --doctor`、`--stage`、`--phase`、`--depth`、`--test-strategy` もすべて動作します。
workspace のナビゲーションには `/aidlc intent [name]`、`/aidlc space [name]`、
`/aidlc space-create <name>` を使います。stage ごと（`/aidlc-domain-design`）と
scope ごと（`/aidlc-feature`）の runner skill もインストールされます。

**依頼に対して Kiro が加える変更。** Kiro CLI 3.2.0（Linux で測定）では、
v2 engine が、`/aidlc` の後に入力または貼り付けた内容を、AI-DLC が受け取る前に
変更します。改行、タブ、連続する空白は 1 つの空白になり、`""` や `"open"` のように
二重引用符で囲まれた語句は引用符を失います。これは短い依頼でも起こります。
貼り付けた仕様内のコードはインデントと一部の引用符を失い、`<document>` マーカーを
使っても防げません。workflow に仕様をファイルから読ませるには、プロジェクトに
保存して、依頼でファイル名を指定してください。たとえば
`/aidlc Read ./spec.md and build what it describes` です
（[Starting from an existing document](../02-your-first-workflow.md#starting-from-an-existing-document)）。
同じ測定で、後からチャットにスラッシュコマンドなしで入力した返答は、改行と
引用符を保っていました。

status、doctor、help、version、workspace ナビゲーションのコマンドは、モデルが
workflow の作業に変えてしまう前に、Kiro の hook がディスパッチします。子プロセスの
出力は UTF-8 としてデコードされ、ターミナルのプロトコル／制御バイトは、その
プレーンテキストの中継境界でのみ除去されます。通常の Unicode、パス、タブ、改行、
エスケープのように見える文字列そのものは変更されません。

**セッションはプロジェクトルートから開始してください。** ネイティブインストールは、
インストールされた `aidlc engine ...` コマンドと、次に挙げるのと同じ読み取り専用
コマンドおよびチェックを再び有効にするコマンドを、書かれたとおりの形で
`aidlc ...` として実行する場合に事前承認します。ソース／開発用コピーが事前承認
するのは、プロジェクト相対で実行する AI-DLC 自体の workflow コマンドだけです。
engine コマンド（`bun .kiro/tools/aidlc.ts engine ...`）、読み取り専用の `doctor`、
`version`、`--version`、`--doctor`（`--verbose` の有無を問わない doctor）、`status`、
`--status`、`config --help`、`config --show`、`--json` の有無を問わない
`config <section> --show`、`config <section> --help`、
`config flags --clear-bypass <switch> --yes` によるチェックの再有効化、および
AI-DLC の tool スクリプト（`bun .kiro/tools/aidlc-<tool>.ts`）です。それ以外の
`config` による変更（チェックをオフにすることを含む）、マシン上の AI-DLC
インストールを変更するコマンド（`use`、`update`、`rollback`、`uninstall`、
`system`）とその背後の tool スクリプト（`aidlc-doctor.ts`、`aidlc-init.ts`、
`aidlc-lifecycle.ts`、`aidlc-machine-config.ts`）、絶対パス、
`KIRO_PROJECT_DIR` の展開、事前承認されていないコマンドを加える行（前に置く `cd`、
別のコマンドへのパイプや `&&`）は、引き続き確認を求めます。

**引き続き確認されるもの。** developer agent と `aidlc` agent は、最上位の名前が
ドットで始まらないプロジェクト内のパスであれば、プロジェクトのファイルを確認なしで
書き込みます。並列ビルドでは、worker が Unit のチェックアウト
（`.aidlc/worktrees/<unit>/`）に同じように書き込みます。そこでのコードと記録は
確認なしで通り、チェックアウト自体の `.git`、`.gitignore` などのドット項目は確認を
求めます。Kiro CLI の v2 engine では、チェックアウトのドットフォルダ（その `.kiro/`、
`.github/`）も確認なしで通り、Unit が取り込まれるまでそのチェックアウト内に
留まります。`.kiro/`（`aidlc` agent 自身の `.kiro/sensors/` ファイルを除く）、
`.git/`、その他の最上位のドット項目への書き込みと、プロジェクト外のものは、
引き続き確認を求めます。プロジェクト独自のテストやビルドのコマンド（`bun test`、
`npm test`、`pytest` など）、`git push`、再帰削除も引き続き確認されるため、実行前に
それぞれを確認できます。並列ビルドでは、worker と reviewer は、あなたが承認した
テストコマンドを AI-DLC 自体の `swarm check` を通じて実行し、これは確認を求めません。
並列ビルドの worker や reviewer が確認を求めると、Kiro はそれらの要求を
"tool approval pending" のボックスにまとめます。そこで (f) **Approve all pending and
auto-approve future subagent requests** を選ぶと、後から開始する reviewer を含め、
要求されたものをあなたに尋ねずに実行します。ただし Kiro CLI 3.1.0 では、同じ
チャットの後のほうで（たとえば AI-DLC の質問に答えた後に）このボックスが再び
表示されることがあります。再び表示された場合は、もう一度 (f) を選べます。メインの
チャットからの要求は引き続き確認され、Kiro は (f) について設定を一切書き込みません。

**承認者のいないセッションは、確認を出すのではなく停滞します。** 事前承認された
範囲外のものには、対話での回答が必要です。`kiro-cli chat
--v2 --no-interactive` では尋ねる相手がいないため、Kiro は
`non-interactive mode (no user to approve)` として即座にコマンドを拒否します。
ACP 経由では、クライアントが `session/request_permission` に応答する必要があります。
これらの要求を無視するクライアントは、権限エラーとまったく同じように見えます。
`--trust-all-tools` は、`git push` や再帰削除を含むすべてのコマンドを確認なしで
実行します。無制限のシェルアクセスが許容できる使い捨てのサンドボックス内でのみ
使用してください。

**どの Kiro CLI engine が hooks を実行するか。** この配布物は hooks を
`.kiro/agents/aidlc.json` に登録します。Kiro CLI は、`aidlc` agent がアクティブな
間、このブロックを v2 engine で実行します。ACP 経由でも同様です。`kiro-cli acp` は
`kiro-cli --v2` と同じように `chat.defaultAgent` から agent を選びます。Kiro CLI の
v3 engine は、AI-DLC が配布したままのファイルは実行しません。Kiro が v3 向けに
アップグレードした後に実行するようになり、v2 engine はアップグレード後の
ファイルも引き続き実行します。

Kiro CLI 2.37 以降、自分の Kiro CLI 設定で `chat.enableAutoAgentUpgrade` が
`false` でない限り、Kiro は v3 で起動するとき（`kiro-cli --v3`、または V3 を
選んだ後の単なる `kiro-cli`）に、このアップグレードを自動で行います。
`.kiro/agents/` 内のすべての agent JSON ファイルを書き換え（隣の `.md` プロンプトは
そのまま）、各原本を隣に `<name>.json.bak`（既にある場合は `.json.bak.1` 以降）として
保持します。そのため `git status` には、そこにある各 agent JSON ファイルの変更と、
隣の新しいバックアップ（AI-DLC が書いたものではないファイル）が表示されます。
Kiro CLI 3.1.0 では、Kiro がフォルダを信頼するかをまだ尋ねている間にファイルが
変更され、信頼しないと回答しても変更されたままでした。Kiro はこれについて画面に
何も表示しませんでした。それ以降、hooks は v3 でも実行されます。
`aidlc doctor --verbose` は、これらの agent JSON ファイルをあなたの変更ではなく
Kiro によるアップグレードとして数えます。更新は、
[Refresh Safety](../18-install-and-lifecycle.md#refresh-safety) で別途定める場合を
除き、Kiro が残したままの状態を保持します。AI-DLC は、隣のバックアップによって、
Kiro による agent ファイルのアップグレードとあなた自身の編集を区別します。
バックアップは保持し、プロジェクトのすべてのクローンに行き渡るように、
アップグレード後の agent ファイルと一緒にコミットしてください。隣にバックアップの
ないアップグレード済みファイルはあなた自身の変更とみなされ、`aidlc config` は
置き換えずに停止します。アップグレードを取り消すには、まず `kiro-cli settings
chat.enableAutoAgentUpgrade false` を実行します（そうしないと、Kiro は次に v3 で
起動するときに再びアップグレードします）。次に、各 agent JSON ファイルの最新の
バックアップ（番号が最大の `.json.bak.N`、他になければ `.json.bak`）の名前を
`.json` に戻し、`kiro-cli --v2` で Kiro CLI を起動します。v3 は、自身が
アップグレードしていないファイルの hooks を一切実行しません。

その設定が `false` の間、Kiro はファイルをアップグレードしません。また Kiro CLI
3.1.0 では、`kiro-cli acp --agent-engine v3` は何もアップグレードしませんでした。
ファイルがアップグレードされていない v3 のセッションは、これらの hooks を一切
実行しません。別の agent に切り替えたセッションも同様です。hooks がなければ
`HUMAN_TURN` の receipt が記録されないため、すべての承認と確認が拒否されます。
書き込みイベントも記録されないため、レビューも拒否されます。

Kiro 自身が作るプロンプト（たとえば、新しい kiro-cli が subagent の返却後に送る
`[SYSTEM] Sub-agent synthesis:` メッセージ）は、あなたのターンに数えません。
`HOST_TURN` として記録し、どの質問にも回答しません。あなた自身のメッセージは、
どんな言葉でもカウントされます。どちらであるかは Kiro のチャット記録が示し、
不明なものはあなたのものとみなします。
最初の workflow の stage の後、`/aidlc --doctor` はこれを "Hooks have
never executed" と報告します。それより前は、doctor は AI-DLC の hooks がこの
プロジェクトでまだ実行されていないと警告し、同じ手順を示します。別の agent を
選んでいる場合は、`/agent` と入力して `aidlc` を選び、同じチャットで続けます。
`aidlc` がその一覧にない場合、Kiro はファイルがアップグレードされていない状態の
v3 で動いており（Kiro は開始画面に `agent
"aidlc" needs upgrading for this agent engine` と表示します）、v3 を再起動する
だけでは直りません。この場合、AI-DLC の行は次の方法を示します。どれか 1 つを
選んでください。

- `/upgrade-agent` と入力して workspace の agent を選び、Kiro を終了して、この
  フォルダで `kiro-cli --v3` を起動し直します。入力したチャットは Kiro の
  デフォルト agent のままです。
- Kiro CLI の v3 engine 向けに作られた [Kiro](#running-ai-dlc-on-kiro) の配布物に
  切り替えます。`aidlc config --harness kiro` は、`aidlc/` を保持したまま `.kiro/` を
  その場で切り替えます（ターミナルでは先に確認を求め、`--yes` を付ければ切り替え、
  ターミナルがない場合や `--quiet` または `--json` を指定した場合は、何も変更せずに
  `--yes` を付けたコマンドを出力します）。その後 `kiro-cli --v3` を起動します
  （フォルダを信頼するかと尋ねられ、中身を把握している場合は **Trust, continue**
  を選びます）。
- 終了して、このフォルダで `kiro-cli --v2 --agent aidlc` を起動します。

ACP クライアントは `kiro-cli acp --agent-engine v2` を起動するか、Kiro に
切り替えた後は、[Kiro のインストール](#install)の `.kiro/settings/cli.json` の
項目で示しているものを起動します。
[Kiro CLI hooks not running](../15-troubleshooting.md#kiro-cli-hooks-not-running)
を参照してください。

#### Kiro CLI (V2) のチャットがいっぱいになったとき<a id="when-a-kiro-cli-v2-chat-fills-up"></a>

Kiro はチャットがどのくらい埋まっているかをあなたに表示しますが、作業中の AI-DLC
には数値を渡しません。そこで AI-DLC は、各ターンの終わりに Kiro がチャット用に
保存する数値（`~/.kiro/sessions/cli/<chat id>.json`、読み取り専用）を読みます。
それが 80% 以上になると、次の承認の質問または Unit のチェックポイントに、
チャットの埋まり具合を示す 1 行と、一時停止して新しいチャットで続ける提案が
付きます。作業の最初のターンの時点でチャットが半分以上埋まっていて、かつ埋めた
ときと同じモデルで動き続けている場合、そのモデルで新しいチャットを始めても
同じくらい埋まった状態で始まるため、提案する代わりにそのことを伝えます。決めるのは
あなたの回答です。勝手に一時停止することはなく、この行はチャットごとに 1 回だけ
表示されます。

この行は stage の途中には現れません（もともと尋ねられる質問と一緒にだけ表示
されます）。Kiro がチャットの最初のターンを保存する前、このマシンに記録がない
チャット、Kiro の更新で数値の保存方法が変わった場合も表示されません。Kiro 自体の
数値が上がってきたら、同じことを手動で行えます。

1. stage の区切りで停止します。承認すると同時に今はここで止めたいと同じ返答で
   伝えるか、`/aidlc park` と入力します。`/aidlc --status` には
   `Paused at <stage> (you stopped it); pick it back up with /aidlc --resume` と
   表示されるようになります。
2. `/chat new` と入力して新しいチャットを開きます。Kiro は古いチャットを保持し、
   `/chat resume` で戻せます。現在のチャットをリセットする `/clear` ではなく、
   こちらを使ってください。
3. `/aidlc --resume` と入力します。`/aidlc --status` は Paused と表示しなくなります。

古いチャットで話し合ってもファイルに書かなかった内容は引き継がれません。そのため
stage の終わりが最適なタイミングです
（[Changing Model Mid-Workflow](../11-session-management.md#changing-model-mid-workflow) を参照）。

### Kiro CLI (V2) での違い<a id="whats-different-on-kiro-cli-v2"></a>

| 領域 | Claude Code | Kiro CLI (V2) |
|------|-------------|----------|
| gate と質問 | `AskUserQuestion` ウィジェット | 番号付きの文章の選択肢（番号で返答）。`[Answer]:` タグを持つ質問ファイルが引き続き正の情報源 |
| ステータス行 | 現在の stage + モデル + コンテキスト % | 利用不可。`/aidlc --status` と各 gate の進捗行を使う。チャットが埋まってきた場合は [Kiro CLI (V2) のチャットがいっぱいになったとき](#when-a-kiro-cli-v2-chat-fills-up)を参照 |
| ディスパッチする stage（2.1 pipeline、2.2 subagent、2.4 mob、3.5 subagent） | `Task` tool | Kiro の `subagent` tool → agent の設定（14 個すべてのペルソナに設定を同梱） |
| Construction の swarm | 並列 `Task` を最低限とし、任意で ultracode Workflow | subagent のファンアウトのみ。`AIDLC_USE_SWARM=1` は何もしないと通知される |
| セッションの audit イベント | `SESSION_STARTED/RESUMED/ENDED`、`SESSION_COMPACTED` | `SESSION_STARTED` のみ（Kiro にはセッション終了／コンパクション前の hook がない） |
| 転送ループの強制（Stop hook） | 対話 + ヘッドレス | 対話セッションのみ。`--no-interactive` の実行は stop hook のブロックに従わない |
| 権限 | `settings.json` の許可リスト | ソースから生成した投影: プロジェクト相対の AI-DLC 自体の workflow コマンド（engine、読み取り専用のディスパッチャーコマンド、AI-DLC の tool スクリプト）。ネイティブおよびバージョン付きリリースの runtime: `aidlc engine *`。他のシェルコマンドは確認を求める。 |
| ウェルカムメッセージ | セッション開始時に `settings.json` の `companyAnnouncements` から描画 | なし。Kiro にはウェルカム描画に相当する機能がなく、session-start hook は再開コンテキストのみを注入する |
| MCP サーバー | 5 つを同梱（`.mcp.json`: `context7` + AWS サーバー 4 つ） | 同じ 5 つを `.kiro/settings/mcp.json` に同梱し、すべてデフォルトで無効。サーバーごとに `"disabled": false` に切り替えて有効化する。Kiro は設定した HTTP ヘッダー値を環境変数のプレースホルダー展開なしでそのまま送るため、Kiro では Context7 はキーなし。AI-DLC 自体のチャットと 14 個の委譲用ペルソナは、このファイルと `~/.kiro/settings/mcp.json` にある、最後に config を実行した時点のすべてのサーバーを利用でき、呼び出しごとにまずあなたに確認する。後で追加したサーバーは、config を再実行すると利用できる。Kiro CLI の v3 engine では、config を実行しなくても、ペルソナは 2 ステップ目からこれらのファイルのすべてのサーバーを利用できる。 |

それ以外のすべて（state machine、audit trail、intent の record dir
（`aidlc/spaces/<space>/intents/<YYMMDD>-<label>/`）配下の成果物、learnings の
手順、sensors、scopes、depth／test-strategy）は同じように動作します。実際に
同一だからです。ネイティブインストールは `aidlc` を通じてディスパッチし、
ソースコピーは `.kiro/tools/` の対応する tool を実行します。

プロジェクトの `aidlc/` workspace は harness に依存しません。harness 間で
プロジェクトを移すこと（または両方を併用すること）はサポートされていますが
未テストです。アクティブな workflow がある状態で競合する harness の設定を
検出すると、`/aidlc --doctor` が警告します。

### Kiro CLI (V2) のフレームワーク開発者向け<a id="kiro-cli-v2-for-framework-developers"></a>

`dist/kiro` は、`bun scripts/package.ts kiro` によって `core/` + `harness/kiro/` から
**生成**されます（`{{HARNESS_DIR}}` トークンを `.kiro` に置換し、`rules/` →
`steering/` にリネームした core のコピー）。出力は Git 管理外のローカルなものです。
`bun scripts/package.ts --check` は、独立した一時ルートで 2 回ビルドし、結果を
バイト比較することで、CI の決定性ガードとします。手書きの Kiro 向けの要素は
`harness/kiro/` にあります。orchestrator skill（`skills/aidlc/`）、agent の JSON
（`agents/`）、hook adapter（`hooks/aidlc-kiro-adapter.ts`）、`settings/cli.json`、
`settings/mcp.json`、`onboarding.fills.ts` です。これら（または `core/`）を編集し、
生成された `dist/kiro` は決して手で編集しないでください。
[Porting to a New Harness](../../../docs/harness-engineering/09-porting-to-a-new-harness.md) を参照してください。
ビルドは、これらの agent JSON のすべての hook コマンドに `; exit $LASTEXITCODE` を
追加します（manifest の `hookCommandSuffix`）。Kiro CLI は、Windows では PowerShell
で、それ以外では bash で hook を起動しますが、この形ならどちらでも hook の終了
コード 2 が Kiro に返るため、Windows でも拒否が tool 呼び出しを止めます。

Claude 版の対となるテストと並んで、実際の TUI を使うジャーニーテストがあります。
`tests/e2e/t-tui-kiro-intent-capture.serial.test.ts` は、配布ツリーに対してキー入力で
`kiro-cli chat` を操作します（番号付き文章の gate には "1" = 推奨の選択肢で回答し、
ディスク上の状態で終了を判定します）。`AIDLC_KIRO_TUI_LIVE=1` で有効にします。
tmux、`kiro-cli`、ログイン済みの Kiro セッションがない場合は、理由を示して
スキップします。

## 次のステップ<a id="next-steps"></a>

インストールと有効化は終わりましたか。方法論はどの harness でも同じです。
harness に依存しない章を読み進めてください。

- [Your First Workflow](../02-your-first-workflow.md) — 注釈付きのエンドツーエンドの実行例。
- [Phases and Stages](../04-phases-and-stages.md) — 5 つの phase と 33 個の stage。
- [Scopes, Depth, and Test Strategy](../05-scopes-and-depth.md) — 実行を適切な規模にする。
- [Glossary](../glossary.md) — すべての用語の定義。

その他の harness: [Codex CLI での AI-DLC](codex-cli.md) · [Cursor での AI-DLC](cursor.md) · [harness ファミリーの索引](README.md)。
