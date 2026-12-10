# Interactive Composer

新しい作業を開始する `/aidlc` コマンドを生成します。scope を選び、その設定を調整し、
実行する stage を選んだら、コマンドをエージェントのチャットにコピーしてください。
コマンドには変更したオプションだけが含まれ、それ以外はすべて scope の既定値が
使われます。このページはコマンドを生成するだけで、プロジェクトには一切触れません。

<div id="aidlc-composer">
  <p><em>composer には JavaScript が必要です。使えない場合は、各 scope の stage については
  <a href="../05-scopes-and-depth/#stage-by-scope-matrix">Stage-by-Scope Matrix</a>
  を、すべてのフラグについては
  <a href="../12-cli-commands/">CLI Commands</a> を参照してください。</em></p>
</div>

## `/aidlc compose` との関係

このページは、あなたの選択からコマンドを生成します。
[Adaptive Composer](05-scopes-and-depth.md#the-adaptive-composer)
（`/aidlc compose`）はエージェントです。タスクとコードを読み、それに必要な最小限の
stage の組を提案して、承認を求めます。

このページの scope、stage、フラグのデータは、ドキュメントが公開されるたびに
AI-DLC のソースから生成されるため、現在のリリースと一致します。

## 次のステップ

- [Scopes and Depth](05-scopes-and-depth.md): 各 scope の用途
- [Phases and Stages](04-phases-and-stages.md): 各 stage の内容
- [CLI Commands](12-cli-commands.md): コマンドに指定できるすべてのフラグ
