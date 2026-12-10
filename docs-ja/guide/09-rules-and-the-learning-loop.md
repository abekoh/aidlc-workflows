# rule と learning loop

rule は、プロジェクトで agent がどう働くかを形作る、永続的な文章の指示です。learning loop は、その rule が書かれる仕組みです。workflow 中に agent を修正し、stage の承認ゲートでその修正を確認すると、フレームワークがそれを保存するので、同じ修正が二度と必要になりません。

この章は利用者向けの案内です。rule がどこにあるか、5 つの層がどう重なるか、learning loop が修正をどう取り込むか、そして Sensor が rule と並んで決定論的なセカンドオピニオンをどう与えるかを扱います。スキーマレベルの仕組みについては、各段階で Developer Reference へのリンクを示します。

---

## rule の概要

rule は、アクティブな space の memory 層 `aidlc/spaces/<active-space>/memory/` にある Markdown ファイルです。workspace のルートにある、手で編集できる一組で、すべての harness がネイティブの取り込み方法で読みます（Claude の `@` インポートの stub、Kiro CLI の resources や IDE の steering、Codex では engine のステップごとの rule 配信、Cursor の常に適用される `.cursor/rules/aidlc.mdc` rule、opencode の `instructions` glob、Copilot の `AGENTS.md` の `@` インポート）。各ファイルは、その scope にちなんだ名前を持ちます。

```
aidlc/spaces/<active-space>/memory/
├── org.md                 # framework + organization-wide defaults
├── team.md                # your team's affirmed practices
├── project.md             # this project's specialization
└── phases/
    ├── ideation.md
    ├── inception.md
    ├── construction.md
    └── operation.md
```

ファイル内に `scope:` フィールドはありません。scope はファイル名で決まります。`org.md` はフレームワークの既定（trunk ベースの開発、テストの姿勢、walking-skeleton の方針）を持ちます。`team.md` はチームが承認したことを保持します。`project.md` はこの 1 つのプロジェクトに固有のことを保持します。4 つの `phases/<phase>.md` ファイルは、その phase のすべての stage に適用される rule を持ちます。たとえば inception の phase の rule は、すべてのアーキテクチャ決定に少なくとも 2 つの代替案を文書化することを求めます。

各ファイルは、話題ごとの見出し（`## Way of Working`、`## Testing Posture`、`## Deployment`、`## Code Style` など）の下の平文です。読むことも手で編集することもでき、フレームワークは learning loop を通じて書き込みます。

スキーマ、ファイル名と scope の対応表、resolver の仕組みは、Developer Reference の [Rule System](../../docs/reference/08-rule-system.md) に記載されています。

---

## 5 層の連鎖

rule は、workflow の開始時に 5 層の連鎖で解決されます。

```
org → team → project → phase → stage
```

このモデルは **厳密に追加のみ** です。適用されるすべての rule が agent の context に現れ、実行時に黙って捨てられたり上書きされたりすることはありません。org の既定、チームの practices、プロジェクトの特化が連結されます。stage はすでに phase を宣言しているため、対応する phase の rule が付きます。（5 番目の層である stage ごとの rule は、将来のリリース用に予約されています。）

これは以前の版からの意図的な変更です。`overrides:` ブロックも `enforcement:` キーワードも、もうありません。適用されるすべての層が同時に存在し、実行時の resolver に調停させるのではなく、orchestrator が受け入れ時に、保持する学びの矛盾を確認するよう求められます（下の [受け入れ時の矛盾確認](#admission-time-conflict-checks) を参照）。

連鎖の **選択** は、フレームワークが stage の定義、rule、sensor を 1 つのグラフにコンパイルするときに **一度だけ** 解決されます。workflow はそのコンパイル済みグラフを読みます。グラフはどの rule ファイルが各 stage に適用されるかを記録し、engine は実行の途中でディレクトリの連鎖をたどり直しません。ただし、ファイルの **内容** は固定されません。各 stage の実行前に、engine は選択されたファイルの現在の本文を読んで配信します。このコンパイルの境界は、plane モデルが説明するものと同じです。この章の末尾の [plane: 全体の組み立て](#planes-how-it-fits-together) を参照してください。

---

## learning loop

learning loop は、一度きりの修正を永続的な rule に変える仕組みです。ほとんどの stage の実行は何も追加せず、それは健全なことです。loop が働くのは、stage で agent を修正したときか、次回のために何かを残すよう頼んだときだけです。

learnings が on の場合、loop にはあなたが目にする 3 つの場面があります。agent を修正する（または何かを残すよう頼む）、agent がその修正を次回のために残すか一度だけ尋ねる、残したものをフレームワークが書き込む、です。何も修正していなければ何も尋ねられず、stage は要約からそのまま承認の質問に進みます。learnings が off の場合は、これらは何も実行されず、日記も残りません。

### memory.md の日記

learnings の儀式が on の場合、フレームワークは stage の実行中、intent の record dir `aidlc/spaces/<space>/intents/<YYMMDD>-<label>/` の下の `<record>/<phase>/<stage>/memory.md` に、観察の記録を書き続けます。Unit ごとに一度実行される stage は、Unit ごとに 1 つを、その Unit の文書の隣の `<record>/construction/<unit>/<stage>/memory.md` に持ちます。そのため `construction/` には、Unit のフォルダと、一度だけ実行される stage（Build and Test、CI Pipeline）のフォルダがあります。これらを移動した更新より前に始まった作業は、メモを元の場所に保ち、引き続き読まれます。engine は run-stage の directive を発行するときに同梱のテンプレートからこれを作成し、orchestrator があなたに代わって管理します。手で編集することはありません。エントリは 4 つの標準の見出しの下に入ります。

- **Interpretations** — stage の文章が曖昧な箇所で agent がした選択
- **Deviations** — agent が意図的に stage の文章から外れた箇所とその理由
- **Tradeoffs** — 検討した代替案と選んだ理由
- **Open questions** — 次の実行の前に確認すべきこと、またはまだ不確かな文脈

各エントリにはタイムスタンプが付きます。日記は agent 自身の推論についての stage の記録で、残すものとしてあなたに提示されることはありません。

### 修正の後の質問

agent を修正した stage の承認の質問の前に、次回も有効になる各修正について、あなたの言葉で尋ねます。

- stage の承認で変更を依頼し（Request Changes）、agent がそれを行った場合。質問は、承認が再び尋ねられる前に来ます。
- または、agent の作業中の行動や前提を、自分の言葉で修正した場合。

一度きりの修正（打ち間違い、名前の誤り、1 つの値）については尋ねません。agent を修正したか、それが次回も有効かどうかは、他の返答と同じように、agent があなたの言葉を読み取って判断します。単語の一覧で決めるのではありません。各修正は一度だけ尋ねられます。

agent に何かを残すようはっきり頼んだ場合（「approve, and next time use the shared fixtures」）、agent は質問せずに保持し、どこに入れたかを 1 行で伝えます。チームを指定しない限りこのプロジェクトの rule で、移動や削除ができます。

### 画面の例

Intent Capture の承認で、在庫品目を SKU と呼ぶよう agent に伝えた後の画面です（短縮し、罫線の文字は平文にしています）。

```text
 Keep for next time
 You asked me to call a stock item a SKU in every document, never a product. Keep that for next time?
 > 1. Yes, for this project
   2. Yes, for the team
   3. No
```

**Yes, for this project**（はい、このプロジェクトに）を選ぶと、`aidlc/spaces/default/memory/project.md` の末尾に、agent があなたの修正から言葉にした practice の行が入ります。

```text
## Corrections
...
- Call a stock item a SKU in every document, never a product. (learned 2026-10-13) <!-- cid:... -->
```

また、監査の shard にはそのための行が入ります。

```text
## Rule Learned
**Timestamp**: 2026-10-13T10:41:30Z
**Event**: RULE_LEARNED
**Stage**: intent-capture
**Candidate-ID**: c1
**Content-Hash**: 3a3aa8df...
**Destination**: <project-dir>/aidlc/spaces/default/memory/project.md
**Heading**: ## Corrections
**Source**: user_addition
```

AI-DLC が読む値を設定する保持行（`## Testing Posture` の下の `Methodology: tdd` や `Ordering: ...`、`## Guard Policy` または廃止された `## Change Control` の下の `Mode: strict`）は、代わりに日付を `<!-- learned 2026-10-13 -->` として持つので、値はあなたが残したとおりになります。

保持した行は、[次の適用可能な stage から有効](#applies-from-the-next-applicable-stage) で説明するとおり、次の stage から有効になります。

### 保持した学びの行き先

ファイルパスや見出しを選ぶ必要はありません。残した修正は、`aidlc/spaces/<active-space>/memory/project.md`（**Yes, for this project**）か `memory/team.md`（**Yes, for the team**）に、agent が選んだ話題の見出し（`## Corrections`、`## Testing Posture`、`## Forbidden`）の下の practice として入ります。

既定の scope は **project** です。教訓がこの 1 つのプロジェクトを超えて当てはまる場合は、**Yes, for the team** で保持する学びを `memory/team.md` に広げます。org に広げる経路はありません。org の rule はフレームワークに同梱されるか、別のプロセスで組織が作成するため、learning loop が org の scope に書くことはありません。最も狭い scope を既定にすることで、1 つのプロジェクトの想定外の出来事が、誤って組織全体の rule になることを防ぎます。

確認された学びは practice そのものです。practices-discovery が承認するのと同じ、アクティブな space の memory ファイル（`aidlc/spaces/<active-space>/memory/project.md`、`team.md`）に入ります。別立ての `*-learnings.md` はありません。これらのファイルへの 2 つの経路は、ライフサイクルが異なります。practices-discovery はセクション全体を決定論的に承認し、learning loop はゲートを通じて、日付と話題の見出しを持つエントリを 1 件ずつ追記します。

保持する学びが rule ではなく **sensor の結び付け** である場合（stage の出力に新しい決定論的なチェックを発火させたい場合）、フレームワークは 2 つの書き込みを原子的にインストールします。sensor の manifest を scaffold し、新しい sensor の id を元の stage のインポート一覧に追記します。質問、あなたの回答、結果のファイル書き込みは、それぞれ監査の行を残します（書き込みの行は `RULE_LEARNED` か `SENSOR_PROPOSED`）。そのため、rule が黙ってインストールされることはありません。

### 受け入れ時の矛盾確認<a id="admission-time-conflict-checks"></a>

保持する学びがディスクに書かれる前に、ゲートのプロトコルは、`memory/org.md` の対応するセクションと比較するよう orchestrator に求めます。これはセクション単位の LLM による確認です。提案されたエントリが org の rule と矛盾する場合、orchestrator は矛盾する文をその場で引用し、エントリを修正するか、飛ばすか、org の rule の所有者にエスカレーションするかを尋ねます。矛盾がないと確認されたものか、利用者がエスカレーションを選んだものだけが、決定論的な書き込み処理に渡されます。`aidlc-learnings.ts persist` は `org.md` を独自に見ることはなく、矛盾を判断せず、渡された選択を受け入れます。したがって org との矛盾のエスカレーションは、resolver の入力の一貫性を保つための監査の補助であり、強制の境界ではありません。

practices-discovery の承認ゲートは、この org との矛盾確認を実行しません。その反映は、あなたの承認で正当化される決定論的なセクションの置き換えです。また、team や project の rule がすでにディスクにある *後で* org のポリシーが変わった場合、`/aidlc --doctor` が要求に応じて、ずれの可能性を示します。`org.md` も埋めている見出しのセクションが埋まっている team または project のファイルごとに、ファイルと見出しを挙げ、そこの org のセクションの最初の文を引用するので、あなた（または agent）が食い違いかどうかを判断できます。比較するのは見出しで、意味ではありません。doctor のチェックは助言で、ブロックすることはありません。2 つの doctor の助言行は、[CLI Commands](12-cli-commands.md) と [Troubleshooting](15-troubleshooting.md) で説明しています。

### 次の適用可能な stage から有効<a id="applies-from-the-next-applicable-stage"></a>

保持した学びは、すでに選択されている rule ファイル（`project.md` か `team.md`）に追記され、engine は stage の配信のたびに、選択されたファイルの現在の本文を読みます。そのため学びは、**現在の** workflow の次の適用可能な stage で agent に届きます。取り込んだ stage ではあなたの修正はすでに会話で伝わっており、以降のすべての配信に、書かれた rule が含まれます。後の workflow も受け取ります。

次のコンパイルを待つのは **選択** です。まったく新しい rule ファイルが連鎖に入ることや、新しい Sensor が結び付いて発火することは、次に stage グラフがコンパイルされたときにだけ起こります。これはルーターが BGP から得る安定性と同じです。コンパイル済みの選択は、パケットの転送中に再計算されません。選択されたファイル内の rule の *本文* は stage ごとに新しく読まれるので、残した修正が残りの実行で遊んでいることはありません。

---

## 実例: 銀行のプロジェクト

具体的な流れを追うと、loop の全体が分かります。

Sam は銀行のプロジェクトで `/aidlc feature` を実行します。workflow は `requirements-analysis` に到達します。Sam は「the transaction shouldn't duplicate on retry」（再試行で取引が重複してはならない）という関係者向けのメモを書きます。ここでの意味は、銀行の取引、つまり処理中の支払いです。product agent は「transaction」をデータベースのトランザクションと読み、メモを ACID の意味論の要件と解釈します。Sam はそれを修正します。agent は成果物を更新して続けます。

フレームワークの何も、これを予測していませんでした。銀行独自の用語についての rule はなく、一般用語とドメイン用語の衝突を捉える sensor もありません。agent は単に曖昧さに出会ったのです。

**1. 数えられるのは Sam の修正です。** Sam の言葉（「transaction」は処理中の支払いを意味する）は、プロジェクト全体に通用する形で agent の前提を修正します。それについての agent 自身の日記の行は stage の記録に残り、そこから何も提示されることはありません。

**2. 一度だけ尋ねます。** stage が終わります。承認の質問の前に agent は尋ねます。「You asked me to read 'transaction' as the payment being processed, not a database write. Keep that for next time?」（'transaction' はデータベースの書き込みではなく処理中の支払いと読むよう依頼されました。次回のために残しますか）。Sam は **Yes, for this project** を選びます。承認の質問でも Sam は「approve, and next time always say 'bank customer' for the banking customer entity」と言います。agent は 2 度目の質問なしでそれも保持し、このプロジェクトの rule の `memory/project.md` に入れたことを 1 行で伝えます。

**3. 矛盾確認が実行されます。** orchestrator は、セクション単位の LLM の確認として、両方のエントリを org の practices（`memory/org.md`）と比較します。「transaction」も「bank customer」の用語も org の rule で扱われていないため、両方とも通ります。決定論的なツールは、出所情報とともに両方の行を `memory/project.md` に書き込み、監査ログはそれぞれに `RULE_LEARNED` イベントを記録します。

**4. 現在の workflow が引き継ぎます。** stage は承認され、workflow は `user-stories` に進みます。`memory/project.md` はすでにこの workflow のコンパイル済みの選択に含まれ、engine は stage の配信のたびに本文を読み直すので、`user-stories` 以降、新しい行はこの実行の残りで agent の context に入ります。

**5. 後の workflow も受け取ります。** その日の後で Sam は `/aidlc bugfix` を実行します。`memory/project.md` はすべての stage の選択に含まれる（org、team、project のファイルはすべての stage に付きます）ので、bugfix の workflow の最初の stage から、agent は「transaction」が支払いを意味し、顧客のエンティティが「bank customer」であることを知っています。

コストは一度だけ支払われ（質問 1 つ、ファイル書き込み 1 回）、ディレクトリをたどるときのファイル 1 つ分の代償で、以降のすべての workflow で見返りがあります。

---

## Sensor: 決定論的なセカンドオピニオン

rule は agent が読む文章です。Sensor は、agent が stage の出力を書くと自動的に実行される決定論的なチェックです。rule が「user stories は Given/When/Then 形式に従う」と述べるなら、sensor は、必須の見出しが実際にファイルにあることをバイト単位で検証できます。rule は stage に向けて agent に前もって与え、sensor は agent が実際に作ったものをフィードバックします。

### sensor の発火の仕組み

agent が stage 中に出力ファイルを書くか編集すると、PostToolUse hook がその stage に適用される sensor を確認し、一致するものを実行します。一致はファイルの形で判定します。コード品質の sensor は `**/*.{ts,js}` を解析すると宣言するので、TypeScript と JavaScript の書き込みでだけ発火します。どの stage の出力でも発火する文書の形の sensor は、フィルタを省きます。ゲートで発火する sensor（下の表の最初の 4 つ）は、代わりに stage が承認ゲートに到達したときに、stage の宣言した出力ファイルのうちフィルタが受け付けるものごとに一度実行されます。その助言のチェックは、それ以前にも一度実行されます。stage の文書が書かれてレビュー（レビューのない stage ではゲート）に回されるときです。agent はまず指摘を受け取って自分のミスを直すので、レビューとゲートは整えられた文書を見ます。ゲートが Construction の自律でツール自身が承認するものである場合、そこで実行されるのはブロックする sensor だけです。助言の指摘は読む人がいないためです。workflow 中に sensor を手で呼び出すことはありません。stage の書き込みとゲートに付随して動きます。

同梱の 6 つの sensor は **助言** です。失敗すると、監査の行と、何が欠けているかを正確に示す詳細ファイルを作りますが、stage の承認ゲートをブロックしたり workflow を止めたりしません。ゲートが開くと、agent はどのチェックが stage の出力にまだ指摘を報告しているかと、実行できなかったチェック（スクリプトがクラッシュしたか起動できず、何も確認していないもの）を 1 行で伝えるので、それを踏まえて判断できます。Sensors を off にしている場合、チェックについては何も言われません。

追加する sensor は、代わりに **ブロッキング** にもできます（manifest の `default_severity: blocking`）。ゲートのブロッキング sensor が通らないと、ゲートは開きません。agent は **Fix findings**（指摘を修正）か **Override blocking sensors**（ブロックする sensor を上書き）を提示し、上書きはあなたの選択として記録されます。自律の Construction では、代わりに実行がそこで停止し、上書きを選ぶと、まず Construction を各 Bolt で承認を待つ状態に戻します。[Sensor System](../../docs/reference/07-sensor-system.md) を参照してください。

### 監査ログに表示されるもの

sensor の活動は、intent の `audit/` shard に `Sensor Fired`、`Sensor Passed`、`Sensor Failed` の行として、スクリプトがクラッシュしたか起動できなかったチェックは `Sensor Could Not Run` の行として現れます。失敗の行は詳細ファイル（たとえば `<record>/.aidlc-engine/sensors/intent-capture/claim-sources-0719478d.md`。sensor 名と行にある fire id にちなむ名前）にリンクし、具体的な欠落（欠けた見出し、参照されていない上流の成果物、lint エラー）を列挙します。通ったチェックは、上の実行例のように次のような行を残します。

```text
## Sensor Passed
**Timestamp**: 2026-10-13T10:41:35Z
**Event**: SENSOR_PASSED
**Fire id**: 0d3ee5cc
**Sensor ID**: claim-sources
**Stage slug**: intent-capture
**Output path**: aidlc/spaces/default/intents/261013-inventory-api/ideation/intent-capture/intent-statement.md
**Duration ms**: 190
```

監査ログは [State and Audit](10-state-and-audit.md) で扱います。

### 6 つのフレームワーク sensor

フレームワークには 6 つの sensor が同梱されています。

| Sensor | 発火の対象 | チェック内容 |
|--------|----------|--------|
| `claim-sources` | Intent Capture の record dir の出力 | すべての主張に目に見える出典タグがある。登録された説明、workflow の scope、memory の本文が正となる入力と一致する。残した前提が明示的な確認と正確に一致する |
| `required-sections` | record dir の任意の markdown 出力と、reverse-engineering の `codekb/` ファイル | チームが `memory/templates/` にテンプレートを書いたか plugin がそこに同梱した場合、出力がそのテンプレートの `##` 見出しを含む。テンプレートがなければ何も必須でない |
| `upstream-coverage` | record dir の任意の markdown 出力と、reverse-engineering の `codekb/` ファイル | stage の成果物（一組として評価）が、stage が必須（`required: true`）または `cited: true` と宣言する各上流の成果物を、slug、wikilink、生成した stage のディレクトリパスで参照する |
| `traceability` | `traceability.json` の stage 成果物 | 安定した上流の ID が宣言されカバーされ、状態と対象が有効で、決定論的な下流の対象が存在する |
| `linter` | `.ts` / `.js` のコード出力 | 設定した linter（既定は ESLint）をラップする |
| `type-check` | `.ts` / `.tsx` のコード出力 | 設定した型チェッカー（既定は `tsc`）をラップする |

各 stage は、自分の出力でどの sensor が発火するかを宣言します。独自の sensor も追加できます。`.claude/sensors/` の下に manifest を作成し、実行すべき stage にその id を追加します。ゲートで確認すれば、learning loop が sensor をインストールすることもできます。manifest の形式、stage ごとの対応表、作成手順は [Sensor System](../../docs/reference/07-sensor-system.md) にあります。自分のプロジェクトに追加する方法は [Customization](13-customization.md) を参照してください。

---

## plane: 全体の組み立て<a id="planes-how-it-fits-together"></a>

plane を意識せずに、上のすべてを使えます。ただし基礎となる設計は、ネットワークの規律を借りています。それに名前を付けると、コンパイルの境界、つまり workflow の開始時に固定されるものと、実行中に読まれるものが、すっきり理解できます。

現代のルーターは仕事を 3 つの plane に分けており、AI-DLC もこの分割を反映しています。

- **Control plane** — 何を実行すべきかの *スキーマ*。stage の定義、rule、sensor。ネットワークの言葉では経路計算で、設定を元に、何がどこに適用されるかを決めます。control plane は一度だけ動くので、遅くても賢くても構いません。
- **Data plane** — *実際の実行*。stage の実行、agent の呼び出し、intent の record dir のファイル。ネットワークの言葉ではパケット転送で、高速に、繰り返し、参照で行います。data plane は解決済みの答えを読み、導き直しません。
- **Management plane** — *観察と設定* の面。`/aidlc --doctor`、監査ログ、`CLAUDE.md`。人間の速さで、ここで設定し、ここで問い合わせます。

control plane は rule と sensor を **一度だけ** グラフにコンパイルし、data plane は残りの実行でそのグラフから解決済みの答えを読みます。コンパイル済みの答えは *選択*、つまりどの rule ファイルと sensor がどの stage に付くかです。選択された rule ファイルの本文は配信時に読むので、すでに選択されたファイルの保持した学びは、再コンパイルなしで次の stage に届きます。新しいファイルや新しい Sensor の結び付けは構成の変更なので、次のグラフのコンパイルを待ちます。その結果、再現可能な実行と、再起動後のきれいな回復が得られます。

利用者として触れるのは、たいてい 1 つの横断的な断面です。workflow の実行、学びの取り込み、チームの practices のカスタマイズ、起きたことの監査です。各断面は、あなたに plane を考えさせることなく、下の plane に触れます。完全なモデル、コンパイルの境界、回復の性質は [Plane Architecture](../../docs/reference/02-plane-architecture.md) に、そこから生成されるテレメトリの成果物は [Runtime Graph](../../docs/reference/13-runtime-graph.md) に記載されています。

---

## 次のステップ

- [Knowledge](08-knowledge.md) — agent の振る舞いを（制約するのではなく）情報で支える 2 階層の knowledge の仕組み
- [Customization](13-customization.md) — rule の追加、sensor の追加、loop の拡張、stage や agent の追加
- [Interaction Modes](07-interaction-modes.md) — stage 中の修正の仕方
- [State and Audit](10-state-and-audit.md) — learning loop のイベントの記録方法
- [CLI Commands](12-cli-commands.md) — doctor の rule のずれと対になる coverage の助言行
- [Rule System](../../docs/reference/08-rule-system.md) · [Sensor System](../../docs/reference/07-sensor-system.md) · [Plane Architecture](../../docs/reference/02-plane-architecture.md) — スキーマと設計レベルのリファレンス
- [Glossary](glossary.md) — 用語のリファレンス
