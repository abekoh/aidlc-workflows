# セッション管理

1 つの workflow は、複数の harness セッションにまたがることがあります。AI-DLC は進捗をすべてディスクに保存するので、いつでも再開、やり直し、ジャンプ、新規開始ができます。

> **harness に関する注記。** セッションの再開はすべての harness で動きます（状態は harness ではなく
> intent の record dir にあります）。セッションの*ライフサイクルイベント*は異なります。Claude Code は
> `SESSION_STARTED/RESUMED/ENDED` と `SESSION_COMPACTED` を発行します。Kiro CLI が発行するのは
> `SESSION_STARTED` だけです。Kiro IDE は `SESSION_STARTED` を発行し、プロンプトが以前のチャットに
> 戻ったときには `SESSION_RESUMED` を発行します。Codex は `SESSION_ENDED` を推定し、その後
> compact-source の `SessionStart` を通じてミッションを再注入します。[他の harness で動かす](harnesses/README.md)を参照してください。

---

## 再開の流れ

新しいセッションで引数なしの `/aidlc` を実行し、アクティブな intent の `aidlc-state.md` が存在する場合、AI-DLC は `/aidlc --resume` と同じように、作業が止まった箇所から続けます。作業が止まった時点で回答待ちの質問があれば、AI-DLC は同じ文言でもう一度尋ね、回答を待ってから先に進みます。待っている質問がなければ、どこから再開したかを伝えます。チームメイトが未回答のまま残した質問も同じです。そのプロジェクトを clone して、AI-DLC が示す進行中の作業からそのチームメイトの作業を選ぶと、先に進む前にその質問が尋ねられます。別のことをしたい場合は、そう伝えてください。現在の stage のやり直し、stage へのジャンプ、新規開始ができます。

```mermaid
flowchart TD
    START(["/aidlc invoked"])
    MODE{"Invocation"}
    STATE_EXISTS{"aidlc-state.md\nexists?"}
    RESUME_STATE{"aidlc-state.md\nexists?"}
    PARKED{"Workflow parked?"}
    UNPARK["Clear park marker"]
    CONTINUE["Continue current stage"]
    OTHER["You ask to redo, jump,\nor start fresh"]
    JUMP["Jump to named stage"]
    NO_STATE["Error: no workflow state"]
    SCOPE_DETECT["Propose a plan,\nstart new workflow"]

    START --> MODE
    MODE -->|"bare /aidlc"| STATE_EXISTS
    MODE -->|"/aidlc --resume"| RESUME_STATE
    MODE -->|"/aidlc --resume --stage"| JUMP
    STATE_EXISTS -->|Yes| PARKED
    STATE_EXISTS -->|No| SCOPE_DETECT

    RESUME_STATE -->|No| NO_STATE
    RESUME_STATE -->|Yes| PARKED
    PARKED -->|Yes| UNPARK --> CONTINUE
    PARKED -->|No| CONTINUE
    CONTINUE -.->|"any time"| OTHER

    style START fill:#e1bee7,stroke:#7b1fa2,color:#000
    style OTHER fill:#bbdefb,stroke:#1565c0,color:#000
    style CONTINUE fill:#c8e6c9,stroke:#388e3c,color:#000
    style NO_STATE fill:#ffcdd2,stroke:#c62828,color:#000
```

<!-- Text fallback: bare /aidlc with state carries on like /aidlc --resume; you can ask to redo, jump, or start fresh at any time; without state it starts with a plan proposal. /aidlc --resume with state clears a park marker if needed and continues directly; without state it errors. /aidlc --resume --stage jumps to the named stage. -->

コマンドから park するには `/aidlc park` を使います。engine が park コマンドを指定し、conductor がどこで止まったかを報告します。`/aidlc --resume` で再び始められます。

### やり直し、ジャンプ、新規開始

引数なしの `/aidlc` は、最後のチェックポイントから再開します。ほかの操作は、いつでも自分の言葉で依頼できます。

| 選択肢 | 起きること | 保持されるもの | 失われるもの |
|--------|-------------|-------------------|-------------|
| **最後のチェックポイントから再開** | 進行中の stage、または次の未実行の stage から続ける。セッションに task ツールがあれば、タスクのサイドバーは状態ファイルから再構築される。 | すべての artifact、状態、監査証跡 | 前のセッションのメモリ上の会話コンテキスト |
| **現在の stage をやり直す** | 現在の stage のチェックボックスをリセットし（`aidlc-jump.ts execute --direction redo` による）、最初から実行し直す。Construction が Unit を 1 つずつ進めていて、ある Unit に完了済みの作業がある場合、Redo はアクティブな Unit のステップだけを最初からやり直す。その Unit が一時停止中の場合や、サマリーの確認またはチェックポイントの承認を待っている場合も同じ。Code Generation では計画も対象になるため、計画は承認のために再び提示される（計画の承認が off の場合を除く）。 | ほかのすべての artifact と状態（Unit を 1 つずつ進めている場合は、ほかの Unit の完了済み作業も） | 現在の stage の完了ステータスと途中の作業（Unit を 1 つずつ進めている場合は、その Unit のステップ） |
| **stage へジャンプ** | 指定した stage へ飛ぶ（`next --stage <slug>` による）。前方へのジャンプの後、AI-DLC はどの stage を飛ばしたか、どう戻るかを 1 行で伝える。 | 既存のすべての artifact | 現在と目標の間の stage は `[S]`（skipped）になる |
| **新規開始** | 既存の intent と並行して新しい intent を始める（scope と説明を確認した後、`next --new-intent` による）。 | 既存の workflow の artifact、状態、監査証跡（そのまま残る） | なし。以前の intent は引き続き再開できる |

`/aidlc --resume --stage <slug>` は、明示された stage を目標として扱い、通常のジャンプの経路を通ります。

dispatch された ensemble の作業は、ディスク上の証拠から再開します。Practices
Discovery では、conductor は lead の下書きと既存のすべての
contribution ファイルを保持し、不足している quality/developer/devsecops の
spoke だけを dispatch してから、人へのインタビューと lead による統合へ進みます。
完了した spoke は繰り返しません。

Code Generation は計画のチェックから再開します。developer agent は
`code-generation-plan.md` の各ステップを、終えるたびにチェックします。ビルドが途中で
止まった場合（モデルやプロバイダーのエラー、エディターを閉じたなど）、同じ計画の次の
実行は最初の未チェックのステップから再開し、次のような 1 行が表示されます。
"Picking up unit-2's code at step 5 of 9 (1-4 done)."（unit-2 のコードを 9 ステップ中の
5 から再開、1-4 は完了）。何もチェックされていないが、最初のほうのステップが挙げる
ファイルは書かれている場合は、それらの後から再開します
（"(1-4 wrote their files)"）。コードは書かれているが、どのステップが完了したかを示す
ものがない場合は、"Picking up unit-2's code: the plan marks none of its 9
steps done, checking what is built."（計画の 9 ステップはどれも完了の印がないため、
何が作られているかを確認する）と表示され、developer は終わっているステップを
チェックします。developer は完了した各ステップが挙げるファイルを確認し、
そのステップが作るはずのファイルがない場合にだけやり直します。
Redo、Request Changes、計画の再承認では、ステップは最初からになります。新しいビルドの
開始時に計画のチェックは消去され、そのビルドがさらに中断された場合は、そのビルドが
付けたチェックだけが有効です。ビルド開始後に計画を編集した場合も最初からになります。
ビルド前に編集した計画は、ほかの計画と同じように途中から再開します。

---

## コンテキストの compaction

Claude Code は、コンテキストウィンドウがいっぱいになると、以前の会話コンテキストを自動的に要約します。これを **compaction** と呼びます。この実装には、compaction が起きても workflow の状態を保つための保護策があります。

### 保持されるものと失われるもの

| 保持されるもの | 失われるもの |
|-----------|------|
| record dir のすべての artifact（ディスク上のファイル） | メモリ上の会話コンテキスト（それまでの議論） |
| `aidlc-state.md`（stage の進捗、scope、プロジェクト情報） | まだファイルに書かれていない途中の作業 |
| `audit/` の shard（判断と操作の全履歴） | タスク ID（再開時に状態ファイルから再構築される） |
| | agent の persona コンテキスト（agent ファイルから再読み込みされる） |

### compaction の後に復旧する方法

1. `/aidlc` を実行します。AI-DLC は状態ファイルを読み、作業が止まった箇所から続けます
2. 進行中だった stage をもう一度実行させたい場合は、やり直しを依頼します。Construction が Unit を 1 つずつ進めている場合、再開時のコンテキストにはアクティブな Unit がいるステップ（例: `Current Step: code-generation for unit beta`）が示され、Redo はその Unit のステップだけをやり直します。ほかの Unit の完了済み作業は承認されたままです

compaction は、長いセッションでは普通に起きることです。状態ファイルとディスク上の artifact があるので、完了した作業は失われません。

---

## workflow の途中でモデルを変える<a id="changing-model-mid-workflow"></a>

実行中のチャット内で別のモデルに切り替えると、時間がかかり、多くのトークンを消費します。
新しいモデルは、回答する前に会話全体を読み直すためです。Claude モデルでは、会話の
プロバイダー側キャッシュは 1 つのモデルに属するため、何も引き継がれません。同じチャットで
effort レベルを変えた場合も、通常はキャッシュが破棄されます。

AI-DLC は必要なものをすべてディスクに保存しているので、新しいチャットで切り替えるほうが安く済みます。

1. stage の区切りで止めます。同じ返信で stage の承認と停止の依頼を行います。
   例: `Approved. Stop here for today.`。workflow は次の stage が始まる前に
   park されます（[対話モード](07-interaction-modes.md)を参照）。`/aidlc park` でも、
   現在の位置で park できます。
2. 新しいチャットまたはセッションを開き、そこで新しいモデルと effort を選びます。
   Kiro IDE では、チャットパネルの agent picker で **aidlc** agent も選んでください。
   新しいチャットは Kiro の Default agent で始まるためです
   （[Kiro IDE のチャットで AI-DLC を始める](harnesses/kiro.md#start-ai-dlc-in-a-kiro-ide-chat)を参照）。
3. `/aidlc --resume` を実行します。新しいチャットは、古い会話ではなくディスクから、
   保存された状態、artifact、監査証跡を読み、workflow が止まった箇所から
   続けます。

古いチャットで話し合ったがファイルに書かなかったことは、引き継がれません。そのため、
stage の終わりが最適なタイミングです。Codex CLI では、`/aidlc` の代わりに
`$aidlc` と入力します。どのモデルと effort を選ぶかは、
[モデルと effort の選び方](18-install-and-lifecycle.md#choosing-a-model-and-effort)を参照してください。

---

## stage のジャンプ

utility コマンドを使うと、workflow 内を前後にジャンプできます。

### 特定の stage へジャンプする

```
/aidlc --stage code-generation
/aidlc --stage 3.5
```

前方へジャンプすると、現在位置と目標の間の stage は `[S]`（skipped）になり、AI-DLC はどの stage を飛ばしたか、そして戻れることを 1 行で伝えます。例: "Moved to Code Generation; skipped User Stories. You can go back to Requirements Analysis any time."（Code Generation へ移動し、User Stories を飛ばした。Requirements Analysis にはいつでも戻れる）。後の stage は、飛ばした stage が書くはずだったファイルを前提にしている場合があります。

Construction が Unit を 1 つずつ進めている場合（unit-major。新しい作業のデフォルト）、ジャンプは依頼した時点で実行されます。アクティブな Unit がいるステップへジャンプすると、単にそのステップを続けます。アクティブな Unit がすでに終えたステップへ戻る場合、たとえば unit beta が Code Generation にいるときの `/aidlc --stage nfr-design` は、そのステップと以降のステップをその Unit についてだけ再び開きます（再び開かれた各ステップは、以前のファイルが見つかると Keep、Modify、Redo を提示します）。アシスタントはそれを 1 行で伝えます: "Reopened NFR Design for unit beta. alpha keeps its finished work. You can redo it for alpha too."（unit beta の NFR Design を再び開いた。alpha の完了済み作業は残る。alpha についてもやり直せる）。すべての unit を指定したり、Unit を名指ししたりすると、代わりにそれらの Unit について再び開きます。stage の承認がより後の per-unit ステップへ進んだ後でも、すべての Unit がビルドされた後でも同じです。Build and Test の時点で "go back to Code Generation for Unit 2 only"（Unit 2 だけ Code Generation に戻る）と依頼すると、その Unit の Code Generation だけが再び開かれ、ほかの Unit の承認は保たれて何も尋ねられず、その後 Build and Test がもう一度実行されます。"go back to Code Generation" のように stage 全体へ戻るジャンプは、その stage と以降の stage をすべての Unit についてやり直し、それより前の stage は保ちます。beta がステップの途中にあるときに別の Unit を名指しすると、まず beta のステップが一時停止され、アシスタントはこう伝えます: "Paused unit beta at Code Generation and reopened NFR Design for unit alpha. You can pick beta up again any time."（unit beta を Code Generation で一時停止し、unit alpha の NFR Design を再び開いた。beta はいつでも再開できる）。何も失われません。alpha がステップをやり直した後、beta は止まった箇所から再開します。beta に戻るよう依頼すれば、それより早く再開します。すべての Unit を自分で作業しているチームの main checkout（まだ誰も Unit を引き受けていない状態）では、Unit を名指しするジャンプは同じように扱われます。それが適用できない箇所で Unit を名指しした場合（Unit ごとに行わないステップ、または Construction のチェックポイントが off で、すべての Unit についてすでに承認されたステップ）は、そのことが率直に伝えられ、何も変わらず、アシスタントは代わりにすべての Unit について再び開くかを尋ねます。yes と答えるとそうなります。後のステップへ先にジャンプする場合、たとえば unit beta が NFR Requirements にいるときの `/aidlc --stage code-generation`（「設計はやめて、ビルドして」）は、beta だけを先へ進めます。Code Generation までの beta のステップは beta について skip され（ファイルは残ります）、ほかのすべての Unit は完了済み作業と承認を保ち、まだ開始していない Unit は、そこに到達したときに自身のステップを実行します。これは、どの Unit も完了済み作業を持たない段階の最初の Unit でも、すべての Unit を自分で作業しているチームの main checkout でも同じです。`/aidlc --stage <skipped step> --unit beta` は、beta について skip されたものを再び開きます。さらに先へジャンプする場合、たとえば Build and Test へのジャンプや、Construction を早めに抜けるための `/aidlc --phase operation` は、Unit が終えていないステップを skip します（ファイルは残ります。チームが Unit をビルドしている場合、チームのものは何も skip されません。Workshop Mode を参照してください）。Unit を自分でビルドしている場合、AI-DLC は Unit ごとに 1 行でそれらを示します。例: "Moved to Build and Test. Skipped for unit beta: Code Generation. Their files stay. You can go back to Code Generation any time."（Build and Test へ移動。unit beta について Code Generation を skip。ファイルは残る。Code Generation にはいつでも戻れる）。`/aidlc --stage <earliest skipped step>` は、skip されたものを再び開きます。

後方へジャンプすると、目標の stage と、計画内のそれ以降のすべての stage が `[ ]`（未開始）にリセットされ、順番に再び実行されます。AI-DLC は戻ってこられることを 1 行で伝えます。例: "Moved back to Requirements Analysis. You can return to Code Generation any time."（Requirements Analysis に戻った。Code Generation にはいつでも戻れる）。ジャンプがリセットするのは進捗の印で、ファイルではありません。artifact はディスクに残り、再び開かれた各 stage は、以前のファイルが見つかると、保持するか、修正するか、やり直すかを尋ねます。

### phase の先頭へジャンプする

```
/aidlc --phase construction
/aidlc --phase 3
```

これは、指定した phase の最初の stage へジャンプします。stage のジャンプと同じく、AI-DLC はどの stage を飛ばしたか、どう戻るかを伝えます。

### ジャンプと scope を組み合わせる

`--stage` または `--phase` は、`--scope` と組み合わせられます。

```
/aidlc --stage code-generation --scope bugfix
```

workflow がまだない場合は、指定した scope で新しい workflow を作成し、目標の stage へ直接ジャンプします。実行中の作業では、AI-DLC はまず scope を変更してから、新しい scope でジャンプします。一緒に入力した `--depth`、`--test-strategy`、`--guard-policy` の設定は、変更とともに適用されます。`--review` や `--sensors` などの ceremony のスイッチは、ジャンプの前に単独で設定してください。

---

## セッション skill<a id="session-skills"></a>

読み取り専用の 3 つの skill は、現在の workflow を変更せずに報告します。それぞれコマンドのように入力でき、`/` の skill picker に表示されます。

| Skill | 内容 | 出力先 |
|-------|--------------|--------|
| `/aidlc-session-cost` | 決定論的なコストの一覧（所要時間、stage の結果、memory のエントリー、sensor の発火、取り込んだ learnings）を表示する | ターミナルのみ |
| `/aidlc-replay` | その場にいなかった関係者向けに、何がなぜ決まったかを読みやすいセッションの経緯としてまとめる | ターミナルのみ |
| `/aidlc-outcomes-pack` | workflow を再実行せずにチームがシステムを引き継いで継続できるよう、引き継ぎ文書を生成する | `OUTCOMES.md` を書き出す |

**これらは読み取り専用です。** どれも workflow の stage ポインターを進めず、監査イベントも発行しないので、stage の途中を含め、いつ実行しても安全です。`/aidlc-session-cost` と `/aidlc-replay` はターミナルに表示するだけで、何も書き込みません。ファイルを書くのは `/aidlc-outcomes-pack` だけです（workspace のルートの `OUTCOMES.md`）。

**報告する数値はすべて data plane から直接取得されます。** 各 skill は、`runtime-graph.json` のマテリアライズドビューである `aidlc engine runtime summary --json` から数値を読みます。skill が推定したり数え直したりすることはありません。監査証跡と artefact から合成されるのは、数値の周りの文章（経緯の説明、判断の根拠）だけです。トークンの推定は意図的に提供していません。以前あったファイルサイズからトークンを見積もるヒューリスティックは当て推量だったため、削除されました。

```
/aidlc-session-cost      # quick "where are we" snapshot, any time
/aidlc-replay            # narrate the session for async review
/aidlc-outcomes-pack     # at workflow close - write the handover doc
```

たとえば、次は `mvp` の計画で Intent Capture を終えた直後の Claude Code の実行で `/aidlc-session-cost` を使った例です（一部省略）。

```text
  Scope:      mvp
  Duration:   17 min
  Stages
    Total:      5
    Approved:   4
    Failed:     0
    Pending:    1
  By phase
    initialization    3/3 approved
    ideation          1/2 approved, 1 pending
  Memory entries
    Total:            2
    Interpretations:  1
    Deviations:       1
    Trade-offs:       0
    Open questions:   0
  Sensors
    Fired:            9
    Passed:           9
    Failed:           0
    Could not run:    0
    Budget-override:  0
    Incomplete:       0
  Learnings captured
    From orchestrator:    1
    From user additions:  1
```

agent はこの後に 1、2 文を添えます。この例では、9 件のチェックがすべて通ったことと、合計はこれまでに開始した stage だけを対象にしていることです。

各 skill は、読み込むためのコンパイル済み `runtime-graph.json` を必要とします。workflow が最初の stage を開始する前に実行すると、"no session data yet"（セッションデータはまだない）という短いメッセージを表示して終了します。

**harness がスラッシュコマンドを公開していない場合。** `/aidlc-session-cost`、`/aidlc-replay`、`/aidlc-outcomes-pack` は skill なので、`/` の picker に skill を表示する harness（Claude Code、Kiro、Cursor など）でだけ、入力できるコマンドとして現れます。そうでない harness で `/aidlc-session-cost` と入力すると、無効なコマンドと報告されます。コストの一覧はそれでも利用できます。基になるコマンドを直接実行してください。これは skill が実行するものそのもので、すべての数値の出どころです。

```bash
aidlc engine runtime summary          # human-readable cost view
aidlc engine runtime summary --json   # machine-readable, same numbers
```

これは読み取り専用で、workflow のどの時点でも安全に実行できます。skill と同じく、コンパイル済みの `runtime-graph.json` が必要です。最初の stage 遷移の前に実行すると、"run a workflow first"（先に workflow を実行する）というメッセージを出して非ゼロで終了します。

---

## 次のステップ

- [状態の追跡と監査証跡](10-state-and-audit.md) — 状態ファイルの構造とチェックポイントの表記
- [skill と runner コマンド](17-skills.md) — 読み取り専用のセッションビュー（`/aidlc-session-cost`、`/aidlc-replay`、`/aidlc-outcomes-pack`）と runner ファミリー
- [CLI コマンド](12-cli-commands.md) — `--stage`、`--phase`、その他のフラグの完全なリファレンス
- [トラブルシューティング](15-troubleshooting.md) — compaction からの復旧と状態の破損
- [用語集](glossary.md): compaction、session の定義
