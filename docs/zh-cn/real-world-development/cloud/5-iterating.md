---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在整个实验中，你与 GitHub Copilot 合作处理了多个任务，目标是改进用户体验并添加功能。你要求 Copilot 为代码添加文档、构建相关游戏功能供设计团队迭代，并实现包括高对比度和浅色模式切换在内的无障碍功能。接下来，我们会查看代码更改；如有需要，还可以向 Copilot 提供反馈，改进其工作。

### 场景

如前面多次强调的那样，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循常规 DevOps 流程。因此，在为团队启用代码审查前，我们先审查 GitHub Copilot 生成的文档、相关游戏功能和无障碍功能建议。

## GitHub Copilot 云智能体的安全性

由于 Copilot 云智能体会异步且无人监督地执行任务，因此需要通过一些安全限制确保操作安全，其中包括：

- Copilot 只能读取存储库，并且只能写入它用于工作的分支。
- 云智能体在 GitHub Actions 中运行，并会创建一个独立、临时的工作环境。
- GitHub Actions 工作流必须先经人工批准才能运行。
- [默认情况下，外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

首先，查看 GitHub Copilot 云智能体生成的第一个拉取请求 (PR)，该 PR 为代码添加了文档。你将使用 GitHub.com 的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限地访问外部资源，包括外部 MCP 服务器。你也可以[自定义或禁用 Copilot 云智能体的防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation** 或内容更完整的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会包含 **[WIP]**。此时请等待 Copilot 完成工作。这可能需要几分钟，可以趁此休息一下，或回顾到目前为止学到的内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看更新后的代码，其中包含新添加的 TSDoc 文档注释和其他文档。具体更改会有所不同。

    浏览更改时，留意 TSDoc 文档注释、TypeScript 约定和文件注释标题。这些要求来自你在练习 2 开始时查看的自定义指令文件。

6. 审查更新并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 你应该会在拉取请求的检查部分看到工作流已排队。正常情况下，单一 Astro 应用的项目检查会通过。这可能需要几分钟。

## 请求 GitHub Copilot 进行更改

与 Copilot 协作并非单向沟通。你可以像提及团队成员一样，在拉取请求评论或代码行内评论中提及 Copilot。Copilot 会读取这些评论，并启动另一个会话来处理反馈。由于结果不是确定性的，我们无法提供必须使用的固定提示。你可以要求 Copilot：

- 在每个代码文件顶部添加简要说明文件用途的注释标题。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，说明 Astro 应用的结构。

1. 添加评论，请求它更改生成的文档，并像提及其他用户一样提及 **@copilot**。可以使用上述任一建议，也可以提出其他与代码文档相关的要求。
2. 选择 **View Session**，观察 Copilot 执行更改。注意 Copilot 会启动一个新会话来更新内容。
3. 选择 **Back to pull request**，返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，拉取请求中应该会出现新的提交。
5. 选择 **Files changed** 选项卡，审查更改。

可以继续迭代，直到对结果满意。完成后，可以将 PR 从草稿状态改为准备审查，然后合并到 main 分支。

![将 PR 转为准备审查](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

接下来，查看 Copilot 为解决“在游戏详情页显示相关游戏”问题而创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Show related games on the game details page** 或内容更完整的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查更新并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有工作流正在等待批准。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 你应该会在拉取请求的检查部分看到工作流已排队。正常情况下，单一 Astro 应用的项目检查会通过。这可能需要几分钟。
9. **可选：** 也可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 中的终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已经构建了相关游戏功能！和之前一样，你可以通过迭代让 Copilot 更新结果。例如，可以要求 Copilot 调整显示的相关游戏数量，或添加文件注释标题和 TSDoc 文档注释（记住：分配这项任务时，你还没有更新自定义指令！）。和之前一样，可以在 **Conversation** 选项卡中添加新评论。Copilot 会读取评论并启动新会话。

## 审查无障碍功能

最后，审查使用无障碍自定义智能体实现的无障碍功能。此 PR 应同时包含练习 3 中要求实现的高对比度模式，以及练习 4 中在 mission control 里追加要求的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Add high contrast mode to website** 或内容更完整的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求标题中会包含 **[WIP]**。此时请等待 Copilot 完成工作。这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现时，特别留意：
   - 用于切换模式的切换 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查更新并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有工作流正在等待批准。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 你应该会在拉取请求的检查部分看到工作流已排队。正常情况下，单一 Astro 应用的项目检查会通过。这可能需要几分钟。
10. **可选：** 可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开 Codespace 中的终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确认模式正常工作，且页面重新加载后偏好仍然保留。

可以看到，无障碍自定义智能体帮助 Copilot 按照无障碍最佳实践实现了这些功能。如果发现无障碍问题或有改进建议，可以像处理前面的 PR 一样，在评论中提及 **@copilot** 并要求更新。

## 可选练习：继续委派任务

云智能体适合处理真实的待办事项，让你能够转而处理其他工作。可以通过创建更多问题并分配给 Copilot 来培养这种工作习惯。以下是一些建议：

- 在游戏详情页创建支持者兴趣表单。
- 为游戏列表页添加分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体学习路径。通过这些课程，你：

- **查看了本存储库自带的自定义指令文件**，以便稍后观察这些指令对云智能体输出的影响。
- **将议题分配给 Copilot 云智能体**，并观察它如何设置环境、规划并异步执行任务。
- **创建并使用了无障碍自定义智能体**，添加高对比度和浅色模式切换功能。
- **使用 Copilot agents 页面作为任务控制中心**，监控并引导正在处理任务的无障碍会话。
- **审查并迭代改进了云智能体创建的拉取请求**，通过提及 `@copilot` 请求更改，并批准工作流。

## 回顾和后续步骤

你已完成云智能体学习路径。若想继续探索，其他学习路径可以补充你在本课程中练习的内容：

- 🖥️ **[VS Code 学习路径](../../vscode/)** — 在 IDE 中直接探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 学习路径](../../cli/)** — 在终端中交付两项经过审查的更改，使用 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接。

在自己的存储库中，可以尝试以下后续练习：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
