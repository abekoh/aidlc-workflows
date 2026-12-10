# Cursor での AI-DLC

Cursor runtime は、フレームワークの harness 配布物の 1 つで、
[Cursor](https://cursor.com) 向けです。1 つのツリーが **Cursor IDE** と
**Cursor CLI**（`agent`）の両方に対応します。両者は同じ `.cursor/` の探索を
共有します。1 つの決定論的な core、多数の harness という構成です。engine、
state machine、audit log、graph、swarm referee、learnings gate はすべての
配布物でバイト単位で同一で、異なるのはシェル部分だけです。ソース／開発用ツリーは、
`bun scripts/package.ts cursor` によって `core/` + `harness/cursor/` から
Git 管理外のローカルな `dist/cursor/` に**生成**されます。決して手で編集しないで
ください。

harness 固有のオンボーディングは `.cursor/rules/aidlc-onboarding.mdc` にあり、
`alwaysApply: true` によって自動的に読み込まれます。ルートの `AGENTS.md` ブロックは
harness に依存せず、engine ディレクトリが異なる、インストール済みの他の harness と
共有されます。

## レイアウト

Cursor は、これまでで最も「ネイティブ」な移植です。標準の core 投影をそのまま
利用します（`emit.ts` もドットディレクトリの分割もありません）。配布物は次の
とおりです。

- **`.cursor/`** - フレームワークのツリー。Cursor がネイティブな意味を持って読むのは
  一部のサブディレクトリだけです。`rules/`（常に適用されるオンボーディング、常設の
  メソッドポインタ 1 つと phase のメソッドポインタ 4 つ）、`agents/`（ネイティブの
  subagent としての 14 個のペルソナ）、`skills/`（orchestrator、ユーティリティの
  ショートカット、生成された stage の runner）、`hooks.json` + `hooks/`（hook の
  配線と adapter）、`cli.json`（権限）、`mcp.json`（追加する場合の MCP サーバー）
  です。その隣の engine ディレクトリ（`tools/`、`aidlc-common/`、`knowledge/`、
  `sensors/`、`scopes/`）は Cursor にとって不活性なデータで、同じディレクトリを
  安全に共有します。
- **`aidlc/`** - workspace のシェル（engine が読む構築済みの
  `aidlc/spaces/default/memory/` メソッドツリー）。`.cursor/` と同じ階層にあります。
- **`AGENTS.md`** - Cursor が自動的に読む、プロジェクトルートの常時指示。

## 前提条件

- **Cursor** - IDE、または Cursor CLI（
  `curl https://cursor.com/install -fsS | bash` でインストールし、`agent` で
  呼び出します）。どちらもこのインストールの `.cursor/` を読みます。cursor-agent
  2026.07 で確認しました。hooks（`.cursor/hooks.json`）と skills
  （`.cursor/skills/`）は現行系列の機能です。
- **bun** は、ソース開発、またはバージョン付きの手動コピー runtime とその
  `install.ts` ヘルパーにのみ必要です。ネイティブインストールは `aidlc` を
  呼び出します。
- **名前を指定したモデルには有料の Cursor プラン** - 無料アカウントは `Auto` しか
  使えません。tier 分けしたペルソナは**モデルを固定せずに**配布します（Cursor では
  モデルの利用可否がプランに依存するため、すべての tier は null に投影されます）。
  そのため、すべての agent がセッションのモデルを継承します。`--model` を渡す
  ヘッドレスの CLI 実行には、それを許可するプランが必要です。Bedrock BYOK は IDE
  のみです。Pro では静的キー、Teams では IAM ロールを使います（Cursor のモデル設定に
  関するドキュメントで確認したもので、ここでは実機確認していません）。CLI は
  Cursor 自体のバックエンドを通じてモデルを呼び出します。

## インストール

### ネイティブチャネル（推奨）

[Install and Lifecycle](../18-install-and-lifecycle.md) の説明に従ってネイティブの
コマンドをインストールしてから、次を実行します。

```bash
cd your-project
aidlc config --harness cursor
aidlc doctor
```

Cursor は、git リポジトリにないフォルダではプロジェクトの hooks を飛ばすことが
あり、その場合あなたの承認はまったく記録されません。プロジェクトがまだ git
リポジトリでない場合は、Cursor で開く前に `git init` を実行してください（すでに
開いている場合は、Cursor を完全に再起動します）。`aidlc config`、コピー版の
インストーラー、`/aidlc --doctor` は、いずれも git リポジトリでない場合にそう
伝えます。

### バージョン付き手動コピーという代替手段

[Install and Lifecycle: Copy Channel](../18-install-and-lifecycle.md#copy-channel)
の説明に従って、特定のリリースの `aidlc-copy-runtime-X.Y.Z.tar.gz` をダウンロードして
展開し、そのバージョンの投影をインストールします。

```bash
bun "$RUNTIME_ROOT/cursor/install.ts" your-project
```

コピー版のインストーラーは単一 harness 向けです。ルートのセクションには専用の
`AIDLC CURSOR` マーカーを使い、`aidlc config` の所有権ベースラインは書き込みません。
複数 harness のプロジェクトでは、代わりに `aidlc config --harness cursor` で Cursor を
追加してください。コピー版のインストーラーは、`aidlc config` がすでに管理している
ルートのブロックを拒否します。

インストーラーはコピー全体を事前確認し、プロジェクト所有のファイルとの衝突を拒否し、
`.cursor/.gitignore` と既存のメソッドの memory を保持し、`.cursor/hooks.json` と
`.cursor/cli.json` を構造的にマージし、既存の `AGENTS.md` と `.gitignore` は置き換えず
にマーカー付きの AI-DLC セクションを追加します。AI-DLC の `.gitattributes` の部分は、
最初のセッション開始時に追加されます。フレームワークの所有権は
`.cursor/aidlc-install.json` に記録します。再実行すると管理対象ファイルがアップグレード
されます。その際、`aidlc/active-space` と明示的な plugin の選択／合成状態は保持され、
その space が、削除後に復元されたファイルを含むすべての可変の rule とペルソナの
ポインタに再適用されます。plugin が合成した stage ファイルは、contribution の
サイドカーか seam のセンチネルがその stage を識別する場合にのみ保持され、
インストーラーは保持したすべての管理対象パスを出力します。無関係な core の stage は、
通常の receipt ハッシュの衝突／アップグレード処理を引き続き通ります。`aidlc/` の
シェルは、engine が読む構築済みの `aidlc/spaces/default/memory/` メソッドツリーを
含みます。これがないと `/aidlc --doctor` の「workspace shell ready」チェックが
失敗します。

Cursor IDE でプロジェクトを開き（またはそこで `agent` を起動し）、
`/aidlc --doctor` を実行してから、`/aidlc` に続けて作りたいものを入力します。
ネイティブのユーティリティのショートカットは `/aidlc-status`、
`/aidlc-jump --stage <slug>`（または `--phase <name>`）、`/aidlc-scope <name>` です。

## この harness での違い

- **質問は番号付きの文章の選択肢として表示されます**（構造化質問のウィジェットは
  ありません）。`[Answer]:` タグを持つ質問ファイルが引き続き正の情報源です。
- **hooks は `.cursor/hooks.json` に載り**、AIDLC の adapter
  （`.cursor/hooks/aidlc-cursor-adapter.ts`）を経由します。adapter は Cursor の
  camelCase の hook イベント（`sessionStart`、`sessionEnd`、`beforeSubmitPrompt`、
  `preToolUse`、`postToolUse`、`postToolUseFailure`、`preCompact`、`stop`）を、
  バイト単位で共有する core の hook 本体に対応付けます（tool 呼び出し前の guard は
  adapter 自身のプロセス内で、残りはサブプロセスで実行します）。人のターンごとの
  human-turn の記録、tool の実行前の state-transition、reviewer の読み取り scope、
  review-freeze、plan-approval の各 guard、write/edit 時の audit + sensors、失敗した
  Task の帰属の後始末、シェル実行時の stage-graph の再構築、コンパクション前の state
  の検証です。**PreToolUse の guard** は、Cursor の
  `{"permission":"allow"|"deny"}` という stdout チャネルで応答し（`deny` には
  `agent_message` を追加できます）、`failClosed: true` で登録します。空の stdout は
  不正な JSON なので IDE は呼び出しをブロックし、不正な形式の入力でも操作を拒否
  します。guard が欠けているかクラッシュした場合は、他のすべての harness と同じく
  何も拒否せず、`doctor` がその名前を示します。Cursor はシェル tool を `Shell` と
  呼び、adapter はこれを core の hooks の `Bash` に対応付けます。ファイルを `path` に
  持つ `StrReplace` として届く編集は `Edit` として扱うため、他の編集と同じように
  記録、チェックされます。Cursor の第一級の `Delete` tool（この harness 固有で、
  他ではすべて削除はシェル経由）は、reviewer scope の guard には書き込みとして提示
  するため、Unit に限定された reviewer が兄弟の Unit の成果物を削除することは
  できません。シェルのペイロードに入れ子になった `cwd`/`working_directory`
  フィールドは、共有の guard の契約に引き上げるため、相対パスの読み書きは Cursor が
  実行する場所を基準にチェックされます。
- **転送ループの強制は助言にとどまります。** Cursor の `stop` hook は停止を拒否できない
  ため、core の stop hook が `block` と応答すると、adapter は代わりに後続を促す
  メッセージを表示します（opencode と同じ姿勢です）。ホストの `loop_limit` は、
  Cursor のデフォルトの 5 ではなく 10 です。これは core の自律実行で進捗がない場合の
  上限 8 をカバーします。実際の規律は conductor skill の転送ループです。
- **バックグラウンドの agent は脇役の worker です。** フォアグラウンドのチャットで
  workflow が動いている間にあなたが起動する Cursor のバックグラウンド agent
  （レビュー、テスト実行、コード変更）は、その workflow の対象外です。セッション開始時
  には workflow のコンテキストの代わりに短い注記を受け取ります。その内容は、workflow は
  フォアグラウンドのチャットのもので、`/aidlc` や AIDLC の workflow コマンドを実行せず、
  `aidlc/` や `.cursor/` 配下の AIDLC 自体のファイル（hooks、tools、skills、agents、
  `aidlc` の rules）も編集しない、というものです。`.cursor/mcp.json` のようなあなた
  自身の Cursor の設定は構いません。読み取りと
  `bun .cursor/tools/aidlc.ts engine status` も構いません。その停止には転送の促しは
  なく、そのプロンプトは人のターンに数えず、そのセッション終了は記録しません。何も
  ブロックはしません。注記が唯一の guard なので、それを無視する agent は、どの harness
  で 2 つ目のセッションがそうできるのと同じように、workflow を進めることができます。
  Cursor がバックグラウンド agent であると示すのは `sessionStart`、
  `beforeSubmitPrompt`、`sessionEnd` だけなので、adapter は会話のその後の停止のために
  このフラグを `aidlc/.aidlc-engine/sessions/cursor-subagents/` に記録し、`sessionEnd`
  で削除します。記録を書けない場合、agent は通常どおり動作し、その停止にはフォア
  グラウンド向けの促しが出ます。
- **本当のセッション終了の瞬間があります**（Codex と異なります）。`sessionEnd` が
  発火するため、`SESSION_ENDED` の audit イベントが出力されます。コンパクション前の
  検証も発火します（`preCompact`）。
- **ペルソナはネイティブの subagent です。** `.cursor/agents/` の 14 個のペルソナの
  `.md` ファイルは、frontmatter の `name` で検出されます。conductor はほとんどの
  stage ではそれらをインラインで引き受け、`task` tool で委譲します。worker agent には
  `task` tool がないため、委譲先がさらに委譲することはできません。
- **subagent の識別は再構成します。** Cursor は hook のペイロードに subagent ごとの
  識別情報を出さない（`subagentStart`/`subagentStop` イベントは文書化されていますが、
  CLI では一度も発火しません）ため、adapter は
  `aidlc/.aidlc-engine/sessions/cursor-subagents/` 配下の保護されたプロジェクトローカルな
  runtime 台帳と、独立した
  `aidlc/.aidlc-engine/sessions/.aidlc-cursor-subagent-*.json` という稼働中の委譲の
  証人を維持します。最上位の会話は `sessionStart`/`beforeSubmitPrompt` で自身を登録し
  （subagent の会話はどちらのイベントも受け取りません）、各 Task の起動はその agent を
  記録し、reviewer の読み取り scope の強制は、登録された最上位セッションではない
  会話からの呼び出しを帰属させます。親の次の同期 Task のディスパッチが、前の記録を
  引退させてログに記録します（Cursor CLI は Task の `postToolUse` を出しません）。
  reviewer が稼働している間は、親をまたぐ本当の曖昧さは常に保守的に扱うため、
  reviewer scope の強制を無効にすることはできません。委譲された tool は、祖先の削除や
  引用符なしのシェルの glob／文字クラスのパスを通じた場合を含め、コマンドが指すパスで
  台帳やディスパッチ記録を書き込み、移動、削除することも、それらを直接名指しする
  こともできません。委譲の証人が 1 つでも稼働中なのに主台帳が欠けているか読めない
  場合、委譲先 agent の帰属を失わないように、操作はフェイルクローズします。委譲先は、
  メインの会話と同じく、同じ AI-DLC のチェックと Cursor 自体の承認のもとで、ビルド、
  テスト、検索、与えられた AI-DLC コマンドを実行します。reviewer の読み取り scope か
  state-transition のチェックがその作業で有効な間は、指定したパスで台帳やディスパッチ
  記録を書き込み、移動、削除する Shell コマンドは拒否され、記録を書けない Task は
  開始しません。両方のチェックが無効化されている場合（Guard Policy off でそうなります）、
  これらの委譲先の制限はどれも適用されません。
- **生成される stage と scope の runner は、明示的な呼び出しのみです。** Cursor は、
  plugin の runner を含む生成された runner の skill に
  `disable-model-invocation: true` を受け取るため、通常のコーディングのプロンプトで
  state を変更する workflow のショートカットが自動的に有効になることはありません。
- **ユーティリティのショートカットはネイティブの skill です。** `/aidlc-status`、
  `/aidlc-jump`、`/aidlc-scope` は、2 つ目の engine の経路を作らずに、スラッシュ
  メニューでの見つけやすさを高めます。すべて `disable-model-invocation: true` を持ち、
  Cursor はユーザーが選んだ場合にのみ呼び出します。旧来の `.cursor/commands/` は
  配布しません。
- **メソッドの rule は import ではなく、読むよう指示するものです。** Cursor の rules は
  `@` import の行を展開しません。`.cursor/rules/aidlc.mdc` は常に適用され、アクティブな
  space の org/team/project ファイルを指します。4 つの
  `.cursor/rules/aidlc-phase-*.mdc` rule は agent が判断するもので、関係がある場合に
  のみ対応する phase のファイルを指します（cursor-agent で実機確認済み: phase を前提と
  したプロンプトは対応する phase の rule だけを読み込み、無関係なプロンプトは何も
  読み込みません）。`sessionStart` hook は別途、現在の workflow のコンテキストを注入
  します。5 つの rule ファイルはすべて、アクティブな space のメソッドを engine が git
  管理外にコピーした `aidlc/.aidlc-engine/active-memory/` を読みます。
  `/aidlc space <name>` はそのコピーを書き換え、rules は書き換えません。
- **Construction の swarm は task tool のファンアウトとしてのみ実行されます**
  （`AIDLC_USE_SWARM=1` は何もしないことを明示的に通知します。Workflow tool は
  存在しません）。
- **ステータス行やウェルカムメッセージはありません** - `/aidlc-status`（または
  `/aidlc --status`）と gate の進捗行を使ってください。
- **Tab 補完はこのインストールの影響を受けません** - 設定にかかわらず、Cursor 自体の
  モデルで動作します。
- **権限**: `.cursor/cli.json` は AI-DLC 自体の workflow コマンドだけを事前承認します。
  engine コマンド、`doctor`、`version`、`status`（および `--doctor`、`--version`、
  `--status` の表記と、`--verbose` 付きの doctor）、`config --help`、`config --show`、
  読み取り専用の `config <section> --show`（`--json` の有無を問わない）と `--help` の
  形式、チェックを再びオンにする操作
  （`config flags --clear-bypass <switch> --yes`）、および `aidlc-*.ts` の tool です
  （プロジェクトレベルの `cli.json` が持つのは権限だけです）。ネイティブインストールは、
  インストール済みの `aidlc` コマンドとして実行する同じコマンドと、`aidlc engine ...` を
  事前承認します。その他のすべてのシェルコマンドは、あなたの Cursor の承認設定に
  従います。他のあらゆる `config` の変更（チェックをオフにすることも含む）、マシン上の
  AI-DLC インストールを変更するコマンド（`use`、`update`、`rollback`、`uninstall`、
  `system`）、その背後の tool スクリプトも含まれます。
- **MCP サーバー**: 同梱はありません。必要な場合は `.cursor/mcp.json` に自分で設定して
  ください。
- **ヘッドレスの `agent -p` 実行は承認ゲートを通過できません。** 人の在席の記録は
  `beforeSubmitPrompt` に載っており、Cursor は対話的な送信に対してのみこれを発火します
  （cursor-agent 2026.07 で確認）。そのため print モードの実行は `HUMAN_TURN` を記録
  せず、gate のある stage は、無人のモデルが自分の作業を承認することを許すのではなく、
  設計どおり承認を拒否します。ヘッドレスモードは、読み取り専用のユーティリティ
  （`--status`、`--doctor`、`--version`）と、自律実行の Construction（gate に人がいない
  ため対象外）に使ってください。gate のある workflow は対話型の Cursor セッションで
  実行してください。これはフレームワークの在席 gate の性質であり、Cursor の制限では
  ありません。どの harness も、人のプロンプトのイベントから在席を記録します。
- **セッション内の設定は対話形式です。** Cursor のチャットで `/aidlc --config [section]`
  を使うと、conductor が選択内容を集めてから、正確で決定論的な config フラグを適用
  します。

## インストールの確認

```bash
bun .cursor/tools/aidlc-utility.ts doctor        # all checks pass on a fresh copy in a git repository
agent -p "/aidlc --status" --output-format text --trust   # /aidlc --status through the CLI
```

doctor の Cursor 固有のチェックは、`.cursor/hooks.json` の hook の配線、
`.cursor/cli.json` の AI-DLC コマンドの事前承認、`.cursor/rules/aidlc.mdc` の常設の
rule、4 つすべての phase rule のポインタ、そしてプロジェクトが git リポジトリに
あるかどうかです。

> **スクリプトの落とし穴: Cursor CLI は常に 0 で終了します。** ヘッドレスの
> `agent -p "<prompt>"
> --output-format text --trust` は、実行がエラーになっても終了コード 0 を返すため、
> CI のチェックは終了ステータスではなく、出力されたテキストを検証してください。
> 名前を指定したモデル（`--model`）には有料プランが必要です。ない場合は `Auto` を
> 使ってください。

## 次のステップ

インストールと確認は終わりましたか。方法論はどの harness でも同じです。
harness に依存しない章を読み進めてください。

- [Your First Workflow](../02-your-first-workflow.md) - 注釈付きのエンドツーエンドの実行例。
- [Phases and Stages](../04-phases-and-stages.md) - 5 つの phase と 33 個の stage。
- [Scopes, Depth, and Test Strategy](../05-scopes-and-depth.md) - 実行を適切な規模にする。
- [Glossary](../glossary.md) - すべての用語の定義。

その他の harness: [opencode での AI-DLC](opencode.md) · [harness ファミリーの索引](README.md)。
