# Workflow Profiles

AI-DLC は、すべてのタスクに同じライフサイクルを強いることはありません。一般的な種類の
作業向けに **workflow profile** の組を同梱しています。完全な機能開発、素早いバグ修正、
インフラの変更、軽量な Express の実行などです。

engine は workflow profile を **scope** と呼びます。2 つの用語は、同じ選択を異なる視点から
表したものです。

- **Workflow profile** はユーザーから見た体験です。どんな種類の作業をしていて、どれだけの
  ceremony が必要かを表します。
- **Scope** は `aidlc-state.md` に保存される engine の設定です。その workflow で使う
  正確な stage の経路、depth、test strategy、レビューの上限、ceremony のスイッチです。

`/aidlc <profile>` で profile を明示的に選ぶか、作業を説明して AI-DLC に提案させます。
アシスタントは説明を読んで合う profile を提案し、どれも合わなければ adaptive composer を
提案します。何かが始まる前に、あなたが経路を確認します。名前を明示した profile は、
指定どおりに使われます。後に作るものを続ければ開始して stage と gate の数を表示し、
名前だけなら、まず作業の目的を尋ねます。

## 早見表

| Workflow profile | 向いている作業 | Stage 数 | Depth | Test strategy | 開始コマンド |
|------------------|----------|--------|-------|---------------|------------|
| **Classic** | Inception と Construction を通る v1 風の ceremony。Build and Test で終了 | 15 / 30 | Standard | Standard | `/aidlc classic` |
| **Express** | 要件からコードとテストまでの最も軽い経路 | 7 / 30 | Minimal | Minimal | `/aidlc express` |
| **Feature** | 完全なライフサイクルを使う本番機能 | 30 / 30 | Standard | Standard | `/aidlc feature` |
| **Enterprise** | 完全なトレーサビリティを伴う、規制対象や高い保証が必要な作業 | 30 / 30 | Comprehensive | Comprehensive | `/aidlc enterprise` |
| **MVP** | Operation phase を省いた、最初の実際の製品インクリメント | 20 / 30 | Standard | Standard | `/aidlc mvp` |
| **Proof of concept** | 最小限の有用な実装経路で実現可能性を検証 | 5 / 30 | Minimal | Minimal | `/aidlc poc` |
| **Bugfix** | 絞った修正と回帰テストが必要な既知の不具合 | 6 / 30 | Minimal | Minimal | `/aidlc bugfix` |
| **Refactor** | 製品の挙動を変えずに既存コードを改善 | 7 / 30 | Minimal | Minimal | `/aidlc refactor` |
| **Infrastructure** | 環境、IaC、デプロイ基盤、コストの作業 | 12 / 30 | Standard | Standard | `/aidlc infra` |
| **Security patch** | CVE や絞り込んだ脆弱性への対応 | 7 / 30 | Minimal | Minimal | `/aidlc security-patch` |
| **Workshop** | ファシリテーター付きの研修やグループでの開発セッション | 23 / 30 | Standard | Minimal | `/aidlc workshop` |

stage 数は静的な経路を表します。すべての profile が最初に実行する Initialization の 3 つの
セットアップ stage より後の stage を数えたもので、plan の提案が示す数です。条件付きと
された stage は、条件が当てはまらなければ自ら省略することがあります。例えば
greenfield プロジェクトの Reverse Engineering です。stage と profile の正確な対応表は、
[Scopes、Depth、Test Strategy](05-scopes-and-depth.md#stage-by-scope-matrix) を参照してください。

## `classic`

**Classic を選ぶ場面:** v1 風の ceremony がほしいとき。Inception は stage ごとに人の承認を
1 回行い、Construction は Unit ごとに構築します。そこでは各 Unit のコードの plan を承認し、
**Review each checkpoint** を選んだ場合はそのチェックポイントも承認します（Unit の
設計 stage には独自の停止はありません。チームが所有する Unit は、独自の per-stage または
Unit 終了時の gate を保ちます）。Ideation を飛ばし、Operation はプレースホルダーのままです。
stage が宣言する実行モードと支援 agent は変わりません。

Classic は、あなたも `AWS_AIDLC_DEFAULT_SCOPE` も別の profile を指定しない場合の、
engine の暗黙のデフォルトです。会話からのコールドスタートでは、詳しいタスクの説明には、
何かを作成する前に adaptive compose の提案が出ることもあります。Classic は Standard の
成果物とテストを使います。walking skeleton の ceremony と summary confirmation はオフです。
sensor は実行され、learnings の儀式も行われます。レビューは参考扱いです
（stage ごとに 1 回、指摘は承認ゲートで提示）。swarm が構築する Unit のレビューは
stage 自身の区分を保ちます。Guard Policy のデフォルトは off です。plan の再承認、
レビューの凍結、state の遷移、reviewer の読み取り範囲は、指示されていない作業では
適用を控え、そのたびに `GUARD_STOOD_ASIDE` の行を記録します。Plan Approval は引き続き
engine が尋ねます。人のターンの権限と監査は有効なままです。

intent ごとに scope を上書きするには、`/aidlc --sensors on|off`、`/aidlc --learnings on|off`、
`/aidlc --summary-confirmation on|off`、`/aidlc --plan-approval on|off` を使います
（plan approval をオフにできるのはあなただけです）。
`AIDLC_DISABLE_SENSORS=1`、`AIDLC_DISABLE_LEARNINGS=1`、
`AIDLC_DISABLE_SUMMARY_CONFIRMATION=1`、`AIDLC_DISABLE_PLAN_APPROVAL_GUARD=1`
は、intent がオンでも、それぞれの ceremony を強制的にオフにします。

問題そのものがまだ不明確で、市場調査、実現可能性分析、明示的な scope の発見が役立つ
場合は、Classic を選ばないでください。代わりに Feature か Enterprise を選びます。

## `express`

**Express を選ぶ場面:** 要件がすでに理解されていて、要件、実装、テスト、任意のデプロイの
末尾を通る、対応する中で最短の経路がほしいとき。

Express は Ideation、設計パス、Unit への分解、Delivery Planning、CI Pipeline を
省略します。stage の reviewer の呼び出しを無効にし、Minimal の成果物と要件に基づくテストを
使います。Reverse Engineering とデプロイの stage は条件付きのままです。

Express は sensor、learnings、summary confirmation もオフにします。
intent ごとに [`/aidlc --sensors on|off`](12-cli-commands.md#aidlc-sensors-learnings-summary-confirmation-ceremony-controls)、
[`/aidlc --learnings on|off`](12-cli-commands.md#aidlc-sensors-learnings-summary-confirmation-ceremony-controls)、
[`/aidlc --summary-confirmation on|off`](12-cli-commands.md#aidlc-sensors-learnings-summary-confirmation-ceremony-controls)
で上書きします。

Express の [Guard Policy](13-customization.md#guard-policy) のデフォルトは off です。plan の
承認、レビューの凍結、state の遷移、reviewer の読み取り範囲は、指示されていない作業では
適用を控え、そのたびに `GUARD_STOOD_ASIDE` の行を記録します。人の関与の確認はオンの
ままです。1 つの intent で引き上げるには `/aidlc --guard-policy strict` か `relaxed` を
入力します。

曖昧な作業、チームをまたぐ作業、規制対象の作業、アーキテクチャの比重が大きい作業には
Express を選ばないでください。その速さは、そうした判断の場を意図的に取り除くことで
得ています。

## `feature`

**Feature を選ぶ場面:** 本番機能を構築していて、実用的な depth で完全なライフサイクルが
ほしいとき。

Feature は、intent の発見から設計、実装、デプロイ、フィードバックまで、セットアップ後の
30 の stage すべてを Standard の depth で実行します。Enterprise のような重いドキュメントの
最低ラインなしで、未知の要素を表に出す機会を最も広く workflow に与えます。

## `enterprise`

**Enterprise を選ぶ場面:** 作業が規制対象、高リスク、監査に敏感、または正式な
コンプライアンスと運用の証拠を必要とするとき。

Enterprise は、セットアップ後の 30 の stage すべてを Comprehensive の depth で実行します。
市場、コンプライアンス、セキュリティ、設計、可観測性、インシデント対応、性能の作業を
残すのは、文書化されない判断のコストが、追加の ceremony のコストより高いからです。

## `mvp`

**MVP を選ぶ場面:** アイデアが可能かを試すだけでなく、実際の最初の製品インクリメントを
出荷するとき。

MVP は、Inception と Construction の設計と構築の経路全体を Standard の depth で保ちます。
Ideation の一部の ceremony を削り、Operation phase を省略します。製品に本番運用と完全な
フィードバックのライフサイクルが必要になったら、Feature か Enterprise に移ってください。

## `poc`

**Proof of Concept を選ぶ場面:** 主な問いが、ある方法がうまくいくかどうかであるとき。

PoC は Minimal の depth で 5 つの stage を使います。製品、設計、運用の ceremony の大半を
省きながら、要件、コード、テストに素早く到達します。PoC は後の判断のための証拠であり、
本番投入の準備ができた profile ではありません。

## `bugfix`

**Bugfix を選ぶ場面:** 不具合がわかっていて、望む成果が検証付きの絞った修正であるとき。

Bugfix は Minimal の depth で 6 つの stage を使います。workspace の理解、要件、
Code Generation、Build and Test、デプロイの経路を保ち、発見、広範な設計、無関係な
Operation の作業を省きます。

Bugfix は learnings と summary confirmation もオフにするため、どの stage も日誌を付けたり、
訂正の後に「Keep that for next time?」（次回のために残しますか）と尋ねたりしません。
sensor、stage の承認、plan の承認はオンのままです。

## `refactor`

**Refactor を選ぶ場面:** 挙動を安定させたまま、内部構造、保守性、技術的負債を改善するとき。

Refactor は Minimal の depth で 7 つの stage を使います。既存コードの理解、内部の変更の
定義、実装、挙動が退行していないことの証明、検証済みの結果をデプロイまで運ぶことを
重視します。作業がユーザーに見える挙動を変える場合は、代わりに Feature を使ってください。

## `infra`

**Infrastructure を選ぶ場面:** 成果が環境、IaC の変更、デプロイ基盤、プラットフォーム機能、
コスト最適化であるとき。

Infrastructure は Standard の depth で 12 の stage を使います。ユーザー向け製品の
ceremony を取り除き、要件、NFR、インフラ設計、CI/CD、デプロイ、可観測性に集中します。
Code Generation は Plan Approval のもとで IaC を書き、Build and Test がその検査
（例えば `terraform validate` や `cdk synth`）を実行してから、Environment Provisioning が
適用します。

## `security-patch`

**Security Patch を選ぶ場面:** 既知の CVE、脆弱性、狭い範囲のセキュリティ不具合に
対応するとき。

Security Patch は Minimal の depth で 7 つの stage を使います。セキュリティに関係する
要件、検証、実装、デプロイの経路を保ち、無関係な製品の ceremony を避けます。絞った
パッチではなく、より広いセキュリティやコンプライアンスのプログラムには Enterprise を
使ってください。

## `workshop`

**Workshop を選ぶ場面:** ファシリテーターが研修ラボや協調型のグループセッションを
進行するとき。

Workshop は、ファシリテーターが演習を用意するため Ideation を飛ばし、Inception から
Operation までのライフサイクルを Standard の depth で実行します。教育セッションを
滞らせないよう、意図的に Minimal の test strategy を使い、通常のレビューは参考扱いの
1 回に制限します。複数の参加者での運営手順は
[Workshop Mode](workshop-mode.md) にあります。

## AI-DLC に選ばせる、または構成させる

profile を暗記する必要はありません。作業を説明してください。

```
/aidlc Fix the login timeout bug
/aidlc Build a regulated payment approval service
/aidlc Create a lightweight prototype for the new search flow
```

説明に合う用意済みの profile があれば、アシスタントがそれを提案し、確認のために stage と
gate の数を示します。詳しい作業や曖昧な作業には adaptive composer の利用が提案されます。
composer は調整した stage の経路を提案し、作成する前に承認を待ちます。

次のコマンドでその経路を強制できます。

```
/aidlc compose "harden the deployment pipeline and add observability"
```

## Construction の承認と実行

ソースを生成する新しい単独の Unit workflow は、デフォルトで一度に 1 つの Unit を直列に
構築し、検証付きの完了チェックポイントを設けます。これには Unit への分解と、ソースを
生成する Unit ごとの stage が含まれている必要があります。設計だけの作業と、Express の
ように Unit への分解を省く profile は、既存の stage の流れを保ちます。チームが所有する
Unit の gate は、別の方針を保ちます。既存の workflow と明示的に選んだ反復の方式は、
新しいデフォルトで変換されません。

skeleton-on では、最初の Unit が、動作する最小の統合スライスとして計画されます。
該当する設計作業と Code Generation が終わり、実際の統合検査が実行され、後続の Unit が
始まる前にあなたが skeleton を承認します（チームが Guard Policy を strict に固定して
いない限り、最後まで実行されて合格しなかった検査があっても承認できます）。最初の
設計ドキュメントは、動作する skeleton ではありません。skeleton-off は Construction の
開始時に **Continue automatically** / **Review each checkpoint** を提示し、skeleton-on は
skeleton チェックポイントの後に提示します。記録された選択は繰り返し尋ねられず、
Construction 中に自律性を明示的に付与したり取り消したりできます。

承認の方針と実行は別です。条件を満たす Code Generation の batch を並列に広げるには、
stage-major の順序と swarm 実行を明示的に選びます。ガイド付きと自動の batch 完了の
どちらも使えます。Unit-major は直列のままです。すべての Unit の Plan Approval、
検証コマンドの選択、生成前の summary confirmation は、引き続きあなたの回答が必要です。
条件を満たす swarm の plan は、個別の receipt を持つ 1 つの **Approve Plans** の提示を
共有できます。記録され人が承認した検証コマンドは、すべての Unit/batch の
チェックポイントで再利用されます。変更するには新しい人の receipt が必要です。失敗は
引き続き停止します。新しいチェックポイントや実行のフィールドがない既存の workflow は、
記録された反復の方式と従来の動作を保ちます。
[Construction のコマンド](12-cli-commands.md#construction-order-and-execution)を参照してください。

## 関連する制御

workflow profile は経路とデフォルトを選びます。次の項目は個別に調整できます。

- **Depth**: `--depth minimal|standard|comprehensive`。
- **Test strategy**: `--test-strategy minimal|standard|comprehensive`。
- **レビューの上限**: `--review adversarial|advisory|none`。実効の区分は、stage 自身が
  宣言した区分を、設定されていればこの実行ごとの上限で、そうでなければ profile の上限で
  引き下げたものです。どちらの上限も、stage の宣言を超えて引き上げることはできず、
  設定した実行ごとの上限は profile の上限を置き換えます。swarm が構築する Unit の
  レビューは、stage 自身の区分を保ちます。

これらの上書きは、ある profile を別の profile に変えるものではなく、選んだ profile を
調整するものです。規範となる経路の対応表と上書きの意味は、
[Scopes、Depth、Test Strategy](05-scopes-and-depth.md) を参照してください。
