# マルチチーム Construction と Workshop Mode

複数のチームや人が、承認済みの 1 つの作業の Unit を分担して構築できます。
各 Unit は、個人やチームが引き受けられる状態になります。lead のプロジェクトは、
その作業の Inception を実行した場所です。チームの構築方法は次のとおりです。

- **remote 上のチーム作業（コードがどのリポジトリにあっても）**（workspace の隣、
  ディスク上の任意の場所、`src/` 配下にある独自のリポジトリで、`repos.json` や
  作業の repo set が記録するもの、または workspace 自身のリポジトリ）: 各チームは
  自分の Unit を、自分の workspace で、自分の rule の下、lead が承認した内容の
  コピーから、Unit 名を付けたブランチ上で、独立した作業として構築し、各リポジトリへは
  そのリポジトリがいつも行う方法でマージします。lead のプロジェクトは、Unit が
  変更したすべてのリポジトリがマージされた時点でその Unit を完了と見なし、すべての
  Unit がそろったら Build and Test を実行します
  （[リポジトリをまたぐチーム](#teams-across-repos)）。
- **AI-DLC が `Home Location` を記録する前に始まったチーム作業と、コードが
  remote のない 1 台のマシン上の workspace 自身のリポジトリである作業**: チームは
  claim、publish、pin、gate、land を行います。統合担当の lead は scope していない
  main で作業し、各チームは claim した 1 つの Unit にスタンプされたチェックアウトで
  作業し、main が各 Unit を取り込みます
  （[workspace 自身のリポジトリを使うチーム](#teams-on-the-workspaces-own-repo)）。

ある作業がどちらになるかは、**Several teams or people** を選んだ時点で決まります。
remote 上のチーム作業は lead のプロジェクトの場所（`Home Location`）を記録します。
remote のない workspace 自身のリポジトリでの作業、remote にすでに以前に選ばれた
チームの claim がある作業、AI-DLC が `Home Location` を記録する前に始まった
チーム作業は、claim フローのままです。リポジトリの最上位より下のフォルダにある
プロジェクトは、1 つのセッションが構築します。選択肢はそのことを 1 行で伝え、
うまくいく方法（そのリポジトリの隣に独自の workspace を置く）を示します。
単独作業の Unit を引き受けたチームメイトは、どちらの構成でも、それを自分の
作業として構築します
（[単独作業の 2 人目と lead の最終承認](#a-second-person-on-solo-work-and-the-leads-sign-off)）。
Workshop mode はこの使い方の 1 つで、plan が作業を Unit に分割するどの scope でも
同じように動作します。

どちらにも必要なものは次のとおりです。

- 2 つ以上の Unit があり、Unit を 1 つずつ構築する Unit plan
  （`Construction Iteration: unit-major`）。チームを選ぶと設定されます。
- すべてのクローンが同じ Unit と claim を参照できるよう、git 管理された workspace。

git リポジトリではない workspace では、repo set が記録された作業は 1 つの
セッションが構築します。Construction の開始時に、AI-DLC はチーム作業には
workspace が git 管理である必要があると 1 行で伝え、
`set-unit-ownership team` は状態を変更する前に同じ行を示して拒否します。

Workshop scope の stage 構成と Minimal のテスト下限については、
[Scopes and Depth](05-scopes-and-depth.md#workshop) を参照してください。

---

## Construction の準備

統合担当の lead は、次を含めて Inception を完了します。

1. 正となる Unit DAG
2. `Construction Iteration: unit-major`
3. `Unit Ownership: team`
4. チームの gate の間隔（`per-stage` または `unit-end`）
5. 合意済みのブランチ戦略

Inception が 2 つ以上の Unit で終わると、Construction への最初のステップで、
誰が構築するかを一度だけ尋ねます。これはすべての scope と composed workflow で
共通です。**Just me** は `Unit Ownership: solo` を記録し、このセッションが
Unit を構築します。**Several teams or people** は `Unit Ownership: team` を
記録し、その際 stage ごとの plan を Unit 1 つずつの方式に切り替えます
（選択肢はそのことを伝え、lead が Unit ごとの最後に 1 回の承認を求めない限り、
Unit を構築する人がすべての stage の後で承認することも伝えます）。Unit が
1 つの plan、Unit plan がない場合、Construction がすでに進行中の場合は尋ねません。
どちらも選ばない返信をした場合は、このセッションが構築を続け、最初のステップで、
Unit を個人やチームが引き受けられるように開放する方法を伝えます。後で開放を
依頼すると、まだ始まっていない Unit が開放され、すでに始まったものはこのセッションに
残ります。チームの承認は、lead が最初のチーム承認の質問の前に Unit ごとの最後に
1 回の承認を依頼しない限り（`set-unit-gate-rhythm unit-end`）、すべての stage の
後に行われます（`per-stage`）。最初のチームのステップがこれを提案します。
claim フローでは、誰も Unit を引き受けていない間、そのステップはさらに、この
セッションがここで Unit を構築し、DAG の最初の Unit（scope が実行する場合は
walking skeleton）から始めることを一度だけ伝えます。共有 remote がある場合は、
ここで Unit を始めるステップが先に plan を共有するかを尋ねます（後述）。
remote がない場合は、git を通じて作業を共有するよう伝える行が表示され、Unit を
引き受ける人はそれから自分のクローンで `/aidlc` を実行します。

workspace が remote を持つ Git リポジトリの最上位にある場合、
**Several teams or people** を選ぶと、lead のプロジェクトの場所も記録されます。
状態の `Home Location` に、workspace 自身の remote が指すアドレス（読み取るだけで
変更しません。アドレス内のユーザー名やトークンは除きます）が入ります。独自の
コードリポジトリを記録する作業は、remote がない場合 `local` を記録します。
すべての Unit が開放されます。チーム名の指定はなく、誰でも、準備ができた Unit を
自分の作業している space から引き受けます。あなたのチェックアウトは lead の
プロジェクトのままで、1 つの Unit に scope されることはありません。lead の
プロジェクトは、scope が実行する場合は walking skeleton を構築し、Unit は
あなたがそう言った場合にのみ構築します（"build reporting here"、
`aidlc unit assign --here reporting`）。これは他と同じ「引き受け」で、claim は
lead のプロジェクトに書かれるので、その間チームメイトは引き受けられません。
チームメイトが先に引き受けた Unit は、その人のもののままです。それ以外の場合、
Unit が引き受けを待っているか、チームが構築している間はボードを表示し、何も
構築しません（[リポジトリをまたぐチーム](#teams-across-repos)）。remote のない
workspace 自身のリポジトリでの作業は Home Location を記録せず、claim、publish、
pin、gate、land のフローのままです
（[workspace 自身のリポジトリを使うチーム](#teams-on-the-workspaces-own-repo)）。

workspace 自身のリポジトリでは、lead のプロジェクトで構築した Unit が書いた
コード（walking skeleton）は plan と一緒に送られます。共有の質問はそれを挙げ
（"I'd commit the plan and checkout-ui's code, the 4 changed files here (new:
src/cart.tsx), and push main to origin, ..."）、共有はそれを `aidlc/` と一緒に
コミットします。そのため、どのチームが始める前にも、plan と skeleton は
一緒に main に届きます。保護された main では pull request を経由します。

scope が `skeleton: on` を記録している場合、DAG の最初の Unit は walking
skeleton です。claim が開放される前に scope していない main で実行され、
マージバックの gate は不要です。push された main の Unit Progress の行が
完了になると、claim が開放されます。`skeleton: off`、または作業の状態に
`Skeleton Stance: off` が記録されている場合は、依存が満たされた Unit がすぐに
開放されます。薄いエンドツーエンドのスライスを先に構築するかどうかに
チームの慣行が答えている場合、その答えは、**Several teams or people** を選んだ
後の最初のステップ（plan を共有する前）で読み取られます。あなたの回答が
記録されている一方で、共有 plan がまだ最初の Unit 以外のすべてを保留している
間は、ボードが一度だけそれを、解消するための共有方法とともに伝えます。

claim フローでは、Unit は共有 remote 上の plan から引き受けます。claim が
開放され（skeleton が off ならすぐに、on なら walking skeleton の承認後に）、
リポジトリに remote があると、main で Unit を始めるステップは、このセッションが
構築しようとする各 Unit の前に、plan を共有するかを一度尋ねます。

- **Share by direct push** は `aidlc unit share` を実行します。ここで git が
  変更ありと示すものをコミットし（質問は、ファイル数と、`aidlc/` 外の最大 10 件を
  変更、新規、削除の別と名前付きで挙げます。10 件を超える場合はプロジェクトの
  最上位に近いものを挙げ、残りの件数を示します。残りは共有前に `git status` で
  確認できます。無視ファイルと、`.gitignore`、`.gitattributes`、`AGENTS.md`、
  `opencode.json` のうち AI-DLC 自身の部分は含みません）、統合ブランチを通常の
  push で送ります（force はしません）。以後このチェックアウトは Unit を構築せず、
  ボードを表示します。このクローンにないコミットがあるために remote が push を
  拒否した場合は、コミットは保持され、理由が示され、質問が戻ってきます。main を
  pull してから共有してください。main が直接 push を受け付けない場合（ホストの
  ルール）は、共有はホストの言葉でそれを伝え、plan を専用ブランチに置くことを
  一度だけ提案します（下記）。
- **Share by pull request** は `aidlc unit share --branch` を実行します。同じように
  コミットし、そのコミットを専用ブランチ `aidlc-plan-<work>` に置いて、main
  ではなくそのブランチを push し、pull request を開くためのホスト自身のリンクを
  そのまま渡します。チェックアウトはそのブランチに移り、main は元のままです。
- **Build them here for now** は、その Unit をこのセッションで構築します。
  次の Unit の前に質問が戻ってきます。

チームの進め方が最初に置かれ、Recommended の印が付きます。Way of Working に
`- **Changes reach main**: by direct push` がない限りは **Share by pull
request**、あれば **Share by direct push** です。変更がブランチに届く方法を
あなたが伝えると、Practices Discovery がその行を `team.md` に書きます
（`by merge request` は pull request と見なします）。この行が指すのは、
Integration branch の行にあるブランチで、名前は何でも構いません。そのような行が
どこにもなければ、行ができる前にセットアップしたプロジェクトも含め、pull request が
既定です。pull request のない git ホストでは、`team.md` に
`- **Changes reach main**: by direct push` を追加してください。独自の方法を書いた
行は、どちらの選択肢にも印を付けません。pull request が先に来る場合は、質問自体が、
plan を pull request 用の専用ブランチに push すると伝えます。

入力する場合、同じステップは `/aidlc unit share`（push 後に何をコミットしたかを
示します）、または自分でのコミットと `git push origin main` です。

`Home Location` が記録されている場合、**Several teams or people** を選んだ後の
ステップは、送り先のコードリポジトリと各 Unit のリポジトリを示して、plan を
共有するかを一度尋ねます。**Share the plan** は `aidlc unit share
--plan` を実行し、あなた自身の git で 1 回 push して、そのリポジトリに独自の ref
として plan を置きます。ブランチやあなたのファイルには何も追加されず、ここでは
何もコミットされません。**Not now** は、共有したいと言うまで保留にします。
それまで誰も Unit を引き受けられず、ボードはここで構築しない各 Unit を、plan が
まだ共有されていないため待機中と表示します。Unit を引き受ける全員が読める別の
リポジトリに置きたい場合は、そう伝えてください。共有は
`--repo <name or address>` を受け付けます。plan を共有した後なら、plan をそこへ
移し、古いリポジトリに移動先を示すメモを残します（以前のバージョンは両方で
読めます）。AI-DLC は共有の通知を送らないので、Unit を引き受ける人に伝えて
ください。workspace にそのリポジトリのクローンがない人には、共有が示すアドレスが
必要です。リポジトリが応答しないか push を拒否した場合、共有は git の言葉で
それを伝えて何も書き込まず、質問は繰り返されません。接続できるようになったら
もう一度依頼してください。plan の共有後に追加した Unit は、再び共有するまで
共有 plan に含まれないため、その Unit 名を挙げて質問が一度戻ってきます。
あなたが答えるまで、ボードは、Unit を構築する人が各 stage の後で承認するか
（既定）、各 Unit の最後に 1 回承認するかを尋ねます。Unit を引き受ける人の
コンピュータには AI-DLC 2.12 以降が必要です。古いバージョンでは、引き受けられる
Unit を尋ねると、AI-DLC を今更新して続けるかという質問が一度返ります。AI-DLC
自体が更新を求めるのは、`aidlc/` 配下の記録が main に載ってからです
（`aidlc doctor` の指示どおりコミットして push してください）。

claim は依存関係のバッチ単位で開放されます。「delivery planning が完了した」
ことは、すべての Unit が claim 可能という意味ではありません。Unit は、すべての
`depends_on` の行がマージされるまでブロックされたままです。

---

## workspace 自身のリポジトリを使うチーム<a id="teams-on-the-workspaces-own-repo"></a>

AI-DLC が `Home Location` を記録する前に始まったチーム作業と、コードが remote の
ない 1 台のマシン上の workspace 自身のリポジトリである作業では、統合担当の lead は
scope していない main で作業し、各デリバリーチームは claim した 1 つの Unit に
スタンプされたチェックアウトで作業します。claim したチェックアウトは、その Unit の
Construction の連鎖（stage 3.1 から 3.5）を graph の順に実行し、main が各候補を
pin、gate、land します。チームのキー付き receipt が audit シャードと一緒に届くため、
main はマージ後にそれらの stage を再実行しません。チームは 1 つの git 名前空間を
共有するか、兄弟 worktree が 1 つのローカル ref データベースを共有します。

### 役割と構成

| 役割 | 責務 |
|------|----------------|
| **統合担当 lead** | main で Inception と必要な walking skeleton を進め、claim を監視し、完成した候補を pin し、merge gate を提示し、承認された Unit を取り込む |
| **Unit チーム** | 依存が満たされた Unit を 1 つ claim し、scope された 3.1-3.5 の連鎖を実行し、成果物 / receipt / ソースをコミットし、候補を publish する |
| **レビューグループ** | Unit で選ばれたチーム gate と、main 側の pin された merge gate に答える |

2 つの構成は、同じコマンドと同じ証拠を使います。

コマンド例は、harness に依存しない公開の文法を使います。インストールした
harness の `/aidlc` コマンド、または同梱の `aidlc` dispatcher から実行して
ください。どの例も `.claude/`、`.kiro/`、`.codex/` のツールパスを前提にしません。

#### チームごとのクローン

各チームは共有 remote をクローンします。claim の調整と候補の publish には
`refs/heads/claim/<intent-id8>/<unit>` を使います。

```bash
git clone <shared-remote> payments-team
cd payments-team
git fetch --all
aidlc unit claim payments --team "Payments team"
```

#### 兄弟 worktree

1 つのリポジトリが兄弟 worktree を作成します。remote が設定されていない場合に
限り、claim はアトミックな `git update-ref` を通じて共有のローカルブランチ名前空間を
使います。`origin` があれば、兄弟 worktree は別々のクローンと同じ remote ベースの
claim を使います。この構成は、1 台のマシンと決定論的なテストに便利です。
演習全体を意図的にローカル / オフラインにする場合にのみ remote を削除してください。

Bolt のディレクトリとブランチは `bolt-<id8>_<slug>` を使います。`<id8>` は選択中の
intent のレジストリ UUID の接尾辞で、`refs/heads/claim/<id8>/<unit>` の Unit claim
でも使われます。そのため、並行する intent は、1 つのチェックアウトでも、1 つの
クローンの複数の worktree にまたがっても、同じ Unit slug を衝突せずに使えます
（[#1252](https://github.com/awslabs/aidlc-workflows/issues/1252)）。命名とレガシー
互換性については
[Bolt identity](../../core/knowledge/aidlc-shared/worktree-info-schema.md#bolt-identity)
を参照してください。`create` が返すパスを使ってください。この例は intent の
識別子が `7c31e9a0` であることを前提とします。

```bash
# From unscoped main:
# Optional local-only mode: git remote remove origin
aidlc engine worktree create --slug payments --base main
cd .aidlc/worktrees/bolt-7c31e9a0_payments
aidlc unit claim payments --team "Payments team"
```

以下と同じ scope された構築と `publish` のコマンドを、その worktree から実行
します。main が候補を取り込んで push した後、main に戻り、
`aidlc engine worktree discard --slug payments` で完了したローカル worktree を
破棄します。Bun ベースの copy インストールでは、代わりに同じフラグで
`bun .claude/tools/aidlc-worktree.ts create` と `discard` を実行し、`.claude` を
自分の harness ディレクトリに置き換えます。discard は、チェックアウトとブランチを
削除する前に、追跡ファイル、無視されていない未追跡ファイル、レビュー済みの
ソース ref を退避します。後でその作業を確認するには
`aidlc engine worktree restore --slug payments` を実行します。新しく稼働中の
`bolt-7c31e9a0_payments` には触れずに、`.aidlc/restored/` 配下に隔離した
チェックアウトを作ります。
保存した特定の試行には `--parked <stamp>` を、チェックアウト時の変換を避けるには
値なしの `--raw` を追加します。無視された未追跡ファイルは保存されず、保存時の
`eol/text=auto` の正規化は restore で元に戻せません。

復旧用の ref を削除するには `aidlc engine worktree purge --slug payments` を
使います。任意で、特定の試行には `--parked <stamp>` を、非負の有限な日数より
厳密に古い試行には `--older-than <days>` を指定します。経過日数はスタンプの
UTC タイムスタンプで判断し、衝突回避の `-N` 接尾辞は無視します。2 つのセレクタは
同時に指定できません。一致する復元済みチェックアウトがある間は、別の場所に移動
されていても purge は拒否されます。doctor は保存された試行を情報として列挙し、
正確な slug、スタンプ、リポジトリに対する型付きの `restore_operation` と
`purge_operation` の値を示し、その後に `--intent <record-dir-name> --space <space>`
を付けて、アクティブな intent が変わっても操作がその所有 intent に結び付くように
します。conductor は、列挙された各 arg を argv としてそのまま使って `worktree` の
engine ルートを呼び出し、シェルコマンドに結合することはありません。任意の
`restore_command` と `purge_command` は、人が読むための安全な表示テキストです。
描画に失敗すると該当するコマンドは省かれ、操作を保ったまま
`restore_command_error` か `purge_command_error` が示されます。保存対象として
レビュー済みのソース ref しか残っていなかった場合、その試行は
`parked_commit: "-"` を持つ `evidence-only` です。復元できるファイルはなく、abort は
`restore_operation`、`restore_hint`、`restore_hint_error`、`parked_excludes` を
省き、doctor は purge の操作と、そのコマンドまたはエラーのフィールドだけを
提示します。復旧の手順は
[ファイルを取り戻す](15-troubleshooting.md#a-bolt-attempt-was-set-aside-getting-the-files-back)、
フラグは [CLI Commands](12-cli-commands.md#aidlc-engine-worktree-purge-remove-recovery-refs)
を参照してください。

作成は、レジストリ UUID のない intent を拒否します。Construction の前に、その
intent を adopt するか作り直してください。クリーンアップも、Bolt ブランチが別の
worktree パスでチェックアウトされている場合は拒否し、ブランチや保持 / 退避された
ref を削除する代わりに、その所有者を示します。アップグレード前のレガシーな
`bolt-<slug>` の Bolt は、intent の由来が一致する場合にのみ、merge、discard、
purge を完了まで実行できます。新しい Bolt がその形式を使うことはありません。
`doctor` は両方の形式を報告します。

通常の scope された `next`、ライフサイクル、レビュー、gate の作業はオフライン
優先です。ネットワークアクセスは、明示的な claim、share、publish、status、pin、
merge ref の検証操作と、Unit の claim を持たないチェックアウトのボードに限定
されます。team mode のそのようなチェックアウトでは、`/aidlc` のたびに、共有
remote からチームの claim ref だけを取得します（ベストエフォート、最長でも数秒、
プロンプトなし。remote が応答しない場合、ボードはこのクローンが最後に確認した
内容を表示していると一度だけ伝えます）。

### claim、構築、publish

#### 1. claim

共有 remote のチーム自身のクローンでは、`/aidlc` が、開放されている Unit の
組み合わせごとに一度、引き受けられる Unit を提示します: "2 Units are open to take:
payments and refunds; billing is with Billing team. Take one? I'd label your
team "Alice"; say another name to use it instead."。各選択肢は、その Unit を何が
待っているかを示します（"invoicing waits on it"）。1 つ選ぶと、そのラベル
（あなたの git ユーザー名）、または選択と一緒に指定した名前で、あなたの
チームの claim になります。**Not now** はボードを表示します。作業を自分で実行
したクローン（lead 自身のチェックアウト）には尋ねません。participant マーカーは、
引き続きクローンを手動で選択対象にする印を付け（`aidlc unit participate`）、
claim は直接入力することもできます。

```bash
aidlc unit claim payments --team "Payments team"
```

同時に claim した場合、勝つのは正確に 1 人だけです。このコマンドは、チェックアウトに
space、intent、Unit、世代、nonce、gate の間隔をスタンプします。自身の audit
シャードがすでに main にあるチェックアウト（lead 自身のチェックアウトや、その
コピー）は、Unit の証拠を claim 専用の新しいシャードに保持するので、新しい
クローンと同じように publish と pin ができます。

同じ試行を別のマシンのチームメイトに引き渡すには、claim ref を push します。
チームメイトは取得して、正確に対応するローカルの `claim/<intent-id8>/<unit>`
ブランチをチェックアウトし、次を実行します。

```bash
aidlc unit adopt payments
```

adopt は、チェックアウトした内容を稼働中の ref と照合し、claim に紐付いた audit
シャードを保つので、チームメイトは後続の試行を作らずに再開して publish できます。

#### 2. 構築

claim したチェックアウトで `/aidlc` を実行します。engine はスタンプされた Unit
だけをルーティングします。

1. Functional Design (3.1)
2. NFR Requirements (3.2)
3. NFR Design (3.3)
4. Infrastructure Design (3.4)
5. Code Generation (3.5)

Code Generation は通常、Unit のコード plan の承認を待ちます。[plan approval](13-customization.md#plan-approval) が off の場合は、尋ねずに構築できます。

Unit が現在いるステップへの変更は、一時停止していても依頼できます。他の Unit の作業はそのまま残ります。

gate の間隔は、チームのレビューのタイミングを制御します。

- `per-stage`: 確定した `(stage, Unit)` ごとに gate を 1 つ
- `unit-end`: 3.5 の後にチームの完了 gate を 1 つ
- どちらの間隔でも、main 側の pin された merge gate が 1 つ加わる

Unit が完了して承認されると、`/aidlc` は、コミットして main でのレビュー用に
publish するかを一度尋ねます。**Commit and publish** は
`aidlc unit publish payments --commit` を実行します。これは Unit 自身の作業
（すべての追跡ファイルの変更、`aidlc/` 配下の記録、ソースマニフェストに列挙された
新規ファイル。質問は共有の質問と同じく、ファイル数と、変更、新規、削除の別と名前を
最大 10 件挙げます）をコミットしてから publish します。AI-DLC 自身のインストールや、
無視されていない `node_modules` などの他の新規ファイルは、コミットされずにディスクに
残り、publish は除外した件数を一度だけ伝えます。含めたいものを伝えれば、それらを
含めて再び publish します（`--include <path>`）。**Not now** は保留にし、その後の
ステップはまだ publish されていないと伝えるので、後で依頼すれば publish されます。
publish には、追跡ファイルに変更がないチェックアウトが必要です。新しいクローンで
セッションが始まるときに AI-DLC が書く、`.gitignore`、`.gitattributes`、
`AGENTS.md`、`opencode.json` の AI-DLC 自身の部分は数えません。手動で行う場合:

```bash
git add -A
git commit -m "Complete payments Unit"
aidlc unit publish payments
```

`publish` は候補コミットを作成します。そのツリーはチームがコミットした作業で、
親は claim の履歴と実装の履歴の両方を結び付けます。claim ref は CAS で更新
されます。publish は統合ではありません。候補には、pin が受け付ける行を含む claim の
audit シャードと、その receipt が指すレビュー記録（AI-DLC はこれらをコミットから
除いています）が含まれ、他のすべての audit シャードと stage の共有日誌は main に
あるとおりになります。除外された内容はチェックアウト自身の履歴に残り、publish は
行数を伝えます。Unit の `construction/<unit>/` フォルダ外の他の記録への変更
（`contract-summary.md` などの Inception の成果物）も publish されますが、pin が
拒否するため、publish はそのファイル名を示します。ブランチから外し、main で変更して、
もう一度 publish してください。pin と land もこれを拒否し、Unit を claim している
チェックアウトでそうするよう伝えます。

### pin、gate、land

すべてのマージ系コマンドは、scope していない main か、Unit の claim を持たない
プロジェクトの任意のチェックアウトから実行します。

#### 1. 候補を pin する

そのようなチェックアウトでは、`/aidlc` が共有 remote からチームの claim を読み取る
ので（上記）、チームが Unit を publish すると、次の `/aidlc` は、publish された
コミットごとに一度尋ねます: "payments is ready from Payments team: review and merge
it?"。**Review and merge payments** は `aidlc unit pin payments` を実行し、必要な
ものは自分で取得します。下記の merge gate は同じターンで続きます。**Not
now** はボードに 1 行を残します。入力する場合:

```bash
aidlc unit pin payments
```

pin は、正確な 1 つの候補 OID と試行の世代を記録します。証拠はマージや worktree の
作成ではなく、git のオブジェクト操作（plumbing）で読み取ります。

- 必要な Unit の成果物
- アクティブな stage の `UNIT_COMPLETED` receipt
- claim の間隔でのチーム gate の承認
- 必要な各レビューの `READY` 判定、または `NOT-READY` のままのレビューの後に、
  未解決の指摘を受け入れてチームがその stage を承認したこと（指摘の修正を求めた
  承認は、次のレビューを待つ）。証拠の `reviewers_ready` には、未解決がない状態で
  承認された stage だけが入る。`reviewers_approved_over_concerns` には、どちらの
  判定でも、指摘が未解決のまま承認されたすべての stage が、各指摘の ID、重大度、
  承認がそれについて記録した内容とともに挙がる
- Code Generation を実行した Unit では、plan のフィンガープリントと、その承認、
  または plan approval が off の状態で構築されたという記録
- 候補の状態の行
- 持ち運び可能なチームの audit シャード
- `git merge-tree` で試した（チェックアウトも index も動かさない）、コンフリクト
  するファイルがない main とのマージ。コンフリクトがあれば、merge の質問の前に、
  ファイル名と Unit owner の次の手順を示して拒否する（ここでの取り込みがまだ
  origin にない場合は、先に main を push する。origin/main をマージしても owner には
  何も届かない）

**信頼モデル。** claim に紐付くチームのシャードは、そのチーム自身の、試行を
キーにした `UNIT_COMPLETED`、チーム gate、reviewer の receipt を持てます。これらの
行はチームの申告です。pin は必要な成果物とフィンガープリントを再検証し、残る
信頼は pin された merge gate で人がレビューします。チームのシャードは、
`HUMAN_TURN`、`MERGE_DISPATCH_*`、`UNIT_MERGED`、unit-merge gate、他の Unit の
receipt、他の / 新しい audit シャードを持つことはできません。claim した
チェックアウトは、pin が受け付ける行だけを claim のシャードに書きます。それ以外に
記録するもの（セッション、ターン、回答）は、intent の record の
`.aidlc-engine/audit/` 配下のローカル記録に残り、どのコミットにも入らないので、
取り込み後の claimant の pull はすべての行を保ちます。pin と land は、claim した
Unit のサブツリー外の workflow 記録の変更も拒否します。Unit の record ツリー外の
プロダクトソースのパスは、人が重複を判断できるように gate の証拠に表示されたまま
になります。チームが Unit の作業中に残した rule（space の `memory/project.md` や
`memory/team.md`）も同様で、これは Unit と一緒に main に取り込まれます。他の共有
ファイルと同じく、claim 以降に main が変更した rules ファイル（別の Unit が残した
rule が先に取り込まれた）は取り込みを止めます。main に rebase して、もう一度
publish し、再び pin してください。

claim が解放 / 再 claim された場合や、pin の後に ref が動いた場合、gate と取り込みの
コマンドは拒否します。`pin` を再実行し、新しい OID を明示的にレビューしてください。
レジストリに到達できない場合、gate と land は pin が tombstone されていないことを
証明できないため、安全側に失敗します（fail closed）。

#### 2. merge gate を提示する

pin の出力は merge gate（`merge_gate`）を持ちます。質問、そのマージ戦略と対象、
各回答を記録するコマンドです。agent は pin 自体のターンでそれを一度尋ねます。
pin した Unit は、pin が取得した統合ブランチへの通常のマージ（戦略は `merge`）で
取り込まれるので、レビュー済み OID は直接の親になります。これは本人に選択肢として
提示せず、チームのマージの既定値（出荷される `org.md` では squash）は他のすべての
マージに適用されます。pin の後の本人の返信が、gate が記録する回答です。

統合担当の lead は、証拠の要約と pin した OID を人に提示し、回答を記録します。
返信は pin の gate コマンドが指定するファイルに、シェルが読まないように agent の
ファイルツールで書き込まれ、gate はそこから読み取ります。

```bash
aidlc unit gate payments \
  --decision approve \
  --request-file aidlc/.aidlc-engine/request-text/gate-payments.txt
```

承認の出力は land コマンドを示し、追加の質問なしで同じターンに実行されます。却下
すると候補はマージされずに残ります。`Merge-Held: true` を持つ候補は、チームが
HOLD-MERGE の手順を解決して再び publish し、main が再 pin するまで拒否されます。

#### 3. land

```bash
aidlc unit land payments --target main
```

取り込み（landing）は順序があり、再開できます。

1. **まず git の内容。** 統合ブランチを再取得し、承認された Unit の Unit DAG の
   エントリ、その種類、アクティブな stage の列、証拠がまだ最新であることを
   確認してから、pin した OID をマージします。contract のドリフトは変更前に拒否
   され、rebase、再 publish、再 pin、新しい merge gate が必要です。main の
   `aidlc-state.md`、ランタイム graph、カーソル、engine のマーカーは保持され、
   チームの新しい audit シャードと Unit ごとの成果物 / ソースが取り込まれます。
   その時点の main とのコンフリクトは pin がすでに拒否しています。その後に
   取り込まれた Unit との実際のソースコンフリクトは、クリーンなチェックアウトに
   戻すように中止し、ファイルを列挙します。共有ファイルがきれいに自動マージ
   されても、結果が pin した候補と異なる場合は拒否されます。rebase して再 publish
   してください。この時点では、どの Unit の行も折り込まれていません。Unit は、
   依存するすべての Unit が取り込まれた後にのみ取り込まれます。
2. **状態の折り込み。** intent ごとのロックの下で、運ばれてきた候補の receipt を
   導出し、main の単一値と他の行を保ちながらマージ済み Unit の行を書き、その後
   `UNIT_MERGED` を発行します。
3. **audit / 仕上げ。** main の状態とマージのライフサイクルの行をコミットし、
   ローカルのトランザクションを完了にします。

Unit を claim したチェックアウトが取り込み後の main を pull すると、その Unit に
縛られなくなります。record は Unit がマージ済みであることを示し、履歴はマージ
済みの claim を保持するので、`/aidlc`、pin、次の claim は、そこでも main と同じ
ように動作します。

復旧のために、ステップを個別に実行することもできます。

```bash
aidlc unit land payments --step git
aidlc unit land payments --step state
aidlc unit land payments --step audit
```

各ステップは冪等です。`merge-status` はローカルのトランザクションを表示します。

```bash
aidlc unit merge-status payments
```

他のチームと今後の claim チェックは、取り込んだ対象ブランチが push されると、
新しい統合状態を認識します。remote にまだ取り込みコミットがない場合、land の
出力は次の手順を示し、そのステップは一度尋ねます: "Push main
to origin now so everyone else sees payments landed?"。**Push main** は
`aidlc unit share`（通常の push）を実行し、**Not now** はボードに 1 行を残します。
手動の場合:

```bash
git push origin main
```

依存する Unit は、マージ済みの行を基に claim 可能になります。最後の行がマージ
されると、Unit ごとのブロックが確定し、main は単独の Construction とまったく
同じように Build and Test (3.6)、次に CI Pipeline (3.7) へルーティングします。
main は、それより前に Build and Test へ進むこともできます（入力するなら
`/aidlc --stage build-and-test`、または平易な言葉で依頼）。誰かがすでに引き受けて
いるかにかかわらず、Unit は引き続きチームが構築するものなので、先へ進んでも
保たれます。移動は、まだ残っている Unit とそれぞれの担当を一度だけ伝え
（"Still open on main, and landing as they
finish: gamma (team-g); beta, not taken yet."）、各 Unit はチームが仕上げると
引き続きレビューのためにあなたに届き、main に加わります。すべての Unit がそろうと、
status は Unit の stage を完了と数えます。Unit を自分で構築して一部を未構築の
まま残すと、status がまだそれらを列挙していても作業が終了することがあります。
最初の Unit の stage に戻る（例えば `/aidlc --stage functional-design`）と、ここで
それらが拾われ、完了済みの Unit もその stage をもう一度通ります。誰かが Unit を
引き受けた後に、main ですべての Unit の Unit stage をやり直すと
（"redo the functional design"）、main 自身が構築している Unit についてのみ
再オープンされ、残したものとその理由が示されます
（"Redoing Functional Design for unit beta. alpha is finished and
gamma is built by team-g, so they are not redone here."）。該当がなければ何も
変わらず、その行がそう伝えます。チームが完了した Unit は承認を保ちます。

### dispatcher、status、ヘルスチェック

scope していない main では、チームの fan-out が有効な間、`/aidlc` はターンを
終端する dispatcher になります。決定論的な 1 つのボードをそのまま描画します。

- 担当、stage / gate ごとのセル、マージ状態を含む Unit Progress
- 担当、試行の世代、**観測した ref の活動**を含むローカルの claim スキャン
  （git の ref には push のタイムスタンプがない）
- merge gate や取り込みの復旧を待つ pin 済みの候補
- claim 可能な Unit と、依存でブロックされた Unit

main または scope された任意のチェックアウトから `/aidlc --status` を実行すると、
同じボードが読み取り専用のスナップショットとして得られます。fetch は行わず、
状態、キャッシュ、audit の行も書きません。space / intent の明示的なセレクタは、
status のヘッダー、Unit DAG、claim、merge ジャーナルを同じ識別子にそろえます。
ボードは、次の claim、gate、`aidlc unit land` の復旧コマンド、チームが publish して
そこでレビュー待ちの各 Unit、remote にまだない取り込みを示します。現在 claim
できる Unit がない参加者は、main の単独ウォークに入るのではなく、この終端の
ボードを受け取ります。解放された claim の履歴だけでは fan-out は有効のままに
なりません。稼働中の claim も未完了のマージトランザクションもなくなると、main は
通常の Construction のウォークを再開します。

新しいクローンに複数の intent があり、active-intent のカーソルがない場合、選択
画面は、混在するチーム workspace に `team construction, 2
units claimable` や `parked at code-generation` などの状態を注記します。完了した
intent は、続けることがないため、どの workspace でも選択画面から除かれます。
`/aidlc intent list` には引き続き表示されます。他のすべての作業は、現在地
（`at Requirements Analysis`）とともに列挙されます。そこで引数なしの `/aidlc` や
`/aidlc --resume` を実行すると常に尋ねます。作業がないと答えることはありません。

`/aidlc --doctor` は、ローカルのみの claim の照合を追加します。

- 解放 / 置き換えられた試行のチェックアウトスタンプが残っている場合は、修正が
  必要な stale-stamp の指摘
- 観測タイムスタンプがあるのに 24 時間 ref の動きが観測されない稼働中の claim は
  異常。解放は引き続き人の明示的な判断
- 観測タイムスタンプのないアップグレード前のキャッシュは、誤った無活動の指摘
  ではなく、基準値の注意を受ける
- intent id がローカルに存在しなくなった claim ref は orphan の指摘

doctor が fetch や claim の解放を行うことはありません。

### 解放、救出、再開

チームが完了できない場合、統合担当の lead は scope していない main から claim を
解放します。

```bash
aidlc unit release payments
```

解放は、世代を上げる tombstone を publish します。古い receipt は履歴として残り
ますが、後続の試行やマージを認可できません。有用なソース / 成果物は、後続の
新しく claim したチェックアウトに cherry-pick かコピーをして保ってください。

狭い競合が 1 つあり、明示的な復旧手段があります。レビュー済みのマージコミットが
すでにローカルに取り込まれ（`land --step git`）、その後ちょうどその試行が解放
された場合は、取り込んだコミットを確認し、折り込みの前に人の承知を記録します。

```bash
aidlc unit land payments --accept-released-attempt \
  --user-input "I inspected the landed commit and accept completing this tombstoned attempt"
```

これが受け付けられるのは、直前の版が pin した OID である直近の tombstone に
対して、状態の折り込み前の場合だけで、後続の claim には決して適用されません。
ジャーナルと main の audit が、tombstone と承知を記録します。

以前に解放 / 再 claim をした後で、意図して 2 回目の解放をする場合は、現在の
nonce に結び付けます。

```bash
aidlc unit status
aidlc unit release payments --expect-nonce <nonce>
```

claim したチェックアウトは、ネットワークアクセスなしで、ローカルのスタンプと
ディスク上の証拠から再開します。新しいチームメイトのチェックアウトは、正確な
claim ブランチ上で `aidlc unit adopt <unit>` を一度実行する必要があります。
claim、adopt、publish、pin の前には pull / fetch してください。通常の scope
された `/aidlc` の再開にレジストリは不要です。

---

## リポジトリをまたぐチーム<a id="teams-across-repos"></a>

remote 上のチーム作業では、コードがどのリポジトリにあっても（独自のコード
リポジトリでも、workspace 自身のリポジトリでも）、**Several teams or people** を
選ぶと `Home Location` が記録され、Unit を引き受ける人はそれを独立した作業として
構築します。それぞれが、自分のログインで lead のプロジェクトのリポジトリに
アクセスできる必要があります。

lead のプロジェクトの Build and Test の前に、このチェックアウトにまだマージ済みの
全 Unit がない場合（workspace 自身のリポジトリでは、あなたの main がそれらの
マージの分だけ remote より遅れている場合）、AI-DLC は一度尋ねます: "Every Unit is
merged, and your
main does not have refunds and reporting yet. Bring it up to date with
origin/main first, so Build and Test runs on the merged code?"。**Bring main up
to date** は `aidlc unit catch-up` を実行します。index のコピーで移動を試した上で、
各リポジトリのブランチを remote のブランチまで fast-forward のみで進めるので、
あなたのものは何も変わりません。git が移動できない場合（あなたのファイルが
邪魔になる）は、行が git の言葉でそれを伝え、何も変わりません。**Run Build and
Test on what is here** は stage をそのまま開始し、何が欠けているかを一度だけ
伝えます。

チームがまだ構築している間に lead が Unit の stage より先に作業を進めた場合、
それ以降にマージされた各 Unit は、Unit の stage の間と同じように lead の次の
ステップで記録されます（"refunds
is merged in the repo. Written on the plan."）。Build and Test はここにあるもので
実行され、欠けているものを一度だけ伝えます。上記の質問は、すべての Unit が完了
した時点で出ます。lead の最終承認（sign-off）が on の場合、stage が残っている間は、
マージを記録するステップがそれを一度尋ねます（"refunds came back from
bea: the repo merged. Sign it off?"）。stage が承認待ちの場合は、その承認の次の
ステップで尋ねます。**Not now** の後も作業は進み、移動時と作業の終了時には、lead が
sign-off するまで "refunds waits for your sign-off." と表示されます。作業の最後の
stage より後のマージについては尋ねません。作業の終了時に待機中だと伝え、lead は
自分の言葉で sign-off します。作業を主導していないクローンでは、何も記録され
ません。

### 3 つの構成

- **全員で 1 つの workspace。** 各チームメンバーは lead の workspace を
  クローンします。Unit はそこで提示され、各チームの構築は同じリポジトリの
  専用の space（`aidlc/spaces/<team>/`）にあります。
- **チームごとの workspace。** チームは独自の workspace リポジトリを作ります。
  lead のものから作る（lead の record が読み取り専用で付いてきて、続きを行う
  対象として提示されることはありません）か、lead のものを何も含めずに作ります。
  後者では、チームメンバーが lead のプロジェクトの場所を一度伝えます
  （[lead のアドレスで Unit を引き受ける](#take-a-unit-by-the-leads-address)）。
  Unit は lead のプロジェクトのアドレスで到達します。
- **個人のコピー。** 1 人が自分のコピーをクローンします。`origin` の指す先に
  応じて、上の 2 つのどちらかとして動作します。

コードリポジトリはディスク上のどこにあっても構いません。`repos.json` が各
リポジトリのパスを指定し、個人の `repos.local.json` がその人独自のパスを指定します
（[Declaring the repo set](03-spaces-and-intents.md#declaring-the-repo-set-optional-manifest)）。

**1 台のマシンでチームを試す。** チームメイトごとに 1 つのクローンを使い、各
クローンに独自の git の名前とメールを設定します。そのクローン内で
`git config user.name "<name>"` と `git config user.email "<email>"` を実行します
（`--global` は付けません。付けるとマシン上のすべてのクローンに設定されます）。
AI-DLC は、Unit を引き受けたクローンの git の名前かメールで、誰が引き受けたかを
判別します。名前とメールが同じ 2 つのクローンは AI-DLC にとって同一人物なので、
一方で引き受けた Unit は、もう一方ではチームメイトではなくあなたのものとして
表示されます。1 つのクローンの worktree は名前とメールを共有するので、各
チームメイトには専用のクローンを用意してください。

### Unit を自分のチームの作業として引き受ける<a id="take-a-unit-as-your-teams-own-work"></a>

lead のプロジェクトが `Home Location` を記録している場合、各チームは自分の
Unit を、自分の workspace で自分の rule の下、独立した作業として構築します。
lead の workspace のクローンでは、そこで自分の作業を何も選んでいない状態で
`/aidlc` を実行すると、workspace がすでに持っているもの（lead の plan と、git が
最後に取り込んだ claim）から、引き受けられる Unit を提示します。独自の workspace
では、`/aidlc` は何を構築するかを待ちます。引き受けられる Unit を尋ねると、同じ
提示が出ます（workspace に plan が共有されているリポジトリのクローンがない場合は、
先に plan のアドレスを尋ねます）。lead に、合意した慣行（`team.md`）や、
テンプレートの注記を超える独自のプロジェクト rule（`project.md`）がある場合は、
同じ質問がそれを一度だけ伝えます。各 **Start <unit>** は lead の慣行（または
プロジェクト rule、または両方。詳細に見出し名で示されます）にも従います。これが
推奨の方法で、それらの各ファイルを、置かれた場所のまま読み取り専用で、チーム
自身の同名ファイルの直前に読み込むので、チームのものが上に重なります。もう 1 つの
選択肢は、チーム自身の rule のみで Unit を引き受けます。Unit が 1 つ提示されて
いる場合は **Start <unit> under your team's own rules only**、それ以外は
**Start one under your team's own rules only** で、どの Unit かを尋ねます。
チーム自身の構築が完了または push 済みのクローンでは、`/aidlc` は開始できる
Unit を、チャットごとに一度提示します。「すべて完了」や新しい作業を提示することは
ありません。push 済みの構築、または push を保留した構築がある場合、新しい
チャットの最初の言葉が先に読まれます。Unit を名指しする言葉（やり直す、別のを
引き受ける、1 つについて尋ねる）は直ちにその Unit に作用し、何が残っているかを
尋ねる言葉には開始できる Unit が返ります。lead のプロジェクトでは、learnings の
質問の最初の選択肢は
**Yes, for this project, and offered to whoever takes a Unit** と表示されます。
Unit を引き受けるには、コンピュータに AI-DLC 2.12 以降が必要です。古い場合、
AI-DLC は今更新して続けるかを一度尋ねます。

- **lead 自身の workspace のクローン**: lead の作業もここにあり、その Unit が
  引き受け対象として提示されます。**Carry on <work> here, as the lead** は、plan を
  作ったチェックアウト（またはそのフォルダのコピーや worktree）でのみ、引き受け
  られるものがないときにチャットごとに一度提示されます。チームメイトのクローンは、
  git の名前が何であってもこれを提示せず、現状を伝えます。lead の record のコピーが
  lead がチームを選ぶ前のもの（その回答が pull したブランチにまだない）である
  クローンは、lead が別のリポジトリを指定していない場合に lead の共有が plan を
  置く場所を一度だけ静かに確認し、そこにあればその Unit を提示します。なければ、
  1 人が構築する作業と同様に、続きを行うかを尋ねます。AI-DLC の作業がまったく
  記録されていないクローン（lead の record がブランチに届く前に作られた）も、同じ
  ように自身のリポジトリを一度だけ静かに確認し、そこの開いている plan の Unit を
  提示します。そこで lead の作業を選んでも、lead 自身への質問（sign-off、構築者が
  提案した変更）はそのクローンでは出されません。そこで述べられた lead 自身の
  言葉（sign-off、Unit の解放、sign-off の設定など）は、そこから作業を主導すると
  本人が一度述べた後にのみ書き込まれます。そこで Unit を構築することは「引き受け」
  です。別のマシンの新しいクローンにいる lead は、自分の言葉でそう伝え、AI-DLC は
  そこにそれを記録します（`unit lead-here`）。以後、そのチェックアウトは、そこで
  主導しないと述べるまで（`unit lead-here --off`）lead への質問を受け取ります。
- **lead のものから作ったチーム独自の workspace**（`origin` はチームの
  リポジトリ）: git がコピーした lead の作業は lead のもののまま読み取り専用で、
  続きを行う対象として提示されることはありません。その Unit は提示され、1 つを
  引き受けると、`Home Location` が記録するアドレスで、あなた自身のログインと
  hook を使って本拠に到達します。remote は追加されません。
- **個人のコピー**は、`origin` の指す先に応じて、2 つのどちらかとして動作します。

引き受け（take）は、あなたが作業している space で Unit を構築します。チームの
space（`/aidlc space-create <team>` で一度作成し、`/aidlc space <team>` で
切り替え）か default の space です。引き受け時に名前で指定した space は、その時に
作成されます。誰も引き受けていないすべての Unit が、それぞれ一度ずつ提示されます。
別の Unit を待つ Unit は、その Unit が lead のプロジェクトで完了するまで待機中と
して列挙されます。すでに構築中の Unit は、誰がどこで引き受けたか（default の
space の構築は引き受けた人のみ）、または lead のプロジェクトで構築中として
列挙されます。AI-DLC は、lead のプロジェクトの claim を現在の状態で読み取ります
（チャットごとに一度と、何も準備ができていない間は確認のたび）。そのため、誰も
fetch する必要はありません。

1 つ選ぶと `aidlc unit take <unit> --plan <work id> --from <address>` が実行
されます。アドレスは plan が共有されているコードリポジトリのものです。そこでの
claim が引き受けです。最初の引き受けが勝ち、後の人には誰が持っているかが
伝えられます（"refunds is already taken: bea builds it in the pay space."）。
次に Unit の構築が始まります。あなたのいる space に、Unit の名前を付けた新しい
作業ができ、lead が承認した内容のコピーから、Unit の計画された Construction の
stage を実行します。コピーは、lead の Ideation と Inception の stage が書いたもの
（モックアップと Unit plan を含む）で、lead のプロジェクトが保持するパスにあり、
フィンガープリントとともに `approved-inputs.md` に列挙されます。lead の
Reverse Engineering と Practices Discovery のメモは lead のものとして残ります。
lead が stage の承認後に変更したファイルは、変更後の内容で渡され、引き受けは
そう伝えます（"from what the lead approved, with
the requirements as the lead changed them since"）。その stage は
`approved-inputs.md` に承認時刻を持たず、その共有の時点で、すでに構築している人は
lead がその stage をやり直すまで手元のバージョンを保ち、やり直すとそれが送られる、
と lead に伝えられます。構築は、引き受けが書いた record を保ちます。構築は lead の
リポジトリを、ここにクローン済みかどうかにかかわらず記録します。lead の Inception は
そこで完了と表示され、再実行されず、その承認は lead のもののままです。チームは、
lead の作業と同じ方法で Unit を承認します。各 stage の後か、最後に一度かです。

- 以前に引き受けた Unit を、あなたの workspace のどのクローン、どのコンピュータ
  から引き受けても（git の `user.name`、または引き受けを作ったコミットのメールで
  判別）、その構築を続けます（**Carry on <unit>**）。最後に作業したのがこの
  コンピュータか別のコンピュータかも示されます。他人の構築は、誰がどこで構築中か
  とともに列挙され、提示されることはありません。自分の言葉で依頼すれば続きを行い、
  引き受けは誰の構築かを一度だけ伝えます。push 済みの構築はマージ待ちとして
  列挙され、すべてのリポジトリに入るとマージ済みになります（lead のプロジェクトは
  次の確認でマージを記録します）。lead が却下するか、lead の Build and Test から
  差し戻した構築は、その言葉とともに、引き受けた人に再び提示されます。
- クローン自身の remote が lead のプロジェクトの代わりになるのは、同じ claim を
  列挙している間か、lead のプロジェクトが応答しない間だけです。そこを通じて書いた
  claim が lead のプロジェクトに表示されない場合（lead のリポジトリのコピーで、
  lead のプロジェクトではない）は、その remote 上にあると伝えます。lead の
  プロジェクトから fetch してチーム独自のリポジトリに push するクローンは、lead の
  プロジェクトが応答しない間、クローンが最後に fetch した lead の plan を使って
  そこで引き受けます。lead のプロジェクトが応答しなかったことと、引き受けの場所が
  1 行で伝えられます。lead のプロジェクトもその remote（または push アドレス）も
  応答しない場合は、1 行でそう伝え、何も引き受けず送りません。lead のプロジェクトが
  あなたの Unit のマージを記録すると、その知らせを最初に取り込む確認が
  "Your <unit> is merged." と一度伝えます。status は自分の構築の中でマージ済みと
  して列挙します。plan が閉じられた後、Unit の構築内で引数なしの `/aidlc` を
  実行すると、引き受けるものがもうないときにそう伝え、"Your <unit> is merged." を
  チャットごとに一度添えます。
- 読めても push できず、他に push 先がない lead のプロジェクト: 引き受けは進み、
  構築は始まり、git の理由を示して、引き受けがそこに書かれていないため、push が
  通るまで他の人も引き受けられると 1 行で一度だけ伝えます。push が通れば、
  AI-DLC は何も言わずにそこに記録します。そこで他人の claim に先を越された引き受けは
  一度だけ伝えられ、あなたの構築は残るので、誰が続けるかを相談してください。
  早期開始はそれを待ちます。git の理由と進め方（lead に push 権限を依頼してから、
  Unit を再び引き受ける）を伝えます。
- Unit が引き受けられる前に、記録されたアドレスの lead のプロジェクトに到達
  できず、クローン自身の remote が lead の plan を持つ場合（同じリポジトリを別の
  表記で参照している。lead の https に対する ssh など）: 最初の引き受けは
  クローンの remote に記録され、一度だけそう伝えます。
- lead の作業が記録するリポジトリで、workspace にチェックアウトがないものは、
  どこにクローンするか、`aidlc/repos.local.json` にどうパスを指定するかとともに
  一度だけ伝えられます。`repos.json` にアドレスがある場合は、代わりに構築の最初の
  ステップが一度尋ねます: "billing is not at ../billing yet, where repos.json puts
  it. Do you want me to clone it there?"。はいと答えると、あなた自身の git でそこに
  クローンされ、そのファイルは Unit の gate では誰の変更にもなりません。自分の
  `repos.local.json` を読めない間は、引き受けは何が問題かを伝え、クローンを提案
  しません。そのファイルが指す場所にあなたのコピーがあるかもしれないためです。

各構築は、space の `intents.json` ではなく、自身の record フォルダ
（`aidlc-intent.json`）にエントリを保持します。そのため、1 つの space で 2 人が
2 つの Unit を引き受けても、ファイルを共有せず、pull がコンフリクトすることは
ありません。

### lead のアドレスで Unit を引き受ける<a id="take-a-unit-by-the-leads-address"></a>

チームは、lead のものを何も含まない独自の workspace リポジトリを持てます。
チームメンバーが、lead のプロジェクトの場所を自分の言葉で一度伝えると
（"the lead's plan is in the shop workspace at
git@example.com:shop/shop-ws.git, take our Unit"）、AI-DLC は、lead の workspace の
クローンが提示するのと同じように、チームがそこで引き受けられる Unit を提示します。
AI-DLC は、あなた自身のログインで lead のブランチを独自の git ref に読み込みます。
lead のフォルダも remote も追加されません。

- 1 つ引き受けると、その claim が lead のプロジェクトに書かれ、あなたのアクティブな
  space（切り替えていなければ default の space）で構築が始まります。
- アドレスを再び伝える必要はありません。以後の各ステップは構築から lead の
  プロジェクトを読み、Unit が push または完了すると、`/aidlc` や
  "what's ours to build?" でチームの次の Unit がそこから提示されます。workspace の
  チームメイトのクローンも、同じように構築を続けます。
- Unit が必要とするのに workspace の一覧にないリポジトリは、アドレス付きで lead の
  リポジトリ一覧から提示されます: "billing is not here yet; the lead's
  list has it at <address>. Do you want me to clone it here?"。はいと答えると
  クローンされ、workspace 自身の一覧に追加されます。
- lead の rule にも従う場合、lead の慣行とプロジェクト rule は、lead の
  プロジェクトに置かれたまま、チーム自身のものより前に読み込まれます。space の
  `memory/` には何もコピーされず、lead が push した変更は、AI-DLC が次に lead の
  プロジェクトを確認した時点（新しいチャット、または構築の次の stage）で適用され
  ます。Kiro CLI (V2) では specialist は preload したものと brief からしか rule を
  得られないため、AI-DLC は読み込んだとおりの内容を、構築の record 内の
  git 無視ファイルに書き、specialist の brief にそれを指定させます。それができない
  場合は一度だけ伝えます。rule を読めない場合（最初の確認で lead のプロジェクトに
  到達できない）、ステップはチーム自身の rule の下で進み、一度だけそう伝えます。
- lead 自身の workspace のクローンでは、アドレスを伝えても何も変わりません。Unit は
  ここにあるものから読み取られます。

### Unit を push し、自分たちの方法でマージする<a id="push-your-unit-and-merge-it-your-way"></a>

Unit の最後の stage が承認されると、AI-DLC は push を提案します: "Refunds is
built and you approved it. It changed checkout-api and billing. Commit its
changes on branch refunds in each and push them, with the commit message below?"。
その後にメッセージが続きます。agent は、まずリポジトリ自身のコミットが従う形式
（最近のコミット、commitlint の設定、contributing ガイド）で下書きし、それが
合う場合は `<unit>: <work>` のままにします。希望のメッセージを伝えれば、チケット
キーや `Signed-off-by:` 行も含めて、全体があなたの言葉に置き換わります。
**Push** はそのメッセージで `aidlc unit push` を実行します。各リポジトリで、
あなた自身の手と同じように、Unit の名前を付けたブランチに移ります。作業ツリーが
許せば fetch した共有の統合ブランチから、そうでなければ現在の位置から始めます
（一緒に付いてくる未 push のコミットがあれば、行がそれを示します）。次に、Unit の
Code Generation が書いたと記録したファイル（`source-manifest.json`）だけを、
あなた自身の git でコミットするので、hook、署名、アイデンティティは通常どおり
動きます。あなた自身が変更していたファイルでは、Unit の変更だけがコミット
されます。Unit のファイルを自分でコミットしてまだ push していない場合、push は
そのファイルのあなたのバージョンを Unit のブランチに置き、あなたのコミットは
そのまま残ります。他の未コミットの作業は未コミットのまま付いてきて、コミット
されることはありません。最初の push の前にすべてのリポジトリがコミットされるので、
hook が 1 つを止めれば何も push されません。各リポジトリの push は、git が push
する remote に向かいます。複数の remote があって指定がない場合は、提案がそれぞれを
示します。行は、現在の位置と戻り方を伝えます（"You're on
that branch now in checkout-api and billing, and you can switch back to main any time."）。
push 後にホストがブランチについて表示する内容（GitHub の pull request 作成リンクや、
GitLab の merge request の作成 / 表示リンクなど、リンクを含むもの）は、ホストが
表示したとおりに行に添えられます。ブランチが現在の位置から始まり、main が Unit
自身のファイルの 1 つを変更していた場合、次のステップは main の取り込みを一度だけ
提案します。あなた自身の git でマージしてから再 push します
（`unit push --merge-main`）。衝突はあなたが解決するために残されます。remote の
ブランチがまだ以前に push した構築を持つ場合（却下後に新しい main からやり直した）、
push は、pull request を保ったまま置き換えるか（`unit push --replace`。この
コンピュータが最後にそこへ push した内容の上にのみ行い、他人が追加したコミットの
上には行いません）、新しいブランチを push するかを尋ねます。リポジトリがあなたの
push を受け付けないために引き受けを書けず、そのクローンの他の remote が自分の
fork 1 つだけの場合は、引き受けの次のステップで、自分で開く pull request のために、
空コミットを 1 つ持つ Unit のブランチを fork に早めに push することを一度だけ提案
します（`unit push --to-fork`）。そのブランチの後の置き換えは、このコンピュータ
だけが把握します。戻ったブランチからの後の push は、そこで Code Generation が
変更した Unit のファイルを、そのまま Unit のブランチに持っていきます。自分の変更が
邪魔になる場合は、git の言葉で停止し、何も動かず、それらがコミットされるか退避
されると push が再び提案されます。ホストが拒否した push は、ホスト自身の言葉で
一度だけ伝えられ、再試行はしません。commit-msg hook やコミットメッセージに関する
ホストのルールが拒否した場合は、行は使用するメッセージを受け取ることも一度だけ
提案し、次の push の質問は前回の push が通らなかったと伝えます。再試行は、
あなたのメッセージでコミットするか、AI-DLC がそこで作って push できなかった
コミットにそのメッセージを適用します（あなた自身の git で amend）。あなたの
コミットや、remote がすでに持つコミットは決して変更せず、メッセージがコミットに
載っていない場所は行が伝えます。
**Not now** は何も push しません。構築の終了時に、Unit がまだ push されていないと
一度だけ伝えます。lead の plan が列挙していないのに Unit が変更したリポジトリは、
構築のリポジトリに追加されて push に含まれ、一度だけ伝えられます。コードは
送られたのに lead のプロジェクトが結果を受け付けなかった場合、次のステップは
再送を提案します。そこで Not now を選ぶと、送るまで Unit の record には結果が
ないと伝え、以後提案されることはありません。lead のホストのルールが拒否した場合、
push はホストの言葉で一度だけ、owner に何を依頼すべきかとともに伝えます。lead の
プロジェクトがここからの push を再び受け付けるまで、各チャットは構築の終了時に、
結果がまだそこにないことを一度だけ伝えられます。再送はいつでも依頼できます。

Unit のコードが workspace 自身のリポジトリ（`aidlc/` を持つリポジトリ）にある
場合、ブランチは、引き受けが plan を読み取ったマージ先ブランチ（fork の場合も
lead のもの）を fetch して始まります。そのため、main が遅れているクローンや、
以前にマージした Unit のブランチにいるクローンも、新しい状態から始まります。
ブランチにまだない自分のコミットがある場合は、現在の位置から始まり、行がそれらを
示します。コードが push されると、AI-DLC の構築の記録も、あなた自身の git で
作る 2 番目のコミットとして同じブランチで送られます（引き受けが lead の
プロジェクトに書かれていて、最初の push で lead のプロジェクトが結果を受け付けない
場合、記録は待機し、受け付けられた送信と一緒に送られます）。内容は、
`aidlc/spaces/<space>/intents/` 配下の構築自身のフォルダと、lead の space 以外の
space では、git にとって新しい間のその space 自身のファイルです。lead の space、
lead の record、他の構築のものは決して含みません。メッセージは
"refunds: AI-DLC's record"、または自分のメッセージの 1 行目をそのままにして、
本文の最初の段落を "AI-DLC's record of refunds." にしたものです。そのため、
コードのコミットが満たすチケットキー、件名の長さのルール、sign-off は、記録の
コミットも満たします。行はその後、"AI-DLC's
notes on the work went with it, in a commit of their own." と伝えます。AI-DLC は
開いている pull request に記録を再び push することはありません。Unit の後の push
（やり直し）が、その時点の内容を運びます。hook やホストが記録を拒否した場合、
コードは push されたまま、ブランチはコードの push が残した位置のままで、行がその
言葉で一度だけ伝え、記録のチェックインはあなたが行います。lead のマージ確認は
Unit のコードだけを読みます。AI-DLC の `.gitattributes` が default ブランチに
入った後に作ったブランチの pull request や merge request は、その記録を折りたたみ、
コードを開いて表示します（GitHub と、GitLab 16.11 以降）。そのファイルの AI-DLC の
部分より下にあるあなたの行が優先されます。

各リポジトリで、いつもの方法（ホストにあれば pull request）でマージしてもらいます。
マージコミット、squash、rebase のいずれでも構いません。push は、Unit の claim に
結果も送り返します。各リポジトリのブランチ、push したすべての head、変更した
各ファイルの blob、lead のプロジェクトの後の stage が読む Unit の出力（Code
Generation の要約とテスト手順）です。後で push したレビューの修正も、同じように
送り返されます。

lead のプロジェクトでは、チームが構築している間、AI-DLC は lead のプロジェクトの
remote から作業の claim を、チャットごとに一度、チームが構築中か Unit が引き受けを
待っている間はあなたのメッセージの後、そして claim を表示するか操作する各ステップで
fetch します。push されたすべての Unit のリポジトリを、lead 自身のログイン
（パスワードのプロンプトは出さない）で各統合ブランチと照合してから、ボードを
表示します（remote に到達できない場合は、ボードが古い可能性があると 1 行で
伝えます）。

```text
Units of checkout-revamp:
- refunds, payments space: built by bea, checkout-api merged, billing not merged yet (1 of 2 merged)
- checkout-ui, web space: building since 14 Nov, taken by sam
- reporting: waiting for refunds
```

各引き受けの行は、構築がある space を示し（default の space での引き受けは space
名なし）、push 済みや完了の行は誰が構築したかを示します。まだ push されていない
引き受けは、その record 自身のコミットから取得した引き受け日を示すので、動きの
ない引き受けは一目で分かります。

lead のプロジェクト自身が構築する Unit は、Unit Progress の位置を示します。
gate を通れば完了、現在の stage、gate が開いている間はあなたの承認待ち、または
未着手です。ボードを単独で表示しても（`/aidlc team-board`）何も記録しません。
リポジトリがマージされたと確認した Unit は "not recorded yet" と表示され、lead の
プロジェクトの次のステップがそれを記録し、待っている Unit を開放します。構築する
自身の Unit がない場合、そのステップは何も開始しません。lead のプロジェクトが
何も構築していない間、`/aidlc --status` はそう伝えます。Status は
"Waiting on the Units below" と表示され、agent も次の stage も示しません。
Current Stage は、plan が共有されるまで "none here: the plan is not shared yet, so
nobody can
take the Units left (below)"、それ以降は "none here: the Units
left are taken or open to take (below)" と表示されます。

Unit は、変更したすべてのリポジトリがマージされると、マージ方法にかかわらず完了
です（ボードが確認できない方法でリポジトリがマージした場合は、lead のチャットで
伝えると、AI-DLC があなたの言葉を添えて
`aidlc unit merged <unit> --repo <repo>` を実行します）。lead のプロジェクトは
`UNIT_MERGED` を記録し、Unit の出力を Build and Test が読む自身の record に書き、
claim を完了にするので、それを待つ Unit が lead のプロジェクトと全チームに開放
されます。lead のプロジェクトが確認したマージは、チームのために書く唯一のもので、
ボードは引き受けた人を挙げて一度だけ伝えます: "I've told
bea refunds is merged."。lead のプロジェクトの別のクローンやマシンも、claim 上で
完了の Unit を完了と読みます。lead のプロジェクトにチェックアウトがない
リポジトリは、そこでは "not read here: billing is not cloned in this workspace" と
表示され、ボードがクローンを提案します。クローンすれば、マージが数えられます。
リポジトリを読めて fork にしか push できないチームは、fork からの pull request
として Unit を送ります。lead はどの pull request が Unit の構築かを伝え
（"pull request 7 in reports is the partner's build of reporting"）、AI-DLC は
`aidlc unit merged <unit> --repo <repo> --pull-request <n>` を実行し、git がその
pull request のマージを示すと、Unit はマージ済みと数えられます。リポジトリを
差し戻すには、lead が lead のプロジェクトでそう伝えると、AI-DLC が lead の言葉を
添えて `aidlc unit turned-down <unit> --repo <repo>` を実行します。チームは次の
ステップで一度その言葉を受け取り、それまで完了していた構築は再び開きます。
AI-DLC は、チームが変更して再 push できるように Unit を Code Generation に戻すかを
一度尋ね（推奨）、はいと答えれば戻る手順を実行します。やり直しの Code Generation が
承認されると、構築の終了時に push が再び提案されます。すでにマージされたものは
マージされたままです。別の構築を扱うチャットにいるチームには、そこでも一度だけ、
その構築に戻る方法とともに伝えられます。lead の Build and Test が他人の構築した
Unit に不備を見つけた場合は、lead が選びます。失敗そのものの言葉を添えて構築者に
差し戻すと（`aidlc unit send-back <unit>`）、ボードは構築者に戻ったことを示し、
次のマージを再び記録します。またはここで直すと、AI-DLC がそれを引き取り
（`aidlc
unit assign --here <unit>`）、その plan、レビュー、承認とともに lead の
プロジェクトで Code Generation を再び開き、それより前の stage はマージされた
状態のまま保ちます。

### チームの記録をチェックインする

AI-DLC が作業について記録するもの（plan、各チームの構築、承認、audit の記録）は
`aidlc/` にあり、workspace の人々は他の変更と同じ方法で受け取ります。各自が
コミットして push します。`aidlc/`（リポジトリ一覧の `aidlc/repos.json` も
含まれます）と、チームが持つ場合は workspace ルートの `aidlc.settings.json` を
コミットしてください。他のプロジェクトと同じように、`aidlc config` が書いた
harness のフォルダ（`.claude/`、`.codex/`、`.kiro/` やその他の harness のフォルダ）も
コミットすると、同じ harness を使うチームメイトが同じセットアップを得られます。
リポジトリにまだない harness を使うチームメイトは、自分のクローンで
`aidlc config` を実行して用意します。

いつコミットするかは、チーム自身の workspace の共有の仕方なので、どのステップも
指示しません。現状を尋ねると（`/aidlc --status`）、Unit の構築は record の場所を
伝えます。自分でコミットして push した後は `Checked in:     yes, aidlc/ is
in main on origin` と表示されます。これはローカルの git だけから読み取ります。
確認のたびにこのクローン自身の audit ファイルに追加される行は対象外です
（そこにあるあなたの判断は数えます）。一度も push されていないブランチは何も
伝えず、git がここで `aidlc/` を無視していて何もコミットされていない場合は
`Checked in:     no, git ignores
aidlc/ here` と表示されます。参照するのは、このクローンが最後に fetch した、
作業のマージ先ブランチです。pull request 用に独自のブランチへ push した記録は、
あなた自身の fetch や pull でマージがこのクローンに届くまで
`Checked in:     pushed on <branch>, not in main yet` と表示されます。
push 自体の行は次のステップに添えられるので、次の質問の前に表示されます。
現状を尋ねると（`/aidlc --status`）、クローンは、変更をもたらした最後の
`git pull` が他の人から何を持ってきたかを、各変更の作成者（git の名前）ごとに、
各 Unit の構築の状況を Unit の提示で使う言葉（構築中、push 済み、マージ待ち、
マージ済み、却下または差し戻し）で伝えます。例: "From others, at your last pull
that brought
changes: Abe Payments: u1-redeem (merged); bea: checkout-ui (building)"。この
workspace にリポジトリのコピーがないか、今到達できない構築は "(pushed)" だけを
表示します。他の作業は名前だけが示されます。別のコンピュータからの自分の変更は
表示されません。Unit の構築からは、`Yours:` の行が、同じ plan の自分の他の完了
した構築を同じ言葉で挙げます。例: "Yours: u5-checkout-field
(merged)"。

### GitHub Flow を使うチーム<a id="teams-on-github-flow"></a>

GitHub Flow（変更ごとの短命なブランチ、pull request、レビューと必須チェック、
保護された main）は、そのままチーム作業に使えます。AI-DLC は各 Unit のブランチを
push し、pull request、そのレビュー、マージはあなたとホストに任せます。AI-DLC は
pull request を開くことはなく、下記のとおり git だけで読み取ります。GitLab の
merge request と protected branch も同じように読み取れます。

**コードリポジトリ。** AI-DLC が push したブランチから pull request を開き、
リポジトリが許す任意の方法でマージします。マージコミット、squash、rebase の
いずれでも、誰が行っても構わず、後でブランチを削除できます。レビューの修正は、
AI-DLC を通す（再 push を依頼する）こともできますし、手動でも行えます。自分の
git で push するコミット、ホストの **Commit suggestion**、**Update branch** です。
チームの次の確認と lead の次の確認は、その時点のブランチを読むので、マージは
認識されます。修正、マージ、ブランチ削除がすべて 2 回の確認の間に起きた場合は、
lead とチームの各確認が、ホストが保持する pull request の最後の head を、自身の
git で読み取ります。GitHub の `refs/pull/<n>/head`、GitLab の
`refs/merge-requests/<n>/head`（マージ後 14 日間）で、番号は squash やマージの
コミットが示すもの（"(#12)"、"!12"）です。その head がマージを証明しない場合
（rebase マージ、force で書き換えたブランチ、他のホスト、古い GitLab のマージ）は、
ボードがマージかもしれないコミットを一度だけ示し、lead の言葉で記録されます。

```text
app has a8c3f21 "refunds" changing every file of refunds; if that is refunds merged, say so.
```

ホストがブランチ名を拒否した場合は、希望の名前を伝えてください。AI-DLC は
そこに push し（`aidlc unit push --branch <name>`）、後の push でもその名前を
保ち、そのブランチには git 自身の push remote を使います。fork に push する
チームは、Unit のブランチを fork ではなくリポジトリ自身の main から始めます。

**AI-DLC がコードリポジトリに保持するもの。** AI-DLC は各 Unit の記録（誰が
引き受けたか、何が push されたか、チームが提案する変更）を、共有 plan がその
Unit に指定するリポジトリ（コードの送り先）の
`refs/aidlc/claims/<intent-id8>/<unit>` に、ブランチと並ぶ独自の ref として
保持します。書き込むのは Unit の構築者だけで、自身の workspace のリポジトリから、
そのリポジトリのアドレスを使い、git の compare-and-swap push で書きます。AI-DLC の
ものはコードのクローンに入らず、最初の引き受けが勝ちます。各記録コミットは
`unit.json`、`result/` 配下の Unit の出力、`proposals/` 配下の提案テキストだけを
持ち、記録自体の履歴以外の履歴はありません。GitHub はこれをブランチとして扱い
ません。ブランチ一覧に出ず、そこから pull request は開けず、`on: push` で動く
workflow は実行されず、ブランチやタグの ruleset も及ばないので、GitHub 側で
変更することはありません。通常の clone や fetch では取得されません。記録を見るには
`git ls-remote <that repository> "refs/aidlc/claims/*"` を実行するか、AI-DLC に
status やチームボードを尋ねてください。チームがこの方式で Unit を引き受けるように
なる前に workspace 自身のリポジトリで始まった作業は、完了まで
`claim/<intent-id8>/<unit>` ブランチを保ちます（上記の workspace 自身の
リポジトリを使うチーム）。それまでは、ruleset、古いブランチの自動削除、
`on: push` の workflow を、その `claim/**` の対象外にしてください。

リポジトリが AI-DLC の ref の push を受け付けない場合（ホストのルール）は、
そこで入力した引き受け、push、変更の提案は、Unit の記録を代わりにブランチ
`aidlc/claims/<intent-id8>/<unit>` に置き、ホストの言葉を添えて一度だけ伝えます。
これはマージ用ではなく、そこで全ブランチを対象に動くジョブは、`aidlc/**` の
パターンで除外できます。plan もブランチに置けます。lead 自身の言葉で
（`unit share --plan --visible`、`aidlc/plans/<work id>-<label>`）、またはホストが
ref を拒否したときの lead の承諾によってです。すべての確認は両方の形式を読み
ます。これらの名前のどれかを塞ぐブランチがあると、git の言葉で伝えます。lead は
依頼すれば plan をブランチから外せます。plan が閉じられた後には一度だけ尋ねます。

**plan と記録。** ホストが main への直接 push を受け付けない場合、lead の共有は
ホストの言葉を添えて一度だけそう伝えます: "origin takes no direct push
to main (<host words>), so the plan is not shared yet."。plan がすでにチームに
共有されていて、ここで構築した Unit のコードがない場合は、代わりに行がそう
伝えます: "The plan is shared in `<repo>`, and this workspace's origin takes no
direct push to main (`<host words>`), so AI-DLC's notes on the work are not in
main yet."。次のステップは、そのメモを専用ブランチに置くことを一度だけ提案
します。そのブランチが pull request を待つ間も、通常どおりボードが表示されます。
plan が main を経由せずにチームに届き（共有の質問が
"I'd put it in `<repo>`" と言う）、ここで構築した Unit のコードがなく、plan が
まだ共有されていない場合、次のステップは代わりに plan を共有するかを尋ね、
AI-DLC の作業メモを専用ブランチに置く提案は共有後に出ます。それ以外の場合、
次のステップは **Share by pull request** と同じように、plan を専用ブランチに置いて
push することを一度だけ提案します。plan が main に入るまで、各確認と status は
ボードの代わりに、待機している場所を伝えます。plan やメモが main に入ると、
AI-DLC は main に戻ることを一度だけ提案します（`aidlc unit share --back`）。
あなたの main を origin の main にそろえ、あなた自身の変更を保つか、git の理由を
伝えてそのままの位置に留まります。別のブランチで作業する lead には、plan をそこに
コミットするかを一度だけ尋ねます。そうすればブランチに push して、いつもの方法で
マージできます。何も push されません。plan 専用のブランチで入力した共有は、その
ブランチを push するので、pull request に新しい plan が反映されます。pull request が
開いているブランチに push されたチームの記録について、status は
`Checked in:     pushed on <branch>, not in main yet` と表示します。その pull request
がマージされる前に main に戻った場合や、別のコンピュータの新しいクローンで
fetch したブランチから見た場合、引き受けの質問は **Carry on
<unit>** を提示し（"Your build of it, on branch <branch>; I switch you there."）、
はいと答えると AI-DLC はそこに切り替えて続けます: "You're on <branch> now, where
your build of <unit> is." と "Switch back to <branch you were on> any time."。
構築を持つブランチへまだ切り替えられないクローンで再び引き受けると、AI-DLC は
先に origin を fetch します。origin の main にマージ済みなら、あなたの main を
最新にして続けます（"Your main is up to date with origin/main
now, with your build of <unit> in it."）。origin にまだない場合、自分の Unit は
"You took <unit> on another computer, and its build is not
on origin yet: push it from that computer, then ask me to carry it on here." と
伝えます。AI-DLC の記録を main に置かないチームは、Practices Discovery でそう
伝えます（例: "We keep AI-DLC's records on a branch called records"）。AI-DLC は
Way of Working の下に `Integration branch` の行を記録し、共有とチェックインは
そのブランチに向かい、引き受けはそこから読み、すべてのクローンはその上で作業
します。作業のコードが独自のリポジトリにある場合、チェックアウトが別のブランチに
あるときは常に、Practices Discovery の gate が、Approve が AI-DLC の記録と plan に
どのブランチを指定するかを伝えるので、そこで変更を依頼できます。

### 早期開始と、共有入力の変更

Unit は、待っている Unit が完了すると開放されます。待っている Unit を誰かが構築中
でまだ push していない間、引き受けはその Unit が push されれば早期開始できると
伝え、ほかに開始できるものがないときの提示も同様です。lead のプロジェクトが構築
する Unit は、チームが push することがないため、それを待つものに早期開始は提案
されません。提示は、それが main（lead の plan がその Unit に指定するブランチ）に
入ったら、plan に指定がない場合はマージされたら、再び尋ねるよう伝えます。
待っている Unit がブランチを push すると、提示には **Start reporting early** も
含まれます。構築は、それが変更した各リポジトリの、push されたブランチ上で
始まります（AI-DLC 自身のファイルを除き、未コミットの作業がないリポジトリでは
チェックアウトします。そうでなければブランチを作り、準備ができたら切り替える
よう行が伝えます）。行は、マージ前に変わる可能性があると伝えます。git が追跡して
いないあなたのファイルと同じ場所にそのブランチがファイルを持つ場合、そのファイルは
決して置き換えません。
現在の位置に留まり、行がファイル名を示します。移動か名前変更をして伝えると、
AI-DLC は構築のファイルを持って切り替えます（そこで自分のコミットがすでに構築の
ファイルを変更している場合は、それらと一緒に留まります）。その Unit がマージ
されると、AI-DLC は構築をマージ先ブランチに移すかを一度尋ねます（移るのは構築
自身のコミットだけで、あなた自身の git を使います。push 済みの構築では、次の
push が、以前のブランチを置き換えるか新しいブランチを push するかを尋ねます）。
行は、移動後の位置と、自分のブランチへの戻り方を伝えます。コンフリクトは git の
言葉と戻り方を示して停止し、あなた自身の変更で git が移せなかった移動は、それが
片付くと再び提案されます。その Unit が却下された場合は一度だけ知らされ、他は
何も変わりません。

Unit の承認の基になったもの（contract summary、要件）に変更が必要なチームは、
自分のコピーを編集するか、新しいテキストを書きます。コピーが変わると、構築は
lead のプロジェクトに送って owner の承認を求めるかを一度尋ねます。AI-DLC は
`aidlc unit propose --input <file>` を実行し、チームは lead の判断を待つ間も
続行します。lead のプロジェクトでは、共有 plan の owner に、チームのバージョンを
読むためのパスを添えて一度尋ねます: **Approve it**、**Not now**、**Turn it down**。
自分の言葉で答えます。**Not now** の後は質問は繰り返されず、ボードが以後の各
チャットで一度同じ選択肢を提示します。回答するまで、lead のボード（status も）の
Unit の行は "the change bea proposed to the requirements
waits for your answer" で終わります。
承認された変更は lead の record に書かれ、そこでそれを使った stage は最新の
ままなので、lead のプロジェクトで再び尋ねることはありません。それを読む stage を
持つ Unit のすべてのチームは、claim で新しいバージョンを受け取り（Unit の構築は、
チャットごとに一度と、引き受け時や push 時に lead のプロジェクトから claim を
fetch します）、どの Guard Policy でも一度だけ知らされます。すでに push した
チームには事実として伝えられ、他のチームにはそれを使った stage のやり直しが
提案されます: "Something Functional Design used changed after it finished. I'm
carrying on
with it as it is. Do you want me to redo Functional Design with the change?"。
自分のコピーを編集してその編集を lead に送っていないチームは、コピーをそのまま
保ちます。新しいバージョンは隣に置かれ（`<file>.from-lead.md`）、一度だけ伝え
られます。結果が lead のプロジェクトに届くと、lead は、チームのコピーに、変更前の
バージョンに対する独自の編集があることを一度だけ知らされます。
Unit がすでに完了してマージされたチームは、入力が変わったことと Unit が完了して
いることを一度だけ知らされ、後続の作業を始める提案を受けます。完了した Unit が
再び開かれることはありません。却下された変更は、owner の言葉を添えて、提案した
チームに一度だけ届きます。

lead の作業が完了（最後の stage が承認された）またはアーカイブされると、plan は
closed になります。確認はそれを素通りし、何を引き受けられるかを尋ねたチームメイト
には "Nothing to take: the plan of <work> in <repository> is closed." と伝えます。
Unit がマージされたチームメイトは、引き受けるものが残っていなければ、構築の
終了時に同じことを知らされます。引き受けられる Unit を尋ねると、workspace 内の
他の plan が提示するものが表示されます。plan が閉じている間に、lead がこの
リポジトリのコードで構築したすべての Unit がマージ済みで、lead が作業のマージ先
ブランチにいて、そのブランチが remote から最後に fetch した状態でそれらの Unit の
ファイルを持つ場合、作業の終了時の表示は、`/aidlc` を入力するたびにそれらの
Unit とブランチを挙げます。構築中の Unit を持つチームは、誰がいつ閉じたかを
一度だけ知らされ、構築は残ります。続けるか、返却してください。アーカイブの解除や、
lead のプロジェクトでの後戻りは、plan を再び開きます。

---

## 単独作業の 2 人目と、lead の最終承認<a id="a-second-person-on-solo-work-and-the-leads-sign-off"></a>

1 台のマシンで Unit を 1 つずつ構築する単独作業にも、コードがどちらの構成に
あっても、チームメイトが加われます。チームメイトが引き受けた Unit は、
[リポジトリをまたぐ場合](#teams-across-repos)と同じように、独立した作業として
構築されます。
チームメイトが自分のクローンでそれを開くと（引数なしの `/aidlc` や自分の言葉で、
チャットごとに一度。言葉で作業を選んだ後も）、AI-DLC は、別のマシンで構築中で
あること（進行中ならその Unit と stage）を伝え、3 つを提示します。作業全体を
ここで **Carry on** する（相手が手を止めた場合。現在の引き継ぎ）、開いている
Unit を自分のものとして **Take** する（別のマシンが作業中のものは不可）、または
**Follow along**（現状を読み取り専用で確認）です。同じ人が自分の作業を 2 台目の
マシンで開いた場合（別のマシンの audit をコミットした人と、git の `user.email`、
なければ `user.name` が同じ）は尋ねられず、作業はこれまでどおりそこで続きます。
引き受けると、claim が workspace の `origin` に書かれ、同じ space の専用フォルダで
構築が始まります。チームメイトのクローンが作業自体の状態を書くことはありません。
lead のセッションは次のステップで自動的にチーム方式に切り替わります。workspace
の `origin` が lead のプロジェクトになり、承認の方式はそのまま（Unit ごとの
チェックポイントで一度か、各 stage の後）で、チームメイトの構築も同じように
承認します。すでに構築して承認した Unit はそこで完了のままです。承認がまだ
開いていた Unit は、Unit 全体として lead に一度だけ提示されます。誰がどの Unit を
引き受けたかは 1 行で伝えられます。何も再び尋ねられません。lead のプロジェクトは、
Unit の構築が始まると、チームメイトの引き受けを確認します。チャットの開始時に
一度と、Unit の境界ごとに一度です（何ステップかかっても）。そのため lead は
そのために fetch する必要がなく、チームメイトが引き受けた Unit を始めることも
ありません。すべての Unit がそこで構築されると、確認しなくなります。各確認は
長くても数秒で、remote に到達できない場合は何も表示しません。ボードは、各
チームメイトを自身の git の名前で示します。

lead の最終承認（sign-off）は、既定では off です。lead のプロジェクトで
`aidlc unit lead-sign-off on` にすると、引き受けられた Unit の結果は lead 自身の
言葉を待ちます。lead のプロジェクトは、結果が届くと一度尋ねます
（"refunds came back from bea: ... Sign it off?"）。Unit は、sign-off され、かつ
変更したすべてのリポジトリがマージされて初めて完了と数えられ、それまでボードは
"waiting for your sign-off" と表示します。回答は有効です。**Not now** の後は質問は
繰り返されず、ボードが以後の各チャットで一度 **Sign it off** を提示します。
チームメイトが Unit を引き受けて単独作業がチーム方式に切り替わると、lead が
受け取る 1 行は、これを依頼できると伝えます。自分の言葉で依頼すると
（"I want to sign off Bob's part myself"）、AI-DLC が有効にし、記録はその言葉を
そのまま保持します（`LEAD_SIGN_OFF_SET`）。

主導しているプロジェクトのコピーで行われていない変更が共有 plan にある場合
（別のコンピュータからの変更や、一緒に作業を主導する人からの変更など）、次の
plan の更新がその上に重なるため、プロジェクトは残すかどうかを一度尋ねます:
**Keep it**、**Take it out**、**Not now**。**Take it out** は、プロジェクトが次に
plan を更新するときにその変更を取り消します。これは新しいコミットとして行われる
ので、変更は plan の履歴で引き続き確認できます。**Not now** の後、質問が自動で
繰り返されることはありません。ボードと status は次のように伝えます: "The plan in
<repo> has a change that was not made here. Keep that change or take it out? Your own
plan updates wait until you decide."。ボードは以後の各チャットで一度同じ選択肢を
提示し、作業の終了時にもその行が一度表示されます。決めるまで、あなた自身の plan の
更新（lead の sign-off を on にするなど）は待機します。依頼すると、**Keep it** と
**Take it out** のみで先に尋ねられます。取り除くと答えた変更が取り消される前に
別の変更が届いた場合は、新しい方について改めて尋ねます。残すと以前のものも
残り、取り除くと両方が取り消されます。

---

## 2 日間のワークショップの流れ

### workspace 自身のリポジトリの場合

#### 1 日目

1. facilitator がグループと Inception を進めます。
2. 有効な場合、facilitator は main で walking skeleton を構築して gate を通し、
   尋ねられたら plan を共有します。
3. Alice は `billing`、Bob は `notifications` を、それぞれ自分のクローンの質問から
   引き受けます。
4. 各チームは scope された 3.1-3.5 の連鎖とチーム gate を実行します。
5. 各チームは尋ねられたら自分の Unit を publish します。

#### 2 日目

1. facilitator のボードが Alice の Unit のレビューを提示し、facilitator は証拠を
   レビューして merge gate を記録し、取り込みます。
2. 尋ねられたら main を push します。`billing` に依存する Unit は claim 可能に
   なります。
3. facilitator は Bob の pin 済み候補に pin / gate / land を繰り返します。
4. 最後の行がマージされると、main の `/aidlc` が Build and Test、次に
   CI Pipeline にルーティングします。
5. グループは、統合された audit シャードの `UNIT_MERGED`、gate、reviewer の行を
   確認します。

チーム同士が main への push を競うことはありません。候補の ref は claim に紐付く
CAS の publish でのみ動き、main はレビュー済みの pin された OID を順に処理します。

### リポジトリをまたぐ場合

#### 1 日目

1. facilitator は lead の workspace でグループと Inception を進め、チームを選び、
   plan を共有します。
2. 有効な場合、facilitator はまず lead のプロジェクトで walking skeleton を構築
   します。
3. 各チームメンバーは workspace（またはチーム独自のもの）をクローンし、
   リポジトリに自分の harness がまだなければそこで `aidlc config` を実行し、
   チームの space を作って切り替え（`/aidlc space-create <team>`、次に
   `/aidlc space <team>`）、`/aidlc` を実行して、準備ができた Unit を引き受けます。
   各チームは自分の stage を承認し、AI-DLC がそう伝えたら `aidlc/` をチェックイン
   します。

#### 2 日目

1. 各チームは Unit を完成させ、push を指示し、各リポジトリで pull request を
   開きます。reviewer は各リポジトリのマージ方法でマージします。
2. lead のプロジェクトでは、`/aidlc` がボードを表示します。各 Unit がどこまで
   マージされたか、どれが構築中か、どれが待機中かが分かります。別の Unit を待つ
   Unit は、その Unit が完了すると開放されるか、push されたブランチ上で早期開始
   します。
3. すべての Unit が完了すると、lead のプロジェクトの `/aidlc` が Build and Test、
   次に CI Pipeline を実行します。
4. グループは audit の記録で `UNIT_TAKEN_IN`、`UNIT_PUSHED`、`UNIT_MERGED` を読み、
   誰が何を引き受け、構築し、マージしたかを確認します。

---

## 関連資料

- [Facilitator Guide](facilitator-guide.md) - 準備状況の確認、サイドタスク向けの scope、復旧手順、各 harness が workflow を強制する強さ
- [CLI Commands](12-cli-commands.md) - リポジトリをまたぐ assign、take、push、propose、amend、sign-off。workspace 自身のリポジトリでの claim、publish、pin、gate、land
- [State and Audit](10-state-and-audit.md) - クローンごとのシャードとマージ済み receipt の下限
- [Construction](../../docs/reference/04-stages/construction.md) - Unit-major のルーティングと gate の間隔
- [Runtime Graph](../../docs/reference/13-runtime-graph.md) - 別系統の solo / swarm の Bolt マージ経路
- [Branching Strategies](../../core/knowledge/aidlc-pipeline-deploy-agent/branching-strategies.md) - merge-dispatch の戦略選択
