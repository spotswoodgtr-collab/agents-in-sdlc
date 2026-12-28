---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建将问题要求、quality-checks 技能和 Playwright MCP 结合起来的 QA 自定义智能体。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动化检查，并通过 Playwright MCP 在浏览器中观察筛选体验。现在，通过定义清晰 QA 流程的自定义智能体，将这些能力结合起来。

本课将学习如何：

- 了解自定义智能体如何与指令、技能和 MCP 工具配合。
- 创建并检查可复用的质量保证配置文件。
- 选择 QA 智能体，并对照筛选议题审查它的发现。

## 场景

创建拉取请求 (PR) 前，Tailspin Toys 希望以一致的方式审查需求、代码质量、自动化检查、测试覆盖和浏览器行为。自定义智能体可以协调 QA 流程并提供可复用的报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown 配置文件定义的 Copilot 专业版本。配置文件描述了智能体的用途、指令和可用工具。本工作坊将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

此前使用的各项自定义内容各有用途。存储库指令描述团队标准，`quality-checks` 技能封装可重复执行的检查，Playwright MCP 提供浏览器工具。QA 配置文件会告诉 Copilot 如何使用这些能力评估需求并报告发现。它不会替代其他能力，也不要求另开会话。

## 创建 QA 配置文件

打开功能 PR 前，让 Copilot 创建可复用的 QA 配置文件。配置文件将定义 QA 执行的检查及其必须遵守的边界。

1. 返回 Codespace，并确认筛选功能对话处于 Interactive 模式。
2. 要求默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

使用新智能体前，先检查其配置文件，确认 Copilot 记录了预期的 QA 工作流和边界。这样可以避免在只想验证功能时，智能体修改了功能本身。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 是必填项；`name` 虽然可选，但添加后可以为智能体指定清晰的显示名称。
3. 阅读配置文件指令，确认 QA 会从需求出发、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据，修改实现代码前会先征求同意，并且不会提交更改或打开拉取请求。
5. 如果生成的配置文件遗漏任何职责或边界，请先让默认智能体修订，然后再继续。

## 根据问题运行 QA

Copilot CLI 会在会话启动时加载项目智能体。创建配置文件后恢复同一个筛选功能对话，再选择 QA，以便它使用上下文中已有的问题和规划决定。

1. 使用以下提示词启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建的智能体可能尚未出现在可用智能体列表中，但可以通过上述命令启用。

2. 使用以下提示词要求 QA 对照议题审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体将开始处理任务。
4. 完成后阅读报告。

## 总结和后续步骤

你为工作流添加了可复用的专业角色，并审查了它的工作。本课中，你：

- 了解了自定义智能体如何与指令、技能和 MCP 工具配合。
- 创建并检查了可复用的质量保证配置文件。
- 选择 QA 智能体，并对照筛选议题审查了它的发现。

现在已具备实现、技能更新、QA 配置文件、测试和验证报告，可以开始审查。接下来，[将它们汇总到功能 PR 中并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
