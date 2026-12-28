---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連のワークフローに取り組みました。具体的には、次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを調べ、用意されていたフィルタリングの Issue を見つけました。
- 星評価を追加し、転送ブラウザーで結果をレビューして、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリングの Issue から始め、Plan モードでアプローチを定義し、Autopilot モードで構築して、Interactive モードでレビューしました。
- カスタム命令でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーでの証拠を評価しました。
- フィルタリングの変更全体をレビューし、Agent Merge による PR のマージを許可しました。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使えるスラッシュ コマンドを確認しました。

## 完了した作業

このワークショップには、更新済みの `main` ブランチを起点とする 2 つの PR があります。

1. **星評価:** 既存の `starRating` と評価がない場合の表示をゲームカードに追加します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、命令を更新して機能に適用します。`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを含めます。

フィルタリングを計画してから PR を開くまで、同じ会話とブランチを使いました。ワークショップを簡潔に進めるため、この作業は 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を使った Copilot のブラウザー操作という複数の方法でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA は、要件とテスト範囲のレビューをその結果にまとめました。

追加したテストは、実際に不足している範囲を補う必要があります。新しいテストが不要という QA の結果が正しい場合もあります。マージを許可する前に、コードと証拠を確認し、変更後は関連する証拠を更新してください。

## ベスト プラクティス

Copilot に渡すコンテキストとツールは、作業の進め方に影響します。このワークショップでは、命令を更新し、スキルをカスタマイズして、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。命令は標準を設定し、スキルは繰り返し行うタスクを説明し、カスタム エージェントは専門的な役割を定義し、MCP サーバーは外部ツールにつなぎます。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った **モードとモデル**を選びます。構築前に方針を検討するには **Plan**、対象を絞った変更を一緒に進めるには **Interactive**、範囲を明確にしたタスクを任せるには **Autopilot** を使います。定型的な変更には高速なモデル、複雑な作業には高性能なモデルを選びます。

コンテキストも、インフラストラクチャと同じように重要です。何を、なぜ、どのように構築するかを明確に説明すると、結果が大きく変わります。

## さらに試す

中心的なワークフローを学びました。Copilot CLI には、ほかにも便利な機能があります。

- `/review` を使ってコードレビュー エージェントに変更を分析させます。
- `/rubber-duck` を使って問題を説明し、別の視点から意見をもらいます。
- `/fleet` を使って独立したサブタスクを並列に調整します。
- `/worktree` を使って別タスクを分離します。
- `/delegate` を使って Copilot cloud agent にタスクを送ります。

## 次のステップ

ツールの使い方を上達させるには、実際に使い続けることが一番です。本番コード、個人のコード、長い間作ろうと思っていた小さなアプリなどで試してください。学んだことをチームと共有し、ほかの人からも学びましょう。ドキュメントを確認することも忘れないでください。

ターミナルから Tailspin Toys を拡張したい場合は、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境を確認するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
