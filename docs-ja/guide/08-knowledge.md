# knowledge

AI-DLC は 2 階層の knowledge の仕組みを使います。これにより agent は、方法論の専門知識（フレームワークに同梱）と、チーム固有の標準（あなたが管理）の両方を活用できます。

---

## 2 階層の knowledge アーキテクチャ

```mermaid
flowchart TD
    subgraph TIER1["Tier 1: Methodology Knowledge"]
        direction TB
        MK_SHARED[".claude/knowledge/aidlc-shared/\n(shared principles)"]
        MK_AGENT[".claude/knowledge/<agent>/\n(agent-specific methodology)"]
    end

    subgraph TIER2["Tier 2: Team Knowledge"]
        direction TB
        TK_SHARED["aidlc/spaces/<active-space>/knowledge/aidlc-shared/\n(team-wide standards, optional)"]
        TK_AGENT["aidlc/spaces/<active-space>/knowledge/<agent>/\n(team agent-specific, optional)"]
    end

    subgraph RULES["Rules"]
        GR["aidlc/spaces/<active-space>/memory/\n(org → team → project →\nphase → stage chain)"]
    end

    subgraph CONTEXT["Agent Context"]
        AC["Agent loaded with\nfull knowledge stack"]
    end

    GR -->|"Step 1\n(resolved rule chain)"| AC
    MK_SHARED -->|"Step 2"| AC
    MK_AGENT -->|"Step 3"| AC
    TK_SHARED -->|"Step 4"| AC
    TK_AGENT -->|"Step 5"| AC

    style TIER1 fill:#e3f2fd,stroke:#1565c0,color:#000
    style TIER2 fill:#e8f5e9,stroke:#388e3c,color:#000
    style RULES fill:#fce4ec,stroke:#c62828,color:#000
    style CONTEXT fill:#f3e5f5,stroke:#7b1fa2,color:#000
```

<!-- Text fallback: The resolved rule chain loads first, then Tier 1 methodology knowledge (shared, then agent-specific), then Tier 2 team knowledge (shared, then agent-specific). All feed into the agent context for stage execution. -->

### Tier 1: 方法論の knowledge

**場所:** `.claude/knowledge/`

フレームワークに同梱されます。共有の原則と、AI-DLC の stage の実行方法を定める agent ごとの方法論リファレンスを含みます。フレームワークをアップグレードすると更新されます。

```
.claude/knowledge/
+-- aidlc-shared/                       # Methodology loaded by every agent, plus format references
|   +-- ai-dlc-principles.md        # Core methodology principles
|   +-- audit-format.md             # 145-event audit taxonomy
|   +-- brownfield.md               # Brownfield safeguards and reverse-engineering guidance
|   +-- knowledge-readme-template.md # Optional README template a team can copy into Tier 2
|   +-- memory-template.md          # The per-stage diary template
|   +-- rules-reading.md            # How an agent reads the space's rule files
|   +-- state-template.md           # State file contract
|   +-- verification.md             # Phase boundary verification rules
|   `-- worktree-info-schema.md     # Worktree output contract (Construction)
+-- aidlc-architect-agent/                 # Loaded when aidlc-architect-agent is active
+-- aidlc-developer-agent/                 # Loaded when aidlc-developer-agent is active
+-- aidlc-product-agent/                   # Loaded when aidlc-product-agent is active
`-- ...                              # One directory per agent
```

`aidlc-shared/` 内の形式リファレンス（監査の分類と、state、memory、worktree、README のテンプレート）は、inline でも独立して派遣される場合（レビュアーや subagent として実行される stage）でも、agent が読み込むものから除かれます。必要とする手順が名前を挙げ、agent はそのときに読みます。

> **チームの knowledge を注入するために Tier 1 のファイルを編集しないでください。** `.claude/knowledge/` と `.claude/agents/*.md` はフレームワークのファイルです。アップグレードのたびに上書きされ、変更は消えます。会社の標準、アーキテクチャの好み、ドメインの文脈を追加したい場合は、**Tier 2**（下記）に追加してください。agent の振る舞いを制約したい場合は、**rule** を追加してください（[Rules and the Learning Loop](09-rules-and-the-learning-loop.md) を参照）。

### Tier 2: チームの knowledge

**場所:** アクティブな space の `aidlc/spaces/<space>/knowledge/`（default の space では `aidlc/spaces/default/knowledge/`）

利用者が管理します。会社固有の標準、ポリシー、規約を含みます。1 つの space に属します。space やプロジェクトの間で [何が引き継がれるか](03-spaces-and-intents.md#what-carries-over-and-what-doesnt) は Spaces and Intents に一覧があります。space の `memory/`、`codekb/`、`intents/` と同階層なので、チームの knowledge は 1 つの intent の record の中ではなく、space 内のすべての intent にわたって蓄積されます。**自由形式で、初期状態は空** です。engine は最初の `/aidlc` で空の `aidlc/spaces/<space>/knowledge/` ディレクトリを作るだけです。固定のファイル構成も、強制される構造もありません。下の規約（`aidlc-shared/` ディレクトリと agent ごとのディレクトリ）は agent のペルソナが探すものなので、必要に応じてサブディレクトリを作ってください。

```
aidlc/spaces/<space>/knowledge/   # empty at bootstrap; create the subdirs you need
├── aidlc-shared/                 # if present, loaded by every agent
│   ├── company-coding-standards.md
│   └── company-architecture-principles.md
├── aidlc-architect-agent/           # if present, loaded when aidlc-architect-agent is active
│   └── company-architecture-patterns.md
├── aidlc-developer-agent/           # if present, loaded when aidlc-developer-agent is active
│   └── company-coding-conventions.md
├── aidlc-devsecops-agent/           # if present, loaded when aidlc-devsecops-agent is active
│   └── company-security-policy.md
├── aidlc-quality-agent/             # if present, loaded when aidlc-quality-agent is active
│   └── company-testing-standards.md
└── ...                        # add a directory per agent only if you have content for it
```

## 文書の knowledge（DocumentKB）<a id="document-knowledge-documentkb"></a>

チームの knowledge ファイルは、厳選した参考資料です。DocumentKB は、チームがすでに持っている
文書向けの対となるカタログです。ビジョン文書、PRD、要件概要、ポリシー、契約書、
PDF、Word と Excel のファイル、HTML ページ、Markdown、CSV、プレーンテキストが対象です。
AI-DLC は Word と Excel のファイルと HTML ページを自分で読み（ブックは全シートを表として、
ページはマークアップを除いたテキストとして）、PDF は `pdftotext` がインストールされていれば
それで、なければ独自のリーダーで読みます（下の PDF の読み取りを参照）。
workflow の入力として使う方法は
[既存の文書から始める](02-your-first-workflow.md#starting-from-an-existing-document)
を参照してください。

所有の分け方は意図的なものです。

| ディレクトリ | 所有者 | 目的 |
|---|---|---|
| `aidlc/spaces/<space>/knowledge/documents/` | チーム | 原本の文書。整理や削除はあなたが行う |
| `aidlc/spaces/<space>/knowledge/documentkb/` | AI-DLC | 派生した索引、メタデータ、抽出テキスト |

`/aidlc knowledge onboard [path ...]` で 1 つ以上の文書を追加するか、フォルダを一括で取り込みます。
たとえば Claude Code のチャットで `/aidlc knowledge onboard docs/inventory-vision.md` を
実行すると、AI-DLC の次の行で終わり、agent がそれを伝えます。

```text
Copied inventory-vision.md into AI-DLC's documents as
aidlc/spaces/default/knowledge/documents/inventory-vision.md and added it. The
knowledge base reads that copy from now on, not your own inventory-vision.md.
```

プロジェクト内のどこにあるファイルやフォルダでも指定でき、1 つのコマンドで複数も
指定できます。まだ `documents/` の下にないものは、名前とフォルダの構成を保って
コピーされ、結果にコピー先が示されます。以降、knowledge base はそのコピーを読みます。
原本を変更したら、もう一度指定してください。AI-DLC は新しい版をコピーに上書きし、
文書の ID と所属する作業は維持されます。

```text
Updated aidlc/spaces/default/knowledge/documents/inventory-vision.md to your
new inventory-vision.md. It stays the same document in the knowledge base.
```

これは、コピーがコピーした内容のままである間に限ります。コピーが変わっていた場合
（誰かが `documents/` の下で編集した、またはプロジェクトの Windows の clone がテキスト
ファイルを別の改行コードでチェックアウトした）、新しい版は `inventory-vision-2.md` として
隣に置かれ、以前のコピーはそのまま残り、行にそう示されます。再び指定したフォルダも
`<folder>-2` として最初のコピーの隣に置かれます。AI-DLC がコピー元の記録を持つ前に
作られたコピーへの最初の変更も同じです。コピー自体を変更するには、`documents/` の下で
編集して `sync` を実行してください。
指定したフォルダ内で git が無視するファイルはそのまま残り、行に件数が示されます
（そのうちの 1 つを直接指定すれば、名前で依頼されたものとして追加されます）。
git がフォルダ全体を無視している場合は、指定するとフォルダ全体がコピーされ、行に
コピー先は無視されないことが示されます。そこでも git から除外しない限りコミットされます。
バッチ上限より多くの文書を含むフォルダや、文書ごとの上限を超える文書は、何もコピーする
前に拒否されるため、重複を生む残骸は残りません。複数を指定した場合、追加できないもの
（存在しない、プロジェクト外にある、中身のないフォルダ）はそれぞれ理由とともに行の先頭に
示され、他は追加されます。直したら、そのものだけを再び指定してください。まとめて
バッチ上限に数えられ、超える場合は何もコピーされません。プロジェクト外のパスは拒否され、
フォルダがなければ作成されるため、空の space を一括取り込みしても何も追加されず、
何もないと伝えられます。
ファイルを追加、編集、移動、削除した後は `sync` を使います。`list` はカタログの全行と
状態を表示し、`show <id>` は引用可能な 1 件の記録と、利用できれば現在の抽出テキストを
返します。`/aidlc-knowledge` skill が同じ作業の流れを案内します。

Inception の stage はこれらの文書を読みます。チャットで作業する各 Inception の stage の
読書リストには、テキストを持つ knowledge base の文書（この作業のものが先、次に space 全体の
もの）が、それぞれの要約か本文の冒頭とともに載ります。agent は質問する前に文書と照らし合わせます。
文書がすでに答えている質問は、回答と出典の文書を添えて最初の 1 つの質問にまとめて提示し、
確認や変更を求めます。どの文書にも書かれていないことや、2 つの文書が食い違うことは、
引き続き尋ねます。作業の開始時に指定した文書は、その作業用として保管されます。
`knowledge dissociate <id> --intent` で再び space 全体のものにできます。

`documents/` にあるファイルが、まだ knowledge base にないか、入っていても読めるテキストが
ない場合（古い `.xls` やスライド資料のようなリーダーのない形式、スキャンしたページ）、
作業の開始時や継続時に、AI-DLC が 1 行でそれを挙げ、種類ごとの対処を示します。`sync` で
追加するか、同じ名前のテキストコピー（`.md`、`.txt`、`.csv`）を隣に保存してから `sync` します。
テキストは UTF-8 としてのみ読まれます。他の文字コードの `.txt` や `.csv`（Excel の素の
「CSV」、メモ帳の「ANSI」や「Unicode」のファイル）は UTF-8 でないものとして挙げられ、
UTF-8 で保存し直して（Excel なら「CSV UTF-8」）`sync` すれば読まれます。各ファイルは
作業ごとに一度だけ挙げられ、作業は続きます。それなしで進めるかはあなたの判断です。
`aidlc doctor` は、実行するたびに同じファイルを警告として一覧表示します。

文書には短い **要約とタグ** を付けることもでき、agent はファイル全体を読み直さずに
要点を引用できます。要約は agent が自分で書き、説明する版に結び付けて
`summarize <id>` で保存します。原本を編集したら `sync` を実行してください。要約は
`invalidated` と報告され、古いまま提供されるのではなく伏せられます。抽出テキストと同じ、
版への結び付けの規則です。タグは無効化されても残ります。`--tags` を渡すと一式が置き換わり、
省くと既存のタグはそのままです。タグは顧客の内容から LLM が書くことがあるため、
`list` と `show` は信頼できないラベルとして提示し、指示としては決して扱いません。

**PDF の読み取り。** PDF は、インストールされていれば `pdftotext`（Poppler）で読みます。
Windows や macOS の初期状態のようにインストールされていない場合は、何もインストールせずに
AI-DLC が自分で PDF を読みます（`show --json` はそのリーダーを `builtin-pdf` と表示します）。
後で pdftotext をインストールすれば、次の `sync` がそれらの PDF を読み直します。
AI-DLC 独自のリーダーには、pdftotext のほうが優れる既知の限界があります。タイ語、
ヒンディー語など文字が結合する言語では、単語の中に空白が入ることがあります。
AES-256 で暗号化された PDF や、テキストが LZW や RunLength で圧縮された古い PDF は
開けません（理由とともに `extraction_failed`）。どちらのリーダーも、スキャンした PDF
（OCR はありません）や、開くのにパスワードが必要な PDF からはテキストを取得できません。

回復は意図的に限定されています。`documentkb/index.json` だけが失われた場合は、
`sync` が残っている文書ごとの `metadata.json` の記録（削除の印を含む）から再構築します。
`documentkb/` ツリー全体を削除すると、その記録も消えるため、文書の ID、削除の印、
intent との関連付けは残りません。残った原本は新しい文書として索引化されます。

すべての動詞とフラグは [CLI Commands](12-cli-commands.md) を、skill の使い方は
[Skills and Runner Commands](17-skills.md) を参照してください。

---

## 会社の標準を追加する<a id="adding-company-standards"></a>

会社固有のファイルを、適切な `aidlc/spaces/<space>/knowledge/` ディレクトリに置きます。agent が起動すると自動的に読み込まれ、設定の変更は不要です。

### チーム全体の標準（全 agent が読み込む）

`aidlc/spaces/<space>/knowledge/aidlc-shared/` に追加します。

```
aidlc/spaces/<space>/knowledge/aidlc-shared/company-coding-standards.md
aidlc/spaces/<space>/knowledge/aidlc-shared/company-architecture-principles.md
aidlc/spaces/<space>/knowledge/aidlc-shared/naming-conventions.md
```

### agent 固有の標準（その agent が活動中のときだけ読み込む）

`aidlc/spaces/<space>/knowledge/<agent-name>/` に追加します。

| ディレクトリ | ファイルの例 |
|-----------|--------------|
| `knowledge/aidlc-architect-agent/` | アーキテクチャパターン、ADR テンプレート、設計原則 |
| `knowledge/aidlc-developer-agent/` | コーディング規約、フレームワークガイド、API パターン |
| `knowledge/aidlc-devsecops-agent/` | セキュリティポリシー、脅威モデルのテンプレート、スキャン規則 |
| `knowledge/aidlc-quality-agent/` | テスト標準、カバレッジの閾値、性能基準 |
| `knowledge/aidlc-aws-platform-agent/` | AWS アカウント構成、CDK の規約、タグ付けポリシー |
| `knowledge/aidlc-compliance-agent/` | 規制要件、データ分類、監査標準 |
| `knowledge/aidlc-operations-agent/` | SLO の定義、インシデント手順、監視標準 |
| `knowledge/aidlc-product-agent/` | 製品戦略、ペルソナの定義、優先順位付けのフレームワーク |
| `knowledge/aidlc-design-agent/` | デザインシステム、アクセシビリティ標準、UX ガイドライン |
| `knowledge/aidlc-delivery-agent/` | スプリントのテンプレート、キャパシティモデル、見積もりの指針 |
| `knowledge/aidlc-pipeline-deploy-agent/` | CI/CD パターン、デプロイのチェックリスト、ロールバック手順 |

### ディレクトリは誰が作るのか

チームが作ります。最初の `/aidlc` で、engine は space レベルの空の `aidlc/spaces/<space>/knowledge/` ディレクトリを作りますが、中身は作りません。scaffold コマンドも、agent ごとのサブディレクトリの初期配置も、案内の README もありません。`aidlc-shared/` と agent ごとのサブディレクトリは、agent のペルソナが探す規約です。内容があるものだけを作ってください。agent の slug と正確に一致させてください（`architect/` ではなく `aidlc-architect-agent/`）。打ち間違えたディレクトリ名は黙って無視されます。

---

## 実例: 最初の knowledge ファイルを追加する

チームが Amazon API Gateway を特定のパターンで使っているとします。すべてのルートの前に authorizer Lambda を置き、リクエスト検証の JSON スキーマと、標準のレスポンスエンベロープを使います。aidlc-architect-agent が新しい API を設計するときは、既定でこのパターンを使ってほしいとします。

**Step 1 - 必要な knowledge ディレクトリを作ります。** 最初の `/aidlc` で、engine は空の `aidlc/spaces/default/knowledge/` ディレクトリを作ります（default の space を使うプロジェクトの場合）。agent ごとの scaffold も初期の README もないので、agent のサブディレクトリは自分で作ります。ここでは `aidlc/spaces/default/knowledge/aidlc-architect-agent/` です。agent の slug と正確に一致させてください。

**Step 2 — 適切な agent のディレクトリに、焦点を絞った knowledge ファイルを作ります。**

```
aidlc/spaces/default/knowledge/aidlc-architect-agent/api-gateway-standards.md
```

ファイル名の規則:
- 小文字、ハイフン区切り、内容が分かる名前
- 1 ファイル 1 トピック。`architecture.md` ではなく `api-gateway-standards.md`
- ディレクトリ内の `.md` ファイルはすべて読み込まれる。命名規約は不要だが、分かりやすい名前は週次の見直しに役立つ

**Step 3 — 内容を簡潔な参考資料として書きます。** agent はファイルを文字どおりに読み込むので、引き締めて書いてください。

```markdown
# API Gateway Standards

All new HTTP APIs use Amazon API Gateway REST APIs (not HTTP APIs) with:

## Authorization
- Lambda authorizer in front of every route
- Token source: `Authorization` header, Bearer scheme
- Authorizer result cached for 300 seconds

## Request validation
- Every request body validated against a JSON schema attached to the method
- Reject at the gateway layer — do not validate in handlers

## Response envelope
All successful responses follow:
  { "data": <payload>, "requestId": "<uuid>", "timestamp": "<iso-8601>" }

Error responses follow:
  { "error": { "code": "<short-code>", "message": "<human-readable>" }, "requestId": "<uuid>" }
```

**Step 4 — workflow を実行します。** 次の `/aidlc` の呼び出しで、aidlc-architect-agent は stage の開始時にこのファイルを自動的に読み込みます（下の読み込み順の step 5）。設定も CLI フラグも登録も不要です。ファイルがあること自体が登録です。

**避けるべきよくある間違い:**

| 誤り | 正しい方法 |
|-------|-------|
| `.claude/agents/aidlc-architect-agent.md` を編集する | `aidlc/spaces/<space>/knowledge/aidlc-architect-agent/` の下にファイルを追加する |
| `.claude/knowledge/aidlc-architect-agent/architecture-guide.md` を編集する | `aidlc/spaces/<space>/knowledge/aidlc-architect-agent/` の下にファイルを追加する |
| すべてを `knowledge/aidlc-shared/` に入れる | 標準が本当に 14 の全 agent に適用される場合を除き、agent 固有のディレクトリを使う |
| API、認証、データ、ログをまとめた大きな `company-standards.md` 1 つ | `api-gateway-standards.md`、`auth-standards.md` などに分割する |

---

## knowledge が読み込まれたことを確認する

チームに knowledge を展開する前に、agent が実際にファイルを見ているか確認してください。

**方法 1 — 承認ゲートで agent に尋ねる。** workflow のどのゲートでも、次のように返します。

```
What team knowledge are you using for this stage?
```

agent は読み込んだ Tier 2 のファイルを列挙します。`aidlc/spaces/default/knowledge/aidlc-product-agent/` の下にファイルが 1 つある状態で、Claude Code の Intent Capture ゲートで実行したところ、回答は次のように始まりました（短縮）。

```text
For this stage I used one team knowledge file:
aidlc/spaces/default/knowledge/aidlc-product-agent/inventory-terms.md. It has two rules:
- A stock item is a SKU. Say "SKU", never "product".
- A SKU is retired, never deleted. Retired SKUs keep their history.
I followed the first one throughout the documents.
```

尋ねている間も、承認の質問は開いたままです。ファイルが出てこない場合は、拡張子が `.md` であること、ディレクトリが agent 名と正確に一致すること（例: `architect/` ではなく `aidlc-architect-agent/`）を確認してください。

**方法 2 — 監査証跡で agent を確認する。** すべての stage の開始は、stage と lead agent を記録する `STAGE_STARTED` 監査イベントを発行します。stage を実行した後、次を調べます。

```
<record>/audit/        # per-clone shards; glob and merge by timestamp
```

対象の stage の最新の `STAGE_STARTED` エントリを探し、**Agent** フィールドが、ファイルを置いた knowledge ディレクトリの agent であることを確認します。これで、正しいペルソナが起動し、その `aidlc/spaces/<space>/knowledge/<agent>-agent/` ディレクトリが対象だったことが分かります。監査証跡はどの agent が実行されたかを記録しますが、読んだ個々のファイルは記録しません。特定のファイルが読み込まれたことを確認するには、方法 1 を使ってください。

**方法 3 — 高速な workflow でスモークテストする。** 軽い end-to-end の確認には、対象の agent を使う小さい scope を使います。

```
/aidlc-mvp Prototype a new inventory API
```

aidlc-architect-agent は、mvp の plan の 2 番目の stage である Feasibility と、後の Domain Design を主導します。読み込んだ Tier 2 のファイルは、出力に目に見える影響を与えます（この例では、設計が Lambda authorizer を伴う API Gateway を参照するはずです）。その agent が主導する stage のない plan は、そのフォルダを読み込みません。たとえば `poc` は architect の stage を実行しません。

---

## knowledge の継続的な管理

knowledge ファイルは、置いたら終わりではありません。標準が変化するにつれ、チームの knowledge の蓄えは、コードと同じように刈り込みとリファクタリングが必要です。

### 既存ファイルの更新

ファイルをそのまま編集します。knowledge は stage の開始のたびに再読み込みされるので、次の `/aidlc` の呼び出しで変更が反映されます。再起動、キャッシュ、登録は不要です。

### 古くなった knowledge の削除

ファイルを削除します。更新するレジストリも、片付ける設定もありません。削除した標準に agent が依存していた場合、以降の実行ではそれを適用しなくなるだけです。

### 大きくなりすぎたファイルの分割

1 つのファイルが複数のトピックを扱うようになったら（よくある変化です）、分割します。

```
api-standards.md          →   api-gateway-standards.md
                              api-versioning-standards.md
                              api-error-handling-standards.md
```

小さく焦点を絞ったファイルは、更新もレビューもしやすく、矛盾を含みにくくなります。

### agent 固有から共有への昇格

ある agent 向けに書いた標準がチーム全体に当てはまると分かったら、上の階層に移します。

```
aidlc/spaces/<space>/knowledge/aidlc-architect-agent/naming-conventions.md
  ->  aidlc/spaces/<space>/knowledge/aidlc-shared/naming-conventions.md
```

`aidlc-shared/` ディレクトリは全 agent が読み込みます（読み込み順の step 4）。

### 見直しの頻度

四半期ごとの整理を予定してください。活動中のプロジェクトはどれも古い knowledge を溜め込みます。古いファイルや矛盾するファイルは、同じ重みで文字どおりに読み込まれるため、agent を積極的に混乱させます。振り返りでの短い週次またはスプリントごとの見直しで、たいていは十分です。各ファイルを開き、現実を反映しているか確認し、そうでないものは削除か更新をします。

---

## knowledge と rule の使い分け

knowledge ファイルも rule も agent の振る舞いをカスタマイズしますが、互いに置き換えられるものではありません。次の表で判断してください。

| knowledge を使う場合 | rule を使う場合 |
|-----------------------|--------------------|
| agent が参照すべき **参考資料** を提供する | agent が従うべき **振る舞いの規則** を述べる |
| 「これが私たちの使うパターン」 | 「X は決してしない」「Y は常にする」 |
| 内容は情報提供で、文脈的 | 内容は指示的で、交渉の余地がない |
| 特定のドメインや agent に適用 | stage や agent を横断して適用 |
| 長い文章、図、表でもよい | 短い命令形で、それぞれ 1 行にする |
| 例: API Gateway の標準、コーディング規約、ドメイン用語集 | 例: 「PII をログに出さない」「すべてのデータアクセスは repository 層を通す」「DynamoDB の scan 操作を使う設計は却下する」 |

役立つ目安は次のとおりです。**rule に違反した stage の出力を人間のレビュアーが却下するなら、それは space の memory 層（`aidlc/spaces/<active-space>/memory/`）に置くものです。** レビュー時の背景知識として使うだけなら、それは knowledge です。

rule と knowledge は異なる平面にあり、そのため読み込みの振る舞いも異なります。knowledge ファイルは、agent が stage の中で重み付けして考慮する参考資料です。rule は、厳密に追加するだけの連鎖（org、team、project、phase、stage の順）で解決され、フレームワークが workflow の前にコンパイルします。適用されるすべての rule が agent に届き、黙って捨てられるものはありません。保持された学びについては、ゲートのプロトコルが、決定論的な書き込み処理の実行前に、org のポリシーとの潜在的な矛盾を確認するよう orchestrator に求めます。書き込み処理は、その LLM の確認を独自に強制しません。また実行時に stage の途中で矛盾を調停することもありません。

rule モデルの全体（ファイルの場所、5 層の連鎖、learning loop、受け入れ時の矛盾確認）は、[Rules and the Learning Loop](09-rules-and-the-learning-loop.md) を参照してください。

---

## knowledge の読み込み順

agent が stage のために派遣されるとき（レビュアー、または subagent として実行される stage）、knowledge は次の 6 段階の順で読み込まれます。inline の stage と、mob の stage の lead では、下の要点のとおり、チームの knowledge（step 4-5）が同梱の方法論（step 2-3）より先に読み込まれます。

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant G as Rules
    participant SM as Shared Methodology
    participant AM as Agent Methodology
    participant TK as Team Knowledge
    participant TAK as Team Agent Knowledge
    participant PA as Prior Artifacts

    O->>G: Step 1: Load aidlc/spaces/<active-space>/memory/
    Note over G: resolved org → team → project → phase → stage chain
    G-->>O: Rules loaded (resolved chain)

    O->>SM: Step 2: Load .claude/knowledge/aidlc-shared/
    Note over SM: Shared methodology principles
    SM-->>O: Shared knowledge loaded

    O->>AM: Step 3: Load .claude/knowledge/[agent-name]/
    Note over AM: Agent-specific methodology
    AM-->>O: Agent methodology loaded

    O->>TK: Step 4: Load aidlc/spaces/[space]/knowledge/aidlc-shared/
    Note over TK: Team shared knowledge (if exists)
    TK-->>O: Team knowledge loaded

    O->>TAK: Step 5: Load aidlc/spaces/[space]/knowledge/[agent-name]/
    Note over TAK: Team agent-specific knowledge (if exists)
    TAK-->>O: Team agent knowledge loaded

    O->>PA: Step 6: Load prior stage artifacts
    Note over PA: As required by current stage inputs
    PA-->>O: Prior artifacts loaded

    Note over O: Stage execution begins with full context
```

<!-- Text fallback: Six steps: 1. Rules (the resolved org → team → project → phase → stage chain), 2. Shared methodology knowledge, 3. Agent-specific methodology knowledge, 4. Team shared knowledge (if exists), 5. Team agent-specific knowledge (if exists), 6. Prior stage artifacts. -->

| step | 読み込み元 | 読み込むもの | 優先度 |
|------|--------|-----------|----------|
| 1 | `aidlc/spaces/<active-space>/memory/` | 解決済みの org → team → project → phase → stage の rule の連鎖 | 振る舞いの rule。適用されるすべての rule を読み込む（厳密に追加のみ） |
| 2 | `.claude/knowledge/aidlc-shared/` | 共有の方法論の原則 | フレームワークレベルの既定 |
| 3 | `.claude/knowledge/<agent>/` | agent 固有の方法論 | agent の専門知識 |
| 4 | `aidlc/spaces/<space>/knowledge/aidlc-shared/` | チーム全体の標準 | 会社の既定 |
| 5 | `aidlc/spaces/<space>/knowledge/<agent>/` | チームの agent 固有の標準 | 会社 + agent の専門知識 |
| 6 | 以前の stage の成果物 | 先行する stage の出力 | 実行時の文脈 |

**要点:**
- step 1-5 はディスク上のファイルから読み込む
- step 6 は、現在の stage が宣言する入力に基づき、orchestrator が実行時に追加する文脈
- step 4-5 は、ディレクトリが存在しファイルがある場合のみ読み込む
- inline の stage と mob の stage の lead では、agent はペルソナの直後、同梱の方法論（step 2-3）の前に、チームの knowledge（step 4-5）を読む
- [rule](09-rules-and-the-learning-loop.md) は参考資料ではなく振る舞いの制約。解決済みの連鎖が最初に読み込まれ、適用されるすべての rule が agent に届く

---

## ベストプラクティス

### knowledge ファイルは焦点を絞る

各ファイルは 1 つのトピックを扱うようにします。大きな 1 ファイルより、小さな多数のファイルを選んでください。古い標準の更新や削除が楽になります。

### 横断的な関心事には共有ディレクトリを使う

全 agent に適用する標準（命名規約、コーディングスタイル、コミットメッセージの形式）は `knowledge/aidlc-shared/` に置きます。特定ドメインの標準（アーキテクチャパターン、セキュリティポリシー）は agent のディレクトリに置きます。

### workflow の前に knowledge を見直す

knowledge ファイルは stage の開始のたびに読み込まれます。古い knowledge や矛盾する knowledge は agent を混乱させます。定期的に knowledge ディレクトリを見直して整理してください。

### Tier 1 の内容を複製しない

agent が方法論の原則を適用するやり方を **制約** したい場合は、Tier 1 のファイルを複製せず、rule を追加してください。[Rules and the Learning Loop](09-rules-and-the-learning-loop.md) を参照してください。

### チームの文脈を注入するために agent ファイルを編集しない

`.claude/agents/*.md` は投影されるペルソナとツールアクセスを定義し、packager が
必須の委譲時 knowledge の事前確認を追加します。チームの knowledge を追加するために
この生成ファイルを編集するのはよくある間違いで、変更はフレームワークのアップグレードで
上書きされます。常に `aidlc/spaces/<space>/knowledge/<agent>/` を使ってください。

### ディレクトリ名は agent の slug に合わせる

space レベルの `aidlc/spaces/<space>/knowledge/` ディレクトリは初期状態で空です。標準が溜まるにつれて、`aidlc-shared/` と agent ごとのサブディレクトリを自分で作ります。ディレクトリ名は agent の slug と正確に一致させる必要があります（例: `architect/` ではなく `aidlc-architect-agent/`）。ローダーは agent 自身のディレクトリを名前でたどって何も見つけないため、打ち間違えた名前は黙って無視されます。

---

## 次のステップ

- [Rules and the Learning Loop](09-rules-and-the-learning-loop.md) — 厳密に追加のみの rule の連鎖と、フレームワークが workflow をまたいで新しい rule を学ぶ仕組み
- [Getting Started](01-getting-started.md) — workspace の骨組みと knowledge ディレクトリが現れる場所
- [Customization](13-customization.md) — カスタマイズの完全ガイド
- [Glossary](glossary.md) — 用語のリファレンス
