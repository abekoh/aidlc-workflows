# 技術環境文書の書き方

技術環境文書は、**プロジェクトをどう構築するか** を述べます。使わなければならない
言語、フレームワーク、クラウドサービス、セキュリティルール、テストと、使っては
ならないものです。[ビジョン文書](vision-document-guide.md) の技術面の対になるもので、
Construction の stage が作業の基準にする資料です。

これがないと、設計と構築の stage は、選択のたびにあなたに尋ねるか、後で変更が
必要になるデフォルトを選びます。理由を添えた許可リストと禁止リストがあれば、
agent は推測せずに済みます。

---

## AI-DLC での置き場所

ビジョン文書は最初の依頼に入れます。技術環境文書は、すべての stage が読む場所、
つまり space のチーム knowledge に置きます。

1. `aidlc/spaces/<space>/knowledge/aidlc-shared/technical-environment.md`
   として保存します（ほかに作っていなければ、space 名は `default` です）。
   `aidlc-shared/` にあるすべての Markdown ファイルは、全 stage のコンテキストに
   含まれます。
2. すべてを `aidlc-shared/` に置きます。セキュリティ、テスト、クラウドの標準は、
   異なる agent が主導する stage が読みます（例えば Code Generation は developer
   agent として実行されます）。agent 専用のフォルダは、その agent が作業している
   間しか読まれません。agent のフォルダは、1 つの agent だけが必要とする資料に
   限って使ってください。フォルダ名は
   [Adding Company Standards](../08-knowledge.md#adding-company-standards)
   を参照してください。
3. 絶対に破ってはならない少数のルール（禁止ライブラリ、必須バージョン）は、
   `aidlc/spaces/<space>/memory/project.md` にも書きます。チームが実行するすべての
   プロジェクトに適用するなら `team.md` に書きます。memory ファイルは、すべての
   stage が適用するルールです。
   [Rules and the Learning Loop](../09-rules-and-the-learning-loop.md) を参照してください。

これは、その作業の最初の `/aidlc` より前に済ませてください。plan に Practices
Discovery が含まれる場合、Inception の早い段階で、チームの働き方を尋ねられます。
新しいプロジェクトでは、この文書にすでにある回答は手早く確認できます。

最初のリリースの要件が、承認済みのツールやデータでは満たせない場合は、
[When the vision and the technical environment disagree](vision-document-guide.md#when-the-vision-and-the-technical-environment-disagree)
を参照してください。

---

## 短縮版

```text
1. Language and version
2. Package manager
3. Web framework (if any)
4. Cloud provider and deployment model, or "local only"
5. Test framework
6. Prohibited libraries and services, as a table: prohibited | reason | use instead
7. Security basics: how users sign in, how input is validated, where secrets live
8. Example code: one short example each of a typical endpoint, function and test
```

項目 6 では、理由と代替案が重要です。それがないと、agent は禁止には従いますが、
よい代わりを判断できません。

項目 8 では、短い例が 1 つか 2 つあるだけでも、Code Generation はパターンを
自分で考え出さず、それに従えます。基本項目以外で最も役立つ追加内容です。

### 既存のコードベースでの作業の場合

```text
1. Existing stack: language, framework, database, infrastructure, with versions
2. What never changes: services, schemas, contracts, configuration no piece of work may touch
3. Prohibited patterns: libraries or approaches that conflict with the existing code
4. Security basics: how sign-in and secrets work in the existing system
5. Example code taken from the existing codebase
```

例は実際のファイルから取って、新しいコードが周囲になじむようにします。
Reverse Engineering もコードを読みますが、どのパターンを残したいのか、どれから
離れようとしているのかは判断できません。

今回の作業で追加や変更するもの、そして今回の作業に限って手を付けてはならない
ものは、
[ビジョンメモ](vision-document-guide.md#for-work-on-an-existing-codebase) に
書きます。この文書は space に残り、以降のすべての作業が読むためです。

プロジェクトが新規か既存かは、この文書ではなく、プロジェクトフォルダのコードから
判断されます。AI-DLC が既存のプロジェクトを新規と判断した場合は、依頼でそう
伝えるか、`/aidlc --project-type brownfield` で開始してください。

---

## 完全な構成

各セクションに、対象となるプロジェクトの種類を示します。新規プロジェクトは
**(New)**、既存のコードベースでの作業は **(Existing)**、両方は **(Both)** です。

### 1. Project Technical Summary (Both)

```markdown
## Project Technical Summary

- **Project name**: [Name]
- **Project type**: [New / Existing codebase]
- **Runtime environment**: [Cloud / On-premises / Hybrid]
- **Cloud provider**: [AWS / Azure / GCP / Multi-cloud / None]
- **Deployment model**: [Serverless / Containers / VMs / Hybrid]
- **Team size and key skills**: [Number, experience relevant to the choices]
```

### 2. Programming Languages (Both)

```markdown
## Programming Languages

### Required
| Language | Version | Purpose | Reason |
|----------|---------|---------|--------|
| TypeScript | 5.x | Backend services, infrastructure code | Team expertise, type safety |

### Permitted with justification
| Language | When it may be used |
|----------|---------------------|
| Go | High-throughput services where latency is critical |

### Prohibited
| Language | Reason |
|----------|--------|
| PHP | No team expertise, not the platform direction |
```

既存のコードベースでは、すでに使っている言語と、それぞれの方針（維持、
アップグレード、移行）を追加します。

### 3. Frameworks and Libraries (Both)

```markdown
## Frameworks and Libraries

### Required
| Framework or library | Version | Area | Reason |
|----------------------|---------|------|--------|
| React | 18.x | Frontend UI | Organisational standard |
| Jest | 29.x | Unit tests | One test runner across projects |

### Preferred when the need arises
| Library | Purpose | Use when |
|---------|---------|----------|
| Zod | Runtime validation | Any external input or API payload |
| Pino | Structured logging | Every service that logs |

### Prohibited
| Library | Reason | Use instead |
|---------|--------|-------------|
| Moment.js | Deprecated, large | date-fns or Luxon |
| request | Deprecated | Native fetch |

### Getting a new library approved
[Who approves a library that is not listed, and what they need to see.]
```

### 4. Cloud Environment and Services (Both)

```markdown
## Cloud Environment

- **Provider**: [AWS / Azure / GCP]
- **Account structure**: [Single account / Multi-account]
- **Regions**: [Primary, and disaster recovery if any]

### Allowed services
| Service | Approved use | Constraints |
|---------|--------------|-------------|
| AWS Lambda | Event-driven compute, API handlers | 15 min timeout |
| Amazon DynamoDB | Key-value and document storage | On-demand for dev |
| Amazon S3 | Objects, static assets | Versioning and encryption on |

### Disallowed services
| Service | Reason | Use instead |
|---------|--------|-------------|
| Amazon EC2 (direct) | Prefer managed compute | Lambda or ECS Fargate |

### Getting a new service approved
[Who approves a service that is not listed, and what they need to see.]
```

### 5. Architecture and Patterns (Both)

```markdown
## Architecture and Patterns

| Pattern | When to use | When not to use |
|---------|-------------|-----------------|
| Serverless-first | Default for new services | Long-running or connection-heavy work |
| Modular monolith | Single-team projects, first releases | Independently scaled domains |

### API standards
- **Style**: [REST / GraphQL / gRPC]
- **Versioning**: [URL path / header]
- **Documentation**: [OpenAPI 3.x for every REST API]
- **Naming**: [kebab-case URLs, camelCase JSON fields]
- **Errors**: [The standard error response shape]

### Data
- **Primary store**: [e.g. DynamoDB for service-owned data]
- **Relational data**: [e.g. PostgreSQL when queries need joins]
- **Ownership**: [e.g. each service owns its data; no shared databases]

### Messaging
- **Synchronous**: [e.g. HTTP between services]
- **Asynchronous**: [e.g. a queue for tasks, an event bus for events]

### Frontend (if any)
- **Components, state, routing, build tool**: [Your choices]
```

### 6. Security (Both)

```markdown
## Security

### Sign-in and access
- **Authentication**: [e.g. Amazon Cognito, OIDC, SAML]
- **Authorisation model**: [e.g. role-based]
- **Tokens and sessions**: [Format, expiry, refresh]

### Data protection
- **At rest**: [Encryption required, key management]
- **In transit**: [TLS 1.2 or later]
- **Personal data**: [Fields, masking, retention]

### Secrets
- **Storage**: [e.g. AWS Secrets Manager]
- **Rotation**: [Every N days]
- **Never**: secrets in source code, in config files, or shared between services

### Compliance
- **Standards**: [SOC 2, HIPAA, PCI-DSS, GDPR, or "none specific"]
- **Audit logging**: [What is logged, and for how long]
- **Scanning**: [Dependency and image scanning tools]
- **Licences**: [Allowed: MIT, Apache 2.0, BSD. Prohibited: GPL, AGPL]
```

#### セキュリティフレームワークを選ぶ

フレームワークを 1 つ選び、その各カテゴリにプロジェクトがどう対応するかを
述べます。該当しないカテゴリは理由を書きます。後で導入する予定の対策は、
不足点と対応する phase を示します。

| プロジェクトの種類 | よく選ばれるもの |
|-----------------|----------------|
| Web アプリケーションと API | OWASP Top 10、OWASP API Security Top 10 |
| クラウドインフラ | クラウドプロバイダーの Well-Architected のセキュリティの柱、CIS Benchmarks |
| 政府機関や規制対象 | NIST 800-53、FedRAMP、ISO 27001 |
| 一般的なソフトウェア | CIS Controls v8、SANS Top 25 |

カテゴリが 10 個以下のフレームワークなら、表全体をこの文書に入れます。大きな
ものは、この文書の隣の専用ファイル（例: `aidlc-shared/nist-800-53-compliance.md`）に
置き、ここからリンクします。

### 7. Testing (Both)

```markdown
## Testing

| Test type | Required | Target | Tooling |
|-----------|----------|--------|---------|
| Unit | Yes | 80% line coverage | Jest / pytest |
| Integration | Yes | Every service-to-service call | Testcontainers |
| End-to-end | For key journeys | Critical user journeys | Playwright |
| Performance | When there are targets | The stated response times | k6 |
| Security | Yes | Every public endpoint | OWASP ZAP |

- **Mocking**: [Mock external dependencies, never internal business logic]
- **Test location**: [Next to the source, or a separate tests/ tree]
- **Naming**: [e.g. describe / it]

### Pipeline gates
| Pipeline step | Tests that must pass | On failure |
|---------------|----------------------|------------|
| Pull request | Unit and integration | Block the merge |
| Before staging deploy | End-to-end | Block the deploy |
```

workflow が書くテストの数は、その作業に選んだ test strategy にも従います。
[Scopes, Depth, and Test Strategy](../05-scopes-and-depth.md) を参照してください。

### 8. Example Code (Both)

example code は、よくある作業の標準的なやり方を示すもので、生成されるコードが
新しいスタイルを作り出さず、それに従うようになります。

プロジェクトにあるものについて、例を用意してください: プロジェクトの構成、
API エンドポイント、データベースアクセス、エラー処理、認可の適用、単体テストと
結合テスト、ロギング、設定の読み込み、インフラのモジュール。

リポジトリ内に置きます。例:

```text
project-root/
  examples/
    api-endpoint/
      handler.ts          # working code, not pseudocode
      handler.test.ts     # how to test it
      README.md           # what it shows, when to use it, what to change
    database-access/
      repository.ts
      repository.test.ts
      README.md
```

各例は実行でき、テストが付いていて、短い README を持つべきです。README には、
示しているパターン、使う場面と使わない場面、カスタマイズする部分とそのまま残す
部分を書きます。

examples フォルダは、単独では読まれません。どの例が何に適用されるかをこの文書に
書いてください（例: "Every API endpoint follows
`examples/api-endpoint/`"、すべての API エンドポイントは `examples/api-endpoint/` に従う）。そうすれば Code Generation は、その手順を計画するときに
例を開きます。標準が変わったら例も最新に保ち、置き換えられた例は `deprecated-` の
接頭辞を付けた名前に変えて、後継を示すメモを残します。

### 9. Existing Codebase Only

```markdown
## Existing Technical Inventory

- **Languages and frameworks, with versions**: [List]
- **Infrastructure and deployment**: [Services, model]
- **Test coverage today**: [Figure or a short assessment]
- **Known technical debt**: [Key items]

### Keep
| Technology | Reason to keep |
|------------|----------------|

### Migrate
| Today | Target | Priority | Approach |
|-------|--------|----------|----------|
| JavaScript | TypeScript | High | File by file |

### Remove
| Item | Reason | When |
|------|--------|------|

### While old and new coexist
- **API versions**: [How v1 and v2 run side by side]
- **Schema changes**: [How migrations run alongside existing data]
- **Feature flags**: [How new behaviour is switched on]
```

---

## 各セクションの使われ方

| セクション | Stage | 使われ方 |
|---------|-------|----------------|
| Project Technical Summary | Practices Discovery | チームのプラクティスとスキル |
| Languages, Frameworks and Libraries | NFR Design, Code Generation | 何をどのバージョンで使うか、何を決して追加しないか |
| Cloud Services | Feasibility & Constraints, Infrastructure Design | 設計で使えるサービス |
| Architecture and Patterns | Domain Design, Contract Design, Functional Design | 構造、API、データの判断 |
| Security | NFR Requirements, NFR Design, Build and Test | セキュリティ対策とその確認 |
| Testing | Code Generation, Build and Test, CI Pipeline | テストの種類、カバレッジ、gate |
| Example Code | Code Generation | 各コードが従うパターン |
| Existing Technical Inventory | Reverse Engineering, Practices Discovery | 何を維持、移行、削除するか |

どの stage が実行されるかは、承認する plan によって決まります。
[Phases and Stages](../04-phases-and-stages.md) を参照してください。
