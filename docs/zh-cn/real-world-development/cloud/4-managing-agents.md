---
title: "练习 4：监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot 云智能体处理了三个独立任务，目标是改进用户体验并添加功能。云智能体能够异步、自主地工作，但监控这些任务仍然很重要。

你可以使用多种工具来管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，可以查看所有拥有未关闭拉取请求 (PR) 的智能体任务，了解智能体执行的操作，甚至在会话进行中引导它。

本课将学习如何：

- 使用智能体页面监控云智能体任务。
- 引导进行中的会话，要求它添加其他功能。

## 场景

团队让智能体创建高对比度模式后，意识到也应该添加浅色模式。既然已经开始更新网站样式并添加切换功能，顺便实现此功能就很合理。现在，你需要引导智能体，让它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该会看到已分配给 Copilot 的任务，例如：
    - 更新代码库文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 创建 Copilot 工作环境。
    - 设置 MCP 服务器。
    - 执行完成任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤取决于 Copilot 工作的当前状态和采用的方案。

4. 同时留意右侧显示的拉取请求 (PR) 面板。你可以在这里查看 PR 和已更改的文件，以便进一步监控。

## 引导云智能体

现在已经了解当前运行的任务，接下来在智能体处理高对比度模式时，要求 Copilot 同时加入浅色模式切换功能。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

    ![mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到 Copilot 完成设置并开始处理任务。看到类似下方的消息时，表示它已经开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务截图，突出显示“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 继续处理任务

和之前一样，Copilot 会继续处理更新后的任务！收到消息时，它可能正在执行某个步骤；完成该步骤后，就会将新要求纳入工作流程。

与之前一样，这需要几分钟。这段时间可以暂停一下，回顾到目前为止学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot agents 页面，这是监控和引导 GitHub Copilot 云智能体任务的中心位置。借助该任务控制中心，你可以跟踪所有正在进行和已完成的任务、审查正在执行的工作，甚至重新引导进行中的任务，以调整范围或补充说明。

本课介绍了以下概念：

- 使用 mission control 和智能体页面监控云智能体任务。
- 重新引导进行中的会话，要求它添加其他功能。

Copilot 正在完成无障碍功能。接下来，我们将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
