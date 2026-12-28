---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は、Copilot CLI を基盤にしたデスクトップ アプリケーションです。エージェント主導の開発を、1 つの専用ワークスペースで行えます。並列エージェント セッション、切り替え可能なセッション モード、共有キャンバス、GitHub issue とプルリクエストのネイティブ管理に対応しています。また、リベース、レビュー コメントへの対応、継続的インテグレーション (CI) の修正、マージまでプルリクエストを導く **Agent Merge** も利用できます。

このワークショップでは、Tailspin Toys を使った一連のワークフローに取り組みます。

1. プロジェクトを準備し、アプリをインストールしてリポジトリを接続し、ワークスペースと用意されたバックログを確認します。
2. 星評価に対象を絞った変更を加え、ブラウザーでレビューして、最初のプルリクエスト (PR) を手動でマージします。
3. フィルタリングの Issue から始め、**Plan** モードで方針を決め、**Autopilot** モードで実装し、**Interactive** モードでレビューします。
4. リポジトリの命令を更新し、フィルタリングの作業に適用します。
5. 既存の `quality-checks` スキルをカスタマイズして、プロジェクトのチェックを実行します。
6. Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルタリングを確認します。
7. 品質保証 (QA) カスタム エージェントを作成し、要件、テスト範囲、検証の証拠をレビューします。
8. フィルタリングの変更全体をレビューし、2 つ目の PR に Agent Merge を使用します。
9. キャンバスが利用可能か確認してから、Database Explorer を使用し、リポジトリに保存するトリアージ キャンバスを作成してテストします。必要な機能を利用できない場合は、利用できないことを記録し、読み取り専用の代替手段を使うか、まとめに進みます。

ワークショップを簡潔に進めるため、PR は 2 つ作成します。1 つ目は星評価、2 つ目は命令とスキルの更新、QA プロファイル、テストを含むフィルタリングです。それぞれ更新済みの `main` から開始します。フィルタリングと品質のワークフローでは、1 つのセッション、worktree、ブランチを使うため、各ツールを試しながら作業を積み重ねられます。最後のキャンバス演習は同じセッション内で行い、PR ワークフローを繰り返さず、共有サーフェスの作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys プロジェクトの自分用コピーを作成します |
| [1. Copilot app のインストール][ex1] | セットアップ | アプリをインストールしてプロジェクトを接続し、ワークスペースを確認します |
| [2. 星評価を追加する: すぐできる改善][ex2] | 最初の変更 | 既存の評価と null の場合の表示を追加し、最初の PR をマージします |
| [3. エージェント モード: Plan と Autopilot][ex3] | エージェント モード | Issue から機能を計画し、Autopilot で構築して、Interactive モードでレビューします |
| [4. カスタム命令で Copilot をガイドする][ex4] | コンテキスト | 命令を確認して更新し、フィルタリングに適用します |
| [5. quality-checks スキルをカスタマイズして使う][ex5] | 再利用可能なチェック | 既存のスキルを確認し、レポート形式を変更して実行します |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザーでの観察 | Customize から MCP を設定し、フィルタリングの動作を確認します |
| [7. QA エージェントを作成して使う][ex7] | 要件とテスト範囲 | 専門プロファイルを作成、選択して、最終的な検証の証拠を集めます |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | フィルタリング、命令、スキル、QA プロファイル、テストをレビューし、2 つ目の PR に Agent Merge を使います |
| [9. キャンバスを確認して作成する][ex9] | コラボレーション | Database Explorer を使い、リポジトリに保存するトリアージ キャンバスを作成してテストします |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、成果物、追加リソースを確認します |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] **macOS、Linux、Windows** のいずれかが動作するコンピューター
- [ ] コンピューターに [Git がインストール][install-git]されていること

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、すべてのハーネスを完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分のコンピューターで実行されます。[前提条件の演習][ex0]では、アプリをインストールする前に Node.js をインストールし、プロジェクトの自分用コピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合、管理者は **GitHub Copilot app** ポリシーを有効にしておく必要があります。Copilot CLI のポリシーとは別の設定です。

## はじめる

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
