---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習で、ユーザー体験の改善と機能の追加を目的とした 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、[GitHub.com のエージェント ページ][agents-page]など、さまざまなツールで管理できます。この mission control では、オープンなプルリクエスト (PR) を持つすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションに指示を出して作業をガイドしたりできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 実行中のセッションに追加機能を依頼して、作業の方向を調整します。

## シナリオ

チームは、高コントラスト モードを作成するだけでなく、ライト モードも追加したほうがよいと気付きました。サイトのスタイルを更新して切り替え機能を実装しているため、ライト モードも含めるのが自然です。高コントラスト モードに加えてライト モードも追加するよう、エージェントの作業をガイドします。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左側のペインにあるタスクの一覧を確認します。割り当てたタスクが表示されます。たとえば、次のようなタスクがあります。
   - コードのドキュメントを更新する。
   - ゲームを変更するための API を生成する。
   - Web サイトに高コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が実行した作業を確認します。次のような操作が表示される場合があります。
   - リポジトリからコードをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するためにさまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、作業の進行状況と Copilot が選んだアプローチによって異なります。

4. 右側に表示される PR ペインも確認します。ここから PR と変更されたファイルを表示し、作業をさらに監視できます。

## cloud agent に指示を出す

実行中のタスクを確認できました。次は、高コントラスト モードの作業中にライト モードも追加するよう Copilot に依頼します。

1. 高コントラスト モードの追加を示すセッションを選びます。正確なタイトルは、Copilot が使用した名前と作業の状態によって異なります。

    ![mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことが表示されるまで数分間待ちます。次に示すようなメッセージが表示されたら、作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを追加します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot agents ページのタスクで、Steer active session while Copilot is working ダイアログを強調表示した画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が応答し、作業にリクエストを含める様子を確認します。

## Copilot の作業を待つ

前と同じように、Copilot は更新されたタスクに取りかかります。メッセージを送信した時点で処理中だった手順が完了すると、新しいリクエストを作業に反映します。

完了まで数分かかるため、その間にここまでに学んだ内容を振り返ってみましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視し、ガイドするための中心的な場所である Copilot agents ページを確認しました。この mission control では、進行中および完了したタスクを追跡し、実行中の作業をレビューし、作業中のタスクの範囲を変更したり追加の指示を与えたりできます。

このレッスンでは、次のことを行いました。

- mission control とエージェント ページを使って cloud agent のタスクを監視しました。
- 実行中のセッションの方向を変更し、機能の追加を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、次は Copilot が作成した[プルリクエストを反復して改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
