# 対話モード

AI-DLC は、stage の中で agent とやり取りする 3 つの方法と、あらゆる意思決定の場面で主導権をあなたに保つ承認ゲートを提供します。

> **harness に関する注記。** ゲートと質問の表示は harness ごとに異なります。Claude
> Code はネイティブの質問ピッカーを使い、Codex は有効な場合にそのピッカーを使います。
> Kiro、opencode、GitHub Copilot は番号付きの文章で選択肢を表示します（Copilot の
> ピッカーの結果は、信頼できる human-presence イベントを発火しません）。質問
> ファイルが引き続き正とする情報源です。*意味*（いつゲートが発火し、何を尋ね、
> あなたが主導権を保つこと）は engine にあるため、同一です。
> [他の harness での実行](harnesses/README.md) を参照してください。

---

## 3 モードの質問フロー

stage があなたの入力を集めるとき、agent は質問をファイルに書き、3 つの対話モードを提示します。自分に合うものを選んでください。後の stage はその選択を再利用します（[一度だけ尋ね、以降は再利用](#asked-once-then-reused) を参照）。次は [Getting Started](01-getting-started.md) の実行例です。

```text
 Answer mode
 I've created 8 questions at
 aidlc/spaces/default/intents/261013-inventory-rest-api/ideation/intent-capture/intent-capture-questions.md.
 How would you like to answer them?
 > 1. Guide me
      Walk through each question interactively here
   2. I'll edit the file
      Fill in the answers in the file directly
   3. Chat
      Discuss freely; I'll extract the decisions from the conversation
   4. Type something.
   5. Chat about this
```

agent が作る質問ファイルでは、通常の質問のそれぞれに、普段それに答える人が
`[Product owner]` や `[Developer]` のように示されます。同じ人向けの質問は
まとめて置かれます。ただし、ある質問が別の人の回答を待つ必要がある場合は別です。
チームはそのように質問を分担でき、一人の場合でも、どれが製品の振る舞いについてで、
どれが作り方についてかが分かります。どの質問にも誰が答えてもかまいません。agent が
これらの質問をチャットや質問ピッカーで尋ねるときは、本文の前にもラベルが付きます。
後から追加される質問は、独自のラベルを付けて末尾に置かれます。確認、変更依頼、
承認のセクションにはラベルがありません。すでに存在したファイルは質問をそのまま
保ちます。ただし stage を最初からやり直すよう依頼した場合は、新しいものに置き換わります。

### Guide Me

agent が構造化されたプロンプトを使って、質問を 1 つずつ対話的に案内します。agent に会話を主導させ、漏れがないようにしたいときに最適です。

- agent が質問を 1 つずつ（またはまとめて）提示する
- 各質問に直接答える
- 回答は追跡可能性のために stage の質問ファイルに記録される

### Edit File

agent が質問ファイルを作成（または開き）、あなたが直接編集します。望むことがすでに分かっていて、質問に答えるより書き出したいときに最適です。

- 回答欄が空の質問ファイルが intent の record dir に現れる
- 自分のペースで回答を記入する
- agent が記入済みのファイルを読んで先へ進む

### Chat

agent との自由な会話です。アイデアを探るときや、要件がまだ固まっていないときに最適です。

- agent と自由に議論する
- agent が会話から決定事項を抽出する
- 抽出した決定事項は、正とする情報源である質問ファイルに書き戻される

### stage の途中でのモード切り替え

stage の途中のどの時点でも、モードを切り替えられます。3 つのモードはすべて、決定の正規の記録である質問ファイルに集約されます。切り替えても進捗は失われず、すでに取り込んだ回答はファイルに残ります。

### 一度だけ尋ね、以降は再利用<a id="asked-once-then-reused"></a>

モードは作業ごとに一度だけ選びます。質問のある最初の stage が尋ね、後の stage は
再び尋ねずにその選択を再利用します。それらの各 stage も、どのモードを使うかを
1 行で伝えます。

```
Answering the way you chose earlier: Guide me. Say if you'd rather edit the file or chat.
```

チームメイトから引き継いだ Unit の構築では、その行は誰の選択かを示します
（「Answering the way Wes Web chose for this build: Guide me.」）。

変更するには、そう言うだけです（「let me edit the file this time」）。agent は切り替え、
後の stage は新しい選択を使います。どんな言い回しで答えても、agent はあなたが
意図したモードを記録するので、言い回しのせいで再び尋ねられることはありません。

残りの作業の質問を agent に任せることもできます。たとえば
「use your recommended answers for the later stages too」のように伝えます。すると後の各 stage で
agent は推奨の回答を選び、何を選んだかを 1 行で伝えます。変更したいものがあるか、
再び自分で答えたい場合は伝えてください。承認はあなたのままです。summary confirmation が
on の場合、agent は引き続き、stage の文書を書く前に回答を読み返して確認を求めます。

---

## 承認ゲート

すべての stage（3 つの Initialization の stage を除く）は、承認ゲートで終わります。これは workflow が進む前に agent の作業をレビューするチェックポイントです。Construction では、ゲートが Unit ごとになることがあり、自動実行を選んだゲートは質問なしで記録されます（[Phases and Stages](04-phases-and-stages.md#what-runs-in-order-and-what-runs-in-parallel) を参照）。

### 標準ゲート

既定の承認ゲートは 2 つの選択肢を提示します。同じ実行例から:

```text
 Approval
 Intent Capture & Framing complete. How would you like to proceed?
 > 1. Approve
      Continue to Feasibility & Constraints
   2. Request Changes
      Provide revision feedback
   3. Type something.
   4. Chat about this
```

Approve の行は、workflow が次に実際に実行する stage の名前（たとえば「Continue to NFR Requirements」）か、最後の stage では「Complete workflow」を示します。engine が計算するため、推測ではなく常に正確です。

- **Approve** は結果を報告します。engine は stage を完了にし、`aidlc-state.md` を
  更新し、進捗の行を表示して、次の stage に進みます
- **Request Changes** では具体的なフィードバックを伝えられます。agent は作業を改訂し、承認ゲートを再提示します

同僚に答えるように、自分の言葉で答えてください。主導するのはあなたです。agent は
あなたの返答を読み、あなたが言ったことを、すべての質問（このゲート、summary
confirmation、検証コマンド、Construction のチェックポイント、Plan Approval、
回復の質問）で実行します。選択肢のラベルを打ち直したり、同じことを二度言ったりする必要は
ありません。

- `1`、`a`（選択肢に文字が振られている場合）、`approved`、`looks good`、
  `aprove` はすべて承認です。
- 変更の依頼は Request Changes であり、あなたの言葉がフィードバックです。
  `rename the handler`、`no, split the tests` など。
- 指示を伴う承認は両方を意味します。`looks fine but rename the handler` は承認で、
  agent は名前を変え、1 行で伝え（「Renamed
  processOrder to handleOrder in 3 files」）、作業は続きます。
- いったん停止も頼む承認は、承認して workflow を保留します。
  `Approve, but let's stop there for today` のようにします。後で `/aidlc --resume` で再開します。
- 質問には回答が返り、次の返答で決まります。
- 本当に不明確な返答（`hmm`、`not sure`）だけには、短い質問が 1 つ返ります。

AI-DLC は、ゲート、Plan Approval、チェックポイント、検証コマンド、Construction の
設定変更を、harness が渡したとおり（前後の空白を除去）のあなたの言葉
（監査証跡の `Person Reply`）を添えて記録します。stage ゲートでは、直前の決定以降かつ
stage 開始以降のすべてのメッセージです。ただし、別の質問への回答としてすでに記録された
ものは、最新でない限り除きます。そのうちの 1 つが 8000 文字を超えるか、記録に
残っていない場合は、どれも添付されず、行には代わりに最新のメッセージの名前が入り、
変更依頼では agent の `--reason` が記録されます。Plan Approval では最新の 8 件の
返答で、それぞれ 8000 文字に切り詰めます。チェックポイントや検証コマンドの質問では、
返答を順に連結し、末尾の 8000 文字を残します。変更を依頼した Construction の設定では、
依頼したメッセージです。summary confirmation は、agent が読み取った選択と、
変更依頼の場合は変更を求めた内容を記録します。決定には、質問が表示された後の
あなたの返答が必要です（stage ゲートでは、agent があなたの回答として指定する、
stage 開始以降の返答も有効です。たとえば learnings の質問で与えた承認で、stage の出力が
最後に書かれた後に送ったもの、あるいは下で述べるように、agent がその後に出力へ
書き込んだ場合のゲートでの最新の返答です）。agent があなたの代わりに答えることは
できません。

stage ゲートで変更を依頼すると、監査証跡は改訂のフィードバックとして、直前の決定以降に
harness がチャットの human-turn hook に渡した言葉を、届いたとおりに記録します
（別の質問への回答としてすでに記録されたメッセージは、最新でない限り除きます）。
agent はあなたが求めた内容から改訂します。Request Changes を選んでから
「What should change?」に答えた場合は、両方がフィードバックです。依頼についての agent
自身の要約が異なる場合は、`Conductor Summary` としてあなたの言葉の隣に保持されます。
これには、入力したプロンプトとチャットセッションを human-turn hook に渡す harness が
必要です。渡さない場合のフィードバックは、これまでどおり agent が報告する内容です。
human turn そのものと同じく、これはプロンプトの受け口が受け取ったものを記録するもので、
誰が入力したかを記録するものではありません。

ゲートには、観測された人間との対話の接点が必要です。プロンプトを入力するか、ネイティブの質問ピッカーに答えると、監査台帳に human turn（`HUMAN_TURN` イベント）が記録されます。approve（および明確化の質問への回答）は、直前のゲート解決以降にそれが記録されていなければ拒否します。stage ゲートの承認や変更依頼には、stage 開始以降かつゲート表示後に送られたもの、または agent があなたの回答として指定するメッセージが必要です（承認の場合は、stage の出力が最後に書かれた後に送ったもの。それより前のメッセージは、承認する内容を見ていないためです。作業全体の stage ゲートでは、ゲートが画面にある状態で送った最新の返答は、agent がその後かつ次のメッセージの前に stage の出力へ書き込んだ場合も有効です。ただし、返答の後に完了したレビューが ready でないか、指摘を新規または未解決として挙げた場合は除き、そのときはゲートが再び表示されます）。これは存在と順序を証明するもので、呼び出し側が後で渡す決定の文章を誰が書いたかは証明しません。harness によっては、信頼できるプロンプトやウィジェットの内容を公開しません。ピッカーが human turn を記録しない harness では、短いメッセージ（たとえば「approve」）を一度入力して、記録に残してください。

human-turn hook は、dispatcher の hook ルートを通じてのみ有効になります。
誰が dispatcher を起動したかは認証しません。hook とツール呼び出しは同じユーザーとして
実行され、同じユーザーのプロセスがコピーできない識別情報を hook に与える harness は
ありません。runtime-integrity チェックは、多層防御として、認識できるツール呼び出し経由の
hook とその記録へのアクセスを拒否します。harness の権限モデルと、agent が実行する内容を
あなたが確認することが、外側の境界です。

人が不在のままプロンプトを送信する自動化は、駆動プロセスに `AIDLC_UNATTENDED=1` を
設定しなければなりません。プロンプトが無人かどうかを知るのは駆動側だけなので、
この宣言はオプトインです。設定しなければ、プロンプト送信イベントは対話的な振る舞いを
保ちます。設定すると、すべての harness は権限を持つ `HUMAN_TURN` を発行しないため、
承認ゲートと質問のゲートは待ち続けます。人が引き継ぐときは、`AIDLC_UNATTENDED` を
解除して新しい返答を送ってください。存在に関する拒否メッセージは、フラグがまだ
設定されている場合、その名前を示します。

### 承認ゲートの流れ

```mermaid
flowchart TD
    COMPLETE["Stage work complete"]
    REPORT_AWAITING["Report awaiting-approval:\nengine opens gate + emits\nSTAGE_AWAITING_APPROVAL"]
    ASK["AskUserQuestion:\nApproval Gate"]

    APPROVE["Approve"]
    CHANGES["Request Changes"]
    ACCEPT["Accept as-is\n(escape hatch)"]
    ADD_STAGE["Approve, and add\nskipped stage next\n(Ideation/Inception only)"]

    REVISION_COUNT{"Revision\ncycle >= 3?"}
    NOTE_2ND["After 2nd revision:\nnote that escape hatch\nactivates next cycle"]

    REPORT_APPROVED["Report approved with the reply:\nengine emits GATE_APPROVED,\ncompletes + routes"]
    REPORT_REJECTED["Report rejected with feedback:\nengine emits GATE_REJECTED,\nrecords revising state"]
    REPORT_REVISED["Report revised:\nengine re-opens gate"]
    PROGRESS["Display progress line:\nN of M stages done"]
    NEXT_STAGE["Proceed to next stage"]

    REVISE["Apply user feedback\nto stage artifacts"]
    RE_PRESENT["Re-present completion\nmessage"]

    ADD_EXEC["Insert skipped stage into workflow\n(scope tooling records the change)"]

    COMPLETE --> REPORT_AWAITING --> ASK
    ASK --> APPROVE
    ASK --> CHANGES
    ASK --> ACCEPT
    ASK --> ADD_STAGE

    APPROVE --> REPORT_APPROVED --> PROGRESS --> NEXT_STAGE
    ACCEPT --> REPORT_APPROVED

    CHANGES --> REPORT_REJECTED --> REVISION_COUNT
    REVISION_COUNT -->|"< 3"| NOTE_2ND --> REVISE --> REPORT_REVISED --> RE_PRESENT --> ASK
    REVISION_COUNT -->|">= 3"| REVISE

    ADD_STAGE --> ADD_EXEC --> REPORT_APPROVED

    style COMPLETE fill:#e8f5e9,stroke:#388e3c,color:#000
    style REPORT_AWAITING fill:#e3f2fd,stroke:#1565c0,color:#000
    style ASK fill:#bbdefb,stroke:#1565c0,color:#000
    style APPROVE fill:#a5d6a7,stroke:#2e7d32,color:#000
    style CHANGES fill:#fff9c4,stroke:#f9a825,color:#000
    style REPORT_REJECTED fill:#fff3e0,stroke:#ef6c00,color:#000
    style REPORT_REVISED fill:#e3f2fd,stroke:#1565c0,color:#000
    style ACCEPT fill:#ffccbc,stroke:#bf360c,color:#000
    style ADD_STAGE fill:#e1bee7,stroke:#7b1fa2,color:#000
    style NEXT_STAGE fill:#c8e6c9,stroke:#388e3c,color:#000
```

<!-- Text fallback: Stage work completes, report awaiting-approval opens the gate (the engine records STAGE_AWAITING_APPROVAL), and AskUserQuestion presents the approval gate. Approve: report approved with the exact choice so the engine records GATE_APPROVED, completes, and routes; show progress; proceed. Request Changes: report rejected with the exact Request Changes choice and separate feedback (the engine records GATE_REJECTED), check revision count (if <3, note escape hatch coming, revise, report revised to re-open the gate, and re-present; if >=3, Accept-as-is becomes available). Accept as-is: report approved with that exact label. Approve, and add a skipped stage next (Ideation/Inception only): recompose the plan, report approved, and the added stage runs next. The report calls own the gate's audit trail; no separate log entries are added for the gate prompt or choice. -->

---

## 3 ストライクの改訂エスケープハッチ

同じ stage で 3 回以上変更を依頼すると、3 つ目の選択肢が現れます。

同じ stage で **Request Changes** を 3 回行うと、質問は何回目の改訂サイクルかを示し、3 つ目の選択肢 **Accept as-is**（「Approve it as it is and move on」（このまま承認して先へ進む）と説明されます）を追加します。

**Accept as-is** は、文書をそのままで stage を承認し、workflow を進めます。完璧を求めて良いものを逃す場合の、無限の改訂ループを防ぎます。

### 有効になる条件

| 改訂サイクル | 何が起こるか |
|----------------|-------------|
| 1 回目 | 標準の 2 択ゲート |
| 2 回目 | 標準の 2 択ゲートに、注記「After one more revision, an 'Accept as-is' option will become available.」（もう 1 回改訂すると 'Accept as-is' が使えるようになります）を追加 |
| 3 回目以降 | Accept as-is を含む 3 択ゲート |

改訂回数は、次の stage に移るとリセットされます。AI-DLC はこれをチャットではなく作業の記録に保持するため、停止して再開しても、新しいチャットで続けても保たれます。

---

## スキップした stage を追加する選択肢

**Ideation** と **Inception** の phase では、承認ゲートに、以前スキップした stage を workflow に戻す条件付きの選択肢が含まれることがあります。

```
▸ How would you like to proceed?
  (1) Approve - Continue to Scope Definition
  (2) Request Changes - Provide revision feedback
  (3) Approve, and add Market Research next - Include Market Research, which was skipped, and start it now
```

この選択肢は次の場合にだけ現れます。
- 現在の stage が Ideation か Inception にある
- 先の stage が scope のルーティングでスキップされた
- スキップされた stage が現在の文脈に関係する

選ぶと、この stage を承認し、スキップした stage を plan に追加します。追加した stage は次に実行されます。

---

## stage のスキップと移動<a id="skipping-and-navigating-stages"></a>

承認ゲート以外にも、移動の手段があります。

| コマンド | 効果 |
|---------|--------|
| `/aidlc --stage <name>` | 特定の stage にジャンプする（途中の stage は `[S]` になる） |
| `/aidlc --phase <name>` | phase の先頭にジャンプする |

詳しくは [Session Management](11-session-management.md) と [CLI Commands](12-cli-commands.md) を参照してください。

---

## ファイルを自分で編集する<a id="editing-files-yourself"></a>

どの成果物も手で編集できます。次に何が起こるかは、現在の位置によります。

| いつ編集するか | することは | 表示されることは |
|---|---|---|
| stage の質問への回答 | **I'll edit the file** を選び、`[Answer]:` の行を埋めて、終わったと agent に伝える | agent が回答を読み、そこから先へ進む。summary confirmation が on の場合は、まず要約を確認する |
| 承認待ちのコード plan | **I'll edit the files** を選び、plan やテスト指示を変更して（または `code-generation-questions.md` に回答を書いて）、終わったと agent に伝える | 編集した plan がそのまま承認され、構築が始まる。編集中、agent はそれらのファイルを書けない。編集で plan の Testing Contract ブロックが壊れた場合は、agent が修復して、構築してよいかを一度尋ねる |
| 現在の stage で、ゲート前にすでにレビューされた成果物 | ファイルを編集して先へ進む | Guard Policy が `relaxed` か `off`（ほとんどの scope）の場合、ファイルが変わったと 1 行で伝えられ、編集は監査証跡に `CHANGE_ACCEPTED` として一度記録され、実行は続く。`strict` の場合、古いレビューは編集後のファイルをカバーしないため、ゲートの前に現在の内容でもう一度だけレビューされる。この追加レビューは一度だけで、その後に再び編集すると agent は停止して伝え、あなたは **Request Changes** を選んでレビューをやり直す |
| すでに完了した stage の成果物 | ファイルを編集して先へ進む | 自動では何も再実行されず、後の stage は編集後のファイルを読む。[stage の完了後](#after-a-stage-is-finished) を参照 |
| セッションの合間 | ファイルを編集し、`/aidlc` で再開する | 次にファイルがチェックされるとき、同じ規則が適用される |

ファイルが変わり実行が続くと伝えられた場合、それが記録のすべてです。手で記録するものはありません。`strict`、`relaxed`、`off` の働きは [Guard Policy](13-customization.md#guard-policy) を、plan での停止そのものは [Plan approval](13-customization.md#plan-approval) を参照してください。

### stage の完了後<a id="after-a-stage-is-finished"></a>

完了した stage のファイルへの編集は、依頼しない限り、再レビューも再承認もされません。

- **警告するもの。** Guard Policy が `strict` の場合、完了した stage について AIDLC が追跡する stage の文書を編集すると、次のステップで、どの完了済み stage が遅れているか、やり直すには何と言えばよいかを一度だけ伝えます。`relaxed` と `off`（ほとんどの plan の既定）では、編集はあなたのものとして受け入れられます。次のステップはどの stage も遅れているとは指摘せず、編集したファイルがレビュー済みの文書か確認済みの質問ファイルだった場合にだけ、一度伝えます。追跡中の文書がなくなった場合は、どのポリシーでも指摘されます。`/aidlc --status` は、下流で影響を受ける stage を一覧表示します。プロジェクトフォルダの移動、名前変更、コピーは、それらの文書を何も変えないため、警告は出ません（それでも出る場合は [Artifacts Reference](14-artifacts-reference.md) を参照）。警告は助言であり、停止ではありません。検証記録なしで完了した stage（たとえば古い AIDLC リリースによるもの）には警告が出ず、`/aidlc --status` にも載りません。
- **警告しないもの。** アプリケーションコードはこの方法では追跡されないため、Code Generation の後に変更しても警告は出ません。
- **もう一度確認してもらうには。** 影響を受ける最も早い stage（アプリケーションコードなら Code Generation）に `/aidlc --stage <name>` で戻ります。その stage と plan 内のそれ以降のすべての stage が再び開きます。ファイルは残るので、以前のファイルを見つけた再開 stage は、それぞれ **Keep**（保持）、**Modify**（修正）、**Redo from scratch**（最初からやり直し）のいずれかを尋ねます。Keep はファイルの再生成を省くだけで、チェックは省きません。stage に必要なレビューや承認は引き続き行われます。変更を反映させたい箇所では Modify か Redo を選んでください。Code Generation のレビューは、Unit の source manifest に載っているアプリケーションファイルだけを対象にするため、手で追加または移動したファイルは、そこに載るまでレビューされません。Modify を選ぶときは、追加または移動したファイルと、それが属する Unit を伝えてください。Unit のない作業（たとえば bugfix や refactor の scope）には source manifest がないため、承認する前に、アプリケーションコードの手編集は自分で確認してください。自動実行に設定した Construction のチェックポイントは、自動のままです。

---

## 進捗の追跡

別の stage に進む承認の後、進捗の行が表示されます。同じ実行例から:

```text
Progress: 1 of 19 stages done. Next: Feasibility & Constraints.
```

これは次を示します。
- Initialization の後に plan が実行する stage 全体に対する進捗（作業開始時に
  表示された数）
- 次の stage の名前

短い plan では、数はその plan のものになります。

---

## 次のステップ

- [Your First Workflow](02-your-first-workflow.md) — 実際の流れの中で対話モードを見る
- [State and Audit](10-state-and-audit.md) — 決定の追跡方法
- [Session Management](11-session-management.md) — resume、redo、jump
- [Glossary](glossary.md) — 用語のリファレンス
