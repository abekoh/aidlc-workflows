# Skill と runner コマンド

**AI-DLC はコマンドの集まりです。** `/aidlc` orchestrator に加えて、一語で入力できる runner コマンド一式があります。scope ごとに 1 つ、stage ごとに 1 つ、セットアップ用に 1 つです。これらは orchestrator がすでに公開している機能の一部へ直接入るための便利な入り口です。`/aidlc` だけでフレームワーク全体を利用することも、フラグを省いて使いたい入り口を直接入力することもできます。

> **Harness に関する注記。** この章は Claude Code の画面を前提にしています。skill は
> `.claude/skills/` の下にあり、ピッカーから先頭に `/` を付けて入力します。Kiro は同じ
> runner 一式を `.kiro/skills/` の下に同梱します（入力はやはり `/`）。Codex は
> `.agents/skills/` に配置し、`$` を付けて入力します（`$aidlc-bugfix`）。runner の*一式*と
> それぞれの動作は harness 間で同一で、違うのはディレクトリと接頭辞だけです。
> [Running on other harnesses](harnesses/README.md) を参照してください。

---

## 多くの skill、1 つの engine

この実装が同梱するコマンドは、すべて `.claude/skills/` 配下の skill です。どれも同じ決定的な engine を動かします。違いは、開始前に何を組み込んでおくかだけです。

- **`/aidlc`** - 完全な orchestrator。フラグは組み込まれていません。やりたいことを説明すると、agent がそのための計画を提案し、あなたが確認すると、計画内のすべての stage を完了まで進めます。最もよく使うコマンドです。
- **Scope-runner** - `/aidlc-bugfix`、`/aidlc-express`、`/aidlc-feature`、`/aidlc-mvp`、`/aidlc-security-patch`。同じ完全な workflow を、scope を固定し、計画の提案なしで実行します。
- **Stage-runner** - `/aidlc-domain-design`、`/aidlc-code-generation`、ほか 28 個。1 つの stage を単独で実行し、メインの workflow には一切触れません。plugin が所有する stage は、`/test-pro-integration` のように、plugin の接頭辞が付いた名前そのままのコマンド名を使います。
- **`/aidlc-init`** - 作業を開始します。`--scope <name>` と説明を付けると、1 ステップで intent を作成し（Initialization phase 全体を実行し）、停止します。`--scope <name>` だけの場合はまだ何も作成せず、何のための作業かを尋ね、あなたの回答で開始します。説明だけの場合は、まず `/aidlc` と同じ計画の提示を行い、その後は `/aidlc` と同じように続行します。`/aidlc` と違い、scope 名で始まる説明（"feature flags for billing"）も説明として読み取られます。進行中の作業はそのまま残り、新しい作業はその横で始まります。
- **Session skill** — `/aidlc-session-cost`、`/aidlc-replay`、`/aidlc-outcomes-pack`。workflow を読み取り専用で表示するもので、[Session Management](11-session-management.md) で扱います。
- **`/aidlc-compose`** - 適応型の composer。タスクを読み取り、それに合う stage を提案し、あなたの承認後に独自の計画として実行します。`/aidlc compose` と同じです。[The Adaptive Composer](05-scopes-and-depth.md#the-adaptive-composer) を参照してください。
- **`/aidlc-knowledge`** - DocumentKB。チーム自身の文書（PDF、Word ファイル、Markdown、プレーンテキスト）を space ごとのカタログに索引化し、agent が引用できるようにします。session skill と同じく単独で動きますが、読み書き可能です。カタログを変更し、文書の audit イベントを発行します（workflow の state は決して変更しません）。操作は `/aidlc knowledge <verb>` と同じです。各 verb については [CLI Commands](12-cli-commands.md) を参照してください。
- **`/aidlc-issue-report`** - 実行がうまくいかなかったとき（何がおかしいのかうまく説明できない場合でも）に使います。AI-DLC と使用中の AI ツールがこのマシンに残したもの（audit record の全行、state、hook の健全性、doctor の指摘、このプロジェクトに関するツール自身のチャットログのイベント）を 1 つのフォルダーに集め、AI-DLC チームに送って分析してもらえるようにします。あなたの名前、会社やプロジェクトの詳細、あなたや agent が書いた内容はラベルに置き換えられます（同じ値の繰り返しには同じラベルが付くので、チームは繰り返しを把握できます）。このコマンドは診断を行いません。フォルダーを渡す前に確認し（人、会社、マシンを特定できそうな値が残っていれば拒否します）、表紙を一度読んで送ってよいと言うようあなたに求めます。自分から何かを送信することはありません。Codex では `$aidlc-issue-report` と入力します。それ以外では、issue report がほしいと頼むだけでもかまいません。[Troubleshooting](15-troubleshooting.md) を参照してください。

runner がすることは、すべて `/aidlc` にフラグを付ければ実行できます。runner はパッケージングにすぎません。`/aidlc-bugfix` と入力でき、`/` メニューに表示されるのは使い勝手がよいというだけのことです。runner をすべて削除してもショートカットがなくなるだけで、機能は残り、`/aidlc` のフラグから利用できます。

生成された runner は、ホストが許す限り**明示的な呼び出し専用**です。Claude Code、Cursor、GitHub Copilot（VS Code と CLI）では、各 runner に `disable-model-invocation: true` が付きます（Codex では `agents/openai.yaml` の `allow_implicit_invocation: false`）。そのため agent が自分から runner を起動することはなく、その説明はモデルが毎ターン読む skill 一覧にも載りません。runner はあなたが入力して起動します。ヘッドレスの `copilot -p "/aidlc-bugfix ..."` でも runner は実行されます。Copilot は入力された行をテキストとして agent に渡し、同梱の `AGENTS.md` がその runner のファイルを読むよう agent に指示しているためです。Kiro CLI、Kiro IDE、opencode にはそのような設定がないため、そこでは agent が自分で runner を起動することもできます。`/aidlc` は runner ではなく、agent は引き続き利用できます。

---

## Scope-runner — 問題の種類ごとの名前付きの入り口

scope-runner は、1 つの scope を固定して完全な workflow を実行します。どんな種類の作業かがすでに分かっていて、計画の提案を省きたいときに使います。

```
/aidlc-bugfix          Fix a specific bug
/aidlc-express         Lightest run: requirements to deploy, no design pass, no reviewers
/aidlc-feature         Full lifecycle for new features, practical depth
/aidlc-mvp             Skip operations, ship the core
/aidlc-security-patch  CVE response
```

それぞれは orchestrator に `--scope` を渡すのとまったく同じです。

```
/aidlc-bugfix          ==  /aidlc --scope bugfix
/aidlc-express         ==  /aidlc --scope express
/aidlc-feature         ==  /aidlc --scope feature
```

`/aidlc` に渡すのとまったく同じように、説明やフラグをそのまま渡せます。

```
/aidlc-bugfix The profile API returns 500 when display_name is null
/aidlc-feature --status
```

**runner を同梱する core の scope は 5 つです** — 利用頻度が高く、scope ファイルに `runner: true` が指定されているものです。フレームワークは全部で 11 の scope を定義しています（[Scopes, Depth, and Test Strategy](05-scopes-and-depth.md) を参照）。それ以外の `enterprise`、`poc`、`infra`、`refactor`、`classic`、`workshop` は、いつでも orchestrator から利用できます。plugin が所有する scope も `runner: true` を指定できます。その runner は、`/test-pro-validation` のように、plugin の接頭辞が付いた scope 名そのままを使います。

```
/aidlc --scope enterprise
/aidlc --scope poc
```

workflow が一度始まると、その scope は `aidlc-state.md` に固定されます。そのため同じ runner を再実行すると、workflow は最初からやり直すのではなく再開されます。別の scope で実行するには `/aidlc --scope <name>` を使います。

---

## Stage-runner — 1 つの stage だけを実行し、workflow はそのままにする

stage-runner は **1 つの stage を単独で**実行します。その stage に設定された agent と reviewer を使い、合成された完了記録（synthetic completion）を残し、workflow の learnings や承認ゲートなしで停止します。メインの workflow の `Current Stage` を進めることはありません。この分離はツール自体が強制します。

```
/aidlc-domain-design
/aidlc-code-generation
/aidlc-requirements-analysis
/aidlc-reverse-engineering
```

それぞれは `/aidlc --stage <slug> --single` をまとめたものです。

```
/aidlc-code-generation    ==  /aidlc --stage code-generation --single
```

### どんなときに使うか

- **workflow にコミットせずに、方法論の一部だけを適用する。** ある問題の要件分析はしたいが、ライフサイクル全体を進める準備はできていない。`/aidlc-requirements-analysis` を実行し、成果物を受け取って終わりです。
- **あなた自身が orchestrator である。** 手作業で順番を決めながら作業していて、目の前の stage だけをフレームワークに実行させたい場合です。人が主導し、フレームワークは 1 stage 分の方法論を提供します。
- **メインの workflow を別の位置で止めたまま、ある stage を単独で再実行する。** この実行は workflow を動かしません。すでにあるファイルのコピーを残したうえで、作業の成果物が置かれる場所に stage の文書を書き込みます。

### 安全である理由

`--single` の不変条件はツールが強制します。`next --single` は作業開始前に単独実行の
開始を記録します。`report --single` はその同じ合成の試行を閉じることしかできず、
開始のない直接の完了は拒否します。どちらの操作もメインの workflow の `Current Stage`
を書き換えません。runner がメインのポインターを進めようとした場合、engine は代わりに
エラーを返します。作業の record にその stage のファイルがすでにある場合、
`next --single` は実行開始前にそれらをその record 内の `archive/<time>-<stage>/` に
コピーし、1 行でフォルダー名を示します。

3 つのブートストラップ用 **initialization** stage には stage-runner がありません。intent を半分だけ作っても、単独では意味がないためです。代わりに、initialization phase 全体が 1 つのコマンドにまとめられています。

```
/aidlc-init --scope <name> <description>   create the intent in one step, then stop
/aidlc-init --scope <name>                 ask what the work is for, then start it
/aidlc-init <description>                  plan offer first, then continue (a leading scope name is part of the description)
```

---

## Runner ファミリーの一覧

| ファミリー | 例 | 動作 | orchestrator での等価な操作 |
|---|---|---|---|
| Orchestrator | `/aidlc` | 完全な workflow。計画が提案され、あなたが確認する | - |
| Scope-runner | `/aidlc-bugfix`, `/aidlc-express`, `/aidlc-feature`, `/aidlc-mvp`, `/aidlc-security-patch` | 完全な workflow、scope 固定、確認する計画なし | `/aidlc --scope <name>` |
| Stage-runner | `/aidlc-domain-design`, `/aidlc-code-generation`, ...（全 30 個） | 1 stage を単独実行。workflow は進めない | `/aidlc --stage <slug> --single` |
| Init ラッパー | `/aidlc-init` | 作業の開始。`--scope` と説明があれば 1 ステップで作成。`--scope` だけなら先に目的を尋ねる。説明だけなら先に計画を提示 | `/aidlc --scope <name>`、または新しい workspace では `/aidlc <description>`（先頭が scope 名の場合を除く） |
| Session ビュー | `/aidlc-session-cost`, `/aidlc-replay`, `/aidlc-outcomes-pack` | 読み取り専用の workflow レポート | [Session Management](11-session-management.md) を参照 |
| Composer | `/aidlc-compose` | タスクに合わせた計画を提案し、承認後に実行 | `/aidlc compose` |
| 文書 knowledge | `/aidlc-knowledge` | チーム自身の文書の索引化と読み取り（space ごとの DocumentKB） | `/aidlc knowledge <verb>` |
| Issue report | `/aidlc-issue-report` | 機微な情報を除いた実行の記録。AI-DLC チームに送る用 | `/aidlc --doctor --export` を土台にする |

ライフサイクル内の実行可能な stage には、それぞれ stage-runner が 1 つあります。全体を確認するには skills ディレクトリーを一覧表示します。`aidlc config` で Claude Code 向けにセットアップしたプロジェクトでは次のようになります（省略あり）。

```text
$ ls .claude/skills/
aidlc
aidlc-approval-handoff
aidlc-bugfix
aidlc-build-and-test
aidlc-ci-pipeline
aidlc-code-generation
aidlc-compose
...
aidlc-session-cost
aidlc-team-formation
aidlc-units-generation
aidlc-user-stories
```

全部で 43 項目あります。`/aidlc`、30 個の stage-runner、5 個の scope-runner、`/aidlc-init`、`/aidlc-compose`、`/aidlc-knowledge`、`/aidlc-issue-report`、3 つの session skill です。

---

## 独自の runner を作る — stage ファイルを書く

フレームワークをカスタマイズする場合に重要なのはここです。**runner は手で書きません。** コンパイル済みの stage graph と scope ファイルから生成されます。

stage-runner を追加するには、stage を追加します。stage ファイルを書き、graph を再コンパイルして、再生成します。

```bash
aidlc engine gen runners
```

ジェネレーターはコンパイル済みの stage 一覧（唯一の情報源）を読み、実行可能な stage ごとに runner のシェルを出力します。新しい stage の `/aidlc-<your-stage>` コマンドは自動的に現れます。runner ファイルを書く必要も、定型コードをコピーする必要もありません。scope-runner も、frontmatter で `runner: true` を宣言した scope に対して同じように動きます。`scopes --all` はすべての scope ファイルの runner を出力します。

```bash
aidlc engine gen runner-scopes      # generate scope-runners
```

runner 一式は手で保守するのではなく派生して作られるため、対象の stage や scope からずれることがありません。ディスク上の一式が情報源から乖離した時点で、2 つのチェックが CI を失敗させます。

```bash
aidlc engine gen runners --check             # stage-runner drift
aidlc engine gen runner-scopes --check       # scope-runner drift
```

何もずれていないプロジェクトでは、stage-runner のチェックは次のように出力します。

```text
$ aidlc engine gen runners --check
stage-runner set is in sync with the compiled stage graph (30 runners).
```

runner を再生成せずに graph へ stage を追加した場合や、なくなった stage の runner が孤立して残っている場合は、diff とともにはっきり失敗します。stage ファイルを追加して再生成することが作成手順のすべてです。runner はその結果としてジェネレーターが保守してくれます。

stage ファイルの書き方については [Customization](13-customization.md) と [Phases and Stages](04-phases-and-stages.md) を参照してください。engine、directive の契約、runner のシェルが内部で `next`/`report` を動かす仕組みについては、reference の [Skill System](../../docs/reference/17-skill-system.md) の章を参照してください。

---

## クイックリファレンス

```
# Full workflow
/aidlc                              propose a plan, run everything
/aidlc --scope enterprise           any of the 11 scopes

# Scope-runners (the 5 high-traffic doors)
/aidlc-bugfix · /aidlc-express · /aidlc-feature · /aidlc-mvp · /aidlc-security-patch

# One stage, isolated (never advances your workflow)
/aidlc-code-generation              == /aidlc --stage code-generation --single

# Start a piece of work (Initialization phase)
/aidlc-init --scope <name> <desc>   create it in one step, then stop
/aidlc-init --scope <name>          ask what the work is for, then start it
/aidlc-init <description>           plan offer first, then continue

# Add your own: write a stage/scope file, then
aidlc engine gen runners
aidlc engine gen runner-scopes
```

関連項目: [CLI Commands](12-cli-commands.md) · [Scopes, Depth, and Test Strategy](05-scopes-and-depth.md) · [Customization](13-customization.md)
