---
title: "演習 2 - Copilot Agent Mode で新しい機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの単純な更新でも、通常は複数のファイルを変更し、テストなどを実行する必要があります。開発者は通常、必要なファイルを探し、変更を加え、テストを実行し、問題をデバッグし、見落としたファイルを見つけて再度変更する、という作業を繰り返します。

こうした作業を支援するのが Copilot Agent Mode です。

Copilot Agent Mode は IDE 内でより自律的に動作します。プロジェクトの構成を調べ、必要な更新を行い、テストなどのタスクを実行し、問題が見つかったら自動的に修正します。Agent Mode を使って、サイトに新しい機能を追加する方法を見ていきましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けに作られています。agent mode は IDE 内で動作し、迅速なフィードバックと対話を可能にします。cloud agent はチームのメンバーのように非同期で作業し、issue とプルリクエストを通じてやり取りします。

この演習では、次の方法を学びます。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定して、連携した変更を行う。
- GitHub Copilot Agent Mode が UI とデータ層にまたがる機能を実装する。
- Copilot Agent Mode が生成した変更とテストを、コードベースにマージする前にレビューする。

## シナリオ

ゲームの一覧が増えてきたため、ユーザーがカテゴリーとパブリッシャーで絞り込めるようにします。前の演習でパブリッシャーのヘルパーを追加しました。ここでは Copilot Agent Mode を使って、残りのデータ層、UI、テストの作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを開き、現在の機能を確認します。

Web サイトは開発者向けテーマのボードゲームをクラウドファンディングするプラットフォームです。ゲームの一覧や詳細を表示できます。単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページは Drizzle ORM を通じて frontmatter 内からローカルの SQLite データベースに直接クエリを実行します。独立したバックエンド API やクライアント側の UI フレームワークはありません。再利用可能なデータアクセス ヘルパーは `src/lib/` にあり、インタラクティブな動作には標準 DOM API を使う小さな Astro `<script>` を追加します。

### Web サイトを起動する

Web サイトを簡単に実行できるよう、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習後であれば `main` ブランチにいます。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くかどうかを尋ねるダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルから localhost URL のリンクを選ぶと、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Web サーバーを実行している Codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。主な機能は次のとおりです。

- **ホーム ページ**: ボードゲームの一覧、タイトル、画像、説明を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリーなどの詳細が表示されます。

## Copilot とバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。該当する手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加して改善したいと考えています。まずはバックログを確認しましょう。テンプレートからプロジェクトを作成したときに、Issue のバックログも自動的に作成されています。GitHub Copilot に一覧を表示するよう依頼します。

1. Chat ビューのエージェント ドロップダウンで **Agent** を選択します。**Agent** はファイルをまたいで自律的に変更を計画、実装し、ターミナル コマンドやツールを実行します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 使用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨しているわけではありません。作成時に Claude Sonnet 4.5 を使用したため、受講者にも同じモデルを指定しています。コードの提案を比較的安定させるためですが、LLM は確率的に動作するため、ワークショップの例と異なる提案が出ることがあります。これは想定どおりです。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信し、Issue のバックログを表示します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot がユーザーにとって有用と考える内容に基づき、項目の優先順位も付けています。

## 命令ファイルを確認する

Copilot にコードを生成させる前に、作業のコンテキストを与える命令ファイルを確認します。Web サイトに機能を追加する方法が記載された [ユーザー インターフェイス (UI)][ui-instructions] ファイルを使用します。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加に関する全体的な指針を確認します。次の内容が含まれています。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト容易性、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle など、ファイルの種類ごとの命令へのリンク。

> [!TIP]
> 命令ファイルから、ほかの命令ファイルやプロジェクトのファイルを参照できます。パスは命令ファイルの場所を基準とします。指針を再利用し、複雑な内容を小さく管理しやすいファイルに分け、例やテンプレートを提示できます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の 3 つの更新が必要です。

- データ層 (`src/lib/`) に残りのフィルタリング ロジックを追加または調整する。
- フィルタリング動作のテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

さらに、コードベースにマージする前にテストを実行して成功させる必要があります。Copilot Agent Mode にこの作業を任せましょう。

1. 現在の Copilot の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択して、命令ファイルを追加します。

   ![UI 命令ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルとして引き続き **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue に基づき、次のプロンプトで機能を実装するよう Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、必要な機能に関連するファイルを探し始める様子を確認します。データ層のヘルパー、UI、テストを特定した後、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクト ファイルを調べるスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、変更、テストを行います。タスクとコードベースの複雑さによっては数分かかる場合があります。作業中、コード エディターに **Keep** と **Undo** のボタンが表示されることがあります。Copilot が完了すると変更ごとにボタンが表示されるため、作業中に選択する必要はありません。

7. Copilot の確認が表示されたら **Continue** を選択して、テストを実行します。

   ![Copilot Chat ペインにテスト実行の確認ダイアログが表示されたスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理が一時停止したり、途中でテストが失敗したりする場合があります。問題ありません。Copilot はタスクが完了し、エラーを検出しなくなるまで、コード生成とテストを繰り返します。

   ![Copilot Agent Mode の Chat セッションが完了したスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を試します。
11. 動作を確認してコードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot Agent Mode を使って Tailspin Toys の Web サイトに機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot Agent Mode で UI とデータ層にまたがる新機能を実装する。
- Copilot Agent Mode でプロジェクトを調査し、関連ファイルを特定して、連携した変更を行う。
- Copilot Agent Mode が生成した変更とテストを、コードベースにマージする前にレビューする。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、プルリクエストを開きます。

### おまけの演習 - ページネーションを実装する

ゲームの一覧が増えると、ページネーションが必要になります。この演習で学んだスキルを使い、Copilot にページネーションの実装を依頼します。次の点を検討してください。

- 既存の命令ファイルを使うなど、ベスト プラクティスに従います。
- ページ サイズをユーザーが選べるようにするか、固定値にするかなど、ページネーションの仕様を検討します。
- 希望する実装に必要な指針を、プロンプトで Copilot に伝えます。
- Copilot に変更を依頼し、コンテキストを伝えながら反復する必要があるかもしれません。Copilot を使うときの通常の流れです。

## リソース

- [Copilot の Ask、Edit、Agent モード: 役割と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
