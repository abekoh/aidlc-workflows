# ほかの harness で実行する

AI-DLC は、harness に依存しない1つの core を、あなたが使う CLI 向けに展開したものです。
方法論（[phase と stage](../04-phases-and-stages.md)、[agent](../06-agents.md)、
[scope](../05-scopes-and-depth.md)、[承認ゲート](../07-interaction-modes.md)）は、
どの harness でも同一です。異なるのは *外殻* の部分で、ゲートの表示方法、subagent の
派遣方法、発火するセッションイベント、設定の置き場所です。ここの各章では、1つの
harness のインストール手順、前提条件、harness に依存しない方法論とは異なるいくつかの
挙動を扱います。

Onboarding は、各 harness のネイティブな指示ファイルとしてインストールされます。

| Harness | Onboarding ファイル |
|---------|-----------------|
| Claude Code | `.claude/CLAUDE.md`（完全な onboarding） |
| Kiro CLI と Kiro IDE | `.kiro/steering/aidlc-onboarding.md` |
| Codex CLI | `.codex/onboarding.md`（プロジェクトが信頼されている場合は、`.codex/config.toml` の `developer_instructions` 経由でも注入される） |
| Cursor | `.cursor/rules/aidlc-onboarding.mdc` |
| opencode | `.aidlc/onboarding.md` |
| GitHub Copilot | ルートの `AGENTS.md`（method の import を含む完全な onboarding） |

Kiro、Kiro IDE、Codex、Cursor、opencode は、harness に依存しないルート `AGENTS.md` の
ブロックを、インストール済みのほかの harness と共有します。各 harness 固有のセットアップは
上記のファイルに収まります。Copilot のルートの完全なブロックは、引き続き専有です。
また、異なる harness を共存させるには、engine ディレクトリも別々にする必要があります。

## まずインストールする

どの harness でも、初回に推奨する手順は、checksum を検証する native インストーラーを
実行してから `aidlc config` を実行することです。

```bash
tmp="$(mktemp -d)"
curl -fsSL \
  https://github.com/awslabs/aidlc-workflows/releases/latest/download/install.sh \
  -o "$tmp/install.sh"
sh "$tmp/install.sh"
rm -rf "$tmp"
cd your-project
aidlc config
```

インストーラーには、常にすべての harness の runtime が含まれます。`aidlc config --harness <name>` で、プロジェクトに設定する harness を選びます。ホスト側の前提条件は引き続き適用されます。Codex では、プロジェクトの hook を検出するために、
対象プロジェクトが Git リポジトリである必要があります。

Windows では、`install.ps1` をダウンロードし、その PowerShell ウィンドウで
`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force` を実行して
スクリプトを許可してから、`& $installer` を実行します。アカウントのスコープ、User PATH の
自動登録、`-NoModifyPath` については、[Windows へのインストール](../18-install-and-lifecycle.md#windows-powershell)
を参照してください。

使う harness を選んでください。

| Harness | 呼び出し | 章 |
|---------|--------|---------|
| **Claude Code** | `/aidlc` | [User Guide](../00-introduction.md) 全体で扱います（例は Claude Code で実行したものです）。インストールは [Getting Started](../01-getting-started.md) を参照してください。 |
| **Kiro IDE**（≥ 1.1.70）と **Kiro CLI**（≥ 2.24.1、v3 エンジン）。セットアップでは Kiro（`--harness kiro`）と表示 | `/aidlc` | [Kiro で AI-DLC を実行する](kiro.md): 両方で1つのツリーを使います。前提条件（Opus 5.5）、インストール、hooks、Kiro での違い。 |
| **Kiro CLI**（≥ 2.6）。セットアップでは Kiro CLI (V2)（`--harness kiro-v2`）と表示 | `/aidlc` | 同じページの [Kiro CLI (V2)](kiro.md#kiro-cli-v2) の節: エンジンを固定しない harness です。前提条件、インストール、Kiro での違い。Kiro CLI ≥ 2.24.1 で Kiro の v3 エンジンを使う場合は、上の Kiro を使ってください。 |
| **Codex CLI**（≥ 0.145.0） | `$aidlc` | [Codex CLI で AI-DLC を使う](codex-cli.md): 前提条件、trust の事前登録、Bedrock の設定、git リポジトリの要件。 |
| **Cursor** | `/aidlc` | [Cursor で AI-DLC を使う](cursor.md): Cursor の IDE と CLI で1つのツリー、ネイティブの subagent と skill、hooks.json アダプター、Cursor での違い。 |
| **opencode**（1.18.29 以降、または OpenCode 2） | `/aidlc` | [opencode で AI-DLC を使う](opencode.md): `.aidlc/` と `.opencode/` に分かれた構成、アダプタープラグイン、opencode での違い。 |
| **GitHub Copilot**（CLI ≥ 1.0.74 / VS Code ≥ 1.130） | `/aidlc` | [GitHub Copilot で AI-DLC を使う](copilot.md): 両方で1回のインストール、`.github/` のマージ、フォルダーの信頼、Copilot での違い。 |

Kiro（IDE または CLI）の AI-DLC は **Claude Opus 5.5** で最もよく動作します。これには **有料の Kiro プラン** が必要です。

手動でコピーする場合は、Bun をインストールし、特定のリリースの
`aidlc-copy-runtime-X.Y.Z.tar.gz` をダウンロードして展開し、`runtime/<harness>/`
ディレクトリ全体をコピーして、その中のセットアップを1回実行します
（[Copy Channel](../18-install-and-lifecycle.md#copy-channel) を参照）。native の
`aidlc` 実行ファイルは不要です。Kiro の場合は、代わりにガイドの手動コピー手順で
インストールしてください。[Kiro](kiro.md#versioned-manual-copy-alternative) は
`runtime/kiro-ide/` をコピーし、
[Kiro CLI (V2)](kiro.md#kiro-cli-v2-versioned-manual-copy-alternative) は
`runtime/kiro/` をコピーします。どちらも、プロジェクト独自の Kiro 設定を保つ方法を説明しています。コピーが `.gitignore` や
`AGENTS.md` を置き換えることはありません。AI-DLC はそこに自身の行を追加します。
リポジトリの checkout から生成済みツリーをコピーしないでください。フレームワーク開発者は、
代わりにソースの checkout で `bun scripts/package.ts` を実行し、ignore 対象のローカル出力
`dist/` と `dist-release/` を生成することもできます。各 harness の章では、手動コピーの
手順を、代替手段と明示した見出しの下に残しています。

`aidlc update` の後は、`aidlc doctor` を実行してプロジェクトと runtime のバージョンの
ずれを確認し、`aidlc config` で各プロジェクトを更新してください。workflow が開いている
間の更新も実行され、その作業が継続できるかを表示し、以前のリリースに戻すコマンドを
示します。コピーしたプロジェクトを新しいリリースに移すには、そのリリースの copy runtime
にあるセットアップコマンドを実行します
（[Copy Channel](../18-install-and-lifecycle.md#copy-channel)）。もう一度コピーしては
いけません。記録されたセットアップの回答と plugin の選択が置き換わってしまいます。

この一覧は拡張できます。新しい harness には、同じテンプレートから専用の章がここに
追加されます。新しい harness を *作る* には（ソースの契約: manifest、hook アダプター、
`emit.ts`）、Harness Engineer Guide の
[Porting to a New Harness](../../../docs/harness-engineering/09-porting-to-a-new-harness.md) を参照してください。

どの harness を使っても方法論は同じです。まず
[Your First Workflow](../02-your-first-workflow.md) と
[Phases and Stages](../04-phases-and-stages.md) を読んでください。

ワークショップを運営したり、チームを支援したりする場合は、
[Facilitator Guide](../facilitator-guide.md#how-strongly-each-harness-enforces-the-workflow)
で、各 harness が workflow をどれだけ強く強制するかの比較と、準備状況の確認、
リカバリーの手順を参照してください。
