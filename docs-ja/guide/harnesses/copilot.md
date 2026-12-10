# GitHub Copilot（CLI + VS Code）での AI-DLC

Copilot runtime は、フレームワークの harness 配布物の 1 つで、**GitHub
Copilot** 向けです。1 回のインストールで Copilot の両方の利用環境、つまり単体の
Copilot CLI（`copilot`）と VS Code の agent mode の両方に対応します。GitHub は
両者のプロジェクト探索パス（`.github/skills/`、`.github/agents/`、
`.github/hooks/`、ルートの `AGENTS.md`）を統一したため、フレームワークは両者が
読む 1 つのツリーを配布します。1 つの決定論的な core、多数の harness という
構成です。engine、state machine、audit log、graph、swarm referee、learnings
gate はすべての配布物でバイト単位で同一で、異なるのはシェル部分だけです。
ソース／開発用ツリーは、`bun scripts/package.ts copilot` によって `core/` +
`harness/copilot/` から Git 管理外のローカルな `dist/copilot/` に**生成**されます。
決して手で編集しないでください。

オンボーディング全体はルートの `AGENTS.md` に残ります。Copilot 固有のセットアップと、
メソッドファイルの実際の `@` import ブロックがあり、その後に harness に依存しない
プロジェクトの手引きが続きます。Copilot の管理対象ルートブロックは専用のままで、
harness 非依存部分のみのブロックを配布する harness とは共有しません。プロジェクトの
指示をマージするときは、これらの import を残してください。

## レイアウト: engine ディレクトリと .github シェル

- **`.aidlc/`** — AIDLC の engine ツリー（tools、hooks + Copilot adapter、
  agents、knowledge、scopes、sensors、aidlc-common、および Copilot CLI の
  コマンドランチャー `bin/aidlc-engine`）。どちらの Copilot の利用環境も
  ここをスキャンしません。ユーザーに見えるものはすべて `.github/` に置きます。
- **`.github/`** — ネイティブに読み込まれる、`aidlc` と命名された出力だけを
  置きます。hook の配線（`hooks/aidlc.json`）、14 個のペルソナのカスタム agent
  （`agents/aidlc-*-agent.md`）、skill ツリー全体（`skills/aidlc*/`：
  orchestrator、stage ごとの runner、scope runner、session skill）です。
  リポジトリ独自の `.github/` の内容（workflows、テンプレート）には手を
  付けません。インストールはこれらのファイルを**マージ**し、すべて接頭辞により
  衝突しません。
- **`.vscode/settings.json`**: VS Code の設定 `chat.agent.maxRequests` と
  `chat.useHooks`。それぞれ、プロジェクトが設定していない場合にのみ追加します
  （[VS Code のリクエスト上限](#vs-code-request-cap)を参照）。copy runtime は
  このファイルを含みません。

## 前提条件

- **Copilot CLI ≥ 1.0.74 および／または VS Code ≥ 1.130** — PascalCase の hook
  登録（両方の利用環境が同一の snake_case ペイロードを渡す）、ブロックできる
  PreToolUse の拒否チャネル、ブロックできる Stop hook、`.github` の
  skills/agents 探索を確認したバージョン系列です。
  `copilot --version` / `code --version` で確認してください。VS Code の agent
  hooks は Preview 機能で、doctor が確認するのは任意の Copilot CLI のバージョン
  だけなので、`code --version` は自分で確認してください。
  [Facilitator Guide](../facilitator-guide.md#github-copilot-on-windows)
  には、hooks が実行されることを確かめる準備状況チェックがあります。
- **bun** は、ソース／開発用の `dist/` 投影、またはバージョン付きの手動コピー
  runtime を生成または実行する場合にのみ必要です。ネイティブインストールは
  `aidlc` を使います。
- **フォルダの信頼**: Copilot の各利用環境はそれぞれ独自に確認します。
  - Copilot CLI は、`trustedFolders` の一覧がカバーするフォルダ（そのフォルダ
    自体か、上位のフォルダ）でのみリポジトリの hooks を実行します。一覧は
    `COPILOT_HOME` の下の `config.json`、なければ `~/.copilot`
    （Windows では `%USERPROFILE%\.copilot`）にあります。対話形式で `copilot` を
    実行すると、プロンプトを受け付ける前にフォルダの信頼の確認を求められます。
    記録するには "Yes, and remember this folder for future sessions" を選びます。
    一覧がフォルダをカバーしていない場合は、`aidlc config` が知らせます。
  - VS Code の agent mode はその一覧を一切読みません。hooks は、信頼された
    workspace（VS Code の Workspace Trust）で **Chat: Use Hooks** 設定
    （`chat.useHooks`）がオンの場合にのみ実行されます。この設定は preview 機能で、
    組織がオフにすることもあります。`aidlc config` は、プロジェクトが設定して
    いない場合にフォルダの `.vscode/settings.json` でこれをオンにします。フォルダの
    値は、オフになっているユーザー設定より優先されます。スキップされた hook は
    チャットに何もメッセージを残しません。Agent Debug Logs パネルで確認できます。
  - `/aidlc --doctor` は、CLI の一覧がフォルダをカバーしていない場合に警告します。
    VS Code 側のスイッチは参照できませんが、あなたのメッセージに対して hook が
    1 つも実行されなかった場合は、AI-DLC がチャットでそう伝えます（後述の
    「AI-DLC は hooks が実行されていないことを伝える」を参照）。
- **モデルプロバイダー** — このインストールはモデルを一切固定しません。サインイン
  済みの Copilot はそのまま動作します。BYOK は GitHub 認証がまったくなくても
  動作します（例: Amazon Bedrock の Anthropic 互換エンドポイント:
  `COPILOT_PROVIDER_BASE_URL=https://bedrock-runtime.<region>.amazonaws.com/anthropic`、
  `COPILOT_PROVIDER_TYPE=anthropic`、bearer token、および
  `COPILOT_MODEL=<catalog name>` + `COPILOT_PROVIDER_WIRE_MODEL=<Bedrock
  model id>`。設定項目の一式は `copilot help providers` に記載されています）。
  VS Code では、モデルピッカーか Custom Endpoint プロバイダーを使います。すべての
  AI-DLC agent は Copilot セッションのモデルと effort を使うので、そちらで選んで
  ください。[Choosing a Model and Effort](../18-install-and-lifecycle.md#choosing-a-model-and-effort)
  を参照してください。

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
aidlc config --harness copilot
aidlc doctor
```

### バージョン付き手動コピーという代替手段

[Install and Lifecycle: Copy Channel](../18-install-and-lifecycle.md#copy-channel)
の説明に従って、特定のリリースの `aidlc-copy-runtime-X.Y.Z.tar.gz` をダウンロードして
展開し、`RUNTIME_ROOT` に展開後の `runtime/` ディレクトリを設定します。

手順 2 を AI-DLC 2.11.1 以降で実行したプロジェクトは、手順 1 を省略します。新しい
リリースに移行するには、`RUNTIME_ROOT` にそのリリースの展開後の `runtime/` を
設定して手順 2 を実行します。手順 1 を再実行すると、プロジェクトが記録した plugin の
選択が置き換えられます。それ以外のコピーしたプロジェクトは
[Copy Channel](../18-install-and-lifecycle.md#copy-channel) に従ってください。

1. 配布物をプロジェクトにコピーします。

   ```bash
   mkdir -p your-project/.aidlc your-project/aidlc your-project/.github
   cp -R "$RUNTIME_ROOT/copilot/.aidlc/."  your-project/.aidlc/
   cp -R "$RUNTIME_ROOT/copilot/aidlc/."   your-project/aidlc/    # the workspace shell — a sibling of .aidlc/, not inside it
   cp -R "$RUNTIME_ROOT/copilot/.github/." your-project/.github/  # MERGE — everything is aidlc-prefixed, nothing of yours is overwritten
   ```

2. コピー版のセットアップを 1 回実行します。
   `cd your-project && bun .aidlc/tools/aidlc.ts config --from "$RUNTIME_ROOT" --harness copilot`。
   これは AI-DLC の行（メソッドの include を含む）を `AGENTS.md` と `.gitignore` の
   既存の内容すべての後ろに追加します。プロジェクトにそれらがなければ作成します
   （クローンごとの audit シャードは意図的にコミットし、カーソルとマシンローカルの
   runtime は無視したままにします）。実行しない場合は、最初のチャット開始時に
   AI-DLC が追加します。
   VS Code を使う場合は、`.vscode/settings.json` にそのキーがなければ、
   `"chat.agent.maxRequests": 200` も追加してください
   （[VS Code のリクエスト上限](#vs-code-request-cap)を参照）。copy runtime には
   このファイルが含まれないため、コピーであなたのファイルが置き換わることは
   ありません。

3. フォルダを信頼します。プロジェクトで一度 `copilot` を対話形式で起動し、
   信頼の確認を受け入れます（または `~/.copilot/config.json` の
   `trustedFolders` にプロジェクトの絶対パスを追加します）。

4. どちらの利用環境でも、`/aidlc --doctor` を実行してから、`/aidlc` に続けて
   作りたいものを入力します。

Bun 形式の投影が必要なフレームワーク開発者は、リポジトリをクローンして
`bun install --frozen-lockfile` と `bun scripts/package.ts` を実行し、
Git 管理外のローカル出力 `dist/copilot/` を使えます。

## この harness での違い

- **インストールは 1 つ、利用環境は 2 つ。** skills、ペルソナ、指示、hooks は、
  CLI と VS Code の agent mode で同じように動作します。以下では相違点を明示
  します。
- **runner は自分で入力したときにだけ起動します。** 生成されるすべての runner
  （`/aidlc-bugfix`、`/aidlc-<stage>`、`/aidlc-init` など。plugin の runner を含む）は
  `disable-model-invocation: true` を持つため、agent が自分で起動することはなく、
  runner の説明は Copilot の skill 一覧に含まれません。VS Code のチャットと対話型
  CLI では、これまでどおり入力すれば動作します。ヘッドレスの
  `copilot -p "/aidlc-bugfix ..."` は、その行をプレーンテキストとして agent に
  渡します。ルートの `AGENTS.md` がその runner のファイルを読んで従うよう指示する
  ため、runner はそれでも実行されます。
- **質問は番号付きの文章の選択肢として表示されます。** どちらの利用環境も
  ネイティブのピッカー tool を公開していますが、ピッカーの回答は tool の結果として
  返るため、人の在席を確認する guard が必要とする信頼できる `UserPromptSubmit`
  イベントが発火しません。セッションで選択された workflow が有効な
  `Status: Running` の state を持つ間、matcher を持たない PreToolUse guard は
  それらのピッカー呼び出しを拒否し、番号付きの文章を表示してターンを終えるよう
  モデルに指示します。実行中の workflow がない場合（完了済みや使用不能な state を
  含む）は、ネイティブのピッカーに手を付けません。人の次のチャットメッセージは
  このイベントを発火します。`[Answer]:` タグを持つ質問ファイルが引き続き正の
  情報源です。
- **あなたの返答として数えるのは、あなたが入力したものだけです。** agent が
  subagent（reviewer、ビルダー）に作業を渡すと、VS Code と Copilot CLI は、
  agent が書いた指示を、あなたのチャットメッセージと同じ方法で hooks に渡します。
  AI-DLC はその指示を認識し、あなたのターンとして記録することはありません。
  承認を満たすことも、あなたの回答や変更依頼として読まれることも、入力された
  切り替えを適用することもありません。subagent の実行中を含め、あなたが入力した
  ものはこれまでどおり数えます。例外は VS Code のみで、あなたのチャットで subagent
  が開始してから、その指示がまだ届いていない最初の数秒間です。その間に AI-DLC が
  指示と照合できないメッセージは、その指示とみなして数えません。それがあなたの
  ものだった場合は、もう一度返答するよう求められます。Copilot CLI は指示をあなたの
  チャットに送らないため、そこではあなたが入力したすべてのメッセージを数えます。
  作業が残ったままターンが終わるときに AI-DLC が agent に送る注記
  （"The last AI-DLC step stopped on a problem: ..." など）も、あなたのターンでは
  ありません。Copilot CLI はこれをチャットメッセージとして返しますが、AI-DLC は
  それを認識し、あなたのものとして記録しません。
- **依頼を付けて `/aidlc` を入力すると、あなたの言葉が保たれます。** Copilot は、
  スラッシュ名で呼び出した skill を、あなたが入力した行ではなく、あなたの言葉を
  埋め込んだ skill 自体のテキストとして AI-DLC に渡します。テキストが、インストール
  された skill ファイルにあなたの言葉を入れたものと完全に一致する場合、AI-DLC は
  その行（`/aidlc` と、skill のテキスト内の位置からそのまま取り出したあなたの言葉）を
  復元します。そのため、agent の最初のコマンドに何も含まれていなくても、あなたの
  依頼は記録に残り、作業に届きます。そのファイルと完全に一致しないものは、
  Copilot が渡したとおりに記録します。
- **AI-DLC の agent には stage の rule が渡り、ビルダーはあなたの計画承認を
  待ちます。** agent が AI-DLC の agent を VS Code の `runSubagent` tool で起動しても
  CLI の `task` tool で起動しても、AI-DLC は現在の stage の rule を渡します。また
  Code Generation 中は、あなたが計画を承認するまで developer agent を起動しません。
  どちらの利用環境でも、agent は同じ「先に計画を承認する」という拒否を受け取ります。
- **AI-DLC は hooks が実行されていないことを伝えます。** どちらの利用環境も、
  チャットで何も言わずにリポジトリの hooks を飛ばすことがある（上の
  「フォルダの信頼」を参照）ため、AI-DLC はこれを監視します。あなたの最初の
  メッセージで hook が 1 つも実行されなかった場合、または hook が一度も実行された
  ことのない workflow で stage が開始した後は、次のステップは作業を行いません。
  VS Code では、agent がフォルダの `.vscode/settings.json` で Chat: Use Hooks を
  自分でオンにし（VS Code が編集の許可を求めます）、"Fixed. Send your next message
  here to carry on." と伝えます。同じチャットの次のメッセージから hooks が
  実行されます。設定がすでにオンだった場合は、組織がオフにしていると伝えます。
  人の在席チェックをオフにしている場合は、作業は継続し、agent は代わりに 1 回だけ
  知らせます。フォルダで最初の Copilot チャットを開く前は、`/aidlc --doctor` は
  "AIDLC hooks have not run in this project yet" と警告し、stage の後は同じ手順を
  示して失敗します。実行はされるもののクラッシュする hook は、あなたの操作を
  そのまま通し、エラー行を `.aidlc-engine/hooks-health/<hook>.drops` に残します。
  doctor はこれを読みます。
- **hooks はネイティブに強制します。** adapter
  （`.aidlc/hooks/aidlc-copilot-adapter.ts`。`.github/hooks/aidlc.json` で配線）は、
  core の guard のブロックを Copilot の `permissionDecision: deny` に変換します。
  reviewer の読み取り scope の制限と state-transition guard は、実際に tool 呼び出しを
  拒否します。SessionStart と Stop の応答は、CLI の最上位フィールドと、VS Code が
  必須とする `hookSpecificOutput` エンベロープの両方を持ちます。
  CLI では実機で確認済みです。VS Code の agent mode でも同じ拒否／ブロックの
  チャネルが文書化されており、adapter は `runTerminalCommand`、`createFile`、
  `editFiles`、`readFile` などの文書化された名前を正規化しますが、IDE 側はまだ実機で
  確認していません。確認できるまで、IDE での強制はベストエフォートとして扱って
  ください。adapter は、名前を変換しないホストが送る可能性のある、Copilot runtime
  独自の tool 名と形式も読みます。シェルとしての `powershell` と `pwsh`、`paths` を
  持つ `grep`、パッチがプレーンテキストまたは `toolArgs` で届く `apply_patch` です。
- **VS Code では、AI-DLC の定型コマンドは Allow の確認なしで実行されます。** VS
  Code の agent mode は通常、すべてのターミナルコマンドの前に "Run command? Allow /
  Skip" と尋ねるため、workflow の各ステップがクリック待ちになります。adapter は、
  AI-DLC が stage 中に実行する定型コマンドに `allow` と応答します。対象は、`next`、
  `continue`、`report`、`park`、読み取り専用の `next` の形式、engine が指定する
  フラグ付きの `doctor`（または `--doctor`）、`--version`、`--status`、`--help`、
  AI-DLC 自体のチェック（`engine sensor-traceability`、
  `sensor-required-sections`、`sensor-upstream-coverage`、
  `sensor-claim-sources`。いずれもファイルを読む。traceability チェックは、stage が
  その表を作り始めるために実行すると、記録内の stage 自体のカバレッジ表も書き込む）、
  および AI-DLC 自体のコマンド表にあるプロジェクトコマンド（`engine log`、
  `engine state`、`engine runtime`、`engine learnings`、`engine testing-posture`、
  `engine intent list`、`engine intent add-checkout` など）で、直接、
  ソースディスパッチャー、コンパイル済み、tool スクリプトのいずれの表記でも
  対象です。copy channel の `aidlc-utility.ts <verb>` は、`engine workspace <verb>`
  という表記と同じ応答を受けます。応答するのは、次のすべてが成り立つ場合だけです。
  - 呼び出しが VS Code のチャットセッションを持ち、すべての AI-DLC guard を
    通過しており、workflow コマンドがこのセッションの workflow に対応している。
  - PowerShell、cmd、POSIX シェルがすべて同じように読む単純な 1 コマンドである。
    連結、パイプ、末尾の 1 つの `2>&1` 以外のリダイレクト、先頭の環境変数代入、
    シェル展開がなく、これらのシェルのいずれかが特別扱いする文字（`$`、
    バッククォート、`%`、`^`、`!`、`#`、波括弧、`@`、`\`、タイポグラフィ引用符など）が
    引用符内も含めてない。引用符で囲んだ語には、空白、`?`、丸括弧、`;`、二重引用符内の
    アポストロフィを含められる。二重引用符内のテキストに空白があれば、`|`、`&`、`<`、
    `>` も含められる。たとえば
    `--details "Q1: A - both ends included (closed range)"` や
    `--options "Keep the note|Skip it"` である。引用符の外、単一引用符内、空白のない
    二重引用符内では、これらがあると確認が残る。プレーン ASCII 以外のテキスト
    （アクセント付き文字など）も確認が残る。VS Code のターミナルが PowerShell か cmd
    である Windows では、バックスラッシュは単なるパス区切りなので、
    `C:\work\app`、`.aidlc\tools\...`、`--project-dir 'C:\work\app'`（engine が
    プロジェクトフォルダを出力する形式）のようなパスはクリックなしで実行される。
    閉じ引用符の直前のバックスラッシュだけは確認が残る。Git Bash や WSL の
    ターミナルでは、バックスラッシュがあると引き続き確認が残る。PowerShell の
    ターミナルでは、プロジェクトフォルダ自体へのフルパス指定の `cd` または
    `Set-Location` を 1 つ先頭に置ける。
    `cd C:\work\app; aidlc engine orchestrate next` は、計画が承認待ちの間も含め、
    `aidlc engine orchestrate next` と同じように実行される。サブフォルダを含む他の
    フォルダへの `cd` は確認が残る。インストール済みの `aidlc` は実行したフォルダを
    プロジェクトとみなすためである。`cd` なしでコマンドを実行するか、プロジェクト
    フォルダ自体に `cd` すること。
  - パスとして読めるすべての引数がプロジェクト内に収まっている。
  - AI-DLC に独自のコマンドを実行させるオプション（`--check-cmd`）がない。
  - 単独の `aidlc` がインストール済みのランチャーである。プロジェクトのルートや
    `PATH` 上のフォルダに `aidlc` という名前のファイル（`aidlc.cmd`、または
    `PATHEXT` に列挙された拡張子のもの）がある場合は、確認が残る。cmd は `PATH` を
    検索する前に作業フォルダ内のファイルを実行するためである。

  それ以外はすべて AI-DLC が応答しないため、VS Code の確認やあなた自身の承認設定が
  適用されます。agent があなたのプロジェクト向けに書くコマンド（ビルド、テスト、
  `git` など）、マシンレベルのコマンド（`update`、`uninstall`、`use`、`config`、
  `system ...`）、ホストが実行する hook、adapter、statusline の入口、そして次の
  AI-DLC コマンドです。これらは、実行前にそれぞれを確認できるように確認が残ります。
  - あなたの作業を破棄またはマージするコマンド: `engine worktree discard`、
    `purge`、`merge`、`unit land`、`engine intent archive`、
    `engine intent delete`、
    `engine swarm finalize`、`engine bolt abort`（Bolt の中止にはあなたの同意が
    必要なため、`--discard` の有無を問わない）。
  - どの stage、gate、レビューを目にするかを変えるコマンド:
    直前の質問以降あなたが返答していないときの `engine recompose`
    （計画の変更を承認した後は、それを適用する recompose はクリックなしで
    実行される）、`next --skip`、`next --add`、`engine jump execute`、
    `engine scope change`、`engine intent create --skip`、
    `engine intent remove-checkout`（レビューの対象からコードを外す）、
    `engine config set` と `next config set`、
    `engine bolt set-autonomy`、その作業で state-transition チェックがオフの間の
    （あなた、または Guard Policy による）`engine state` のステータス変更
    （その場合は変更が実際に反映されるため）、および
    gate の設定コマンド（`set-unit-gate-rhythm`、`set-construction-checkpoints`、
    `set-skeleton-stance`、`set-status`）。このチェックがオンの間は、AI-DLC 自体が
    `engine state` のステータス変更を拒否するので、クリックするものはない。
    `set-construction-checkpoints` と、あなたのチェック（plan approval、summary
    confirmation、fence、Guard Policy）に対する `engine config set` は、直前の
    決定以降にチャットでその変更を依頼していればクリックなしで実行される。
    チェックを再びオンにする場合は常にクリックなしである。
  - 進行中の作業を切り替えるコマンド: `engine intent switch`（または
    `engine intent <name>`）と `engine space switch`（または `engine space <name>`）。
  - チーム向けの `unit` コマンド。claim と承認を remote 経由で共有する
    （`unit merge-status` 以外のすべて）。
  - AI-DLC が配布していないコードを実行する、またはインストール済みの skill を
    書き換えるコマンド: `engine sensor fire`（チェックが指定するものを何でも
    実行する）、`engine sensor-linter` と `sensor-type-check`（プロジェクトの
    linter と型チェッカーを実行する）、`engine knowledge onboard`、`sync`、
    `engine workspace document-input --onboard`（harness が指定する文書抽出器を
    実行する）、`engine plugin sync`、`select`、`build`、`plugin build`、
    `engine gen runners` と `runner-scopes`。

  engine が適用条件の自己チェックによって agent に省略を許す条件付き stage は
  クリックなしのままです。`doctor` も同様で、あなた自身が実行する場合と同じく、
  リリースフィードから更新チェックを更新することがあります。クリックを省略しても、
  あなたの決定が記録されることはありません。engine が stage の承認を記録するには、
  その stage の開始以降、かつ直前の決定以降に、あなたがチャットメッセージを送って
  いる必要があり、これはプロンプト hook が記録します。gate が表示された後のもの、
  または agent があなたの回答として指定するものです。このチェックはあなたがターンを
  取ったことを確認するだけで、何を意図したかは確認しないため、agent の報告を
  読んでください。これは VS Code 自体の自動承認を使わないので、組織のポリシーが
  それをオフにしている場合でも機能します。ただし AI-DLC の他の部分と同じく、
  チャットの hooks が有効である必要があります。Copilot CLI では adapter は権限の
  判断を返しません。同じコマンドがそこで確認なしに実行される仕組みは、2 つ下の
  項目で説明します。
- **Copilot CLI では、AI-DLC の作業記録は確認なしで書き込まれます。** `/aidlc`
  skill の使用中、Copilot は `aidlc/spaces/<space>/intents/` 配下のファイルを
  "Do you want to create ...?" と尋ねずに作成、編集します。skill がそのパスを
  許可しているためです（`.github/skills/aidlc/SKILL.md` の `allowed-tools`）。
  Copilot はパスを末尾で照合するため、パスが `aidlc/spaces/<name>/intents/` で
  終わるあなたのフォルダも対象になります。あなた自身の `--deny-tool` は引き続き
  優先され、space の `memory/` ファイルを含むその他のファイルへの書き込みは、
  これまでどおり Copilot が確認します。
- **Linux と macOS の Copilot CLI では、AI-DLC の定型コマンドは確認なしで実行
  されます。** VS Code が Allow のクリックなしで実行するコマンド（上の一覧、同じ
  条件）は、`.aidlc/bin/aidlc-engine <command>` として送り出されます。これは
  AI-DLC がプロジェクトにインストールするランチャーで、`/aidlc` skill が許可して
  います（その `allowed-tools` の `shell(.aidlc/bin/aidlc-engine)`）。ランチャーは
  AI-DLC の hooks が渡したコマンドだけを実行します。それ以外のもの（agent が入力した
  ものや、hooks がオフの状態で実行したもの）は、代わりに実行すべき通常のコマンドを
  示して停止し、そのコマンドについては Copilot が確認します。VS Code で確認が残る
  コマンドはここでも確認が残り、agent 自身のコマンドも同様です。Windows の
  ターミナルでは、AI-DLC のコマンドはこれまでどおり確認されます。
  - Copilot はシェルのルールをコマンドの最初の語と照合します。これらのコマンドは
    ランチャーで始まるようになったため、あなた自身の `--deny-tool=shell(bun)` や
    `shell(aidlc)` では止まらなくなりました。止めるには、ランチャーも拒否して
    ください: `--deny-tool='shell(.aidlc/bin/aidlc-engine)'`。
  - 組織が Copilot の権限を管理している場合、ランチャーはダイアログを減らしません。
    [enterprise managed settings](https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings)
    に権限ルールが 1 つでもあると、Copilot はそれらが許可していないすべての
    コマンド（AI-DLC のものを含む）の前に確認します。`Shell(bun *)` や
    `Shell(aidlc *)` の管理側の拒否だけでは、AI-DLC のコマンドはブロックされず、
    代わりに Copilot が確認します。ブロックするには、管理者が bun や aidlc に加えて
    `Shell(.aidlc/bin/aidlc-engine)` と `Shell(.aidlc/bin/aidlc-engine *)` も
    `permissions.deny` で拒否します。
  - `shell(bun)` や `shell(aidlc)` だけを許可している `copilot -p` スクリプトは、
    `--allow-tool='shell(.aidlc/bin/aidlc-engine)'` を追加してください。これがないと
    Copilot はランチャーを拒否します。`-p` には尋ねる相手がおらず、skill のルールは
    そこでは適用されないためです。
- **コマンドの追跡は厳密かつベストエフォートです。** AI-DLC は、単純な直接の
  orchestrator、ソースディスパッチャー、実際のコンパイル済みの `next`、`continue`、
  `report`、`park` コマンドを追跡します。末尾の `2>&1` は 1 つだけサポートします。
  調査コマンドは `aidlc` という部分文字列では分類しません。曖昧なラッパーや、
  引数に有効なシェル展開（`$VAR`、glob、波括弧展開、先頭の `~`）を含むコマンドは、
  hook がシェルが最終的に生成する argv をハッシュできないため、変更せず追跡もせずに
  実行します。直接に見える複合コマンドは拒否します。現在の物理プロジェクトの
  外を指す明示的な `--project-dir` は、現在のプロジェクトの調整情報を書き込む前に
  拒否します。
- **AI-DLC が照合できない `continue` でも先に進みます。** AI-DLC コマンドに対する
  記録を hook が見つけられない、または信頼できない場合（たとえば記録が削除された
  後や、hook とターミナルでプロジェクトパスの表記が異なる場合）、コマンドを拒否
  せずに実行させ、engine がディスクから応答します。engine 自体の記録が一致すれば
  次の部分を、一致しなければ現在のステップを返します。"could not match this Copilot
  command" の後に再びパート 1 が出ることはなくなりました。audit はそのような通過
  ごとに `COORDINATION_STOOD_ASIDE` の行を 1 つ残します。VS Code では、このように
  通過した定型コマンドも Allow のクリックなしで実行されます。
- **継続の再実行は、すべての harness で engine が所有します。** Copilot は、
  Claude、Codex、Cursor、Kiro、Kiro IDE、opencode と同じ、記録内のアトミックな
  一回限りのカーソルを使います。まずネイティブのトークン検証を実行し、次に engine が
  完全なトークンの SHA-256 を比較して、active-directive ロックの下で、stdout より
  前に正確な後続を公開します。Copilot のセッション所有権と配信の証拠はそのマーカーを
  補強しますが、再実行は所有しません。欠落、不正形式、v1、共有化以前のマーカーは、
  同じトランザクション内で一度だけ復旧します。新しい `next` はカーソルをリセット
  します。クラッシュ、移行、ロールバック、ファイルシステムの制限については、
  Developer Reference の共有カーソル契約を参照してください。
- **Stop は、配信済みの現在の Copilot directive を保持します。** ホストの正確な
  `tool_use_id`、または書き換えた engine 入力に載せて PostToolUse で返される
  adapter ID により、セッション単位の Stop と Resume の動作のために配信を確定
  できます。正確な対応付けができない場合は、追跡なしで実行を許可し、Post は推測
  しません。新しい単純な `next` で追跡付きの配信が復元されます。対応付けの喪失が
  恒久的な拒否を生むことはありません。claim が試みられた後は、プロジェクト、state、
  セッションの所有権による拒否は明示的な拒否になります。別のセッションが、所有者の
  現在のトークンを追跡なしの作業として実行することはできません。
  workflow を先に進める `report`（承認、省略、完了したステップ）は停止点では
  ありません。agent は直ちに `next` を実行します（同じ返答で workflow をいったん
  そこで止めるよう依頼された場合は park します）。それでも停止した場合、Stop は
  新しい `next` を、停止を依頼した人には `park` を示すため、次の stage は同じ
  ターンで始まります。そこでターンが終わるのは、workflow 完了の report と、分離した
  単一 stage の実行だけです。
- **レガシーの Resume と会話の待機はセッション単位です。** Stop は、本当の会話の
  応答であればそのまま終了させます。2.6.19 より前のインストールが書いた Resume
  マーカーは所有者単位のままです。明示的な `next --resume` はそれを上書きして
  直接続行します。プロンプトのテキストと rule の内容は、調整マーカーに保存しません。
- **ホストに関する証拠は意図的に限定しています。** 書き換えと、引き渡した ID の
  エコーは、macOS の Copilot CLI 1.0.79 の非対話モードで実機確認しました。VS Code の
  `tool_use_id`、`updatedInput`、`tool_response` の経路は、文書化された Preview の
  契約に基づいて対応していますが、ここでは実機確認していません。Copilot cloud
  agent は、このリリースでサポートする AI-DLC の対象外です。
- **ほとんどの stage は、追加の 1 ステップで rule を読み込みます。** VS Code の
  ターミナル tool がコマンドの結果を全体のまま保つのは 20,000 文字までです。
  それより長いものはファイルに保存され、チャットには先頭と末尾だけが見えます。
  AI-DLC は Copilot で出力するすべての指示を 19,000 バイト未満に抑えるため、rule が
  指示と一緒に収まらない stage では先に rule を送り、モデルは stage を始める前に、
  一緒に出力された `continue` コマンドを実行します。Construction では、各 Unit の
  各 stage でこれが起こります。ネイティブインストールでは、`aidlc update` を
  実行すれば、進行中の workflow にもこれが適用されます。`aidlc config` による
  更新は不要です。`.aidlc-version` で以前のリリースに固定したプロジェクトは
  そのリリースを実行し続けるため、固定したプロジェクトに適用されるのは、この
  リリース以降を指定して `aidlc config --pin` を実行した後です。
- **追加ステップはクリックなしで実行できるようにしてください。** VS Code が各
  ターミナルコマンドの許可を求める場合は、Allow の選択肢から **Configure Auto
  Approve...** を選び、`chat.tools.terminal.autoApprove` 設定に
  `"aidlc engine orchestrate": true` を追加します。以後 VS Code は AI-DLC の
  workflow ステップを確認なしで実行し、他のコマンドは通常の確認を維持します。
  ワンクリックの **Allow `aidlc ...` in this Session** や
  **Allow `aidlc ...` in this Workspace** も使えますが、`aidlc config`、
  `aidlc update`、`aidlc uninstall` を含むすべての `aidlc` コマンドのクリックが
  省略されます。コピーした Bun runtime では各ステップが `bun .aidlc/tools/` で
  始まるため、そこでのワンクリックの選択肢はすべての `bun` コマンドを許可して
  しまいます。AI-DLC 自体は自動承認の設定を一切インストールしません。
- **hook の配線は意図的に matcher を持ちません**: VS Code は hook の matcher を
  解析するものの**無視**するため、代わりに各 adapter の対象が `tool_name` で自ら
  絞り込みます。matcher を使うと IDE 上で気付かないうちに範囲が広がります。
- **reviewer の識別は配信されるのではなく対応付けます**: PreToolUse のペイロードには
  呼び出しごとの agent フィールドがありません。adapter は SubagentStart/SubagentStop
  （VS Code の `agent_type`/`agent_id` フィールドを含む）で委譲を挟み込み、アクティブな
  subagent がちょうど 1 つの場合に識別情報を転送します。重なって曖昧な場合、その
  呼び出しはフェイルオープンします（reviewer モジュールの文章による制限は引き続き
  適用されます）。
- **ペルソナは `model:` を固定しません。** 2 つの利用環境はモデル値の構文が一致
  しません（CLI は frontmatter の文字列をそのまま BYOK プロバイダーに転送し、IDE の
  表示名はそこで 400 になります）。agent はセッションのモデルを継承します。この
  harness での tier 投影は、型としてモデルを省略します。
- **worker のペルソナは、組み込みの `tools:` 許可リストを明示します。** 入れ子の
  委譲を禁止するため、Copilot の `agent` 委譲 tool を除いています。Copilot には
  「agent 以外すべて」の指定がないため、委譲された worker は任意の MCP tool を
  継承しません。
- **AIDLC の plugin は Copilot ネイティブの要素を使います。** 合成された plugin の
  ペルソナと、生成された stage/scope の runner は `.github/{agents,skills}` に配置
  されます。plugin の選択はそれらのパスを再生成し、`.aidlc/skills` や
  `.opencode/agents` を作ることはありません。
- **セッション終了**: VS Code は SessionEnd を文書化していないため、共有の hook
  manifest は両方のホストでこれを省略します。adapter は、次の SessionStart で前の
  セッションを推定の来歴付きで整合させます（codex と同じ方式）。
- **メソッドの include は AGENTS.md の `@` import に載せます**（CLI では実機確認
  済み。VS Code は `@` import の展開を文書化していますが、そこでは実機確認して
  いません）。`@` の行と `.github/agents/` のペルソナの対は、アクティブな space の
  メソッドを engine が git 管理外にコピーした `aidlc/.aidlc-engine/active-memory/` を
  読みます。`/aidlc space <name>` はそのコピーを書き換え、ブロックは書き換えません。
- **ステータス行はありません。** `/aidlc --status` と gate の進捗行を使ってください。
- **Construction の swarm は subagent のファンアウトのみです**（`AIDLC_USE_SWARM=1` は
  何もしないことを明示的に通知します）。
- **MCP**: 同梱はありません。サーバーを追加する場合は、利用環境で扱いが異なることに
  注意してください。CLI は `~/.copilot/mcp-config.json` を、VS Code は
  `.vscode/mcp.json` を読みます。conductor はそれらを使えますが、委譲された worker
  ペルソナは使えません。

## VS Code のリクエスト上限<a id="vs-code-request-cap"></a>

VS Code の agent mode は、1 ターンで `chat.agent.maxRequests` 回（デフォルト 50）の
リクエストに達すると停止し、"Continue to iterate?" と尋ねます。チャットは誰かが
回答するまで黙って待つため、50 回を超える tool 呼び出しを簡単に行う無人の
Construction の stage は、途中で停止したままになります。そのため `aidlc config
--harness copilot`（初回インストールと毎回の更新）は、プロジェクトの
`.vscode/settings.json` に `"chat.agent.maxRequests": 200` を追加します。

- プロジェクトがそのキーを設定していない場合に限ります。チームがすでに設定した
  値は、`--force` を指定しても決して変更しません。
- 他のキー、コメント、レイアウトには触れず（ファイルは JSONC）、ファイルが
  なければ作成します。
- AI-DLC が追加した値だけを AI-DLC のものとして記録します。後のリリースがこの
  設定を配布しなくなった場合、config は AI-DLC が書いた値のままである場合にのみ
  削除し、ファイルは AI-DLC が作成した場合にのみ削除します。`aidlc uninstall` は
  プロジェクトのファイルを編集しないため、設定は残ります。
- AI-DLC がキーを追加した後に、あなたが残している設定ファイルからそれを取り除く
  のはあなたの選択であり、config は再び追加しません。設定ファイルがまったくない
  チェックアウトには再び追加されます。

この設定はウィンドウ単位なので、プロジェクトの値がユーザー設定より優先されます。
コピーしたプロジェクト（copy channel）には、このファイルをマージする config の
手順がなく、runtime にもファイルが含まれないため、キーは自分で追加してください。
`/aidlc --doctor` は、プロジェクトの値が 100 未満、未設定（その場合はユーザー設定、
なければ VS Code のデフォルトの 50 が適用される）、数値でない（引用符付きの数値を
含む）、または読み取れない場合に警告し、書くべき行を示します。AI-DLC が追加した後に、
チームが保持している設定ファイルから取り除いたキーについては警告しません。

マルチルートのウィンドウは、このウィンドウ単位の設定を、フォルダの
`.vscode/settings.json` ではなく `.code-workspace` ファイルから読みます。そのため
Copilot プロジェクトでは、`aidlc system workspace-sync` も、生成する
`aidlc.code-workspace` に `"settings": { "chat.agent.maxRequests": 200 }` を一度だけ
書き込みます。書き込むのは、まだ settings がないファイルに限ります。ファイルの
settings にすでにあるキーと値はチームのもので、削除されたキーも含めてそのまま
残ります。workspace-sync はファイルを書き直すため、中のコメントは保持されません。
そのファイルが存在する場合、workspace を開くときに効力を持つのはそのファイルなので、
doctor はそれも確認します。

## 確認

```bash
cd your-project
copilot -p "/aidlc --doctor" -s --allow-all-tools   # or run /aidlc --doctor in VS Code chat
```

doctor は、engine ツリーとすべての adapter の依存、ルートの `AGENTS.md`、`.github` の
配線ファイル、Copilot CLI のバージョン下限、フォルダの信頼を確認します。Copilot CLI は
任意です。VS Code のみのインストールでは `Harness CLI: optional copilot is not installed`
と報告して合格します。VS Code は、CLI がない場合に "Install GitHub Copilot CLI? (y/N)"
と尋ねる代役の `copilot` を、自身のターミナルの PATH に置きます。そのため doctor と
初回セットアップはそれを決して実行せず、そのフォルダを飛ばして本物の CLI を探し、
なければ未インストールと報告します。インストール済みの CLI が下限を下回る場合は
警告であり、失敗にはなりません。この harness の決定論的な engine テストは
`tests/unit/t248-copilot-packaging.test.ts`、
`t249-copilot-adapter.test.ts`、`t250-copilot-adapter-security.test.ts`、
`t-copilot-directive-budget.test.ts` です。
実機のジャーニーテストは `tests/e2e/t-exec-copilot-status.serial.test.ts` と
`tests/e2e/t-exec-copilot-release-journey.serial.test.ts` で、
`AIDLC_COPILOT_EXEC_LIVE=1` で有効になります。Full Suite は両方を Linux、macOS、
Windows で実行します。
