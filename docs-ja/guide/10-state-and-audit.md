# state の追跡と監査証跡

各作業は、コミットされる 2 つの記録を持ち、それらを合わせて intent から本番までの完全な追跡可能性が得られます。**state ファイル** は workflow の現在の位置を追跡し、**監査証跡**（ファイルのフォルダ）はその途中のすべての決定、行動、イベントを記録します。

---

## state ファイル（`aidlc-state.md`）

各 intent は、`aidlc/spaces/<space>/intents/<YYMMDD>-<label>/aidlc-state.md`（intent の record dir の下）に独自の state ファイルを持ちます。その intent の workflow の進捗についての唯一の正とする情報源です。engine はセッションの開始のたびにアクティブな intent の state ファイルを読み、何が完了し、何が進行中で、次に何があるかを判定します。

最初の説明は、その隣の `project-description.json` に 1 つの JSON 文字列として保存されます。
キー、トークン、パスワードの形をしたものがマスクされる以外は、入力したとおりです
（[入力したキーとパスワード](#keys-and-passwords-you-type) を参照）。
`aidlc-state.md` は、そのコミット済みの原本を指定し、安全な 1 行の `Project`
プレビューだけを保持するため、複数行の利用者の入力が state のフィールドを追加することは
できません。source マーカーのない 2.6.115 より前の記録は、引き続き既存の `Project`
フィールドを説明として使います。マーカーのある新しい記録で、ファイルがないか不正な
場合は、黙って劣化するのではなく、source の検証が失敗します。
JSON のデコードは、Git がサイドカーの末尾の改行を正規化しても、元の説明を保ちます。

### 内容

| セクション | 目的 |
|---------|---------|
| **Project Information** | プロジェクトの説明、種類（greenfield/brownfield）とそれを設定した人（`Project Type Source`: `workspace scan` または `you`）、scope、開始日、アクティブな agent |
| **Scope Configuration** | 実行する stage、スキップする stage（理由付き）、depth レベル、test strategy、`Review Override`、intent ごとの設定: `Guard Policy`、`Guards Off`（この作業で下げた fence）、`Guards On`（ポリシー語より上に強制的に有効にした fence）、`Sensors`、`Learnings`、`Summary Confirmation`、`Plan Approval`、`Collaborators`。fence の行は使うときだけ現れ、作業ごとの切り替えがない人間の存在は含まれない。 |
| **Workspace State** | プロジェクトルート、検出した言語、フレームワーク、ビルドシステム |
| **Execution Plan Summary** | stage の総数、完了数、進行中の stage |
| **Runtime State** | 改訂回数、Construction のチェックポイント、反復と実行の設定、receipt に結び付いた Construction Verification Command、任意の Unit の所有と Unit のゲートのリズム |
| **Phase Progress** | 各 phase の `Pending`、`Active`、`Verified`、`Skipped` の状態 |
| **Stage Progress** | 完了状況を追跡する stage ごとのチェックボックス |
| **Unit Progress** | チームモードのみ: 導出された Unit ごとの Construction の stage とゲートのセル。`next` が書き直し、正とすることはない |
| **Current Status** | ライフサイクルの phase、現在と次の stage、状態、最終更新の日時 |
| **Session Resume Point** | 最後に完了した stage、次の操作、保留中の成果物 |

次はその一部です。`mvp` の plan で Claude Code を実行し、Intent Capture が承認された直後のものです（短縮。ファイルでは各 stage と `EXECUTE` や `SKIP` の間に長いダッシュが入りますが、ここでは `-` で示します）。

```text
## Scope Configuration
- **Depth**: Standard
- **Test Strategy**: Minimal
- **Review Override**:
- **Guard Policy**: off (from scope mvp)
- **Sensors**: on (from scope mvp)
- **Learnings**: on (from scope mvp)
- **Summary Confirmation**: on (from scope mvp)
- **Plan Approval**: on (from scope mvp)
- **Collaborators**: off (from scope mvp)

## Phase Progress
- **Initialization**: Verified
- **Ideation**: Active
- **Inception**: Pending
- **Construction**: Pending
- **Operation**: Skipped

## Stage Progress
### IDEATION PHASE
- [x] intent-capture - EXECUTE
- [ ] market-research - SKIP
- [-] feasibility - EXECUTE
- [ ] scope-definition - EXECUTE
...

## Current Status
- **Lifecycle Phase**: IDEATION
- **Current Stage**: feasibility
- **Next Stage**: scope-definition
- **Status**: Running
- **Last Updated**: 2026-10-13T10:43:59Z
```

`Guard Policy` と廃止された `Change Control` の両方が異なるポリシー語で現れる場合、
status は次の `next` まで `strict (from conflicting state lines)` と表示します。`next` は
一方を残して唯一の行として書きます。監査証跡で最後に設定されたと分かるもの、
なければあなたが設定したもの、なければ scope 自身のもの、なければより厳しいもの、の順です
（`Source: command` と `Settled` フィールドを持つ `GUARD_POLICY_SET` の行がそれを記録します）。
あなた自身の最後の選択を残した場合は何も言わず、それ以外は一度だけ、たとえば次のように伝えます。

> This work had two settings for how closely AI-DLC checks changes, and they disagreed. The record does not say which was set last, so AI-DLC keeps the stricter one: it checks everything. You can change it any time.

memory が保持する strict は引き続き優先され、両方の行はそのままになります。両方が
一致する場合は `Guard Policy` の行が使われます。ポリシーの行を書くと、廃止された行は
削除され、設定は 1 つになります。

`Construction Verification Command` は、すべての Unit/batch のチェックポイントで
再利用するプロジェクトのチェックを記録します。`state set-construction-verification-command`
がこのフィールドを書くには、現在の workflow の一致する人間の承認 receipt が必要です。
フィールドだけでは実行の権限にならず、汎用の `state set` は拒否します。
人間の **Approve** / **Request Changes** の返答は、尋ねたチャット、または最新の質問である間は
新しいチャットでも有効です。**Approve** だけが receipt を認可します。無関係な返答、
**Request Changes**、別の質問への返答は認可しません。
[記録されたコマンドの流れ](12-cli-commands.md#construction-verification-command-record-human-authorization) を参照してください。

### 6 状態のチェックボックス

stage の進捗は、6 状態のチェックボックス表記を使います。

| チェックボックス | 意味 |
|----------|---------|
| `[ ]` | 未開始 |
| `[-]` | 進行中 |
| `[?]` | あなたの承認待ち（ゲートが開いている） |
| `[R]` | 改訂中（ゲートを却下し、stage を改訂中） |
| `[x]` | 完了 |
| `[S]` | 作業の実行中にスキップ（`skip` で除外、または `--stage`/`--phase` のジャンプで迂回） |

plan が除外した stage は、ボックスが変わりません。上の `market-research` のように、名前の後に `SKIP` が付いた `[ ]` のままです。

stage は、通常の流れでは `[ ]` → `[-]` → `[?]` → `[x]` と遷移します。ゲートで却下すると、改訂中は `[R]` に移り、準備ができると `[?]` に戻り、承認で最後に `[x]` になります。`/aidlc --status` はチェックボックスを読み、誰が止めているかを伝えます。`[?]` なら「Awaiting your approval on \<stage\>」、`[R]` なら「Revising \<stage\> (revision N of 3)」です。

state machine の正規のリファレンス（遷移表、監査イベントの発行元）は、[Developer Reference: State Machine](../../docs/reference/12-state-machine.md) を参照してください。

### state の遷移

```mermaid
stateDiagram-v2
    state "[ ] Not Started" as NotStarted
    state "[-] In Progress" as InProgress
    state "[?] Awaiting Approval" as Awaiting
    state "[R] Revising" as Revising
    state "[x] Completed" as Completed
    state "[S] Skipped" as Skipped

    [*] --> NotStarted
    NotStarted --> InProgress : Stage begins
    InProgress --> Awaiting : Work done, gate opens
    Awaiting --> Completed : You approve
    Awaiting --> Revising : You request changes
    Revising --> Awaiting : Revision done, re-enter gate
    NotStarted --> Skipped : skipped, or jumped past
    InProgress --> Skipped : Cut mid-flight
    Revising --> Skipped : Abandon after rejection
    Awaiting --> Skipped : Forward jump
    Completed --> NotStarted : Redo
```

<!-- Text fallback: [ ] Not Started transitions to [-] In Progress when a stage begins. [-] In Progress transitions to [?] Awaiting Approval when stage work is done and the gate opens. [?] Awaiting Approval transitions to [x] Completed when you approve, or to [R] Revising when you request changes. [R] Revising transitions back to [?] Awaiting Approval when revision is complete. [ ] Not Started, [-] In Progress, [?] Awaiting Approval, and [R] Revising can each transition to [S] Skipped via a skip, a jump, or abandonment. [x] Completed transitions back to [ ] Not Started on redo. -->

### 通常、改訂、スキップ、やり直し、ジャンプの流れ

- **通常の流れ**: `[ ]` -> `[-]` -> `[?]` -> `[x]`（stage が始まり、作業が完了し、ゲートが開き、あなたが承認する）
- **改訂の流れ**: `[?]` -> `[R]` -> `[?]` -> `[x]`（あなたが却下し、stage が改訂され、ゲートが再び開き、あなたが承認する）
- **scope のスキップの流れ**: なし。plan にない stage は `[ ]` のままで、作業の作成時に `SKIP` と付く
- **やり直しの流れ**: `[x]` または `[-]` -> `[ ]` -> `[-]`（やり直しを依頼し、stage が再実行される）
- **ジャンプの流れ**: stage A で `[-]` のとき stage B へのジャンプを依頼すると、途中の stage は `[S]` になる

---

## 監査証跡（`audit/`）

監査証跡は、後の stage と回復のために、アクティブな intent の決定とイベントを記録します。
書くのは AIDLC のツールと hook で、読むのはどんな手段でも自由です。書き込みの guard は
ガードレールであり、セキュリティ境界ではありません。書き込むコマンドと読み取り専用の
照会の取り決めは、[監査証跡の規則](../../docs/reference/04-stage-protocol.md#audit-trail-rules) を
参照してください。

### 145 イベントの分類

イベントは 27 のカテゴリに整理されています。

| カテゴリ | 件数 | イベント |
|----------|------:|--------|
| **Workflow Lifecycle** | 10 | `WORKFLOW_STARTED`, `WORKFLOW_COMPLETED`, `WORKFLOW_PARKED`, `WORKFLOW_UNPARKED`, `WORKFLOW_ARCHIVED`, `WORKFLOW_UNARCHIVED`, `STATE_UPGRADED`（古い AI-DLC が記録した作業を、engine が最初に読んだときに現行版に引き上げたもの）, `INTENT_REPOS_CHANGED`, `INTENT_CHECKOUTS_CHANGED`, `INTENT_DELETED` |
| **Phase Lifecycle** | 4 | `PHASE_STARTED`, `PHASE_COMPLETED`, `PHASE_VERIFIED`, `PHASE_SKIPPED` |
| **Stage Lifecycle** | 10 | `STAGE_STARTED`, `STAGE_AWAITING_APPROVAL`, `STAGE_REVISING`, `STAGE_COMPLETED`, `STAGE_SKIPPED`, `STAGE_JUMPED`, `STAGE_DEFINITION_CHANGED`, `SHARED_INPUT_AMENDED`, `STAGE_OUTPUT_AMENDED`（承認後、次のメッセージの前に stage 自身の文書が変わった）, `SOURCE_WORK_NOT_FOUND`（Code Generation が探した場所に新しいコードがなく、その対応: agent に伝えた、あなたに質問した、または Guard Policy が off で見送った） |
| **Session** | 6 | `SESSION_STARTED`, `SESSION_RESUMED`, `SESSION_COMPACTED`, `SESSION_ENDED`, `HUMAN_TURN`（hook が発行）, `HOST_TURN`（ホストが agent 向けに作ったプロンプトで、人のターンではない。Claude Code では、Message Id を指定するものが、定期的な起動のように最初は人のものと記録されたターンを取り消す） |
| **Initialization** | 3 | `WORKSPACE_SCAFFOLDED`, `WORKSPACE_SCANNED`, `WORKSPACE_INITIALISED` |
| **Navigation** | 9 | `SCOPE_CHANGED`, `SCOPE_DETECTED`, `DEPTH_CHANGED`, `TEST_STRATEGY_CHANGED`, `REVIEW_CLASS_CHANGED`, `RECOMPOSED`, `WORKSPACE_RECLASSIFIED`, `SCOPE_SAVED`, `PLUGIN_SELECTION_CHANGED` |
| **Guard Policy** | 5 | `GUARD_POLICY_SET`, `CHANGE_CONTROL_SET`（廃止された名前。引き続き読まれる）, `CHANGE_ACCEPTED`, `GUARD_RESTORED`, `GUARD_STOOD_ASIDE` |
| **Ceremony** | 1 | `CEREMONY_SET`。`aidlc-utility.ts config-change`（共有の `scope-change` 適用処理経由も）が発行する。フィールド: `Key`（`sensors`, `learnings`, `summary_confirmation`, `plan_approval`, `collaborators`）、`Old`、`New`、`Source`（明示的な設定は `you`、引き継いだ既定は `scope <name>`）。`Old` は環境で実際に効く値ではなく、以前に保存した値（不正なら生のテキスト、なければ scope の既定）。実際に保存されたフィールドや出所の変更ごとに 1 行。何も変えないコマンドは発行しない。 |
| **Interaction** | 19 | `DECISION_RECORDED`, `GATE_APPROVED`, `GATE_REJECTED`, `QUESTION_ANSWERED`, `QUESTION_REPLIED`, `QUESTION_UNANSWERED`, `QUESTION_ASKED`, `QUESTION_SHOWN`, `REQUEST_ROUTED`, `SUMMARY_CONFIRMATION_RECORDED`, `VERIFICATION_COMMAND_RECORDED`, `CONSTRUCTION_POLICY_RECORDED`, `CHECKPOINT_VERIFICATION_RECORDED`, `PLAN_APPROVAL_RECORDED`, `PLAN_APPROVAL_SKIPPED`, `PLAN_APPROVAL_OVERRIDDEN`, `REVIEW_REQUESTED`, `REVIEW_COMPLETED`, `PIPELINE_LINK_COMPLETED` |
| **Unit Configuration and Lifecycle** | 16 | `UNIT_OWNERSHIP_SET`, `UNITS_ASSIGNED`, `UNIT_TAKEN_IN`, `UNIT_PUSHED`, `UNIT_GATE_RHYTHM_SET`, `LEAD_SIGN_OFF_SET`, `LEAD_HERE_SET`, `CONSTRUCTION_POLICY_SET`, `UNIT_STARTED`, `UNIT_PAUSED`, `UNIT_RESUMED`, `UNIT_COMPLETED`, `UNIT_SKIPPED`, `UNIT_MERGED`, `UNIT_SENT_BACK`, `UNIT_MERGE_TAKEN_BACK` |
| **Artifact** | 3 | `ARTIFACT_CREATED`, `ARTIFACT_UPDATED`（write-audit-log hook）, `ARTIFACT_REUSED` |
| **Subagent** | 4 | `SUBAGENT_DISPATCHED`（deliver-stage-rules hook、Cursor と Kiro IDE では log-subagent）, `SUBAGENT_COMPLETED`（log-subagent hook）, `SUBAGENT_PROMPT_UNMATCHED`（Copilot アダプタ、助言）, `REVIEW_VERDICT_DICTATED`（現在は書かれない。以前のリリースの plan-approval-guard hook。レビュアー自身の `**Verdict Dictated:**` 行は現在 `REVIEW_COMPLETED` に載る） |
| **Reviewer Enforcement** | 2 | `REVIEWER_SCOPE_BLOCKED`（reviewer-scope hook）, `REVIEW_FREEZE_BLOCKED`（review-freeze hook） |
| **Plan Approval** | 4 | `PLAN_APPROVAL_BLOCKED`, `GUARD_DISABLED`（plan-approval-guard hook、またはこの作業で off にした fence）, `ASKED_CHANGE_ALLOWED`（プロジェクトが Unit を待つ間など、ここで何も構築されていないときに依頼した変更を、メッセージに基づき、あなたの言葉とともに通した）, `UNIT_CHANGE_REQUESTED`（構築して承認した Unit の変更を依頼したあなたのメッセージ。同じメッセージ内の承認がそれを使った場合に agent が指定する） |
| **Guard Refusals** | 2 | `STATE_TRANSITION_BLOCKED`（state-transition guard が、委譲された agent のライフサイクルやルーティングのコマンドを拒否）, `STAGE_RULES_BLOCKED`（stage の rule がサイズで拒否されたか、必須の rule ファイルが読めなかった）。それぞれ `Guard`、`Reason`、拒否した `Target`/`Session` を持ち、拒否ごとに 1 行 |
| **System Install** | 3 | `SYSTEM_INSTALL_BLOCKED`（`sudo apt-get install` のような、依頼しておらず承認した plan にも名前のないシステムパッケージのインストールを、あなたが許可するまで保留）, `SYSTEM_INSTALL_ALLOWED`（メッセージに基づき、あなたの言葉とともに通した）, `SYSTEM_INSTALL_REQUESTED`（それを依頼したあなたのメッセージ。同じメッセージ内の承認がそれを使った場合に agent が指定する） |
| **Documents** | 3 | `DOCUMENT_INDEXED`, `DOCUMENT_UPDATED`, `DOCUMENT_REMOVED` — intent に限定されていても space レベルの shard |
| **Utility** | 1 | `HEALTH_CHECKED` |
| **Error/Recovery** | 3 | `ERROR_LOGGED`, `RECOVERY_COMPLETED`, `COORDINATION_STOOD_ASIDE` |
| **Construction Bolt** | 4 | `BOLT_STARTED`, `BOLT_COMPLETED`, `BOLT_FAILED`, `AUTONOMY_MODE_SET` |
| **Worktree** | 7 | `WORKTREE_CREATED`, `WORKTREE_MERGED`, `WORKTREE_DISCARDED`, `STATE_FORKED`, `STATE_MERGED`, `AUDIT_FORKED`, `AUDIT_MERGED` |
| **Practices** | 4 | `PRACTICES_DISCOVERED`, `PRACTICES_AFFIRMED`, `PRACTICES_OVERRIDE`, `PRACTICES_SECTION_EMPTY` |
| **Merge Dispatch** | 3 | `MERGE_DISPATCH_INVOKED`, `MERGE_DISPATCH_RETURNED`, `MERGE_DISPATCH_FALLBACK` |
| **Sensors** | 6 | `SENSOR_FIRED`, `SENSOR_PASSED`, `SENSOR_FAILED`, `SENSOR_COULD_NOT_RUN`, `SENSOR_BUDGET_OVERRIDE`, `GUARDRAIL_LOADED` |
| **Learning Loop** | 3 | `MEMORY_EMPTY`, `RULE_LEARNED`, `SENSOR_PROPOSED` |
| **Swarm** | 9 | `SWARM_STARTED`, `SWARM_UNIT_CONVERGED`, `SWARM_SOURCE_MERGED`, `SWARM_UNIT_FAILED`, `SWARM_BATON_RETURNED`, `SWARM_COMPLETED`, `SWARM_DEGRADED`, `MAIN_CHECKOUT_CHANGE_ALLOWED`, `SWARM_TAKEN_OVER` |
| **Commit Provenance** | 1 | `SOURCE_COMMITTED`（`aidlc attest anchor`、またはオプトインのセッション開始時の走査。情報を補うだけで、`resolve` は読まない） |

### いつ何が記録されるか

- **すべての stage の開始と完了** が、`STAGE_STARTED` と `STAGE_COMPLETED` のイベントで記録される
- intent の record dir か space の `codekb/` に **agent がファイルツールで書くか編集するすべてのファイル**（`audit/` の shard 自体を除く）が、write-audit-log hook で記録される。シェルコマンドで書かれたファイルは記録されない
- **すべての承認ゲートの決定**（approve、request changes、accept-as-is）が記録される
- あなたが与える **すべての質問への回答** が、stage の質問ファイルか監査ログに記録される
- **すべての subagent の完了** が log-subagent hook で記録され、送り出したすべての補助役は送った時点で記録される
- **すべてのエラーと回復** が記録される

### 監査ログの読み方

各 shard は素の Markdown で、イベントごとに 1 ブロックです。上の実行の Intent Capture
stage から 2 つ示します。

```text
## Stage Start
**Timestamp**: 2026-10-13T10:27:19Z
**Event**: STAGE_STARTED
**Stage**: intent-capture
**Agent**: aidlc-product-agent

---

## Question Answered
**Timestamp**: 2026-10-13T10:34:07Z
**Event**: QUESTION_ANSWERED
**Stage**: intent-capture
**Details**: Q9: One total per SKU
**Person Reply**: One total per SKU
```

イベントの時系列を JSON で得るには `aidlc engine audit history` を実行し、1 つの stage を
確認するには `--stage <slug>` を追加します。各イベントはタイムスタンプ、種類、名前付きの
フィールドを持ちます。結果は古い順で、`unordered: true` は、書き手の間で順序が分からない
同時刻のエントリを示します。自由形式のメモは、見出しと本文を持つ `NOTE` エントリとして
現れます。`--event NOTE` はメモを選び、`--stage` はメモを除外します。

`Human Turn` エントリは、あなたが操作したことを記録し、言葉は記録しません。各ターンで
送った内容を読むには `aidlc engine audit turns` を実行します。各ターンを、このマシンが
1 日保持するメッセージの記録と結び付け、ターンの言葉がここにない場合はそう伝えます。

以前の質問と回答の組を得るには `aidlc engine log answers --stage <slug>`（Unit には
`--unit <unit>` を追加）を実行します。1 つの返答は、それが答えたメニューで記録された
すべての質問と組になります。未回答の質問と、まれな曖昧な回答（前に質問がない、または
書き手が同じ秒で並んだ）は別に報告されます。どちらのコマンドもファイルを変えず、
ロックも取りません。

agent が質問の選択肢の 1 つに「(Recommended)」と付けた場合、記録はその選択肢を
`Recommended` として保持します。記録した選択肢に印がある場合は質問の `Decision Recorded`
エントリに、Claude Code や Codex の質問ボックスで回答した場合は `Question Replied`
エントリに、ボックスの `Options` とあなたの `Reply` の隣に入るので、推奨に従ったかが
分かります。`log answers` は、記録された質問の `Recommended` を、その `options` と
あなたの回答の隣に `recommended` として一覧表示します。これより前に書かれたエントリには
`Recommended` がなく、これまでどおりに読めます。

### 入力したキーとパスワード<a id="keys-and-passwords-you-type"></a>

state ファイル、`project-description.json`、監査の shard は作業とともにコミットされるため、
AI-DLC は書き込む前に、キー、トークン、パスワードの形をしたものをマスクします。
ベンダーのトークン（GitHub、GitLab、Slack、Stripe、OpenAI、Anthropic、Google、npm、
Hugging Face、AWS のアクセスキー）、秘密鍵のブロック、JWT や `Bearer` トークン、
アドレス内のパスワード（`postgres://app:[masked]@db`）、秘密の名前の後に設定された値
（`password=`、`DB_PASSWORD=`、`GITHUB_TOKEN:`）で、値に英字と数字か記号が含まれる
もの（パスワードの名前の後では、`-`、`.`、`_` で結んだ単語も対象）です。
`$DB_PASSWORD` のような参照は残り、`your-api-key-here` のようなプレースホルダーも
残ります。残りの言葉は入力したままで、たとえば
`**Person Reply**: Approve, the deploy key is [masked]` となります。メッセージ全体は
`aidlc/.aidlc-engine/sessions/` にだけ残り、そのフォルダ自身の `.gitignore` が
コミットから除外します。メッセージにそれが含まれていた場合、AI-DLC はチャットで一度
伝えます。チャット自体はそれを受け取っているので、本物のキーなら発行元で変更してください。
マスクは形だけで判断するため、別の書き方の秘密（`my password is hunter2`）は入力のまま
残ります。doctor の bundle は、同じ形に加えてさらに多くをマスクします。

### 誰が決めたか

stage を承認する、変更を依頼する、stage にスキップやジャンプする、チェックを off や on に
する、変更された入力を通す、といった操作をすると、監査の行にはあなたの git の名前も
記録されます。たとえば `**Git Name**: Jane Doe` です。このプロジェクトで
`git config user.name` が返す名前（リポジトリの設定、次にグローバルの設定）で、Unit の
ボードに表示される名前と同じです。そのためチームの clone では、各人の行にその人の
名前が入ります。AI-DLC は読むだけです。設定したり尋ねたり、メールを記録したりはせず、
git に名前がなければ何も記録しません。これは git が報告するキーボードの前にいた人であり、
署名や本人確認の証明ではありません。`/aidlc --status` は、最後に完了した stage を承認した
人を示します。たとえば `Last Completed: Requirements Analysis (approved by Jane
Doe)` です。どの行にこれが含まれるかは、harness のフォルダの
`knowledge/aidlc-shared/audit-format.md` の「Git Name」に一覧があります。

### 監査イベントの流れ

stage が実行されて成果物を作るとき、監査証跡は一連の流れ全体を捉えます。

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant E as Engine
    participant S as Stage Execution
    participant H as Audit Hook
    participant A as audit/ shard

    O->>E: Request next directive
    E->>A: Emit STAGE_STARTED
    O->>S: Execute stage work
    S->>S: Write artifact to the intent's record dir
    S->>H: PostToolUse hook fires
    H->>A: Append ARTIFACT_CREATED or ARTIFACT_UPDATED
    S->>O: Stage work complete
    O->>A: Log approval gate options
    O->>O: Present approval gate to user
    O->>E: Report approved or rejected
    E->>A: Emit gate outcome
    E->>A: Emit STAGE_COMPLETED on approval
```

<!-- Text fallback: The orchestrator requests the next directive and the engine emits STAGE_STARTED. Stage execution writes artifacts; the PostToolUse hook appends ARTIFACT_CREATED or ARTIFACT_UPDATED. After the stage work and approval gate, the orchestrator reports the outcome. The engine emits the gate result and, on approval, STAGE_COMPLETED while updating state and routing. -->

---

### source に結び付いたレビュー receipt

Code Generation は、intent の record の外にアプリケーションのソースを書くため、
その Unit ごとの最終レビュー receipt は、markdown の成果物以上のものに結び付きます。
レビューされた Unit の厳密な `source-manifest.json` は、作成、変更、削除したソースの
パスを列挙し、`Unit Source Fingerprint` がその申告と manifest のバイト列を結び付けます。
完了時に engine は、新しいものから順に各 Unit を検証し（新しくレビューされた申告が、
意図的な共有ファイルの統合を所有できます）、その後、新しい申告の和集合を stage 開始時の
ソースの baseline と比較します。Guard Policy が strict の場合、カバーされない変更や
古くなった Unit は、4 つの完了経路すべてをブロックし、その Unit の上限付きの
古い receipt の回復を 1 回提示します。どの Unit も申告できない、Git が無視するファイル
（追跡されておらず `.aidlc-source-paths.json` にも登録されていないもの。ビルド出力や
テスト実行の記録など）は、カバーされない変更ではありません。そのファイルの `exclude`
の一覧が走査から除外するパスも同じで、stage 開始後にその行が書かれた場合でも同様です
（プロジェクトが無視していないツールのキャッシュや、このプロジェクトのコードではない
入れ子のリポジトリ）。レジストリファイル自体は AI-DLC のものなので、どの Unit も
申告しません。strict の拒否は、3 つの通し方を示します。変更した Unit がそのパスを列挙して
もう一度レビューを受ける、誰も意図しなかった変更を元に戻す、ソースではないパスを
そこで除外する、です。relaxed か off では、カバーされない変更は保持されます。
完了時に `CHANGE_ACCEPTED` として一度記録され、ファイル名が 1 行で示されます
（「These files changed outside
any unit's work in Code Generation: ... Kept them.」）。このマシンにない stage 開始時の
baseline（新しい clone）は、どの Guard Policy でも 1 行を出して確認をスキップします。
ここにあって一致しないものは、strict では引き続き完了をブロックします。

workspace 全体の `Source Fingerprint` は、通常、レビュー後の変更の外側の境界です。
1 つの限定された調停により、文書化された「revert」の回復が実際に機能します。
申告のない baseline の変更（追加、変更、削除）が完全に元に戻された後、完了を続行
できるのは、stage の baseline が存在して有効で、適用されるすべての Unit がまだ新しい
現行の結び付けを持ち、baseline から現在までの差分に申告のないパスがゼロの場合だけです。
通常のレビュー後の編集、古いか旧式の Unit の証拠、残っている申告のないパスは、引き続き
拒否されます。アップグレード前のフィールドのない receipt や baseline は、文書化された
移行時の fail-open の動作を保ちます。現行の証拠が欠けているか壊れている場合は
fail closed になります。`AIDLC_SKIP_SOURCE_FRESHNESS=1` は決定論的な緊急の off スイッチで、
バイパスの印が付いた receipt を使うときにも、再び設定されている必要があります。

レビュー後の AI-DLC の更新は AI-DLC 自身のファイルだけを変えるため、receipt の
`Source Listing` がこのマシンにあれば、レビューは最新のままです。それがない receipt は、
上記のとおり `Source Fingerprint` で比較されます。

---

## state と監査の連携

state ファイルと監査証跡は、補い合う目的を持ちます。

| 観点 | state ファイル | 監査証跡 |
|---------|-----------|-------------|
| **目的** | 現在の位置と進捗の追跡 | イベントの完全な履歴の記録 |
| **読み手** | orchestrator（ルーティングと再開のため） | 利用者と監査者（追跡可能性のため） |
| **更新の仕方** | state の変化のたびに上書き | 追記のみ（変更しない） |
| **セッションの再開** | どこから続けるかを判定する主な情報源 | 元のプロジェクトの説明と決定の文脈を提供 |
| **Git の方針** | バージョン管理にコミット | コミット（`audit/` 下の clone ごとの shard。マージの競合なし） |

orchestrator は `aidlc-state.md` を永続的なカーソルとして使います。チーム所有の
Construction はさらに、アクティブな intent の監査 shard から、Unit のセル、receipt の下限、
ゲート、マージ済みの行を導きます。単独のルーティングは、state のみのカーソルの動作を
保ちます。監査証跡により、intent から本番までのすべての決定を追跡することもできます。

state ファイルが壊れた場合は、`STAGE_STARTED` と `STAGE_COMPLETED` のイベントを確認して、監査証跡から再構築できます。修復の手順は [Troubleshooting](15-troubleshooting.md) を参照してください。

---

## 次のステップ

- [Session Management](11-session-management.md) — セッションの再開で state が使われる仕組み
- [Artifacts Reference](14-artifacts-reference.md) — intent の record dir に保存されるもの
- [Troubleshooting](15-troubleshooting.md) — state の破損の修復
- [Glossary](glossary.md) — state ファイル、監査証跡、checkpoint、compaction の定義
