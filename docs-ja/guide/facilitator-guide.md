# ファシリテーターガイド

このページは、AI-DLC のワークショップを運営する人や、チームの最初の workflow を
支援する人向けです。当日前に確認すること、実行を小さく保つ方法、チームが
行き詰まったときの対処を扱います。参加者は代わりに
[Onboarding](onboarding.md) を読んでください。

---

## ワークショップ前: 準備完了の合格基準<a id="before-the-workshop-the-readiness-pass-mark"></a>

チームに AI-DLC をインストールして問題があれば報告してもらうだけでは不十分です。
hook がまったく動かないマシンは何も報告せず、ほとんどの harness では、
インストール直後の `aidlc doctor` は、どの hook もまだ実行される機会がない段階で合格します。
マシンの準備ができたと言えるのは、実際の workflow の stage を 1 つ実行し、
doctor が hook の発火を示したときだけです。

次の手順を、参加者の各マシンで、チームが作業するフォルダで実行します。
フォルダの信頼と hook の設定はフォルダごとなので、使い捨てのフォルダでは
証明できる範囲が狭くなります。

1. **プロジェクトをセットアップする。** プロジェクトフォルダのターミナルで
   `aidlc config --harness <name>`（例: `copilot`）を実行します。
   `Setup check - N of M sections need you.` という表が表示され、指摘された項目を
   順に案内するかどうかを提案されます。
   - 合格: `Runtime` の行が `[ok]` と `hook PATH ready` を示し、
     `Trust` の行が `[ok]` を示す。`Runtime` の行が
     `on this shell's PATH only` を示す場合も、そのターミナルからツールを起動するなら
     合格です。Copilot では、Copilot CLI がフォルダを信頼していないと `Trust` の行が
     `[needs]` になります。また VS Code 独自のスイッチは確認できないため、
     手で確認してください。
     [Windows 上の GitHub Copilot](#github-copilot-on-windows) を参照してください。
   - `Models` や `Providers` が `[needs]` でも、hook は止まりません。何を回答するかは
     [Troubleshooting](15-troubleshooting.md#native-install-channel) の
     `Models` と `Providers` の行を参照してください。
   - GitHub Copilot、Cursor、Kiro IDE では、`Models` の行は `[ok]` となり、
     ホストの名前が示されます（例: `every agent uses your GitHub Copilot
     session's model and effort`）。そこでどのモデルと effort を選ぶかは、当日前に
     チームと合意してください。Opus を使えないチームは、medium の effort から
     始めてください。
     [Choosing a Model and Effort](18-install-and-lifecycle.md#choosing-a-model-and-effort)
     を参照してください。
2. **インストールを確認する。** `aidlc doctor` を実行します。
   - 合格: 要約行が `0 problems` を示す。
   - 警告はすべて読んでください。`Runtime hook PATH` の警告は、ホストが `aidlc` を
     見つけられないまま hook を起動するおそれがあることを意味します。まずこれを
     直してください。GitHub Copilot と Kiro IDE では、フォルダで最初のチャットをする前は
     `AIDLC hooks have not run in this project yet` が出るのは想定どおりです。
     hook が動くかどうかは手順 4 でわかります。
3. **stage を 1 つ実行する。** 同じフォルダで harness を開き、使い捨ての
   workflow を開始します。例:

   ```text
   /aidlc express Add a --version flag to the CLI
   ```

   （Codex CLI では `$aidlc`。）initialization の stage は自動で実行されます。
   最初の実質的な stage が何かを尋ねてきたら（質問か承認）、harness の表示に
   従って回答します。選択ピッカーが出る場合（Claude Code、Codex CLI）は選択肢を選び、
   選択肢に番号が振られる場合（GitHub Copilot など）は、番号か回答をチャットに
   入力します。GitHub Copilot で、AI-DLC の hook がこのプロジェクトで動いていないと
   agent が言ったら、指摘されたスイッチをワークショップ前に直してください。
4. **hook が発火したことを確認する。** ターミナルに戻り、
   `aidlc doctor --verbose` を実行します。
   - 合格: `Hooks last fired:` の行に、hook 名と現在の時刻が並んでいる
     （例: `plan-approval-guard` と `continue-workflow`）。
   - 不合格: `Hooks have never executed although this workflow has progressed`、
     または `Hook heartbeat data` の行がどの hook も発火していないと示す場合、
     このマシンではホストが AI-DLC の hook を実行していません。ワークショップ前に
     直してください。
   - 準備未完了: `Hook failures, the latest within the last day` の警告は、
     hook がその場で報告できない失敗に遭遇したことを意味します。理由はその行に
     示されます。
   - 準備未完了: `Your replies are not being recorded: ...` の警告は、
     あなたの回答が AI-DLC に届いておらず、後で承認が拒否されることを意味します。
     fix の行に、このツールで取るべき手順が示されます。
5. **テストを片付ける。** チャットで、テスト作業の名前を指定して
   `/aidlc intent archive <name>` を実行します（名前は `/aidlc intent` で一覧できます）。
   何も削除されません。次の `/aidlc` は、どの作業を続けるかを尋ね、
   残っていなければ新しい作業の説明を求めます。hook が部分的にしか動かないマシンでは、
   チャットがこれを拒否することがあります。その場合は代わりに、自分のターミナルで
   `aidlc engine intent archive <name>` を実行してください。

ワークショップの 1 週間前に、各チームに参加者マシンでの手順 1、2、4 の出力を
提出してもらいます。チームの手間は数分で、hook、PATH、フォルダの信頼が
正しくつながっているかがわかります。

`workshop` scope（`/aidlc workshop`）は、ファシリテーターが進行するグループセッション
そのもの向けです。23 stage の実行であり、準備確認ではありません。

---

## ワークショップ前: ビジョンメモと技術環境メモを持参してもらう

各チームに、短いメモ 2 つを最初のセッションに持参してもらいます。これにより、
最初の 1 時間が、質問に答える時間から、答えを確認する時間に変わります。

- **ビジョンメモ**: 何を誰のために作るのかを 1 段落、最初のリリースに入る機能、
  入らないもの、まだ決まっていないとわかっている質問。当日は最初の依頼に入れます:
  `/aidlc workshop Read ./vision.md and build what it describes`
  （Codex CLI では `$aidlc workshop ...`）。[Writing a Vision Document](writing-inputs/vision-document-guide.md) を参照してください。
- **技術環境メモ**: 言語とバージョン、フレームワーク、テストツール、
  クラウドとデプロイモデル（または "local only"）、禁止ライブラリとその理由と代わりに
  使うもの、セキュリティの基本、典型的なエンドポイント、関数、テストの短い例を
  1 つずつ。最初の実行の前に
  `aidlc/spaces/default/knowledge/aidlc-shared/technical-environment.md` として
  保存すると、すべての stage が読みます。
  [Writing a Technical Environment Document](writing-inputs/technical-environment-guide.md)
  を参照してください。

どちらのガイドも冒頭に短縮版があり、ワークショップにはそれで十分です。既存の
コードベースで作業するチームは、今回の作業で変えてはならないものを
ビジョンメモに追加します。

---

## 脇の作業は小さく保つ: scope を指定する

単に `/aidlc <description>` とすると、agent はその文言から plan を提案するか、
plan の組み立てを申し出ます。デフォルトの `classic` は、セットアップ後の 30 stage の
うち 15 を実行します。平易な言葉で書いたバグ報告には、通常 `bugfix` が提案されます。
agent が代わりに組み立てを申し出た場合、申し出の横の一覧では `bugfix` が最初に
挙げられますが、デフォルトを選ぶとずっと大きな workflow が実行されます。
scope を最初の単語として指定してください。

| 脇の作業の内容 | 入力 | Stage 数 |
|---|---|---|
| 修正方法がわかっている既知のバグ | `/aidlc bugfix <what is broken>` | 6 / 30 |
| 小さな変更、または手早いエンドツーエンドの試行 | `/aidlc express <the change>` | 7 / 30 |

`feature` はすべての stage を実行します（30 / 30）。本番向けの機能に適していて、
脇の作業には向きません。すべての scope は [Workflow Profiles](workflow-profiles.md) を参照してください。

脇の作業は専用のプロジェクトフォルダで始めて、チームのメインの workflow と
混ざらないようにします。

キックオフで参加者にこう伝えます: 予定したユースケース以外の脇の作業は、
デフォルトではなく `bugfix` か `express` を使う。

---

## 質問を減らす: depth

depth は、各 stage が尋ねる質問の数と、文書の長さを決めます。`Standard` の
depth では stage は約 5 から 8 問を目安にし、`Minimal` では約 2 から 4 問が
目安です。これは目標であって上限ではありません。あいまいな回答や矛盾には、
やはり追加の質問があります。

- workflow の途中なら、`/aidlc --depth minimal` と入力します。実行中の
  workflow の depth が変わります。
- 開始時なら、scope の後に追加します。例:
  `/aidlc classic --depth minimal <the work>`

`bugfix`、`express`、`poc`、`refactor`、`security-patch` は、すでに
`Minimal` がデフォルトです。`classic`、`feature`、`workshop` は `Standard` が
デフォルトです。
[Scopes and Depth](05-scopes-and-depth.md#the-3-depth-levels) を参照してください。

---

## 停止を減らす: learnings と要約の確認

`workshop` は、すべての stage で 2 つの確認を行います: `Looks correct` の要約確認と、
グループが agent を訂正した後の "Keep that for next time?"（次回のために残しますか）という
learnings の質問です。会場では、グループが必要とする以上の停止になりがちです。
作業開始時に両方を無効にします。

```
/aidlc workshop --learnings off --summary-confirmation off <the work>
```

質問と承認ゲートは引き続き実行されます。learnings を無効にすると、この実行の
内容は project や team のメモリに何も保存されません。要約の確認を無効にすると、
回答の読み違いは、成果物が書かれる前ではなく承認ゲートで見つかることになります。
学習ループを教えることがセッションの内容に含まれる場合は、learnings を有効のままに
してください。
[Fewer stops](05-scopes-and-depth.md#fewer-stops-for-a-workshop-or-small-work)
を参照してください。

---

## Construction: Unit を 1 つずつ

Inception が作業を複数の Unit に分割した場合、Construction の実行方法は
2 つあります。

- `unit-major`: 1 つの Unit が設計 stage と Code Generation を終えてから、次の
  Unit を始める。チームは動くコードを早く目にできる。
- `stage-major`: どの Unit も次に進む前に、全 Unit が 1 つの stage を通る。そのため
  Unit が 6 つあるチームは、各 stage で 6 組の質問に答える。scope が walking
  skeleton を作る場合は、その最初の Unit だけは残りより先にコードまで進む。

作業を Unit に分割してコードを書く scope の新しい単独 workflow は、作成時に
`Construction Iteration: unit-major` を記録します。Construction を始める前に、
その作業の `aidlc-state.md`（`aidlc/spaces/<space>/intents/` の下）を開き、
この行を確認してください。`stage-major` と書かれているか、行がない場合
（これも stage-major を意味します）は、Inception のうちに切り替えます。agent に
頼むか、プロジェクトフォルダで次を実行します。

```bash
aidlc engine state set-construction-iteration unit-major
```

これが `Select Construction Execution: serial` で拒否された場合、その作業は Unit を
並列に構築する設定です。先に
`aidlc engine state set-construction-execution serial` を実行してから切り替えます。

Construction の開始後は、チャットで伝えます（「ここからは Unit を 1 つずつ
作って」）。agent はすぐに切り替えて、元に戻す方法を伝えます。完了済みの Unit の
成果は保たれます。
[Construction order and execution](12-cli-commands.md#construction-order-and-execution)
を参照してください。

ファシリテーターが構築している単独の作業を、参加者が自分のクローンで開くと、
AI-DLC は、空いている Unit を自分のものとして引き受けるか、作業全体を引き継ぐか、
見守るかを提案します。参加者が Unit を引き受けると、ファシリテーターの次の
ステップで 1 行の通知が出て（"<name> took checkout-ui; this
session carries on with the rest, one Unit at a time, and you can ask to sign
off each taken Unit's result yourself before it counts as done."、意味: <name> が checkout-ui を引き受けました。このセッションは残りを Unit 1 つずつ進めます。引き受けられた各 Unit の結果は、完了扱いになる前にあなた自身が承認するよう依頼できます）、
何も尋ね直されることなく、作業はチーム作業として続きます。
[A second person on solo work](workshop-mode.md#a-second-person-on-solo-work-and-the-leads-sign-off)
を参照してください。

---

## 復旧手順<a id="recovery-playbook"></a>

再試行しても同じ拒否が返る、agent がコマンドを繰り返して同じエラーになる、
agent が実行する `aidlc` コマンドがすべて拒否される、といった状態は、チームが
行き詰まっています。こうしたループは待っても解消せず、agent が考えて抜け出すことも
できません。

### 1. ループを止める

agent を停止します（チャットの停止ボタン、またはターミナル型の harness では Esc）。
再試行のたびに、数分の時間とクレジットがかかります。

### 2. 自分のターミナルで診断レポートを取得する

自分で（agent を介さずに）ターミナルを開き、プロジェクトフォルダに移動して、
次を実行します。

```bash
aidlc doctor --export
```

AI-DLC のチェックは、agent の行動に対して働きます。自分のターミナルで入力する
コマンドは agent の行動ではないため、agent が試すコマンドがすべて拒否される場合でも
これは動作します。doctor は、機密情報を伏せたレポートを `aidlc/diagnostics/` の下に
書き出して、そのパスを表示します。レポートにはソースコードも文書の本文も
含まれません。問題を報告するときに添付してください。
[Sharing a Diagnostic Report](15-troubleshooting.md#sharing-a-diagnostic-report)
を参照してください。

### 3. fix の行を読む

`aidlc doctor` は、すべての問題と警告の下に `fix:` の行を表示します。何よりも先に
それに従ってください。

### 4. 症状を照合する

| チームに見える状況 | 対処 |
|---|---|
| workflow が待機して先に進まない | 質問か承認ゲートが表示されていれば、あなたを待っています。表示内容に回答します（挙げられた選択肢の 1 つ、または gate では **Approve** / **Request Changes**）。どちらも表示されず、agent がまだバックグラウンドで作業中だと言う場合は、終わるまで待ちます。`/aidlc --status` で現在位置がわかります。stage を抜けるには、`/aidlc --stage <slug>` でジャンプします。 |
| 回答や承認が記録されない、または doctor が hook が一度も実行されていないと言う | ホストが AI-DLC の hook を実行していません。doctor が指摘する項目（PATH、フォルダの信頼、hook の承認、選択中の agent）を直し、harness を再起動して、準備完了の合格基準をもう一度実行します。 |
| Code Generation 中に agent の `aidlc` コマンドが拒否され、そのコマンドが `cd <path>;` で始まっている | agent に、各 `aidlc` コマンドを前に何も付けず単独で実行するよう依頼します。このチェックは、既存のフォルダをフルパスで指定する `cd` がコマンドの前にある場合はそれを読み取り、コマンドをそのフォルダで実行したものとして判定します（Windows では Git Bash の `cd /c/path` もフルパス扱いです）。相対パス、変数、`cd C:\path` のような引用符のない Windows パス（`;` でつないだ PowerShell の行でのみ読み取れる）など、読み取れない `cd` は拒否します。単独の `aidlc --status`、`aidlc doctor`、`aidlc engine orchestrate next` は許可されます。古いビルドは現在のフォルダを離れる `cd` をすべて拒否し、一部はこの状態で単独の `aidlc --status` と `aidlc doctor` も拒否します。次の行に進んでください。 |
| plan を承認した後も、Code Generation の作業が `AI-DLC is not on the build step` または `the Code Generation step went out of date` で拒否される（Unit を並列構築中は `a change goes through only inside one Unit's own prepared worktree`） | まず、拒否メッセージが挙げるコマンドを、書かれたとおりに単独で agent に実行させます。拒否メッセージは、このインストールでの実行形式でコマンドを示します: ネイティブインストールでは `aidlc engine orchestrate next`、コピーインストールでは `bun <harness-dir>/tools/aidlc-orchestrate.ts next`。拒否メッセージが plan は承認済みだと言う場合、誰ももう一度承認する必要はありません。同じ拒否が返る場合は、下の最終手段を使います。`/aidlc --plan-approval off` や Guard Policy の `off` では、この拒否は解除されません。ただし例外が 3 つあります。Guard Policy が `off` の場合、チャットの圧縮で脇に置かれたビルドステップは、plan が承認済みならそのまま自動で進むため、この拒否はそこでは現れません。Guard Policy が `relaxed` か `off` の場合の開いている Code Generation の gate でも現れず、作業は承認済みの plan から進みます。Unit を並列構築中は、fence を下げると書き込みが脇に退く旨の行とともに通り、fence が有効な場合、Unit のコードは `.aidlc/worktrees/` の下の準備済み worktree に置くべきもので、そこでは通ります。 |
| 会話が長くなった、または混乱している | 新しいチャットを開き、`/aidlc --resume` と入力します。workflow は古い会話からではなく、ディスク上のファイルから続行します。 |

### 最終手段: Plan Approval のチェックを無効にする

`AIDLC_DISABLE_PLAN_APPROVAL_GUARD` は、Code Generation 中に作業を拒否するチェックを
無効にします。人がセッションを見ている間に限り、かつ誤った拒否を通過するためだけに
使ってください。

最も手早い方法は、再起動が不要です。チャットで伝えます（「このプロジェクトの
plan 承認チェックを無効にして」）。agent が下のコマンドを実行し、あなたが
依頼した直後なので、チェックはそれを通します。または、プロジェクトフォルダの
ターミナルで自分で実行します。

```bash
aidlc config flags --bypass AIDLC_DISABLE_PLAN_APPROVAL_GUARD --local --yes
```

これは workflow の実行中にも効き、このマシンのこのプロジェクトのすべての
workflow で、agent の次の行動からチェックが無効になります。その後 AI-DLC は、
このチェックが何のためのものか、いつから無効になっているかをチャットで伝え、
再び有効にすることを提案します。無効である間は、すべてのチャットの開始時に
これを繰り返します（セッション開始時のコンテキストを表示しない opencode を除く）。
チームが問題を抜けたら、すぐにその提案に自分の言葉で答えるか、同じコマンドの
`--bypass` を `--clear-bypass` に置き換えて実行してください。

または、harness を起動する環境に `AIDLC_DISABLE_PLAN_APPROVAL_GUARD=1` を設定します。
これは、その環境で起動した harness のすべての workflow に適用されます。hook は
その環境から値を読むため、harness を起動する前に設定してください。

- まず、harness のウィンドウをすべて閉じます。
- VS Code を使う Windows PowerShell の場合:

  ```powershell
  $env:AIDLC_DISABLE_PLAN_APPROVAL_GUARD = "1"
  code C:\path\to\project
  ```

- macOS または Linux の場合: `AIDLC_DISABLE_PLAN_APPROVAL_GUARD=1 code /path/to/project`
  （`code` の代わりに harness 自身のコマンドでもかまいません）。

チームが問題を抜けたら、すぐにこの変数なしで harness を起動し直してください。

どちらの方法でも、チェックが無効な間は、workflow の監査証跡に無効だったことが
記録されます（`GUARD_DISABLED`）。

### 方針を切り替えるとき

チームは AI-DLC のデバッグをしに来たのではありません。この手順を一通り試した後も
同じ失敗に 2 回当たったら、そこで中止します。診断レポートを保管し、チームを
代替プラン（例えば、そのマシンで準備完了の合格基準を満たした harness）に移します。
切り替えが数分で済むように、代替プランはワークショップ前に合意しておいてください。

---

## 各 harness が workflow を強制する度合い<a id="how-strongly-each-harness-enforces-the-workflow"></a>

AI-DLC はどこでも同じ engine を実行しますが、ホストごとに hook に与える権限が
異なります。権限の弱い行ほど、workflow は agent が指示に従うことに依存し、
失敗を見落としやすくなります。

| Harness | 質問の表示方法 | AI-DLC は agent の行動を拒否できるか | ターンの終了時 | hook が実行される条件 | 知っておくべき不足 |
|---|---|---|---|---|---|
| Claude Code | ネイティブのピッカー。ピッカーの回答はあなたのターンとして扱われる | はい、すべてのチェック | ステップが報告されるまで workflow を継続させる | セットアップ後にそのフォルダで Claude Code を起動し、`"disableAllHooks": true` の設定や組織ポリシーで止められていない（doctor が確認） | 特になし |
| Codex CLI | ピッカー。代替は番号付きの文章。ピッカーの回答は有効 | はい、すべてのチェック | workflow を継続させる | プロジェクトの hook が信頼されている（対話での信頼確認 1 回、または同梱の信頼シード） | AI-DLC のステータスラインは、プロジェクト全員に適用されるプロジェクトの選択（`$aidlc --statusline on`） |
| GitHub Copilot（CLI と VS Code） | 番号付きの文章。回答を入力する。ピッカーの回答は無効なため、workflow の実行中はピッカーを拒否する | はい、Copilot の拒否チャネル経由。CLI では実環境で検証済み。VS Code では文書化されているが実環境では未検証 | workflow を継続させる | VS Code では、ワークスペースが信頼され、Chat: Use Hooks がオン（組織が無効にできる）。Copilot CLI では、フォルダが `trustedFolders` にある。ホストが起動時に持つ PATH に `aidlc` が必要 | ステータスラインなし。そのフォルダで Copilot のチャットを開始するまで doctor は警告し、あなたのメッセージに対して hook が動いていなければチャットがそう伝える。それでも完全な準備確認は、実際の stage とあなたの返答 |
| Cursor | 番号付きの文章 | はい | ターンを保持できない。リマインダーは後続のメッセージとして届く | プロジェクトが git リポジトリ内にあり、フォルダが信頼されている（doctor がリポジトリを確認） | ヘッドレスの `agent -p` 実行は承認ゲートを通過できない。ステータスラインなし |
| Kiro CLI | 番号付きの文章 | はい | 対話セッションでは workflow を継続させる。`--no-interactive` の実行では不可 | `aidlc` agent がアクティブ | ステータスラインなし。セッション終了と圧縮前の hook なし |
| Kiro IDE | 番号付きの文章 | 一部: Plan Approval、review-freeze、状態遷移のチェック、ターミナルコマンドのチェック。レビュアーの読み取り scope のチェックは hook ではない。その作業でチェックが有効な間、Kiro は AI-DLC が書くレビュアーのコピーを通じて、各 Unit のレビュアーをその Unit に制限する | ターンを保持できない。agent 自身の指示が workflow を継続させる | フォルダが信頼され、ウィンドウを再読み込みし、`aidlc` agent が選択されている（hook が実行されるまで doctor は警告） | ステータスラインなし |
| opencode | 番号付きの文章 | はい | ターンを保持できない。リマインダーは新しいプロンプトとして送られる | AI-DLC の plugin がインストールされている（doctor が確認） | セッション終了イベントなし。ステータスラインなし |

ステータスラインがない場合は、`/aidlc --status`（Codex CLI では
`$aidlc --status`）と、各 gate の進捗行を使います。詳細は
[Running on other harnesses](harnesses/README.md) の各 harness の章にあります。

---

## Windows 上の GitHub Copilot<a id="github-copilot-on-windows"></a>

多くのワークショップは、Windows の VS Code で Copilot を使います。当日前に次を
確認してください。

- **通常の PowerShell ウィンドウからインストールする。**「管理者として実行」で
  開いたウィンドウは使いません。その後 VS Code を閉じて開き直し、ターミナルと
  hook が新しい PATH を参照できるようにします。[Install](18-install-and-lifecycle.md#install) と
  [Windows PowerShell](18-install-and-lifecycle.md#windows-powershell) を参照してください。
- **VS Code のバージョン。** `code --version` を実行します。AI-DLC には 1.130 以降が
  必要です。doctor が確認するのは任意の Copilot CLI のバージョンだけで、
  VS Code は確認しません。
- **フォルダの信頼。** Copilot CLI は、`config.json` の `trustedFolders` の一覧が
  対象とするフォルダ（そのフォルダか、上位のフォルダ）でのみ、リポジトリの hook を
  実行します。プロジェクトフォルダで一度 `copilot` を実行して "Yes, and remember this
  folder for future sessions" を選ぶか、フォルダのフルパスを自分で追加します。
  doctor は CLI と同じ場所（Windows では `%USERPROFILE%\.copilot`、または
  `COPILOT_HOME`）のファイルを読み、フォルダが対象外なら警告します。VS Code は
  この一覧を読みません。VS Code の hook は、Chat: Use Hooks 設定がオンの信頼された
  ワークスペースでのみ実行され、この設定は組織が無効にできます。doctor はどちらも
  確認できないため、両方を VS Code で確認してください。
- **`aidlc` コマンドは単独で実行する。** セッションの開始時に、agent にこう伝えます:
  "Run each aidlc command on its own, without cd in front."（各 aidlc コマンドは、前に cd を付けず単独で実行してください）。Code Generation 中は、
  `cd C:\path && aidlc --status` のようなコマンドは拒否されますが、単独の
  `aidlc --status` は許可されます。
- **入力で回答する。** 番号か回答をチャットに入力します。workflow の実行中は、
  ピッカーの回答は拒否されます。
- **各 Windows マシンで[準備完了の合格基準](#before-the-workshop-the-readiness-pass-mark)
  を実行する。** そのマシンの VS Code が hook を実行することを証明できる、唯一の
  確認です。

Copilot のその他のセットアップは、
[AI-DLC on GitHub Copilot](harnesses/copilot.md) を参照してください。

---

## 関連資料

- [Onboarding](onboarding.md) - 参加者の最初の 1 週間
- [Multi-Team Construction and Workshop Mode](workshop-mode.md) - 1 つの intent の Unit を複数のチームで構築する
- [Workflow Profiles](workflow-profiles.md) - すべての scope と使いどころ
- [Writing a Vision Document](writing-inputs/vision-document-guide.md) と [Writing a Technical Environment Document](writing-inputs/technical-environment-guide.md) - 事前準備の 2 つのメモ
- [Troubleshooting](15-troubleshooting.md) - 症状と対処
