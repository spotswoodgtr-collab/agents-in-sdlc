---
title: "演習 5: GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能の追加を目的に、GitHub Copilot といくつかのタスクに取り組みました。コードへのドキュメントの追加、デザイン チーム向けの関連ゲーム機能の作成、高コントラストとライト モードの切り替えなどのアクセシビリティ機能の実装を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックして改善しましょう。

### シナリオ

これまで何度も確認したように、生成 AI を導入してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに従います。チームでレビューを開始する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した内容を確認しましょう。

## GitHub Copilot cloud agent とセキュリティ

Copilot cloud agent は非同期かつ監督なしでタスクを実行するため、安全性を確保するためのセキュリティ制約があります。

- Copilot はリポジトリに対する読み取りアクセスのみを持ち、コードを書き込めるのは自身が使用するブランチ **のみ**です。
- Cloud agent は GitHub Actions 内で動作し、作業用に独立した一時的な環境を作成します。
- GitHub Actions ワークフローを実行するには、人間の承認が必要です。
- [外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot cloud agent が最初に作成した PR を確認します。標準的な GitHub.com の PR インターフェイスを使って、コードにドキュメントを追加した変更をレビューします。

> [!NOTE]
> PR を確認すると、Copilot がファイアウォールによってブロックされたという警告が表示される場合があります。Copilot は外部 MCP サーバーへの呼び出しなど、外部リソースへのアクセスが既定で制限されているため、これは想定された動作です。必要であれば、Copilot cloud agent の[ファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、プルリクエストの一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。その場合は Copilot が完了するまで待ちます。数分かかる場合があるため、その間に休憩したり、ここまでに学んだ内容を振り返ったりしてください。

4. PR の準備ができたら **Files changed** タブを選び、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. TSDoc コメントやその他のドキュメントが追加されたコードを確認します。変更内容は状況によって異なります。

   変更を確認しながら、演習 2 の最初に確認したカスタム命令ファイルによって追加された TSDoc コメント、TypeScript の規約、コメント ヘッダーを探します。

6. 更新内容をレビューして問題がなければ、**Conversation** タブに戻って下へスクロールします。
7. ワークフローの承認待ちを示す表示があるか確認します。
8. ワークフローの承認が必要な場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録されたことを確認します。問題がなければ、単一の Astro アプリのプロジェクト チェックは成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot とのプルリクエスト作業は一方向ではありません。チーム メンバーと同じように、PR のコメントやコードへのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認して、新しいセッションを開始し、対応します。結果は確定的ではないため、決まったプロンプトはありません。たとえば、次のような更新を依頼できます。

- 各コード ファイルの先頭に、ファイルの機能を説明する短いコメント ヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc コメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. 上記の案または他の提案を使い、コードに追加したいドキュメントについて **@copilot** にメンションして変更を依頼します。
2. **View Session** を選択し、Copilot が作業する様子を確認します。Copilot は更新用の新しいセッションを開始します。
3. **Back to pull request** を選択して PR に戻ることもできます。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択して変更をレビューします。

満足するまで反復できます。問題がなければ PR をドラフトからレビュー可能な状態に変更し、`main` ブランチにマージします。

![Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

次に、ゲーム詳細ページに関連ゲームを表示する Issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page**、または同様のタイトルが付いた PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容をレビューして問題がなければ、**Conversation** タブに戻って下へスクロールします。
6. ワークフローの承認待ちを示す表示があるか確認します。
7. ワークフローの承認が必要な場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローが登録されたことを確認します。問題がなければ、単一の Astro アプリのプロジェクト チェックは成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace でターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) を `<branch-name>` に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同じように Copilot cloud agent に新しいコメントを追加して、変更を依頼できます。たとえば、表示する関連ゲームの数を調整したり、コメント ヘッダーや TSDoc コメントを追加したりできます。この Issue を割り当てた時点では、カスタム命令を更新する前だったことを思い出してください。前と同様に、**Conversation** タブでコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティのカスタム エージェントが実装した機能を確認します。この PR には、演習 3 で依頼した高コントラスト モードと、演習 4 で mission control から追加を依頼したライト モードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website**、または同様のタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。Copilot が完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注意します。
   - モードを切り替える UI コンポーネント。
   - ユーザー設定を保存するローカル ストレージの使用。
   - 高コントラスト モードとライト モードの CSS またはスタイルの変更。
   - アクセシビリティ属性 (ARIA ラベル、キーボード ナビゲーションなど)。
   - モードの切り替えを管理する JavaScript または TypeScript コード。

6. 更新内容をレビューして問題がなければ、**Conversation** タブに戻って下へスクロールします。
7. ワークフローの承認待ちを示す表示があるか確認します。
8. ワークフローの承認が必要な場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録されたことを確認します。問題がなければ、単一の Astro アプリのプロジェクト チェックは成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替え、アクセシビリティ機能を手動でテストできます。Codespace でターミナルを開き、Copilot が作成したブランチ名を `<branch-name>` に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    その後、アプリケーションを起動し、ブラウザーで高コントラストとライト モードの切り替えをテストします。ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティのカスタム エージェントが、アクセシビリティのベスト プラクティスに従ってこれらの機能を実装するよう Copilot をガイドしたことを確認できます。アクセシビリティ上の懸念や改善点があれば、前の PR と同じようにコメントで **@copilot** に修正を依頼できます。

## オプションの演習 - 委任を続ける

バックログのタスクをエージェントに任せ、その間に別の作業を進めると、cloud agent を効果的に活用できます。いくつかの Issue を追加して Copilot に割り当て、この方法を試しましょう。たとえば、次の作業を依頼できます。

- ゲーム詳細ページに支援者の関心フォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent のハーネスを完了しました。これらのレッスンを通じて、次のことを行いました。

- **リポジトリに含まれるカスタム命令ファイルを確認**し、後で cloud agent の出力に与える影響を確認できるようにしました。
- **Copilot cloud agent に Issue を割り当て**、環境のセットアップ、計画、非同期の実行を確認しました。
- **アクセシビリティ用のカスタム エージェントを作成して使用**し、高コントラストとライト モードの切り替えを追加しました。
- **Copilot agents ページを mission control として使用**し、アクセシビリティ セッションを監視して途中で方向を調整しました。
- **cloud agent のプルリクエストをレビューして反復**し、`@copilot` に修正を依頼して、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent のハーネスを完了しました。ここまででワークショップを終えることもできます。Copilot のエージェント機能についてさらに学びたい場合は、他の環境で関連するシナリオを扱います。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat のエージェント モードと MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、エージェント スキル、QA カスタム エージェント、Playwright MCP、Agent Merge、cloud agent への `/delegate` を使い、ターミナルから 2 つの変更をレビューしてリリースします。

自分のリポジトリで次のアイデアを試すこともできます。

- リファクタリングやテスト範囲の拡張に関する Issue を cloud agent に割り当てる。
- 別の分野向けにカスタム エージェントを作成する。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
