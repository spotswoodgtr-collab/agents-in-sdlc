---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[命令ファイル][instruction-files]を使うと、Copilot に「何を」してほしいかだけでなく、「どのように」進めてほしいかを伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパスを対象とする命令ファイルを通じて、プロジェクト固有の情報、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- リポジトリ全体に適用する新しい標準を `.github/copilot-instructions.md` に追加します。

> [!NOTE]
> VS Code や CLI のハーネスと異なり、ここでは命令を更新する前後に同じプロンプトを試しません。Copilot cloud agent は GitHub issue に対して非同期に作業するため、リアルタイムの比較が難しいからです。このハーネスの後半で cloud agent が作成したプルリクエストをレビューするときに、命令ファイルの影響を確認できます。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインがあります。

- データ層には必ず単体テストを作成します。
- UI はダーク モードにし、現代的な外観にします。
- コードには TSDoc コメントを使ってドキュメントを追加します。
- 各ファイルの先頭に、ファイルの機能を説明するコメント ブロックを追加します。

命令ファイルを使って Copilot に適切な情報を提供し、これらのプラクティスに沿ってタスクを進められるようにします。

### カスタム命令

カスタム命令を使うと、コーディング スタイルや要件に関するコンテキストと希望を Copilot に伝えられます。これにより、関連性の高い提案やコード スニペットを生成できます。推奨するコーディング規約、ライブラリ、コード コメントのスタイルなどを指定できます。リポジトリ全体、または特定の種類のファイルを対象とした命令を作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリ内の **すべての** リクエストで Copilot に送られる単一のファイルです。技術スタック、プロジェクトの概要、ベスト プラクティスなど、プロジェクト全体に関わる情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類を対象にできます。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストの追加といったタスクの指針を記載できます。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat でのコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの命令ファイルと、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方をコード生成に使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の命令ファイルにも対応しています。

### 命令ファイルを管理するためのベスト プラクティス

このワークショップでは命令ファイルの作成方法を詳しく扱いませんが、サンプル プロジェクトのファイルは代表的な方法を示しています。基本的には、次のようにします。

- `copilot-instructions.md` には、構築するものの説明、プロジェクト構成、全体に適用するコーディング標準など、プロジェクト レベルの指針を記載します。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データ層などのファイル種類や、特定のタスク向けの指針を記載します。
- 自然な言葉で、明確な指針と例を示します。コードをどのように書くべきか、また書くべきでないかも説明します。

命令ファイルの書き方に唯一の正解があるわけではありません。AI の使い方と同じように、実際に試しながらプロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトに、充実した命令ファイルを用意することをお勧めします。このプロジェクトには、[UI の更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot に命令ファイルの生成を依頼することもできます。操作方法は利用環境によって異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions** や、Copilot CLI の `/init`)。必要に応じて、該当する環境のレッスンで説明します。
>
> テンプレートや出発点を探している場合は、命令ファイルやカスタム エージェントなどを集めたリポジトリ [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** の指針も確認してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどの命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドではリポジトリのルートからの glob パターンで適用対象を指定します。この例では `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. プロジェクトで単体テストを作成するための指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの命令ファイルと、プロジェクトの既存ファイルへのリンクがあります。大きな命令を再利用できる小さなファイルに分け、Copilot が参考にする例を指定できます (ここに記載するパスはリポジトリのルートではなく、命令ファイルを基準とします)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、コーディング標準が記載されていますが、コード内のドキュメントはまだ要件に含まれていません。次の手順で、TSDoc コメントとファイル ヘッダーの規則を追加します。

## リポジトリ全体に適用する標準を追加する

このレッスンで編集するのは、コード内のドキュメントに関するプロジェクト共通の規則だけです。以降の演習で issue を割り当てると、cloud agent がその規則を参照します。

編集前に、作業用ブランチを作成します (cloud agent は issue の対象ブランチから命令を読み取りますが、ここでは変更を整理してコミットします)。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を伝えるファイルです。リポジトリのコーディング標準にルールを追加し、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。コーディング標準が記載されていますが、コード内ドキュメントの規則はまだありません。
3. 既存の標準の直後に、次の Markdown 行を追加します。これにより、Copilot にファイル ヘッダーと TSDoc コメントの追加を指示できます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、リポジトリ レベルの `.github/copilot-instructions.md` は全体に適用する指針を置く場所です。言語、ファイルの種類、タスクに固有の指針には `*.instructions.md` を使います。TSDoc コメントのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## 命令の変更をコミット、プッシュ、マージする

cloud agent は、issue の対象となるブランチから命令ファイルを読み込みます。次の演習で Copilot に issue を割り当てると、`main` からブランチが作成されます。cloud agent が命令を参照できるよう、変更を `main` にマージします。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で issue を割り当てると、cloud agent はこの命令を読み込みます。

> [!TIP]
> このワークショップでは `main` に直接作業することもできます。その場合はブランチを作成せず、変更を `main` にコミットしてください。ブランチ作成の手順は、実際のプロジェクトでの作業を再現するためのものです。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを得る方法を確認し、`.github/copilot-instructions.md` に新しい全体ルールを追加しました。このハーネスの後半で、cloud agent が作成する PR にそのルールが反映されていることを確認します。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタム命令ファイル][instruction-files]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
