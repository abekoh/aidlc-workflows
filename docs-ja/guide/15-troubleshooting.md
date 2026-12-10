# トラブルシューティング

この章では、よくある問題とその解決方法を症状ごとにまとめます。

> **harness に関する注記。** 以下の症状と対処は **Claude Code** 向けに書かれています（hook の
> ファイル名、`settings.json` のブロック、compaction の挙動）。決定論的な中核部分
> （状態、監査、engine）はどの harness でも同じように動きますが、shell レベルの
> 表面は異なります。他の harness は、それぞれの方法で hook と設定を配線します
> （[他の harness で動かす](harnesses/README.md)を参照）。対処で `.claude/` の
> パスや Claude の仕組みが挙げられている場合、相当するものは、お使いの harness の
> 設定ディレクトリにあります。

---

## クイック対処表

| 症状 | 簡単な対処 |
|---------|-----------|
| 監査エントリーが現れない | `aidlc doctor` を実行する。copy インストールの場合は、`bun` が hook の PATH にあることも確認する |
| Windows: 監査などの record で `—` が `â€”`、`→` が `â†’` と表示される | ファイルは UTF-8 だが、Windows PowerShell 5.1 が ANSI として読んでいる。`Get-Content -Encoding UTF8` で読むか、PowerShell 7 を使う。その読み取り結果から書き直したファイルには誤った文字が残るので、record は `Copy-Item` か Explorer でコピーし、実行内容の共有は `/aidlc --doctor --export` で行う |
| ファイルを手で編集したが、agent は受け入れるか | 受け入れる。編集してから **done** と言う（またはそのまま続ける）。完了した stage への編集はそのまま使われるが、再承認はされない。承認させるには `/aidlc --stage <name>` で戻る。これはその stage と以降のすべての stage を再び開く。各ケースは[自分でファイルを編集する](07-interaction-modes.md#editing-files-yourself)を参照 |
| Claude の hook がポリシーで制限されている | Claude Code の管理者に、管理対象の `allowManagedHooksOnly` の解除を依頼する。プロジェクト設定では上書きできない |
| Cursor: 承認が記録されない | プロジェクトが git repository 内にない場合は、その中で `git init` を実行し、Cursor を完全に再起動してフォルダーを信頼する（[git repository 外の Cursor プロジェクト](#cursor-project-outside-a-git-repository)を参照） |
| Kiro IDE または Kiro CLI v3: `deny fs_read matching ".kiro/"` | `/aidlc --doctor` を実行し、示された ignore ファイルから `.kiro/` の rule を削除する（[Kiro の読み取り拒否](#kiro-read-denials)を参照） |
| Kiro IDE: AI-DLC のレビューやヘルパーが動かない、チャットに **Approval needed in agent-aidlc-...** パネルが出る、または `/aidlc` が Kiro の workflow に渡される | Kiro の Workflows 機能が on になっている。agent に off にするよう頼むか、`aidlc config trust --kiro-workflows off --yes` を実行してから **Developer: Reload Window** を行う（[Kiro の Workflows 機能](harnesses/kiro.md#kiros-workflows-feature-stops-ai-dlcs-reviews-and-helpers)を参照） |
| Kiro CLI: AI-DLC のレビューやヘルパーが動かず、agent が作業を渡すツールがないと言う | Kiro CLI の Workflows 機能が on になっている。agent に off にするよう頼むか、`aidlc config trust --kiro-cli-workflows off --yes` を実行してから、Kiro CLI を終了し、このプロジェクトで `kiro-cli --v3` を再び起動する（[Kiro の Workflows 機能](harnesses/kiro.md#kiros-workflows-feature-stops-ai-dlcs-reviews-and-helpers)を参照） |
| Kiro CLI 3.6（v3 engine）: AI-DLC の reviewer やヘルパーが `ls`、`cat`、`grep` コマンドの承認を何度も求める | Kiro CLI 3.6 では、AI-DLC の agent にフォルダー一覧やファイル検索のツールが与えられないことがあり、その場合は shell で読むため、読み取りのたびに繰り返し尋ねられる。Kiro が提示する場合は `/permissions` → **Policies** で **approve for me** を選び、Kiro のモデルがそれらの読み取りを承認できるようにする。この設定は、元に戻すまで、このプロジェクトでどの rule でも決まらないほかの操作も Kiro のモデルに判断させる。または、このチャットに限り、Kiro のツール承認待ちボックスで (f) を選ぶ。ヘルパーは尋ねずに要求したものを実行でき、設定は書き込まれない（[Supervised、Autopilot、Approve for me](harnesses/kiro.md#supervised-autopilot-or-approve-for-me)を参照） |
| Windows の Kiro IDE で、Kiro の端末がコマンドプロンプト: コマンドの結果が `AI-DLC reply:` の行で終わるかその後で切れ、ステップに余分なターンがかかる。または、すべてのコマンドが終了コード -1 になる | agent に Kiro の端末を PowerShell に設定するよう頼むか、`aidlc config trust --kiro-terminal powershell --yes` を実行してから Kiro を再起動する（[Kiro の端末としてのコマンドプロンプト](harnesses/kiro.md#command-prompt-as-kiros-terminal-on-windows)を参照） |
| Windows の Kiro IDE で、Kiro の端末が PowerShell: フォルダーは信頼済みなのにすべてのコマンドが終了コード -1 になり、結果が `AI-DLC reply:` の行で終わるか途中で切れる | Kiro の shell integration が読み込まれていない。たとえば PowerShell の実行ポリシーが `Restricted` や `AllSigned` の場合に起きる。Kiro の端末で実行した `aidlc doctor`（チャットの `/aidlc --doctor` ではこれを確認できない）は、`Kiro terminal` の行に原因を示す。Kiro の PowerShell 端末（Windows PowerShell と PowerShell 7 はポリシーが別々）で `Get-ExecutionPolicy -List` と `$ExecutionContext.SessionState.LanguageMode` を実行する。`MachinePolicy` か `UserPolicy` が設定されている、または language mode が `FullLanguage` でない場合は、IT チームに依頼する。`Process` が設定されている場合は、スタートメニューから Kiro を起動する。有効なポリシーが `CurrentUser` か `LocalMachine` に由来し、`Restricted` か `AllSigned` の場合は、そこで `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` を実行して Kiro を再起動する。Kiro の `terminal.integrated.shellIntegration.enabled` が off の場合や、追加引数を持つ PowerShell プロファイルでも同じ症状になる（[Kiro の shell integration がない PowerShell](harnesses/kiro.md#powershell-without-kiros-shell-integration-on-windows)を参照） |
| Kiro IDE: agent が「my memory」を引き合いに出し、チェックの回避や hook の手動実行を提案する | 無視して、その Kiro memory を削除する（[古い AI-DLC の助言が残る Kiro memory](harnesses/kiro.md#kiro-memories-carry-old-ai-dlc-advice)を参照） |
| 状態ファイルが壊れた | `/aidlc --doctor` を実行し、状態テンプレートと比較する |
| 承認ゲートで止まったまま | 返答を入力する。飛び越えるには `/aidlc --stage <target>` を使う |
| Kiro IDE: agent が実行したビルド、テスト、調査のコマンドが `Exit Code: -1` を示すが、AI-DLC 自身のコマンドは動く | Kiro は実行していない。あなたの許可待ちか、あなたが拒否した。Kiro のプロンプトで **Allow**（または **Always allow**）を選ぶか、agent にどう進めるかを伝える |
| Kiro IDE: 承認の質問への返答が認識されない、またはコマンドが終了コード -1 で返る | Kiro がこのフォルダーを信頼するか尋ねたら **Trust Folder & Continue** を選び（または Restricted Mode のバナーで **Manage**、次に **Trust** を選び）、Command Palette から **Developer: Reload Window** を実行して、続けるように伝える。次のメッセージもまだ記録されない場合は、`/aidlc --doctor` が理由を示す。Kiro CLI では、終了してそのフォルダーで `kiro-cli --v3` を再び起動する（フォルダーの信頼を尋ねられ、中身を把握している場合は **Trust, continue** を選ぶ）（[Kiro IDE の hook が動かない](#kiro-ide-hooks-not-running)を参照） |
| Kiro IDE または Kiro CLI: 承認で `aidlc-record-human-turn` が off のため回答が記録されなかったと表示される、または次の AI-DLC のステップで AI-DLC の hook が off だと表示される | `.kiro/hooks/` のその hook のファイルに `"enabled": false` がある。Kiro IDE の Agent Hooks パネルが書き込むもので、その状態で commit されたファイルはすべての clone に引き継がれる。AI-DLC が勝手に on に戻すことはない。Kiro IDE では Agent Hooks で on に戻す。Kiro CLI では、行が示すファイルの `"enabled": false` を `true` に変えてから、Kiro を終了し、そのフォルダーで `kiro-cli --v3` を再び起動する（hook ファイルはセッション開始時に読まれる）（[off にされた Kiro の hook](#a-kiro-hook-switched-off)を参照） |
| Kiro CLI（または Kiro の ACP クライアント）: すべての承認で人の返答が届いていないと表示され、再起動しても直らない | engine が配布物と合っていない。Kiro CLI (V2) には Kiro CLI の v2 engine（`kiro-cli --v2`）が必要で、Kiro がその agent ファイルをアップグレードした後は v3 でもよい。Kiro には v3（`kiro-cli --v3`）が必要（[Kiro CLI の hook が動かない](#kiro-cli-hooks-not-running)を参照） |
| AI-DLC が knowledge documents フォルダーのファイルを knowledge base が読めないと言う、または `aidlc doctor` が警告する | それらのファイルは knowledge base に追加されていないか、読めるテキストがない。各ファイルについて行の指示に従い（追加するか、隣に `.md`、`.txt`、`.csv` のコピーを保存する）、`/aidlc knowledge sync` を実行する（[Document Knowledge](08-knowledge.md#document-knowledge-documentkb)を参照） |
| `aidlc doctor` がプロジェクトが同期フォルダー（Google Drive、OneDrive、Dropbox、Box、iCloud Drive）内にあると言う、または誰も編集していないファイルを理由にレビューや計画の承認が拒否される | 同期クライアントは AI-DLC がチェックするファイルを書き換えることがあり、変更されたファイルは再レビューされるまで承認を止める。プロジェクトを同期フォルダーの外へ移すか、同期を一時停止してから、拒否メッセージが示すステップを実行する |
| AI-DLC が `is multiply linked (a hardlink) and is not trusted` のファイルを拒否する | Google Drive の Folder backup は、アップロード中の各ファイルを、完了するまで隠しフォルダー `.tmp.driveupload` にリンクする。AI-DLC は、ほかのリンクがそこにしかないファイルは読む。それ以外の 2 つ目のリンクは拒否される。拒否メッセージは、アップロードフォルダーで見つけたリンクと、説明できないリンクの数を示す。リンクを作ったバックアップや同期クライアントの対象からフォルダーを除外し、ファイルをコピーして元のファイルを削除し、コピーに元の名前を付けて再実行する |
| セッション途中でコンテキストが compaction された | `/aidlc` を実行してチェックポイントから再開する |
| 監査ログが大きすぎる | そのままにする。長いプロジェクトの監査ファイルが大きいのは設計どおりで、engine は承認と完了の内容を知るためにこれを読む（[監査ログが大きくなりすぎる](#audit-log-growing-too-large)を参照） |
| hook がハングしているように見える | `/aidlc --doctor` で lock の所有者を診断する。[残された lock ファイル](#lock-files-left-behind)を参照 |
| statusline に "ready" と表示される | `aidlc-state.md` に `**Lifecycle Phase**` フィールドがあるか確認する |
| statusline が表示されない | on にした場合にだけ表示される: `/aidlc --statusline on`（Claude Code と Codex）。その後 `aidlc doctor` を実行する。copy インストールでは `bun` が PATH にあるか確認する |
| subagent がタイムアウトした | `/aidlc` を実行して再試行するか、stage を inline で実行する |
| `A program is watching the project folder (most likely a dev server or a test watcher still running)`（Windows） | dev server（Vite）や動かしたままの test watcher のように、プロジェクトの全フォルダーを監視するプログラムがあると、AI-DLC は作業 record の lock フォルダーを移動できず、各ステップが約 10 秒待つ。そのプログラムを停止する（`npm run dev` を止めても `npm` だけが止まりサーバーが残ることがある。タスクマネージャーか `taskkill /T /PID <pid>` で閉じる）と、次のステップは通常どおり進む。アシスタント、またはアシスタントが送った agent が会話内でそのプログラムを起動した場合（たとえばアプリの確認のため）は、自分で停止して作業を続ける。この行が表示されるのは、どちらも起動していない場合か、停止してもフォルダーが解放されなかった場合だけ。Guard Policy が strict の場合、停止するまでビルドの書き込みは拒否される。 |
| Windows: git が `aidlc/` 配下のファイルに `Filename too long` と言う、またはレビューや質問のファイルを書けない | プロジェクトフォルダーの階層が深すぎる。長いパスを有効にしていないと、Windows のツールと Git は 260 文字を超えるパスを拒否し、AI-DLC の record はプロジェクトフォルダーの深い位置にある。`aidlc config` は 1 行でそれを伝え、`aidlc doctor` は `Project folder` 行で、フォルダーの深さと record が加える長さを示す。プロジェクトをより短いフォルダー（例: `C:\src\<name>`）へ移すか、長いパスを有効にする。管理者として PowerShell で `New-ItemProperty -Path HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem -Name LongPathsEnabled -Value 1 -PropertyType DWORD -Force` を実行し、次に `git config --global core.longpaths true` を実行する。AI-DLC はこの 2 つの設定を読み、両方が on なら何も言わない。設定、フォルダー、git の設定を AI-DLC が変更することはない。Copilot CLI は、この 2 つの設定にかかわらず、260 文字を超えるパスの読み取りのたびに尋ねる（`copilot -p` は拒否する）ため、Copilot CLI ではフォルダーを短くすることだけがその質問をなくす方法で、どちらの場合もこの行は表示される。 |
| workflow が止まった、または挙動がおかしく、助けが必要 | `/aidlc --doctor --export` を実行し、生成された `.tar.gz`（秘匿処理済み。成果物は含まない）を共有する。お使いの AI ツール自身のチャットログにしか表れないもの（拒否、繰り返しの質問、承認）も含めるには、`/aidlc-issue-report`（Codex: `$aidlc-issue-report`）で issue レポートを依頼する。実行の record とツールのイベントで、名前と本文がラベルに置き換えられ、送信前に確認される。doctor の検出結果は含まれるが、アーカイブ自体は送られない（チームに求められたら `/aidlc --doctor --export` をもう一度実行する） |
| Bolt の試行が退避された | 保存された abort 結果の `restore_operation` を、正確な argv で呼び出すようアシスタントに依頼する。hint は表示専用。evidence だけの試行には、復元する保存ファイルがない。[ファイルを取り戻す](#a-bolt-attempt-was-set-aside-getting-the-files-back)を参照 |

---

## native インストールチャネル<a id="native-install-channel"></a>

| 症状またはエラー | 解決方法 |
|------------------|------------|
| `Checksum mismatch for <asset>.` または `<asset>: checksum mismatch` | 作業を中止する。ダウンロードしたディレクトリは再利用しない。同じリリースから、完全なリリース asset 一式と `checksums.txt` をダウンロードし直す。 |
| `install.sh` の後に `command not found: aidlc` | インストーラーが示した bin ディレクトリを `PATH` に追加し（通常は `export PATH="$HOME/.local/bin:$PATH"`）、新しい shell を開いて `aidlc doctor` を実行する。 |
| `install.ps1` の後に `aidlc` が認識されない | デフォルトのインストールは、PowerShell を実行したアカウントの User PATH に登録する。インストール中にすでに開いていた端末アプリや IDE（Kiro、VS Code、Cursor）は起動時の PATH を保持するので、完全に終了して開き直す。新しいタブや Reload Window では不十分。[`-NoModifyPath`](18-install-and-lifecycle.md#windows-powershell) を使った場合は、表示された直接コマンド（通常は `& "$env:LOCALAPPDATA\aidlc\bin\aidlc.exe" config`）を使うか、このスイッチなしでインストーラーを再実行して PATH に登録する。 |
| `aidlc` が PowerShell や CMD では動くが Git Bash（または他の MSYS shell）では動かない | これらの shell は Unix の `execvp` の規則でコマンドを解決し、`PATHEXT` を無視するため、`aidlc` だけを指定すると bin ディレクトリ（通常は `%LOCALAPPDATA%\aidlc\bin`）の `aidlc.exe` は見つかるが、`aidlc.cmd` は見つからない。`aidlc.exe` 導入前のインストールには、代わりに `aidlc.cmd` の隣に拡張子なしの `aidlc` ランチャーがあるため、これらの shell でも名前だけで解決される。どちらもない場合は、インストーラーを再実行するか、`aidlc use <version>`（`aidlc` がすでに解決される PowerShell か CMD から）を実行して `aidlc.exe` を書き出す。`/hooks` には登録済みと表示されるのに Windows で発火しない hook の既知の原因の 1 つがこれで、hook の shell が `aidlc` を解決できない。`aidlc doctor` は、これを失敗した `Windows launcher (Git Bash)` 行として表示し、取るべきステップを示す。**AI-DLC が書いていない `aidlc` という名前のファイル（たとえば以前に手で作った転送スクリプト）がすでにその bin ディレクトリにある場合、インストーラー、`aidlc update`、`aidlc use` は、端末で置き換えるかを 1 回尋ね、あなたのファイルは隣に `aidlc.bak-<time>` として残す。`--yes`（インストーラーでは `-Yes`）は yes と答える。端末も `--yes` もない場合は、ファイルをそのままにして、退避するように伝える。そこにある `aidlc` という名前のディレクトリは決して置き換えられないので、削除か改名をしてから、インストーラーか `aidlc use <version>` を再実行する。** |
| `This PowerShell window is running as administrator` | 最も安全にインストールするには、N と答え、PowerShell を通常の方法で開き（「管理者として実行」ではなく）、インストーラーを再実行する。それでも管理者として続けるには、y と答えるか、インストーラーに `-Yes` を渡す。`aidlc uninstall` は何も尋ねず、同じ警告を表示して実行するので、最も安全にアンインストールするには通常の PowerShell ウィンドウから実行する。AI-DLC はユーザーごとのもので、管理者権限は不要。Windows Server の組み込み Administrator など、UAC の昇格がないセッションでは警告は出ない。 |
| Windows のインストールが PATH の競合を報告する | ファイルはインストールされたが、永続的な PATH は別のコマンドを選ぶ。表示されたフルパスのコマンドを `config` に使うか、報告された競合を解消する。終了コードは 0 でも、JSON は `status: "warning"` と `data.ready: false` を報告する。 |
| Windows のインストールが PATH を設定できなかったと報告する | ファイルはインストールされたが、PATH のステップが終了コード 1 で失敗した。表示された復旧手順に従うか、`-NoModifyPath` を付けて再実行し、直接コマンドを使う。JSON は `data.installed: true` と `data.ready: false` を報告する。 |
| Windows のアンインストール後に User PATH のエントリーが残る | アンインストールは `windows-path.json` で所有しているエントリーだけを削除する。以前から存在したエントリーや、その所有記録のないインストールでは、User PATH は変更されない。[アンインストール](18-install-and-lifecycle.md#uninstall)を参照。 |
| アンインストール後にファイルが残る | アンインストールは、個別に検証したファイルを削除し、ディレクトリは空の場合にだけ削除する。一覧にないファイルや変更されたファイルは、古いインストールで所有インベントリのないファイルも含めて保持して報告する。報告されたパスを確認する。`--purge` も無関係な内容は削除しない。 |
| `--offline requires --from <release-directory>` | offline mode がネットワークのリリースに切り替わることはない。完全なリリース asset 一式を転送し、そのディレクトリを `--from` / `-From` で渡す。インストーラーが検証する。 |
| `aidlc` が終了コード 4 になる、または Windows の active pointer が無効 | ランチャー（bin の `aidlc.exe` または `aidlc.cmd`）は、使えなかったファイル（active version marker、active command target、active executable）を示す `aidlc:` の行を 1 つ表示し、続けて `Rerun the AI-DLC installer (install.ps1) to repair the aidlc command.` と表示する。以前のリリースから `aidlc update` した後は、何も表示せず終了コード 4 になるそのリリースのランチャーが、`aidlc doctor` と `aidlc uninstall` 以外の次の `aidlc` コマンドで置き換えられるまで残る。その 1 回のコマンドはまだ古いランチャーを通り、空白を含む値は別々の単語に分割される。古いランチャーがある間、`aidlc doctor` は `Windows launcher` 行を表示する。AI-DLC が置き換えられない場合（たとえばインストール後に `aidlc.cmd` や `aidlc-shim.ps1` が変更された場合）は、行が理由と直すステップを示す。古いランチャーがコマンドの開始前に終了コード 4 になる場合は、インストーラーを再実行する。`%LOCALAPPDATA%\aidlc\active-executable` は編集しない。同じ検証済みインストーラーを再実行するか、動作する保持済みの実行ファイルから `aidlc use <version>` を使う。PowerShell がランチャーを `ConstrainedLanguage` mode で実行しているという行は、アプリケーション制御ポリシー（AppLocker や WDAC）がブロックしていることを意味する。管理者に `aidlc-shim.ps1` の許可を依頼するか、`%LOCALAPPDATA%\aidlc\versions\<version>\aidlc.exe` を直接実行する。 |
| Windows で `aidlc-shim.ps1 cannot be loaded` や `is not digitally signed` と表示される、またはインストーラー、`aidlc update`、`aidlc use`、`aidlc rollback` が `command pointer validation failed for <version>: version probe returned 1 ""` で始まるエラーで止まる | グループポリシーの実行ポリシーが、`aidlc.cmd` の渡す `-ExecutionPolicy Bypass` を上書きするため、PowerShell がランチャーを実行前に拒否する。新しいバージョンを `aidlc.cmd` 経由で確認して有効化するリリースは、その後有効化を取り消すので、以前のバージョンが有効なままになる（初回インストールの後はどれも有効でない）。`Get-ExecutionPolicy -List` を実行する。上から見て最初に `Undefined` でない行が有効なポリシーなので、`MachinePolicy` は `UserPolicy` より優先される。その行が `MachinePolicy` か `UserPolicy` で、`AllSigned` か `Restricted` なら、それが原因。`RemoteSigned` と `Unrestricted` ならランチャーは実行できる。管理者にスクリプトの許可を依頼するか、`%LOCALAPPDATA%\aidlc\versions\<version>\aidlc.exe` を直接実行する。 |
| `pending Windows uninstall` または Windows のアンインストール復旧の失敗 | 実行中の AI-DLC コマンドを閉じて `aidlc doctor` を実行する。保留中のクリーンアップは次のコマンドで再開する。doctor がクリーンアップの失敗を報告した場合は、示された原因を解消し、doctor が表示するフルパスで `aidlc uninstall` をもう一度実行する（PATH のエントリーがすでに消えている可能性があるため。通常は `& "$env:LOCALAPPDATA\aidlc\bin\aidlc.exe" uninstall`、bin の `aidlc.exe` と `aidlc.cmd` の両方が AI-DLC のインストールしたままでない場合は記録された `aidlc.cmd`。元の実行で `--purge` を使った場合は付ける）。ファイルを削除する前に失敗したクリーンアップはディスクから計画し直され、開始していたものは再開する。そのコマンドが動かなくなった場合は、インストーラーを再実行する。インストーラーは保留中のクリーンアップを先に再試行するので、2 回実行が必要なことがある。doctor が無効な continuation（一時ジャーナルやスクリプトが消えた、読めない、変更された）を列挙した場合は、`aidlc uninstall` かインストーラーを実行する。どちらも列挙されたファイルを削除し、その中のものは何も実行しない。 |
| `the last AI-DLC uninstall is still finishing` | Windows は `aidlc uninstall` の終了後に AI-DLC のファイルを削除する。インストール済みバージョンが 1 つか 2 つなら 1 分未満、それより多い場合や遅いマシンではもっとかかる。何も変更されていないので、行が示すタイミングでインストーラーを再実行する。完了せずに止まったクリーンアップは、開始から 10 分後、doctor 以外の最初の AI-DLC コマンドで再開される。 |
| Alpine が `libstdc++.so.6` や `libgcc_s.so.1` がないと報告する | `apk add libgcc libstdc++` で、Bun と Node.js の musl ビルドに必要なものと同じ runtime 依存をインストールし、インストーラーかコマンドを再実行する。完全に静的な Bun の musl コンパイルターゲットは現在利用できない。インストーラーはこの対処を報告するが、パッケージはインストールしない。 |
| harness 自身がすでにモデルを利用できるのに、`Providers` が `no recorded answers` 付きの `[needs]` になる | Kiro CLI と Kiro IDE では、モデルの利用は Kiro に含まれるため、行は `[ok]` になり、`aidlc config providers` は何も尋ねない。GitHub Copilot と Cursor では、セッションがモデルの利用を提供するため、回答がなくても行は `[ok]` になる。`aidlc config providers` は、自分の Amazon Bedrock を使う場合にだけ実行する（Cursor では IDE だけが Bedrock のキーを受け付け、CLI は常に Cursor のバックエンドを使う）。それ以外の harness では行は本当に必要なもの。`amazon-bedrock` と答えるか、`keep current`（`--provider current`）を選び、harness に設定済みの provider を保持して記録する。`--provider other --acknowledge` は、自分で設定した別の provider を記録する。 |
| `Models` が `no recorded policy` 付きの `[needs]` になる | ポリシーがない場合、ほとんどの agent はセッションのモデルと effort を引き継ぐため、高い effort のセッションでは agent も高い effort で動く。agent の effort を設定する preset を記録する（`aidlc config models --preset balanced --project --yes`）か、引き継いだままにする。Kiro CLI では、preset は対話セッション全体に 1 つの effort を設定する。`aidlc config models` がセッションのモデルを選び、その effort とともに個人の Kiro 設定に保存し、Kiro 内では `/model` と `/effort` で変更する（[Kiro CLI (V2) のセッションのモデルと effort](harnesses/kiro.md#kiro-cli-v2-session-model-and-effort)を参照）。GitHub Copilot、Cursor、Kiro IDE では、preset がそこでは何も変えないため、行は `[ok]` になりホスト名を示す。モデルと effort はホスト側で選ぶ（Kiro では、`aidlc config models --agent` で 1 つの agent 固有のモデルと effort を設定する）。[モデルと effort の選び方](18-install-and-lifecycle.md#choosing-a-model-and-effort)を参照。 |
| `aidlc doctor` で `workspace shell ready` が失敗し、`aidlc config` を再実行しても直らない | 対話型の再実行は既存の projection を使い、欠けた `aidlc/spaces/default/memory/` を作り直さない。shell が不完全な間は、`Workspace` 行を報告し、修正するセクションは提示しない。その行が示すコマンドを実行する。native インストールでは `aidlc config --harness <name>` で、インストール済みの runtime から refresh して workspace shell を作り直す。`aidlc-copy-runtime-X.Y.Z.tar.gz` の `runtime/<name>/` ルートや checkout の `dist/<name>/` ツリーからコピーした、Bun を呼び出す projection には、refresh 元となるインストール済みの runtime がないため、コマンドには `--download` も付き、プロジェクトのリリースの `aidlc-copy-runtime-<version>.tar.gz` を取得して検証する。native の `aidlc-runtime-X.Y.Z.tar.gz` や `dist-release/` のバイトを使うことはない。それらを使うと、プロジェクトの hook が native コマンドに入れ替わってしまう。 |
| `aidlc config` がリリースが必要だと言う: `This project is set to use AI-DLC <version>`、`needs AI-DLC <version>'s <tool> files`、`needs the <version> release files`、`is missing aidlc/spaces/default/memory/`、`no longer has the MCP server list` | このマシンにないリリースのファイルがプロジェクトに必要になっている。チームメイトがより新しいバージョンに固定した、harness を追加する、ファイルが失われた、など。`fix:` の行を実行する。これはあなたのコマンドに `--download` を付けたもので、そのリリースだけを取得し、checksum と（`gh` がインストールされていれば）リリースの attestation を検証して、コマンドを完了する。native では、`aidlc config --pin` と同じく、固定されたリリースをインストールして登録する。コピーしたプロジェクトでは `aidlc-copy-runtime-<version>.tar.gz` をダウンロードする。端末では、config は代わりに尋ねる。固定されたリリースがすでにインストール済みなら、尋ねずに使う。ネットワークがない場合は `To do it by hand` の行に従う。示されたファイルを別の場所で取得して `--from` で渡すか、native では `aidlc config --pin <version> --offline --from <that folder>` を使う。`--release-base-url` と `--ca-bundle` でミラーを選べる。checksum や attestation の失敗では、何も変更せずに停止する。 |
| copy channel でインストールしていないプロジェクトで `aidlc doctor` が Bun を要求する | copy channel の projection は hook を Bun で実行し、native インストールは `aidlc` コマンドで実行する。対処の説明は、プロジェクトがどちらのチャネルかを示す。Bun を不要にするには、native のリリースインストーラーで再インストールし、`aidlc config --harness <name>` を再実行する。 |
| `aidlc doctor` の `Harness trees on different releases` | プロジェクトの harness ツリーが異なるリリースからインストールされたため、ツールごとに workflow の挙動が異なることがある。行が示すコマンドを実行する。固定されたプロジェクトのツリーは固定バージョンにそろえる。native では、engine のリリース（または固定バージョン）でない各ツリーに `aidlc config --harness <name>` を実行する。固定されたコピープロジェクトでは `bun <harness-dir>/tools/aidlc.ts config --harness <name> --download`、固定がない場合は、最新のツリーの `aidlc-copy-runtime-<version>.tar.gz` を指定して `bun <harness-dir>/tools/aidlc.ts config --harness <name> --from <file>` を実行する。config の実行で記録されていないツリーは、先に `--download` で 1 回 refresh する。進行中の作業は refresh をまたいで継続するので、完了を待つ必要はない。 |
| `config plan changed after approval` | `aidlc config --dry-run --json` を再実行し、`data.actions` を確認して、まったく同じ source と挙動のオプションを付けて新しい `data.planToken` を適用する。 |
| `aidlc config` の `locally modified` または `managed block was locally modified` | `aidlc config --dry-run --json` を実行して `data.actions` を確認する。`--force` は、baseline が所有する framework のバイトや managed block を置き換える場合にだけ使う。無関係な root の内容を許可することはない。`.claude/settings.json` はエントリー単位でマージされるため `--force` は不要。refresh は AI-DLC の hook とコマンドの allow エントリーを戻し、あなたの hook、deny rule、カスタム statusline、環境変数、その他の設定を保持して、戻した内容をメモで示す。同梱をやめた allow エントリーは自動では削除されない。`.codex/config.toml` も同様にエントリー単位でマージされる。refresh は AI-DLC 自身のキーだけを変え、あなたのキー、テーブル、コメントはそのまま保ち、AI-DLC のキーであなたが変えた値も保つ。リリースが異なる値を同梱している場合はメモを表示する。 |
| `aidlc doctor` の `AI-DLC files: N changed in this project` | それらの AI-DLC ファイルがこのプロジェクトで編集されているため、`aidlc config` はそれらを保持し、何も refresh せずに停止する。自分の版を残すには、示されたファイルを別の場所へ移してから `aidlc config` を実行する。同梱版で上書きするには `aidlc config --force` を実行する。改行コードだけが異なるファイル（Windows の checkout は LF を CRLF にする）は数えられない。 |
| `cannot coexist in one project` | 2 つ目の harness が、engine ディレクトリ（`opencode` / `copilot` は `.aidlc` を使う）や排他的な managed block（Copilot の `AGENTS.md`）を共有している。別々の engine ディレクトリを選び、排他的な block を避ける。Kiro CLI (V2) と Kiro も `.kiro` を共有するが、`aidlc config --harness kiro`（または `--harness kiro-v2`）は、インストール済みの一方をその場で他方に切り替える（端末なしで、または `--quiet` や `--json` で Kiro CLI (V2) から Kiro へ切り替える場合は `--yes` を付ける）。[1 つのプロジェクトに複数の harness](18-install-and-lifecycle.md)を参照。中立の `AGENTS.md` block は Kiro CLI、Kiro IDE、Codex、Cursor、OpenCode で共有され、`.gitignore` は同梱エントリーを結合する。 |
| `cannot switch .kiro from <row> to <row>: installed <row> has no ownership baseline`、`has an ownership baseline recorded before it listed only shipped files`、`has an unusable ownership baseline` | インストール済みの行がどの `.kiro/` ファイルを所有するかを示す使える記録がないため、切り替えるとそのファイルが残ってしまう。何も変更しない。表示された手順に従う。壊れた `.kiro/tools/data/aidlc-manifest.json` を退避し（手順がフルパスを示す）、表示された `config --harness <installed row>` を実行してから、切り替えを再実行する。 |
| `switching .kiro to kiro lets Kiro run hook files AI-DLC does not own` | Kiro は v3 engine と Kiro IDE で、すべての `.kiro/hooks/*.json` ファイルを実行する。示されたファイルを確認し、端末のプロンプトに答えるか、表示された `--dry-run` を実行して、表示される `--plan-token` で切り替えを適用する。`config plan changed after approval` や `hook files no longer match this switch's plan` は、切り替えが確認した内容がその後変わったことを意味する。`--dry-run` を再実行し、示された内容を確認する。 |
| `cannot switch .kiro to kiro: .kiro/hooks is a link or a file, not a directory`、または `Kiro would run hooks through entries that are not regular files in .kiro/hooks` | `.kiro/hooks` を、ファイルを持つ実際のディレクトリにする。または、列挙された hook エントリー（リンク、ディレクトリ、その他ファイルでないもの）を通常のファイルに置き換えるか、`.kiro/hooks` の外へ移す。その後、切り替えを再実行する。 |
| `predates shared onboarding` | 示されたインストール済み harness が、選択したリリースより古い（または有効なバージョンの記録がない）うえ、その block が共有されていない。preview は、同じ基本バージョンの stable リリースより前に並ぶ。中立の `AGENTS.md` block を共有する別の harness を追加する前に、`aidlc config --harness <name>` で refresh を試す。これは古い兄弟向けのヒントで、その後も拒否される場合は、block が排他的で、1 つのプロジェクトで共存できない。Copilot の block は refresh 後も排他的。現行の排他的な block は、代わりに `cannot coexist in one project` を報告する。`--force` はこの互換性チェックを回避できない。 |
| `refusing to refresh <harness> from a release whose AGENTS.md is not shared` | インストール済みの別の harness が中立の root block を共有しているが、選択した refresh の source はそれを共有と宣言していない。`AGENTS.md` を共有と宣言するリリースを使う。`--force` はこの guard を回避できず、プロジェクトのファイルは変更されない。 |
| `shared block is owned by <harness> from a different release` | 共有の `AGENTS.md` block が、選択したリリースではなく、示された兄弟の baseline と一致している。エラーの refresh 順序に従う。選択した harness を兄弟と同じリリースから refresh するか、先に兄弟を選択したリリースから refresh する。拒否された refresh はプロジェクトのファイルを変更しない。 |
| `multiple project harnesses are present; pass one --harness <name>` | 複数の harness があるプロジェクトでは、すべての `aidlc config` で `--harness <name>` により対象を指定する必要がある。例外は bypass の記録や消去（ほかに変更するものがない `aidlc config flags --bypass <NAME>` や `--clear-bypass <NAME>`）で、これはプロジェクトに属し、harness は不要。 |
| `.gitignore` に `preserve (owned by <harness>)` と表示される（`aidlc config --dry-run --json` では `action: "preserve"`、`detail: "owned by <harness>"`） | このフォールバックは、所有する harness が `tools/data/root-blocks/` のないリリースでインストールされた場合に現れる。`aidlc config --harness <owner>` で refresh すると、両方の harness が 1 つの結合された block にまとまる。 |
| `managed block has no ownership baseline` | block が、もう存在しないか baseline のないインストール（たとえば削除した harness ツリー）によって書かれた。`aidlc config --dry-run --json` を確認してから、`--force` で現行の同梱 block（共有の `.gitignore` では結合されたエントリー）に置き換える。 |
| `has no readable projection descriptor` または `has lost its projection descriptor and ownership baseline` | 別の harness を追加する前に、`aidlc config --harness <name>` で示されたインストール済み harness を修復する。共同所有の block では、source がその block を共有と宣言し、現在の block を変えず、兄弟の baseline と一致する場合、兄弟の descriptor が欠けていても同じリリースの refresh が許可される。これにより、欠けた両方の descriptor を harness 1 つずつ修復できる。それ以外の場合、`co-owns AGENTS.md` の拒否では、先に示された兄弟の descriptor を復元する必要があり、`--force` はこの guard を回避できない。descriptor と baseline の両方を失った stamp 付きの兄弟（`aidlc-stamp.json` がある）は、結合でない managed block を変更する refresh を `has lost its projection descriptor and ownership baseline` で止めるので、先にその兄弟を復元する。現在の block を変えない同じリリースの refresh は引き続き許可されるが、block を変える refresh は `--force` でも許可できない。stamp がなく、共同所有を示す baseline の証拠もない従来のツリーは、引き続き harness 1 つずつ取り込める。 |
| `is missing its shipped block copy` | 示された harness のインストールが `tools/data/root-blocks/<marker>` を失った。`aidlc config --harness <name>` で復元してから、refresh を再実行する。`--force` は、その harness のエントリーなしで block を書く。 |
| 通常の `aidlc config` のリリース refresh での `unowned whole file` | refresh の前に、既存のファイルを手で移動するかマージする。OpenCode の `opencode.json` はもうここで止まらない。config は AI-DLC のエントリーをあなたのファイルに追加し、ほかの内容はすべて保持する。 |
| `opencode.json` で config が `<key> must be a JSON object` または `must be a JSON array` で止まる | AI-DLC は `skills.paths`、`instructions`、`permission` にエントリーを追加する。いずれかが別の形（例: `"permission": "ask"`）の場合、config は何も変更しない。map か list として書き（`"permission": { "bash": "ask" }`）、config を再実行する。 |
| `<file> is not valid UTF-8; convert its encoding before config` | 示された root ファイル（`.gitignore` や `AGENTS.md` など）をバックアップし、内容を保ったまま現在のエンコーディングから UTF-8 に変換して、config を再実行する。デコードで情報が失われる場合、AI-DLC は元のバイトに手を付けない。 |
| `managed markers are missing, duplicated, or malformed` | 示された root ファイルを、対応する `BEGIN AI-DLC` / `END AI-DLC` の組がちょうど 1 つになるように修復するか、壊れた AI-DLC block を削除して `aidlc config` を再実行する。 |
| `project runtime <version> is incompatible with selected engine <version>` | `aidlc use <version>` で互換性のあるバージョンをインストールして選択するか、意図して `aidlc config` でプロジェクトを refresh する。 |
| `this project requires <version>, which is not installed completely` | `aidlc config --pin <version>` で、厳密な semver の固定バージョンをインストールまたは再インストールする。このコンピューターにない場合はそのリリースをインストールし、ファイルが欠けているか変更されている場合は元に戻す。dispatcher は、マシンの有効なバージョンに切り替えず、安全側に失敗する。`aidlc config --unpin` は、チームがプロジェクトの固定をやめる場合にだけ使う。 |
| `.aidlc-version must contain one release version id` | commit された固定ファイルに、余分なテキストや紛れ込んだコマンドなど、1 つのリリース id 以外のものが入っている。`aidlc config` と dispatcher は、内容を表示せずに拒否する。意図したリリース id（例: `2.10.0`）に直すか、`aidlc config --unpin` でプロジェクトの固定をやめる。 |
| AI-DLC を依頼すると `AI-DLC can't run in <folder>. Start the session from your project's folder.` と表示される | セッションが、AI-DLC のマシンインストールやコマンドディレクトリを含むフォルダー（ホームフォルダーなど）、またはその中のフォルダーで開始された。AI-DLC はそこでは動かないため hook は退き、そのフォルダーでのほかの作業は通常どおり進む。AI-DLC を使うには、プロジェクトのフォルダーからセッションを開始する。 |
| 更新が中断され、`aidlc version` がまだ以前のリリースを示す | これは安全に復元された状態で、古いコマンドが有効なまま。`aidlc doctor` を実行してから、同じ `aidlc update --version <version>` コマンドを再実行する。 |
| `another AI-DLC command is still working in <project>.` | 別の AI-DLC コマンド（このプロジェクトの別のチャット、ツール、端末）が保持している。終了を待ってから、コマンドを再実行する。ほかに何も実行していないのに繰り返される場合は、[transaction lock の所有](#transaction-lock-ownership)に従う。 |
| `an AI-DLC command on another computer ... is working in <project> ... or left its lock there.`、または `.../.aidlc-transaction.lock cannot be read.` | lock が、フォルダーを共有する別のコンピューター（または再起動前のこのコンピューター）に残されたか、読めない。そこで実行中の AI-DLC コマンドがなければ、行が示すフォルダーを削除してから、コマンドを再実行する。[transaction lock の所有](#transaction-lock-ownership)を参照。 |
| `an earlier AI-DLC command stopped before it finished, so its lock was cleared` | 実行したコマンドについては何もする必要はない。以前のコマンドは完了していないので、まだ必要なら再実行する。 |
| `another AI-DLC command is still changing this machine's install, so this ran on aidlc <version> without waiting for it to finish` | 何もする必要はない。固定されたプロジェクトのコマンドや hook が、更新、アンインストール、その他のマシンの変更を最大 30 秒待ち、その後固定されたリリースで実行した。ほかの `aidlc` コマンドが動いていないのに繰り返される場合は、[transaction lock の所有](#transaction-lock-ownership)に従う。 |
| config 中の `Cannot create an AI-DLC transaction lock` または `Cannot use the filesystem at ...` | プロジェクトのストレージに、AI-DLC が必要とする操作がない。[config がストレージエラーで失敗する](#config-fails-with-a-storage-error)を参照。 |
| `existing aidlc is managed by Homebrew` / `Nix`、または宛先のコマンドが `not owned by the AI-DLC installer` | 報告された所有者を通じてアップグレードする。別の native インストールを併存させるには、`AIDLC_BIN_DIR` を、ユーザーが所有する空のディレクトリに明示的に設定する。このリリース自体は Homebrew や Nix のパッケージを同梱せず、所有が混在するコマンドを置き換えることはない。 |
| `update cache is invalid` またはマシン設定が拒否される | `aidlc system config global list` を実行する。示された `%LOCALAPPDATA%\aidlc\aidlc.settings.json`（Windows）または `${XDG_DATA_HOME:-$HOME/.local/share}/aidlc/aidlc.settings.json`（macOS/Linux）だけを修復するか削除する。未知のキーと保存された認証情報は拒否される。 |
| `HTTPS_PROXY must use HTTP or HTTPS` またはリリース URL が拒否される | HTTP(S) の proxy URL と、認証情報、クエリ、フラグメントを含まない HTTPS のリリースミラーを使う。native クライアントは `HTTPS_PROXY` と `NO_PROXY` を読み、`HTTP_PROXY` は読まない。エラーでは秘密らしい URL の部分を伏せる。 |
| 社内 CA の環境でダウンロードが失敗する | `--ca-bundle <absolute-path>` を渡すか、`AIDLC_CA_BUNDLE` を設定する。Windows の bootstrap は、独自の CA を指定する場合に `curl.exe` を必要とする。 |
| plugin コマンドの `host inventory unavailable` | 現在の plugin ルートを注入するホストセッションから sync を実行するか、Claude/Codex のホストレジストリを復元する。インベントリが欠落または不正な場合、内容を安全に prune できる証拠とは決して扱わない。 |
| `<your tool> doesn't tell AI-DLC which plugins you have, so nothing was updated` | Kiro CLI、Kiro IDE、Cursor、Copilot、opencode には plugin の一覧がない。行が示すコマンドを、各 plugin のフォルダーを `--plugin-root` の後に指定して実行する。 |
| `cannot sync <plugin>` または `cannot prune <plugin>: owned path changed since composition` | plugin が追加したファイルを編集した。編集を残すには、そのファイルを別の場所へ移してから、行が示すコマンド（同じ `aidlc engine plugin sync`。plugin の一覧がないホストでは plugin のフォルダー付き。または `sync --prune-missing`）を再実行する。sync は plugin 自身の版を戻す。`--yes` は所有ハッシュを上書きしない。 |
| `aidlc system versions prune`、`uninstall`、plugin の prune が `--yes` を要求する | コマンドが対話型の stdin なしで実行されている。列挙された削除対象を確認してから、`--yes` を付けて再実行する。整合性による拒否は回避できない。端末ではこれらのコマンドは何も尋ねず、削除するものを表示してから実行する。 |
| `aidlc setup` が不明、または npm インストールが利用できない | それらのチャネルは計画中で、未提供。リリースインストーラーと `aidlc config` を使う。提案の記録にあるものを、利用できるコマンドとして扱わない。 |

native の `aidlc doctor` は、有効な command pointer、rollback の
可否、保持した固定バージョンの完全性、古くなった固定の登録、放棄された
transaction の staging、プロジェクトのバージョンのずれ、binary channel の
ホストの hook と permission/trust のエントリーが一貫して native コマンドを
選んでいるかも確認します。

### config が commit 対象の record を隠す ignore rule を警告する

Git repository では、config は、あなた自身の ignore rule が、commit して
共有するための record を隠していないかを確認します。`aidlc/` のような rule は
これに該当するため、config は完了しますが、最後に `<file>:<line>` と隠された
record のパス（`memory/**`、`codekb/**`、`intents.json`、`aidlc-state.md`、
`audit/*.md`）を示すメモを表示します。新しいファイルはチームメイトに届きません
（git がすでに追跡しているファイルは引き続き commit されます）。初回セットアップと
`--quiet` でも表示されます。意図したものでなければ、無関係な ignore を保ちながら、
示された rule を狭めてください。個人用の作業領域を Git から除くような、意図した
rule はそのままで構いません。Git の外や、Git の実行ファイルがない場合は、
チェックは行われません。

### config がストレージエラーで失敗する<a id="config-fails-with-a-storage-error"></a>

AI-DLC はハードリンクを作りません。プロジェクトの lock は所有者を記録した
`.aidlc-transaction.lock` フォルダーで、ある名前にファイルを置くのは、そこに何もない
場合だけで、排他的な作成と rename によって行います。そのため、exFAT ドライブ、
ネットワーク共有、WSL の `/mnt/c` に追加の対応は不要です。config が lock なしの
書き込みを進めることはありません。

初回実行のウィザードは、セットアップの選択肢を提示する前に、必要なファイルシステム
操作を試し、その後一時的な試験ファイルを削除します。試験に失敗すると、何も書かずに
セットアップを中止します。試験ファイル自体を削除できない場合は、そのファイル名を
示し、ほかには何も書いていないと伝えます。人向けの出力は失敗と対処を示します。
`--quiet` は対処を表示し、`--json` は構造化された失敗を返します。スクリプトからの
`aidlc config --harness <name>` は独自の試験を行いません。ファイルを rename できない
ストレージでは、最初の rename で同じ `Cannot use the
filesystem at ...` の行と対処を表示して停止し、rollback して、自分が作った
空のフォルダーだけを残します。試験の成功は、アトミック性やクラッシュ時の永続性を
保証するものではありません。機能と対応状況の表は
[Transactions and Recovery](18-install-and-lifecycle.md#transactions-and-recovery) を参照してください。
S3 のマウント名やストレージエラーだけでは、ドライバー、バージョン、オプションは
特定できません。

互換性のないマウントの場合は、EC2 の EBS ボリューム上の ext4 や XFS のような、
互換性のあるローカルストレージへプロジェクトを移動または clone し、そこで
`aidlc config` を再実行してください。作業中のプロジェクトは S3 マウントの外に
置いてください。後からのアップロードは別の公開操作で、複数ファイルのアトミック性は
保証されません。同じマウントへの alias や symlink は、その機能を変えません。
`--force`、`--from`、lock の削除のいずれも、欠けたファイルシステムの機能を
修復できません。

### transaction lock の所有<a id="transaction-lock-ownership"></a>

実行中の init/lifecycle の所有者が終了してから再試行してください。次の AI-DLC
コマンドは、所有者が停止した lock を解除し、1 行でそれを伝えます。所有者が停止したと
みなすのは、その PID が存在しない場合、またはシステムがその PID を後のプロセスに
割り当てた場合（Windows は PID をすぐに再利用します）です。後のプロセスとは、開始の
記録が lock の記録と異なるプロセス、または開始を記録しなかったリリースの lock では、
lock が書かれた後に開始したプロセスです。このコンピューターが再起動前に記録した
lock も、その所有者が再起動とともに停止したため、同様に解除されます。所有者の記録が
完了しなかった lock（`owner.json` がない、空、または JSON として読める前に途切れた
もの）は、lock の取得中に停止したコマンドが残すものです。最初の数秒は別のコマンドが
作業中とみなされ、その後は次のコマンドが解除します。実行中の所有者の lock は保持
されます。フォルダーを共有する別のコンピューターが記録した lock や、コンピューターと
起動を記録しなかったリリースの lock も保持されます。ここに PID がないことは、所有者が
停止した証拠にならないためです。読めても有効な所有者を示さない記録も同様です。
この 2 つは、そこで何も実行されていないことを確認した後に削除するフォルダーを
示します。

手動で診断する場合は、エラー、lock、示された staging/recovery のパスを保存してください。
`.aidlc-transaction.lock/owner.json`（古いリリースが残したファイル形式の lock では
lock ファイル自体）を調べ、運用担当者とともに、所有プロセス、コンピューター、
マウントの履歴を確認します。1 台のコンピューター上のコマンドは、PID namespace を
共有している必要があります（同じホスト名の 2 つのコンテナは共有しません）。修正作業の
前に書き込み側を停止し、所有者が不確かな間は証拠を保持してください。AI-DLC コマンドが
まだ実行中の可能性がある間は、再試行を通すためにプロジェクトの lock やそのローカルの
調整 gate を削除しないでください。

---

## hook が発火しない

**症状**: ファイルを書いた後も intent の `audit/` の shard にエントリーが現れない、または subagent の完了ログがない。

### native runtime とソースから生成した Bun projection

ソース/開発用の `dist/` projection は、17 の TypeScript hook を
`bun` で実行します。native インストールとバージョン付きリリースの runtime は、同じ
hook を `aidlc` 経由で実行します。ソースから生成したインストールが、非対話の PATH で
Bun を見つけられない場合、hook は発火しません。

```bash
# macOS / Linux
curl -fsSL https://bun.sh/install | bash

# Windows
npm install -g bun
# or: powershell -c "irm bun.sh/install.ps1 | iex"

# Verify
bun --version
```

ソースから生成した `dist/` インストールでは、`bun` が、harness が hook に渡す PATH に
含まれている必要があります。端末から起動した harness は、その端末の PATH を hook に
渡すので、そこで `bun --version` が動けば十分です。Dock、デスクトップアイコン、
サービスから起動した harness は、その PATH を受け取りません。hook が動かない場合は、
`bun --version` が動く端末を開き、そこで
`bun <harness-dir>/tools/aidlc.ts doctor` を実行してください（例:
`bun .kiro/tools/aidlc.ts doctor`）。`Runtime hook PATH` の行が、追加すべき
ディレクトリと追加先を示します。その後 harness を再起動してください。それまでは、
その端末から harness を起動してください。native の
Windows PowerShell では、`npm install -g bun` が設定するシステム PATH の
エントリーで十分です。

### Kiro IDE の hook が動かない<a id="kiro-ide-hooks-not-running"></a>

Kiro IDE がフォルダーの hook を実行するのは、そのフォルダーでのコマンド実行を許可し、
ウィンドウを再読み込みした後だけです。許可するまで、agent が実行するすべてのコマンドは
出力なしの終了コード -1 で返るため、AI-DLC のメッセージは表示できず、agent が
ステップを直接伝えます。Kiro がフォルダーを開いた後に信頼した場合は、コマンドは
動きますが、再読み込みするまで hook は動きません。この場合 AI-DLC は作業の前に停止し、
agent は同じステップを示します。プロジェクトで最初のチャットメッセージを送る前は、
doctor が "AIDLC hooks have not run in this project
yet" と警告しますが、これは想定どおりです。

信頼するのは、中身を把握しているフォルダー（自分のプロジェクト、または確認済みのもの）
だけにしてください。信頼すると、そのフォルダーの `.kiro` の hook が、あなたのマシンで
コマンドを実行できるようになります（[初回実行](harnesses/kiro.md#first-run)を参照）。

1. Kiro がこのフォルダーを信頼するか尋ねたら、**Trust Folder & Continue** を
   選びます。代わりにウィンドウ上部に Restricted Mode のバナーが表示される場合は、
   バナーの **Manage**、次に **Trust** を選びます。
2. Command Palette（Ctrl+Shift+P、macOS では Cmd+Shift+P）を開き、
   **Developer: Reload Window** を実行します。信頼は再読み込み後に有効になります。
3. チャットで続けるように伝えます。次のメッセージもまだ記録されない場合は、
   `/aidlc --doctor` が理由を示します。

### Kiro CLI の hook が動かない<a id="kiro-cli-hooks-not-running"></a>

Kiro CLI の v2 と v3 の engine は、異なる hook の登録を読みます。engine が
インストールした AI-DLC の配布物と合っていないと、どの hook も動きません。その場合、
すべての承認と確認で人の返答が届いていないと表示され、レビューは出力に書き込みの
記録がないと言い、最初の workflow stage の後、doctor は "Hooks have never executed"
と報告します。同じ engine で再起動しても何も変わりません。

- **Kiro CLI (V2) の配布物**（`--harness kiro-v2`、`.kiro/agents/aidlc.json`）:
  hook は Kiro CLI の v2 engine で動くため、`aidlc` agent を有効にして
  `kiro-cli --v2` で起動します（Kiro CLI 2.21.4 以降。それより古い場合は
  [Kiro CLI (V2) の前提条件](harnesses/kiro.md#kiro-cli-v2-prerequisites)を参照）。
  v3 は、AI-DLC が同梱した状態のファイルは実行しませんが、Kiro がアップグレードした後は
  実行します。Kiro CLI 2.37 以降は、Kiro CLI の設定で
  `chat.enableAutoAgentUpgrade` が `false` でない限り、v3 での起動時に自動でこれを
  行います（元のファイルは `<name>.json.bak` として残ります。
  [Kiro CLI (V2) の使い方](harnesses/kiro.md#kiro-cli-v2-usage)を参照）。別の agent を
  選んでいる場合は、`/agent` と入力して `aidlc` を選び、同じチャットで続けます。
  `aidlc` がその一覧にない場合（起動時に Kiro が `agent "aidlc" needs
  upgrading for this agent engine` と言う）は、ファイルがアップグレードされていない
  状態でセッションが v3 になっています。`/upgrade-agent` と入力して workspace の agent を
  選び、Kiro を終了してこのフォルダーで `kiro-cli --v3` を再び起動します。または、
  `aidlc config --harness kiro` で Kiro（下記）に切り替えます。あるいは、Kiro を終了し、
  このフォルダーで `kiro-cli --v2 --agent aidlc` として起動し直します。ACP クライアントからは
  `kiro-cli acp --agent-engine v2` を起動します。
- **Kiro の配布物**（`--harness kiro`、`.kiro/hooks/aidlc-*.json`）: hook は
  Kiro CLI の v3 engine でのみ動くため、`kiro-cli --v3` で起動します。Kiro CLI 2.33.0 は、
  engine をコマンドラインか自分の Kiro CLI 設定からのみ受け取ります。
  `.kiro/settings/cli.json` が同梱する `"chat.agentEngine": "v3"` は無視されます
  （`kiro-cli settings --workspace chat.agentEngine` も拒否されます）。これを読むのは
  Kiro CLI 2.24.1 から 2.32.x だけです。ACP クライアントは
  `kiro-cli acp --agent-engine v3` を起動する必要があります。さらに、`initialize`
  リクエストで `clientCapabilities._meta.kiro.hooks` を
  `{ enabled: true, v2: true }` と宣言する必要があります。両方の値がないと、v3 は
  hook を実行しません。

これらの挙動は Kiro CLI 2.21.1 で測定したもので、以降の Kiro CLI では変わる可能性が
あります。切り替えた後は、メッセージを送って `/aidlc --doctor` を実行してください。
Kiro CLI (V2) の配布物では、メッセージが最初の heartbeat を残すので、以降は doctor が
hook を確認できます。それまでは、このプロジェクトではまだ hook が動いていないと
警告します。

### GitHub Copilot の hook が動かない<a id="github-copilot-hooks-not-running"></a>

VS Code がプロジェクトの hook を実行するのは、**Chat: Use
Hooks** 設定（`chat.useHooks`）が on の信頼済み workspace だけで、組織はこの設定を
off にできます。`aidlc config` は、プロジェクトでこの設定がない場合、フォルダーの
`.vscode/settings.json` で on にします。フォルダーの値は、off のユーザー設定より
優先されます。Copilot CLI が hook を実行するのは、信頼したフォルダーだけです。
どちらも hook を飛ばしてもチャットには何も表示しないため、AI-DLC が伝えます。
あなたのメッセージで hook が 1 つも実行されなかった場合、agent は自分でフォルダー
設定を on にして 1 行を表示します。同じチャットで次のメッセージを送ってください。
新しいチャットや再読み込みは不要です。そのフォルダーで最初の Copilot チャットを
始める前は、doctor が "AIDLC
hooks have not run in this project yet" と警告しますが、チャットが始まるまでは
想定どおりです。

1. VS Code では、最初にフォルダーの作成者を信頼するか尋ねられるので、信頼します。
   組織が Chat: Use Hooks を off にしている場合、on に戻せるのは管理者だけです。
2. Copilot CLI では、尋ねられたらフォルダーを信頼します。ヘッドレスの `copilot -p`
   の実行は尋ねないため、そのフォルダーで一度 `copilot` を起動し、"Yes, and
   remember this folder for future sessions" を選びます。

フォルダーの信頼の詳細は [GitHub Copilot](harnesses/copilot.md) を参照してください。

### Codex CLI の hook が信頼されていない

Codex は、`/hooks` 画面で信頼した後にだけプロジェクトの hook を実行し、hook が
変わると再び尋ねます。Codex で `/hooks` と入力し、`t` を押してすべてを信頼してから
Esc を押し、同じチャットで続けてください。Codex の外からこれを代行することは
できません。

### opencode の plugin が読み込まれない

opencode が AI-DLC の plugin を読み込むのは、プロジェクトフォルダーで素の状態で
起動した場合だけです。`--pure` を付けた場合や、サブフォルダーからの起動では
読み込まれません。opencode を終了し、プロジェクトフォルダーで `opencode` だけで
起動し直してから、`/aidlc` と入力して続けてください。agent がこのステップを示して
あなたの依頼を止めた場合は、代わりに表示された
`/aidlc --request <id>` の行を入力してください。その依頼が一度だけ続行されます。

### Claude Code や Codex をプロジェクト内のフォルダーで起動した

どちらのツールも、`src/` のようなプロジェクト内のフォルダーから `/aidlc`（Codex では
`$aidlc`）を提供しますが、AI-DLC の hook は、ツールをプロジェクトフォルダー自体で
起動した場合にだけ動きます。Claude Code はそこではプロジェクトの hook を一切
実行せず、Codex はそのフォルダーから実行するため起動できません。どの設定も `/hooks`
の信頼も、これを変えられません。ツール自身のチャットの記録がそのようなフォルダーで
起動されたことを示す場合、agent は何も変更せず 1 行を表示します。ツールを終了し、
プロジェクトフォルダーで起動し直して、表示された `/aidlc --request <id>`
の行を入力すると、依頼が一度だけ続行されます。doctor も同じステップを示します。
チャットの開始場所を調べるために AI-DLC が読むのはその記録だけで、ほかの内容は
読みません。Claude Code では設定フォルダー（`CLAUDE_CONFIG_DIR`、なければ `~/.claude`）
の `sessions/<pid>.json`、Codex ではホーム（`CODEX_HOME`、なければ `~/.codex`）の
`sessions/` 配下にあるチャットのファイルの最初の行です。その記録がない場合は、
hook が動かないときの通常のステップが適用されます。

### Claude の managed policy がプロジェクトの hook をブロックする

`/hooks` が、hook はポリシーで制限されていると報告し、設定された hook が 0 件と表示する場合は、`/aidlc --doctor` を実行してください。Claude Code では、doctor は macOS の `/Library/Application Support/ClaudeCode/managed-settings.json`、Linux/WSL の `/etc/claude-code/managed-settings.json`、Windows の `%ProgramFiles%\ClaudeCode\managed-settings.json` と、続けて従来の `%PROGRAMDATA%\ClaudeCode\` の場所を読みます。各候補には、隣の `managed-settings.d/` ディレクトリにある JSON の断片もアルファベット順に含まれます。有効な最上位の `allowManagedHooksOnly: true` は、`.claude/settings.json` で宣言されたすべてのプロジェクト hook をブロックします。managed ファイルが別の場所にある場合は `AIDLC_MANAGED_SETTINGS_PATH` を設定してください。隣の断片ディレクトリも自動的に含まれます。

この managed 設定を解除できるのは Claude Code の管理者だけです。プロジェクトの hook を許可するよう依頼してください。

### git repository 外の Cursor プロジェクト<a id="cursor-project-outside-a-git-repository"></a>

Cursor が同じ計画の承認を何度も求める、またはあなたの選択が記録されなかったと言う場合は、`/aidlc --doctor` を実行してください。Cursor は git repository にないフォルダーではプロジェクトの hook を飛ばすことがあり、hook がないと承認は記録されません。doctor が "project is in a git repository" を失敗と判定した場合は、プロジェクトで `git init` を実行してから、Cursor を完全に再起動し、尋ねられたらフォルダーを信頼してください。`aidlc config --harness cursor` と copy インストーラーも、git repository 外のプロジェクトをセットアップするときに同じ助言を表示します。

### reviewer のツール呼び出しが拒否される（"This review cannot open ..."）

Unit ごとの Construction レビュー中、reviewer-scope hook は、dispatch された reviewer のツール呼び出しのうち、兄弟 unit の `construction/` パスに及ぶものを拒否します（stage-protocol-reviewer-unit.md の読み取り範囲の制限）。拒否メッセージは現在の unit を示し、reviewer を、渡されたファイルとその unit 自身のパスへ導きます。拒否のたびに `REVIEWER_SCOPE_BLOCKED` の監査行が記録されます。プロジェクトフォルダーのように、すべての unit のフォルダーを含むフォルダーから始まる検索や一覧が拒否された場合は、そのことを伝え、代わりに開始できるフォルダーを示します。AI-DLC の unit と無関係な `construction/` ディレクトリがあなた自身のソースツリーにある場合（そのため正当な reviewer の読み取りが拒否される場合）、`/aidlc config set guard.reviewer-scope off` で、取り組んでいる作業についてだけ reviewer の読み取り範囲チェックを下げられます（`GUARD_DISABLED` の監査行として記録され、次の作業では再び on になります）。`AIDLC_DISABLE_REVIEWER_SCOPE_HOOK=1` は、その読み取り範囲の強制をマシン全体で無効にします。どちらの場合も、文章で定めた制限は引き続き適用されます。どちらの設定も、claim 済みの team checkout が別の Unit の `construction/` サブツリーに書き込むことは許可しません。チャットでの一般的な依頼では読み取り範囲チェックは下がりません。上のスイッチを入力すれば、agent がそのための setter を実行します。scope を変えるだけでは、実行中の policy は下がりません。レビューが進行していないのに reviewer が拒否される場合は、古い dispatch 記録があります。`/aidlc --doctor` の hook-drop カウンター（`reviewer-scope.drops`）を確認し、`<record>/.aidlc-engine/reviewer-dispatch.json` があれば削除してください（6 時間より古い記録は無視され、自動で削除されます）。

`grep latency construction/U03-scoring/nfr.md | grep endpoint` のような通常のフィルターは、2 つ目の `grep` がパイプされたテキストを検索するため許可されます。ファイルをなおもたどるコマンドは、パイプがあっても除外されません。再帰的な `grep`、`rg --files`、`rg -f -` には、引き続き範囲内の検索ルート、または `rg` の場合は現在の unit に限定した glob が必要です。`-f` で指定するパターンファイルも範囲内でなければなりません。パス指定のないコマンドが `.` にフォールバックして拒否された場合、メッセージはそのルートが暗黙のものだと示します。

### sensor が発火しない

`/aidlc --status` の **Sensors** 行を確認してください。`classic` scope は Sensors が on です。intent の上書きや kill switch で Sensors が off になっていると、書き込み時の自動チェック、gate 開始時のチェック、修正のチェック、承認時の修正の予備チェックは実行されません。`/aidlc --sensors on` で、アクティブな intent を再び有効にします。`AIDLC_DISABLE_SENSORS=1` はその intent 設定より優先されます。自動チェックを再び許可するには、これ（と記録されたプロジェクトの bypass）を解除してください。すべての hook はインストールされたままで、自動 sensor が off でも、明示的な `aidlc engine sensor fire` は診断用に引き続き利用できます。

### statusline に不要なコスト表示が出る（または使用量追跡が気になる）<a id="statusline-shows-a-cost-segment-you-dont-want-or-usage-tracking-concerns"></a>

Claude Code では、stage ごとのトークン使用量とコストの追跡がデフォルトで on です。fold-usage hook が、transcript の使用量を git 管理外のローカル台帳（`aidlc/.aidlc-engine/sessions/usage-ledger.json`）に記録し、statusline は `↑<in> ↓<out> $<usd>` を追加し、完了の監査イベントにはコストの集計が含まれます。どこにも送信されません（metrics の送信は `AIDLC_METRICS_ENDPOINT` による別のオプトインです）。ローカルの追跡をすべて off にするには、`AIDLC_DISABLE_USAGE_TRACKING=1` を設定してください。台帳の更新が止まり、statusline の表示がなくなり、完了イベントに集計フィールドが追加されなくなります。既存の台帳はディスクに残ります。履歴も消したい場合は手動で削除してください。フラグを解除すると追跡が再開します。

**`$<usd>` の値はローカルの推定で、請求額ではありません。** 同梱の料金表にある**公開定価**で算出されます（[料金表と上書き](../../docs/reference/06-hooks-and-tools.md#rate-table-and-overrides)を参照）。記録された provider が Amazon Bedrock の場合（`CLAUDE_CODE_USE_BEDROCK=1`）、Bedrock の実際の請求額は、inference profile、リージョン、サービスティア、交渉価格やサブスクリプション価格に依存するため、推定は請求書と一致しない可能性があります。長い workflow のトークン量の大半は cache read で、割引された cache-read の単価で課金されるため、件数と推定は着実に増えます。これは実際の使用量で、水増しではありません。この数字は、個人の目安として扱ってください。

**推定を自分の単価で算出するには**、`AIDLC_MODEL_RATES` に、同梱の `.claude/tools/data/model-rates.json` と同じ形式の単価ファイルを設定してください（100 万トークンあたりの USD。モデルのバージョンごとに 1 キーなので、`opus-5-5` と `opus-5` は別の行です）。部分的なファイルは、指定したモデルだけを変更し、ほかは同梱のデフォルトのままです。単価は使用量の記録時に適用されるため、変更はその時点以降のターンに反映されます。台帳にすでにある合計は、記録時の単価のままです。

**プレゼン、画面共有、録画の際など、推定を表示したくない場合は、コスト表示を off にしてください。** git 管理外の `.claude/settings.local.json` に kill switch を追加します（削除されるのはトークン/コストの表示だけで、workflow に影響はありません）。

```json
{
  "env": {
    "AIDLC_DISABLE_USAGE_TRACKING": "1"
  }
}
```

### hook が設定されていない

hook は、harness の native の設定にプロジェクト全体で登録されます。Claude では、
`.claude/settings.json` に想定どおりの `hooks` イベントがあることを確認してください。
native プロジェクトでは、
`aidlc config --harness claude` を実行して同梱の登録を復元します。
あなた自身の hook のエントリーは保持されます。copy channel のプロジェクトでは、代わりに
`bun .claude/tools/aidlc.ts config --harness claude --from <the runtime/claude root you copied from>` を使います。
`--force` は不要です。登録を復元した場合はメモで知らせます。
フローを変える登録のイベント、matcher、コマンドが変わった場合や、同梱の hook が
配線されていない場合、doctor は失敗します。ほかの AI-DLC の登録のずれは警告に
なります。あなたが追加した hook はずれの警告を出しません。チームがそのファイルに
設定した status line は保持されます。AI-DLC 自身の status line はそこには同梱されません。
各自が `/aidlc --statusline on` で有効にします。
手動コピーの場合、修復には上の copy channel のコマンドを使います。
`runtime/<harness>/` のアーカイブをプロジェクトにもう一度コピーしないでください。
記録されたセットアップの回答と plugin の選択が置き換えられます。1 つの hook コマンドだけを
個別に修正しないでください。手動のアーカイブは Bun 形式で、native の `aidlc`
実行ファイルは必要ありません。

### hook がグローバルに無効（`disableAllHooks`）

Claude Code は、どの設定層の `"disableAllHooks": true` にも従います。enterprise の managed settings、`.claude/settings.local.json`、`.claude/settings.json`、`~/.claude/settings.json`（`CLAUDE_CONFIG_DIR` が設定されている場合はその下の `settings.json`）です。設定されると、ファイルが存在して正しく配線されていても、**すべての** hook が黙って飛ばされるため、workflow はあなたの返答を記録できません。`/aidlc --doctor` はこれを検出し、Claude Code の層の優先順位（優先度の高い `false` は低い `true` を抑える）に従って、原因の層を示した **Hooks enabled** 行を失敗にします。あなたのメッセージで hook が 1 つも実行されなかった場合、agent は作業の前に下の変更を自分で行い、Claude Code が先にあなたに確認します。

- 原因の層が**プロジェクトまたはユーザーのファイル**の場合は、このプロジェクトの `.claude/settings.local.json` で `"disableAllHooks": false` を設定します。このファイルはプロジェクトとユーザーのファイルより優先されるため、ユーザー設定を変えずに、いずれの無効化にも対応できます。同じチャットで有効になり、再起動も `/hooks` も不要です。
- 原因が最も優先度の高い層である **enterprise の managed settings** の場合、プロジェクトやユーザーのファイルでは上書きできません。Claude Code の管理者に、プロジェクトの hook の許可を依頼してください。
- **hook を off にする設定を付けて Claude Code を起動した**場合（例: `--settings '{"disableAllHooks": true}'`）も、プロジェクトのファイルでは上書きできず、doctor も検出できません。その設定なしで Claude Code を起動し直してください。
- **このフォルダーで Claude Code を開いている間に AI-DLC をセットアップした**場合、そのセッションは hook を読み込んでいません（native インストールでは hook が `aidlc` を呼びますが、開いているセッションはまだ見つけられません）。Claude Code を終了してこのフォルダーで起動し直し、agent が表示した行を入力してください。`/aidlc --request <id>` は止められた依頼を一度だけ続行し、`/aidlc` だけの場合は現在の作業の位置から続けます。

このチェックは、ディスク上の managed settings **ファイル**（Linux の `/etc/claude-code/managed-settings.json`、macOS の `/Library/Application Support/ClaudeCode/managed-settings.json`、現行の Windows の `%ProgramFiles%\ClaudeCode\managed-settings.json`。`%PROGRAMDATA%\ClaudeCode\` は従来の副次的な場所）と、隣の `managed-settings.d/` ディレクトリの JSON ファイル（アルファベット順）を読みます。Claude Code が対応するほかの managed チャネル（MDM、Windows レジストリ、リモート/サーバー管理のソース）は**調べません**。そのため、行が成功しても、チェックが読めた設定ファイルで解決後の値が `true` でないことを示すだけで、それらのチャネルに問題がないことは保証しません。managed ファイルが標準でないパスにある場合は、`AIDLC_MANAGED_SETTINGS_PATH=/path/to/managed-settings.json` でチェック対象を指定してください。そのファイルの隣の断片も含まれます。

### off にされた Kiro の hook<a id="a-kiro-hook-switched-off"></a>

Kiro IDE では、Agent Hooks パネルで任意のプロジェクト hook を off にでき、その場合 `.kiro/hooks/` のその hook のファイルに `"enabled": false` が書き込まれます。その状態で commit されたファイルは、すべての clone で hook を off にします。そのようなパネルのない Kiro CLI でも同様です。hook はほかに何の兆しもなく動かなくなります。`/aidlc --doctor` は、すべての AI-DLC の hook ファイルでこのフラグを読みます。`aidlc-guard-tool-call` が off だと、承認済みの計画、レビュー済みの作業、AI-DLC の record は保護されません。`aidlc-record-human-turn` が off だと、返答が記録されないため、承認は見えない回答を待ち続け、チャットで入力した `/aidlc` コマンドは直接実行されません。どちらの場合も、hook を示す行が失敗になります。`aidlc-continue-workflow` も同様で、これは Kiro が Stop hook によるブロックを許す環境（Kiro CLI v3。Kiro IDE は記録するだけ）で workflow を進め続けます。それ以外の AI-DLC の hook が off の場合は、何が失われるかを示す警告になります。Kiro IDE では Agent Hooks で hook を on に戻します。Kiro CLI では、doctor が示すファイルの `"enabled": false` を `true` に変えてから、Kiro を終了し、そのフォルダーで `kiro-cli --v3` を再び起動します。Kiro はセッション開始時に hook ファイルを読みます。次の AI-DLC のステップは、変更ごとに一度、作業の前の 1 行で同じことを伝えます。`aidlc-record-human-turn` が off の間、承認はフォルダーの信頼ではなくこの手順を伝えます。hook を自動で on に戻すものはありません。

---

## Kiro の読み取り拒否<a id="kiro-ide-read-denials"></a><a id="kiro-read-denials"></a>

### Kiro IDE または Kiro CLI v3 が .kiro/ 配下の読み取りをすべて拒否する（"deny fs_read matching"）

**症状**: stage、agent、protocol の読み取りがすべて拒否され、workflow が止まる。

```text
Tool call denied by user's permissions. Rule: deny fs_read matching ".kiro/" Source: ~/.config/git/ignore
```

Kiro CLI v3 では次のように表示されます。

```text
Blocked by a permission rule (deny fs_read matching ".kiro/"); the user did not reject it. Source: ~/.config/git/ignore.
```

[Kiro IDE と Kiro CLI v3 は](https://kiro.dev/docs/kiroignore/)、git のグローバルな
excludes ファイル（git repository 内）と `~/.kiro/settings/kiroignore` に自動的に
従います。Kiro CLI v3 はプロジェクトの `.kiroignore` も適用し、`.gitignore` は
適用しません。Kiro IDE では、workspace の ignore ファイルは、
`kiroAgent.agentIgnoreFiles` 設定で指定した場合にだけ適用されます（デフォルトには
`.gitignore` が含まれ、`[]` は workspace のソースを無効にします）。
Kiro は各 ignore ファイルを個別に評価します。プロジェクトの `!.kiro/` の否定は、
グローバルな `.kiro/` の rule を取り消しません。`git check-ignore` がそのパスを
無視されていないと報告する場合でも同じです。`permissions.yaml` の `fs_read` の
allow は拒否を解除**しません**。
[Kiro はスコープをまたいで deny を優先します](https://kiro.dev/docs/permissions/)。

`/aidlc --doctor` を実行してください。Kiro IDE または Kiro CLI v3 のインストール
（`.kiro/agents/aidlc-aidlc.md` がある）では、原因のソースを次のように報告します。

```text
Kiro ignore sources: <source>:<line> hides .kiro/
```

doctor は、engine が agent に `fs_read` で読ませるものを、engine 自身の一覧に
基づいて試します。コンパイル済み stage graph で `harness.json` が選択するすべての
stage について、stage ファイルと、conductor が inline で保持する persona と
knowledge（Standard と Minimal の depth では、directive の 8 KiB の
`inline_context_paths` の上限内）、さらに `stage-protocol.md` と
`stage-protocol-<name>.md` モジュール、各 skill の `SKILL.md` の隣のファイルです。
plugin は、どのように compose されたかにかかわらず含まれます。
`stage-definition.md` のような contributor 専用の protocol ファイルは読み込まれません。
`SKILL.md` ファイル、conductor の agent（`agents/aidlc-aidlc.md`）、
`aidlc-common/conductor.md`、`tools/`、`sensors/`、`hooks/`、`scopes/`、
`steering/` は、`fs_read` ではなく Kiro 自身か engine が読み込むため、
数えません。一部だけを隠す rule は、件数と影響する framework フォルダーとともに
報告されます。例:
`hides 11 of 110 framework files (.kiro/agents/)`。

グローバルなソースの一致は doctor を失敗にします。プロジェクトの `.gitignore` と
`.kiroignore` の一致は警告になります。doctor は、どの Kiro を使っているかを判別できず、
Kiro IDE でそれらの workspace ファイルを適用するかを決める IDE の設定も読めないためです。
警告は、それぞれがどこで適用されるかを示します。Kiro CLI v3 は `.kiroignore` を適用する
ため、そこでは `.kiroignore` の一致が読み取りを拒否します。`.gitignore` は
適用しません。

`<source>` は固定の名前で、`~/.config/git/ignore`（または
`$XDG_CONFIG_HOME/git/ignore`）、`core.excludesFile`（パスは
`git config --get core.excludesFile` で確認）、`~/.kiro/settings/kiroignore`、
`.gitignore`、`.kiroignore` のいずれかです。doctor の出力は agent が読むため、
doctor は ignore ファイルのパス、rule、git のエラー文を表示しません。

doctor が評価できないソースは `not evaluated` と警告し、その `fix:` の行が
進め方を示します。

- **`git is not available`**: `git` を PATH に追加して doctor を再実行します。
  それまでは、示されたファイルを手で確認してください。git のグローバルな excludes
  ファイルは、git が読む `core.excludesFile` で、優先度の高い順に、環境の
  コマンドスコープの設定（`GIT_CONFIG_COUNT` と `GIT_CONFIG_KEY_<n>` および
  `GIT_CONFIG_VALUE_<n>`、または `GIT_CONFIG_PARAMETERS`）、repository の config
  （`.git/config` と `.git/config.worktree`。`.git` がファイルである linked worktree や
  submodule では、その `gitdir:` の行が示す git ディレクトリと、その git
  ディレクトリの `commondir` ファイルが示すディレクトリ）、グローバルな git config
  （`~/.gitconfig`、`$XDG_CONFIG_HOME/git/config` または `~/.config/git/config`、
  または `GIT_CONFIG_GLOBAL` が示すファイル）、次にシステムの gitconfig
  （`GIT_CONFIG_SYSTEM` が示すファイル、なければ git インストールのシステムファイル。
  `/etc/gitconfig` や Git for Windows インストール下の `etc/gitconfig` など。
  `GIT_CONFIG_NOSYSTEM` が true の場合は飛ばす）の順です。各ファイルの
  `include.path` と、該当する `includeIf.<condition>.path` のエントリーを
  再帰的にたどってください。どれも設定していない場合、ファイルは
  `$XDG_CONFIG_HOME/git/ignore`、`XDG_CONFIG_HOME` が未設定なら
  `~/.config/git/ignore` です。
- **`git rev-parse exit <n>`** または **`git config exit <n>`**: ディスク上に
  repository があるのに、git がこのプロジェクトを拒否しています。理由はプロジェクトで
  `git status` を実行して確認します。dubious ownership の場合は、git が表示する
  `git config --global --add safe.directory` コマンドを実行します。その間は、
  プロジェクトの外（たとえばホームディレクトリ）で
  `git config --get core.excludesFile` を実行して git のグローバルな excludes
  ファイルを見つけ（出力がなければ `$XDG_CONFIG_HOME/git/ignore`、
  `XDG_CONFIG_HOME` が未設定なら `~/.config/git/ignore`）、確認します。
- **それ以外の理由**（git コマンドが `did not finish`（タイムアウト）など）:
  示されたファイルを手で確認してください。git のグローバルな excludes ファイルは、
  `git config --get core.excludesFile` が表示するものです。

shell で `GIT_CONFIG` が設定されている場合は、
`git config --get core.excludesFile` を実行する前に解除してください。たとえば
`env -u GIT_CONFIG git config --get core.excludesFile` とします（PowerShell では
先に `Remove-Item Env:GIT_CONFIG` を実行します）。`GIT_CONFIG` は `git config` だけを
別のファイルに向けるため、解除しないと、git が適用しないファイルをコマンドが
示してしまいます。doctor も同じように解除します。

示された行の rule を削除するか狭めてから、`/aidlc --doctor` を再実行してください。
repo ごとの個人的な ignore は、その repo の `.git/info/exclude` に置いてください。
git はこれに従い、Kiro は ignore のソースとして扱いません。別のファイルでの否定や
permissions の allow は、原因の rule を直す代わりにはなりません。

---

## 状態ファイルの問題

**症状**: orchestrator が状態の破損を報告する、または workflow が予期しない動きをする。

### 状態ファイルがない

状態ファイルは、Initialization の間、または `/aidlc` に scope を渡したときに作成されます。

- `/aidlc --status` を実行して、有効な workflow がないことを確認する
- `/aidlc` または `/aidlc <scope>` を実行して、新しい workflow を始める

### 状態ファイルが壊れた

`validate-state.ts` hook は、compaction のたびに 2 つの必須セクション（`## Stage Progress` と `## Current Status`）を確認します。修復する手順は次のとおりです。

1. `/aidlc --doctor` を実行し、報告された状態、graph、hook の問題に対処する
2. 生成された Stage Progress の行が古い場合は、状態の再同期を担う engine の経路を再実行する。`/aidlc` で workflow を開始または再開するか、`/aidlc --scope <scope>` で scope を変更して、コンパイル済みの graph と scope grid を再適用する
3. `.claude/knowledge/aidlc-shared/state-template.md` は、セクションとフィールドの取り決めとしてだけ使う。テンプレートから stage の行を手で復元しない
4. record を修復できない場合は、`/aidlc intent archive <name>` で退役させ（`aidlc/spaces/<space>/intents/` 配下の record dir は保持される）、`/aidlc` を実行して新しく始める

---

## dispatch された stage のタイムアウト

**症状**: dispatch された stage（Reverse Engineering、Practices Discovery、User Stories、Code Generation）が、エラーや途切れた出力を返す。

### 起きること

framework は、組み込みの再試行手順に従います。

1. コンテキストを減らしたプロンプトで**自動再試行**する
2. **再試行も失敗した場合**は、2 つの選択肢がある。
   - **Run inline** — stage をメインの会話で直接実行する（subagent の境界なし）
   - **Skip and revisit** — stage を未完了としてマークし、後で戻る

### 手動での復旧

`/aidlc` を再実行します。`[-]`（進行中）の状態を検出して stage を続けます。最初から実行し直したい場合は redo と伝えます。何が失敗したかを理解するには、`audit/` の shard のエラーエントリーを確認してください。

---

## 承認ゲートで止まる

**症状**: workflow が承認ゲートであなたの返答を待っている。

### 進め方

尋ねられたら返答を入力してください。選択肢は次のとおりです。

- **Approve** — 次の stage へ進む
- **Request Changes** — 修正のためのフィードバックを伝える

Kiro IDE で、すでに返答したのに workflow が待ち続ける場合は、
[Kiro IDE の hook が動かない](#kiro-ide-hooks-not-running)を参照してください。Kiro CLI の場合は、
[Kiro CLI の hook が動かない](#kiro-cli-hooks-not-running)を参照してください。

### 修正の繰り返しを抜ける手段

同じ stage で 3 回の修正サイクルを経ると、3 つ目の選択肢 **Accept as-is** が現れます。これは stage を現状のまま承認して先に進みます。AI-DLC は回数を作業の記録に保持するので、停止して再開した後や、新しいチャットで続けた後も、この選択肢は表示されます。

### stage を飛ばす

`/aidlc --stage <target>` を使って別の stage にジャンプします。間の stage は、状態ファイルで `[S]`（skipped）になります。

### レビュー済みの文書にさらに変更が必要

最終レビューがすでにその文書を対象にしている場合、レビューが黙って別の内容を
認証することがないよう、直接の編集はブロックされます。

- stage が進行中か承認待ちの間は、変更内容を説明して **Request Changes** を
  選びます。この判断は、gate が開く前でも記録できます。
- stage が `[R]` の間は、`/aidlc --stage <slug>` でやり直します。
- stage が `[x]` になった後は、レビュー済みのソースの状態を復元するか、
  `/aidlc --stage <slug>` で戻ってやり直します。

workspace のソースだけが変わり、1 回だけの復旧レビューがまだ利用できる場合は、
古い Review セクションを置き換える前に、その復旧の依頼を開始してください。
保留中の依頼は、古くなった状態が続く間、その stage または Unit への書き込みだけを
一時的に許可します。レビュー済みの workspace のソースを復元する、判定を記録する、
別のセッションを開始/再開すると、凍結が再び有効になります。出力文書のバイトを
復元しても、監査に記録された artifact の古さは解消されません。セッションを再起動した
後は、Review セクションを置き換える前に、同じ保留中の依頼を再試行してください。
対応する判定が記録されるまで、gate は閉じたままです。

### 無視される出力を含むため、ディレクトリの source manifest が拒否される

**症状**: `src/` のようなディレクトリの claim が、ビルド後に
`contains ignored application source "src/main.js.map"` と返す。

Git の ignore rule だけでは、ファイルはレビューのソース境界から外れません。
その境界の外にあるべき生成物は、repo ルートの `.aidlc-source-paths.json` の
`exclude` に正確なパス（またはその出力ディレクトリ）を追加し（例:
`{"version":1,"exclude":["src/main.js.map"]}`）、レビューを再試行してください。
ディレクトリの claim は、その隣のソースを引き続き対象にできます。登録された `paths`
のエントリーは `exclude` より優先され、境界内に残るほかの無視ファイルは引き続き
拒否されます。完全なファイル指定の claim は、引き続き受け入れ可能なソースを示す
必要があります。除外しても、無視される出力がレビューの証拠になるわけではありません。

### Git が無視しているため、source manifest の完全なファイル指定が拒否される

**症状**: `source-manifest.json` にすでに列挙された完全なファイル指定が、
`is ignored by Git and cannot be source-review evidence` と返す。

無視されたファイルの完全な指定は、HEAD がすでに追跡しているか、ソースとして
明示的に登録されている場合に受け入れられます。Git の index に追加するだけ
（force-add を含む）や、jj で追跡するだけでは、HEAD に含まれることになりません。
レビュー対象のソースにするつもりのファイルは、そのソース repository のルートの
`.aidlc-source-paths.json` に、`{"version":1,"paths":["src/runtime.js"]}` の
ような登録をマージしてから、レビューを再試行してください。既存のエントリーは
残します。登録されたパスは `exclude` より優先されます。
`node_modules/` や sensor のキャッシュのように、AI-DLC がソースとして扱わない
フォルダー内のファイルは登録できません。代わりに、完全指定の claim から外して
ください。

ソースでない出力は、完全指定の claim から外し、ソースとして登録する代わりに、
レジストリの `exclude` の一覧を使ってソース境界の外に置いてください。`/` で終わる
ディレクトリの claim には、無視される配下を確認する別のチェックがあります。
完全指定のファイルの受け入れは、そのチェックを変えません。

### どの Unit も対象にしていないファイルが変わり、Code Generation を完了できない

**症状**: Code Generation の承認が "N changes made during Code
Generation that no Unit's review covers (...)" と返す。

stage の間に、どの Unit の source manifest にも載っていないものが workspace で
変わりました。この行は 3 つの解決方法を示し、アシスタントは適したものを選びます。
変更した Unit がそのパスを列挙して、もう一度レビューを受ける。意図していない変更は
取り消す。ソースでないパス（repo 内に書かれるツールのキャッシュ、ビルド出力、
このプロジェクトのコードではないネストした repository）は、
`.aidlc-source-paths.json`（記録された repo や checkout の場合は、それぞれの
フォルダー内のファイル）の `exclude` に指定して、ソースチェックの対象外にする。
exclude は、追加のレビューなしで直ちに有効です。行を削除すると、パスは対象に
戻ります。プロジェクトの `.gitignore` がすでに無視するパスは数えられません。
このフォルダーで開いている別の作業が、自身の Unit の source manifest に列挙している
ファイル（ここで自分の作業をビルドしている別のチャット）や、列挙されたフォルダー配下の
ものも数えられません。それは別の作業の変更で、そちらのチェックが対象にします。
また、pull した後で、あなたの branch が追跡するリモート branch の内容と完全に同じ
ファイル（チームメイトの commit や、すでに push された変更。ビルド自身のものも含む）は、
この作業での誰の変更でもありません。あなたのマシンにしかない変更は引き続き
数えられます。
完了させない作業をアーカイブすると（`/aidlc intent archive <name>`）、その claim は
終了します。Guard Policy が relaxed か off の場合は、変更は保持され、代わりに一度だけ
伝えられます。

Unit のない計画では、同じ変更に対して "the project source
changed after <reviewer> reviewed it"（1 回だけの復旧レビューを使用済みの場合は
"changed again after the one recovery review"）と返り、続けて何が変わったかと、
ソースでないパスの同じ解決方法が示されます。この場合も exclude は、追加のレビューなしで
直ちに有効です。

### 同じ計画の Plan Approval を 2 回尋ねられる

**症状**: Code Generation が、すでに承認した計画の Plan Approval の質問をもう一度
提示する。

Plan Approval は、計画、unit テストの指示、Testing Contract の内容、対象、
現在の stage の試行に結び付きます。`/aidlc` の再実行、セッションの再起動や
コンテキストの compaction、Stop hook の確認、`/aidlc --status` では、
再び開かれません。計画のチェックボックスにチェックを入れても再び開かれず、
レビューの記録が計画に触れることもありません。

同じ対象と試行で、計画、テストの指示、Testing Contract の編集が承認を再び開くのは、
Guard Policy が `strict` の場合だけです。`relaxed` や `off` では、更新した内容で
作業が続き、元の承認記録はそのまま残ります。あなたがその編集を承認したとは
扱いません。`/aidlc --status` の `Guard Policy:` の行が有効な設定を示します。
計画をもう一度確認したいと依頼することもできます。

計画について何も尋ねられずに code generation が始まる場合は、この作業では plan
approval が off です。status はその由来を示します。例:
`Plan Approval: off (from scope poc)`。各計画を示す行は、いつでも内容の確認を
依頼できると伝えます。すべての計画について尋ねるよう依頼することもできます。
[Plan approval](13-customization.md#plan-approval) を参照してください。

Testing Posture、scope、test strategy、プロジェクトの種類の変更も、同じ intent、
対象、試行の中では同じ規則に従います。必要に応じて現在の contract と指示を
更新してください。fence を下げていれば、それらの入力が変わったことだけを理由に
再び承認を尋ねることなく、実行を継続できます。

もう一度尋ねられた場合は、何が変わり、どの規則が適用されるかを確認してください。

- plan-approval fence が on の状態での、計画の内容や埋め込まれた Testing Contract
  （チェックを入れた task の印と、review record の導入前に記録されたレビューが残した
  末尾の `## Review` セクションを除く）
- unit テストの指示の内容（1 バイトでも）。指示は developer にそのまま全部渡される
  ため、バイト単位で結び付いており、承認後にセクションを追記すると、plan-approval
  fence が on なら承認が再び開かれる
- plan-approval fence が on の状態での、Testing Posture、scope、test strategy、
  プロジェクトの種類（learnings のステップで残すテストの practice のように、ビルドの
  レビュー後に行った Testing Posture の変更は、次の計画から適用され、そのビルドの
  承認は再び開かれない）
- アクティブな intent、Unit、stage の対象
- stage の試行: 後方へのジャンプ、Request Changes、gate での却下、workflow の
  やり直し

質問は、何についてのものかを示します。承認後にほかのコードが変わった場合
（`git pull` や別の Unit の取り込み）は、再び尋ねられません。ビルドは続き、
どのファイルが変わったかが知らされます。例外は、`strict` で Unit を並行して
ビルドする場合です。承認後の変更（あなたの編集や commit、`git pull`）があると、
Unit をセットアップする前にもう一度尋ね、変更を取り消すか Guard Policy を
`relaxed` にするまで、次の Unit の取り込みを止めます
（[Guard Policy](13-customization.md#guard-policy) を参照）。あなたの回答とビルドの
間に起きることでも、再び尋ねることはありません。長いチャットのコンテキストの
compaction、作業の park と再開、先に出てくる別の質問などです。先にもう一度
確認したい場合は、これらの直後でも "review the plan" と伝えてください。さらに
ビルドする前に、計画が承認のために再び表示されます。

### Plan Approval が記録されない

**症状**: Plan Approval の質問に答えたのに、AI-DLC が再び表示する。

回答は、この作業でその質問を表示したチャットであれば、どこからでも、自分の言葉
（"1"、"approve"、"looks good"、"rename the
handler"）で有効です。agent はあなたの選択を、あなたの言葉を添えて記録します。
新しいチャットでは、まずそこで質問が一度表示され、そこでの選択が記録されます。
それ以外で質問が戻ってくるのは、agent が選択を記録できなかった場合だけです。
多くは、質問が表示される前に返答が届いた場合か、harness が返答を AI-DLC に
渡さなかったチャットです。表示された質問に答えてください。繰り返し戻ってくる
場合は、`/aidlc --doctor` を実行してください。プロンプトの hook が動かない
harness は、返答を記録できません。質問の回答待ちの間に長いチャットが
コンテキストを compaction しても、質問は開いたままなので、回答は有効です。

AI-DLC が、プロジェクトのファイルをすべて読めない、または workspace のソースを
結び付けられない（ループするリンク、大きすぎて読めないツリー、プロジェクト外の
ソースパス）と言う場合、その後の動きは設定によります。Guard Policy が strict で
plan approval が on の場合、ビルドの開始点を示せないため、計画はまだ承認できません。
それ以外の場合は、計画の質問は通常どおり尋ねられ（plan approval が off なら、計画は
書かれたとおりにビルドされます）、プロジェクトのファイルを確認せずにビルドが始まり、
その旨を 1 行で伝えます。ファイルを確認させるには、メッセージが示すソース境界を
修復し（原因のパスを `.aidlc-source-paths.json` の除外一覧に追加する。形式は
`{"version":1,"exclude":["<path>"]}`。除外ディレクトリ配下の実際のソースは paths の
一覧で宣言するか、壊れた symlink を削除する）、`/aidlc`
（Codex では `$aidlc`）を実行してください。`/aidlc --doctor` には
"Workspace source boundary binds" のチェックがあり、失敗しているパスと、
どの対処が該当するかを示します。

プロジェクト内に置いた有効な Git checkout は、linked worktree 経由を含め、jj と
object store を共有できます。古い AI-DLC のインストールが、Git が jj 作成の pack
から読める commit に対して "no resolvable HEAD commit" と報告する場合は、AI-DLC を
更新し、プロジェクトのインストールを refresh してください。repository の repack や
jj の設定変更は不要です。実際に欠落している、または読めない HEAD object は、
引き続き修復が必要です。

計画の `## Testing Contract` ブロックは AI-DLC のものです。計画の承認を尋ねる前に、ブロックが欠けている、壊れている、古い場合は、AI-DLC が計画に書き込みます。それでも計画の Testing Contract が拒否される場合、メッセージは 3 つの原因の
いずれかを示します。ブロックがない、有効な JSON でない、render 後に変わった、です。
修復方法は 3 つとも同じで、`render` を再実行して `## Testing Contract` セクション
全体を置き換えます。ブロックが変わる原因は、通常、shell コマンドがファイルを
書き換えて文字を再エンコードしたことです（例: PowerShell の
`Set-Content`）。artifact は代わりにファイル編集ツールで編集します。あなた自身の
編集でブロックが壊れた場合は、アシスタントが修復し、編集後の計画をビルドするかを
一度尋ねます。

**従来の Kiro IDE ウィンドウ。** 入力されたテキストを AI-DLC に渡さない Kiro IDE の
ビルドでは、記録された decision と answer の古いステップを通じて、picker だけで計画を
承認します。この場合、回答は、回答したチャットセッションに結び付きます。プロジェクトの
ファイルを確認できない場合でも、それを選ぶか伝えることで、そのまま計画をビルドするよう
アシスタントに依頼でき、ファイルの確認なしのあなたの承認として記録されます。
Kiro IDE を更新すると、任意のチャットから自分の言葉で回答したり、ファイルを編集したり
できるようになります。

---

## Bolt の試行が退避された — ファイルを取り戻す<a id="a-bolt-attempt-was-set-aside-getting-the-files-back"></a>

レビュー済みのファイルが再び変わり、許可された 1 回の再レビューをすでに使っていた
場合、復旧処理は試行を退避することがあります。復旧の abort の `--discard` は、
古い checkout と branch を削除する前に、追跡ファイルと無視されていない未追跡ファイル
（checkout がすでにない場合は、残った branch の先端）と、レビュー済みのソース ref を
ローカルの Git に保存します。これにより新しい試行を始められます。
`--discard` なしの通常の Abort は checkout をそのまま残し、
`parked_ref: null` を返し、`parked_stamp`、`parked_mode`、`parked_repo`、
`restore_operation`、`restore_hint`、`restore_hint_error`、`parked_excludes` はありません。
discard の後、アシスタントは試行を退避した理由を伝え、表示用の hint を作れたか
どうかにかかわらず、`restore_operation` がある場合にだけ復元を提案します。
成功した abort はすべて `reason: "aborted"` を保持し、指定された
`--reason` の文章を追加の `abort_reason` フィールドに返します。試行が park された場合、
結果には保存した記述子
`parked_ref`、`parked_stamp`、`parked_mode`（`snapshot`、`branch-tip`、
`evidence-only`）、`parked_repo`（プロジェクトルートなら `null`、それ以外は
兄弟 repository の名前）が含まれます。

ファイルが保存されている場合は、復元を依頼してください。アシスタントは、保存結果の
`restore_operation` を使います。stamp が分かっている場合、route は `worktree`、args は
`["restore", "--slug", slug, "--parked", stamp, "--repo", repo ?? ".", "--intent", recordDirName, "--space", space]`
です。末尾の selector は、所有する intent を固定します。インストール済みの
`{{INVOKE}} engine worktree <args...>` の route を、列挙した各 arg をそのまま別々の argv
引数として呼び出し、shell コマンドとして結合することはありません。`restore_hint` は
人向けの表示用テキストだけで、アシスタントの実行入力ではありません。メインの
プロジェクト checkout から実行する、同等の手動コマンドは次のとおりです。

```bash
aidlc engine worktree restore --slug <slug> --parked <stamp> --repo <name|.> --intent <record-dir-name> --space <space>
```

この操作には、兄弟 repository では常に `--repo <name>`、ルートでは `--repo .` が
含まれます。任意の表示用 hint は、選択した shell 向けに安全に整形されます。
native インストールは上の接頭辞を使い、Bun ベースの copy インストールは
`bun .claude/tools/aidlc-worktree.ts` を使います（harness ディレクトリは置き換えて
ください）。安全な整形に失敗した場合、たとえば harness ディレクトリが
無効な場合、結果は `restore_hint` を省き、理由を `restore_hint_error` に示します。
型付きの操作は引き続き利用できます。これは evidence だけが保存されたことを意味せず、
復元の提案を取り下げるものでもありません。

操作の正確な stamp、repository、所有 intent の selector を省かないでください。
`--parked` がないと、restore は最新の保存 head を選びます。手動で呼び出す場合、
1 つの repository にしかない正確な stamp は、汎用の slug の曖昧さより先にそれを
選びます。それでも選択が曖昧な場合は、doctor の示す正確な操作を、`--repo <name>`、
またはプロジェクトルートなら `--repo .` を付けて使ってください。

保存された namespace は分かるが、その discard の記述子が利用できない場合、
フォールバックは `parked_ref` を保持し、stamp が厳密にパースできる場合にだけ
namespace から `parked_stamp` を導出します。それ以外の場合 `parked_stamp` は `null` です。
repository、保存モード、最新の試行の選択を推測する代わりに、`parked_mode: null` と
`parked_repo: null` を報告し、
`restore_operation`、`restore_hint`、`restore_hint_error`、`parked_excludes` を省きます。
代わりに `recovery_hint` が、doctor を実行して退避した試行と正確な復元コマンドを
一覧表示するように求めます。この hint は平易な案内で、実行できる操作ではありません。
アシスタントは、フォールバックだけを根拠に、どのファイルが保存されたかを述べたり、
復元を提案したりしてはいけません。namespace が保存されなかった場合、`parked_ref` は
`null` で、`parked_stamp`、`parked_mode`、`parked_repo`、`restore_operation`、`restore_hint`、
`restore_hint_error`、`parked_excludes`、`recovery_hint` はありません。

レビューの evidence だけが残っていた場合、discard は `parked_mode: "evidence-only"`
と `parked_commit: "-"` を報告します。abort は ref、stamp、mode、repository を保持しますが、
`restore_operation`、`restore_hint`、`restore_hint_error`、
`parked_excludes` を省きます。アシスタントは "Nothing of its
working files remained to save; only its review evidence was kept."（保存できる作業
ファイルは残っておらず、レビューの evidence だけを保持した）と伝え、復元は
提案しません。その試行を restore で選ぶと、`--raw` を付けても
`no restorable files were parked for <slug> <stamp>; only review evidence was kept` で拒否されます。

復元に成功したら、返された `worktree_path` を開いてください。通常は
`.aidlc/restored/bolt-<id8>_<slug>-<stamp>` です（アップグレード前の試行では、記録された
従来の名前）。これは新しい実行中の試行とは別のものです。ファイルを復元しても、古い試行は
再開されず、そのレビューが現行になることもありません。
これはローカルの復旧で、リモートのバックアップではありません。古い checkout がすでに
なかった場合は、残った branch の先端とレビューの evidence だけが保存でき、branch も
なかった場合は、レビューの evidence だけが残る可能性があります。

**制限は `parked_mode` によって異なります。** snapshot は
`parked_excludes: ["ignored files", "eol/text=auto normalization"]` を報告します。無視されている
未追跡ファイルは保存されず（追跡ファイルは含まれます）、保存時の正規化で改行コードが
変わることがあります。正規化されたバイトは、`--raw` を使っても復元できません。
branch tip は代わりに
`["uncommitted files (no working tree existed)"]` を報告し、アシスタントは
"I kept its committed work; there were no uncommitted files to save."（commit 済みの
作業は保持した。保存する未 commit のファイルはなかった）と伝えます。
snapshot は保存した blob を直接復元し、branch tip は `--raw` を指定しない限り、
通常の checkout の変換を使います。
filter の失敗と raw 復旧の詳細は、[restore コマンドのリファレンス](12-cli-commands.md#aidlc-engine-worktree-restore-recover-files-from-a-set-aside-attempt)を
参照してください。

保存した試行を探すには `/aidlc --doctor`（または `aidlc doctor`）を実行してください。
情報提供の **Parked attempts** セクションは、slug、stamp、経過日数、mode、復元済み
checkout の有無、正確な `--parked <stamp>` と明示的な `--repo <name>` または
`--repo .` の args を持つ型付きの復旧操作を、所有する `--intent` と `--space` の
selector とともに一覧表示します。すべての JSON エントリーに
`purge_operation` があり、`restore_operation` があるのは復元可能なエントリーだけです。
それぞれ route は `worktree` で、args はそのまま argv として渡し、shell コマンドの
文字列にはしません。任意の `restore_command` と `purge_command` は、人向けの安全な
表示用テキストです。整形に失敗した場合は、該当するコマンドを省き、操作は残したまま、
`restore_command_error` または `purge_command_error` が理由を説明します。evidence-only の
エントリーには、purge の操作と、そのコマンドまたはエラーのフィールドしかありません。
ありえない日付や時刻のエントリーは、JSON では `age_days: null`、人向けの出力では
`unknown` になります。保存された試行は、警告でも失敗でもありません。

doctor は、namespace 付きの試行は intent のレジストリ UUID から、従来の試行は
`WORKTREE_DISCARDED` の正確な `Parked ref` の来歴から解決します。
所有者が不明または曖昧なもの、帰属先のない従来の park は一覧に出ません。
不要になったら、まず復元済みの checkout を削除してから、次を実行します。

```bash
aidlc engine worktree purge --slug <slug> --parked <stamp> --repo <name|.> --intent <record-dir-name> --space <space>
aidlc engine worktree purge --slug <slug> --older-than 30 --repo <name|.> --intent <record-dir-name> --space <space>
```

stamp の selector をどちらも指定しない purge は、選択した intent の Bolt の保存
stamp をすべて削除します。
`--older-than` は 0 以上の有限の日数を受け付け、`-N` の接尾辞を無視した UTC の
stamp の時刻が、厳密にそれより古いものを選びます。厳密な暦パーサーは、ありえない
日付や時刻を正規化せずに拒否します。経過日数で絞る purge は、パースできない
stamp を保持し、`skipped_unparseable` に報告します。この JSON 配列は常に存在し、
該当がなければ空です。正確な stamp の指定や全 stamp の purge は、パースできない
stamp も削除できます。`--older-than` は `--parked` と併用できません。選択した復元済み
checkout が存在する間は、移動されていても purge は拒否されます。実行中の Bolt の
checkout を削除することはありません。copy インストールでは、同じ Bun ツールの接頭辞を
使ってください。[purge のリファレンス](12-cli-commands.md#aidlc-engine-worktree-purge-remove-recovery-refs)を参照してください。

restore と purge は、何かを選択または変更する前に、未知や重複のフラグを拒否します。
コマンドリファレンスにあるフラグだけを使ってください。復旧の selector と doctor は、
プロジェクトルート（`.`）と、同じ slug の `WORKTREE_CREATED` または
`WORKTREE_DISCARDED` の監査の `Repo` フィールドに記録された有効な Git repository を、
その兄弟の名前が symlink であっても受け付けます。framework は、試行の worktree や
park を記録した場所を正確に復旧できます。この許可は slug の範囲に限られ、ほかの
slug の記録がこの slug の repository の集合を広げることはありません。現在や過去の
intent の repo 一覧に含まれるだけでは、symlink は許可されません。
intent の一覧の候補と、記録のない発見された兄弟は、正規パスが正規の workspace
ルート直下に収まる、実際の直接の子ディレクトリでなければなりません
（`isWorkspaceRepoDir`）。同じ slug の監査の来歴がない任意のパスや symlink の
別名は拒否されます。これらの復旧の selector は、実行中の create/discard コマンドや、
必須の人の同意を変えません。

---

## コンテキストの compaction

**症状**: Claude Code が以前の会話コンテキストを要約した。セッションが直近の議論を「忘れた」ように感じられる。

### 保持されるもの

record dir のすべての artifact、`aidlc-state.md`、`audit/` の shard は、ディスクに残ります。失われるのは、メモリ上の会話コンテキストと、まだファイルに書かれていない途中の作業だけです。

### 復旧する方法

compaction の後に `/aidlc` を実行してください。framework は次のことを行います。

1. `aidlc-state.md` を読み、workflow の位置を読み込む
2. 作業が止まった箇所から続ける

進行中だった stage をもう一度実行させるには、"redo this stage" と伝えてください。

### compaction の後にビルドが止まる

**症状**（GitHub Copilot）: コードの計画を承認してビルドが始まったが、チャットが compaction された後、アシスタントが試みるすべてのビルドのステップが拒否される。

承認、workflow の状態、すでに書かれたすべてのファイルは保持されています。チャットから失われたのは、アシスタントがまだファイルに書いていなかったものだけです。compaction の後、アシスタントは何かをビルドする前に、自分のステップを読み直す必要があります。アシスタントは `next` を単独のコマンドとして実行し、これは承認済みのビルドを、あなたに再び尋ねることなくそのまま返します。チャットには、次に受け取るツールの結果とともに workflow の contract と現在の位置も渡されるので、発行するコマンドはフラグと名前を保ちます。その `next` が実行されるまで、`/aidlc --doctor` はステップを古いと表示し、時刻と理由（チャットが compaction されたか、ステップの発行後に workflow の状態が変わった。分かる場合は何が変わったかも示す）を伝えます。

---

## 監査ログが大きくなりすぎる<a id="audit-log-growing-too-large"></a>

**症状**: 長いプロジェクトで、この clone の監査 shard が数千行になった。

長いプロジェクトの shard が大きいのは設計どおりです。そのままにしてください。engine は、どの stage を承認し、どの Unit を完了したかを知るために `audit/` のすべての shard を読むため、いずれかを `audit/` の外へ移すと、その作業は未完了とみなされ、engine は再び配ります。（PreToolUse の guard は、agent のファイルツールや shell ツールによる `audit/` への書き込みを拒否します。）

### Git に関する考慮点

`audit/` の shard は commit します（gitignore しません）。[commit するものと gitignore するもの](14-artifacts-reference.md#what-to-commit-vs-gitignore)を参照してください。各 clone は自分の `<host>-<clone>.md` shard を書くため、同時の追記で merge の衝突は起きません。

### 移動、コピー、同期されたプロジェクト

`aidlc/.aidlc-engine/clone-id` は、この clone の token と、最初に使われたホスト名を記録するため、マシンの名前が変わったり、フォルダーが別のラップトップにコピーや同期されたりしても、shard の名前は変わりません。作業は 1 つの shard で続きます。新しい `git clone` は、独自の token と shard を持ちます。1 つのフォルダーの 2 つのコピーは 1 つの clone なので、2 人（または 2 台のラップトップ）が同時に作業する場合は、それぞれに `git clone` を用意してください。同期ツールが `<host>-<clone> 2.md` のような競合コピーを残した場合、AI-DLC は元と共通する行を一度だけ読むので、完了した作業は引き続き数えられ、コピーはそのままで構いません。チームの Unit 所有では、Unit の取り込みは、コピーを含め、想定外のファイルがあると引き続き停止し、ファイル名を示します（`Unit landing requires a clean source worktree; commit or stash: ...`）。

以前のリリースで、そのようなコピーがすでにプロジェクトにある状態で作業を続けていた場合、アップグレード後に、コピーがあった間に完了した Unit がもう一度配られることがあります（コピーより前に完了した Unit は再び数えられます）。何も削除されません。Unit のファイルは残っているので、ほとんどの stage では、もう一度完了させても記録されるだけです。Code Generation の Unit は、計画の承認をもう一度求め、branch にすでにあるコードからビルドし直すことがあります。これは一度だけで繰り返されず、予定されている後続の対応でそれもなくなります。

限定的なケースが 1 つあります。自身の worktree でビルドされた Code Generation の Unit が、完了したがまだ merge されていない状態でアップグレードした場合です。再ビルドすると、`Worktree directory already exists` か `resume requires the completed, merged prior Bolt` で停止します。`aidlc engine worktree discard --slug <unit>` を実行してください。以前の試行のファイルを退避してから、その worktree を削除します。次の `/aidlc` で Unit が再びビルドされ、`aidlc engine worktree restore --slug <unit>` は、必要なときに以前のファイルを別の checkout に戻します。

---

## 残された lock ファイル<a id="lock-files-left-behind"></a>

**症状**: hook が短時間ハングしてから処理を飛ばすように見える。以降の監査エントリーが書かれない。

監査 hook は、同時書き込みを防ぐために `mkdir` ベースの lock（`lib.ts` による）を使います。hook が中断されると、lock ディレクトリが残ることがあります。lock ファイルはシステムの一時ディレクトリ（`os.tmpdir()`。通常 macOS/Linux では `/tmp/`、Windows では `%TEMP%`）に作成されます。

### 古い lock を探す

```bash
# macOS / Linux
ls -la /tmp/.aidlc-*

# Windows (PowerShell)
Get-ChildItem $env:TEMP -Filter ".aidlc-*"
```

lock ディレクトリは、システムの一時ディレクトリ内の `.aidlc-audit-<hash>.lock` と `.aidlc-subagent-<hash>.lock` という名前です。

### 古い lock を解除する

まず `/aidlc --doctor` を実行してください。自動で解除するのは、停止が証明できる
generation、作成の generation が一致しなくなった再利用 PID、所有者の記録が完了
しなかった古い lock（欠落、空、途切れ）だけです。一致する、または不明な実行中の
generation、有効な所有者を示さない記録、読めない記録は、報告されますが削除
されません。

手動で後片付けする前に、影響する lock を使うすべての AI-DLC プロセスを停止し、
所有者とプロジェクトが静止していることを確認して、診断の証拠を保存してください。
示された lock だけを調査し、lock ディレクトリを一括削除しないでください。
lock と、所有者を記録したその `.reap` 復旧 gate は一時的なもので、必要に応じて
作り直されます。`.gate-mutex` ファイルは永続的な advisory lock の起点で、一時
ディレクトリに空のまま残ることがあります。空のファイルは、古い所有者がある証拠では
ありません。プロジェクトの transaction lock には、[上の所有の確認](#transaction-lock-ownership)を
使います。

---

## statusline の問題

### workflow が有効なのに "ready" と表示される

statusline は、`aidlc-state.md` の `**Lifecycle Phase**` フィールドを読みます。そのフィールドがないか空の場合は、`[AIDLC] ready` にフォールバックします。

**対処:** `/aidlc --doctor` を実行して、状態ファイルの整合性を確認します。`## Current Status` セクションに `**Lifecycle Phase**` のエントリーがあることを確認してください。

### 古いデータが表示される

想定どおりの挙動です。statusline は、状態ファイルが次に書かれたとき（通常は stage の遷移時）に更新されます。

### まったく表示されない

1. AI-DLC の status line は、セットアップで選んだか、有効にした場合にだけ表示されます。
   `/aidlc --statusline on`（Codex では `$aidlc --statusline on`）を実行します。Claude
   Code では、自分の `.claude/settings.local.json` に書き込まれます。組織の managed
   settings が選ぶ status line は、引き続き優先されます。
2. `aidlc doctor` を実行し、報告された native コマンドやホストの配線を修復します。
3. copy インストールでは、Bun がホストプロセスの PATH にあることを確認します。
4. 状態ファイルがない場合、`[AIDLC] ready` が想定どおりの出力です。

---

## `--doctor` を使う

`--doctor` utility コマンドは、セットアップを検証します。何かおかしいと感じたら実行してください。

```
/aidlc --doctor
```

確認する項目は次のとおりです。前提条件（`bun`）、hook の可用性（`settings.json` が配線するすべての framework hook が `.claude/hooks/` に存在する必要があり、配線されているが欠けている hook は明確に失敗する。AI-DLC でない有効なカスタム `statusLine` は、配線されていない `aidlc-statusline.ts` を意図的に免除する）、hook がグローバルに無効化されていないこと（Claude Code のいずれかの設定層で解決された `disableAllHooks: true` は明確に失敗する）、managed のプロジェクト hook ポリシー（`allowManagedHooksOnly: true`）、プロジェクト構造（`settings.json`）、workspace shell の準備状態（`.claude/` + `aidlc/spaces/default/memory/`）、状態と監査の整合性（workflow の Status と記録された `WORKFLOW_COMPLETED`、および Stage Progress の各チェックボックスと、現在の試行で監査に記録された stage の開始と完了。監査では開始済みなのにチェックボックスが `[ ]` のままの stage があると、workflow はそれを完了させることを拒否し、警告は変更すべき正確な行を示す。チームの Unit Ownership では、Unit ごとの Construction のチェックボックスは Unit Progress から導出されるため比較しない）、hook の heartbeat、graph の整合性（循環がなく、すべての graph のエントリーにファイルがある）、**Composed plugin surface**（有効な plugin の stage がコンパイルされ、contribution の sidecar と対象が有効で、記録された構造の追加と文章の断片が存在し、変わっていない）、選択を考慮した plugin 作成のチェック、11 すべての scope にわたる scope の検証、**Composed scope durability**（composer が作成したすべての scope が実際の計画に解決される。grid の列がない scope ファイル、まだ投影されていない永続的な `aidlc/scopes/<name>.md` の記録、解決できない scope を指す実行可能な workflow は、いずれも失敗し、compile で原因に対処できる場合は `graph compile` が対処になる。背後に記録のない列の欠落は、compile が出力する列はいずれかの stage が宣言する scope だけなので、別に報告する）、stage の schema と graph の参照、scope 間のキーワードの重複。成功扱いの advisory 行には、graph の読み込み順で生産元が曖昧になる消費される artifact の **Duplicate producers**、**Rule drift**（lifecycle が古くなった重複は stale-suppressed として別に報告）、**Rules some stages can't see**（`aidlc/spaces/default/memory/` の rules ファイルのうち、AI-DLC の一部の stage がそれなしで動いているものと、直すコマンド）、**Paired sensor coverage**、`HUMAN_TURN` のない stage/gate の台帳、24 時間を超えて人を待つ承認ゲート、plugin の advisory チェック、commit されていない workspace の record、開いたままの進行中の compose の質問、新しい background subagent の状態、以前のバージョンが compose の質問用に書いたファイル（もう読まれないので安全に削除できる）、`repos.json` がある場合は宣言された repo と managed `.gitignore` のずれが含まれます。2 時間より古い background subagent のエントリーは失敗し、正確な `rm aidlc/.aidlc-*` の対処が示されます。doctor が削除することはありません。**Hook drops** は条件付きです。黙って機能が低下した hook（例: contribution を適用できなかった plugin compose や、失敗した再コンパイル）は、重大度タグ付きの行を `<hooks-health>/<hook>.drops` に記録します。`[degraded]` の drop は doctor を**失敗**させます（そのため CI の gate が中途半端に適用された plugin を検出できます）。それ以外の drop は成功扱いの行で、各 hook の最も多い理由（最初のコロンまで。詳細はファイルに残る）を示し、hook の最新の失敗が 24 時間以内なら `Hook failures, the latest within the last day` の警告に引き上げられます（1 日後かファイルを削除すると消えます。`[advisory]` の行は引き上げません）。回答が先に必要なために Stop hook がターンの終了を許すといった hook の通常の判断は、`<hook>.trace` に記録され、数えられません。plugin の compose hook は実行のたびに drops ファイルを書き直すので、原因を直して compose し直すと自然に消えます。問題なし、または警告のみのレポートは終了コード 0、失敗したチェックがあれば終了コード 1 です。`--verbose` がない場合、正常な行はセクションごとにまとめられますが、警告と失敗はすべて表示されます。レポートはどちらの場合も stdout に出力されます。core のチェックは**読み取り専用**です。まだ intent のない新しい shell では何も作成しないため、最初の intent を作る前に安全に実行できます。plugin のチェックは、慣例として読み取り専用であることが求められる、インストール済みの plugin のコードを実行しますが、runtime はその性質を強制できません。intent が存在すると、doctor は `HEALTH_CHECKED`（と `GUARDRAIL_LOADED`）の監査行を記録します。

Kiro IDE と Kiro CLI v3 では、各 ignore ソースを個別に調べて `.kiro/` を隠す rule を確認し、ファイルと行を示します。グローバルなソースの一致は失敗になります。workspace のソースの一致は、doctor がどの Kiro を使っているか判別できないため警告になります。Kiro IDE では `kiroAgent.agentIgnoreFiles` が適用の有無を決め、Kiro CLI v3 は `.kiroignore` を適用し、`.gitignore` は適用しません。[Kiro の読み取り拒否](#kiro-read-denials)を参照してください。Cursor 以外のすべての harness では、プロジェクトで AI-DLC の hook が 1 つも実行されていない場合、"AIDLC hooks have not run in this project yet" という警告も出します。最初のチャットメッセージの前なら想定どおりです。メッセージを送った後は、対処の説明がお使いのツールのステップを示します（例: [Kiro IDE の hook が動かない](#kiro-ide-hooks-not-running)、[GitHub Copilot の hook が動かない](#github-copilot-hooks-not-running)を参照）。Kiro CLI では、hook が一度も動いていない workflow は、hook に必要な engine を示して "Hooks have never executed" で失敗します。[Kiro CLI の hook が動かない](#kiro-cli-hooks-not-running)を参照してください。

commit されていない record の行の隣にある **Workspace record visibility** の
advisory は、config の後に追加されたユーザーの ignore rule を検出します。rule の
ファイル、行、隠された commit 対象の record のパスを示します。record を個別に
force-add するのではなく、rule を狭めてください。この警告は doctor の終了コードを
変えません。record が見えている場合、Git repository の外、Git が利用できない場合は、
この行は表示されません。

Claude Code では、doctor はマシン管理の `managed-settings.json` と、アルファベット順の `managed-settings.d/` の断片も読みます。有効な `allowManagedHooksOnly` の値が `true` の場合、組織のポリシーが、プロジェクトの `.claude/settings.json` で宣言されたすべての hook をブロックします。このポリシーを解除できるのは Claude Code の管理者だけです。このポリシーが設定されておらず、workflow が進んだ後も heartbeat がない場合は、このプロジェクトの `.claude/settings.local.json` で `"disableAllHooks": false` を設定してください。同じチャットで有効になります。
workflow に問題がある場合、`--doctor` は **Workflow diagnosis** セクションも表示し、構造化された検出結果（runtime graph の欠落、冷えた hook など「先に進まない」原因）を一覧にします。これは `--doctor --export` がレポートに書くのと同じ分析です。

各チェックが検証する内容と失敗の直し方の詳細は、[CLI コマンド](12-cli-commands.md#aidlc-doctor-health-check)を参照してください。

---

## 診断レポートの共有<a id="sharing-a-diagnostic-report"></a>

workflow が止まったり、挙動がおかしかったりする場合（開かない gate、進まない
stage、繰り返し拒否される承認済みの報告など）で、メンテナーに見てもらいたい
ときは、次を実行します。

```
/aidlc --doctor --export
```

これは新たに `--doctor` を実行してから、小さな**秘匿処理済み**の診断レポートを
`aidlc/diagnostics/` に書き出します（`--output <dir>` で変更できます）。タイムスタンプ
付きの `.tar.gz` にまとめます。アーカイブを書けない場合は、レポートのディレクトリを
残し、自分で圧縮するように伝えます。そのアーカイブ（またはディレクトリ）を
共有してください。診断と秘匿処理済みの証拠が含まれ、**成果物は含まれません**。
workspace のソース、生の状態/監査/runtime-graph のファイル、
artifact/contribution/question/memory の本文は含まれません。パスは正規化され、
intent の id と Unit の名前はハッシュ化され、秘密らしい値は除去されます。

レポートは監査証跡から workflow の時系列を再構築し、決定論的な
「状況 → 対処」の rule を実行します。検出する最も一般的な 2 つの原因は次のとおりです。

- **承認ゲートで待っている stage**: 作業が進まない理由として最も多いものです。
  レポートの時系列は、その Gate を `unresolved` と表示します。workflow はあなたの
  回答を待っているので、警告ではありません。
- **runtime graph の欠落 / 冷えた hook**: runtime graph がない、またはすべての
  hook の最後の発火が、intent に記録された最新の stage や承認のステップより 1 日以上
  前の場合は、再コンパイルが実行されなかったことを示します。チャットを開くこと、
  プロンプト、doctor 自身の監査行は作業として数えないため、誰も作業していない intent が
  冷えた hook を持つと判定されることはありません。

レポート内の `report.md` は、すべてのエラーと警告を対処とともに列挙します（`report.json` は情報提供の検出結果も保持します）。復旧用の bypass（`AIDLC_DISABLE_*` の環境変数など）を
挙げる対処には、自動化は安全でないという印が付きます。レポートの全内容と安全性の
モデルは、[CLI コマンド](12-cli-commands.md#aidlc-doctor-export-write-a-diagnostic-report)を参照してください。

---

## 次のステップ

- [状態の追跡と監査証跡](10-state-and-audit.md) — 状態ファイルの構造
- [セッション管理](11-session-management.md): compaction の後に作業を続ける
- [CLI コマンド](12-cli-commands.md) — `--doctor`、`--status`、`--stage` の使い方
- [用語集](glossary.md): compaction、hook の定義
