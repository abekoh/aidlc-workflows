# インストールとライフサイクル

ネイティブリリースチャネルは、`aidlc` コマンドと 1 つ以上の harness runtime を
インストールします。その後 `aidlc config` が、ローカルの runtime からプロジェクトを
作成または更新します。インストールされたコマンドと config の経路には、Bun も
Node.js も必要ありません。GitHub CLI（`gh`）は任意です。対応するバージョンがあれば
署名付き attestation の検証が追加されます。存在しなくても古くても、インストールは
妨げられません。

この章では、このリリースで利用できるネイティブインストールのライフサイクルを説明します。
予定されている `aidlc setup` の体験、npm パッケージ、パッケージマネージャーの formula は
まだ利用できません。手動コピーを使う場合は Bun をインストールし、
`aidlc-copy-runtime-X.Y.Z.tar.gz` からバージョン付きの Bun 呼び出し型 runtime を
取得します。ネイティブの `aidlc` コマンドは必要ありません。

## インストール<a id="install"></a>

リリースアセットの対象は次のとおりです。

- macOS x64 と arm64
- Linux x64 と arm64（glibc ビルドと musl ビルド）
- Windows x64

ネイティブインストールはユーザー単位です。Unix インストーラーは root を拒否し、
`sudo` を必要としません。`USER` のないコンテナーイメージ、CI のコンテナージョブ、
セットアップスクリプトが root で動くクラウド agent のサンドボックスなど、root が
唯一のユーザーである環境では、`--allow-root` を渡す（または `AIDLC_ALLOW_ROOT=1` を
設定する）と、root 自身の `$HOME` の下にインストールできます。この明示的な指定を
しても、`sudo` の下（`SUDO_USER` が設定されている）、`$HOME` が未設定か root の所有で
ない場合（シンボリックリンクのホームはたどります）、`AIDLC_BIN_DIR` または
`AIDLC_INSTALL_ROOT` が root のホームの外を指す場合は拒否されます。そのため、通常の
アカウントからの `sudo sh install.sh` は引き続き失敗し、root でのインストールが
システム全体のものになることはありません。`--allow-root` より前のリリースは、root として
自分自身をアンインストールできません。そのリリースをインストールする場合や、`aidlc use`、
`update`、`rollback` で root として有効化する場合は、後で削除する方法（そのリリース自身の
`aidlc update` を実行してから `aidlc uninstall --allow-root`）を示す警告を出したうえで
続行します。`aidlc uninstall` も、同じ制限付きで同じ `--allow-root` の指定を受け付けます。
Windows のインストールは、PowerShell を実行しているアカウントが対象です。通常の
PowerShell ウィンドウから実行してください。UAC のもとで「Run as administrator」を使って
開いたウィンドウでは、同じアカウントで動く別のプログラムが、昇格したインストーラーが
実行するファイルに干渉する可能性があるため、管理者としてのインストールは安全性が低いと
警告され、確認を求められます。`-Yes` はプロンプトなしで確認します。`-Yes` なしの
非対話実行（`-Json` と `-Quiet` を含む）は、その案内を出して停止します。
`aidlc uninstall` も同じ警告を出しますが、何も尋ねません。ターミナルでは何かを削除する
前に警告を表示し、`--yes` を付けた場合は結果に警告が含まれます。Windows Server の組み込み
Administrator のように、UAC の昇格なしで完全な管理者トークンをすでに持つセッションには、
警告は表示されません。別のアカウントの資格情報で PowerShell を実行すると、そのアカウントに
インストールされます。全ユーザー向けのモードはありません。

Alpine Linux の musl アセットは、Bun 自体の runtime 要件に従います。Bun の musl ビルドは、
Node.js と同様に、システムの `libgcc` と `libstdc++` パッケージを必要とします。完全に
静的な Bun musl コンパイルターゲットは、現時点では利用できるターゲットではなく、
upstream で追跡中の機能です。インストーラーやバイナリを実行する前に、前提パッケージを
インストールしてください。

```sh
apk add libgcc libstdc++
```

この前提条件は、x64 と arm64 の両方の Alpine システムに当てはまります。システム
パッケージのインストールには管理者権限が必要な場合がありますが、AI-DLC のインストール
自体は対象ユーザーとして実行されます。インストーラーは対応する loader の失敗を検出して
上記のコマンドを表示します。`apk` を実行したり、システムパッケージをインストールしたり
することはありません。upstream の Bun の追跡には `oven-sh/bun#15829` と
`oven-sh/bun#29681` が含まれます。

インストーラーには、`--harness` の `claude`、`codex`、`copilot`、`cursor`、`kiro`、
`kiro-v2`、`opencode` 向けのすべての harness runtime がまとめて含まれます。

```bash
tmp="$(mktemp -d)"
curl -fsSL \
  https://github.com/awslabs/aidlc-workflows/releases/latest/download/install.sh \
  -o "$tmp/install.sh"
sh "$tmp/install.sh"
rm -rf "$tmp"
```

### macOS と Linux

```bash
tmp="$(mktemp -d)"
curl -fsSL \
  https://github.com/awslabs/aidlc-workflows/releases/latest/download/install.sh \
  -o "$tmp/install.sh"
sh "$tmp/install.sh"
rm -rf "$tmp"
export PATH="$HOME/.local/bin:$PATH"
```

オンラインで実行するには `curl` か `wget` が必要です。どの実行にも `sha256sum` か
`shasum` が必要です。GitHub CLI は任意で、リリースが要求する attestation フラグに
対応している場合にだけ使われます。デフォルトでは、バージョンを
`${XDG_DATA_HOME:-$HOME/.local/share}/aidlc/versions/` の下にインストールし、
有効なバージョンを実行する小さなランチャー `$HOME/.local/bin/aidlc` を書き込みます。
AI-DLC 自身の plugin カタログは、バージョンと並んで
`${XDG_DATA_HOME:-$HOME/.local/share}/aidlc/plugins/` に置かれます。インストーラーは
その完全なパスを表示します（[Plugins](#plugins) を参照）。

インストーラーは、`--profile <absolute-path-under-$HOME>` が明示されない限り、
シェルの起動ファイルを編集しません。このオプションは、`BEGIN AI-DLC:PATH` ブロックを
1 つ、トランザクションとして書き込むか更新し、ファイルの残りは保持します。profile は
AI-DLC のインストールルートやコマンドルートの中には置けません。既存のマーカーは一意で、
完全一致する 1 行全体であり、begin が end より前の順に並んでいる必要があります。
マーカーの配置が不正な場合は、profile を変更せずに拒否します。

### Windows PowerShell

```powershell
$download = Join-Path $env:TEMP "aidlc-install-$PID"
New-Item -ItemType Directory -Force $download | Out-Null
$installer = Join-Path $download install.ps1
Invoke-WebRequest `
  -Uri https://github.com/awslabs/aidlc-workflows/releases/latest/download/install.ps1 `
  -OutFile $installer
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
& $installer
Remove-Item -Recurse -Force $download
```

`install.ps1` は署名されていません。Windows PowerShell は、実行ポリシーが許可する
場合にだけスクリプトファイルを実行します。Windows 10 と 11 のデフォルトは
`Restricted` で、どのスクリプトファイルも実行しません。`Set-ExecutionPolicy` の行は、
この PowerShell ウィンドウと、そこから起動した PowerShell でのスクリプト実行を、
ウィンドウを閉じるまで許可します。保存されている実行ポリシーは変わりません。
グループポリシーの実行ポリシー（`Get-ExecutionPolicy -List` の `MachinePolicy` または
`UserPolicy` の行。両方が設定されている場合は `MachinePolicy` が有効）は、この行より
優先されます。そのポリシーが `Bypass` でない限り、この行はエラーを表示します。
Windows PowerShell はこれを `ExecutionPolicyOverride` と呼び、英語では、ポリシーは
`updated … successfully, but the setting is overridden`（正常に更新されたが、設定は
上書きされている）と表示されます。`Bypass`、`RemoteSigned`、`Unrestricted` の下では、
インストーラーはそのまま実行されます。`AllSigned` の下ではデジタル署名がないとして、
`Restricted` の下ではスクリプトの実行が無効であるとして、インストーラーは拒否されます。
インストール方法を管理者に相談してください。

Windows では、バージョンは `%LOCALAPPDATA%\aidlc\versions\` の下にインストールされ、
`aidlc` コマンドは `%LOCALAPPDATA%\aidlc\bin\` に置かれます。有効なバージョンを起動する
AI-DLC バイナリのコピーである `aidlc.exe` と、その横の `aidlc.cmd` shim です。
PowerShell、CMD、Git Bash はいずれも、単に `aidlc` と入力すると `aidlc.exe` を実行します。
`aidlc.exe` は、シェルが渡した引数をそのまま有効なバージョンに引き渡します。間に
cmd.exe が入って引数内の `&`、`^`、`|`、`<`、`>`、`%NAME%` を解釈することはありません。
AI-DLC 自身の plugin カタログは `%LOCALAPPDATA%\aidlc\plugins\` にあります。検証と
インストールに成功すると、インストーラーはその bin ディレクトリーを現在のアカウントの
永続的な User PATH に登録します。既存のエントリは保持し、再実行しても重複しません。
現在の PowerShell プロセスも更新し、環境の変更を Windows に通知するので、その後に起動した
プログラムは `aidlc` を見つけられます。すでに開いていたターミナルアプリや IDE（Kiro、
VS Code、Cursor）は起動時の PATH を保持します。そこで `aidlc` や AI-DLC の hook を使う
前に、完全に終了して開き直してください。中で新しいタブを開いたり Reload Window を
実行したりするだけでは不十分です。
Machine PATH を変更したり、PowerShell の profile を編集したりすることはありません。

成功した場合の人向けの出力は、`Installed`、バージョン、アカウント、インストールした
コマンドのパスで始まります。次に、プロジェクトディレクトリーで `aidlc config` を
実行してください。インストーラーが PATH エントリを追加した場合は、すでに開いていた
ターミナルアプリや IDE を終了して開き直すようにも案内します。

インストーラーは、User PATH にエントリを追加した場合にだけ、インストールルートの下に
`windows-path.json` を書き込みます。この所有記録は、`-NoModifyPath` を含む再実行を
経ても残るので、後でアンインストールがそのエントリを削除できます。すでに存在していた
エントリは自分のものとして扱いません。`aidlc uninstall` と `aidlc uninstall --purge` は
どちらも記録されたエントリを削除し、もともと存在したエントリと、その後の無関係な PATH の
変更は保持します。

永続的な PATH で別の `aidlc` コマンドが優先される場合、結果にはそのコマンドが示され、
インストールしたコマンドの完全なパスが表示されます。その PATH の競合を解消するか、
インストールしたコマンドを直接呼び出してください。PATH の登録に失敗した場合、
インストーラーは、ファイルはインストールされたが PATH の設定がまだ必要であることを、
復旧手順と終了コード 1 とともに報告します。

**永続的な PATH と現在のプロセスの PATH の両方の変更**を省略するには、上の
`& $installer` を `& $installer -NoModifyPath` に置き換えます。インストーラーは、PATH
登録なしで実行できる直接のコマンドを表示します。デフォルトの場所の場合は次のとおりです。

```powershell
& "$env:LOCALAPPDATA\aidlc\bin\aidlc.exe" config
```

インストール先を変更した場合は、表示されたコマンドパスを使ってください。PATH の自動登録を
有効にするには、`-NoModifyPath` なしでインストーラーを再実行します。このスイッチは、以前の
登録を元に戻したり、所有記録を消したりしません。

PowerShell インストーラーのパラメーターはネイティブの名前を使います。`-Version`、`-From`、
`-Offline`、`-ReleaseBaseUrl`、`-CaBundle`、`-NoModifyPath`、`-Yes`、`-Quiet`、`-Json`、
`-NoColor` などです。

バージョン付きのリリース URL からダウンロードしたインストーラーは、プレビューを含め、
デフォルトでそのリリースそのものをインストールします。`latest/download` のインストーラーは
引き続き最新の安定版リリースを選びます。明示的な `--version` / `-Version` の指定は
パッケージのデフォルトより優先されます。一方 `--from` / `-From` は、ローカルのリリース
manifest からバージョンを読み取ります。

### 自動化

インストールでは harness を尋ねません。人による実行でも非対話の実行でも、同じバイナリと
すべての harness runtime がインストールされます。

Windows で一時的または分離されたインストールを行う場合は、`-NoModifyPath` を渡し、
報告されたコマンドパスを直接呼び出してください。一時的な bin ディレクトリーが User PATH
と現在のプロセスに入らないようにできます。

PowerShell の `-Json` は、`schemaVersion: 1`、`ok`、`code`、`status`、`message` を持つ
結果を 1 つ出力します。ファイルのインストール後、`data` には次の内容が含まれます。

| フィールド | 意味 |
|-------|---------|
| `installed` | `true`。後続の PATH ステップが失敗した場合も同じ |
| `ready` | 推奨コマンドがすぐ使えるかどうか。PATH の競合や失敗の場合は `false` |
| `version`, `account`, `installRoot`, `command` | インストールしたバージョン、Windows アカウント、インストールルート、コマンドの完全なパス |
| `path.scope` | `"user"` |
| `path.status` | `"updated"`、`"unchanged"`、`"skipped"`、`"conflict"`、`"failed"` のいずれか |
| `path.changed` | この実行で永続的な User PATH を変更したかどうか |
| `path.owned` | この実行でインストーラーの所有が確認されたかどうか。`-NoModifyPath` で以前の記録を評価しなかった場合は `null` |
| `nextSteps` | プロジェクトの設定や PATH の復旧を含む手順の配列 |

登録の成功や、一致する PATH がすでにある場合は、通常 `status: "ok"` と終了コード 0 に
なります。Windows が他のアプリケーションに通知できない場合、結果は
`status: "warning"`、`data.ready: true` となり、条件付きのサインアウトの指示が付きます。
永続的なコマンドの競合は `status: "warning"`、終了コード 0、`data.ready: false` です。
自動化では、終了コードだけでなく準備状態も確認してください。`-NoModifyPath` は
`status: "ok"`、`path.status: "skipped"`、`data.ready: true` となり、`nextSteps` に直接の
コマンドが入ります。インストール後の PATH の失敗は `status: "failed"`、終了コード 1、
`data.installed: true`、`data.ready: false` です。

### インストーラーのオプション

| Unix | PowerShell | 意味 |
|------|------------|---------|
| `--version <version>` | `-Version <version>` | 最新版ではなく特定のリリースをインストール。安定版の `x.y.z` かプレビューの `x.y.z-preview.YYYYMMDD.N` id |
| `--from <dir>` | `-From <dir>` | フラットなリリース一式をローカルから読み取り、オフラインモードになる |
| `--offline` | `-Offline` | ネットワークアクセスを禁止。`--from` / `-From` が必要 |
| `--release-base-url <url>` | `-ReleaseBaseUrl <url>` | 互換性のあるリリースミラーを使用 |
| `--ca-bundle <absolute-path>` | `-CaBundle <absolute-path>` | 独自の CA bundle を使用 |
| `--profile <absolute-path>` | 利用不可 | Unix の PATH ブロックをトランザクションとして追加 |
| 利用不可 | `-NoModifyPath` | 永続的な User PATH と現在のプロセスの PATH の変更を省略し、直接のコマンドを表示 |
| `--allow-root`（または `AIDLC_ALLOW_ROOT=1`） | 利用不可 | root が唯一のユーザーである環境（コンテナー、CI ジョブ、agent サンドボックス）で root としてインストール。`sudo` の下、`$HOME` が未設定か root 所有でない場合、`AIDLC_BIN_DIR` や `AIDLC_INSTALL_ROOT` が root のホーム外の場合は引き続き拒否。`--allow-root` より前のリリースは root として自分をアンインストールできないため、警告付きでインストール |
| `--yes` | `-Yes` | 自動化モード。整合性チェックは省略しない。Windows では、bin ディレクトリーにある AI-DLC が書いたのではない `aidlc` も置き換え、そのファイルはバックアップとして保持 |
| `--quiet` | `-Quiet` | 進捗表示を抑え、結果を 1 行で出力 |
| `--json` | `-Json` | 進捗表示を抑え、schema バージョン付きの JSON 結果を 1 つ出力 |
| `--no-color` | `-NoColor` | カラー出力を無効化 |
| `--help` | 公開されていない | Unix インストーラーの使い方を表示 |

`AIDLC_RELEASE_BASE_URL` と `AIDLC_CA_BUNDLE` はインストーラーのデフォルトを提供し、
明示的なオプションが優先されます。`AIDLC_RELEASE_REPOSITORY` は、デフォルトの
ダウンロードに使う GitHub リポジトリと、provenance 検証で信頼するリポジトリの両方を
指定します。デフォルトは `awslabs/aidlc-workflows` です。
`AIDLC_RELEASE_WORKFLOW` は、信頼する署名者 workflow を上書きします。デフォルトでは、
インストーラーは安定版に `<AIDLC_RELEASE_REPOSITORY>/.github/workflows/release.yml` を、
プレビュー版に
`<AIDLC_RELEASE_REPOSITORY>/.github/workflows/preview-release.yml` を選びます。workflow の
パスが異なる fork やミラーでは、リリースのベース URL と合わせて上書きを明示的に設定して
ください。ダウンロード URL を変えるだけでは、provenance の信頼の起点は変わりません。
`AIDLC_GH_BIN` は、両方のインストーラーで使う GitHub CLI の実行ファイルを明示的に指定
します。その実行ファイルがないか、`--signer-workflow`、`--source-ref`、
`--source-digest` に対応していない場合、provenance 検証は省略されますが、checksum の
検証は引き続き必須です。

fork のリリースに GitHub App や追加のリポジトリは必要ありません。タグの workflow は、
短命の `GITHUB_TOKEN` を使って同じリポジトリに公開します。その最後のジョブは `release`
environment を使うため、公開前に reviewer の承認を必須にできます。

`AIDLC_INSTALL_ROOT` と `AIDLC_BIN_DIR` は、本体とコマンドの場所を上書きします。Unix では
これらのパスは絶対パスでなければなりません。Windows では、`-NoModifyPath` が設定されて
いない限り、選んだ bin ディレクトリーが現在のアカウントの User PATH に登録されます。
PowerShell インストーラーは `AIDLC_OFFLINE=1` にも従います。Unix インストーラーでは
`--offline` か `--from` を明示的に指定する必要があります。

### リリースの認証<a id="release-authentication"></a>

インストーラーは次の処理を行います。

1. `version.json`、`checksums.txt`、`aidlc-release.intoto.jsonl` をダウンロードするか
   読み取ります。
2. 対応する GitHub CLI が利用できる場合、`checksums.txt` の attestation を、`github.com`
   上のリポジトリと署名者 workflow に照らして検証します。GitHub CLI のデフォルトホストが
   GitHub Enterprise のホストでも同じです。
3. `version.json` の SHA-256 を検証し、そのバージョン id とソースの識別情報を読み取り、
   明示指定したバージョンと一致しない場合は、リリースバイナリをダウンロードまたは実行する
   前に拒否します。
4. `sourceRef` が、安定版では `refs/tags/v<version>`、プレビューでは `refs/heads/main` と
   一致することを要求します。provenance 検証が利用できる場合は、その ref と認証済みの
   `sourceDigest` に照らして attestation を再検証します。
5. 選択されたバイナリと harness のアーカイブを、SHA-256 と宣言されたバイト長で検証します。
6. 検証済みのバイナリに、リリースの検証とトランザクションによるインストールを行わせます。

実行前にブートストラップスクリプト自体を認証するには、最新の GitHub CLI を使います。
`gh` のデフォルトが GitHub Enterprise のホストの場合でも、リポジトリの接頭辞
`github.com/` と `--hostname github.com` によって、これらのコマンドは github.com を
対象にします。

```bash
tmp="$(mktemp -d)"
tag="$(gh release view --repo github.com/awslabs/aidlc-workflows --json tagName --jq .tagName)"
gh release download "$tag" --repo github.com/awslabs/aidlc-workflows --dir "$tmp" \
  --pattern install.sh --pattern aidlc-release.intoto.jsonl
gh attestation verify "$tmp/install.sh" \
  --bundle "$tmp/aidlc-release.intoto.jsonl" \
  --repo awslabs/aidlc-workflows \
  --signer-workflow awslabs/aidlc-workflows/.github/workflows/release.yml \
  --hostname github.com \
  --source-ref "refs/tags/$tag"
sh "$tmp/install.sh" --version "${tag#v}"
rm -rf "$tmp"
```

メタデータは 1 MiB まで、個々のリリースアセットは 1 GiB までに制限されます。アセット名に
パスを含めることはできません。アーカイブの展開では、リンク、特殊ファイル、パス
トラバーサル、絶対パス、重複エントリ、過大な展開を拒否します。

リリースの workflow は候補を一度だけ組み立てます。ステージングと Unix/Windows の
ライフサイクルジョブは、署名権限を持たずに `checksums.txt` を検証し、そのバイト列を
テストします。本物の attestation はこれらのテストの後に作成されるため、ジョブローカルの
検証用 fixture を追加します。この fixture がアップロードされることはありません。
`publish` は候補を再検証して attestation を付け、`aidlc-release.intoto.jsonl` を
エクスポートし、インベントリ全体を検証して、workflow の artifact を 1 つアップロード
します。`release` はタグと checksum を再確認し、`GITHUB_TOKEN` でこのリポジトリに
GitHub Release を作成して、ローカルとリモートのアセットインベントリを比較します。bundle は
`version.json` と `checksums.txt` の対象外のままです。これらのファイルはインストール可能な
artifact を対象とし、bundle はそれ自体が独立した Sigstore の信頼経路だからです。
オンラインの通信は TLS を強制し、すべてのインストールは SHA-256 を強制します。対応する
バージョンの GitHub CLI があれば、署名付き provenance の検証が追加されます。OS の
コード署名と公証はリリースに含まれません。
[Supply-Chain Security](../../docs/reference/19-supply-chain-security.md) を参照してください。

インストーラーは、所有者が混在する既存のコマンドを拒否します。また、既存の Homebrew や
Nix のコマンドは置き換えずに譲ります。このプロジェクトはまだこれらのパッケージ
マネージャーのチャネルを提供していません。所有しているマネージャーを使うか、空の
`AIDLC_BIN_DIR` を明示的に選んでください。

## プロジェクトの設定と更新<a id="configure-or-refresh-a-project"></a>

harness を開く前に config を実行します。[Getting Started](01-getting-started.md#2-set-up-your-project)
に、初回セットアップの各画面が示されています。

```bash
cd your-project
aidlc config --harness claude --dry-run
aidlc config
aidlc doctor
```

`aidlc config` はトランザクションとして実行され、このマシンにすでにあるリリースを使います。
プロジェクトが必要とするリリースは、プロンプトで同意するか `--download` を渡した場合に
だけダウンロードします。選択した harness のツリー、`aidlc/` workspace の骨組み、ルートの
連携設定、projection stamp、所有ベースラインを作成します。workflow の intent は作成
しません。

workspace のリポジトリ一覧は `aidlc/repos.json` にあり、チームの record と一緒にコミット
されます。このリリースのファイルを入れる更新では、git が追跡していないプロジェクトルートの
`repos.json` を、内容を保持したままそこへ移動します（リポジトリ一覧として読めるファイル
だけが対象です。それ以外の `repos.json` はプロジェクトのもののままです）。git が追跡して
いるものはルートに残り、そこから引き続き読まれ、何もステージされません。更新後の次の
チャットで、AI-DLC が自分のファイルをコミットするか尋ねる際に、そのコミットで `aidlc/` に
移動することも提案します。移動するのはその提案に「はい」と答えた場合だけなので、
「いいえ」なら index とファイルはそのままです。ターミナルでの `aidlc config`、pin された
プロジェクト、コピーチャネル、質問を出さないチャット（無人実行、またはブランチ上にない
場合）では、ルートに残します。
config を再実行しても何も変わりません。以前のリリースのファイルへの更新（pin、`--from`）
では、それらのリリースが読むルートに残します。両方の場所に一覧がある場合は、
`aidlc/repos.json` が読まれます。

すべての harness runtime がインストールされるため、ターミナル外では、初回セットアップや
プレビューで `--harness <name>` により harness を指定します。ターミナルでは、config は
検出した 1 つの harness を使うか、どれを使うかを尋ねます。
プロジェクトに複数の harness がある場合、そのうちの 1 つをセットアップ、プレビュー、
更新するコマンドは `--harness <name>` で指定します。唯一の例外は、
`aidlc config flags --bypass` または `--clear-bypass` で bypass を記録または解除し、他に
変更するものがない場合です。bypass は 1 つの harness ではなくプロジェクトに属します。
どの harness が共存できるか、同梱の `.gitignore` エントリがどう結合されるかについては、
[Root Integrations and Ownership](#root-integrations-and-ownership) を参照してください。

あるリリースから 1 つの harness を書き込んだ実行は、作業が開いているかどうかに関係なく、
別のリリースのままになっている他のインストール済み harness をすべて挙げ、それぞれを
今書き込んだリリースに揃える 1 つのコマンドを示します。

```
  Kiro CLI (.kiro) is still on 2.9.0. To bring it to 2.10.0: `aidlc config --harness kiro-v2`.
```

`--from` に渡したファイルにその harness が含まれる場合、コマンドはそのファイルを再利用
します。そうでない場合、コピーしたプロジェクト向けの行は、まずそのリリースのコピー runtime
ファイルを入手するよう案内します。すでにインストールされているコピー harness に
`--download` を使うと、現在持っているリリースを取得するためです。ネイティブのプロジェクト
向けの行は、そのリリースをインストールする `aidlc config --pin` を示します。このコンピュー
ターより新しいリリースでセットアップされた harness は、単なる更新では引き下げられません。
そのためネイティブインストールでは、その行は、今書き込んだ harness をそこまで引き上げる
update と更新を示します。
マシンに登録されたチェックアウトの git worktree は、同じプロジェクトです。その pin された
コマンドは、マシンがそのリリースを持っていれば、worktree 自身の `.aidlc-version` が指定
するリリースを実行して登録します。そのため、ホストがセッションごとに作る worktree は、
ブランチがチェックアウトと異なるリリースを pin している場合でも、`config --pin` を再び
求めることはありません。メインのチェックアウト自体と別の clone は、これまでどおり
`config --pin` を通じてのみ、変更された pin を登録します。

scaffold や更新に成功すると、config は低コストのインストール結果チェックを実行します。
確認するのは、非対話の hook の PATH、ホストの信頼ファイル、記録済みの provider の操作
だけです。harness CLI を起動したり、provider に接続したりはしません。トランザクションは
その場合も終了コード 0 で終わります。TTY でない人向けの出力は、未対応の項目をすべて挙げ、
それぞれの後続コマンド（`aidlc config runtime`、`aidlc config trust`、または
`aidlc config providers --check`）を正確に示します。AI-DLC のコマンドでは実行できない項目が
2 つあり、その行には代わりにあなた自身の手順が示されます。Codex 自体の hook の信頼
（プロジェクトフォルダーで Codex を起動し、hook について尋ねられたら Trust all and
continue を選びます）と、Kiro IDE でエラーのある設定ファイル（示されたファイルのエラーを
修正します。その `command` の `config trust --check` は結果を確認するだけです）です。JSON
には `data.outstandingActions` が含まれ、このような項目にはその `step` も付きます。quiet
出力は、問題がなければ 1 行のままで、後続の作業が必要な場合は未対応の操作の行を 1 つ追加し、
さらにコミット対象の record を隠す ignore ルールごとに `Warning:` の行を 1 つ追加します。

人が使う TTY では、素の初回実行（フラグなしの `aidlc config`。`--harness`、`--dry-run`、
`--yes`、`--json` などのフラグを付けるとウィザードは省略されます）は、質問ではなく検出から
始まります。`PATH` 上のインストール済み harness CLI、プロジェクトの状態、ローカルの AWS
資格情報とリージョン、非対話の hook runtime を検出します。harness が 1 つだけ検出された
場合、ウィザードはその名前を示し、推奨デフォルト、6 ステップのカスタマイズ、何も書き込まず
終了の 3 つの選択肢を提示します。複数検出された場合は、先に番号付きの harness 選択画面が
出ます。何も検出されない場合は、デフォルトなしの全一覧の選択画面が出ます。2.24.1 以降の
Kiro CLI は、両方の Kiro harness に該当するものとして数えます。選択画面には
Kiro CLI (V2)（`--harness kiro-v2`）があります。これは engine を pin せず、Kiro CLI の
v2 engine 向けに作られています。また Kiro（`--harness kiro`）があり、Kiro IDE と、v3 engine
上の Kiro CLI 向けです。2 つのうち Kiro がデフォルトなので、より先に検出された harness が
一覧の先頭にある場合や、harness エディター自身のターミナルでセットアップを実行している
（その harness が最初に来る）場合を除き、Enter で Kiro が選ばれます。

セットアップの選択の前に、ウィザードは一時ファイルと一時ディレクトリーを使ってプロジェクトの
ファイルシステムを調べ、その後削除します。確認するのは、トランザクションのロック、排他的な
ファイル作成、通常ファイルの `fsync`、可変ファイルへの追記と読み戻し、ディスクリプターと
パスの同一性、rename によるファイルの置き換え、ディレクトリーの rename、Unix の `chmod`、
runtime の workflow ロックの調整です。ディレクトリーの `fsync` が未対応でも許容します。
これらのチェックは利用できない操作を検出するもので、成功してもアトミック性やクラッシュ時の
耐久性は保証できません。調査に失敗すると、ストレージの対処法を示してセットアップを停止し、
何も書き込みません（削除できない調査用ファイルがある場合は、代わりにその名前を示します）。
[Config fails with a storage error](15-troubleshooting.md#config-fails-with-a-storage-error)
を参照してください。

推奨デフォルトは、harness の現在のモデル provider を保持します。カスタマイズでは、
Harness、Model provider、Model effort preset、Plugins、MCP servers、モデルプリセットの
設定レイヤーを順に進みます。provider のステップは、現在の provider を維持する選択肢を
第 1 に、Amazon Bedrock を第 2 に提示します。Kiro CLI (V2) の行では、ステップ 2 は代わりに
Session model です。Kiro アカウントのモデルを一覧表示し、選んだモデルをプリセットの
セッション effort とともに、すべての AI-DLC のステップの後、最後に個人の Kiro 設定へ保存
します。Kiro auto の場合、推奨デフォルトでもそのモデルの質問を 1 つ行います。
[Kiro CLI (V2) session model and effort](harnesses/kiro.md#kiro-cli-v2-session-model-and-effort)
を参照してください。
Kiro の行については [First run](harnesses/kiro.md#first-run) を参照してください。
その全一覧の選択画面を除き、番号付きのプロンプトにはすべて角括弧のデフォルトがあり、
無効な入力はその場で再度尋ね、各回答は復唱されます。回答確認の表では、Enter で適用するか、
ステップ番号を入力して編集します。この最後のゲートの前には、ファイルは何も書き込まれません。
適用後は、現在分詞の受領行（receipt）がプロジェクトファイルとモデルプリセットの設定レイヤーを
示し、続いて実際に作業を妨げる操作が表示され、最後にウィザードが harness の起動コマンドと
最初の workflow コマンドを正確に表示します。

ステップ 3 には第 4 の選択肢 `unchanged` もあります。これはプリセットを記録せず、既存の
モデル設定を保持します。モデルのポリシーがないプロジェクトは同梱のデフォルトを使います。
推奨デフォルトは引き続き `balanced` ですが、Kiro IDE、Cursor、GitHub Copilot は例外です。
そこではすべての agent がセッションのモデルと effort を使うため、セットアップは
`unchanged` を推奨してデフォルトにし、再実行時のマップは Models を `[ok]` と表示して、
ホストのセッションを示します。

既存プロジェクトでの再実行では、Harnesses、Models、Runtime、Flags、Project、Providers、
Trust、Workspace の 8 行のマップを表示します。行は小文字の `[ok]` か `[needs]` です。
デフォルトが yes のゲート 1 つで、Models、Runtime、Providers、Trust の指摘だけを順に
確認します。Workspace は報告されるだけで、順に確認はしません。欠けている
`aidlc/spaces/default/memory/` の骨組みは、質問ではなく、明示的な
`aidlc config --harness <name>` の更新で修復します。骨組みが不完全な間は、ゲート自体が
提示されません。各セクションは欠けたディレクトリーで失敗するか、何もしない回答では何も
再構築しないためです。その場合、台帳は再構築コマンドを先頭に示します。Bun を呼び出す
projection（`aidlc-copy-runtime-X.Y.Z.tar.gz` の `runtime/<name>/` ルート、または
チェックアウトの `dist/<name>/` ツリーからコピーしたもの）では、更新元となる
インストール済み runtime がないため、そのコマンドには `--download` も付き、プロジェクトの
リリースのコピー runtime を取得して検証します。ネイティブインストールは、これなしで
インストール済みの runtime から更新します。欠けている `aidlc/` ルートは 1 回だけ数えます。
Trust セクション自身の `workspace-root-missing` の問題は、Workspace の行にまとめられます。
Providers の行は、独自のモデルアクセスを提供する Kiro CLI と Kiro IDE では、回答が記録
されていなくても `[ok]` になります。回答がないことがセッション自身のモデルアクセスを意味する
GitHub Copilot と Cursor でも同様です（例: `model access comes with your GitHub
Copilot session`）。独自のものを持ち込む場合は、`aidlc config providers` がそこに Amazon
Bedrock を記録します（Cursor では IDE だけが Bedrock キーを受け付けます）。GitHub Copilot、
Cursor、Kiro IDE では、Models の行は `[ok]` となりホスト名を示します（例:
`every agent uses your GitHub Copilot session's model and effort`）。これらのホストでは
プリセットは何も変えないため（Kiro では 1 つの agent 自身のモデルと effort だけが適用
されます）、尋ねるべきポリシーはなく、記録済みのポリシーはそこでは適用されないものとして
示されます。[Choosing a Model and Effort](#choosing-a-model-and-effort) を参照してください。
Runtime は直ちに行うべき操作を先に示し、診断には `aidlc config runtime --show` を案内
します。最後の台帳は、ラベルとコマンドを対応させた簡潔な一覧です。セクション名を指定した
コマンド、TTY でない実行、`--dry-run`、`--json`、`--quiet` は決定的な出力を保ち、
対話ウィザードを表示することはありません。

### Config のオプション<a id="config-options"></a>

| オプション | 意味 |
|--------|---------|
| `--project-dir <path>` | 現在のディレクトリーではなく、このプロジェクトを対象にする |
| `--harness <name>` | インストール済みの harness runtime を選択 |
| `--from <dir-or-tgz>` | インストール済み runtime の代わりにローカルのリリースファイルを使う。`aidlc-copy-runtime-X.Y.Z.tar.gz`（隣の `.sha256` と照合）、それを展開した `runtime/` フォルダー、または 1 つの projection ディレクトリーかアーカイブ |
| `--download` | このマシンにない場合、プロジェクトが必要とするリリースを取得して検証し、コマンドを完了する。dry run の plan token を適用する際にも再度必要 |
| `--mcp defaults\|none` | Claude の任意の同梱 MCP エントリを追加するか省略するか |
| `--dry-run` | 対象ディレクトリーを作成せず、何も変更せずに、完全な計画を算出する。このコンピューターより新しいリリースでセットアップしたプロジェクトでは、何も計画せず、代わりに update と pin を示す |
| `--plan-token <token>` | JSON の dry run で承認した、その計画だけを適用 |
| `--show` | 何も変更せず設定を表示。セクション指定なしならすべてのセクションを順に（`aidlc config --show`。`--json` はセクションをキーとする 1 つのオブジェクトを出力し、各値はそのセクションの `--show --json` の出力）、指定ありならそのセクションだけ |
| `--force` | ポリシーが許す範囲で、ローカルで変更されたフレームワーク所有ファイルと管理ブロックを置き換える |
| `--yes` | 本来は認識されない対象ディレクトリーやセクションの変更を確認する。MCP への同意を意味せず、セクションの回答も選ばない |
| `--json` | 件数、操作、`data.notes`、`data.planToken` を含む結果オブジェクトを 1 つ出力 |
| `--quiet` | 要約または対処の行を 1 行出力 |
| `--no-color` | カラー出力を無効化 |

`--project-dir`、`--json`、`--quiet`、`--no-color`、`--yes`、`--offline`、`--verbose` は
AI-DLC 自身のオプションです。`aidlc config --project-dir /work/shop` や
`aidlc doctor --json` のように、実行するコマンドに付けてください。あなた自身の言葉が
たまたまこれらに似ていても、それはあなたの言葉のままです。そのため
`/aidlc add a --project-dir flag to the CLI` は、入力したすべての語を保ったまま、その作業を
依頼します。

### モデルのポリシー<a id="model-policy"></a>

`aidlc config models` は、選んだ設定レイヤー（`--project` なら `aidlc.settings.json`）に
モデルのポリシーを記録し、通常の config の計画、確認、トランザクションを通じて適用します。
モデルの provider に接続することはありません。Kiro CLI では、セッションモデルを選ぶ際に、
アカウントのモデル一覧とそのモデルの effort レベルを Kiro CLI に問い合わせます。`--yes` を
付けた場合、セッション設定のうちこれを行うのは `--session-model` だけです。Kiro では、
`config models`、`--check`、`aidlc doctor` もその一覧を読み、一覧にない agent モデルを
指摘することがあります
（[One agent on its own model and effort](harnesses/kiro.md#one-agent-on-its-own-model-and-effort)）。

公開されているグループは次のとおりです。

| グループ | Agent | 同梱の tier |
|-------|--------|--------------|
| Deciding | 設計、実装、プロダクト、セキュリティ、品質の 9 agent | judgment |
| Reviewing | product lead と architecture reviewer | balanced |
| Writing up | delivery、pipeline and deploy、operations | templated |

ポリシーは agent ごとに次の順で解決されます。

1. agent ごとの例外
2. 直接、またはプリセットで設定したグループの調整値
3. 同梱の tier のデフォルト
4. セッションからの継承

pin は双方向に効きます。pin された agent は、後でセッションがより大きいモデルに移っても
pin されたままです。フレームワークが自分から agent をセッションより上に引き上げることは
ありません。記録されたポリシーがない場合、Deciding と Writing up は継承します。引き下げが
同梱されているのは、実測に基づく reviewing tier のベースラインだけです。初回ウィザードの
デフォルトの選択は `balanced` プリセットを記録し、3 グループすべての effort を medium に
設定します。Kiro IDE、Cursor、GitHub Copilot ではプリセットを記録しません。

```bash
aidlc config models --show
aidlc config models --reviewing-effort xhigh --project --yes
aidlc config models --agent architect --effort xhigh --model provider/raw-id --project --yes
aidlc config models --check
aidlc config models --reset --project --yes
aidlc config models --keep --yes
aidlc config models --session-model claude-opus-5.5   # Kiro CLI: your personal session model
```

変更の最後には、何が変わったか、その取り消しコマンド、誰に反映されるか（および未完了の
セットアップ手順があればそれ）が表示されます。`--json` と `--quiet` の出力は、Kiro の
agent モデルチェックが追加する内容を除き、変わりません。

Claude Code、Codex、opencode、Kiro CLI では、ポリシーが記録されていない間、回答するまで
更新のたびにセットアップがモデルについて尋ねます（Kiro IDE、Cursor、GitHub Copilot では
尋ねません）。モデルを今のままにすることも 1 つの回答です。モデルの質問で Enter を押す、
初回セットアップで `unchanged` を選ぶ、または `--keep` を使うと、providers の回答と並んで
`<harness>/tools/data/harness.json` に記録され、セットアップは尋ねなくなります。`--reset` で
解除します。

`--show --json` は、すべての agent の有効なモデル、effort、その由来を出力します。
`--check` は CI 向けの逆方向の確認で、記録したポリシーが harness の画面に完全には反映されて
いない場合に非ゼロで終了します。プリセットが何も変えない Kiro IDE、Cursor、GitHub Copilot
では、書き込めない記録済みの effort は `aidlc doctor` と同様にセッションに任され、チェックは
失敗しません。セッションがすべての agent のモデルと effort を決める Cursor と GitHub
Copilot では、問題のないチェックは、記録したポリシーが反映されていると言う代わりに、
`aidlc doctor` と同じくそのことを伝えます。

モデルとフラグのポリシーは、次の階層を末端の項目ごとにたどって解決されます。

1. tier とプリセットの表にある同梱のデフォルト
2. マシンの `${AIDLC_INSTALL_ROOT:-~/.local/share/aidlc}/aidlc.settings.json`
3. プロジェクトの `aidlc.settings.json`
4. 個人の `aidlc.settings.local.json`
5. 環境変数

bypass は上書きではなく加算されます。3 つのファイルのいずれかが記録している間、
そのスイッチはオンです。

プロジェクトファイルはコミットされるチームのポリシーです。ローカルファイルは個人のものです。
AI-DLC の管理する `.gitignore` ブロックに列挙されていて、`.gitignore` がそれより前の
インストールでは、そのファイルを作成する config コマンドが、代わりに clone 自身の
`.git/info/exclude` に追加します。どちらのファイルもチームのコードには数えません。変更には
`--project`、`--local`、`--global` のちょうど 1 つが必要ですが、bypass は例外です。レイヤー
指定なしの `--bypass` はローカルファイルに記録します。レイヤー指定なしの `--clear-bypass`
をあなた自身のターミナルで入力すると、記録しているすべてのファイルから解除します（チャットから
agent が実行した場合はローカルファイルだけを解除し、まだチェックをオフにしている
プロジェクトやマシンのファイルを示します）。対話ウィザードはレイヤーを尋ね、リポジトリ内
ではプロジェクトのポリシーを推奨します。認識されるプロジェクトの外では、マシンのレイヤー
だけが有効なので、`--global` が推定されます。`--show` は、有効な各値に採用元のソースを
付けて表示します。

3 つのファイルはすべて 1 つの厳格な schema を使います。未知のキーは安全側で失敗し、
`offline` や `release-base-url` などの update/release のキーはマシン専用です。
エディターは生成された `<harness>/tools/data/aidlc-settings.schema.json` を参照できます。
デフォルト設定のファイルは書き込まれません。

effort のみを定める変更不可のプリセットが 3 つ同梱されます。

| プリセット | Deciding | Reviewing | Writing up |
|--------|----------|-----------|------------|
| `thorough` | セッションの effort | `xhigh` | セッションの effort |
| `balanced`（ウィザードのデフォルト） | `medium` | `medium` | `medium` |
| `minimal` | `medium` | `medium` | `low` |

プリセットがモデル ID を設定することはありません。明示的なグループの調整値と agent ごとの
例外は、プリセットの effort を上書きできます。各セッションを 1 つのモデルで実行する
Kiro CLI では、代わりに各プリセットが 1 つのセッション effort になります。`minimal` は
low、`balanced` は medium、`thorough` は xhigh、またはそのモデルで次に低いレベルです
（[Kiro CLI (V2) session model and effort](harnesses/kiro.md#kiro-cli-v2-session-model-and-effort)）。

アップグレード時、`preset: balanced` または `preset: minimal` を記録しているインストールは、
次に projection が再生成されるときにこれらの effort を取り込みます。`aidlc update` の後、
各プロジェクトは次に開かれたときに記録済みのポリシーを再適用します（開いている作業は
そのまま続きます）。または `aidlc config models --preset balanced --project --yes`
（必要に応じて `minimal` に置き換えます）で明示的に選択します。update はマシンの runtime
だけを変更します。doctor と `aidlc config models --check` は変更を適用せず問題を報告します。
モデルのポリシーを記録していないインストールは、同梱の tier のデフォルトを維持し、影響を
受けません。

プリセットや既存の profile から、プロジェクトの profile を派生させます。

```bash
aidlc config models --from thorough --reviewing-effort medium \
  --save-as my-profile --project --yes
```

プリセットと profile に含まれるのはグループの effort だけです。生のモデル ID は agent ごとの
例外でのみ指定できます。`--yes` は変更を確認しますが、ポリシーを選ぶことはありません。
決定的なフラグがない場合、TTY ではモデルポリシーのウィザードが開き、TTY でない実行は
使い方の案内とともに失敗します。

harness は、自分が読める設定だけを受け取ります。Codex は `max` の effort を `xhigh` に
切り下げます。opencode は `xhigh` を `high` に切り下げます。Kiro CLI では、プリセットは
対話セッション全体に 1 つの effort を設定し、セッションモデルとともに個人の Kiro 設定に
保存します
（[Kiro CLI (V2) session model and effort](harnesses/kiro.md#kiro-cli-v2-session-model-and-effort)）。
明示的なグループの調整値は Kiro には反映先がなく、agent ごとのモデル例外は、その effort を
プロジェクトの `chat.modelDefaults` を通じて持ち込みます。そのプロジェクトでは、これが
個人の effort マップを置き換えます。Kiro CLI でモデルなしに設定した effort は他のツールの
ために保持され、コマンドは 1 行でそのことを伝えます。Kiro IDE、Cursor、GitHub Copilot には
プリセットやグループの effort の反映先がないため、セットアップはそこではプリセットを記録
しません。Kiro では `aidlc config models --agent` で、1 つの agent 自身のモデルと effort を
引き続き設定できます
（[One agent on its own model and effort](harnesses/kiro.md#one-agent-on-its-own-model-and-effort)）。
Cursor と Copilot では、それでも設定したモデルや effort は、それを適用するツールを使う
チームメイトのために保持され、効果のないキーは書き込まれず、コマンドはこのツールでは
ツール自身のモデル選択で選んだモデルが使われると 1 行で伝えます。この 3 つでは、すべての
agent がセッションのモデルと effort を使います（Kiro では、その agent にモデルや effort が
設定されていない限り）。セットアップのチェックと `aidlc doctor` は、ポリシーを求める代わりに
そのことを伝え、doctor はその harness 向けに名前指定で記録された agent モデルについてだけ
警告します。

モデルのポリシーは agent 単位です。stage ファイルがモデルや effort のキーを持つことは
ありません。stage の重要度は引き続き scope が持ちます。

### モデルと effort の選び方<a id="choosing-a-model-and-effort"></a>

AI-DLC は高性能な推論モデルで最もよく機能します。推奨モデルは Claude Opus 5.5 です。
モデルと effort を設定する場所は harness によって異なります。

- **GitHub Copilot、Cursor、Kiro IDE:** ホスト側で、セッション全体に対して設定します。
  すべての agent は `/aidlc` を実行しているチャットのモデルと effort を使い、AI-DLC が何を
  記録しても変わりません。例外は Kiro で、`aidlc config models --agent` により 1 つの agent
  自身のモデルと effort を設定できます
  （[One agent on its own model and effort](harnesses/kiro.md#one-agent-on-its-own-model-and-effort)）。
  手で `model:` 行を書くのではなく、そこで設定してください。手書きは
  `aidlc config models --check` でずれとして報告されます。Copilot では、CLI と VS Code が
  モデル名を異なる形で読むため、agent の `.md` ファイルの `model:` pin には移植性が
  ありません。
- **Claude Code、Codex CLI、opencode:** セッションのモデルと effort が、conductor と、継承する
  すべての agent を動かします。`aidlc config models` で agent の effort（`balanced`
  プリセットは medium に設定します）と agent ごとの例外を設定できます。
- **Kiro CLI:** セッションモデルと、その 1 つの effort です。`aidlc config models` は個人の
  Kiro 設定に保存します（プリセットが effort を設定します。`minimal` は low、`balanced` は
  medium、`thorough` は extra-high）。`/model` と `/effort` は Kiro 内でこれらを変更します。
  `/model` の切り替えが conductor の派遣する agent に反映されるのは、
  `/model set-current-as-default` で保存してからです。推奨セットアップは、モデルについて
  すでに保存した effort を維持します。Kiro IDE の行のセットアップは、Kiro CLI のセッション
  モデルだけを保存します（[First run](harnesses/kiro.md#first-run)）。
  [Kiro CLI (V2) session model and effort](harnesses/kiro.md#kiro-cli-v2-session-model-and-effort)
  を参照してください。

組織が Opus を提供せず、Claude Sonnet のような中位モデルだけを提供している場合は、
次のようにします。

- **セッションは medium の effort で始める。** workflow は多くのターンを実行し、effort が
  高いほどモデルは毎ターン長く考えるため、high や最大の effort では実行全体がずっと遅く
  高価になります。medium は、`balanced` プリセットが agent を設定できる harness で agent に
  与える値です。
- **effort を上げるのは必要な stage だけにする。** たとえば難しい Unit の Code Generation で
  上げ、その後また下げます。GitHub Copilot、Cursor、Kiro IDE、Kiro CLI では、これは
  セッションの effort です（Kiro IDE では、developer agent に effort が設定されていない
  限り）。Claude Code、Codex CLI、opencode では、Code Generation は developer agent で
  実行されます。developer agent は、プリセットや effort が記録されていない間だけセッションに
  従います。それ以外の場合、effort は記録された値です。上げるには記録します。たとえば
  `aidlc config models --agent developer --effort high --project --yes` です。これは
  workflow が開いている間も機能します。config は developer agent のファイルを書き換え、
  harness は次にその agent を起動するときにそれを使います（Claude Code は agent の次の
  起動時に反映し、すでに実行中のステップは開始時の設定を保ちます）。コマンドは元に戻す
  コマンドを表示します（1 つの agent の設定なら `--effort default` で、その設定だけを
  削除します）。
- **モデルや effort は stage の間に、新しいチャットで変更する。**
  [Changing Model Mid-Workflow](11-session-management.md#changing-model-mid-workflow) を参照して
  ください。

ワークショップを開催しますか。[Facilitator Guide](facilitator-guide.md) では、準備状況の
確認と、各実行を小さく保つ方法を扱っています。

### セッション内のエイリアス

`/aidlc --config [section]` は、同じ config の各セクションに対する会話形式のエイリアスです。
conductor は尋ねる前に現在の JSON の state を読み、あなたが望む変更だけを聞き取り、承諾
された各セクションを、正確な `aidlc config <section> <explicit value flags> --yes` コマンド
1 つで反映します。セクションを変更しなければコマンドは実行されません。反映または拒否の後、
エイリアスは停止します。workflow の作業を進めたり再開したりすることはありません。

### Runtime の診断

`aidlc config runtime` は、プロジェクトの hook が実際に使う環境を確認します。Linux では、
`getconf PATH` に加え、`/etc/environment` の `PATH` 行、`/etc/login.defs` の `ENV_PATH`、
`environment.d` から非対話のベースラインを導出します。macOS では `getconf PATH` に加えて
`/etc/paths` と `/etc/paths.d` を使います。Windows では、シェルの profile を読み込まずに
User PATH と Machine PATH を読み取ります。次に、インストールされた hook の内容が必要とする
コマンド（コピー projection では `bun`、ネイティブ projection では `aidlc`）を解決し、
選択した harness CLI を確認します。

```bash
aidlc config runtime --show
aidlc config runtime --check
aidlc config runtime --record-paths --yes
aidlc config runtime --reset --yes
```

`--record-paths` は解決した結果を `harness.json` に記録します。hook のコマンドは書き換え
ません。ホストの権限ルールと Codex の hook の信頼は、素の `bun` または `aidlc` という
コマンド接頭辞に紐づくため、絶対パスに置き換えると既存の信頼の契約が無効になるためです。
コマンドが対話シェルでしか使えないか存在しない場合、このセクションは代わりに
プラットフォーム固有の PATH の設定手順を示します。

`/aidlc --doctor` は同じ調査を `Runtime hook PATH` の行として表示します。コマンドが現在の
シェルの PATH にしかないものの、このプロジェクトの hook が発火している場合（直近 10 分
以内の、古くなっていない `.aidlc-engine/hooks-health/` 下の heartbeat で、その後終了して
いない起動からのもの）、この行は合格し、最後に発火した時刻を示します。harness が明らかに
その PATH を hook に渡しているためです。それ以外の場合は警告し、コマンドが見つかった
ディレクトリーを示し、ターミナルから起動した harness では変更は不要であることと、
`.bashrc` や `.zshrc` を編集してもこのチェックは変わらないことを伝えます。

harness CLI のチェックは、それぞれ対応する harness に `claude`、`kiro-cli >= 2.6.0`、
`codex >= 0.145.0`、`opencode` を要求します。Copilot CLI と Cursor の `agent` CLI は
参考情報です。これらのインストールは VS Code や IDE だけから使われることがあるためです。
Kiro ディストリビューション（`--harness kiro`）には別の CLI は不要です。`kiro-cli` は
任意で、ターミナルから AI-DLC を実行する場合にだけ必要となり、存在する場合は 2.24.1 に
照らして確認されます。

### Provider の診断

`aidlc config providers` は、このプロジェクトのインストールの provider の回答を記録します。
harness にすでに設定されている provider を維持するのがデフォルトの回答です。
Amazon Bedrock は明示的に選んだ場合だけです。Kiro CLI と Kiro IDE では、モデルアクセスは
Kiro に付属するため、尋ねません。`other` は手動で設定した provider 向けに引き続き利用でき、
確認のリマインダーが付きます。

```bash
aidlc config providers --provider current --yes
aidlc config providers --provider amazon-bedrock \
  --region us-east-1 --profile default --yes
aidlc config providers --show --json
aidlc config providers --check
aidlc config providers --mark-done bedrock-model-access --yes
aidlc config providers --reset --yes
```

`--region`、`--profile`、`--opencode-default` は、記録済みまたは選択した provider が
`amazon-bedrock` の場合にのみ適用されます。

資格情報の検出はオフラインのみです。AWS の環境変数、`~/.aws/config`、
`~/.aws/credentials`、ロールとコンテナーの資格情報の変数、AWS SSO のキャッシュを調べます。
STS、Bedrock、モデルのエンドポイント、その他のネットワークサービスを呼び出すことは
ありません。

記録した Bedrock の回答は、通常の段階的な config トランザクションで適用されます。

| Harness | 記録した回答の適用 |
|---------|-----------------------------|
| Claude Code | Bedrock を有効化し、あなた自身の `.claude/settings.local.json` に `AWS_REGION` と任意の `AWS_PROFILE` を書き込む（git は無視する。profile は `harness.json` に記録しない）。`.mcp.json` の AWS MCP の URL と `AWS_REGION` メタデータも同じリージョンに保つ |
| Codex CLI | 選択を記録し、provider、資格情報、モデルを `~/.codex/config.toml` で管理するよう案内 |
| Kiro CLI | provider の回答なし。モデルアクセスは Kiro に付属 |
| Kiro IDE | provider の回答なし。モデルアクセスは Kiro に付属 |
| opencode | `provider.amazon-bedrock.options.region/profile` を `opencode.json` に書き込むことを提案。`--opencode-default yes|no` で回答を記録 |
| GitHub Copilot | 手動の BYOK 環境設定の確認を記録 |
| Cursor | 手動の provider とモデル選択の設定の確認を記録 |

Bedrock のモデルアクセスと IAM 権限の確認は、オフラインでは自動化できません。そのため
record には名前付きの保留中の操作が含まれます。`--show` はそれらを一覧表示し、
`--check` は保留中の間は非ゼロのままで、`--mark-done <id>` が完了を記録します。Codex の
provider の設定は、完了後も明示的に自己申告扱いのままです。有効なユーザー設定や代替の
資格情報経路はオフラインでは解決できないためで、`--check` は設定を検証済みとは述べず、
その警告付きで成功を返します。
`--provider current` は harness に設定された provider を保持し、Claude、Codex、opencode の
プロジェクトファイルから、AI-DLC が同梱のデフォルトか以前の record に由来すると判断できる
Bedrock の値だけを削除します。カスタマイズした Claude のモデルエイリアスは保持されます。
カスタマイズした従来の Codex の Bedrock ブロックも保持されます。それがまだその provider を
指定している場合、`--check` は設定を問題なしとは言わず警告を報告します。
`--provider other` は手動で設定した Bedrock 以外の provider を記録し、`--acknowledge` が
指定されるまでその設定を保留中と報告します。`--reset` は、Claude、Codex、opencode の
プロジェクトファイルから、従来の AI-DLC の Bedrock デフォルトと完全一致する値や、以前の
記録済み回答のために書き込んだ値を削除します。由来を証明できない値は保持します。
Claude Code では、`--provider current`、`--provider other`、`--reset` はあなたの
`.claude/settings.local.json` から Bedrock のスイッチとリージョンも取り除きます。そこの
`AWS_PROFILE` は残り、コマンドはそのことを伝えます。

Claude Code では、Bedrock の回答は人それぞれのものです。チームメイトの clone には
プロジェクトの record は含まれますが、あなたの設定は何も含まれません。
`aidlc config providers --check` と doctor は、Bedrock が記録されているのに自分には
有効になっていないことを、一度だけ警告します。以前のリリースでセットアップしたプロジェクトは、
誰かが `aidlc config providers` に再び回答するまで、共有の `.claude/settings.json` に回答を
保持します。再回答すると、本人のファイルに移動してそのことを伝えます。更新や update では
そのままです。

質問は目の前の harness に合わせた文言になっているため、各インストールは、実際に存在する
2 つの経路を提示します。

| Harness | `amazon-bedrock` が記録するもの |
|---------|--------------------------|
| Claude Code | あなた自身の `settings.local.json` の AWS リージョンと profile、および `.mcp.json` があればその AWS MCP のリージョン |
| Codex CLI | プロジェクトの record の AWS リージョンと profile。その後 `$CODEX_HOME/config.toml` でのユーザーレベルの provider 設定を案内 |
| OpenCode | AWS リージョンと profile。`opencode.json` への書き込みを提案 |
| GitHub Copilot | Copilot の BYOK provider 変数を自分で設定すること |
| Cursor | Cursor で provider を自分で構成すること |


Kiro CLI と Kiro IDE は独自のモデルアクセスを提供するため、AI-DLC はモデル provider を
設定しません。`aidlc config providers` はモデルアクセスが Kiro に付属すると述べ、何も
尋ねません。Kiro IDE で `kiro-cli` を読めない場合の初回ウィザードも同様です。Kiro CLI、
および読み取れる `kiro-cli` がある Kiro IDE では、ステップ 2 は代わりに Kiro CLI の
セッションモデルを選びます。provider のフラグは拒否され、従来の record があっても
Providers の行は `[ok]` になります。`aidlc config providers --reset --yes` は、以前の
ビルドが残した record を消去します。以前のビルドの `builtin` の record も引き続き読み込まれ、
保留中の操作なしの harness 管理として扱われます。従来の Kiro の Bedrock の record も、
保留中の操作を含めて無視され、そこから何も書き込まれません。
`.kiro/settings/mcp.json` の `aws-mcp` のリージョンは単なる MCP の設定で、モデル provider の
回答ではありません。以前のビルドの Bedrock の回答が入れたものでも、あなたが入れたもので
も、そのファイルのリージョンは更新を経て保持され、`--reset` はそのファイルに触れません。

他のすべての harness は、現在の provider を維持するか、Amazon Bedrock を選ぶかを尋ねます。
AWS の資格情報が検出された場合も含め、現在の provider の維持がデフォルトです。Copilot と
Cursor は、独自の BYOK や provider の設定を通じて Bedrock に接続します。AI-DLC はこれを
実行するのではなく、保留中の操作として追跡します。

Kiro では、従来の record があっても `--check` は回答は不要と伝え、ゼロで終了します。回答の
ない GitHub Copilot と Cursor では、`--check` と `doctor` は、モデルアクセスはセッションに
付属するため回答は不要と伝え、`--check` は独自の Amazon Bedrock アクセスを記録する
コマンドを示します。それ以外の未記録のセクションでは、検証済みの回答を報告する代わりに
その状態を示し、同梱のフォールバックの内容は有効なので、やはりゼロで終了します。

これらの harness では、`keep current` が最初の回答でありデフォルトです。`amazon-bedrock`
は 2 番目の回答です。記録済みの回答でセクションに再び入ると、それは保持されます。Bedrock は
明示的に置き換えない限りリージョンと profile を維持し、`other` は保留中の手動設定の操作を
維持します。保留中の操作は引き続き `--mark-done` で完了できます。

### 信頼の診断

`aidlc config trust` は、ホスト固有の信頼を読み取り、検証します。信頼の seed、権限ルール、
IDE の設定を再生成することはありません。プロジェクト外への書き込みは、Kiro IDE と
Kiro CLI の Workflows スイッチ、および Windows の Kiro IDE のデフォルトターミナルだけで、
あなたが求めた場合にだけ行います。

```bash
aidlc config trust --show
aidlc config trust --check
aidlc config trust --acknowledge --yes
aidlc config trust --reset --yes
aidlc config trust --kiro-workflows off --yes   # Kiro IDE; or: on
aidlc config trust --kiro-cli-workflows off --yes   # Kiro CLI; or: on
aidlc config trust --kiro-terminal powershell --yes   # Kiro IDE on Windows
```

Kiro IDE では、`--show` と `--check` は Kiro の Workflows スイッチ（Kiro のユーザー設定の
`kiroAgent.workflows.enabled`。すべてのプロジェクトに適用されます。オンの間は AI-DLC の
レビューと helper が実行されません）も読み取ります。`--kiro-workflows off|on` はそのキー
1 つだけを変更し、ファイルの他のバイトはすべて保持します。Workflows がオンで、この
コンピューターでまだ回答していない場合、セットアップは一度だけ尋ね、
`aidlc config --yes` はオフにします。回答は AI-DLC インストールフォルダーの
`kiro-ide-workflows` に保持されるため、他のプロジェクトで再び尋ねることはありません。
その設定ファイルに AI-DLC が読み進められないエラーがある場合、Kiro は Workflows をオンと
読んでいる可能性があります。そのため `--show` は読み取れなかったと伝え、`--check` と
セットアップは（以前の回答に関係なく）ファイルが再び読めるようになるまで警告し、次の
Kiro IDE のチャットが一度だけ知らせます。そのファイルのエラーを修正してください。同じ
Kiro の行で、`--show` と `--check` は Kiro CLI 自身の Workflows スイッチ（`kiro-cli
settings` を通じて読む、Kiro CLI 設定の `chat.enableWorkflows`）も読み取ります。これは
Kiro CLI のチャットで同じツールを使えなくします。`--kiro-cli-workflows off|on` は Kiro
CLI を通じて設定し、回答は Kiro IDE のものとは別に `kiro-cli-workflows` に保持されます。
応答する Kiro CLI がない場合は表示されません。
[Kiro's Workflows feature](harnesses/kiro.md#kiros-workflows-feature-stops-ai-dlcs-reviews-and-helpers)
を参照してください。

Windows では、Kiro IDE は agent のコマンドをデフォルトのターミナル profile（Kiro のユーザー
設定の `terminal.integrated.defaultProfile.windows`）で実行します。それが Command Prompt
（Kiro はコマンドが 1 秒以内に終わる場合にしか応答を表示しないため、AI-DLC の応答の大半が
空で返ります）で、このコンピューターでまだ回答していない場合、セットアップは PowerShell に
設定するかを一度だけ尋ねます。`aidlc config --yes` はそれを設定し、
`--kiro-terminal powershell` は単独で設定します（すでに PowerShell の場合はそう伝えます）。
いずれもそのキー 1 つだけを変更して他のバイトはすべて保持し、回答は AI-DLC インストール
フォルダーの `kiro-ide-terminal` に保持されます。
[Command Prompt as Kiro's terminal](harnesses/kiro.md#command-prompt-as-kiros-terminal-on-windows)
を参照してください。

Codex では、このチェックは `$CODEX_HOME/config.toml` に、プロジェクト固有の信頼の seed
エントリ一式がすべて揃っていることを要求します。サポートされる対処は 2 つで、TUI で一度
`Trust all and continue` を実行するか、`<PROJECT_DIR>` を置き換えて seed 全体をマージする
かです。それまで Codex の hook は 1 つも発火しません。
`--dangerously-bypass-hook-trust` は信頼されていない hook を発火させません。また seed を
もう一式追記すると、不正な TOML になります。

Kiro ディストリビューションでは、信頼は conductor の `permissions`
（`.kiro/agents/aidlc-aidlc.md`）に同梱されるため、チェックはそこでは何も追加しません。
Kiro IDE 1.x は `.vscode/settings.json` の `kiroAgent.trustedCommands` を読まなくなりました。
`--show` は選択した harness の信頼ファイルと allowlist ファイルを一覧表示します。

Copilot では、チェックは Copilot CLI の `trustedFolders`（`COPILOT_HOME` の下の
`config.json`。なければ Windows では `%USERPROFILE%\.copilot`、それ以外では `~/.copilot`）
を読み、プロジェクトが対象に含まれていない場合に警告します。プロジェクトより上位の
フォルダーも対象になります。VS Code はこの一覧を読みません。VS Code の hook には信頼された
workspace と Chat: Use Hooks 設定のオンが必要で、AI-DLC はそれらを確認できないため、Trust
の行はそれらを名前で挙げます。CLI がプロジェクトを信頼していない場合、
`aidlc config trust`（とセットアップの手順）は方法を伝えます。プロジェクトで一度
`copilot` を実行し、「Yes, and remember this folder for future sessions」を選びます。
フォルダーを信頼するとそのコードが実行できるようになるため、AI-DLC が CLI の
`config.json` を自分で編集することはありません。

信頼のチェックは、コピーインストールで見落としがちなプロジェクトの兄弟ディレクトリーも
検証します。すべての harness の `aidlc/`、Codex の `.agents/`、opencode と Copilot の
`.aidlc/` engine です。

doctor は、インストールされた指示ファイルを config の所有ベースラインと照らして分類
します。管理ブロックが無傷なら `block present, user content preserved`、ブロックかファイルが
欠けていれば `aidlc config` を実行するよう伝え、手で変更された管理ブロックや
フレームワーク所有のファイル全体は競合と報告します。onboarding の `# AI-DLC` タイトルの
代わりに書かれた行は競合ではありません。それはプロジェクト自身のものです（後述）。複数の
harness ツリーがある場合、この行は呼び出し元の harness に従います。

### プロジェクトのフラグ

`aidlc config flags` は、デフォルトの scope、swarm モード、hook のデバッグ、sensor の
タイムアウト、質問の保持期間、明示的な guard の bypass や儀式の停止スイッチについて、
プロジェクトの回答を記録します。

```bash
aidlc config flags --default-scope <installed-scope> \
  --swarm on --hook-debug off --sensor-timeout-ms 90000 \
  --question-retention-days 30 --project --yes
aidlc config flags --bypass AIDLC_SKIP_ARTIFACT_GUARD --local --yes
aidlc config flags --show
aidlc config flags --check
aidlc config flags --reset --project --yes
```

実際の環境変数が常に優先されます。既存のツールと hook は最初に環境を読み、変数がない
場合にローカル、プロジェクト、マシンの設定を解決します。これにより CI や一回限りの
シェルの export がスクリプトで扱えるままになります。

`--question-retention-days <days|unlimited>` は、回答されなかった質問について、AI-DLC が
依頼のコピーを保持する期間を制御します。正の整数が記録されていない限り、デフォルトは
無制限です。値を設定すると、その日数より古いコピーは、次に AI-DLC が作業をするときに
削除されます（status、help などの問い合わせでは何も削除しません）。期限切れの質問に回答
すると拒否されます。`unlimited` を渡すと、他のフラグを変えずに、選んだ設定レイヤーから
値を削除します。対応する環境変数の上書きは `AIDLC_QUESTION_RETENTION_DAYS` です。

デフォルトの scope 名は、インストールされた scope ファイルから読み取ります。このセクションは
組み込みの scope 名で分岐しないため、scope の名前変更や plugin の scope はデータのまま
扱えます。Claude Code では、config は `.claude/settings.json` のステージされた
`AWS_AIDLC_DEFAULT_SCOPE` の値も書き換えます。そうしないと、同梱のセッション環境が、
優先度の低い record を覆い隠してしまうためです。

記録できる bypass には、文書化された復旧用スイッチと儀式のスイッチが含まれます。

- `AIDLC_SKIP_ARTIFACT_GUARD`
- `AIDLC_SKIP_HUMAN_PRESENCE_GUARD`
- `AIDLC_SKIP_REVISION_BACKSTOP`
- `AIDLC_SKIP_SUMMARY_CONFIRMATION_GUARD`
- `AIDLC_DISABLE_ENSEMBLE_EVIDENCE`
- `AIDLC_DISABLE_PLAN_APPROVAL_GUARD`
- `AIDLC_DISABLE_REVIEWER_SCOPE_HOOK`
- `AIDLC_DISABLE_REVIEW_FREEZE_HOOK`
- `AIDLC_DISABLE_USAGE_TRACKING`
- `AIDLC_DISABLE_SENSORS` — sensor の実行と sensor の gate チェックを無効化
- `AIDLC_DISABLE_LEARNINGS` — stage の learnings の儀式を無効化
- `AIDLC_DISABLE_SUMMARY_CONFIRMATION` — stage の承認ではなく、別個の summary 確認のチェックポイントを無効化

ウィザードが bypass を提案することはありません。明示的な `--bypass <name>` が必要です。
`--show` は、有効なすべての bypass と、それが guard を弱める影響を表示します。記録や解除を
すると、変更内容と取り消しコマンド、切り替えたチェックの行（と未完了のセットアップ手順が
あればそれ）だけが表示されます。`--json` と `--quiet` の出力は変わりません。
使用量追跡、sensor、learnings を除くすべての bypass は、人からチェックを 1 つ取り除くため、
オンの間 AI-DLC は 1 行でそのことを伝えます。次のステップで、すべてのチャットの開始時に
（セッション開始時のコンテキストを表示しない opencode を除く）、`--show` で、そして doctor
の Flags の行で伝えます。その行には、どのチェックか、いつからか、どう設定されたか、
再びオンにする `--clear-bypass` コマンドが示されます
（[CLI commands](12-cli-commands.md) の「Environment kill switches」を参照）。

このうち 4 つは、マシン全体の fence をオフにします。問題が 1 台のマシンではなく 1 つの
作業にある場合は、`/aidlc config set guard.<fence> off` でその作業だけの fence を 1 つ
下げ、記録し、次の作業では元に戻せます。
[Guard Policy](13-customization.md#guard-policy) と
[The five fences](13-customization.md#the-five-fences) を参照してください。

### プロジェクトの選択

`aidlc config project` は、インストールする plugin の選択、MCP の同意、シェル補完の回答を
記録します。

```bash
aidlc config project --plugins aidlc,test-pro --mcp none \
  --completions zsh --yes
aidlc config project --show --json
aidlc config project --check
aidlc config project --reset --yes
```

コピーチャネルの projection では、`config project` は、プロジェクトがすでに持っている
リリースのプロジェクト自身のファイルから、plugin、MCP、補完の選択を適用するため、
ダウンロードは不要です。MCP を再びオンにする場合は、harness フォルダーが保持する同梱の
サーバー一覧を読みます。リリースが必要になるのは、プロジェクトが別のリリースに pin されて
いる場合か、harness フォルダーにその一覧がない場合だけです。その場合、ターミナルでは
尋ね、スクリプトでは `--download` を追加します。
代わりに `--from <path>` を使うと、ダウンロードしたファイル（
`aidlc-copy-runtime-X.Y.Z.tar.gz`、それを展開した `runtime/` フォルダー、または 1 つの
harness ルート）を使います。`.mcp.json` に自分で追加したサーバーは、記録も削除も
されません。

plugin 名は、インストールされた graph、scope、plugin の sidecar から検出されます。
ハードコードはされていません。選択には引き続き `harness.json` の既存のトップレベル
`plugins` 配列を使うため、graph と runner の再生成は、plugin の合成と同じ選択の継ぎ目を
使います。workflow が開いている間のプロジェクトの変更は、他の更新と同様に実行され
（「Refresh Safety」を参照）、何が変わったかを伝え、1 つのコマンドで表せる場合は以前の
選択に戻すコマンドも示します。開いている作業が必要とする plugin をオフにすると、その作業を
挙げます。plugin を再びオンにすれば作業は続きます。同じコマンドに `--dry-run` を付けると、
プロジェクトや設定ファイルを変更せずに計画をプレビューできます。

MCP の同意は引き続き `defaults` か `none` です。以前の同意がない状態での非対話の
プロジェクト変更は `none` を記録します。ただし `.mcp.json` に同梱サーバーが同梱時のまま
すでにある場合は、`defaults` を記録してそこのサーバーを保持し、何も追加しません。
`--yes` は変更を確認するだけで、MCP エントリを追加することはありません。

Claude Code では、`.mcp.json` が同意で管理される対象です。`--check` は `defaults` と
`none` の両方を検証し、その後の通常の config の更新は回答を再適用します。Kiro CLI は常に
`.kiro/settings/mcp.json` を同梱します。`defaults` はそのファイルと 5 つの同梱サーバーで
満たされ、`none` は指示のみの希望で、フレームワーク所有のファイルを削除しません。現在の
Codex、opencode、Copilot、Kiro IDE、Cursor のディストリビューションには MCP の反映先が
ないため、記録した回答は情報にすぎず、`--check` が恒久的に失敗することはありません。
`--show` は、MCP ファイルがある場合は実際のファイル名を示します。

補完は指示のみで、マシンのファイルは書き込みません。ネイティブインストールは次のような
コマンドを表示します。

```bash
eval "$(aidlc system completions bash)"
```

コピーチャネルのインストールは、対応する Bun の呼び出しを表示します。たとえば次のとおり
です。

```bash
eval "$(bun .claude/tools/aidlc.ts system completions bash)"
```

Fish は `... completions fish | source` を使います。PowerShell は
`... completions powershell | Out-String | Invoke-Expression` を使います。

既存のプロジェクトスタンプは、更新時の harness を固定します。新しい対話プロジェクトでは
harness を尋ね、非対話の実行には `--harness` が必要です。`.aidlc-version` がある場合、
config は、そのとおりのバージョンでプロジェクトの harness と一致するソースを要求します。

config は、`.git`、`package.json`、`Cargo.toml`、`go.mod`、`pyproject.toml` を含む
ディレクトリー、またはすでに AI-DLC の harness ツリーがセットアップされた
ディレクトリーを認識します。それ以外では、対話モードは確認を求め、非対話モードは
`--project-dir` を必須とします。

Claude の任意の MCP 連携は、TTY がない場合は `none` がデフォルトです。以前の選択がない
場合、人の TTY には尋ねます。`--yes` と `--json` は MCP への同意を与えません。信頼できる
自動化では、`--project-dir`、`--harness`、`--mcp defaults|none` を明示的に指定します。
JSON は出力を制御しますが、それだけでは TTY のプロンプトを無効にしません。

スクリプトで厳密に承認するには次のようにします。

```bash
token=$(
  aidlc config --project-dir "$PWD" --harness claude --mcp none \
    --dry-run --json | jq -r .data.planToken
)
aidlc config --project-dir "$PWD" --harness claude --mcp none \
  --plan-token "$token" --json
```

両方の呼び出しで、同じソースと動作のオプションを使ってください。プレビュー後にソースの
バイト列、オプション、プロジェクトの状態が変わると token が変わり、適用は安全側で失敗
します。

### 更新の安全性<a id="refresh-safety"></a>

作業が開いている間に実行した `aidlc config` は、parked の workflow を含め、拒否されずに
実行されます。設定の変更（`config models`、`flags`、`runtime`、`providers`、`trust`）は
プロジェクト自身のファイルを読み、リリースを取り込みません。それぞれ変更内容を表示し、
1 つのコマンドで以前の値に戻せる場合はそのコマンドも表示します。モデルやフラグの変更は、
それを取り込む開いている workflow も示します。bypass、hook のデバッグ、sensor の
タイムアウト、質問の保持期間は、再起動なしですぐに適用されます。モデルと swarm は次の
ステップから適用されます（実行中のステップは開始時の設定を保ちます）。ただし Kiro CLI では、
実行中のセッションは開始時の設定を保つため、モデルや effort の変更は次の Kiro CLI
セッションから適用されます。デフォルトの scope は新しい作業にのみ適用され、保存した
モデル profile は `--from` で読み込むまで何も変えません。runtime、providers、trust の回答は
workflow の行を表示しません。また、他の設定ファイルが記録していない bypass を記録または
解除するコマンドで、コマンドを実行する環境にその変数が設定されている場合も、他に何を
変更しても workflow の行は表示しません。開いている作業は、それが動くエディターや CLI の
環境を読み、コマンドからはそれが見えないためです。

リリースのファイルを取り込む更新（通常の `aidlc config`、`--from`、`--download`、
`config project`、または pin されたプロジェクトで先に必要な update）も実行され、次の
ように伝えます。

```
  Updated. Your open work (default/add-login) carries on.
```

実行されない更新が 1 つあります。このコンピューターより新しいリリースでセットアップした
プロジェクトで、このコンピューターの古いリリースのファイルを取り込むことになる更新は、
何も変更せず、代わりに手順を示します。そのリリースへの update、またはプロジェクトを
このコンピューターのリリースに引き下げる pin です。

そのプロジェクトで、agent があなたの言葉を何も含まず自分から、このコンピューターの
リリースが知らない要求を AI-DLC に渡した場合、ネイティブインストールは AI-DLC を更新して
続行するかを一度だけ尋ねます（`This project was set up with a newer
AI-DLC, <its release>, and this computer has <yours>. Want me to update AI-DLC
now and carry on?`）。パッケージマネージャーのインストールは、独自の 1 ステップを伝えます。
それ以外はすべてこれまでどおり動きます。

新しいリリースが、すでに完了した stage を以前と異なる方法で行うようになり、あなたの側は
何も変わっていない場合、作業はそのまま有効で、やり直しを求められることはありません。その
stage が以前は不要だった文書を必要とするようになった場合は、次のステップで一度だけ伝え
ます。たとえば「AI-DLC now does Functional Design differently from when yours ran; your
work stands, and `/aidlc --stage functional-design` goes back to it (the stages
after it reopen too).」のようになります。それ以外の場合は伝えず、`/aidlc --status` にその
行が表示されます。あなた自身の作業への変更には、通常の質問が引き続き出ます。

ファイルが別のリリースから来た場合、次の行で戻し方を伝えます。

```
  To go back: `aidlc config --pin 2.9.0 --yes` (this pins the version for everyone on the project; `aidlc config --unpin` removes the pin).
```

すでに pin されたプロジェクトでは、`--pin` の部分だけを示します。コピーしたプロジェクト
では、行は代わりに以前のリリースのファイルを示します。
`aidlc-copy-runtime-2.9.0.tar.gz` とその `.sha256` を 1 つのフォルダーに入れてから、
`bun .claude/tools/aidlc.ts config --from <that file> --yes` を実行します。開いている作業の
横に追加した harness は指定したファイルから来て、その行は追加したフォルダーを示します
（`Added .codex. Your open work (...) carries on.`）。harness を削除するコマンドはないため、
取り消しの行はありません。

更新は次のものを保持します。

- すべての workspace の record、audit のシャード、knowledge、および同梱の projection に
  ないその他のプロジェクトファイル
- 既存の `aidlc/active-space` と space の memory ファイル（プロジェクト所有の seed）
- 可変の `tools/data/harness.json` にある、識別情報以外のすべての兄弟キー（plugin の選択や
  今後のポリシーの record を含む）
- plugin が合成したファイルと記録済みの stage への contribution。その後 graph、runner、
  scope、コンパイル済みの表を再生成する
- upstream が書いた orchestrator の本文。コンパイル済みの stage と scope の領域は、保持した
  プロジェクトの構成から再構築する
- AI-DLC が管理するフォルダー内にホストツールが自分用にインストールするもの。たとえば
  opencode が初回起動時に `.opencode/` の下に書く `package.json`、`.gitignore`、
  `node_modules/`（リンクを含む）。config はこれらをコピー、所有、削除しない
- Kiro CLI が 3.0 engine 向けにアップグレードした `.kiro/agents` の agent ファイル
  （Kiro は置き換えた各ファイルを隣に `.json.bak`、次に `.json.bak.1` と順に保持する）。
  更新は Kiro が残したまま保持し、1 行でそのことを伝え、リリースの残りを取り込む。
  `aidlc config --harness kiro-v2
  --force` はリリースの版を取り込み、Kiro は次に 3.0 engine で起動するときに再び
  アップグレードする。リリースがそのようなファイルの許可内容を変える場合（Kiro の
  アップグレード元ファイルにあった allow エントリを削除する、または deny エントリを追加
  する）、更新は自分でリリースの版に戻す。条件は、あなた自身の Kiro 設定で
  `chat.enableAutoAgentUpgrade` が `false` でないこと（Kiro CLI 2.37 以降、Kiro は次の
  3.0 起動時に自分で再びアップグレードする。古い Kiro CLI は先に尋ねる）、そのファイルが
  AI-DLC がそこに書いたものであること、Kiro が書いて以降、Kiro のコピーを誰も変更して
  いないこと（Kiro がファイルに書く `kiroUpgrade` stamp が今も一致する。Kiro が stamp を
  付けなかったコピーは、設定が `true` で、`tools`、`hooks`、`permissions` 以外のすべての
  フィールドが元のファイルのままの場合にだけ戻す）。それ以外の場合は Kiro のコピーを
  保持し、そのファイルがまだ古いリリースの許可内容を許していることと、`--force` で
  リリースの版を取り込めることを 1 行で伝える。リリースがそのようなファイルを同梱しなく
  なり、Kiro のアップグレード元が AI-DLC の書いたファイルで、stamp が今も一致する場合、
  更新はリリースが同梱しなくなった他のファイルと同じように削除し、Kiro のバックアップは
  保持して、1 行でそのことを伝える

`aidlc/` の下では、インストールと更新はそれらの seed だけをコピーします。clone の識別情報、
セッション、engine の健全性などのマシンごとの state は、インストールされた runtime から
コピーされることも、インストールのベースラインに記録されることもありません。

ローカルで変更されたフレームワーク所有のファイルは、以前のベースラインと競合します。
`--force` は、手で書かれた orchestrator の本文へのローカル編集も含めて、それらのファイルを
更新後の候補で置き換えます。無関係なプロジェクトの内容を自分のものにすることはありません。
改行コードだけの違いはローカル変更ではありません。Git はチェックアウト時にそれを書き換える
ため（Git for Windows はデフォルトで LF のファイルを CRLF でチェックアウトします）、設定済み
プロジェクトの clone、ブランチ切り替え、stash pop、新しい worktree は、競合なしで更新
されます。`aidlc doctor` は、更新が拒否するファイルを `AI-DLC files` の行に示します。

1 行だけ例外があります。Claude Code の `.claude/CLAUDE.md` と、Copilot の `AGENTS.md` の
AI-DLC の部分は、`# AI-DLC` タイトルで始まります（以前のリリースは、そこに
`# Project Name <!-- Replace with your project name -->` を同梱していました）。変更が
タイトルの位置に書かれた行だけの場合、更新はその行を保持して残りを更新し、競合に
なりません。それ以外の変更は上記のとおり競合します。プロジェクトの名前、メモ、rule は、
すべてのツールが読む `aidlc/spaces/<space>/memory/project.md` に書いてください。

新しいリリースが同梱しなくなった、変更されていないフレームワークファイルは削除され、
config はそれぞれを挙げます。更新は `Removed N files that are no longer
part of AI-DLC <version>:` と一覧を表示し、`--dry-run` は同じ一覧を `Will remove` として
表示します。同じフォルダー内の複数のファイルは 1 行にまとめられます。削除されるファイルが
すべて git で追跡されている場合、config は取り戻すための `git restore <path>` も示します。
以降の更新は、復元したファイルをそのままにします。JSON では、これらの操作に
`detail: "no longer shipped"` が付きます。

`.claude/settings.json` はプロジェクトのものです。AI-DLC はファイル全体を所有するのではなく、
エントリを提供します。provider、scope、モデルの回答を伴うものも含め、リリースの更新は、
所有の競合なしにそれらのエントリをマージします。`--force` でもこれは変わりません。

Claude では、更新は AI-DLC の hook の登録を同梱の event、matcher、コマンドに戻し、その後に
あなた自身の hook グループを追加します。同梱の `permissions.allow` エントリを先頭に置き、
あなたが追加した allow エントリ、`deny`、`ask`、その他の権限キーを保持します。廃止された
同梱の allow エントリは自動では削除されません。チームがそこに設定したステータスラインは
保持されます。AI-DLC 自身の `statusLine` は、このファイルには同梱されなくなりました。更新は
それを取り除き、それを持っていた各 clone は、その人自身の `.claude/settings.local.json` に
保持します（本人のステータスラインを覆う場合は一度だけ伝えます）。それ以外では、誰かが
`--statusline on` でオンにした場合にだけ表示されます。
`companyAnnouncements` は、存在しないか同梱のベースラインと一致したままの場合に更新され、
それ以外の場合はあなたの値が保持されます。どちらのカスタムキーも、削除して更新すれば
同梱の値になります。環境変数やその他のトップレベル設定（`disableAllHooks` を含む）は、
記録済みの provider やプロジェクトの回答に由来する値を除き、あなたのままです。

`.codex/config.toml` もプロジェクトのものです。AI-DLC はキー単位で設定を提供します。
`developer_instructions`、`sandbox_mode`、`suppress_unstable_features_warning`、
`tool_output_token_limit`、および `[shell_environment_policy]`、
`[sandbox_workspace_write]`、`[agents]`、`[features]`、`[tools]` テーブルに同梱するキー
です。AI-DLC の `[tui]` の `status_line` はプロジェクトの選択（`--statusline on|off`）です。
更新がこれを同梱、廃止、変更することはありません。provider、scope、モデルの回答を伴うものも
含め、更新はこれらのキーだけを変更し、他のバイトはすべて保持します。あなた自身のキー
（AI-DLC のテーブル内のものも含む）、独自のテーブル（`[agents.<role>]` や
`[mcp_servers.<name>]` など）、コメント、順序、表記です。誰も変更していない AI-DLC の値は
リリースの値になります。変更した値はあなたのままで、リリースが異なる値を同梱する場合は
注記が出ます（キーを削除して更新すれば取り込めます）。削除した AI-DLC のキーは、注記付きで
復活します。以前のリリースが同梱した `AIDLC_RULES_DIR` の値は、切り替えでどの space に
なっていても空にされ、そのテーブル内のあなた自身のキーは残ります。そこに指定した独自の
フォルダーはあなたのままです。すでに独自の `.codex/config.toml` を持つプロジェクトは、
初回インストールでそれを保持し、AI-DLC が設定を追加します。更新が安全にマージできない
ファイル（パースできない、または配列テーブルのように、AI-DLC のテーブル名を別の用途に
使っている）は、引き続き競合を報告します。その場合 `--force` は、無関係なプロジェクト所有の
フィールドを保持しつつ AI-DLC のテーブルを復元します。明示的な `--from` は、プロジェクトの
コピーではなくそのソースを選びます。

`.claude/settings.json` や `.codex/config.toml` の AI-DLC のエントリが復元または追加された
場合と、それらの 1 つについてあなた自身の値（カスタムの Claude の announcement や Codex の
キー）を保持しつつ、このリリースが異なる値を同梱している場合、人向けの出力は `Note:` を
表示します。JSON 出力は同じメッセージを `data.notes` に含めます。復元するには、素の対話
セットアップではなく、`aidlc config --harness claude` または
`aidlc config --harness codex` を使ってください。コピーチャネルのプロジェクトは、
`--from <the runtime/<harness> root you copied
from>` も渡します。

`opencode.json` はチームのものです。config は AI-DLC のエントリを追加し、他のすべての
キー、値、コメント、行を保持します。provider の回答は、AI-DLC が書いたエントリだけを
編集します。

### ルートの連携ファイルと所有<a id="root-integrations-and-ownership"></a>

| 対象 | Harness | ポリシー |
|---------|-----------|--------|
| `.gitignore` | すべて | インストール済み harness の同梱エントリの和集合を含む、マーク付きの AI-DLC ブロックを 1 つ所有。その外側はすべてのバイトを保持 |
| `.gitattributes` | Claude, Codex, Cursor, OpenCode, Copilot | `aidlc/spaces/*/intents/` を GitHub と GitLab の request の diff で生成ファイルとしてマークするマーク付きブロック 1 つ。共有（`shared: "union"`）。プロジェクトの既存ファイルでは先頭に置き、後続のチーム自身の行が優先されるようにして、外側はすべてのバイトを保持。config がマージできないファイル（通常ファイルでない、UTF-8 でない、壊れたマーカー、編集されたブロック）は config を止めずにそのまま残し、`--force` は他のファイルと同じように働く |
| `.mcp.json` / `mcpServers` | Claude | 同意され、ベースラインが所有するエントリだけを追加または削除。ユーザーのキーと上書きは保持 |
| `.kiro/settings/mcp.json` / `mcpServers` | Kiro CLI | `.mcp.json` と同じくサーバー単位。変更していない AI-DLC のサーバーだけがリリースに追従。追加したサーバーと、オンにした同梱サーバーは保持。セットアップ時点でプロジェクトにあったファイルは拒否せずマージ |
| `AGENTS.md` | Kiro CLI, Kiro IDE, Codex, Cursor, OpenCode, Copilot | マーク付きブロック 1 つ。`@` import を持つブロックの Copilot を除き、harness 中立で共有（`shared: "identical"`）。プロジェクトの指示は保持 |
| `opencode.json` | OpenCode | `json-entries`: AI-DLC のエントリ（`$schema`、`skills.paths` と `instructions` の文字列、`permission` ルール）を、存在しない場合にだけ追加。チーム自身のコマンドに対するルール（`rm -r...` と `git push` の前の確認）は map の先頭に置き、後続のチームのルールが引き続き決定する。チームのモデル、provider、独自の指示とルール、コメント、レイアウトは保持。AI-DLC が書いたものを記録し、その値のままのエントリだけを追従または廃止。以前のリリースで AI-DLC が全体を書いたファイルは引き継ぐ。コピー runtime はこのファイルを含まず、そのセットアップ（またはセットアップが未実行の場合の最初のセッション）が AI-DLC の部分を追加 |
| `.vscode/settings.json` | Copilot | `jsonc-settings`: `chat.agent.maxRequests`（200）と `chat.useHooks`（true）を、それぞれプロジェクトが設定していない場合にだけ追加。他の誰かが設定した値、他のキー、コメントは変更しない。AI-DLC が追加したものだけを記録し、廃止時は AI-DLC が書いた値のままの場合にだけ削除。一度追加した後、チームが保持しているファイルから取り除いたキーは再追加しない。コピー runtime はこのファイルを含まない |

**1 つのプロジェクトで複数の harness を使う場合。** harness は、engine ディレクトリーが
異なり、排他的な管理ブロックを共有しない場合に共存できます。`AGENTS.md` は Kiro CLI、
Kiro IDE、Codex、Cursor、OpenCode の間で中立かつバイト単位で同一（`shared: "identical"`）
なので、これらのうち engine ディレクトリーが異なるものは共存できます。Codex の harness 固有の
onboarding は、プロジェクトが信頼されている場合、プロジェクトの `.codex/config.toml` の
`developer_instructions` を通じて注入され、`.codex/onboarding.md` はその読める形の
コピーです。
Claude Code は他のどの harness とも共存できます。Copilot の `AGENTS.md` は排他的な
ままです。そのブロックを同梱する他の harness と組み合わせると、どちらを先にインストール
しても `cannot coexist in one project` で拒否されます。
Kiro CLI と Kiro IDE は引き続き `.kiro/` を、OpenCode と Copilot は `.aidlc/` を共有する
ため、これらの組は共存できません。Kiro CLI と Kiro IDE は、代わりに互いに置き換えることが
できます。どちらか一方があるプロジェクトで、`aidlc config --harness kiro`（または
`--harness kiro-v2`）は `.kiro/` をその場でもう一方に切り替えます。通常の
`aidlc config` の更新は、プロジェクトが持つ方の Kiro harness を維持します。
Kiro CLI (V2) のプロジェクトで `--harness kiro` を指定すると Kiro に切り替わります
（ターミナルでは先に尋ねます。`--yes` を付けると一度そう伝えて切り替えます。ターミナルが
ない場合や `--quiet`、`--json` の場合は、何も変更せず両方のコマンド、つまり `--yes` 付きの
切り替えと `--harness kiro-v2` の更新を表示します。dry run の `--plan-token` は計画どおりに
切り替えを適用します）。そのため、Kiro CLI (V2) のプロジェクトを更新するスクリプトは
`--harness kiro-v2` を渡します。AI-DLC 2.11.3 以前と、2026-11-04 と 2026-11-05 の
2.11.4 プレビューは、2 つの名前を逆に読みます（Kiro CLI (V2) が `--harness kiro`、
Kiro が `--harness kiro-ide` で、`kiro-v2` は未知です）。`--harness kiro-ide` は、
それらのリリースでもこのリリースでも Kiro を指します。それらのうち 2.11.1 以降の
コピーしたプロジェクト自身のツールが、新しいファイル自身の config に更新を引き渡す場合
（[Copy Channel](#copy-channel)）、`--harness kiro` は Kiro CLI (V2) として届くため、
Kiro プロジェクトでは切り替えが同じように、そのツールの名前で尋ねられます。ターミナル
では先に尋ね、`--yes` では一度そう伝えて切り替え、ターミナルがない場合や `--quiet`、
`--json` の場合は何も変更せず、実行したツール向けの両方のコマンド、つまり `--yes` 付きの
切り替えと `--harness kiro-ide` の更新を表示します。dry run の `--plan-token` は計画どおりに
切り替えを適用します。2.11.0 以前のコピーしたツールは更新を引き渡しません。
`--harness kiro` を自分で Kiro CLI (V2) として読み、これらは何も尋ねません。この切り替えは、
インストール済みの行の所有ベースラインから計画される更新です。その行だけが同梱していた
ファイルを削除し、`aidlc/` を保持し、置き換えや削除の対象となるローカル変更済みファイルは
競合として報告し、他の更新と同様に、作業が開いている間も実行されます。
Kiro CLI が 3.0 engine 向けにアップグレードした `.kiro/agents` の agent ファイルは、
アップグレード元が AI-DLC の書いたファイルで、その後 Kiro のコピーを誰も変更していない
場合（`kiroUpgrade` stamp が今も一致する）、ローカル変更ではありません。Kiro への切り替えは
他と一緒にそれを削除し、Kiro の `.json.bak` バックアップは保持して、1 行でそのことを
伝えます。Kiro が stamp を付けなかったコピーは競合のままです。
Kiro への切り替えは、AI-DLC が所有しないすべての `.kiro/hooks/*.json` ファイルを挙げます。
Kiro は v3 engine（`kiro-cli --v3`）と Kiro IDE でそれらを実行します。そのようなファイルが
ある場合、切り替えは、その正確なファイル一式をあなたが承認した場合にだけ適用されます。
ターミナルでプロンプトに回答するか、`--dry-run` で切り替えを実行してファイルを確認し、
その dry run が表示する `--plan-token` で適用します。その確認の後に、AI-DLC が所有しない
hook ファイルが追加、削除、名前変更、変更されると、切り替えは停止します。切り替えが
トランザクションのロックを取る前や、ファイルをコミット中に現れた場合も含まれ、その場合は
切り替えをロールバックします。外された plugin 自身の登録（切り替えは認識し、名前を挙げ
ません）が、その plugin のものと認識されなくなる変更も同様です（削除された場合は Kiro が
実行するものが減るだけなので、切り替えは停止しません）。`.kiro/hooks` がリンクやファイルの
場合（その下の何かを読む前）、または AI-DLC が所有しない hook のエントリがリンクや通常
ファイル以外の場合、切り替えはそれをたどらずに拒否します。切り替えにはそのベースライン
（`.kiro/tools/data/aidlc-manifest.json`）が必要です。ない場合は、まず
`aidlc config --harness <installed>` でインストール済みの行を更新してください。AI-DLC が
同梱するファイルだけをそこに記載するようになる前に記録されたベースラインも同様で、更新で
最新になります。切り替えは壊れたベースラインを変更しません。自分で退避させてから
（表示される手順が完全なパスを示します）、その更新を実行してください。信頼の確認を
クリアする切り替えは、再び記録する `config trust --harness <row>` コマンドを示します。
`--harness` なしで `--from` に渡したリリースは、行を切り替えることはありません。
OpenCode と Copilot はこの方法では切り替えません。ルートブロックが共有されていない古い
インストール済み harness では、`predates shared onboarding` エラーが、先に
`aidlc config --harness <name>` で更新することを提案します。これは古い兄弟向けのヒント
であり、更新すれば共存できるという約束ではありません。更新後も拒否される場合、その兄弟の
ブロックは排他的です。Copilot のブロックは更新後も排他的なままです。
`AGENTS.md` を共有と宣言しなくなった更新ソースも、別のインストール済み harness が共有して
いる間は拒否されます。
`refusing to refresh <harness> from a release whose AGENTS.md is not shared`。
ブロックを共有と宣言するリリースを使ってください。`--force` でもこの guard は回避
できません。
別のリリースの兄弟が所有する共有の `AGENTS.md` ブロックは、後回しの更新ではなく競合
です。エラーは更新順序を示します。選択した harness を兄弟と同じリリースから更新するか、
先に兄弟を選択したリリースから更新してください。
Cursor の手動コピーインストーラーは単一 harness 向けです（専用の `AIDLC CURSOR` マーカーで、
`aidlc config` の所有ベースラインはありません）。複数 harness のプロジェクトでは、代わりに
`aidlc config --harness cursor` で Cursor を追加する必要があります。

`.gitignore` は `shared: "union"` を宣言するため、`aidlc config` は、インストール済みの
すべての harness の同梱エントリをまとめた 1 つのブロックを書きます。追加のエントリは
`# <harness> harness` の下に現れます。harness の追加は、兄弟の同梱ブロックのコピーが利用
できる場合に、変更されていない兄弟所有のブロックを結合します
（`merge (combined with <harness>)`）。そのコピーがない古いインストールは、更新されるまで
所有を保ちます。各 harness は、次の config 呼び出しで同じ結合ブロックのハッシュを記録
します。複数の harness がある場合、単独で bypass を記録または解除する場合を除き、
すべての `aidlc config` 呼び出しに `--harness <name>` が必要です。

`aidlc doctor` は、各 harness ツリーが `tools/data/aidlc-stamp.json` に記録するリリースを
比較します。異なる場合は `Harness trees on
different releases` と警告し、各ツリーのリリースを示し、他を揃えるコマンドを提示します。
pin されたプロジェクトのツリーは、config がすべてのツリーを pin に更新するので、pin に
揃えます。コピーしたプロジェクトでは
`bun <harness-dir>/tools/aidlc.ts config --harness <name> --download` です。pin がない
場合、ネイティブでは、engine のリリースにない各ツリーに `aidlc config --harness <name>` を
実行します。コピーしたプロジェクトでは各ツリーが自分のリリースを実行するため、他は最新の
ツリーのリリースから、その `aidlc-copy-runtime-<version>.tar.gz` を `--from` で渡して更新
します。config の実行が一度も記録していないツリーは、まず自分のリリースで `--download` の
更新を 1 回行います。開いている作業は更新を経て続くため、終わるのを待つ必要はありません。

AI-DLC の `.gitignore` の行は、AI-DLC 自身のエントリだけです。以前のリリースは、そのブロックの
先頭に汎用テンプレート（ログ、`node_modules`、`dist`、エディターのファイル）も入れていました。
アップグレード後の最初の更新は、それらの行を AI-DLC の上にあるあなたの部分に保持し、一度
そのことを伝えるので、無視されていたものが git に見えるようになることはありません。config が
一度も実行されていないコピーは、最初のチャットの開始時か作業の最初の作成時に、コピー自身の
`tools/data/root-blocks/` から同じ AI-DLC ブロックと `AGENTS.md` ブロックを取得します。
config は後で、リリースが同梱したものと完全に一致するブロックを自分のものとして扱います。
`opencode.json` の opencode のエントリも、同じ時点で同じフォルダーから届きます。

過去に同梱した projection に由来する、マークのない既知のファイルや JSON エントリは、記録
された SHA-256 の署名と完全に一致する場合にだけ引き継がれます。それ以外のマークのない内容は、
AI-DLC について何が書いてあってもチームのものです。config はそれを先頭部分として保持し、
新しい管理ブロックを追加します（`.gitattributes` ではブロックを先頭に置き、チームの内容が
続きます）。名前変更や削除は不要です。有効な UTF-8 でないルートファイル（`.gitignore`、
`AGENTS.md` など、AI-DLC がマージするもの）は手を付けず、config が安全にマージする前に
エンコーディングの変換が必要です。UTF-8 でない `.gitattributes` はそのまま残し、config は
続行します。

Git リポジトリ内では、config は `--dry-run` 中も含め、ユーザー所有のルールが、コミット
されるべき workflow の record を隠していないかも確認します。`aidlc/` のようなルールが
該当します。config はそれでも完了し、最後に、そのルールのファイル、行、隠される record の
パス（`memory/**`、`codekb/**`、`intents.json`、`aidlc-state.md`、`audit/*.md`）を示す注記を
出します。新しいファイルがチームメイトに届かなくなるためです。git がすでに追跡している
ファイルは引き続きコミットされます。初回セットアップと `--quiet` の出力も同じ指摘を表示
します。ルールはあなたのものなので、config は書き換えも拒否もしません。隠すことが意図で
なければ、ルールを狭めてください。Git が利用できないか、プロジェクトが Git リポジトリで
ない場合、このチェックは省略されます。

`/aidlc --doctor` は、未コミットの record のチェックと並べて、このチェックを繰り返します。
config の成功後に ignore ルールが追加された場合、その
**Workspace record visibility** の助言が同じルールと隠されたパスを示します。この警告は
doctor の終了コードを変えず、隠れた record がないか Git がプロジェクトを確認できない場合は
表示されません。

`--force` は、変更された、ベースラインが所有する管理ブロックや管理下の harness ファイルを
置き換えられます。`opencode.json` のチーム自身のエントリを含め、ユーザー所有の JSON の値を
上書きすることはできません。不正な JSON、不正または重複したマーカー、通常ファイルでない
対象、整合性を証明できない廃止済みの所有内容は、解消できない競合です。

計画されたすべてのパスには、次の操作のいずれかが割り当てられます。

| 操作 | 意味 |
|--------|---------|
| `create` | 存在しないフレームワークのパスを追加 |
| `update` | フレームワーク所有の内容を更新 |
| `merge` | 管理ブロック、JSON の map、JSON の配列を調整して統合 |
| `preserve` | 現在の内容またはプロジェクト所有の内容を保持 |
| `remove` | 以前ベースラインが所有し、upstream で廃止された内容を削除 |
| `conflict` | 所有や整合性を証明できないため拒否 |

config が成功すると、ホストごとの次の手順を表示します。

| Harness | 次の手順 |
|---------|-----------|
| Claude Code | このプロジェクトで Claude Code を開き（このフォルダーですでに開いている場合は、終了して起動し直し）、`/aidlc --doctor` を実行 |
| Kiro CLI | `kiro-cli --v2` を実行し（Kiro CLI 2.21.4 以降。古い場合は [Kiro CLI (V2) prerequisites](harnesses/kiro.md#kiro-cli-v2-prerequisites) を参照）、その後 `/aidlc --doctor` |
| Kiro IDE | このプロジェクトを Kiro IDE で開く。ウィンドウ上部に Restricted Mode のバナーが表示され、このフォルダーの中身を把握している場合は、バナーの Manage を選び、Trust を選ぶ。Command Palette（Ctrl+Shift+P、macOS では Cmd+Shift+P）から `Developer: Reload Window` を実行し、チャットパネルの agent 選択で aidlc agent を選んでから `/aidlc --doctor` を実行（Kiro CLI では、代わりにプロジェクトで `kiro-cli --v3` を起動する。Kiro がこの workspace を信頼するか尋ね、フォルダーの中身を把握している場合は「Trust, continue」を選び、`/aidlc --doctor` を実行） |
| Codex CLI | `codex` を実行し（hook について尋ねられたら Trust all and continue を選ぶ）、その後 `$aidlc --doctor` |
| OpenCode | `opencode` を実行し、その後 `/aidlc --doctor` |

Kiro の行（Kiro IDE と v3 の Kiro CLI）では、Kiro CLI 2.24.1 以降が PATH にあり、config を
Kiro IDE の外（そのターミナルではない場所）で実行している場合、次の手順は先に Kiro CLI を
示します。このプロジェクトで `kiro-cli --v3` を起動し、`/aidlc --doctor` を実行します。
Kiro IDE の手順はその後に続きます。

## 更新とバージョンの選択

| コマンド | 公開オプションと動作 |
|---------|-----------------------------|
| `aidlc update` | マシンのチャネルの最新リリースを、全 harness の完全な runtime とともにインストールし、アトミックに有効化する。`--version <version>`、`--channel <stable\|preview>`、`--from <release-dir>`、`--release-base-url <url>`、`--release-api-url <url>`、`--ca-bundle <path>`、`--offline`、`--dry-run` を受け付ける。 |
| `aidlc update --check` | インストールせずに、チャネルの更新メタデータを取得し直す。チャネルに実行中より新しいリリースがあれば 5、最新なら 0（実行中のリリースがチャネルの最新より新しい場合も最新扱い）、利用不可またはオフラインなら 3、チェックが無効なら 1 を返す。 |
| `aidlc use <version>` | 指定した安定版またはプレビュー版が保持されていなければインストールし、保持済みバージョンのファイルが欠けているか変更されていれば元に戻してから、プロジェクトファイルを変えずにマシンの有効バージョンにする。 |
| `aidlc version` | マシンの有効リリースを `aidlc X.Y.Z (runtime X.Y.Z)` として表示する。pin されたプロジェクトでもそのリリースで実行され、そこでターミナルから実行すると、stderr に pin も示す（`aidlc: this project is pinned to aidlc 2.10.0, which runs its workflow (machine active: 2.9.0)`）。リダイレクトやキャプチャした場合は、その行だけを出力する。`--json` は `pinnedVersion` を追加する。update が有効化するリリースをこの行で確認するため、stdout の行はどのフォルダーでも同じ。 |
| `aidlc config --channel [stable\|preview]` | マシンのリリースチャネルを設定する。値がなければ表示する。もう一方のチャネルのリリースから設定すると、次の `aidlc update` が何をするかを伝える。そのチャネルにより新しいリリースがあれば `aidlc update moves to <version> now`、なければそれを待つことと、今すぐ移る方法。 |
| `aidlc config --pin <version>` | 必要に応じて指定バージョンをインストールして検証し、`.aidlc-version` をアトミックに書き込み、マシンローカルの解決先を記録し、マシンの有効ポインターを変えずにプロジェクトの pin を登録する。 |
| `aidlc config --unpin` | `.aidlc-version`、そのマシンローカルの解決先、レジストリのエントリを削除する。 |
| `aidlc config --statusline <on\|off>` | ステータスラインに AI-DLC の進捗を表示するか取り除き、1 行でそのことを伝える。Claude Code ではあなた自身の `.claude/settings.local.json`、Codex では共有の `.codex/config.toml`（プロジェクトの全員向け）。両方がインストールされている場合は `--harness <claude\|codex>` で選ぶ。 |
| `aidlc config ... --download` | プロジェクトが必要とするリリース（pin されたリリース、なければファイルがすでに持つリリース）がこのマシンにない場合、どの config コマンドにも取得させる。ネイティブでは `--pin` と同様にそのリリースをインストールして登録し、コピーしたプロジェクトでは `aidlc-copy-runtime-X.Y.Z.tar.gz` をダウンロードする。checksum と、`gh` があればリリースの attestation を検証してから、コマンドを完了する。`--release-base-url` と `--ca-bundle` でミラーを選ぶ。ターミナルでは config が代わりに尋ね、スクリプトではフラグが必要。 |

人向けのライフサイクルの出力は、完了した事実を 1 つずつ述べます。update は、旧バージョンから
新バージョンへの確認、検証済みのダウンロード、アトミックな切り替え、保持した以前の
バージョン、削除した保護対象外のリリースを報告し、`Each project catches up
the next time you open it.` で終わります。
何もすることがない場合は `You're on the latest version of aidlc (<version>).` と表示し、
`--dry-run` は `Would update aidlc from <old> to <new>.` を、何も変わらない場合は
`You're on the latest version of aidlc (<version>); nothing to update.` を表示します。
プレビューチャネルでは、update の行は `preview releases` と `latest preview version` と
表示します。通常の `aidlc update` は、実行中より古いリリースをインストールすることは
ありません。安定版に追従しつつ、より新しいプレビューを実行しているマシンでは、何も変更せず
`You're on <preview>, newer
than the latest stable <x.y.z>, so there's nothing to update.` と表示し、続けて安定版に
戻る方法（`aidlc update --channel stable`）と、プレビューを受け取り続ける方法
（`aidlc config --channel preview`）を示します。より新しい安定版が出れば、そこに移ります。
1 回の実行だけもう一方のチャネルに移る update（`--channel`、`--version`、`--from`）は、
マシンは自分のチャネルに追従することを、同じ 2 つの方法とともに伝えます。`aidlc use` は
`Now using` と `Already using` を区別し、uninstall はマシンのどの state を削除または保持
したかを正確に述べます。JSON と quiet のメッセージは安定した機械向けの契約を保ちます。
update の JSON には `channel` が含まれ、切り替え時には `channelSwitch` も含まれます。

インストール、update、切り替え、pin するリリースがすでにこのコンピューターにあるものの、
そのファイルの一部が欠けているか変更されている（削除または編集された。Linux と macOS では
権限の変更も含む）場合、インストーラー、`aidlc update`、`aidlc use`、`aidlc config --pin`、
`aidlc system versions install` は、検証済みのリリースからそのリリースのファイルを元に
戻します。これは完了できなければ全体が取り消される 1 ステップで行われ、結果の後に次の
1 行を追加します。
`Some of AI-DLC <version>'s files on this computer were missing or changed, so
they were put back.` 変更されたファイルは置き換えられ、その `runtime` フォルダー内に
追加されたファイルは削除されます。プログラムの隣にある、リリースにないファイルは残ります。
その場合、`aidlc update`、`aidlc use`、インストーラーの適用ステップの JSON 結果には
`repaired: true` が含まれます。ファイルが完全なリリースはそのままで、新しいメッセージは
出ません。

update は、有効ポインターを変更する前に、候補をダウンロードして完全に検証します。失敗した
update は、以前の一貫したインストールを自動的に復元します。成功した update は、以前の
有効バージョンと登録されたすべてのプロジェクトの pin を保持し、それより古い保護対象外の
バージョンを自動的に削除します。rollback や保持バージョンを管理する別のコマンドは
ありません。戻す場合は
[Go Back to an Earlier Version](#go-back-to-an-earlier-version) を参照してください。

update の後に config を実行する必要はありません。各プロジェクトは、次に開かれたときに
追いつきます。ネイティブインストールの hook はマシンのリリースを実行するため、以前の
リリースが harness ファイルを書いたプロジェクトの最初のチャットの開始時に、
`aidlc config` と同じ更新を実行します。ターミナルなしで、記録済みの回答はすべて保持します
（何も尋ねず、harness を切り替えず、あなたの代わりに Kiro の質問に回答することも
ありません）。更新が git で追跡されるファイルを変更した場合、最初の応答で一度だけ、
フォルダーごとの件数を示して尋ねます。たとえば「AI-DLC updated its own
files in this project to 2.12.1: 120 files under .claude changed. Want me to
commit them on main, as one commit of their own? Nothing is pushed.」のようになり、その後に
リポジトリのスタイルで下書きしたコミットメッセージが示されます（あなた自身の言葉で
置き換えられます）。「はい」は、AI-DLC が書いたとおりの内容のままで、最後のコミット以降に
あなたの変更が入っていない AI-DLC 自身のファイルと、質問で挙げた場合は、ルートで git が
追跡している `repos.json` の `aidlc/` への移動だけを、あなた自身の git（hook と署名）を
通じて、あなたのブランチにコミットします。AI-DLC の変更だけを含むと確信できずに除外する
ファイルは、質問で名前を挙げます。それらはあなたが確認してコミットするものです。更新が
マージした設定ファイルに、コミットしていないあなた自身の変更があった場合もその 1 つで、
残りは引き続き提案されます。「いいえ」の場合、そのリリースについて再び尋ねることは
ありません。無人実行の場合、ブランチ上にない場合、あなたの rebase、merge、cherry-pick、
revert が進行中の場合は、代わりに末尾が「AI-DLC did not commit them.」の同じ行を
表示します。ブランチ上にないか操作が進行中の場合は「Say when you want me to commit
them.」を追加します。ブランチ上に移り操作が終わった後に「はい」と答えると、更新がマージした
設定ファイルをすべて除いて、そのコミットを行います。opencode はこのコンテキストなしで
チャットを開始するため、そこではコミットが実行できる状態になると、そのチャットの AI-DLC の
次のステップで質問が出て、更新がマージした設定ファイルのうち git が変更ありと示すものは
すべて除外します。上記の行も次のステップで出ます。git で追跡されるものが何も変わって
いない場合（Unit のビルド中は、ルートで git が追跡する `repos.json` の移動だけは単独で
引き続き提案されます）や、プロジェクトが git 管理下でない場合は、何も言いません。pin された
プロジェクトは pin したリリースを実行し、そのまま残ります。完了できない更新はチャットでは
何も言わず、次のチャットの開始時に再試行します。`aidlc doctor` はプロジェクトがまだ以前の
リリースであることを示し、`aidlc config` が完了させます。コピーしたプロジェクト（コピー
チャネル）は、新しいリリースのファイルから config を実行したときに更新されます。

## 以前のバージョンに戻す<a id="go-back-to-an-earlier-version"></a>

このマシンを以前のリリースに戻すには、`aidlc use <version>` を実行します。たとえば
`aidlc use 2.10.0` です。マシンにそのリリースがなければダウンロードし、`Now using aidlc
2.10.0 (was 2.11.0; retained locally, no
project changes).` と表示します。pin のないすべてのプロジェクトは 2.10.0 で実行されます。
プロジェクトのファイルも戻すには、以下のように pin してください。
`aidlc use 2.11.0` で再び前に進めます。

1 つのプロジェクトを、そのプロジェクトの全員向けに戻すには、pin してから更新します。

```bash
aidlc config --pin 2.10.0 --yes
aidlc config --yes
git add .aidlc-version
```

pin はプロジェクトを 2.10.0 に切り替えます。更新はファイルをそのリリースに揃え、2.10.0 が
同梱しないファイルを一覧表示します。`aidlc config --unpin` で、プロジェクトは再びマシンに
追従します（[Project Pins and CI](#project-pins-and-ci)）。

2.12 より前のリリースは、リポジトリ一覧をプロジェクトルートの `repos.json` からしか読み
ません。一覧が `aidlc/repos.json` にある場合、そのようなリリースへの `aidlc use` と
`aidlc config --pin` は、一覧を使い続ける方法とともに 1 行で伝えます。
`git mv aidlc/repos.json repos.json`（git が追跡していない一覧は `mv`）です。

より新しい AI-DLC でセットアップされた作業があるため、その作業を続行できないリリースに
プロジェクトを pin した場合でも、pin は実行されます。`aidlc config --pin` はそのことと、
pin を外す方法（`aidlc config --unpin`）を伝えます。

2.8.0 より前のリリースにはネイティブリリースがないため、`aidlc use` と
`aidlc config --pin` では選択できません。`No published native
release is available yet` で停止します。コピーしたプロジェクトは、
[Refresh Safety](#refresh-safety) に示すように、以前のリリースの
`aidlc-copy-runtime-X.Y.Z.tar.gz`（2.9.0 以降で公開）を使って戻します。

## リリースチャネル

`main` は共有の開発ブランチです。**stable** チャネルは、選んだコミットを `vX.Y.Z` タグの
GitHub release として公開します。**preview** チャネルは、次の安定版リリースの前に
`main` の変更を試せるように、「latest」とはマークされない GitHub の prerelease として
公開します。ソースのバージョンと changelog の項目は、リリースの準備時に更新されます。

定期実行と手動実行は、直列化された 1 つの公開キューを共有します。最新の公開プレビュー以降
ソースが変わっていない場合や、より新しいプレビューがすでにそれを含む場合（古い実行の
再試行やキュー待ち）は、公開を省略します。チェックと nightly テストは引き続き実行され、
プレビューは公開されません。同じ UTC の日付に `main` が複数回進んだ場合、変更された
ソースごとに、次のビルドカウンターを持つ新しいプレビューを公開できます。

nightly テストが失敗しても、プレビューは公開されます。その場合、リリースノートは警告で
始まり、Full Suite の失敗レポート（失敗したジョブと失敗したテスト）で終わるので、
プレビューに依存する前に確認してください。

プレビュー id は `<x.y.(z+1)>-preview.<YYYYMMDD>.<N>` です。ソースツリーの現在の安定版の
次のパッチ番号、計画時に決めた UTC のビルド日、再試行カウンター（最初は `1`）で構成
されます。workflow はソースのバージョンを編集せずにプレビューのバージョンを算出します。
失敗した試行が残した draft とタグは id を予約します。同じ日の再試行や別の変更ソースは、
使用済みの id を越えて `N` を進めます。

安定版の id は正確に `x.y.z` のままで、バージョンが現れる場所（インストーラーのフラグ、
`use`、pin、`.aidlc-version`、保持バージョンのディレクトリー）では他の形式は一切受け付け
られません。id は `x.y.z` の数値順に並びます。ベースが同じ場合、安定版はそこから作られた
すべてのプレビューより上位になり、プレビューはビルド日、次にカウンターの順に並びます。
プレビューの artifact の中では、`aidlc version`、`version.json`、doctor の bundle はすべて
プレビュー id を報告します。ソースツリーが変更されることはありません。

```bash
aidlc config --channel preview   # follow the preview stream
aidlc update                     # newest published preview
aidlc update --check             # 5 when a newer preview exists
aidlc config --channel stable    # back to the stable stream
aidlc update --channel stable    # newest stable now
```

チャネルはマシンローカルです。`aidlc config --channel` は、インストールルートの下の
update キャッシュと `pins.json` の横に `channel` マーカーを書きます（マーカーがなければ
`stable`）。`aidlc uninstall` は他のマシン設定とともにこれを保持し、`--purge` は削除
します。`aidlc update --channel <c>` は 1 回の実行だけマーカーを上書きします。`--version`
と `--from` は、チャネルに関係なく特定のリリースを選びます。安定版の探索は変わりません
（`latest/download` のリダイレクト）。プレビューの探索は、リリースのベース URL の背後に
あるリポジトリのリリースを GitHub API で一覧取得し、プレビューのバージョン id で最新の
公開済み prerelease を選び、バージョン指定の経路でインストールします。draft と、公開済み
リリースのないタグは無視されます。`github.com` のベース URL では API エンドポイントが
導出されます。それ以外のホストでは `--release-api-url <url>` か
`AIDLC_RELEASE_API_URL` を設定してください。
API の失敗、レート制限、公開プレビューのないリポジトリは、利用不可（終了コード 3）と
報告されます。クライアントが安定版にフォールバックすることはありません。update キャッシュは
どのチャネル向けに更新したかを記録するため、キャッシュされたプレビューの結果が安定版の
チェックに応答したり、その逆が起きたりすることはありません。

元に戻すには `aidlc config --channel stable` です。その後の通常の `aidlc update` は、
実行中のプレビューより新しい安定版リリースを待ちます。今すぐ戻るには
`aidlc update --channel stable` を実行します。これは、id がプレビューより下位でも最新の
安定版をインストールします。プレビューの保持は、すべてのリリースが持つ保護（有効、
rollback、使用中、pin 済み）に加えた上限付きの枠です。update の後、最新の完全なプレビュー
2 つが残り、それより古く独自の保護がないプレビューはすべて削除されます。安定版の保持は
変わりません。

バージョンの削除でも、記録されたファイル一覧と空ディレクトリーの後始末が使われます。
選ばれたバージョンに、所有外または変更されたパスが含まれる場合、削除は拒否され、確認の
ためにファイルは保持されます。

プロジェクトの pin は、引き続きマシンのチャネルより優先されます。
`aidlc config --pin <id>` と `.aidlc-version` はプレビュー id を受け付け、pin された
プロジェクトは、マシンが何に追従していても、保持されたそのバージョンそのものに処理を
振り分けます。

プレビューは `main` のそのままの状態で、プロジェクトの state schema の変更も含みます。
state schema を上げるプレビューは、安定版ビルドが理解できないプロジェクトの state を
書き込みます。ビルドは、自分が読めるより新しい作業を進めることはありません。ネイティブ
インストールでは、AI-DLC を更新して続行するかを一度だけ尋ね（「This plan was set
up with AI-DLC 2.12 or newer, and this computer has 2.11.5. Want me to update
AI-DLC now and carry on?」）、「はい」なら `aidlc update` とプロジェクトの更新を実行して、
依頼した作業を続けます。コピー、pin、パッケージ管理のインストールは、代わりに独自の
1 ステップを伝えます。そのプロジェクトは、安定版リリースが同じ schema を提供するまで、
安定版に戻せません。プレビューチャネルは、作り直せるプロジェクトで使うか、プロジェクトを
pin してください。

## プロジェクトの pin と CI<a id="project-pins-and-ci"></a>

```bash
aidlc config --pin 2.10.0
git add .aidlc-version
```

`aidlc config --pin <version>` は、必要に応じてバージョンをインストールして検証し、
`.aidlc-version` を書き込み、gitignore された runtime ディレクトリー
`aidlc/.aidlc-sessions/` にバイナリの絶対パスの解決先を記録し、マシンローカルの
`pins.json` に実際のプロジェクトパスを登録します。
レジストリの読み取りは、ファイルシステムのエイリアス（macOS の `/var` と `/private/var`
を含む）を正規化し、JSON 出力は正規化したプロジェクトパスを報告します。同じバージョンを
持つ等価なキーは 1 つにまとめられます。等価なキー同士が矛盾する場合は、
`config --pin` か `config --unpin` がそのプロジェクトのすべてのエイリアスを整合させるまで、
安全側で失敗します。

コミットするのは `.aidlc-version` だけです。安定した `aidlc` ランチャーは、整合性を確認した
有効バイナリを起動し、その dispatcher は pin されたバイナリと runtime 全体を検証して
から選択します。各セッションの開始時には完全に検証し、そのチャットの以降の呼び出しでは
ハッシュ計算以外のすべてのチェックを行うため、セッション中に生じた破損は次のセッションで
検出されます。`aidlc update`、`aidlc use`、`aidlc config --pin`、`aidlc doctor` は常に
完全に検証します。解決先が欠けている、不正、改ざんされている、利用できない場合は、
`aidlc config --pin <version>` という対処法とともに安全側で失敗し、`aidlc doctor` も同じ
状態を報告します。プロジェクトがこのコンピューターですでに実行している AI-DLC の
バージョンに pin されている場合は、事前のセットアップは不要で、プロジェクトはそのまま
動きます。マシンのライフサイクルコマンドは有効バイナリを使います。`doctor`、`config`、
`use` が、壊れた pin に阻まれることはありません。チームメイトが、このマシンにない
リリースへの pin をコミットした場合、プロジェクトでの config コマンドはそのリリースを
示し、`--download`（またはターミナルでの「はい」）は `config --pin` と同様にインストール
して登録してから、コマンドを完了します。インストール済みの pin されたリリースは尋ねずに
使われ、それより古いファイルは先に更新されます。

pin は、プロジェクトに使う engine を直ちに切り替えますが、プロジェクト自身のファイルは、
次の `aidlc config` まで最後に更新されたバージョンのままです。`config --pin` と
`config --unpin` は、作業が開いている間も、依頼どおりに実行されます。プロジェクトの
ファイルが、今追従するバージョンと異なる場合（またはバージョンが記録されるようになる前の
リリースの場合）、応答は「Run `aidlc config` to finish updating this project.」で
終わります。

新しい clone や CI の runner は、config の前にコミットされたバージョンをインストール
します。

```bash
version=$(cat .aidlc-version)
tag="v$version"
tmp="$(mktemp -d)"
gh release download "$tag" --repo github.com/awslabs/aidlc-workflows --dir "$tmp" \
  --pattern install.sh --pattern aidlc-release.intoto.jsonl
gh attestation verify "$tmp/install.sh" \
  --bundle "$tmp/aidlc-release.intoto.jsonl" \
  --repo awslabs/aidlc-workflows \
  --signer-workflow awslabs/aidlc-workflows/.github/workflows/release.yml \
  --hostname github.com \
  --source-ref "refs/tags/$tag"
sh "$tmp/install.sh" --version "$version" --quiet --yes
rm -rf "$tmp"
aidlc config --pin "$version" --project-dir "$PWD" --quiet
aidlc config --project-dir "$PWD" --harness claude --mcp none --quiet
aidlc doctor --project-dir "$PWD" --quiet
```

root が唯一のユーザーで、root として動く CI のコンテナージョブや agent のサンドボックスは、
インストーラーの行に `--allow-root` を追加します。pin するバージョンは `--allow-root` を
同梱するリリースでなければなりません。この手順はそのタグ自身の `install.sh` を実行し、
古いものはこのフラグを未知の引数として拒否します。

```bash
sh "$tmp/install.sh" --version "$version" --quiet --yes --allow-root
```

## Harness の選択

harness の選択は `aidlc config --harness <name>` が担います。マシンレベルの harness 管理は
公開コマンドではありません。

## オフラインパッケージ

リリースアセット一式がオフラインパッケージです。バイナリ、runtime、インストーラー、
`version.json`、`checksums.txt` に加えて `aidlc-release.intoto.jsonl` が含まれます。接続された
マシンで完全なリリースを 1 つダウンロードし、そのディレクトリーを変更せずに転送します。
bundle が欠けているか `checksums.txt` を認証できない場合、ローカルインストールは安全側で
失敗します。

```bash
gh release download v2.5.45 --repo github.com/awslabs/aidlc-workflows --dir ./aidlc-offline
```

接続されていないマシンでインストールします。

```bash
bash ./aidlc-offline/install.sh \
  --from ./aidlc-offline --offline
```

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
& .\aidlc-offline\install.ps1 `
  -From .\aidlc-offline -Offline
```

ネイティブコマンドでは、`--offline`、`AIDLC_OFFLINE=1`、グローバルの `offline=true` が
リリース用のソケットを防ぎます。その状態で `--from` なしのネットワーク操作は、変更を
行う前に失敗します。config、doctor、version、uninstall はいずれにせよローカルで動作
します。

## ミラー、プロキシ、CA、更新の設定

リリースの設定は、明示的なオプション、環境変数、マシン設定、デフォルトの順に解決
されます。

| 設定 | 環境変数 | マシン設定 |
|---------|-------------|----------------|
| オフライン | `AIDLC_OFFLINE=1`（`0` はネットワークを明示的に有効化） | `aidlc system config global set offline on` |
| ミラー | `AIDLC_RELEASE_BASE_URL` | `aidlc system config global set release-base-url <url>` |
| プレビューの releases API | `AIDLC_RELEASE_API_URL`（または `aidlc update --release-api-url <url>`） | `github.com` ではミラーから導出。マシン設定のキーではない |
| CA bundle | `AIDLC_CA_BUNDLE` | `aidlc system config global set ca-bundle <absolute-path>` |

4 つのマシンキーは次のように管理します。

```bash
aidlc system config global list
aidlc system config global get update-check
aidlc system config global set update-check off
aidlc system config global set offline on
aidlc system config global set release-base-url https://mirror.example/releases
aidlc system config global set ca-bundle /absolute/path/corporate-ca.pem
aidlc system config global clear ca-bundle
```

キーは `update-check`、`offline`、`release-base-url`、`ca-bundle` です。真偽値は
`true|false`、`on|off`、`1|0`、`yes|no` を受け付けます。
`aidlc config <get|set|clear|list> ... --global` も同等です。

ミラーのベース URL は、ローカルテスト用のループバック HTTP を除き HTTPS でなければならず、
資格情報、クエリ、フラグメントを含められません。ネイティブのライフサイクルクライアントは
最大 5 回までリダイレクトをたどります。リダイレクト先の URL はクエリを含められますが、
資格情報やフラグメントは含められません。エラーメッセージでは URL の資格情報、クエリ、
フラグメントが伏せられます。

ネイティブのリリースクライアントは `HTTPS_PROXY` / `https_proxy` と
`NO_PROXY` / `no_proxy` に従います。プロキシの URL は HTTP か HTTPS でなければなりません。
`HTTP_PROXY` は読みません。ブートストラップスクリプトは、プロキシの動作を `curl`、
`wget`、`Invoke-WebRequest` に委ねます。Windows でカスタム CA bundle を使うには
`curl.exe` が必要です。

素の help や管理系の一覧表示は、ネットワークを更新しません。有効なキャッシュ済みの更新
通知を表示することはあります。人が対話で実行する `aidlc doctor` と、ターミナルの有無に
かかわらない `aidlc doctor --export` は、古いか存在しないメタデータを 750 ms 以内で更新
することがあります。それ以外の TTY でない実行、`--json`、`--quiet` の doctor は、
`--check-updates` を明示しない限りキャッシュのみを使います。24 時間より古いチェックから
読んだ doctor の update の行は、そのバージョンを最新と把握しているものとして示し、
どれくらい前に確認したかを伝えます。一度もチェックしたことのないマシンで、その時間枠内の
更新が失敗した場合、行は未チェックとして合格のまま `aidlc update --check` を示します。
失敗したチェックを報告するのは、明示的な `--check-updates` だけです。
`doctor --check-updates` と `update --check` は、5 分のメタデータの上限時間を使います。
プレビューの探索とメタデータのダウンロードは同じ期限を共有し、プレビューリリースの
検索でタイムアウトが再スタートすることはありません。
更新チェックは最大 84 文字のバージョン識別子を受け付け、各数値要素は安全な整数（最大
9,007,199,254,740,991）でなければなりません。リリースのメタデータや既存のキャッシュの
不正な識別子は、通知を表示する前に拒否されます。キャッシュは 24 時間で期限切れに
なります。失敗した更新や、同じチャネルのインストール済みバイナリより古いメタデータは、
有効なキャッシュを置き換えません。成功した更新は、以前キャッシュした未来のバージョンを
訂正できます。キャッシュは参考情報であり、信頼できる最小バージョンを定めるものでは
ありません。
`update-check=off` は明示的な更新も無効にしますが、明示的な `aidlc update` は妨げません。
更新チェック（doctor の更新と `aidlc update --check`）は、`version.json` と
`checksums.txt` をダウンロードして manifest の checksum を検証しますが、
`aidlc-release.intoto.jsonl` はダウンロードも検証もしません。これは提供された checksum に
対する整合性の確認であり、リリースの出所を認証するものではありません。
すべてのインストール経路（`aidlc update`、`aidlc use`、`aidlc config --pin`、`--from`）は、
有効化の前に provenance bundle を要求し、checksum を検証します。対応する GitHub CLI が
利用できる場合、インストールは署名付き provenance も検証し、検証に失敗すれば拒否します。

## Plugins

AI-DLC 自身の plugin（test-pro とそれ以降のもの）は、1 つの `aidlc-plugins` カタログを
共有します。ネイティブインストールは、リリースをまたいで 1 つのパスにこれを保持します。
Linux と macOS では `${XDG_DATA_HOME:-$HOME/.local/share}/aidlc/plugins/`、Windows では
`%LOCALAPPDATA%\aidlc\plugins\` です。インストーラーはインストール後に完全なパスを表示し、
`aidlc doctor --verbose` は Machine の下にそれを示します。ツールに一度追加してください。

```bash
/plugin marketplace add <path>          # Claude Code
codex plugin marketplace add <path>     # Codex CLI
```

インストール、`aidlc update`、`aidlc use <version>`、`aidlc system rollback` は、有効化する
リリースからカタログを更新します。全体を書き出してから入れ替えるため、ツールが中途半端な
状態を読むことはありません。update の後、ツール自身の marketplace の更新（Claude Code では
`/plugin marketplace update aidlc-plugins`）が、同じパスから新しい plugin バージョンを
読みます。フォルダーを置き換えられない場合でも、コマンドは成功し、フォルダーは以前の
カタログを保持し、理由と対処を 1 行で伝えます。Windows でプログラムがその中のファイルを
掴んでいる可能性がある場合は、Claude Code と Codex を閉じて `aidlc use <version>` を実行
します。ディスクの空き不足などそれ以外の原因の場合は、それを解消して実行します。自分で
フォルダーに置いたファイルが置き換えられることはなく、代わりにその行が名前を示します。
以前のリリースの `aidlc update` でこのリリースに更新したマシンは、次の
`aidlc use <version>` か update でこのフォルダーを取得します。ソースチェックアウトの
`dist/plugins/` とコピー runtime の `plugins/` は、コピーチャネル向けの同じカタログです。

`aidlc doctor` は、plugin のインストール状態と合成状態を比較して報告します。plugin の変更は
プロジェクトの設定であり、`aidlc config` を通じて反映されます。plugin 専用の公開コマンドは
ありません。

## 出力、自動化、終了コード

公開コマンドは、route レジストリで宣言されている場合、人向け、`--quiet`、`--json` の出力に
対応します。`--json` は、`ok`、`code`、`status`、`message` と、利用可能な場合はコマンド固有の
`data` を持つ、schema バージョン付きの結果を出力します。`--quiet` は成功の行か対処の行を
1 行出力します。ダウンロードの進捗は人向けモードでのみ表示されます。

ネイティブの診断コマンドの形式は
`aidlc doctor [--project-dir <path>] [--verbose] [--json|--quiet]
[--check-updates] [--release-base-url <url>] [--ca-bundle <path>]
[--offline]` です。`--export` は秘匿処理した診断 bundle を書き出し、`--output <directory>` で
デフォルトのプロジェクト内の場所を上書きします。export の出力は、選択したライブレポートの
モードに追加されるものです。人向けの出力は、Machine、Project、Framework の整合性チェックに
グループ分けされます。どのセクションも警告と失敗の行は表示したまま、正常な行はデフォルトで
折りたたみます。`--verbose` はすべてのチェックを展開します。警告は参考情報で終了コード 0、
失敗したチェックがあれば終了コード 1 です。

`--no-color` と `NO_COLOR` は ANSI 出力を無効にします。`--project-dir <path>` は、シェルの
ディレクトリーを変えずにプロジェクトのコンテキストを選びます。`uninstall` などの破壊的な
操作は、TTY では何も尋ねません。削除するものと保持するものを表示してから実行します。TTY が
ない場合は `--yes` が必要です。`--yes` が、所有、整合性、実行中の workflow、リリース認証の
拒否を回避することはありません。ただし Windows には例外が 1 つあります。手作りの Git Bash
転送スクリプトのように、bin ディレクトリーにある AI-DLC が書いたのではない `aidlc` です。
`aidlc use`、`aidlc update`、インストーラーは、ターミナルでそれを置き換えるかを一度だけ
尋ねます。`--yes` は「はい」と回答し、ファイルは隣に `aidlc.bak-<time>` として保持されます。

| コード | 意味 |
|------|---------|
| 0 | 成功 |
| 1 | 操作の失敗 |
| 2 | 使い方の誤り、または不正なマシン設定 |
| 3 | 必要なネットワーク結果、または保持された runtime が利用できない |
| 4 | 整合性または所有を理由とする拒否 |
| 5 | チェックは完了し、対応が必要（利用可能な更新があるなど） |

## ヘルプと補完

`aidlc --help` は、ちょうど 6 つの公開コマンドを表示します。各公開コマンドには、副作用の
ないコマンドヘルプもあります。`config`、`doctor`、`version`、`update`、`use`、
`uninstall` の `aidlc <command> --help`（または `-h`）です。コマンドヘルプは、そのコマンドが
受け付けるすべてのオプションを 1 行の意味とともに挙げ、ダウンロードとミラーのオプション、
出力の形だけを変えるオプションが、他と分けて読めるようにグループ化します。`use` は受け取る
バージョンについても説明します。ヘルプだけでコマンドを正しく実行できることを意図して
います。config レベルのヘルプは 6 つのポリシーセクションすべてを挙げます。
`aidlc config <section> --help` はセクション固有のヘルプのままです。`aidlc help --all` は
隠された `engine` と `system` の名前空間を表示し、完全な一覧は
`aidlc engine --help` / `aidlc system --help` を案内します。
インストーラーは、公開 route レジストリから生成した Bash、Zsh、Fish、PowerShell の
ファイルを、ユーザーごとの AI-DLC データルートの `completions/` ディレクトリーに配置します。
補完を生成する公開の verb はありません。

## トランザクションと復旧<a id="transactions-and-recovery"></a>

プロジェクトとマシンの変更は、宛先のファイルシステム上でステージし、候補を検証して、
rename を境界としてコミットします。一貫したファイルの同一性と追記の動作、アトミックな
ファイル置き換えとディレクトリー rename、排他的な作成、意味のある通常ファイルの
`fsync` は、引き続きファイルシステムの責任です。AI-DLC は rename の代わりに
コピーと削除で代替することはしません。計画時の状態と比べて同時変更を検出した場合は、
新しい内容を上書きせず中止します。放置された所有者専用のステージング領域は、ロックと
所有の確認後にだけ掃除されます。ディレクトリーの `fsync` が未対応でも許容するため、
コマンドが成功しただけでは、クラッシュ後のメタデータの永続性は保証できません。

トランザクションのロックは、所有者の stamp を持つディレクトリー 1 つ、プロジェクト内の
`.aidlc-transaction.lock` を使います。どのストレージでも排他的な作成で作ります。これは
古いリリースが残した生きたファイルロックも締め出します。ローカルの一時ディレクトリーにある、
所有者の stamp を持つ専用のゲートは、それを共有するコマンド間のトランザクションと所有の
変更を直列化します。一時ディレクトリーが異なるコマンド、1 つのフォルダーを使う WSL と
Windows、共有フォルダーを使う 2 台のコンピューターは、プロジェクトのロック自体によって
分離されます。別のコンピューターが stamp を付けたロックは、このコンピューターから解除される
ことはなく、コマンドは、そこで何も実行されていないことを確認したうえで削除する
フォルダーを示します。AI-DLC はハードリンクを作りません。文書のコピーや生成ファイルは、
排他的な作成と rename で名前の位置に置かれ、別のコマンドが先にそこに置いたファイルを
置き換えることはありません。これは、フォルダーの見え方を共有しない独立したマウント間の
分散ロックではありません。同じ bucket にアクセスしている場合も同様です。

初回実行時の調査が機能確認であり、トランザクションはそれを繰り返しません。調査は検証や
実際のロック取得の代わりにはならず、呼び出しが成功してもアトミックな rename やクラッシュ
耐性は証明できません。ストレージがコミット時の rename に対応しないトランザクションは、
同じストレージの行と対処法を示して停止します。
互換性は、ドライバーとその実際の動作に依存します。

| ストレージ | 互換性の境界 |
| --- | --- |
| ローカルの ext4 または XFS（EC2 の EBS ボリュームを含む） | 必要なファイルシステム操作に適したプロジェクトストレージ。 |
| exFAT、ネットワーク共有、WSL の `/mnt/c` など、ハードリンクのないストレージ | 残りの要件を満たせば、config とトランザクションはローカルストレージと同様に動作する。AI-DLC はハードリンクを作らない。 |
| Mountpoint for Amazon S3 | 完全な workflow は引き続き非互換。ディレクトリー rename と一般的な可変ファイルの更新が利用できない。S3 Express の単一ファイル rename でもこの制限はなくならない。[Mountpoint filesystem semantics](https://github.com/awslabs/mountpoint-s3/blob/5e400f788f8cbca028f3314d84ef2df2c7fcf536/doc/SEMANTICS.md) を参照。 |
| s3fs-fuse | rename はコピーしてから削除する方式で、アトミックではない。調査を通過しても、一般的なクラッシュセーフな AI-DLC トランザクションの対応は確立されない。[s3fs limitations](https://github.com/s3fs-fuse/s3fs-fuse/blob/fc5778fe83b533a9beed9383f3ce99de76207ef9/README.md#L153-L163) を参照。 |

upstream の仕様や擬似的な障害は、特定の S3 マウントの実地検証ではありません。マウントが
これらの要件を満たせない場合は、互換性のあるローカル/EBS のプロジェクトストレージを
使ってください。[filesystem troubleshooting](15-troubleshooting.md#config-fails-with-a-storage-error)
を参照してください。
外部や不完全なロックの所有者がある場合は、手動で復旧する前に
[Transaction lock ownership](15-troubleshooting.md#transaction-lock-ownership) に従って
ください。

中断したコミットの rollback を安全に完了できない場合、証拠はマシンのインストールルートか
プロジェクトルートの下の、名前付きの `.aidlc-recovery-*` 隔離ディレクトリーに保持されます。
`aidlc doctor` がそれを報告します。必要なファイルを回収し、AI-DLC の変更操作が実行されて
いないことを確認してから、表示されたディレクトリーだけを手動で削除してください。自動の
ステージング掃除が隔離ディレクトリーを削除することはありません。

Windows の uninstall は、実行中の実行ファイルは自分のコマンド shim を削除できないため、
復旧可能な継続処理を使います。後のコマンドは、まだ実行中でない限り、他の処理の前に
有効な保留中の継続処理を再開します。結果を記録せずに停止した worker は、最大 3 回まで
再開されます。

後始末に失敗すると、失敗したステップと理由を記録し、`aidlc doctor` が両方を報告します。
失敗した後始末が他のコマンドから再起動されることはなく、それらは動き続けますが、
uninstall が完了するまでマシンの変更はブロックされます。報告された問題を解決して、
`aidlc uninstall` を再び実行してください（元の実行で使った場合は `--purge` も付けます）。

- まだ何も削除されていなければ、失敗した計画は破棄され、uninstall はディスク上のファイルから
  改めて計画するので、確認後に編集されたファイルは保持されます。
- 削除が始まっていた場合は、同じ計画を再開します。その後に編集されたファイルは保持
  されます。

`aidlc` コマンド自体（bin の `aidlc.cmd` と `aidlc.exe`、shim、有効バージョンのポインター、
有効な `aidlc.exe`）は、他のすべてのファイルと User PATH エントリの後、最後に削除される
ため、後始末に失敗しても再試行するコマンドは残ります。PATH エントリはすでに削除されて
いる可能性があるので、`aidlc doctor` が表示する完全なパスでそのコマンドを実行してください
（デフォルトは `& "$env:LOCALAPPDATA\aidlc\bin\aidlc.exe" uninstall`、bin の `aidlc.exe` と
`aidlc.cmd` の両方が AI-DLC のインストールしたままでない場合は、記録された `aidlc.cmd`）。
それら最後のファイルの削除中に失敗し、コマンドが実行できなくなった場合は、インストーラーを
再び実行してください。インストーラーは先に保留中の後始末を再試行するため、2 回実行する
必要があるかもしれません。

## コピーチャネル<a id="copy-channel"></a>

サポートされる手動コピーの配布物は、バージョン付きのリリースアセット
`aidlc-copy-runtime-X.Y.Z.tar.gz` です。特定のリリースを 1 つダウンロードして展開し、
harness ツリー、`aidlc/` workspace の骨組み、harness が必要とするプロジェクトルートの
ファイルがまとまったままになるように、`runtime/<harness>/` ルート全体をコピーします。
Kiro では、代わりにガイドの手動コピー手順でインストールしてください。
[Kiro](harnesses/kiro.md#versioned-manual-copy-alternative) は `runtime/kiro-ide/` を、
[Kiro CLI (V2)](harnesses/kiro.md#kiro-cli-v2-versioned-manual-copy-alternative)
は `runtime/kiro/` をコピーします。どちらも、プロジェクト自身の Kiro 設定を保つ方法を
説明しています。コピー runtime は、Copilot の `.vscode/settings.json` のようにチームの
エディターが所有するファイルを含まないため、コピーでそれらが置き換えられることは
ありません。自分で追加する唯一の設定は
[Copilot guide](harnesses/copilot.md#vs-code-request-cap) に示されています。あなたの
`.gitignore` と `AGENTS.md` も含みません。AI-DLC は、すでにある内容の後に自分の行を
追加するか、プロジェクトにない場合は作成します。opencode の `opencode.json` も同じように
含まれません。コピーのセットアップが AI-DLC のエントリをあなたのファイルに追加して他の
すべてを保持するか、ファイルがなければ書き込みます。Claude Code の `.mcp.json` も含まれ
ないため、コピーは `aidlc config` のデフォルトと同じく MCP サーバーなしで始まります。
同梱サーバーをオンにするには、
`bun .claude/tools/aidlc.ts config project --harness claude --mcp defaults --yes` を実行
します。また、チームの memory ファイル（Practices Discovery が承認した practice を記録する
`aidlc/spaces/default/memory/team.md` と、プロジェクトの rule と learnings が入る
`project.md`）と、選択した space（`aidlc/active-space`）も含みません。そのため、
2 つ目の harness をプロジェクトにコピーしても、これらは保持されます。新しいコピーでは、
最初に作業を始めるときに、AI-DLC が同梱のコピーから 2 つの memory ファイルを作成します。
**Bun 1.4.4 以降**を使ってください。CVE-2026-111497 に対する Brotli デコーダーの修正が
含まれています。ネイティブの `aidlc` 実行ファイルは必要ありません。コピーした runtime を
更新しても、それを実行する Bun のインストールは更新されません。
コピーで AI-DLC をインストールした場合、AI-DLC 自身の hook とコマンドは、2 つの追加
オプション `--config=.claude/tools/aidlc-bunfig.toml --no-env-file`（`.claude` の代わりに
使用ツールのフォルダー `.codex`、`.kiro`、`.cursor`、`.aidlc`）を付けて Bun を起動する
ため、プロジェクトの `bunfig.toml` と `.env` はプロジェクトのもののままです。
一方、ネイティブインストールには、修正済みの Bun でビルドされた AI-DLC リリースが必要です。
別途インストールした Bun を更新しても、`aidlc` 実行ファイルに組み込まれた runtime は
置き換わりません。Markdown の解析（summary 確認、Plan Approval のタグ、claim-sources
sensor）は Bun 組み込みの `Bun.markdown` レンダラーを使い、インストールされた Bun の
レンダリングに従います。

```bash
tag=vX.Y.Z
tmp="$(mktemp -d)"
runtime_asset="aidlc-copy-runtime-${tag#v}.tar.gz"
runtime_checksum="${runtime_asset}.sha256"
source_repo="${AIDLC_RELEASE_REPOSITORY:-awslabs/aidlc-workflows}"
release_workflow="${AIDLC_RELEASE_WORKFLOW:-$source_repo/.github/workflows/release.yml}"
gh release download "$tag" --repo "github.com/$source_repo" --dir "$tmp" \
  --pattern "$runtime_asset" \
  --pattern "$runtime_checksum" \
  --pattern aidlc-release.intoto.jsonl
gh attestation verify "$tmp/$runtime_asset" \
  --bundle "$tmp/aidlc-release.intoto.jsonl" \
  --repo "$source_repo" \
  --signer-workflow "$release_workflow" \
  --hostname github.com \
  --source-ref "refs/tags/$tag"
(cd "$tmp" && sha256sum -c "$runtime_checksum")
tar -xzf "$tmp/$runtime_asset" -C "$tmp"
RUNTIME_ROOT="$tmp/runtime"
cp -R "$RUNTIME_ROOT/claude/." your-project/
cd your-project && bun .claude/tools/aidlc.ts config --from "$RUNTIME_ROOT" --harness claude
```

最後の行は、コピー自身のセットアップで、展開した runtime から一度だけ実行します。最初の
チャットの前に、AI-DLC の行を `.gitignore`、`.gitattributes`、`AGENTS.md` に追加し、残りの
セットアップを確認します。実行しない場合、AI-DLC は最初のチャットの開始時、遅くとも作業を
始めるときにそれらを追加します。

コピーしたプロジェクトを新しいリリースに移すには、新しい `tag` で上の行を実行し、`cp -R`
の行は省きます。他の harness では、最後の行はその harness のフォルダーと、プロジェクトを
セットアップしたときの `--harness` 名を指定します。この行（プロジェクト自身のセットアップ
コマンド）は、プロジェクトの AI-DLC ファイルを新しいリリースに揃え、ネイティブの更新と
同じように、プロジェクトが記録したもの（セットアップの回答、plugin の選択、space の memory
ファイル）を保持します。あなたが変更した AI-DLC ファイルは、保持するか置き換えるかを
選べるように名前が挙げられます。プロジェクトに 2 回目のコピーを上書きすると、それらの
回答と選択、および変更した AI-DLC ファイルが、何も言わずに置き換えられます。

これには、セットアップの行を 2.11.0 以降で実行したプロジェクトが必要です。2.11.0 では
この行を 2 回実行してください。1 回目はそのリリース自身のツールが実行し、新しいリリースの
ツールが仕上げます。以前のリリースからコピーしたプロジェクトや、セットアップの行を一度も
実行していないプロジェクト（その場合、行は AI-DLC がコピーしたファイルとの競合で停止
します）は、`cp -R` を含む上のすべての行を実行します。そのコピーはすべての plugin を
再びオンにするので、オフにしていたものは改めてオフにしてください。

その後は、コピーしたプロジェクトが自分でリリースを取得します。config コマンドが
プロジェクトにないファイル（チームメイトの新しい pin、追加する harness、復元する
ファイル）を必要とする場合、ターミナルでは尋ね、スクリプトでは `--download` を受け付け、
その `aidlc-copy-runtime-X.Y.Z.tar.gz` そのものをダウンロードして `.sha256` と、`gh` が
あればリリースの attestation を検証し、コマンドを完了します。ネットワークアクセスが
ない場合、エラーの `To do it by hand` の行が、別の場所で取得して `--from` で渡すファイルを
示します。

更新（`--from` または `--download` 付きの `config`）が、プロジェクト自身のツールより新しい
リリースのファイルを取り込む場合、そのリリース自身の config が、入力どおりのコマンドを
実行し、`Note:` の行がどのリリースのツールで実行したかを示します。同じか古いリリースは、
プロジェクト自身のツールが更新します。いずれの場合もプロジェクト自身のツールが先に
コマンドを読むため、`--harness` の名前は、そのツールのリリースが読む名前になります
（Kiro については
[Root Integrations and Ownership](#root-integrations-and-ownership) を参照）。

アーカイブは、`dist/` の下に新しく再生成した Bun の projection から組み立てられます。
生成された hook とツールは、同梱の TypeScript を Bun で実行します。一方、ネイティブの
インストーラーとライフサイクルコマンドは、`dist-release/` から組み立てた
`aidlc-runtime-X.Y.Z.tar.gz` を使います。通常、ユーザーがそのアーカイブを直接ダウンロード
することはありません。

コピー用アーカイブは、既存の 2.8.x ネイティブクライアントがリリースのメタデータを引き続き
解析して自己更新できるように、`version.json` と `checksums.txt` の対象外です。バージョン付きの
`.sha256` の sidecar がバイト列を直接認証し、リリースの provenance は両方のファイルを
対象とします。

コピーインストールでは、プロジェクト内の AI-DLC ファイルはあなたが実行するコードです。
その hook は Bun でそれらを実行し、GitHub Copilot を除くすべての harness では、同梱の
設定が agent からそれらへの呼び出しも事前承認します。事前承認の動作は、各 harness の
ガイドで説明しています。したがって、プロジェクトフォルダーを信頼することは、それらの
ファイルを信頼することを意味します。プロジェクトを変更できる人は誰でも、それらの hook や
事前承認されたコマンドが実行する内容を変更できます。

ネイティブ実行ファイルが許可される環境では、`aidlc config` を優先してください。ネイティブ
runtime をトランザクションとしてインストールし、後の更新のために所有を記録します。

フレームワークの開発者は、代わりにソースを clone し、依存関係をインストールして、
git 管理外のローカル出力を生成することもできます。

```bash
bun install --frozen-lockfile
bun scripts/package.ts
```

これにより、Bun を呼び出す `dist/<harness>/`、ネイティブの `dist-release/<harness>/`、plugin
の projection がローカルに作られます。どちらの生成ルートもコミットしません。
`bun .../tools/*.ts` の直接呼び出しは、ソースの開発とデバッグの手段のままであり、
2 つ目のネイティブのライフサイクルインターフェースではありません。

## プロジェクトから AI-DLC を削除する<a id="remove-ai-dlc-from-a-project"></a>

1 つのプロジェクトから AI-DLC を削除するコマンドはありません。`aidlc uninstall` は、この
マシンのすべてのプロジェクト向けのマシンインストールを削除し、プロジェクトのファイルは
そのままにします。以下の手順は、プロジェクトを AI-DLC を追加する前の状態に戻します。
AI-DLC とフォルダーやファイルを共有している、あなた自身の harness ファイルと設定（以前から
あった `.kiro/`、`.claude/settings.json` の独自エントリ、`AGENTS.md` のあなたの部分）は
保持します。先にプロジェクトの harness を閉じてください。

### 1. record を保存する

プロジェクトが pin されている（`.aidlc-version` ファイルがある）場合は、AI-DLC がまだ
インストールされているうちに、先に pin を外してください。`aidlc config --unpin`、コピーした
プロジェクトでは `bun <harness folder>/tools/aidlc.ts config --unpin` です。これはマシンの
pin の記録も消去します。ファイルを削除するだけでは消去されません。

Claude Code では、AI-DLC がまだインストールされているうちに、AI-DLC のステータスラインも
オフにしてください。`aidlc config --statusline off`、コピーしたプロジェクトでは
`bun .claude/tools/aidlc.ts config --statusline off` です。AI-DLC のステータスラインが
あなた自身のものを置き換えていた場合、元に戻す手段はこの手順だけです。AI-DLC はそれを、
後で削除する `aidlc.settings.local.json` に保持しています。

`aidlc/` にはあなたの作業が入っています。各 intent の state、artifact、audit trail と、
space の memory と knowledge です。削除する前にアーカイブしてください。POSIX シェルでは
次のとおりです。

```bash
tar -czf aidlc-records.tar.gz aidlc && rm -rf aidlc
```

PowerShell では次のとおりです（Windows 10 以降には `tar` が含まれます）。

```powershell
tar -czf aidlc-records.tar.gz aidlc; if ($?) { Remove-Item -Recurse -Force aidlc }
```

次のものがある場合はそれも削除します。`aidlc.settings.json`、
`aidlc.settings.local.json`、config が `.git/info/exclude` に追加した可能性のある
`aidlc.settings.local.json` の行です。

### 2. AI-DLC 自身のファイルを削除する

`aidlc config` は、インストールしたものを
`<harness folder>/tools/data/aidlc-manifest.json` に記録します。すべてのファイルとその
SHA-256、および自分の部分を追加した共有ファイルです。次のスクリプトはその記録を読み、
記載されたファイルのうち内容が一致するものだけを削除します。改行コードだけが異なるファイル
（CRLF のチェックアウト）は変更なしとみなします。あなたが変更したファイルは保持して一覧
表示し、AI-DLC が実行中に生成するいくつかを除き、記録にないファイルは削除せず、空になった
フォルダーだけを削除します。プロジェクトの中ではなく、プロジェクトを含むフォルダーの、
プロジェクトフォルダーの隣に `remove-aidlc.cjs` として保存してください。

```js
// Usage, from the project root: node <path to>/remove-aidlc.cjs <harness folder>   (Bun works too)
const fs = require("node:fs");
const path = require("node:path");
const { createHash } = require("node:crypto");
const dir = process.argv[2];
const manifestPath = path.join(dir, "tools", "data", "aidlc-manifest.json");
const manifest = JSON.parse(fs.readFileSync(manifestPath, "utf8"));
if (manifest.shippedOnly !== true) {
  console.log(`${manifestPath} predates the shipped-files-only record. Refresh it first with aidlc config --harness <harness>, then run this again.`);
  process.exit(1);
}
const sha = (bytes) => "sha256:" + createHash("sha256").update(bytes).digest("hex");
// A file whose only difference is its line endings (a CRLF checkout) is unchanged.
const unchanged = (file, hash) => {
  const bytes = fs.readFileSync(file);
  const lf = bytes.toString("latin1").replaceAll("\r\n", "\n");
  return [bytes, Buffer.from(lf, "latin1"), Buffer.from(lf.replaceAll("\n", "\r\n"), "latin1")].some((form) => sha(form) === hash);
};
const roots = manifest.rootContributions ?? {};
const shared = new Set([...Object.keys(manifest.entries ?? {}), ...Object.keys(roots)]);
const owned = Object.entries(manifest.files).filter(([file]) => !shared.has(file));
for (const [file, part] of Object.entries(roots)) if (part.policy === "whole-file") owned.push([file, part.hash]);
const removed = [];
for (const [file, hash] of owned) {
  if (!fs.existsSync(file)) continue;
  if (unchanged(file, hash)) { fs.rmSync(file); removed.push(file); }
  else console.log(`kept, changed since install: ${file}`);
}
// Files AI-DLC generates while it runs, which the record does not list.
for (const file of ["harness.json", "scope-grid.json", "stage-graph.json"].map((name) => path.join(dir, "tools", "data", name))
  .concat(path.join(dir, "steering", "aidlc-active-memory.md"), manifestPath)) {
  if (fs.existsSync(file)) { fs.rmSync(file); removed.push(file); }
}
// Remove only the folders this emptied, never one that holds anything else.
for (const file of removed) {
  for (let folder = path.dirname(file); folder !== "." && folder !== path.dirname(folder); folder = path.dirname(folder)) {
    try { fs.rmdirSync(folder); } catch { break; }
  }
}
for (const file of shared) if (fs.existsSync(file)) console.log(`edit by hand: ${file}`);
```

プロジェクトルートから Node.js か Bun で、プロジェクト内の harness フォルダーごとに 1 回
実行します。同じコマンドが POSIX シェルでも PowerShell でも動作します。

| Harness | 実行するコマンド |
|---------|-----|
| Claude Code | `node ../remove-aidlc.cjs .claude` |
| Kiro CLI, Kiro IDE | `node ../remove-aidlc.cjs .kiro` |
| Codex CLI | `node ../remove-aidlc.cjs .codex` |
| Cursor | `node ../remove-aidlc.cjs .cursor` |
| OpenCode, GitHub Copilot | `node ../remove-aidlc.cjs .aidlc` |

記録が shipped-files-only の記録より前のものだと表示された場合は、以前のリリースが
書いたものです。まず `aidlc config --harness <name>` で更新し（コピーしたプロジェクトでは
`bun <harness folder>/tools/aidlc.ts config --harness <name>`）、スクリプトを再び実行
してください。保持されたファイルは確認してください。あなたが編集した AI-DLC のファイル
なので、編集内容をまだ必要とする場合にだけ残します。

### 3. 共有ファイルから AI-DLC の部分を取り除く

スクリプトは、AI-DLC の部分がまだ残っている共有ファイルを一覧表示します。AI-DLC を追加する
前のプロジェクトが git にある場合は、そのコミットから復元するのが最も早い方法です。たとえば
`git checkout <commit> -- .gitignore AGENTS.md .claude/settings.json` です。ただし、その後に
行った変更も元に戻るため、コミット前に `git diff --cached` を確認してください。それ以外の
場合は、AI-DLC の部分を手で削除します。値は、AI-DLC が書いたままの場合にだけ削除して
ください。チームが変更した値はあなたのものなので、残します。

| ファイル | 削除するもの |
|------|--------|
| `.gitignore` | `# BEGIN AI-DLC:gitignore` から `# END AI-DLC:gitignore` までの行と、その上の空行。このブロックは複数の harness で共有。 |
| `AGENTS.md` | `<!-- BEGIN AI-DLC:agents -->` から `<!-- END AI-DLC:agents -->` までの行と、その上の空行。 |
| `.gitattributes` | `# BEGIN AI-DLC:gitattributes` から `# END AI-DLC:gitattributes` までの行と、その下の空行。このブロックは複数の harness で共有。 |
| `.claude/settings.json` | `companyAnnouncements`（チームが独自に設定した場合を除く）。コマンドが `aidlc` を実行する `statusLine`。コマンドが `aidlc` を実行するすべての hook グループ（`aidlc engine hook ...`、コピーしたプロジェクトでは `bun "--config=$CLAUDE_PROJECT_DIR/.claude/tools/aidlc-bunfig.toml" --no-env-file "$CLAUDE_PROJECT_DIR/.claude/tools/aidlc.ts" engine hook ...`、古いコピーでは 2 つの Bun オプションがない同じ形）。`aidlc` を指定する `permissions.allow` のエントリと、自分で追加していなければ `Edit(/**)`、`Task`、`WebSearch`。`AIDLC_` か `AWS_AIDLC_` で始まる `env` のキーと、`aidlc config providers` で選んだ provider のキー。 |
| `.claude/settings.local.json` | コマンドが `aidlc` を実行する `statusLine`。AI-DLC のステータスラインはオンにするとここに入る。手順 1 の `--statusline off` で取り除かれる。 |
| `.mcp.json`（Claude Code）、`.kiro/settings/mcp.json`（Kiro CLI） | AI-DLC が同梱する MCP サーバー（`context7`、`aws-mcp`、`aws-pricing`、`aws-iac`、`aws-serverless`）。自分で設定したものは除く。Kiro CLI にはデフォルトでオフの状態で入り、Claude Code には、ターミナルで `aidlc config` が尋ねたときに「はい」と答えるか `config project --mcp defaults` でオンにした場合に入る。 |
| `.codex/config.toml` | `developer_instructions`、`sandbox_mode`、`suppress_unstable_features_warning`、`tool_output_token_limit`。`[shell_environment_policy]`（`AIDLC_RULES_DIR` を持つ `set`）、`[sandbox_workspace_write]`（`network_access`）、`[agents]`（`max_depth`）、`[features]`（`default_mode_request_user_input`）、`[tools]`（`experimental_request_user_input`）、`[tui]`（`status_line`）の AI-DLC のキー。それらの直上の `#` コメント。空になったそれらのテーブル。自分で設定したキーは、それらのテーブル内のものも残す。 |
| `opencode.json`（または `opencode.jsonc`） | `$schema`（自分のものでない場合）。`skills.paths` の `.aidlc/skills`。`.aidlc/` と `aidlc/` の下の `instructions` エントリ。AI-DLC の `permission` ルール（`.aidlc/` を指定するもの、`bash` の `"aidlc engine *": "allow"`（ネイティブインストール）、`rm -r*` と `git push *` の前の確認、以前のリリースが `edit` と `bash` に追加した `"*"` ルール）。同じルールを自分で書いた場合は除く。 |
| `.vscode/settings.json`（Copilot） | `chat.agent.maxRequests`（`200`）と `chat.useHooks`（`true`）。自分で設定した場合は除く。 |

あなたのものが何も残らないファイルは削除してください。AI-DLC が作成したファイルです。
Cursor のルートの `install.ts` と、AI-DLC がプロジェクトルートに全体を書いた他のファイルは、
手順 2 のスクリプトが削除します。Codex はプロジェクトの hook の信頼を、プロジェクト外の
`$CODEX_HOME/config.toml`（デフォルトは `~/.codex/config.toml`）に保持します。Codex に
忘れさせたい場合は、そこのプロジェクトのエントリを削除してください。

### 4. 確認する

`git status` には、AI-DLC のファイルが削除され、共有ファイルが以前の内容に戻ったことが
表示されます。手順 3 の各共有ファイルで `AI-DLC` と `aidlc` を検索し、AI-DLC のものが何も
残っていないことを確認してください。

```bash
grep -n "AI-DLC\|aidlc" .gitignore .gitattributes AGENTS.md
```

```powershell
Select-String -Path .gitignore, .gitattributes, AGENTS.md -Pattern 'AI-DLC|aidlc'
```

`aidlc-copy-runtime-X.Y.Z.tar.gz` からコピーしたプロジェクトは、セットアップコマンドを実行
したときに manifest を取得します（[Copy Channel](#copy-channel) を参照）。そのコマンドを
一度も実行していない場合、manifest はありません。コピーした `runtime/<harness>/` フォルダーと
バイト単位で同一のファイルを削除してから、手順 3 と 4 に従ってください。コピーは、
プロジェクトにすでにあった同名のファイル（独自の `.claude/settings.json` など）も置き換える
ため、それらは git かバックアップから復元してください。

## アンインストール<a id="uninstall"></a>

`aidlc uninstall` はマシンインストールを削除します。1 つのプロジェクトから AI-DLC を削除
するには、[Remove AI-DLC from a Project](#remove-ai-dlc-from-a-project) を参照してください。

```bash
aidlc uninstall
aidlc uninstall --purge --yes
```

uninstall は、インストーラーが所有するファイルの明示的な一覧を使い、削除前に内容を確認
します。インストールディレクトリーやバージョンディレクトリーを再帰的に削除することは
ありません。ディレクトリーは空の場合にだけ削除されます。プロジェクトのツリー、一覧にない
ファイル、変更されたファイル、リンク先は保持されます。結果には、AI-DLC がインストールした
ものではないか、インストール後に変更されたために残した各パスが、一度ずつ一覧表示されます。

新しいインストールは、バージョンごとの完全な `installed-files.json` インベントリを記録し、
そのハッシュを `version.json` に保存します。古いインストールは、利用できる場合は検証済みの
runtime インベントリに加え、そのリリースが隣に展開した、リリースビルドが書いたマーカーを
持つ plugin フォルダーを使います。所有の証拠がない他のファイルは保持されます。ファイルが
欠けているか変更されたインストールも、同じ方法でアンインストールされます。欠けている
ものは飛ばし、`installed-files.json` を検証できないバージョンは丸ごと保持して一覧表示
します。plugin カタログ自身の記録には、最後の更新が書いたファイルが列挙されています。それら
は削除され、そのフォルダーに自分で置いた他のものは保持されます。シェル補完は、AI-DLC の
リリースが生成するものと完全に一致する場合に AI-DLC のものとみなします。そのため、
以前のリリースがこのリリースに更新する際に書いた補完は削除され、編集されたものは
保持されます。
`--purge` なしでは、マシン設定、update キャッシュ、pin の登録、デフォルトの harness も
保持されます。`--purge` はそれらの既知のマシン記録を削除対象に選ぶもので、無関係な
ファイルへ削除範囲を広げることはありません。

Windows では、どちらの形式も、インストールルートの `windows-path.json` に記録された
User PATH エントリを削除します。インストール前からあったエントリと、その後の無関係な
変更は保持されます。所有記録のないインストールは、User PATH に手を付けません。後の
インストーラー実行で `-NoModifyPath` を使っても以前の記録は保持されるため、uninstall で
そのエントリは引き続き削除されます。

ターミナルでは、uninstall は削除するものと保持するものを述べてから実行します。ターミナルが
ない場合は `--yes` が必要です。ファイルシステム、ホーム、共有システム、プロジェクトの
ルートと、root 所有、パッケージマネージャー所有、所有が混在するコマンドは拒否します。
`--allow-root` で行った root のインストールは、`aidlc uninstall --allow-root`
（または `AIDLC_ALLOW_ROOT=1`）で削除します。この指定は `sudo` の下と、`$HOME` が root
所有でない場合は拒否されます。Windows では、後始末をスケジュールする前に、対象を限定した
ファイル一覧と期待する checksum を記録します。worker はパスとハッシュを再確認し、
reparse point を拒否し、実行中のコマンドが終了した後にファイルを個別に削除します。
`aidlc` コマンドが見つからなくなれば uninstall は完了です。中断した継続処理は、検証済みの
ファイル計画がある場合にだけ再開できます。そのような計画を持たない古い journal は実行
されることはなく、`aidlc uninstall` かインストーラーがそれを削除します。失敗した後始末が
どう報告され再試行されるかは、
[Transactions and Recovery](#transactions-and-recovery) を参照してください。
