# カスタマイズ

AI-DLC は、チームのニーズに合わせて調整できるように設計されています。この章では、設定の上書き、scope の設定、stage のカスタマイズ、ステータスライン、ツールの権限を扱います。

> **harness 固有の設定。** harness に依存しないカスタマイズ（scope の
> 設定、stage の depth、knowledge、rule）は、すべての harness に適用されます。
> この章の仕組みレベルの設定（`settings.json` / `settings.local.json`、
> statusline コマンド、`$CLAUDE_PROJECT_DIR`、ツール権限ブロック）は
> **Claude Code 固有**です。Kiro CLI は同等の設定を
> `.kiro/settings/cli.json` とその agent 設定で行い、Kiro IDE は agent の Markdown の
> `tools:` と `permissions.rules` を使います。Codex は `.codex/config.toml`
> + Starlark rules を使い、Cursor は `.cursor/hooks.json` + `.cursor/cli.json`
> （権限のみ）、opencode はプロジェクトルートの `opencode.json`、Copilot は
> `.github/hooks/aidlc.json`（hook の接続）+ `~/.copilot/config.json`
> （フォルダの trust）で設定します。各 harness の設定面は
> [Running on Kiro](harnesses/kiro.md)、
> [Running on Kiro CLI (V2)](harnesses/kiro.md#kiro-cli-v2)、
> [Running on Codex CLI](harnesses/codex-cli.md)、
> [AI-DLC on Cursor](harnesses/cursor.md)、
> [AI-DLC on opencode](harnesses/opencode.md)、
> [AI-DLC on GitHub Copilot](harnesses/copilot.md) を参照してください。

---

## 設定の上書き（`settings.local.json`）

共有の `.claude/settings.json` はプロジェクトのもので、バージョン管理にコミットします。AI-DLC は自身の hook 登録とコマンドの allow エントリを更新し、あなたの hook、deny rule、独自の `statusLine`、環境変数、その他の設定は保持します。何を復元し、何を残したかはメモで説明されます。このファイルに `--force` は不要です。廃止された出荷時の allow エントリは自動では削除されません。チームに影響を与えずに自分のローカル環境で設定を上書きするには、個人用の上書きファイルを作成します（例えば AI-DLC のステータスラインを有効にしていて `.claude/settings.local.json` がすでにある場合は、上からコピーせず、そのファイルにキーを追加してください）。

```bash
cp .claude/settings.local.json.example .claude/settings.local.json
```

このファイルは `.gitignore` に含まれているため、個人的な変更がコミットされることはありません。次の用途に使います。

- モデル選択の上書き（例: 別の Opus や Sonnet のモデル ID に切り替える）
- ローカル環境向けの環境変数の設定
- セキュリティ要件に合わせたツール権限の調整

---

## Agent のモデルと effort（tier）

出荷される agent には `tier:`（`judgment` | `balanced` | `templated`）が記述されており、ビルドがそれを各 harness のネイティブなモデル / effort のキーに投影します。モデルポリシーを記録していない場合、judgment と templated の agent はセッションのモデルと effort を継承します。balanced の reviewer は、Claude Code では medium effort の Sonnet を使い、Codex と opencode ではセッションのモデルを継承して medium の推論設定を適用します。Kiro、Cursor、Copilot では、すべての tier がセッションのモデルと effort を継承します。投影の全体表は [Agent System](../../docs/reference/05-agent-system.md) を参照してください。

初回実行ウィザードの既定は `balanced` **preset** です。これは reviewer の
**tier** とは別物で、3 つのグループすべてに medium effort を記録します。
Kiro IDE、Cursor、Copilot では preset を記録しません。これらの agent は
セッションのモデルと effort を保つためです（Kiro では、その agent に
モデルか effort が設定されていない限り）。
preset は `aidlc config models --preset balanced --project --yes` で選びます。

| Preset | 判断 | レビュー | 書き起こし |
|--------|----------|-----------|------------|
| `thorough` | セッションの effort | `xhigh` | セッションの effort |
| `balanced` | `medium` | `medium` | `medium` |
| `minimal` | `medium` | `medium` | `low` |

preset が設定するのは effort だけで、モデル ID は設定しません。agent ごとの
例外はグループの設定値を上書きし、グループの設定値は出荷時の tier の既定値を
上書きします。Kiro IDE、Cursor、Copilot では、このグループ単位の effort 設定を
表現できません。それでもポリシーを記録した場合は保持され、効かないキーとして
書き込むのではなく、表現されていないものとして報告されます。Kiro CLI は各
セッションを 1 つのモデルで実行するため、preset は対話セッション全体に
1 つの effort を設定します（`minimal` は low、`balanced` は medium、
`thorough` は extra-high）。これは個人の Kiro 設定にセッションのモデルと
一緒に保存されます。
[Kiro CLI (V2) session model and effort](harnesses/kiro.md#kiro-cli-v2-session-model-and-effort)
を参照してください。明示的なグループ設定値には、Kiro CLI 側の対応先は
引き続きありません。プロファイル、上書き、アップグレードの手順は
[Model Policy](18-install-and-lifecycle.md#model-policy) を参照してください。

1 つの agent の effort を変えるには、`aidlc config models --agent <name> --effort <low|medium|high|xhigh|max> --project --yes` を実行します。モデルを固定するには、`--effort` の代わりに `--model <id>`（インストール環境で有効なモデル ID）を使うか、両方を渡します。`--effort default`（または `--model default`）は、その agent のその設定だけを削除するので、preset かグループの値が再び適用されます。コマンドは、変更を元に戻す方法としてこれを表示します。`--project` の代わりに `--local` を使うと、変更は自分だけに留まります。config は変更を設定ファイルに記録し、そこからその agent のファイルを書き直します。config が書き込む `aidlc-*-agent` ファイルは手で編集しないでください。`aidlc config models --check` は手編集をドリフトとして報告し、次の `aidlc config` で記録された値に戻ります。Claude Code、Codex、opencode は、1 つの agent についてモデルと effort の両方を受け付けます（Codex は `max` を `xhigh` として、opencode は `xhigh` を `high` として実行します）。Kiro CLI (V2) はモデルを受け付け、effort はモデルと一緒の場合のみ受け付けます。Kiro IDE（および v3 engine の Kiro CLI）は、1 つの agent についてモデルと effort の両方を受け付け、その agent の `.kiro/agents/aidlc-<name>-agent.md` に書き込みます（[One agent on its own model and effort](harnesses/kiro.md#one-agent-on-its-own-model-and-effort)）。preset やグループの effort は、そこでは何も変えません。Cursor と Copilot では、すべての agent がセッションのモデルと effort を保ち、適用できなかった内容はコマンドが伝えます。ソースから独自の配布物をビルドするときにすべての agent に上限をかけるには、`core/memory/org.md`/`project.md` の frontmatter に `tier_cap:` を設定するか、`AIDLC_TIER_CAP=<tier>` を付けて packager を実行します。どちらも `bun scripts/package.ts` のパック時の設定であり、実行時の設定ではありません。

---

## プロジェクトごとの既定 scope<a id="per-project-default-scope"></a>

プロジェクトのすべての workflow を同じ scope で始めたい場合は、`.claude/settings.json` の `env` ブロックで `AWS_AIDLC_DEFAULT_SCOPE` を設定します（出荷されるファイルではすでに `classic` が設定されており、フレームワークにハードコードされたフォールバックと一致します。既定でライフサイクル全体を実行するには `feature` に設定してください）。

```json
{
  "env": {
    "AWS_AIDLC_DEFAULT_SCOPE": "feature"
  }
}
```

出荷される `env` ブロックには、AI-DLC の scope の既定値だけが含まれます。
provider とモデルの設定は、引き続き Claude Code とユーザーが管理します。

この設定があると、暗黙の scope 解決は `feature` を使います。別の方法として、`aidlc config flags --default-scope feature --project --yes`（このチェックアウトだけなら `--local`）でプロジェクトの既定値を記録できます。実際の環境変数 `AWS_AIDLC_DEFAULT_SCOPE` は記録されたフラグより優先されるため、出荷される settings の env エントリは、あなたが変更か削除をするまで正となります。intent の `aidlc-state.md`（その record dir 配下）ができた後は、その scope が正であり、暗黙の既定値を変えても進行中の workflow は変わりません。

**優先順位（高いものから）:**

1. 明示的な CLI フラグ: `/aidlc feature` や `/aidlc --scope bugfix` が優先されます。
2. 自由記述に対して agent が提案する plan: `/aidlc fix the login bug` はやはり `bugfix` が提案され、`/aidlc-init "fix the login bug"` も同様です。ユーザーは、既存の確認プロンプトで提案された plan を上書きできます。
3. 実際の環境変数 `AWS_AIDLC_DEFAULT_SCOPE`（`.claude/settings.json` が供給する値を含む）。
4. 記録された `aidlc config flags --default-scope` の値（ローカル設定は共有のプロジェクト設定を上書きします）。
5. `classic` - どれにも一致しない自由記述の解決と、`--scope` なしの直接の
   `intent-create` 呼び出しで使われるフレームワークのフォールバックです。
   説明があり `--scope` がない `/aidlc-init` は、代わりに `/aidlc` と同じ plan の提案を表示します。

**有効な値:** `enterprise`、`feature`、`mvp`、`poc`、`bugfix`、`refactor`、`infra`、`security-patch`、`classic`、`workshop`、`express`。無効な値は、呼び出し時に分かりやすいメッセージ付きのエラーになります。チームは、`.claude/scopes/aidlc-<name>.md` ファイルを置き、所属する stage の `scopes:` リストにタグを付けることで、追加の scope を定義できます。[Contributing: Adding a Scope](../../docs/reference/11-contributing.md#adding-a-scope) を参照してください。`.claude/agents/` に追加の agent を定義することもできます。[Contributing: Adding an Agent](../../docs/reference/11-contributing.md#adding-an-agent) を参照してください。

**設定の確認:** `/aidlc --doctor` を実行して、設定した既定 scope が有効であることを確認します（環境変数と記録された既定値は同じチェックを通ります）。出荷時の値では、詳細一覧に次が含まれます。

```text
  ok    AWS_AIDLC_DEFAULT_SCOPE=classic (valid)
```

Claude Code の外のターミナルで実行した `aidlc doctor` は、`.claude/settings.json` の `env` ブロックを受け取りません。そのため、シェルで `AWS_AIDLC_DEFAULT_SCOPE` を設定しているか、`aidlc config flags --default-scope` で既定値を記録している場合にのみ、この行が表示されます。ある作業がどの scope で動いているかは、`/aidlc --status` の `Scope:` 行に表示されます。

なぜ scope だけで、depth や test-strategy はないのでしょうか。各 scope は depth を宣言しており、test strategy は scope が上書きしない限りその depth を継承します。そのため、`classic` は Standard/Standard、`workshop` は Standard/Minimal、`express` は Minimal/Minimal で始まります。どちらかを上書きする必要がある場合は、CLI で `--depth` か `--test-strategy` を渡してください。

**機密性のある値:** `.claude/settings.json` はバージョン管理にコミットされます。シークレット、認証情報、個人的な上書きはここに書かないでください。機密性のあるものには `.claude/settings.local.json`（gitignore 対象）を使います。

---

## scope の設定

scope は、どの stage を、どの depth と test strategy で実行するかを制御します。AI-DLC には 11 の名前付き scope があります。全体表（各 scope の EXECUTE / 全 stage 数、既定の depth、test strategy、用途）は、[Scopes, Depth, and Test Strategy § The 11 Core Scopes](05-scopes-and-depth.md#the-11-core-scopes) が唯一の情報源です。この節では、scope の*設定*と上書きを扱います。

### scope を選ぶ

明示的に指定するか、あなたの言葉から agent に提案させます。

```
/aidlc enterprise       # Explicit scope
/aidlc Build a payments API  # The agent proposes a plan, or offers to tailor one
/aidlc Fix the login bug     # The agent proposes "bugfix"; you confirm
```

### 実行時の上書き

workflow の途中でも、いつでも scope を上書きできます。

- **どの承認ゲートでも**: 別の scope や depth を依頼する
- **ユーティリティコマンドで**: `/aidlc --scope enterprise` はアクティブな scope を変更する
- **stage の追加**: Ideation と Inception の承認ゲートでは、スキップされていた stage を workflow に戻せる

---

## intent の設定

intent の 9 つの設定は、順に `depth`、`test-strategy`、`review`、
`guard-policy`、`sensors`、`learnings`、`summary-confirmation`、
`plan-approval`、`collaborators` です。さらに 3 つのキー `guard.review-freeze`、
`guard.state-transition`、`guard.reviewer-scope` は、1 つの作業について
guard を 1 つ無効にしたり戻したりします。`guard.plan-approval` は
`plan-approval` の別名です。CLI の各経路は、1 つのアトミックなセッター
`config-change` を共有します。設定を付けて入力した `/aidlc` の行は、
human-turn hook がそのまま記録するだけで何も適用しません。agent がその行に
対してセッターを一度実行し、セッターが行内のすべての設定を 1 回の
トランザクションで検証して適用します。
更新を別々に連ねるのではなく、1 つのコマンドに設定をまとめてください。

```
/aidlc --depth standard --test-strategy minimal --review advisory --guard-policy relaxed --sensors off --learnings on --summary-confirmation off
/aidlc config set guard-policy strict --sensors on --learnings on
/aidlc --scope bugfix --review none --guard-policy relaxed --sensors off
```

ネイティブの同等コマンドは、`aidlc engine config set <key> <value>` の後に
残りの `--key value` フラグを続けたものです。`config get <key>` は 13 キー
すべてを受け付け、`config list`（任意で `--json`）は 13 キーすべてを返します。
Guard Policy、切り替え可能な fence、ceremony については、実効値とその出所も
含まれます（`guard.plan-approval` は `plan-approval` の別名で、読み取り結果は
同じです）。

```
/aidlc config get guard-policy
/aidlc config get plan-approval
/aidlc config get summary-confirmation
/aidlc config list --json
```

入力した `config set`、`get`、`list` のリクエストは dispatch 中に実行され、
ターンが終わる前にコマンドの実際の出力を返します。拒否された設定はエラーを
返します。設定に成功しても workflow は進みません。入力した `/aidlc` の行で
guard を下げる場合も同じセッターを通り、agent が行ごとに一度実行します。
hook は何も適用しません。

追加の読み取り専用の参照 `guard.human-presence` は、`on (default)` か `off (env AIDLC_SKIP_HUMAN_PRESENCE_GUARD)` を返します。これは作業ごとの設定ではなく、`config list` には含まれません。

`config-change` が受け付けるのは、これらの設定フラグと、`--intent`、`--space`、
`--project-dir` のセレクタだけで、設定が少なくとも 1 つ必要です。例:

```bash
bun .claude/tools/aidlc-utility.ts config-change --guard-policy relaxed --sensors off --intent login-fix --space platform --project-dir /work/shop
```

入力形式の `/aidlc config set guard-policy relaxed --intent <name> --space <name>`
と `/aidlc --guard-policy relaxed --intent <name> --space <name> ...` は、
agent のセッターが切り替えを適用する intent と space を指定します。
フラグ形式の末尾の `...` は、任意のタスク説明を表します。
存在しない intent 名は拒否されます。状態ファイルがない場合、行内のすべての
設定（Guard Policy、plan approval、fence の切り替え、ceremony、collaborators、
depth、test strategy、review）は、このチャットが次に開始する作業のために
保持され、agent は 1 行でそう伝えます。作業がまだ何もない状態で Claude Code の
チャットに `/aidlc --test-strategy minimal` と入力すると、次が返りました。

```text
Test strategy will be minimal for the piece of work you start now (set by you).
```

セレクタは、アクティブなカーソルを切り替えずに、状態、memory のポリシー、
audit の対象を同じ intent にします。指定されたすべての値は変更前に検証されます。
無効な値や未知のフラグがあると、問題のフラグ名を示して更新全体が拒否されます。
memory で strict が強制されているポリシーは、明示的な `relaxed` や `off` の
Guard Policy 設定を、一緒に指定されたすべての設定と scope 変更ごと拒否します。
明示的な strict と無関係な設定は引き続き許可されます。1 つのロックが、状態の
読み取り、共有の適用処理、audit の一括書き込み、1 回の状態書き込みをまとめて
保護します。audit が失敗した場合、状態は変更されません。`Last Updated` は、
出所の変更を含め、保存内容が実際に変わった場合にのみ更新されます。保存済みと
同じ選択を繰り返しても何も起きません。

scope の変更は同じフラグを受け付け、同じ適用処理を使います。現在と同じ
scope を指定した場合も、指定された設定は適用されます。scope が持つ Guard
Policy は、新しい既定値がより厳しければそれに従います。新しい既定値が緩い
場合は、あなたが scope の変更を依頼したときにのみ従い、そうでなければ現在の
値が保たれ、出力が 1 行でそう伝えます。ceremony の行は、引き続き新しい scope の
既定値に追従します。明示的な上書き（`set by you` または `set by a command`）と、
行が存在しないレガシー状態は保持されます。実効ポリシーは引き続き memory が
制御します。明示的なフラグは明示的な出所を記録し、`config-change` と同じ
引き下げの要件に従います。review レベルが新しい scope 自身のレベルと等しい
場合は、`Review Override` フィールドが空文字列にクリアされるので、stage の
宣言とその scope の review の上限が適用されます。それ以外のレベルは、この作業に
ついて上限を置き換えます。

### ceremony の切り替え<a id="ceremony-switches"></a>

scope は、独立した 5 つの ceremony の既定値を持ちます。それぞれ `on` か `off` を
受け付けます。現在、出荷されるすべての scope は、既定値に頼らず 5 つすべてを
明示的に宣言しています。省略した scope ファイルは、引き続き `on` に
フォールバックします。Classic は sensors、learnings、plan approval を `on`、
summary confirmation を `off` に設定します。Bugfix は learnings と
summary confirmation を `off` にし、sensors と plan approval は `on` のままです。
Express は最初の 4 つを off にします。poc は plan approval も off にします。
`collaborators` は「既定は on」の例外で、`enterprise` のみ on、他のすべての
scope では off で出荷されます。そのため初回の実行は軽く、チームは意図して
collaborators を再有効化します。

| scope のキー | intent ごとのフラグ | グローバル kill switch | off で外れるもの |
|-----------|-----------------|--------------------|------------------|
| `sensors` | `/aidlc --sensors on\|off` | `AIDLC_DISABLE_SENSORS=1` | sensor の実行と、その gate チェック |
| `learnings` | `/aidlc --learnings on\|off` | `AIDLC_DISABLE_LEARNINGS=1` | stage の learnings を読み書きする手順 |
| `summary_confirmation` | `/aidlc --summary-confirmation on\|off` | `AIDLC_DISABLE_SUMMARY_CONFIRMATION=1` | 出力前に別途行う summary-confirmation のチェックポイント |
| `plan_approval` | `/aidlc --plan-approval on\|off` | `AIDLC_DISABLE_PLAN_APPROVAL_GUARD=1` | 各コード plan を構築前に承認するよう求める停止（[Plan approval](#plan-approval)） |
| `collaborators` | `/aidlc --collaborators on\|off` | `AIDLC_DISABLE_COLLABORATORS=1` | stage の支援 agent: off ではすべての stage を lead のみで実行する（blind spoke、mob round、pipeline の支援リンクなし）。reviewer には影響しない |

優先順位は、グローバル kill switch（`1`）→ 有効な intent フィールド → scope の
既定値 → `on` です。kill switch は `aidlc config flags --bypass <NAME>` でも
記録できます。新しい intent は、`aidlc-state.md` の `Guard Policy` の後に
`Sensors`、`Learnings`、`Summary Confirmation`、`Plan Approval`、
`Collaborators` を保存し、それぞれに `on (from scope classic)` のような出所
ラベルを付けます。この作業向けに組み立てた plan の場合、`--status` はその
ラベルを `(from the approved plan)` と表示します。状態ファイルは scope を保持
します。ラベルが `set by you` になるのは、あなたが依頼したことを記録が示す
場合です。つまり、自分の行にフラグとして切り替えを入力した（並べて入力した
設定も含む）、自分のターミナルでコマンドを実行した、または自分の言葉で依頼し、
agent が依頼元のメッセージをセッターに指定した（`--message <id>`）場合です。
engine は、そのメッセージがあなたのもので、このチャットからのもので、後の判断で
使用済みになっていないことを確かめます。メッセージ全体が audit の行に記録
されます。依頼していない返信（"looks good, carry on" など）の後に agent が
独自に実行した設定も有効になりますが、`set by a command` と表示されます。
依頼と一緒に入力した sensors、learnings、summary confirmation
（`/aidlc --learnings on build the export`）や、作業が存在する前に入力したものも、
その依頼で作られる作業で `set by you` と表示されます。新しい作業を開始する
コマンドが持つ plan approval や Guard Policy も、そのチャットであなたが依頼して
いれば同様です。engine は、コマンドではなくあなたの言葉をそのフラグの根拠に
します。あなたのメッセージの裏付けなしに agent が独自に追加したフラグは、
agent かスクリプトが実行するコマンドによるもので、`set by a command` と表示
されます。進行中の作業への変更は、どちらの場合も `CEREMONY_SET` を記録します。
新しい作業を開始するコマンドのフラグは、それを記録せずに新しい状態ファイルに
保存されます。進行中の作業で summary confirmation や plan approval を off に
するには、あなた自身のターンが必要です。agent が実行すると、入力するよう求める
メッセージとともに拒否されます。hook にメッセージ本文を渡さない Kiro IDE の
ビルドでは入力しても機能しないため、拒否メッセージは Kiro IDE の更新を求めます
（[Kiro guide](harnesses/kiro.md#whats-different-on-kiro)）。`/aidlc --status` は
実効値と出所を表示します。
scope を変更すると、scope 由来の設定は更新され、あなたの上書きは保たれます。
フィールドがないか不正な場合は、実行を止めるのではなく scope にフォールバック
します。設定や scope 変更で summary confirmation を on にすると、それ以降に
実行される作業に適用されます。gate で待機中の stage や、すでに終わった Unit の
作業に、持っていなかった summary を求めることはありません。

composer は、この 5 つと scope の `review_cap` を compose の gate で提案し、
承認前ならどれでも変更できます。plan approval だけは composer が自ら off に
することはありません。gate で "skip plan approval for this work" と言えば、
作業は plan approval が off の状態で、あなたが設定したものとして作られます。
これらの値は、標準の plan でもカスタムでも、この作業にのみ適用されます。
scope として保存した plan はそれらを frontmatter に保存するので、その scope の
新しい intent はすべてその値で始まります。kill switch は引き続き優先されます。
gate は、強制的に off にされる `on` の値に印を付けます。workflow の途中では、
agent はどこで設定されているかを探さず、その switch は workflow の外で
取り除く必要があると 1 行で伝えます。

plan approval はその名が指す承認そのものですが、それ以外の切り替えは、
承認ゲート、human-turn の権限、audit、チームの Unit 間の書き込み保護を
取り除きません。Classic は walking-skeleton の ceremony を off にし、
gate 付きフローの review を advisory に制限します。swarm が構築する Unit の
review は、stage 自身の class を保ちます。

分離された `--single` の試行は、メインの intent の ceremony の上書きではなく、
選択した scope のポリシーを使います。その scope は合成された stage-start
イベントに記録され、完了まで固定されます。別の scope での再開は拒否されます。
scope の記録がないレガシーな分離実行の開始は、summary confirmation を保持し、
この scope の比較を強制しません。

### Plan approval

code generation がコード plan から構築を始める前に、AI-DLC はその plan の
承認を求めます。この作業で尋ねるかどうかは、`plan_approval` ceremony が
決めます。

- **On**（express と poc を除く出荷時のすべての scope）: 各 plan は要約とパスと
  ともに表示され、**Approve Plan**、**Request Changes**、**I'll
  edit the files** が示されます。あなたが答えるまで何も構築されません。
- **Off**（express と poc）: plan が書かれると 1 行が表示され、構築が始まります。

  > Plan written: aidlc/spaces/default/intents/260820-checkout/construction/code-generation/code-generation-plan.md. Plan approval (you approve each code plan before it is built) is off for this piece of work (from scope poc). Starting code generation now. You can ask me to go over the plan at any time.

  audit の記録には、構築された plan のフィンガープリントを持つ
  `PLAN_APPROVAL_SKIPPED` の行が追加され、questions ファイルには
  `[Answer]: Plan approval off` と書かれます。あなたが承認したという記録は
  何も残りません。

**先に plan を確認する。** plan approval が off の場合、各 plan を示す行は、
いつでも内容の確認を依頼できると伝え、構築が始まります。自分の言葉で依頼すると、
その plan が承認のために表示され、構築は待機します。設定は off のままなので、
次の plan は尋ねずに構築されます。依頼した時点でその plan の構築が始まって
いた場合は、その構築が終わってから、構築されたものと並べて plan が表示され、
あなたが答えるまで他は何も始まりません。承認すれば構築されたものが保たれます。
依頼した変更はその Unit の承認ゲートで戻ってきて、そこで **Request Changes** を
選ぶと、あなたの言葉を添えて差し戻されます。

**off にできるのはあなただけです。** 自分の言葉でそう言えば（"skip plan approval for
this work"）、agent が off にします。または `/aidlc --plan-approval off` か
`/aidlc config set plan-approval off` と入力すれば、agent がセッターを実行します。
どちらの場合もこの作業に適用され、`CEREMONY_SET` の行を記録します。すでに
あなたの回答を待っていた plan は、そこで構築されます。plan approval に触れた
だけの質問や発言は、何も変えません。作業が存在する前、compose の gate や scope の
確認の段階では、あなたの言葉はその依頼への回答になります。その依頼から作られる
作業は、plan approval が off の状態で、あなたが設定したものとして始まります。
作業を説明する前に言った場合は、次にする依頼への回答になります。ほかの作業が
ここにあり、代わりにそれを引き継ぐ場合は、その作業に適用され、一度だけそう
伝えられます。他の依頼から作られた作業は scope の値を保ちます。先に
`/aidlc --plan-approval on` と入力すれば、その言葉は取り消されます。agent が
独自に off にすることはなく、提案することもありません。直前の判断の後に
あなたからの返信がない状態で実行すると、そのセッターは拒否されます。on に
する操作（`/aidlc --plan-approval on`）は、agent を含めどこからでも実行でき、
構築が始まっていないすべての plan に適用されます。そのため、plan approval が
off の状態で書かれたばかりの plan は、構築が始まる前に承認のために表示されます。
`guard.plan-approval` は同じ切り替えの別名です。
`/aidlc config set guard.plan-approval off` は plan approval を off にし、
`Guards Off` の行は書きません。

**編集された plan。** 承認後に編集された plan を再び尋ねるかどうかは、この設定
ではなく Guard Policy が決めます。`strict` は再び尋ね、`relaxed` と `off` は
1 行を表示して続行します（[Guard Policy](#guard-policy) を参照）。

**on に保つものと、どこでも off にするもの。**

- memory の `## Guard Policy` セクションに `Mode: strict` がある場合（`org.md`、
  `team.md`、`project.md` のいずれか）、express と poc を含め、リポジトリの
  全員に対して plan approval は on のままです。off にしようとすると、その
  ファイル名を示す一文とともに拒否されます（新しい作業の依頼と一緒に入力した
  場合は、作業は on で始まり、その一文が一度だけ伝えられます）。
  `/aidlc --status` は
  `Plan Approval: on (guard policy strict (from project.md))` と表示します。
- マシンの switch `AIDLC_DISABLE_PLAN_APPROVAL_GUARD=1` は、そのマシンの
  すべての作業で plan approval を off にし、memory のロックより優先されます。
  これが有効になるのは、harness がその設定付きで起動された場合
  （session-start hook がそのセッションについて記録します）、
  `aidlc config flags --bypass AIDLC_DISABLE_PLAN_APPROVAL_GUARD` で記録された
  場合、またはプロジェクトに harness のセッションが記録されていない場合
  （CI、素の CLI 実行）です。セッション内で自分自身のためにこれを設定する
  コマンドは、未設定として扱われます。この方法で構築された各 plan は、
  `Source` にその switch を示したうえで、スキップされたものとして記録されます。

**scope の変更**は、新しい scope の値に従います。feature から express に移ると
plan approval は off になり、express から feature に移ると on になります。
この作業について自分で設定した値は残り、memory のロックは引き続き優先されます。
これは Guard Policy とは異なります。Guard Policy では、緩い scope の既定値に
従うのは自分で scope の変更を依頼した場合だけで、そうでなければ厳しい値が
残ります。

**team mode。** 各 Unit の plan は、その Unit の owner が自分のチェックアウトで
承認します。plan approval が off の場合は、そこで尋ねずに構築され、チームの
マージは承認の代わりにスキップの記録を受け付けます。

**Kiro IDE。** hook にメッセージ本文を渡さない Kiro IDE のビルドは、plan を
レビューしたいという依頼を受け取れません。そのため、そこではすべての plan が
引き続き承認のために表示され、Kiro IDE を更新すれば尋ねずに plan を構築できる
ようになると 1 行で伝えます。

`/aidlc --status`、`/aidlc config get plan-approval`、`/aidlc config list` は、
実効値とその出所を表示します。例:
`Plan Approval: off (from scope poc)`。

### Guard Policy

Guard Policy は、`strict`、`relaxed`、`off` の 3 つの値を持つ 1 つの設定です。いま取り組んでいる作業について、フレームワークの guard がどこまで脇に退くかを決めます。対象は 2 つです。承認済みのものが後から変わっていたと分かった場合にどうするか、そして、誰も依頼していない作業に対して 5 つの fence がどれだけ強く抵抗するか、です。

**承認済みの入力が変わった場合。** レビュー済みの文書がレビュー後に編集された、または出力が現在の summary confirmation なしに保存された場合です。

- `strict` は承認を再び開きます。何が変わったかを示す平易な一文とともに実行が停止し、もう一度尋ねます。あなたの確認が最新で、agent がその前に保存した文書が再保存されていないだけで、まだ何もレビューしていない場合は、agent が先に再保存し、それで解消しないときにだけ尋ねます。
- `relaxed` と `off` は続行します。変更は audit の記録に `CHANGE_ACCEPTED` の行として一度記録され、1 行で知らされ、実行は続きます。何も削除されず、承認とその証拠はそのまま残ります。

コード plan の承認後に他のコードが動いた場合（`git pull`、別の Unit の取り込み）は、下記の例外を 1 つ除き、どの値でも再び尋ねることはありません。plan の承認は、plan とそのテスト手順に対するものだからです。構築は続行され、どのファイルが動いたかが知らされ（例: `2 files changed since this plan was approved: src/api.ts, src/db.ts. Building auth now.`）、`CHANGE_ACCEPTED` の行がそれを記録します。取り込んだ AI-DLC の更新は、あなたの変更ではありません。そのファイル名が挙げられることはなく、動いたのがそれだけなら何も伝えず記録もせず、Unit の並列構築はそれらのコミットを求めずに始まります。Unit の並列構築では、Git が無視していて追跡していないファイル（`.env`）も同様です。動いたのがそうしたファイルと AI-DLC 自身のファイルだけだと AI-DLC が判断できる場合は、何も伝えません。

例外は、`strict` での Unit の並列構築です。Code Generation の開始後にプロジェクトに加わった変更で、Unit 自身の取り込み、AI-DLC の更新、Git が無視して追跡していないファイルのいずれでもないもの（あなたの編集やコミット、`git pull`）があると、次の Unit の取り込みが止まります。`relaxed` と `off` では、変更を保ったまま Unit が取り込まれ、1 行でそう伝えられます。変更が plan の承認後に生じた場合、`strict` は Unit をセットアップする前に plan の再承認も求めます。再承認しても、取り込み時の停止は解除されません。先へ進むには、変更を元に戻して agent に続行を指示するか、この作業の Guard Policy を `relaxed` に設定します（`/aidlc --guard-policy relaxed`）。そうすると変更を保ったまま Unit が取り込まれます。チームが memory で `strict` をロックしている場合、この切り替えはファイル名を示す 1 行とともに拒否されるため、変更を元に戻すのが進む方法です。チームメイトのマシンや新しいクローンでは、AI-DLC が自身のプロジェクトのスナップショットを持っていないことがあります（Code Generation の開始前と各 Unit の取り込み時に取得し、取得したマシンに保持します）。その場合、他に何か変わったかを常に判断できるとは限りません。それが原因で Unit の取り込みや Code Generation の承認が止まることは、どの Guard Policy の値でもありません。そのチェックなしで続行した場合は、1 行で伝えます。また、そこで plan の再承認を求めることもありません。最後の Unit の取り込みが残したものをその取り込みのコミットから読み取り、それ以降にあなた自身のファイルが変わった場合にのみ尋ねます。何も判断できない場合（最初のバッチや、そのコミットがないクローン）は、並列でない構築と同じように構築します。

**共有 plan の owner が入力を改定した場合。** チームが提案した共有入力
（contract summary、要件）の変更を lead が承認した場合、それはどの値でも古い
承認とは見なされません。それを使った lead のプロジェクトの stage は
`SHARED_INPUT_AMENDED` の行とともに最新として記録され、それを使って構築している
各チームは、改定そのものから 1 行の通知を受け、それを使った stage をやり直すか
どうか提案されます。これは `strict`、`relaxed`、`off` で共通です。誰も再承認を
求められません。

**fence の強さ。** `strict` は 5 つの fence をすべて有効に保ちます。`relaxed` は plan の再承認と review freeze を下げます。`off` はその 2 つに加えて、state transition と reviewer read scope を下げます。human presence と、claim したチェックアウトの Unit 書き込み所有権を下げる値はありません。下げた fence も、何かを通すたびに audit の行を書きます。チームの blocking チェックを緩める値もありません。`blocking` に設定されたチェックは、`strict`、`relaxed`、`off` のいずれでも gate や Unit のチェックポイントを止め、作業を通せるのは、そこでの Override か、この作業のチェックを off にすることだけです。

**承認後に plan 自体が変わった場合。** 同じ Unit または stage の対象と試行であれば、plan、テスト手順、Testing Contract の編集は、`relaxed` と `off` では必須の再承認なしで続行します。`strict` では、その編集が承認を再び開き、編集された plan について改めて尋ねます。どちらの場合も、何が変わったかを伝える 1 行（"Your approved plan changed before the build: step 4 now says ... instead of ..." など）が表示され、agent は承認した plan に戻すかどうかを尋ねます。構築が始まった後は、同じ行が構築を進めると伝え、代わりに承認済みの plan を構築することを提案します。はいと答えるか、任意のチャットで自分の言葉で依頼すると（`/aidlc` の後でも）、あなたが与えた plan、テスト手順、承認が元に戻り、続く構築は承認済み plan のものになります。これを決めるのは Guard Policy だけです。[plan approval](#plan-approval) の設定は、そもそも plan について尋ねるかどうかだけを決めます。同じ intent、対象、試行の中で、Testing Posture、scope、test strategy、プロジェクト種別が変わった後の更新にも同じルールが適用されます。必要に応じて contract と手順を更新し、fence が下がっている間は続行します。`strict` には例外が 1 つあります。構築のレビュー後に行った Testing Posture の変更（learnings のステップで残すことにしたテストの慣行など）は、その構築の承認を再び開かず、次の plan から適用されます。実効の fence 設定が判断し、`/aidlc --status` で確認できます。plan の再レビューは引き続き依頼できます。

最初の Plan Approval（[plan approval](#plan-approval) が on の間）とその他の gate は引き続き必須です。fence を下げても、編集後の内容が承認されたことにはなりません。元の回答と承認の証拠が、実際に承認した内容の記録として残ります。reviewer の判定は変更されず、証拠は削除されず、agent があなたの代わりに答えることもありません。

AI-DLC は Plan Approval を自ら尋ねます。plan の要約とパスを **Approve Plan**、**Request Changes**、**I'll edit the files** とともに表示します。Code Generation の開始以降、または前の plan の承認以降に workspace のファイルがすでに変わっていた場合（plan より先走った agent や、あなた自身の編集）、要約の末尾にそれらを挙げる 1 行が付きます: "Already changed before you approved: src/app/page.tsx."。それ以降に承認された plan が挙げるファイルはその plan 自身の構築なので一覧に含めません。AI-DLC の更新が変えた AI-DLC 自身のファイルや、`git pull` の後に、ブランチが追跡するリモートブランチと完全に同じ内容のファイル（チームメイトのコミット、クローンしたままのチェックアウト、すでにそこへ push された構築の変更）も含めません。複数のリポジトリにまたがる作業では、要約自体の行がどれだけ長くても、要約の下にもう 1 行、plan がファイルを挙げているリポジトリ名が示されます（"Names files in api and web."）。パスは、リポジトリ名で始まる場合（`api/src/routes.ts`）にそのリポジトリのものと数えます。agent は、この作業で質問が表示されたどのチャットからでも、あなたが選んだ内容を、正確な言葉を添えて記録します。新しいチャットでは、最初に一度だけ質問を表示します。承認がコミットされて push されれば、同じ作業を引き継ぐチームメイトのクローンや 2 台目のノート PC は、再び尋ねずにその plan を構築し、回答は questions ファイルに残ります。そこで変更された plan や、Code Generation のやり直しは尋ねられます。"Approve, but add a test for the empty cart" は、承認と指示の組み合わせです。agent はそれを plan に追加し、承認はその時点の plan を対象にします。plan を編集するか、`code-generation-questions.md` に回答を書いて、agent に終わったと伝えることもできます。下げた plan-approval の fence が許す内容の変更に対して、再承認の停止は追加されません。

既存の委譲された worker は、検証済みの親 intent の現在の plan-approval 設定に
従います。下げても上げても次のチェックから適用されます。その設定を反映する
ために worker を作り直す必要はありません。

#### scope ごとの既定値

| scope | 既定値 |
|-------|---------|
| enterprise | strict |
| poc, express, classic, bugfix, feature, mvp, refactor, workshop, security-patch, infra | off |

`bugfix`、`classic`、`express`、`feature`、`infra`、`mvp`、`poc`、`refactor`、`security-patch`、`workshop` は `off` で出荷されます。`classic` は暗黙の既定 scope なので、scope を指定しない作業も `off` で始まります。`enterprise` では、`off` は自分から依頼するものです。composed plan は scope ファイルを書きません。matched の plan は、標準 scope の既定値か、あなたが依頼したより厳しい値を持ちます。custom の plan は、その gate で承認した値以下を既定値とする標準 scope の上で実行されます。scope として保存した plan は、その値を `guard_policy: <value>` として保存します。

intent の作成時には、plan が実行される scope から Guard Policy を読み取ります。conductor は `strict` と `relaxed` については `--guard-policy` を渡し（緩い scope の既定値を引き上げます）、`off` については渡しません。compose の gate で matched の plan の Guard Policy を下げると、その値を持つ標準 scope 上の custom plan になります。上げた場合、plan は matched のままです。どちらの場合も、intent は作成時にその値を取ります。composer が進行中の intent の値を変えることはありません。

#### 設定する 3 つの場所

1. **scope ファイル。** `scopes/aidlc-<name>.md` の `guard_policy: strict | relaxed | off` は、その scope の新しい intent すべての初期値です。出荷されるすべての scope がこれを宣言しています。何も宣言しない scope ファイルは、`enterprise` を除く出荷時のすべての scope と同じく off で始まるので、strict を望む plugin や composed scope は `guard_policy: strict` と記述します。
2. **memory。** `aidlc/spaces/<space>/memory/org.md`、`team.md`、`project.md` のいずれかに、`Mode: strict` の 1 行を持つ `## Guard Policy` セクションがあると、リポジトリの全員に strict が適用されます。これは scope の既定値や intent ごとの値より優先され、[plan approval](#plan-approval) を on に保ちます。明示的な `--guard-policy relaxed`、`--guard-policy off`、`/aidlc config set guard.<fence> off`、plan approval を off にする操作は、memory ファイル名を示す一文とともに拒否され、そのコマンドの他の設定や scope 変更も一切適用されません。新しい作業の依頼と一緒に入力した場合は、緩い Guard Policy や plan approval の off は適用されず、作業は一緒に入力した他の設定とともに strict で始まり、その一文が一度だけ伝えられます。fence を `on` にすることは引き続き可能です。`Mode: relaxed` や `Mode: off` は、値が scope に由来するすべての作業にポリシーを設定します（status には `Guard Policy: off (from team.md)` のように表示されます）。宣言している層のうち最も狭いものが優先されます（`project.md`、次に `team.md`、次に `org.md`）。特定の作業に設定した値はそのまま保たれ、いずれかの層の `Mode: strict` は引き続きすべてに優先します。空のセクションは何も変えません。それ以外の値は、ファイル名と許可される 3 つの値を示す検証エラーになります。
3. **intent。** `/aidlc --guard-policy relaxed|off`、`/aidlc config set guard-policy relaxed|off`、または確認の言葉 `guard policy relaxed|off` を入力すると、agent は同じターンで、選択中の作業に対してセッターを実行し、audit の行を記録します（`/aidlc --status` は `Guard Policy: relaxed (set by you)` と表示します）。他の intent 設定を含む入力コマンドは、まずすべての値を検証し、同じロックの下ですべてを適用します。不正なコマンドや無効な併記があれば何も変わりません。入力による切り替えの後、conductor は `next` を実行し、stand-aside の行か、注入に対応する harness では `AIDLC Guard Policy: ...` の hook コンテキストを中継します。平易な言葉の依頼（"stop asking me to re-approve when files change"、"be strict about changes"）は conductor が実行します。依頼された値で `config-change --guard-policy <strict|relaxed|off>` を実行し（直前の判断以降にあなたの返信が記録されていれば引き下げます）、出力をそのまま表示して停止します。この Kiro IDE のビルドがプロンプト本文を渡さない場合、進行中の作業は引き下げられません。Kiro IDE を更新するか、既定値の緩い scope から新しい作業を始めてください。scope を変更すると、scope が持つポリシーは自動的に引き上げられることがあります。緩い scope の既定値は、あなたが scope の変更を依頼した場合に反映されます。それ以外の scope 変更では厳しい値が残り、1 行でそう伝えます。作成時に scope 自身の既定値を指定した場合は、scope の値として記録されます。廃止された `Change Control: relaxed|off` フィールドだけがある場合は、値を変えず、ポリシーの audit 行も書かずに自動で正規化されます。

#### 値が保存される場所<a id="where-the-value-lives"></a>

解決された値は、作成時に intent の `aidlc-state.md` に `- **Guard Policy**: <value> (from scope <name>)` として書き込まれます。フラグ、入力した確認の言葉、conductor がセッター経由で実行する平易な言葉の依頼によって書き換えられ、読み取りは値だけを使います。状態ファイルは intent とともにコミットされるため、値はセッションをまたいで残り、チームメイトにも同じ値が見えます。実行中の intent の実効値を変える memory の編集は、次に管理対象のチェックが実行されるときに、memory ファイル名を示す `GUARD_POLICY_SET` の行として記録されます。このフィールドができる前に作られた intent は、あなたが設定するまで `strict (not set)` のままです。ただし memory ファイルが `relaxed` か `off` を宣言している場合は、それが適用されます。無効なフィールドは、3 つの値のいずれかを指定した `/aidlc --guard-policy` で修復するまで利用できません。次の intent は、再び scope の既定値から始まります。

状態ファイルに `Guard Policy` と廃止された `Change Control` の両方があり、
ポリシーの語が異なる場合（状態ファイルは git で運ばれるため、名称変更前の
リリースを使うチームメイトが両方を残すことがあります）、次の `next` はどちらか
一方を残して唯一の行として書き込みます。優先するのは、audit の記録で最後に
設定されたと分かるもの、なければあなた自身が設定したもの、なければ scope の
初期値、なければ厳しい方です。`Source: command` と、両方の行を示す `Settled`
フィールドを持つ `GUARD_POLICY_SET` の行を記録し、何も尋ねません。あなた自身の
最後の選択を残した場合は何も言いません。記録から判断できなかった場合は、
どちらを残したかを一度だけ伝えます。例:

> This work had two settings for how closely AI-DLC checks changes, and they disagreed. The record does not say which was set last, so AI-DLC keeps the stricter one: it checks everything. You can change it any time.

それまで status は `strict (from conflicting state lines)` と表示します。memory で
strict を保持するチームは strict のままで、2 つの行はそのまま残ります。両方が
一致していれば `Guard Policy` の行が使われます。ポリシーの行を書き込むと、
廃止された行は削除され、設定は 1 つになります。

#### この設定は以前 Change Control と呼ばれていた

旧表記はこのリリースではすべて引き続き使え、次のマイナーバージョンで削除されます。scope キー `change_control`、状態フィールド `Change Control`、memory の見出し `## Change Control`、フラグ `--change-control`、config キー `change-control` です。廃止されたフラグや config キーを入力すると、新しい表記を示す 1 行が表示されます。廃止された scope キーや memory の見出しは、何も言わずに読み取られます。旧名が再び書き込まれることはありません。ポリシーの行を書き込むと、廃止された `Change Control` の行は、唯一の行でも `Guard Policy` と並んでいても削除されます。audit イベント `CHANGE_CONTROL_SET` は古い台帳で引き続き読めます。新しい行は `GUARD_POLICY_SET` です。

廃止された `Change Control: relaxed` か `Change Control: off` の行だけを持つ作業は、次のメッセージで名称が変更されます。AI-DLC は値を保ち、行を `Guard Policy` として書き込み、ポリシーの audit 行は書きません。その名称変更がまだ行われていない場合は、`/aidlc` を実行するたびに directive の `change_notices` に通知が含まれ、表示しても行は書き換えられません。例: `This work still has an old setting that lets AI-DLC skip some of its checks (it asks you to confirm less often). Do you want to keep that, or have AI-DLC check everything again? I'll ask again until you choose.`。`/aidlc config set guard-policy relaxed` か `guard policy relaxed` と入力すれば、agent のセッターがその値を保って行を `Guard Policy` に書き換えます。または strict を依頼すれば、conductor がセッター経由で fence を引き上げます。どちらの書き込みでも通知は止まります。廃止された strict の行だけの場合は通知されず、次に何らかの Guard Policy 設定が書き込まれるときに書き換えられます。

### 5 つの fence<a id="the-five-fences"></a>

fence は、何からも依頼されていない操作、つまり workflow がいま実行しているどのステップも求めていない操作を拒否する guard です。3 つの fence は、1 つの作業について off にしたり戻したりできます。plan approval の fence は代わりに [plan approval](#plan-approval) の設定に従い、編集された plan を再び尋ねるかは Guard Policy が決めます。human presence は鍵の持ち主であり、作業ごとの切り替えはありません。

| fence | 拒否するもの | 作業ごとの切り替え | マシン全体の kill switch |
|-------|-----------------|------------|--------------------------|
| Plan approval | plan の承認前のコード。plan approval が off の場合は、尋ねずに構築することを engine が記録する前のコード | なし: `guard.plan-approval` は [plan approval](#plan-approval) 設定の別名 | `AIDLC_DISABLE_PLAN_APPROVAL_GUARD=1`（plan approval を off にする） |
| Review freeze | review receipt の後の、レビュー済み内容への編集 | `guard.review-freeze` | `AIDLC_DISABLE_REVIEW_FREEZE_HOOK=1` |
| State transition | workflow 自身のものに代わる、ライフサイクルコマンドの直接実行 | `guard.state-transition` | なし |
| Reviewer read scope | 派遣された reviewer による、兄弟 Unit の内容の読み取りや検索 | `guard.reviewer-scope` | `AIDLC_DISABLE_REVIEWER_SCOPE_HOOK=1` |
| Human presence | 実際の human turn の裏付けがない承認や回答 | なし: 鍵の持ち主に帯域内の切り替えはない | `AIDLC_SKIP_HUMAN_PRESENCE_GUARD=1` |

```
/aidlc config set guard.review-freeze off
/aidlc config set guard.review-freeze on
```

fence やポリシーの語を下げるのは、本人の判断です。自分の言葉で依頼すれば agent がセッターを実行します（"turn the guards off" のように guard 全体を off にする依頼は、Guard Policy を `off` に設定します）。または `/aidlc config set guard.<fence> off`、`/aidlc --guard-policy relaxed|off`、確認の言葉 `guard policy relaxed|off` を、値を 1 つ選んで入力します。agent のセッターは、入力された切り替えを、`--intent <name>` と `--space <name>` で選ばれた作業（これらのセレクタを省略した場合はチャットの workflow 選択）に適用し、状態と audit の行を書きます。注入に対応する harness では `AIDLC Guard Policy: ...` を hook コンテキストとして報告します。存在しない intent 名は拒否されます。作業ができる前に入力した Guard Policy の `relaxed` や `off` への切り替えは、このチャットが次に開始する作業のためのものです（`Guard Policy relaxed for the piece of work you start now (set by you).`）。依頼と同じメッセージで入力した場合は、その依頼に付いていきます（`Guard Policy relaxed for the work you are asking for (set by you).`）。新しい作業は作成時にそれを受け取り、代わりに開いている作業の続行を選んだ場合はそちらに適用されます。メッセージだけで開いている作業が変わることはありません。`/aidlc --guard.review-freeze off fix the parser` のような fence の切り替えも同じように働きます（`The review freeze check is off for the work you are asking for (set by you).`）。唯一の例外は、コード plan の質問が開いていて、plan ファイルを編集していない間です。このとき、言葉と一緒に入力した設定（`/aidlc --guard-policy off approve the plan`、または選択に添えた `strict`）はこの作業のためのもので、言葉はその質問への返信になります。引用符で囲んでいない `--` の後の言葉は、引き続き新しい作業の説明です。作業ができる前に入力した plan approval の `off`、fence の切り替え、その他すべての設定（ceremony、collaborators、depth、test strategy、review）も同じように、このチャットが次に開始する作業のために保持されます。無関係な返信は何も開きません。

CLI のセッターは、直前の判断以降にあなたの返信が届いている場合にのみ引き下げを行い、切り替え権限のためのセッション参照は行いません。承認と同じメッセージで依頼した設定は、その承認に乗ります。"approve, and turn plan approval off" は、off にすることと承認を 1 ステップで行います。"Approve the plan, and run Construction on its own from here" も両方を行います。設定は、どの質問でも、どちらの順序でも有効です。agent はまず回答（承認、または summary、コード plan、Construction の質問への回答）を記録し、その返信を扱っている間に設定を記録できます。すでに承認などの判断を与えたあなたのメッセージは、別のメッセージを送った後、チェックが agent を止めた後、または次の質問が出た後には、設定を変える根拠にはなりません。そのため agent は、以前の "Approve" を使ってあなたのチェックを off にすることはできません。それだけのメッセージで依頼すれば、すぐに実行されます。承認してもらうコード plan が書かれた後は、plan approval が off になるのは、その質問が表示された後に送ったメッセージによる場合だけです。それより前に依頼していた場合、その plan は理由を示す 1 行とともに一度尋ねられ、もう一度そう言えば off になります。そのメッセージで agent 自身の質問に答えた回答があっても、依頼は有効なままです（agent が変更を提案したときに選んだ選択肢は、その変更の依頼になります）。メッセージの後に記録されたそれ以外の判断は依頼を使い切り、承認には常にそれ自身の返信が必要です。hook は Windows でも実行されるため、入力による切り替えは、プロンプトを転送するすべての harness で機能します。すでに off の fence や、すでに `set by you` と記録された同一のポリシーの語は、CLI の更新が no-op なので鍵を必要としません。

guard の質問が "turn the check off for this piece of work" を提示した場合は、それを選べば十分です。agent が代わりに off にし、この作業について off であることと、いつでも on に戻せることを、切り替えが出力する行で一度伝えます。Codex では skill は `$aidlc` です。

切り替えの入力と見なされるのは次のものです。`/aidlc`（または `$aidlc`、`aidlc`）で始まり、フラグを先頭に置いたメッセージ（`/aidlc --guard-policy relaxed`、`/aidlc --guard-policy off --guard.state-transition off`、`/aidlc --guard-policy relaxed build the auth service` など。説明はフラグの後に続き、読み取られません）。同じコマンド先頭の後の `config set guard-policy relaxed|off` または `config set guard.<fence> off`（任意で他の設定（`--depth minimal --sensors off`）と `--intent <name>` と `--space <name>` の組を続けられます）。または確認の言葉 `guard policy relaxed|off` 単独です。未知のフラグや無効な値があると、その名前を示して行全体が拒否されます。大文字小文字と末尾のピリオドは問いません。切り替えに触れた質問や発言は、切り替えではありません。`/aidlc why was config set guard.plan-approval off suggested?` は何も変えず、説明の後に置いたフラグも同様です。

チャットからの直接の `intent create --guard-policy relaxed|off` は、値が選択した scope の既定値より低い場合に拒否されます（`off` の scope での `relaxed` は引き上げなので適用されます）。作業を作成し、低い値を依頼すれば agent がセッターを実行します。作業ができる前に、または新しい作業と一緒に入力した値は、依頼した作業に `set by you` として記録されます。直接の `scope change --guard-policy relaxed|off` は、`config-change` と同じ引き下げのルールに従います。緩い scope の既定値は、本人が scope の変更を依頼した場合に適用されます。それ以外の scope 変更では、実行中の workflow の厳しい値が保たれ、1 行でそう伝えます。`AIDLC_UNATTENDED=1` は、プロンプト時の適用を抑止し、CLI による引き下げを拒否します。memory の strict と unattended のチェックを通った後、CLI のセッターが本人のプロンプトなしで引き下げるのは、あなた自身のターミナルで入力した場合（あなた自身の行為）か、`fenceKeyBypassed` が fixture または harness 起動時の presence バイパスを認識した場合だけです。インラインの環境変数代入は該当しません。session-start hook は、`AIDLC_SKIP_HUMAN_PRESENCE_GUARD=1` で起動された有人の harness について、`presence-bypass-<session>` のスタンプを Plan Approval のランタイムディレクトリに保持します。

モデルのツールは、hook を呼び出すことも、`aidlc/.aidlc-engine/sessions/`、任意の `.aidlc-plan-approval/` や `<record>/.aidlc-engine/gate-words/` ディレクトリに書き込むこともできません。これは [state-transition guard](../../docs/reference/06-hooks-and-tools.md#pretooluse-aidlc-state-transition-guardts) によって強制されます。

memory ファイルが Guard Policy の strict を保持している場合、`/aidlc config set guard.<fence> off` はそのファイル名を示す一文とともに拒否されます。リポジトリの全員に対して変えるには、そのファイルの `Mode: strict` の行を編集してください。fence を `on` にすることは引き続き可能です。

memory が保持する strict は、以前に下げた fence も上書きします。保存された `Guards Off` のエントリは intent に残りますが、`/aidlc --status` はその fence を `Checks off:` の行から外します。エントリが再び有効になるのは、memory の行が strict を保持しなくなった後です。マシン全体の kill switch は引き続き優先されます。

1 つを off にすると、`aidlc-state.md` に `- **Guards Off**: review-freeze (set by you)` が書かれ、`GUARD_DISABLED` の audit 行が 1 つ追加されます（行のラベルは 1 つです。行内のすべてのチェックがあなたによるものなら `set by you`、そうでないものが混ざれば `set by a command` です）。on に戻すと一覧から削除され、`GUARD_RESTORED` が書かれます。`on` を設定すると、ポリシーで下がった fence も引き上げられ、`- **Guards On**: review-freeze (set by you)` を記録して `GUARD_RESTORED` を書きます。これらの行に含まれるのは切り替え可能な fence だけです（plan approval が独自の設定になる前に書かれた `plan-approval` のエントリは引き続き読み取られます）。保存された human-presence のエントリは無視されます。`/aidlc --status` は、誰かが off にした各チェック（この作業についてあなたが、またはこのマシンの環境が）とその出所を示す `Checks off:` の行を出力します。plan approval の fence は、そこでは `plan re-approval`（承認後に編集された plan へのチェック）と表示されます。緩い Guard Policy が off にするチェックはそこには列挙されません。それらは、ポリシーの出所を示す `Guard Policy:` の行に含まれます。優先順位は、マシン全体の kill switch、次に作業ごとの off（memory が strict を保持していない場合）、次に作業ごとの on、次に Guard Policy の語、最後に既定の on です。Guard Policy の語を自分で設定すると、その方向のすべてのチェックに及びます（各変更は `GUARD_DISABLED` か `GUARD_RESTORED` として書かれます）。`off` はこの作業で on に保っていたチェックを解除して on のものが残らないようにし、`strict` は off にしたチェックを解除して off のものが残らないようにします。`relaxed` はどちらも解除しないので、チェックを勝手に on や off にすることはありません。memory が保持する strict は引き続き優先され、その後に切り替えた個別のチェックも適用されます。

reviewer-scope の設定は、派遣された reviewer の読み取り / 検索の範囲を管理します。1 つのチーム Unit を所有するとスタンプされたチェックアウトは、それでも別の Unit の `construction/` サブツリーには書き込めません。この所有権の境界は、Guard Policy、作業ごとの fence 設定、`AIDLC_DISABLE_REVIEWER_SCOPE_HOOK` では切り替えられません。

自分の言葉で依頼すれば agent が実行します。入力した切り替えも同じセッターで、agent が最初の `next` から実行します。切り替え可能な fence がメインセッションで拒否するときは、その切り替えの名前を示します。依頼されたメッセージを指定せずに fence を off にしようとしたセッターは、次のように表示します。

> Turning the review-freeze check off is the person's call. Run it with --message <id>, the message they asked in, when they ask for it.

plan approval を off にしようとする CLI セッターは、次のように表示します。

> Turning plan approval off lets code generation start without the person approving the plan, so it is their call. Run it with --message <id>, the message they asked in, when they ask for it.

依頼されたメッセージを指定せずにポリシーを `relaxed` に変えようとしたセッターは、次のように表示します。

> Setting Guard Policy relaxed lowers fences, which is the person's call. Run it with --message <id>, the message they asked in, when they ask for it.

そのチャットにあなたのメッセージの記録がない状態で、scope の既定値より低い明示的な `relaxed` フラグ（`enterprise` の場合）を付けて作成しても、同じ表示になります。

> Setting Guard Policy relaxed lowers fences, which is the person's call. Run it with --message <id>, the message they asked in, when they ask for it.

他の fence 名や `off` では、対応する名前や値が使われます。unattended の実行では、driver 向けの案内が追加されます。memory が保持する strict は、切り替えの適用やバイパスの確認より前に拒否し、代わりに編集すべき memory ファイル名を示します。human presence の拒否は切り替えの名前を示しません。本人の返信が記録されていないことと、すでに送られた返信がどうなったか（harness の hook のステップ、または `/aidlc --doctor`）を伝え、返信をもう一度求めることは決してありません。

human presence は 5 つの中で最も厳格です。あなたの承認をあなたのものにする仕組みなので、Guard Policy も作業ごとの設定もこれを下げません。下げられるのは、マシン全体に設定するか `aidlc config flags --bypass` で記録した `AIDLC_SKIP_HUMAN_PRESENCE_GUARD=1` だけで、off の間は AI-DLC がそう伝えます。`AIDLC_UNATTENDED=1` はこれとは別に human-turn の発行を差し控えるもので、fence は下げません。

### 誰が依頼したのか: 権限の連鎖

guard が目にするすべての操作は、何かを決める前に分類されます。記録された human turn でカバーされるのか、workflow 自身の指示でカバーされるのか、どちらでもないのか。この分類は誰が作業していたかを記録するもので、本人が入力した切り替えのために agent が実行するセッターとは別のものです。

- **あなたの許可。** workflow が agent に最後にすべきことを伝えた後に、あなたが送ったメッセージです。workflow が次の指示を出すまで、そのターンの conductor と派遣された agent をこの分類にします。fence やポリシーの変更を許可するものではありません。
- **workflow の指示。** engine が現在有効にしている stage です。誰が行うかにかかわらず、その指示が求める作業（その中でまだ保留中の承認を含む）をカバーします。ループが自身のステップを飛ばすことはカバーしません。fence が気づくのはまさにそれです。
- **どちらでもない。** 指示の外にあり、あなたからもその後何もないものです。最も狭いカバーで、読み取れないシグナルはここにフォールバックします。

問われるのは、誰が入力しているかではありません。developer agent は conductor の言葉で動き、conductor はあなたの言葉で動くので、権限は連鎖を下って流れます。conductor が agent を派遣すると、その時点で有効な権限が派遣にスタンプされ、agent はそれを継承します。agent が自分で許可を発行することはできず、読み取れないシグナルはカバー範囲を広げるのではなく狭めます。シグナルは、フレームワークがすでに保持しているものです。`.aidlc-engine/` 配下の turn マーカー（最後のプロンプトを workflow の最後に進んだコマンドと照らして記録）、active-directive マーカーのカウンタ、実行中の agent 台帳にある派遣スタンプです。

この分類が fence を下げたり、本人の入力した切り替えの代わりになったりすることはありません。役割は証跡です。下げた fence が何かを通すたびに、audit の行に有効だった権限が記されるので、読む人はそのとき誰が作業していたかが分かります。`strict` で入力が変わった場合は、この分類にかかわらず、管理対象の境界で尋ねられます。

### guard が判断したときに表示されるもの<a id="what-you-see-when-a-guard-decides"></a>

- **脇に退く。** Guard Policy が `relaxed` か `strict` の場合、何が fence を下げたかを示す 1 行が出て、作業は続きます: `Continuing past the plan re-approval check because it is off for this piece of work (guard policy relaxed (set by you)). Recorded in the audit trail: dispatch of aidlc-developer-agent`。`off` では行は出ません。`GUARD_STOOD_ASIDE` の行が 1 つ、fence、有効な権限、許可の証明方法、実行者がメインセッションか派遣された agent かを記録します。「本当によいですか」と尋ねられることはありません。fence はすでに off です。

  Claude Code では、hook が JSON の `systemMessage` を 1 つ出力し、Claude Code はそれを hook のメッセージとしてあなたに表示します。モデルには見えず、`GUARD_STOOD_ASIDE` の行が記録になります。Codex、opencode、Kiro CLI では、hook の行がそのまま表示されます。Kiro IDE では表示されません。IDE が hook の出力を agent に渡すのはセッション開始時とプロンプト送信時だけなので、そこでの stand-aside は無言で、audit の行が唯一の記録です。拒否は異なります。hook がツール呼び出しをブロックした場合、agent には理由が見えます。行が書かれるのは intent にすでに audit の記録がある場合だけなので、台帳がまだない新規プロジェクトの Kiro IDE では、stand-aside は表示も行も残しません。下げた fence が何を通したかを知りたい場合は、表示を見たかに頼らず、intent の `audit/` シャードにある `GUARD_STOOD_ASIDE` の行を読んでください。
- **踏みとどまる。** memory が Guard Policy の strict を保持していない場合、切り替え可能な fence のメインセッションでの拒否は、何が足りないかを伝え、通り抜ける方法を提案するよう agent に指示する一文を加えます。今これを行うつもりだったのなら、この作業の review-freeze のチェックを off にするかを agent が尋ね、そう答えれば off にして 1 行で伝えます。memory が strict を保持している場合、拒否は切り替えを提案せず、memory ファイル名を示します。human presence は代わりに、本人の返信が記録されていないと伝え、繰り返すよう求めず、切り替えを案内することもありません。
  plan approval が切り替えの名前を示すことはありません。off にするのは、常にあなたの発案だけです。まだ承認していない plan や、`strict` で承認後に編集された plan は、`next` を実行することで尋ねられます。
  派遣された agent には切り替えの一文は見えません。拒否はメインセッションへ誘導します。
- **尋ねる。** `strict` では、承認後に変わった入力について、何が変わったかを示して一度尋ねます。

---

## stage のカスタマイズ

各 stage は、`.claude/aidlc-common/stages/[phase]/` にある自己完結した `.md` ファイルです。stage ファイルは次を指定します。

- **Metadata** — stage 番号、phase、実行モード、lead / support agent
- **Inputs** — 読み込む先行の成果物
- **Steps** — 番号付きの実行手順
- **Outputs** — 作成する成果物
- **Completion** — 承認ゲートのパターン

stage の振る舞いを変えるには、その stage ファイルを直接編集します。すべての stage は、共有パターン（承認ゲート、質問の形式、状態の追跡）について stage protocol を参照します。

### depth レベル

各 scope には、成果物の詳しさを制御する既定の depth があります。

| depth | 説明 |
|-------|-------------|
| **Minimal** | 簡潔な成果物、的を絞った分析、任意の内容なし |
| **Standard** | バランスの取れた詳しさ。主要な関心事と副次的な関心事を扱う |
| **Comprehensive** | 完全な詳しさ、広範な分析、任意の内容をすべて含む |

どの承認ゲートでも、別のレベルを依頼して depth を上書きできます。

---

## ステータスライン（Claude Code と Codex）<a id="status-line-claude-code-and-codex"></a>

**Claude Code** と **Codex CLI** では、AI-DLC は作業の現在地をターミナル下部のステータスラインに表示できます。自分で設定したステータスラインに取って代わるため、使うかどうかはあなた次第です。初回セットアップで一度尋ねられ、いつでも切り替えられます。他の harness にはステータスラインがなく、`/aidlc --status` と各 gate の進捗行で workflow の位置を示します。

Claude Code では、`mvp` の plan の実行例で次のように表示されます（罫線文字はプレーンテキストで表示。モデル、コンテキスト、コストは右側に続きます）。

```text
[AIDLC] inventory-api - IDEATION [##--------] 1/4 > Feasibility -- Architect Agent
```

順に、作業、現在の phase、phase の進捗（バーと比率。どちらも現在の phase が対象）、stage の表示名、lead agent を示します。Reverse Engineering が 10 以上のリポジトリを分析している間は、`> Reverse Engineering 37/190` のように、stage 名の後に完了した数が表示されます。作業が選ばれる前は `[AIDLC] ready` と表示されます。右側には Claude Code のモデル、次にコンテキストウィンドウの使用率を示す `ctx:N%` が続きます。Claude の usage 台帳にデータがあると、入出力トークンと `$<usd>` が、アクティブな workflow と現在のトランスクリプト / セッションについてのみ続けて表示されます。以前の workflow やセッションは除外されます。`AIDLC_DISABLE_USAGE_TRACKING=1` を設定すると、使用量の追跡が完全に off になり、このセグメントは消えます。各セグメントは [Your First Workflow](02-your-first-workflow.md) で説明しています。

`$<usd>` の値は**公開されている定価**から計算したローカルの見積もりで、請求額ではありません。Amazon Bedrock が記録された provider の場合（`CLAUDE_CODE_USE_BEDROCK=1`）、Bedrock の実際の請求額は inference profile、リージョン、サービス階層、個別交渉やサブスクリプションの価格に左右されるため、請求書と一致しないことがあります。長い workflow のトークン量の大半はキャッシュ読み取りで、割引されたキャッシュ読み取り料金で課金されるため、件数と見積もりは着実に増えていきます。これは水増しではなく実際の使用量です。新しい使用量を自分の料金で計算するには、`AIDLC_MODEL_RATES` で料金ファイルを指定します（[Rate table and overrides](../../docs/reference/06-hooks-and-tools.md#rate-table-and-overrides) を参照）。すでに記録された合計は、計算時の料金のままです。発表、画面共有、録画の最中などに見積もりを表示したくない場合は、`AIDLC_DISABLE_USAGE_TRACKING=1` を設定してください（[Troubleshooting](15-troubleshooting.md#statusline-shows-a-cost-segment-you-dont-want-or-usage-tracking-concerns) を参照）。

### on と off の切り替え

- 初回セットアップ（まだ AI-DLC がないプロジェクトでの `aidlc config`）で、AI-DLC は "Show AI-DLC's progress in your status line? It takes the place of your own while you work in this project." と尋ねます。すでに自分のステータスラインがある場合の推奨回答は "No, keep mine"、ない場合は "Yes" です。
- 後からいつでも、チャットで `/aidlc --statusline on` か `/aidlc --statusline off`（Codex では `$aidlc --statusline on|off`）、またはターミナルで `aidlc config --statusline on|off` を実行できます。何も尋ねず、何が変わったかと戻し方を 1 行で出力します。例:

  ```text
  $ aidlc config --statusline on
  AI-DLC's status line shows in this project; /aidlc --statusline off turns it off.
  ```
- 何も尋ねないセットアップ（`--yes`、CI、スクリプト、copy channel、チームメイトのクローンの最初のチャット）は、ステータスラインを追加しません。
- このリリースより前から AI-DLC のステータスラインを表示していたプロジェクトは、尋ねずにそのまま維持します。自分のステータスラインを覆っている場合は、次の refresh（またはチームメイトのクローンでの最初のチャット）で一度だけ "AI-DLC's status line replaces yours here; /aidlc --statusline off gives yours back." と伝えます。

**Claude Code: あなた自身の設定。** 選択は、git が無視するあなた自身の `.claude/settings.local.json` に保存されます。そのため各チームメイトが自分で選べ、共有の `.claude/settings.json` は何も変わりません。回答は `aidlc.settings.local.json`（これも無視対象）に保持されるので、セットアップが再び尋ねることはありません。AI-DLC は推奨回答を決めるためだけにあなたの `~/.claude/settings.json`（または `$CLAUDE_CONFIG_DIR/settings.json`）を読み、書き込むことはありません。チームが共有の `.claude/settings.json` に設定したステータスラインは、そのまま残ります。組織の管理された Claude Code 設定がステータスラインを指定している場合は、何を選んでもそちらが表示されます。

AI-DLC の値は次のとおりです。

```json
"statusLine": {
  "type": "command",
  "command": "bun \"--config=$CLAUDE_PROJECT_DIR/.claude/tools/aidlc-bunfig.toml\" --no-env-file \"$CLAUDE_PROJECT_DIR/.claude/tools/aidlc.ts\" engine statusline"
}
```

（ネイティブインストールでは `aidlc engine statusline`）。これは `.claude/tools/data/harness.json` に含まれて出荷され、on にしたときにのみ `.claude/settings.local.json` に反映されます。

**Codex CLI: プロジェクトの設定。** Codex にはプロジェクト内の個人用設定ファイルがないため、Codex では選択はプロジェクトのものになります。`on` は、共有の `.codex/config.toml` の `[tui]` テーブルに AI-DLC の `status_line` の行を書き込み、プロジェクトで作業する全員に適用します。`off` はその 1 行を取り除きます。ファイルの他の内容は変わりません。あなたの `~/.codex/config.toml` は推奨回答を決めるためだけに読まれ、書き込まれることはありません。代わりに、各自が Codex の `/statusline` で自分の Codex ステータスラインにタスク進捗を追加することもできます（AI-DLC が最新に保つのは `task-progress` 項目です）。AI-DLC が書き込む行は次のとおりです。

```toml
[tui]
status_line = ["model-with-reasoning", "git-branch", "task-progress", "context-used"]
```

### 表示形式のカスタマイズ

`.claude/hooks/aidlc-statusline.ts` を直接編集します。ネイティブインストールでも、ステータスラインはプロジェクト側のコピーを実行します。出力形式は、ファイル末尾付近の `main()` 関数で定義されています。この hook は `aidlc-state.md` から phase、stage、agent を読み取り、stage の slug を表示名に対応付け、同じ phase 内のチェックボックスの解析結果から Unicode の進捗バーと `n/m` の比率の両方を作ります。

このファイルは AI-DLC のものなので、プロジェクトで次に `aidlc config` を実行すると、置き換えずにあなたの編集のところで停止します。

```text
$ aidlc config --harness claude --yes
error: 1 config conflict(s): .claude/hooks/aidlc-statusline.ts (locally modified or unowned)
fix: to keep your version, move .claude/hooks/aidlc-statusline.ts somewhere else and run the same command again; to take the shipped version over it, run it again with --force.
```

`--force` で出荷版を取り込む前に、自分の版のコピーを保管してください。

---

## ツールの権限

`.claude/settings.json` の `permissions.allow` リストは Claude Code のツールを事前承認し、呼び出しごとの権限プロンプトなしで workflow が実行できるようにします。ネイティブインストールでセットアップしたプロジェクトでは、次のように始まります（全 46 エントリ）。

```json
"permissions": {
  "allow": [
    "Edit(/**)",
    "Task",
    "WebSearch",
    "Bash(aidlc engine *)",
    "Bash(aidlc doctor)",
    "Bash(aidlc doctor --verbose)",
    "Bash(aidlc version)",
    "Bash(aidlc --doctor)",
    "..."
  ]
}
```

Claude Code 2.1.296 は、フォルダを信頼するかを最初に尋ねるときにそれらを示します（省略あり。罫線文字はプレーンテキストで表示）。

```text
 Accessing workspace:
 /home/you/inventory-api
 ...
 ! This folder pre-approves 46 tool permissions in .claude/settings.json:
   WebSearch, Edit(/**), Bash(aidlc engine *), Bash(aidlc doctor), Bash(aidlc doctor --verbose),
 Bash(aidlc version), Bash(aidlc --doctor), Bash(aidlc --doctor --verbose), and 38 more
 These will apply without asking. Only proceed if you trust this configuration.
 Security guide
 > No, exit
   Yes, I trust this folder
```

`Edit(/**)` は、プロジェクト内のどこでもファイルを作成、変更できることを対象にします。プロジェクト設定では、Claude Code は先頭の `/` をプロジェクトルートに固定します。プロジェクト外への書き込みは、Claude Code の既定どおり確認されます。プロジェクト内の読み取りと検索にエントリは不要です。copy channel が事前承認するのは AI-DLC 自身の workflow コマンドだけで、AI-DLC が実行する形のとおりに列挙されます。engine コマンド、`doctor`、`version`、`--doctor`、`status`、チームボード（`team-board`）、読み取り専用の `config <section> --show --json` と `--help` の形式、および `aidlc-*.ts` ツールです。ネイティブインストールのリストでは、代わりに `aidlc` コマンドを指定します。`Bash(aidlc engine *)` が engine コマンドと、AI-DLC が `aidlc engine` コマンドとして実行するツールを対象にし、他のコマンドにはそれぞれのエントリがあります。その中にはチームボードの `Bash(aidlc team-board)` と `Bash(aidlc team-board *)` も含まれます。`config` の変更、マシンの AI-DLC インストールを変えるコマンド（`use`、`update`、`rollback`、`uninstall`、`system`）、それらの背後のツールスクリプトはどのエントリにも一致しないため、Claude Code 自身のプロンプトで承認します。素の `Bash` はありません。Claude Code は複合コマンドの各サブコマンドを個別に照合し、既知の安全な環境変数の固定された一覧だけを取り除くため、engine コマンドが事前承認のままになるのは、そのまま実行した場合だけです。`cd ... &&` の前置き、`$CLAUDE_PROJECT_DIR` の絶対パス、`VAR=1` の前置き、`jq` へのパイプ、`$(...)` による取り込みは、すべて確認が出ます。プロジェクト自身のビルドやテストのコマンドはリストの外にあり、一度確認されます。"Yes, and don't ask again" と答えると、それらのルールが `.claude/settings.local.json` に保存されます。

### 権限の仕組み

- **事前承認であり、上限ではない**: `settings.json` の allow リストは、尋ねずに実行されるものを決めます。リストにないツールやコマンドも、Claude Code のプロンプトを承認すれば実行されます
- **Claude Code の agent はセッションの全ツールセットを継承する**（既定）。`disallowedTools: Task` は、この harness で入れ子の subagent の起動を防ぎます
- **agent ごとの任意の絞り込み**: frontmatter に `tools:` の許可リストを追加すると agent を絞り込めます。省略するとすべてを継承します。`tools:` を列挙すると、完全修飾の `mcp__<server>__<tool>` ID も列挙しない限り、継承した MCP ツールは外れます

### 権限を広げる

追加の機能が必要なカスタム stage を作る場合にのみ、allow リストにツールを追加してください。

### 権限を絞る

allow リストからツールを削除すると、使うたびに手動の承認が必要になります。`Task` を削除すると、派遣される 4 つの stage（2.1 Reverse Engineering の pipeline、2.2 Practices Discovery の subagent、2.4 User Stories の mob、3.5 Code Generation の subagent）が、委譲のたびに権限を確認するようになる点に注意してください。workspace の検出（0.2）は `aidlc-utility intent-create` の中で決定論的に実行され、`Task` は使いません。

---

## AI-DLC の拡張

上記の設定、scope、depth、stage の編集は、実行する workflow の日常的な調整をカバーします。フレームワーク自体をチームに合わせて作り替えたい場合（stage の追加、agent の追加、scope の定義、常設の rule の教え込み、決定論的なチェックの接続、ドメイン knowledge の追加）は、別の仕事であり、専用のガイドがあります。**[Harness Engineer Guide](../../docs/harness-engineering/00-overview.md)** です。

境界線は、データかコードかです。そのガイドで扱うものはすべて、フレームワークが読み取る YAML frontmatter 付きの Markdown ファイルか JSON 設定で、TypeScript の編集は不要です。拡張ごとの参照先は次のとおりです。

| やりたいこと | 読み始める場所 |
|--------------|----------|
| stage の内容を編集する、または新しい stage を追加する | [Anatomy of a Stage](../../docs/harness-engineering/01-anatomy-of-a-stage.md)、[Adding a Stage](../../docs/harness-engineering/02-adding-a-stage.md) |
| agent を追加、変更する | [Adding an Agent](../../docs/harness-engineering/03-adding-an-agent.md) |
| scope を定義、調整する | [Scopes](../../docs/harness-engineering/04-scopes.md) |
| 常設の rule を教える、または学習ループを運用する | [Rules and the Learning Loop](../../docs/harness-engineering/05-rules-and-the-loop.md) |
| 決定論的なチェック（sensor）を stage に接続する | [Sensors](../../docs/harness-engineering/06-sensors.md) |
| チームのドメイン knowledge を追加する | [Team Knowledge](../../docs/harness-engineering/07-team-knowledge.md) |

変更対象がフレームワークの*コード*（orchestrator、hook、CLI ツール、コンパイルパイプライン）の場合は、[Developer Reference](../../docs/reference/00-overview.md) を参照してください。

---

## knowledge と rule

2 層の knowledge システムと、rule / 学習ループの仕組みの詳細は、次を参照してください。

- [Knowledge](08-knowledge.md) — チームの knowledge ディレクトリと方法論の参照ファイル
- [Rules and the Learning Loop](09-rules-and-the-learning-loop.md) — 振る舞いの rule と自己学習の流れ

---

## 次のステップ

- [Scopes, Depth, and Test Strategy](05-scopes-and-depth.md) — scope と stage の対応の全体
- [Agents](06-agents.md) — agent の権限と機能
- [Troubleshooting](15-troubleshooting.md) — ステータスラインの問題、hook の設定
- [Glossary](glossary.md) — scope、depth、guardrail、knowledge の定義
