# 実例

AI-DLC の動きを示す 2 つの完全なウォークスルーです。1 つはバグ修正、もう 1 つは機能追加です。それぞれで、コマンドの呼び出し、stage の進行、承認ゲート、成果物の出力を示します。

> **harness に関する注記。** 以下のやり取りは **Claude Code** で記録したもののため、
> Claude Code の画面表現（`/aidlc` や、`Task` 呼び出しで dispatch される subagent の stage）が現れます。
> stage の流れ、gate、成果物はどの harness でも同じで、dispatch の仕組みだけが
> 異なります（Kiro は `subagent` ツール、Codex は `spawn_agent` の subagent を使います）。
> [Running on other harnesses](harnesses/README.md) を参照してください。

---

## バグ修正のウォークスルー

この例では、ユーザープロフィール API のヌルポインタ例外を修正します。**bugfix** scope は、Minimal の depth で 9 つの stage（Initialization 3 つ + ドメイン 6 つ）を実行します。

### 呼び出し

```
/aidlc bugfix
```

conductor が、何を修正したいかを尋ねます。

> **What would you like to build?**（何を作りますか）

あなたはこう答えます。

> The user profile API returns HTTP 500 when the `display_name` field is null. The `GET /api/v1/users/:id/profile` endpoint crashes with a NullPointerException in `ProfileSerializer.serialize()`. This affects about 12% of user profiles created before display_name was made mandatory.
>
> （意味: ユーザープロフィール API は、`display_name` フィールドが null のとき HTTP 500 を返します。`GET /api/v1/users/:id/profile` エンドポイントは `ProfileSerializer.serialize()` の NullPointerException でクラッシュします。display_name が必須になる前に作られたユーザープロフィールの約 12% が影響を受けています。）

### 実行される stage

| # | Stage | Phase | Lead Agent | Mode |
|---|-------|-------|------------|------|
| 0.1 | Workspace Scaffold | Initialization | orchestrator | inline (auto-proceed) |
| 0.2 | Workspace Detection | Initialization | orchestrator | inline (auto-proceed) |
| 0.3 | State Init | Initialization | orchestrator | inline (auto-proceed) |
| 2.1 | Reverse Engineering | Inception | aidlc-developer-agent + aidlc-architect-agent | pipeline |
| 2.3 | Requirements Analysis | Inception | aidlc-product-agent | inline |
| 3.5 | Code Generation | Construction | aidlc-developer-agent | subagent |
| 3.6 | Build and Test | Construction | aidlc-quality-agent | inline |
| 4.1 | Deployment Pipeline | Operation | aidlc-pipeline-deploy-agent | inline |
| 4.3 | Deployment Execution | Operation | aidlc-pipeline-deploy-agent + aidlc-developer-agent | inline |

### Initialization（stage 0.1-0.3）— 自動で進行

3 つの Initialization stage は、ユーザーの操作なしで、1 回の決定的なツール呼び出し（`aidlc-utility intent-create`）として 1 秒を大きく下回る時間で実行されます。

- **0.1 Workspace Scaffold** - 最初の intent を自動作成し、その record dir を `aidlc/spaces/<space>/intents/<YYMMDD>-<label>/`（以下では `<record>/` と表記）に作ります。`<YYMMDD>` は record が時系列に並ぶようにする短い UTC 日付の接頭辞で、`<label>` は依頼の要点を conductor が短い kebab-case で表したものです。正式な id は `intents.json` のレジストリ行が持つ UUIDv7 です
- **0.2 Workspace Detection** — ルールベースのスキャンが、Java 17、Spring Boot 3.2、Maven、brownfield プロジェクトであることを特定します
- **0.3 State Init** — scope `bugfix`、depth `Minimal`、実行対象に指定したドメイン stage で `aidlc-state.md` を初期化します

> Setting up the bugfix workflow for this: 6 stages, 6 approval gates.（この依頼向けに bugfix の workflow を準備します: 6 stage、承認ゲート 6 つ）

### Stage 2.1 — Reverse Engineering

2 段の pipeline がコードベースをスキャンします。まず aidlc-developer-agent がコードをスキャンし、次に aidlc-architect-agent が統合して成果物を書きます。このリポジトリの永続的な成果物 9 点を `aidlc/spaces/default/codekb/user-service/` に作ります。

| 成果物 | 内容 |
|----------|----------|
| `business-overview.md` | ユーザーサービス — プロフィール、設定、認証トークン |
| `architecture.md` | Spring Boot のモノリス、3 層設計 |
| `code-structure.md` | 6 パッケージ: controller、service、model、repository、serializer、config |
| `api-documentation.md` | `/api/v1/users/` 配下の REST エンドポイント 8 個 |
| `component-inventory.md` | controller、service、repository、serializer の一覧 |
| `technology-stack.md` | Java 17、Spring Boot 3.2、PostgreSQL 15、Jackson 2.15 |
| `dependencies.md` | Maven の依存ツリー、サードパーティライブラリ、バージョン制約 |
| `code-quality-assessment.md` | テストカバレッジ 62%、基本的な CI |
| `reverse-engineering-timestamp.md` | スキャンの実行日時と、対象のコミット |

**承認ゲート:**

```
Reverse Engineering complete. How would you like to proceed?
- Approve        -> Continue to Requirements Analysis
- Request Changes -> Provide revision feedback
```

あなたは **Approve** を選びます。

### Stage 2.3 — Requirements Analysis

aidlc-product-agent の persona が読み込まれ、確認のための質問を `<record>/inception/requirements-analysis/requirements-analysis-questions.md` に作ります。

```markdown
## Q1. [Product owner] Bug Severity Classification
How severe is this bug for your users?
A. Critical — causes data loss or security exposure
B. High — blocks a core workflow for affected users
C. Medium — degraded experience but workaround exists
D. Low — cosmetic or minor inconvenience
X. Other (please specify)

[Answer]:
```

conductor が回答方法を提示します。

```
How would you like to answer these questions?
- Guide me        -> Walk through each question interactively
- I'll edit the file -> Fill in answers directly
- Chat            -> Discuss freely
```

あなたは **Guide me** を選び、次のように回答します: Q1 = High、Q2 = Username をフォールバックにする、Q3 = null を適切に処理する（マイグレーションなし）。

conductor は、機能要件 3 件（null の処理、serializer の修正、フォールバックのロジック）と非機能要件 1 件（応答時間の劣化がないこと）を含む `requirements.md` を生成します。

**承認ゲート:** あなたは **Approve** を選びます。

### Stage 3.5 — Code Generation

conductor はコード生成の plan を作り、aidlc-developer-agent の subagent に委任します。

**Plan:**
1. `ProfileSerializer.serialize()` を修正し、null の `display_name` を処理する
2. null と非 null のケースの単体テストを追加する
3. `ProfileService.getProfile()` の防御的チェックを修正する
4. API エンドポイントの結合テストを追加する

あなたは plan を承認します。subagent が 4 つの手順をすべて実装します。

- **変更**: `ProfileSerializer.java`（username をフォールバックにした null セーフ化）
- **変更**: `ProfileService.java`（防御的な null 処理）
- **作成**: `ProfileSerializerTest.java`（単体テスト 2 件）
- **作成**: `ProfileControllerIntegrationTest.java`（結合テスト 2 件）

**承認ゲート:** あなたは **Approve** を選びます。

### Stage 3.6 — Build and Test

aidlc-quality-agent がビルドとテストを実行します。

```
mvn clean compile        # BUILD SUCCESS
mvn test                 # 89 tests, 0 failures
mvn verify               # Integration tests pass
```

結果は `<record>/construction/build-and-test/test-results.md` に記録されます: テスト 89 件が成功、失敗 0 件、カバレッジは 62% から 64% に上昇。

**承認ゲート:** あなたは **Approve** を選びます。

### Stage 4.1 と 4.3 — デプロイ

Deployment Pipeline は既存の配信設定を調べ、デプロイ戦略、CD 設定、
ロールバック手順書を記録します。このバグ修正は既存の対象環境を使うため、
Environment Provisioning はスキップされたままです。

承認後、Deployment Execution はテスト済みの成果物をその pipeline でデプロイし、
スモークテストとヘルスチェックを実行して、デプロイログを記録します。
最後の gate を承認すると、workflow が完了します。

### 完了後の状態

```
aidlc/spaces/default/
  codekb/
    user-service/             # 9 space-level RE artifacts
  intents/260624-null-display-fix/
    aidlc-state.md            # All 9 stages marked [x]
    audit/                    # Full decision trail (per-clone shards)
    inception/
      requirements-analysis/ # requirements.md + questions
    construction/
      code-generation/       # plan + summary
      build-and-test/        # instructions + test results
    operation/
      deployment-pipeline/   # CD config + strategy + rollback runbook
      deployment-execution/  # deployment log + smoke tests + health checks
```

ワークスペースルートのアプリケーションコード:
- `ProfileSerializer.java`（変更）
- `ProfileService.java`（変更）
- `ProfileSerializerTest.java`（作成）
- `ProfileControllerIntegrationTest.java`（作成）

### 主な観察点

1. **すべてのドメイン stage に承認ゲート** — 各判断はあなたが握る
2. **Minimal depth** — 簡潔で的を絞った成果物。修正内容を定めるのに必要な質問だけ
3. **subagent への委任** — 重い作業（RE、コード生成）はサブプロセスで実行され、あなたは承認する
4. **完全な監査証跡** — すべての判断が ISO タイムスタンプ付きで記録される
5. **セッションの再開** — どの時点で中断しても、`/aidlc` が進行中の状態を検出する

---

## 機能追加のウォークスルー

この例では、タスク管理アプリケーション向けの通知サービスを構築します。**feature** scope は、Standard の depth で 33 の stage すべてを実行します。このウォークスルーでは、全 phase の主な stage を取り上げます。collaborators を有効にして実行しているため（`/aidlc --collaborators on`）、下の Inception の ensemble には全メンバーが現れます。feature scope は出荷時点で collaborators が無効で、その場合これらの stage は lead agent だけで実行されます。

### 呼び出し

```
/aidlc feature
```

> **What would you like to build?**（何を作りますか）

> A notification service for our task management app. Users should receive in-app notifications and optional email digests when tasks are assigned, due dates approach, or comments are posted. Support notification preferences per user.
>
> （意味: タスク管理アプリ向けの通知サービスです。タスクが割り当てられたとき、期日が近づいたとき、コメントが投稿されたときに、ユーザーはアプリ内通知と、任意でメールダイジェストを受け取ります。ユーザーごとの通知設定に対応してください。）

### Initialization（stage 0.1-0.3）— 自動で進行

3 つの Initialization stage は、`aidlc-utility intent-create` の中で自動実行されます。Workspace Detection は次を特定します: TypeScript、Node.js 20、Express、PostgreSQL、既存のタスクサービスとユーザーサービスを持つ brownfield プロジェクト。

> Setting up the feature workflow for this: 30 stages, 30 approval gates, 5 stages repeat per unit of work in Construction.（この依頼向けに feature の workflow を準備します: 30 stage、承認ゲート 30、Construction では 5 stage が unit of work ごとに繰り返されます）

### Ideation Phase（stage 1.1-1.7）

**Stage 1.1 — Intent Capture**（aidlc-product-agent）

aidlc-product-agent は、まず利用してよい情報源の全体を
`intent-capture-questions.md` に記録し、次に課題、対象ユーザー、
ステークホルダー、意思決定の権限、コミュニケーションの必要性、scope について尋ねます。

```markdown
## Sources

- [desc] Initial description: "A notification service for our task management app..."
- [scope] Workflow-selected scope: `feature`.

## Q1. [Product owner] Which notification channels are in scope?
A. In-app only
B. In-app + email
C. In-app + email + push
D. In-app + email + push + SMS
X. Other

[Answer]: B. In-app + email
```

できあがる成果物では、各主張がその登録簿か確認済みの回答に
結び付けられます。

```markdown
## Target Customer

Task-management users receiving assignment, due-date, or comment events. [desc]

## Notification Channels

In-app notifications and optional email digests are in scope. [Q1]

## Assumptions & Open Questions

None.
```

ステークホルダーマップは、同じタグを `Source` 列で使います。裏付けのない
内容は追加の質問になるか、`## Assumptions & Open
Questions` の下に残ります。残した前提にはあなたの明示的な承諾が必要で、
前提というラベルが付いたままになります。その後、aidlc-product-lead-agent が
通常の承認ゲートの前に、情報源に基づいているかをレビューします。

**Stage 1.4 — Scope Definition**（aidlc-product-agent）

scope の境界を定めます: 対象内（3 種類のトリガー、ユーザー設定、メールダイジェスト）、対象外（プッシュ通知、SMS、リアルタイムの WebSocket）。`scope-document.md` と、優先順位を付けた項目を持つ `intent-backlog.md` を作ります。

**Stage 1.7 — Approval & Handoff**（aidlc-delivery-agent）

Ideation の全出力を集約した initiative brief をまとめます。phase 境界の検証で、intent から scope へのトレーサビリティを確認します。

> Progress: 7 of 30 stages done. Next: Reverse Engineering.（進捗: 30 中 7 stage 完了。次: Reverse Engineering）

### Inception Phase（stage 2.1-2.9）

**Stage 2.1 — Reverse Engineering**（pipeline）

既存のコードベースを 2 段でスキャンします。9 つの成果物をリポジトリの space レベルのストア `aidlc/spaces/<active-space>/codekb/<repo>/` に書き込み、通知サービスが連携しなければならない既存のサービス構成、データベーススキーマ、API のパターンを特定します。

**Stage 2.2 — Practices Discovery**（aidlc-pipeline-deploy-agent）

これは subagent によるハブアンドスポーク型の stage です。aidlc-pipeline-deploy-agent が Reverse Engineering の証拠から草案を作り、次に aidlc-quality-agent、aidlc-developer-agent、aidlc-devsecops-agent が、互いの寄稿を見ないまま、その草案を並行して点検します。人へのインタビューで証拠の欠落と方針の判断を解消し、その後 lead が 3 つの寄稿すべてを `team-practices.md`、`discovered-rules.md`、`evidence.md` に統合します。gate は **Approve** / **Request Changes** を提示します。Approve の後、`practices-promote` が `aidlc/spaces/<active-space>/memory/team.md` と `project.md` を書き込み、続いて、確定のタイムスタンプとそれに対応する `PRACTICES_AFFIRMED` の受領記録をアトミックに記録します。それが済んで初めて、conductor は stage を承認済みと報告します。昇格がない、古い、または失敗した場合、gate は開いたままで、stage は未完了です。

**Stage 2.3 — Requirements Analysis**（aidlc-product-agent）

機能要件 12 件（通知トリガー、設定の CRUD、メールの描画、ダイジェストのスケジューリング）と非機能要件 5 件（配信遅延 < 5s、メールの再試行、設定の保存）を作ります。質問はエッジケースを掘り下げます: メール配信が失敗したらどうするか。ダイジェストはどの頻度で実行すべきか。

**Stage 2.4 — User Stories**（mob）

まず aidlc-product-agent がペルソナとストーリーの草案を作ります。次に aidlc-design-agent、aidlc-developer-agent、aidlc-quality-agent が、互いを見ない協力者としてその草案を点検し、それぞれ身元を示した寄稿ファイルを書きます。lead の aidlc-product-agent が 3 つの寄稿すべてを `personas.md` と `stories.md` に統合してから、**Approve** / **Request Changes** の gate を提示します。

**Stage 2.6 — Domain Design**（aidlc-architect-agent）

aidlc-architect-agent が通知サービスのアーキテクチャを設計します。

- **コンポーネント**: NotificationService、PreferenceService、EmailRenderer、DigestScheduler。それぞれに振る舞い、依存先と依存元、所有するエンティティがある
- **エンティティの所有**: NotificationService は Notification + NotificationEvent を所有し、PreferenceService は Preference を所有する
- **根拠**: （ポーリングではなく）イベント駆動のトリガーパターン、（直接送信ではなく）メールキューに SQS を使うことを、Rationale セクションに記録する

統合した `components.md`（フェンスで囲んだ `yaml` のカタログ + mermaid 図、概要・所有・根拠の表）と `decisions.md`（ADR ログ）を作ります。

**Stage 2.7 — Units Generation**（aidlc-architect-agent）

3 つの unit of work に分解します。

1. **notification-core** — イベントハンドラ、通知の保存、アプリ内配信
2. **notification-preferences** — 設定の CRUD API、デフォルト設定
3. **notification-email** — メールの描画、SQS 連携、ダイジェストのスケジューラ

`unit-of-work.md` と `unit-of-work-dependency.md` を作ります: 最初に notification-core、次に notification-preferences、その次が notification-email です。notification-email の設定の参照は preferences の API に依存します。

**Stage 2.8 — Contract Design**（aidlc-architect-agent）

システムが連携し合う 3 つの Unit に分かれるため、Contract Design は Unit 間の境界を正式に定めます: notification-core が呼び出し元に公開する内部イベントの契約と、notification-email が notification-preferences から利用する設定参照の契約です。`contract-summary.md`（境界ごとに 1 行で、それぞれにインラインの仕様ブロックがある）を作ります。

**Stage 2.9 — Delivery Planning**（aidlc-delivery-agent）

Delivery Planning は、notification-core を最初の統合スライスと特定します: イベントが、通知データの保存とアプリ内配信まで届かなければなりません。後続の配信グループには preferences と email が含まれ、実際の順序はそれらの依存関係に従います。Bolt ごとの DoD は `bolt-plan.md` に、根拠は `risk-and-sequencing-rationale.md` に、SES/SQS の依存は `external-dependency-map.md` に記録されます。engine は 2.7 の DAG と、記録された反復順の選択に従います。phase 境界の検証で、要件からアーキテクチャへの整合を確認します。

この例のプロジェクトチェックは `bun run verify:notifications` です。イベントを
投入し、保存とアプリ内配信を検証します。conductor は提案するコマンドを
ファイル書き込みツールで `<record>/verification-command.txt` に書き、
検証コマンドの決定を開きます。`decision` ツールの JSON 出力にある正規の
`command` 全体を、質問内のコードスパンにそのまま書き写します:
"Use this command to verify each completed Unit?
`bun run verify:notifications`"（完了した各 Unit をこのコマンドで検証しますか）。コマンドが省略されることはなく、人は
`<record>/verification-command.txt` を開くこともできます。正規のコマンドは、
空白でない 1 行で、1024 文字以内でなければなりません。制御文字と、
表示を偽装する文字（ゼロ幅文字や双方向制御を含む Unicode の書式文字、
行区切りと段落区切り、ノーブレークスペース U+00A0）は拒否されます。
あなたは **Approve** を選びます（そのチャット、またはそれが最後に尋ねられた
質問である間は新しいチャットでもかまいません）。その回答がそのまま記録されて
初めて、型付きの setter がこのコマンドを intent の checkpoint 用に承認します。

> Progress: 16 of 30 stages done. Next: Functional Design.（進捗: 30 中 16 stage 完了。次: Functional Design）

### Construction Phase（stage 3.1-3.7）

ソースを生成するこの新規の単独 workflow は、**unit-major で直列の
checkpoint がデフォルト** の条件に当てはまります。2.9 の Bolt plan は計画の内容として残り、
engine は `unit-of-work-dependency.md` の Unit を順にたどります。

**最初の Unit: notification-core — 動作する統合スライス**

conductor は、後続の Unit を始める前に、notification-core を該当する設計 stage と
Code Generation まで進めます。Functional Design は Notification と
NotificationEvent のエンティティ、重複排除、レート制限を扱います。
NFR とインフラの作業は、該当する範囲で最初のスライスを扱います。あなたは
要約を確認し、生成の前にその Code Generation の plan を承認します。続いてこの Unit は
イベントハンドラ、通知リポジトリ、アプリ内配信エンドポイントを作ります。
この例では、ソースファイル 3 つとテストファイル 4 つです。

必要なレビューと完了の受領記録がそろった後、conductor は記録されたコマンドを
検証を通して実行します。

```bash
aidlc engine bolt checkpoint --action verify --unit "notification-core" --kind skeleton
```

時間のかかるプロジェクトチェックでは、`--action verify` に `--timeout-ms 3600000`
（1 時間）を追加します。デフォルトは 30 分で、値は 2,147,483,647 ミリ秒以下の
正の整数でなければなりません。タイムアウトすると、所有するプロセス
グループ/ツリーを終了させて検証失敗を記録し、終了を確認できない場合は
後始末が不完全であることを報告します。[timeout contract](../../docs/reference/12-state-machine.md#construction-checkpoint-verification-timeout) を参照してください。

`verify` が `verified: true` を報告し、現在の checkpoint が `ready: true` に
なって初めて、conductor はセッションに紐づいた承認の質問を開きます。

```bash
aidlc engine bolt checkpoint --action ask --unit "notification-core" --kind skeleton
```

"Verified with `bun run verify:notifications` (exit 0). Approve this
completed notification-core?"（`bun run verify:notifications` で検証済み（終了コード 0）。完了した notification-core を承認しますか）を **Approve** / **Request Changes** とともに提示して待ちます。
コードスパンには、要約ではなく記録されたコマンド全体が表示されます。あなたは
**Approve** を選びます。承認を許可するのは、この checkpoint の質問に対する
その返答そのものだけで、そのチャットでも、それが最後に尋ねられた質問である間の
新しいチャットでもかまいません。
無関係な返答、agent 自身の言葉、別の質問への返答では
許可されません。conductor は、あなたが回答したチャットで実際の選択を記録し、
あなたが選んでいない `--user-input` を渡すことはありません。

```bash
aidlc engine bolt checkpoint --action approve --unit "notification-core" --kind skeleton --user-input 'Approve'
```

先の Functional Design のレビューだけでは、統合が動くことは立証できず、
その回答でこの checkpoint を承認することもできません。
`verify` を再実行すると、この intent の未回答の checkpoint の質問と取得済みの返答は、
どのセッションのものでも取り下げられます。コマンドと成果物が変わっていなくても、
conductor は再検証して `verified: true` の後にもう一度尋ねる必要があります。swarm の
batch では `finalize` にも同じルールが適用されます: 検証し直してソースを取り込んだ後、
`ready: true` を確認してから改めて尋ねます。

自律性の選択がまだ記録されていない場合、workflow は次を提示します。

```
How should I continue building the remaining work?
  ▸ Continue automatically
  ▸ Review each checkpoint
```

あなたは **Continue automatically** を選びます。conductor は `autonomous` を記録して
直列に続行します。この承認方法の選択は、swarm 実行を有効にするものではありません。

**残りの Unit: notification-preferences、次に notification-email**

各 Unit は、次の Unit が始まる前に、自分に該当する設計 stage、有効な場合の要約の
確認、Plan Approval、コード、チェック、レビューを経ます。

- **notification-preferences** — Preference エンティティ、デフォルト値、チャネルの切り替え、CRUD API、リポジトリ、バリデーション。ソースファイル 2 つとテストファイル 3 つ。
- **notification-email** — 配信ルール、レンダラー、SQS コンシューマー、承認済みの設定参照の契約を使うダイジェストの cron ジョブ。ソースファイル 4 つとテストファイル 5 つ。

conductor は、記録されたあなたの許可に基づき、検証済みの通常の Unit checkpoint を、
`ask` も `--user-input` も使わずに自動承認できます。Plan Approval と検証コマンドの選択は
引き続きあなたを待ちます。
`directive.ceremony.summary_confirmation === "on"` の場合の要約の確認も同様です。すべての
Unit が承認されると、完了のみを扱う stage の directive が記録を整合させ、
stage 本体やレビュアーの作業を繰り返すことはありません。

**失敗した場合の例。** SES のモックを構築できず notification-email のチェックが
失敗すると、workflow は停止して失敗の内容を説明します。
すでに完了した preferences の Unit は完了のままです。修正の plan の承認が必要な場合、
それは引き続き人の判断です。自動完了の許可が、失敗したチェックの検証として
扱われることはありません。

**Stage 3.6 — Build and Test**（aidlc-quality-agent、全 Unit の後に 1 回実行）

ビルド手順を生成し、3 つの Unit 全体のテストスイートを実行します: テスト 47 件が成功、失敗 0 件、カバレッジ 78%。

**Stage 3.7 — CI Pipeline**（aidlc-pipeline-deploy-agent）

lint、ビルド、テスト、セキュリティスキャンの各ステージを持つ CI パイプラインを設定します。品質ゲート: カバレッジ 75% 以上、重大な脆弱性なし。

> Progress: 23 of 30 stages done. Next: Deployment Pipeline.（進捗: 30 中 23 stage 完了。次: Deployment Pipeline）

### Operation Phase（stage 4.1-4.7）

**Stage 4.1 — Deployment Pipeline** — ヘルスチェックのゲートを備えた blue-green デプロイ戦略

**Stage 4.2 — Environment Provisioning** — SQS キュー、SES の設定、通知保存用の DynamoDB テーブル

**Stage 4.4 — Observability Setup** — 通知の配信遅延、メールの送信レート、デッドレターキューの滞留数の CloudWatch ダッシュボード。配信失敗のアラーム。

**Stage 4.7 — Feedback & Optimization** — SLO の目標（アプリ内配信 99.9%、30 秒以内のメール配信 99%）、コスト分析、フィードバックループの文書。

### bugfix との主な違い

| 観点 | Bugfix | Feature |
|--------|--------|---------|
| 実行する stage | 9 | 33 |
| Depth | Minimal | Standard |
| Phase | Initialization + Inception + Construction + Operation | 5 つすべて |
| Unit of work | Unit の DAG なし。stage レベルの作業 | 3 |
| Construction の進め方 | 既存の stage レベルの流れ | 新しい unit-major の直列 checkpoint の流れ（2.9 は引き続き配信グループを計画する） |
| 条件付き stage | ほとんどをスキップ | ほとんどを実行 |
| 承認ゲート | 通常の stage 承認 | 検証済みの skeleton checkpoint を人が承認。以降の完了は記録された選択に従う。Plan Approval、検証コマンドの選択、要約は引き続き人が判断 |

---

## 次のステップ

- [Scopes, Depth, and Test Strategy](05-scopes-and-depth.md) — scope がどの stage を実行するかを決める仕組み
- [How a Stage Runs](04-phases-and-stages.md) — stage protocol の詳細
- [Agents](06-agents.md) — agent の persona と責務
- [Artifacts Reference](14-artifacts-reference.md) — 成果物の完全なディレクトリツリー
