---
title: "演習 1 - カスタム命令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェント モード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。Copilot にコード生成の指針を伝えるには、[命令ファイル][instruction-files]など、いくつかの方法があります。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパスを対象とする命令ファイルを通じて、プロジェクト固有の情報、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- 現在の命令のもとで、フィルタリング機能の最初のデータ部分 (パブリッシャー ヘルパー) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じプロンプトを再び実行し、新しい標準に沿ったコードが生成されることを確認します。
- 命令の更新とフィルタリングの最初の部分を `main` にコミットし、次の演習で Copilot が更新後の指針を使えるようにします。

> [!CAUTION]
> 生成されたコードは、指定した標準と異なる場合があります。Copilot の動作は確定的ではありません。この演習では、命令を更新した後に動作がどう変わるかを確認します。出力のすべての文字を同じにする必要はありません。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインがあります。

- データ層には必ず単体テストを作成します。
- UI はダーク モードにし、現代的な外観にします。
- コードには TSDoc コメントを使ってドキュメントを追加します。
- 各ファイルの先頭に、そのファイルの機能を説明するコメント ブロックを追加します。

命令ファイルを使って Copilot に適切な情報を提供し、これらのプラクティスに沿ってタスクを進められるようにします。

### カスタム命令

カスタム命令を使うと、コーディング スタイルや要件に関するコンテキストと希望を Copilot に伝えられます。これにより、関連性の高い提案やコード スニペットを生成できます。推奨するコーディング規約、ライブラリ、コメントのスタイルなどを指定できます。リポジトリ全体、または特定のファイルの種類やタスクを対象に命令を作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリ内の **すべての** リクエストで Copilot に送信される単一の命令ファイルです。技術スタック、構築するものの概要、ベスト プラクティスなど、プロジェクト全体に関わる情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類を対象にできます。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストの追加といったタスクの指針を記載します。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat でのコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの命令ファイルと、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方をコード生成に使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の命令ファイルにも対応しています。

### 命令ファイルを管理するためのベスト プラクティス

命令ファイルの作成方法の詳細はこのワークショップの対象外ですが、サンプル プロジェクトのファイルは代表的な方法を示しています。基本的には、次のようにします。

- `copilot-instructions.md` には、構築するものの説明、プロジェクト構成、全体に適用するコーディング標準など、プロジェクト レベルの指針を記載します。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データ層などのファイルの種類や、特定のタスク向けの指針を記載します。
- 自然な言葉を使い、明確な指針を示します。コードをどのように書くべきか、また書くべきでないかの例も含めます。

命令ファイルの書き方に唯一の正解があるわけではありません。AI の使い方と同様、実験を通じてプロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトに、充実した命令ファイルを用意することをお勧めします。このプロジェクトには、[UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot に命令ファイルを生成させることもできます。操作方法は利用環境によって異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions** や、Copilot CLI の `/init`)。必要に応じて、該当する環境のレッスンで説明します。
>
> テンプレートや出発点を探している場合は、命令ファイル、カスタム エージェント、その他のリソースを集めたリポジトリ [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** の指針にも注目してください。Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどの命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドでは、リポジトリのルートを基準とする glob パターンで適用対象を指定します。この例では `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトで単体テストを作成するための指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。`unit-tests.instructions.md` などの命令ファイルや、プロジェクトの既存ファイルへのリンクがあります。大きな命令を再利用できる小さなファイルに分け、Copilot が参考にするファイルを指定できます (ここに記載するパスはリポジトリのルートではなく、命令ファイルの場所を基準とします)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内のドキュメント化はまだ要件に含まれていません。次の手順で TSDoc コメントとファイル ヘッダーの規則を追加します。

## 変更用のブランチを作成する

ベスト プラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 命令を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。該当する手順で説明します。

カスタム命令の影響を確認するため、現在の命令ファイルを使ってプロンプトを送信します。その後、命令を更新し、同じプロンプトをもう一度送信して違いを確認します。

1. Copilot が必要なコンテキストだけを使えるよう、前の演習で開いたエディター タブを閉じます。
2. ヘルパーの配置先を Copilot が認識できるように `src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェント ドロップダウンから **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べ、ヘルパー ファイルとそのテストなどにコードの更新を適用します。
6. 提案されたヘルパーは型付き関数で、最初の引数に `db` クライアントを受け取り、型付きパブリッシャー配列を返します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ層の規約に従っています。
7. 提案されたコードに TSDoc コメントとファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても TSDoc コメントを追加することがあります。その場合も問題ありません。この演習の目的は、命令の更新によって出力の一貫性が向上することを確認することです。

## リポジトリ全体に適用する標準を追加する

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供するファイルです。コードの提案を改善できるよう、リポジトリのコーディング標準を記録しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。コーディング標準が記載されていますが、コード内のドキュメントに関するルールはまだありません。そのため、生成されたヘルパーにはドキュメント コメントがありませんでした。
3. 既存の標準の直後に、次の Markdown 行を追加します。ファイル ヘッダーと TSDoc コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベルの `.github/copilot-instructions.md` は全体に適用する指針を置く場所です。言語、ファイルの種類、タスク固有の指針には `*.instructions.md` を使います。TSDoc コメントのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## 同じプロンプトを再実行して変更を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を選択し、Copilot が適切なファイルに注目できるようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルが、次のようなコメント ブロックで始まっていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

これで Copilot に新しいプロジェクト標準を守らせ、次の演習で使う実際のコードに適用できました。

## 命令とブランチをコミットしてプッシュする

命令ファイルも他のリソースと同様に、ソース管理で管理します。命令とヘルパーをリポジトリにコミットしてプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで `git status` を実行し、命令とヘルパーの変更があることを確認します。

   ```bash
   git status
   ```

3. 命令の更新とヘルパーの基盤に Copilot が加えたファイルをステージし、コミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしました。バックログにあるドキュメント標準の Issue をプルリクエストに関連付けましょう。手動でも作成できますが、GitHub ツールがプロジェクトに接続済みのため、Copilot に Issue を見つけて PR を作成し、Issue をクローズしてからマージするよう依頼できます。

> [!NOTE]
> この演習では、Copilot が初めて GitHub 上で操作します。プロジェクト テンプレートでは GitHub のツールがすでにワークスペースに接続されていますが、Copilot が初めて使うときに VS Code から GitHub へのサインインを求められる場合があります。画面の指示に従って許可してください。後の演習で、この接続に使う Model Context Protocol について学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** が選ばれていることを確認します。
3. 現在のブランチから PR を作成し、命令の更新とパブリッシャー ヘルパーの基盤を説明して、命令ファイル更新に関する Issue をクローズするよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探し、PR を作成します。
5. Copilot が GitHub 操作の **Allow** を求めたら、コマンドを確認して適切なものを許可します。
6. PR の作成後、次のプロンプトを使って PR をマージし、ローカル ブランチを `main` に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub の操作やシェル コマンドの実行を許可するよう求めたら、コマンドを確認し、適切なものを許可します。

これで GitHub Copilot の支援を受けて、プルリクエストを作成しマージできました。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを取得する方法を確認し、次の作業を行いました。

- 既存の命令がある状態でコード生成のプロンプトを送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加しました。
- 同じプロンプトを再び送信し、生成されたコードに新しい標準が反映されることを確認しました。
- 命令の更新とヘルパーの基盤を `main` にコミットし、次の演習で引き続き使えるようにしました。

次は、Copilot がコードベースに機能を追加するときに、[エージェント モードで命令を使います][next-lesson]。

## リソース

- [GitHub Copilot のカスタム命令ファイル][instruction-files]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人向けカスタム命令][personal-instructions]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
