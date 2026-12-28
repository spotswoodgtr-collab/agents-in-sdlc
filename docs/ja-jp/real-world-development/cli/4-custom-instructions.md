---
title: "レッスン 4 - カスタム命令で Copilot をガイドする"
description: "リポジトリの命令を確認し、ドキュメントの規約を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進めたい場合は、その指針を Copilot が参照できるようにします。[命令ファイル][instruction-files]には、求めるコードだけでなく、コードの構成方法も記述します。フィルタリング機能を構築したので、Copilot が参照した命令を確認し、ドキュメントの規約を追加して、コードに適用しましょう。

このレッスンでは、次のことを行います。

- リポジトリの命令とパスを対象とする命令ファイルが、どのようにエージェントに渡されるかを確認します。
- コーディング規約に従うよう、命令ファイルを更新します。
- 命令ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインがあります。

- コメントはコードの内容を繰り返すのではなく、意図や分かりにくい決定を説明します。
- `db/` と `src/lib/` にあるエクスポート済み関数では、`db` 引数を受け取る場合はその情報も含め、目的、パラメーター、戻り値を TSDoc/JSDoc で説明します。
- 再利用可能な Astro コンポーネントでは、`Props` の契約を説明します。関連コードを変更した場合は、コメントも最新に保ちます。
- 既存のフォーマットと lint の指針は維持します。

命令ファイルを使って Copilot に適切な情報を提供し、これらのプラクティスに沿ってタスクを進められるようにします。

## 命令ファイル

カスタム命令を使うと、コーディングスタイルや要件に関するコンテキストと希望を Copilot に伝えられます。これにより、より適切な提案やコード スニペットを生成できるようになります。推奨するコーディング規約、ライブラリ、コメントのスタイルなどを指定できます。リポジトリ全体、または特定の種類のファイルを対象に命令を作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリ内の **すべての** リクエストで Copilot に送信される単一の命令ファイルです。技術スタック、構築するものの概要、ベスト プラクティスなど、プロジェクト全体に関わる情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類を対象に作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストの追加といったタスクの指針を記載できます。

> [!NOTE]
> その他の命令形式の対応状況は、環境によって異なります。特定の形式に依存する前に、[カスタム命令の対応状況][custom-instructions-support]を参照してください。

## このプロジェクトのカスタム命令ファイルを確認する

スターター プロジェクトには命令ファイルがいくつか含まれています。変更による影響を確かめる前に、既存ファイルの内容を確認しましょう。

1. Codespace に戻ります。
2. ターミナルではなく Codespaces エディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディング指針を確認します。この命令は、リポジトリ内で Copilot に行うすべての操作に適用されます。
4. `.github/instructions` フォルダーを開いて、ファイルを確認します。Astro ファイル、Drizzle データ層、テストなどの命令があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭にある `applyTo` フィールドを確認します。このフィールドで命令を適用するファイルを指定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの命令ファイルや既存のプロジェクト ファイルへのリンクを確認します。これらのファイルを使うと、大きな命令を再利用できる小さなファイルに分け、Copilot が参考にできる例を指定できます。

## チームの指針に合わせて命令ファイルを更新する

既存のファイルはよい出発点ですが、まだ不足があります。中心となる `copilot-instructions.md` ファイルを変更して、新たに生成する TypeScript に TSDoc コメントを追加するよう指定します。

1. `.github/copilot-instructions.md` で、**Code formatting guidance** というセクションを探します。35 行目前後にあります。
2. 最後の箇条書きとして、次の項目を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新した指針を使う

Copilot CLI は会話の開始時にリポジトリの命令を読み込みます。新しい命令を反映するには、フィルタリングの会話を終了して再開します。機能のコンテキストは保持されます。

1. フィルタリングの会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリのルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合は、フィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に次のプロンプトを送信して、更新した指針を適用します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して、変更された TypeScript ファイルを確認します。新たに生成された TSDoc コメントがあり、コードの内容を正確に説明していることを確認します。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを得る方法を確認し、機能に新しい規約を適用しました。具体的には、次のことを行いました。

- リポジトリの命令とパスを対象とする命令ファイルが、どのようにエージェントに渡されるかを確認しました。
- コーディング規約に従うよう、命令ファイルを更新しました。
- 命令ファイルがコードに与える影響を確認しました。

次は、[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストを一貫して実行する方法を確認します。

## リソース

- [Copilot CLI のカスタム命令を追加する][instruction-files]
- [カスタム命令の対応状況][custom-instructions-support]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
