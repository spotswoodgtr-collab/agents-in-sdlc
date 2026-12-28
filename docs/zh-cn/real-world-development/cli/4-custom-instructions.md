---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令、添加文档标准，并将该标准应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，就应向 Copilot 提供相应指导。[指令文件][instruction-files]不仅说明需要什么代码，还说明代码应如何组织。筛选功能已构建完成，接下来将探索 Copilot 使用的指令、添加文档标准，并将其应用于代码。

本课将学习如何：

- 了解存储库指令和路径范围指令文件如何传递给智能体。
- 更新指令文件，确保代码遵循团队标准。
- 查看指令文件对代码的影响。

## 场景

Tailspin Toys 制定了一组开发准则和要求，其中包括：

- 注释应说明意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 记录用途、参数和返回值；如果存在可注入的 `db` 参数，也应记录。
- 可复用的 Astro 组件应记录其 `Props` 契约，并在相关代码变化时更新注释。
- 应保留现有格式和 lint 指导。

借助指令文件，可以确保 Copilot 获得正确信息，并按照这些实践要求完成任务。

## 指令文件

自定义指令可为 Copilot 提供上下文和偏好设置，帮助它理解你的编码风格和要求。你可以通过这些指令引导 Copilot 提供更相关的建议和代码片段，例如指定首选编码约定、库，以及代码中应包含的注释类型。可以为整个存储库创建指令，也可以针对特定文件类型创建指令，为具体任务提供上下文。

指令文件分为两类：

- `.github/copilot-instructions.md`：针对该存储库的每个请求，都会将这个单一指令文件发送给 Copilot。文件应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md`：可针对特定语言、文件类型或任务提供指引。

> [!NOTE]
> 其他指令格式及支持情况因环境而异。依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索本项目中的自定义指令文件

初始项目已经包含一组指令文件。先查看现有内容，再进行更改，之后便可以观察其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中（不要在终端中）打开 `.github/copilot-instructions.md`。
3. 浏览文件，留意项目简介及编码指南。这些指令适用于本存储库中与 Copilot 的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览文件。这里包含针对 Astro 文件、Drizzle 数据层和测试的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它设置了一个 glob，用于指定适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，留意其中指向其他指令文件和项目现有文件的链接。这样可以将大型指令拆分成较小的可复用文件，并提供示例供 Copilot 参考。

## 更新指令文件以符合团队指南

现有文件是良好的起点，但仍有缺漏。下面修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，该部分应在第 35 行附近。
2. 在该部分的最后添加以下条目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指南

Copilot CLI 会在会话启动时加载存储库指令。保存更新后的指令后，退出并恢复筛选功能对话，让 Copilot 在保留功能上下文的同时使用新指南。

1. 如果筛选功能对话仍处于打开状态，请输入 `/exit` 退出。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支上恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选功能对话，并确认已检出 `game-filters-cli` 分支。
3. 发送以下提示词，让 Copilot 应用更新后的指南：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看更改的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认它们准确说明了代码行为。

## 总结和后续步骤

你了解了 Copilot CLI 如何从指令文件中获取上下文，并将新标准应用于功能。本课中，你：

- 探索了存储库指令和路径范围指令文件如何传递给智能体。
- 更新了指令文件，确保代码遵循团队标准。
- 查看了指令文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保持续运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot：指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
