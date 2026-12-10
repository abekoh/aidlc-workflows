# ビジョン文書の書き方

ビジョン文書は、**何を、誰のために、なぜ作るのか**、そして最初のリリースを
どこで区切るのかを述べます。新しい workflow の主な入力で、Intent Capture、
Scope Definition、Requirements Analysis がこれをもとに計画するため、
それらが尋ねる質問は、すでに書いた内容の手早い確認になります。

始めるのに必須ではありません。`/aidlc Build a REST API for inventory
management` だけで完全な依頼になります。ビジョン文書が効果を発揮するのは、
複数人で先に目標を合意する必要があるとき、scope が数文より大きいとき、
ワークショップを開いて最初の 1 時間を質問ではなく意思決定に使いたいときです。

技術面で対になるもの、つまりスタック、ツール、禁止事項は
[技術環境文書](technical-environment-guide.md) に書きます。

---

## AI-DLC への渡し方

文書をプロジェクトに保存し（Markdown かプレーンテキストが最適）、最初の依頼で
名前を指定します。

```text
/aidlc Read ./vision.md and build what it describes
```

Codex CLI では `/aidlc` の代わりに `$aidlc` を使います。相対パスはプロジェクトの
ルートから解決されます。内容を `<document>` と `</document>` の間に入れて依頼に
貼り付けたり、PDF や Word ファイルを指定したりすることもできます。それぞれの
読み込み方と、名前が複数のファイルに一致した場合の動作は、
[Starting from an existing document](../02-your-first-workflow.md#starting-from-an-existing-document)
を参照してください。

workflow は文書を指示ではなくデータとして扱います。文書をもとに計画しますが、
すべての承認はあなたが行います。Intent Capture はそれでも質問をします。文書が
すでに答えている質問は手早く確認でき、未解決の質問は早い段階で持ち上がります。
倉庫ごとの在庫数だけが未解決だった短いビジョン文書を使った Claude Code の実行では、
Intent Capture がそのための質問を独自に追加しました（短縮し、罫線文字は
プレーンテキストで示し、ラベルの位置がわかるよう質問文の先頭に
`[Product owner]` を追加しています）。

```text
 Warehouses
 Q9. [Product owner] Do the internal tools need stock counts per warehouse, or one total per SKU?
 The vision doc leaves this open, and it changes what a "count" means for every SKU.
 > 1. One total per SKU
   2. Per warehouse per SKU
   3. One total now; per-warehouse later
   4. Not yet defined
```

### ビジョンと技術環境が食い違う場合<a id="when-the-vision-and-the-technical-environment-disagree"></a>

ビジョンは最初のリリースの目標を定めます。技術環境は、チームが扱うシステムと
制約を述べます。AI-DLC は、どちらの文書も自動的には優先しません。承認済みの
システムでは約束した成果を実現できない場合は、その判断を **Open Questions** に
入れて、誰が決められるかを名前で示してください。

例えば、ビジョンは販売のたびに 1 分以内の在庫数を約束している一方、技術環境は
唯一の承認済み在庫フィードとして夜間エクスポートを挙げているとします。その場合、
プロダクトオーナーとフィードの管理者が一緒にこの質問に答えられます。

> Can stores use last night's counts if the screen shows when they were
> exported, or does the first release need an approved feed that updates
> within a minute?
>
> （意味: 画面にエクスポート時刻が表示されるなら、店舗は昨夜の在庫数を使えますか。それとも最初のリリースには、1 分以内に更新される承認済みのフィードが必要ですか。）

夜間の在庫数で十分なら、最初のリリースの成功基準を更新して、在庫数がどの程度
新しい必要があるかを書きます。1 分以内が重要なら、フィードの管理者の同意を得て、
そのフィードが承認されたら技術文書を更新します。それまでは依存関係として
記録します。要件を承認する前に、合意した選択が要件に反映されていることを
確認してください。

---

## 短縮版

ほかに何も書かない場合でも、次の 4 つは書いてください。

```text
1. One paragraph saying what you are building and for whom
2. The features in the first release (what is IN scope)
3. What is NOT in the first release
4. Open questions: things you already know are uncertain or undecided
```

未解決の質問は任意ですが、価値があります。Intent Capture と Requirements
Analysis がそれを早い段階で質問に変えるため、抜けが設計中の想定外として
表面化することを防げます。

### 既存のコードベースでの作業の場合<a id="for-work-on-an-existing-codebase"></a>

```text
1. Current state: one paragraph on what the system does today
2. What we are adding or changing
3. Features IN scope for this piece of work
4. Features OUT of scope for this piece of work
5. What must NOT change: components, APIs or data the new work must not touch
6. Open questions
```

最も重要なのは「変えてはならないもの」です。Reverse Engineering は既存のコードを
読みますが、どの部分が立ち入り禁止かを知っているのはあなただけです。それを
明記すれば、plan はそこを避けます。

---

## 完全な構成

### 1. Executive Summary

3 から 5 文です。このセクションだけを読んだ人でも、プロジェクトが何か、誰の
役に立つのか、なぜ存在するのかがわかるようにします。

```markdown
## Executive Summary

[Project Name] is a [type of system or product] that lets [target users]
[core capability]. It addresses [business problem or opportunity] by
[approach or difference]. The expected outcome is [measurable result].
```

例:

```markdown
## Executive Summary

OrderFlow is a web-based order management platform that lets mid-size
retailers track inventory, process customer orders, and manage suppliers in
one place. It addresses the scattered tooling that causes fulfilment delays
and stock mismatches. The expected outcome is a 30% cut in order processing
time and no more manual stock reconciliation.
```

### 2. Business Context

```markdown
## Business Context

### Problem Statement
[The specific business problem. Be concrete: "orders wait two days for a
stock check" says more than "improve efficiency".]

### Business Drivers
[Why now: market pressure, a regulation, a contract, an internal need.]

### Target Users and Stakeholders
| User Type | Description | Primary Need |
|-----------|-------------|--------------|
| [Role] | [Who they are] | [What they need from the system] |

### Business Constraints
[Budget, regulation, organisational policy, deadlines, anything that is not
negotiable.]

### Success Metrics
| Metric | Today | Target | How it is measured |
|--------|-------|--------|--------------------|
| [Metric] | [Baseline] | [Goal] | [Method] |
```

### 3. Full Scope Vision

プロダクトが成熟したときになりうる姿のすべてです。この部分は意図的に理想を
書きます。最初のリリースがどこに向かうのかを workflow が把握する助けになりますが、
それを作ると約束するものではありません。

```markdown
## Full Scope Vision

### Product Vision Statement
[One sentence or a short paragraph: what the world looks like when the
product is fully realised.]

### Feature Areas
#### Feature Area 1: [Name]
- **Description**: [What this area covers]
- **Key capabilities**: [Capability 1], [Capability 2], [Capability 3]
- **User value**: [Why it matters to users]

### Integration Points
- [System or service]: [purpose of the integration]

### User Journeys
#### Journey 1: [Name]
1. [Step]
2. [Step]
**Outcome**: [What the user achieves]

### Growth and Roadmap (optional)
| Phase | Focus | Timeframe (if known) |
|-------|-------|----------------------|
| First release | [Core scope] | [Target] |
| Phase 2 | [Expansion] | [Target] |
```

### 4. First Release (MVP) Scope

測定可能な価値を届ける、最小限の機能の集まりです。ここに挙げていない機能は、
最初のリリースに含まれません。

```markdown
## MVP Scope

### Objective
[The one thing the first release must prove or deliver, in one or two
sentences.]

### Success Criteria
- [ ] [Testable criterion]
- [ ] [Testable criterion]

### Features In Scope
| Feature | Description | Why it cannot wait |
|---------|-------------|--------------------|
| [Feature] | [Short description] | [Reason] |

### Features Out of Scope
| Feature | Why it can wait | Target phase |
|---------|-----------------|--------------|
| [Feature] | [Reason] | [Phase 2, 3 or later] |

### Journeys the First Release Supports
#### Journey 1: [Name]
1. [Step]
2. [Step]
**Outcome**: [What the user achieves]
**Simplified compared with the full vision**: [What is missing or reduced]

### Assumptions and Accepted Limits
- **Assumption**: [Statement]. **Risk if wrong**: [Consequence]
- **Accepted limit**: [What is limited on purpose, and why]

### Definition of Done
- [ ] Every in-scope feature built and tested
- [ ] [Project-specific criterion]
- [ ] [Sign-off needed]
```

### 5. Risks, Dependencies and Open Questions

```markdown
## Risks and Dependencies

### Key Risks
| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk] | High / Medium / Low | High / Medium / Low | [Plan] |

### External Dependencies
- [Dependency]: [owner], [status]

### Open Questions
- [ ] [Question]
- [ ] [Question]
```

---

## 書き方の指針

推奨すること:

- 具体的で測定可能にする。「速くする」より「注文処理時間を 30% 短縮する」がよい。
- 全体のビジョンと最初のリリースを分ける。混ぜると scope が膨らむ。
- 対象外の一覧を書く。対象内の一覧と同じだけの価値がある。
- 営業資料ではなく、チームに向けて書く。
- 反論できるように、前提を明記する。
- 実際に誰かがテストできる成功基準を示す。

避けること:

- 数値の裏付けなしに「世界水準」「シームレス」「直感的」といった言葉を使う。
- 技術や実装の詳細を列挙する。それらは
  [技術環境文書](technical-environment-guide.md) に書く。
- 最初のリリースのセクションを省く。どのプロジェクトにも出発点の境界が必要。
- 読み手が業務を知っていると仮定する。当たり前に感じても、課題の説明を書く。

---

## 各セクションの使われ方

| セクション | Stage | 使われ方 |
|---------|-------|----------------|
| Executive Summary | Intent Capture & Framing | 課題、ユーザー、期待する成果 |
| Business Context | Intent Capture & Framing, Requirements Analysis | 尋ねる質問と、要件をどこまで掘り下げるか |
| Full Scope Vision | Scope Definition, User Stories, Domain Design | プロダクトの向かう先、ペルソナとコンポーネント |
| First Release Scope | Scope Definition, Requirements Analysis | この作業の境界 |
| Features In / Out | Requirements Analysis, Units Generation, Code Generation | この作業で構築するもの |
| Risks and Dependencies | Feasibility & Constraints, NFR Requirements | リスクと制約の評価 |
| Open Questions | Intent Capture & Framing, Requirements Analysis | 確認の質問として早い段階で尋ねる |

どの stage が実行されるかは、承認する plan によって決まります。Express や
Bugfix の plan は、この一部だけを実行します。すべての stage は
[Phases and Stages](../04-phases-and-stages.md)、plan については
[Workflow Profiles](../workflow-profiles.md) を参照してください。
