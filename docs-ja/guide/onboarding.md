# オンボーディング: 最初の 1 週間のガイド

AI-DLC v2 は初めてですか。多くのチームが同じことを口にします。phase と
stage を決定論的に強制する仕組みは強力だが、engine が*なぜ*そのように
振る舞うのかはすぐには分からない。そのため最初の数回の実行は、ツールを
使うというより、ツールと戦っているように感じられます。

この章は、手を取って案内する道筋です。他のすべてが腑に落ちるようになる
一つのメンタルモデルを説明し、次に、使い捨ての Express 実行からフル機能の
feature まで、意図的に組んだ 5 回の実行を順に案内します。順番どおりに
進めてください。終わる頃には、この強制は拘束衣ではなくシートベルトの
ように感じられるはずです。

> **インストール済みで待ちきれない場合は**、
> [Run 1](#run-1-a-throwaway-express-run-15-minutes) へ進んでください。まだインストールしていなければ、
> 先に [Getting Started](01-getting-started.md) を済ませてから戻ってきてください。

---

## AI-DLC が腑に落ちる一つの考え方

AI-DLC は、要件、判断、実装のつながりを保つために、workflow の
ルーティングと実行を分離しています。

**決定論的な engine がルーティングを受け持ち**、**conductor が実行を受け持ちます**。

- **engine**（AI ではない普通のプログラム）は、*次に何が起きるか*を決めます。
  どの stage が実行されるか、scope によってどの stage がスキップされるか、
  gate がいつ止めるべきか、phase の境界がいつ検証されるか、です。決定論的で、
  同じ状態を入れれば同じ次の一手が返ります。即興はしません。
- **conductor**（`/aidlc` セッション）は、*作業がどれだけうまく行われるか*を
  決めます。適切な agent のペルソナをまとい、良い質問をし、判断すべき点を
  提示します。ルーティングは決して決めません。engine に次の一手を尋ね、
  それを実行し、結果を報告し、また尋ねます。

```mermaid
sequenceDiagram
    participant You
    participant Conductor as Conductor (/aidlc)
    participant Engine as Engine (deterministic)
    Conductor->>Engine: What is next?
    Engine-->>Conductor: Run the next stage ...
    Conductor->>You: Work the stage, present result at a gate
    You-->>Conductor: Approve / Request Changes
    Conductor->>Engine: Stage approved
    Engine-->>Conductor: Run the next stage ...
```

<!-- Text fallback: The conductor asks the engine what is next. The engine returns a specific stage. The conductor runs that stage with you and stops at an approval gate. You approve or request changes. The conductor reports the outcome to the engine, which returns the next move. The loop repeats. -->

**初めて使うあなたにとって、これが重要な理由:** 「なぜ頼んだことを
そのままやってくれないのか」という場面のほとんどは、conductor が自由に
動くと期待することから生じます。設計上、それはできません。stage が
止まっているように見えるなら、engine が何かを待っているからです。
たいていは gate でのあなたの回答か、前の stage からの不足している入力です。
「engine がルーティングし、私が gate を通す」が身につけば、この強制は
謎ではなくなります。

アーキテクチャ全体は、後で
[Introduction](00-introduction.md#how-the-orchestrator-works) を読んでください。
今はこの段落一つで十分です。

---

## 4 つの交通ルール

次の 4 つの事実は、初めての人が最も驚く振る舞いを説明します。最初の
1 週間は頭に置いておいてください。

### 1. stage は順番に実行され、入力がそろう前には実行されない

ライフサイクルは 5 つの phase、つまり **Initialization → Ideation → Inception →
Construction → Operation** で構成され、その中の stage は決まった順序で実行されます。
stage は、必要な入力が存在する前には決して実行されません。Construction は、
あなたの scope に含まれる前の stage が必要な成果物を作り終えるまで、
コードを書けません。これは、人が最初に体感する強制です。お役所仕事では
ありません。まだ存在しない入力の上に積み上げることを engine が拒んでいるのです。

手続きを*減らしたい*場合は、engine を迂回するのではなく、より小さい
**scope** を選びます。scope は、stage 全体（ときには phase 全体）を
最初から経路から外します。ルール 3 を参照してください。

### 2. 承認ゲートは意図的に止める

ほとんどの stage の後、workflow は**承認ゲート**で停止し、あなたが
**Approve** か **Request Changes** を選ぶのを待ちます。本当に止まっており、
自分からは先へ進みません（自動で進む Initialization の stage と、あなたが
有効にした場合の通常の Construction チェックポイントは例外です）。

gate はあなたの制御点です。完了サマリーには、作られたものと未解決の指摘が
表示されます。各指摘には安定した ID が付くので、後の再チェックで、同じ
懸念が解決されたのか、未解決のままか、リスクとして受け入れられたのかが
分かります。未解決の指摘がある状態で承認すると、受け入れ済みとして記録
されます。これは問題なく、普通のことです。

gate では、次にどうするかをあなたが選びます。承認する、変更を依頼する、
対話モードを切り替える、別の stage へジャンプする、のいずれかです。
[Interaction Modes](07-interaction-modes.md) を参照してください。
hook が実行されない場合や、チェックが agent のコマンドを拒み続ける場合は、
gate 以外でも作業が止まることがあります。それは不具合であり、あなたの
誤りではありません。[何かが止まっているように見えるとき](#when-something-looks-stuck)
を参照してください。

### 3. 実行する量は scope で決まる — まず小さいものを選ぶ

フルの `feature` は、セットアップ後の 30 stage すべてを実行します。本番向けの
機能には適切な手続きの量ですが、初めて触るには多すぎます。**scope**
（*workflow profile* とも呼びます）は、手続きの量を増減する手段です。

| やりたいこと | 使うもの | stage 数 |
|---|---|---|
| 全体を最初から最後まで素早く見る | `express` | 7 / 30 |
| 既知のバグを 1 件直す | `bugfix` | 6 / 30 |
| アイデアがそもそも実現可能か試す | `poc` | 5 / 30 |
| 本番向けの本格的な機能を作る | `feature` | 30 / 30 |

小さく始めてください。`poc` か `express` の実行なら、gate に溺れることなく
数分でループを学べます。全一覧は [Workflow Profiles](workflow-profiles.md)、
depth と test strategy がそれぞれをどう調整するかは
[Scopes, Depth, and Test Strategy](05-scopes-and-depth.md) を参照してください。

### 4. すべてが書き残される — record dir があなたの記憶

どの stage も、バージョン管理できる markdown を intent の **record dir** に書き込みます。

```text
aidlc/spaces/<space>/intents/<YYMMDD>-<label>/
```

要件、判断、設計、コードの要約、そして完全な `audit/` の記録がすべてそこに
あります。プロジェクトが大きくなっても AI-DLC が話の筋を見失わないのは
このためで、何かが*なぜ*作られたのかを知りたいときに見る場所でもあります。
全体の構成をまだ理解する必要はありません。何が起きたのか分からなくなったら、
答えはディスク上のそのフォルダにある、とだけ覚えておいてください。
[Spaces and Intents](03-spaces-and-intents.md) と
[Artifacts Reference](14-artifacts-reference.md) を参照してください。

---

## 段階を追った進め方

次の 5 回の実行を順番に行ってください。1 回ごとに、新しい考え方がちょうど
一つ加わります。Run 1〜3 では、捨てても構わない試し用のプロジェクトを
使ってください。

> 以下の例は Claude Code を使います。他のどの harness も同一の workflow を
> 実行し、違うのはウェルカムバナーとステータスラインだけです。違いは
> [他の harness で実行する](harnesses/README.md) にある各 harness の章に
> 一覧があり、[Your First Workflow](02-your-first-workflow.md) には全体に
> 注釈を付けた実行例があります。

### Run 1: 使い捨ての Express 実行（15 分）<a id="run-1-a-throwaway-express-run-15-minutes"></a>

**目標:** 最小の手続きで、依頼 → stage → gate → 次へ、というループを一度体験する。

```bash
mkdir /tmp/aidlc-hello && cd /tmp/aidlc-hello
aidlc config --harness claude   # use your harness
aidlc doctor
```

harness を開き、最も軽いプロファイルを実行します。

```text
/aidlc express Build a CLI that converts between Celsius and Fahrenheit
```

何が起きるかを見てください。

1. **Initialization は自動で実行されます。** 3 つの stage が gate なしで
   1 秒もかからずに完了します。あなたは何もしていません。ライフサイクルが
   始まったのです。
2. **経路が告知されます。** `express` を指定したので、workflow はすぐに始まり、
   実行する stage と承認ゲートの数を表示します。
3. **最初の gate に当たります。** stage が何かを作り、サマリーを表示して
   停止します。これがルール 2 です。サマリーを読んでから **Approve** してください。
4. **ループが繰り返され**、実行が完了するまで続きます。

**注目点:** あなたは「次は要件、次は設計」と一度も指示していません。すべての
手順は engine がルーティングし、あなたは gate に答えただけです。モデル全体が
この 1 回の実行に詰まっています。

### Run 2: 同じアイデアを `poc` で — scope で経路が変わるのを見る

**目標:** 手続きの量を決めるのはスキップではなく scope だと自分で確かめる。

新しい試し用フォルダで（Run 1 と同じく、先にそこで
`aidlc config --harness <your harness>` を実行します）、同じ種類の依頼を
概念実証として実行します。

```text
/aidlc poc Build a CLI that converts between Celsius and Fahrenheit
```

Run 1 と比べてください。`poc` は scope の経路が違うため、実行される stage の
組み合わせが異なります。プロファイルを変えることで、*どれだけ*行われるかを
変えたのです。手で何かをスキップしたのではなく、engine が別の経路を
計画しました。これはルール 3 を具体化したものです。各プロファイルにどの
stage が含まれるかは、
[stage と scope の対応表](05-scopes-and-depth.md#stage-by-scope-matrix) で
確認してください。

### Run 3: gate で変更を依頼する — 制御点を体感する

**目標:** gate は形式的な承認印ではなく、両方向に開く扉だと知る。

もう一度小さな `poc` 実行を始めます（`poc` は reviewer が付く Intent Capture を
実行します。`express` は reviewer を無効にします）。最初の stage の gate で、
承認する代わりに **Request Changes** を選び、具体的な指示を一つ出します
（例えば「成功基準に目標日が必要」）。conductor がその成果物に戻り、修正して、
gate を再び提示する様子を見てください。

**注目点:** reviewer が指摘を出していた場合、その ID は再チェックをまたいで
変わらないので、同じ項目が未解決から解決済みに移るのが分かります。どちらの
場合も、conductor は成果物を修正して gate を再提示します。自分でファイルを
編集せずに舵を取る方法がこれです。試し終えたら、承認して最後まで進めて
ください。stage の途中で切り替えられる Guide Me / Edit File / Chat の
各モードは [Interaction Modes](07-interaction-modes.md) を参照してください。

### Run 4: record dir を調べる — ディスク上で「なぜ」を見つける

**目標:** workflow と、それが残す成果物を結び付ける。

Run 3 が完了したら、intent の record dir を開きます。

```bash
ls aidlc/spaces/default/intents/
# open the newest <YYMMDD>-<label>/ folder
```

`aidlc-state.md`（実行した stage は `[x]`、scope から除外されたものは `[S]`）を
読み、scope が実行した phase のフォルダ（例えば `inception/`）にある成果物に
ざっと目を通してください。`audit/` のシャードを一つ開くと、判断がタイムスタンプ
付きで記録されているのが分かります。これがルール 4 です。record dir は、
成長するプロジェクトの一貫性を保つ永続的な記憶です。
[State and Audit](10-state-and-audit.md) と
[Artifacts Reference](14-artifacts-reference.md) を参照してください。

### Run 5: 実際のコードで本物の `feature`

**目標:** 本当に大事な仕事で、すべてを組み合わせる。

実際のプロジェクトで、次を実行します。

```text
/aidlc feature <describe the feature you want>
```

これはライフサイクル全体を実行します。初回は量が多く感じられるでしょうが、
本番向けの機能にはそれだけの手続きが見合います。ただ、あなたはもう全体の形を
知っています。engine がルーティングし、phase は順番に実行され、gate が
制御点で、規模は scope で決まり、すべての判断は record dir に残ります。
この実行と並行して、gate ごとの解説がある
[Your First Workflow](02-your-first-workflow.md) をたどり、何かが止まって
見えたらすぐに [Troubleshooting](15-troubleshooting.md) を頼ってください。

---

## 何かが止まっているように見えるとき<a id="when-something-looks-stuck"></a>

初めての人は、たいてい次のどれかに当たります。ほとんどは workflow が設計
どおりに動いている状態で、最後の行だけが不具合です。

| 症状 | 実際に起きていること | 対処 |
|---|---|---|
| 「止まったまま続きをやらない」 | 承認ゲートにいる（ルール 2）。 | サマリーを読み、**Approve** か **Request Changes** で答える。 |
| 「コードをすぐ書いてくれない」 | Construction には前の phase からの入力が必要（ルール 1）。 | 前の stage を実行させるか、小さい scope を選ぶ。 |
| 「手順が多すぎる」 | scope がタスクの必要量より大きい（ルール 3）。 | `express`、`poc`、`bugfix` のいずれかでやり直す。 |
| 「質問が多すぎる」 | 各 stage の質問数は depth で決まり、既定値は scope が選ぶ。 | `/aidlc --depth minimal` と入力する（stage ごとに約 2〜4 問）。 |
| 「今どの stage にいるのか」 | ステータスライン / 進捗行に表示される。 | Claude Code では、有効にしていれば（`/aidlc --statusline on`）AI-DLC のステータスラインを読む。他の環境では `/aidlc --status`（Codex では `$aidlc --status`）を実行する。 |
| 「あの判断はどこへ行った」 | record dir にある（ルール 4）。 | `aidlc/spaces/<space>/intents/<...>/` とその `audit/` シャードを開く。 |
| 「agent が実行するコマンドがすべて拒否される」、または同じ手順が繰り返される。 | workflow より下の層で失敗している。hook が動いていないか、チェックが誤って拒否している。 | agent を止め、自分のターミナルで `aidlc doctor --export` を実行し、[復旧手順](facilitator-guide.md#recovery-playbook) に従う。 |

セットアップ、hook、provider、trust、古い状態の問題は、プロジェクトルートで
`aidlc doctor` を実行してください。対処用のコマンドを示してくれます。その上で
[Troubleshooting](15-troubleshooting.md) を参照してください。

---

## オンボーディングのチェックリスト

- [ ] engine と conductor の分担を 1 文で説明できる。
- [ ] `express` 実行を完了し、gate に答えただけだった。
- [ ] 同じアイデアを別の scope で実行し、経路が変わるのを確認した。
- [ ] gate で **Request Changes** を使い、conductor が修正して再提示するのを見た。
- [ ] record dir で要件、判断、audit シャードを見つけた。
- [ ] 本物の `feature` を最後まで実行した。

すべてにチェックが付けば、決定論的な強制は摩擦ではなく予測可能性として
読めるようになるはずです。それが狙いです。

---

## 次のステップ

- [Your First Workflow](02-your-first-workflow.md) — 全体に注釈を付けた feature 実行
- [Workflow Profiles](workflow-profiles.md) — すべての scope と使いどころ
- [Phases and Stages](04-phases-and-stages.md) — 5 phase、33 stage の全体図
- [Interaction Modes](07-interaction-modes.md) — Guide Me、Edit File、Chat、gate
- [Spaces and Intents](03-spaces-and-intents.md) — workspace が複数の実行を保持する仕組み
- [Glossary](glossary.md) — すべての用語の定義
