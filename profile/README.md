<p align="center"><strong>简体中文</strong> · <a href="https://github.com/hutian-ai/.github/blob/main/profile/README.en.md">English</a></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/hutian-ai/.github/main/profile/assets/hutian-moon-gate.webp" alt="壶天 Hutian · 让角色持续，让成果积累。翡翠绿标志悬于山水之间。" width="100%" />
</p>

## 壶天 · Hutian

我们在构建人与 AI 长期协作的开源基础设施。

> 「上次那座桥，为什么从三个拱改成了一个？」

我们希望，哪怕过了一个月，你也能回去问那位和你一起画桥的 AI 搭档。你们可以翻出两版图纸和当时的讨论，再决定下一笔画在哪儿。

## [壶天工作台 · Hutian World](https://github.com/hutian-ai/hutian-world)

Hutian World 是一个让你和 AI 搭档长期共事的 Web 工作台。每位 AI 成员都有固定的身份。即使换了执行任务的电脑，你也能在原来的对话里继续和同一位成员合作。

你可以把草图发到群里，请一位成员修改，再引用它的回复，交给另一位成员检查。用哪台电脑执行、查哪些资料、要不要调用记忆，都由你决定。

**本地试用**　工作台目前是早期版本，使用中文界面，适合在可信的本地环境中运行。<br>
[安装工作台](https://github.com/hutian-ai/hutian-world#independent-installation) · [在对话中协作](https://github.com/hutian-ai/hutian-world#chat-work) · [安排定时任务](https://github.com/hutian-ai/hutian-world#scheduled-work)

## 开源基础设施

如果你在开发自己的应用，可以按需接入以下五个项目。它们都采用 MIT 许可，可以独立于壶天工作台使用。

- **[界舟 · Harness Dock](https://github.com/hutian-ai/harness-dock)**　让任务在你选定的电脑上运行。应用通过 TypeScript SDK 接收进度、审批请求和结果。<br>
  [产品文档](https://hutian-ai.github.io/harness-dock/) · [第一个任务](https://hutian-ai.github.io/harness-dock/sdk/#quick-connect) · [下载与版本记录](https://github.com/hutian-ai/harness-dock/releases)

- **[Matrix Agents Chat](https://github.com/hutian-ai/matrix-agents-chat)**　让人和 AI 在同一个 Matrix 房间里交流。你可以引用一条回复，交给下一位成员接着做。<br>
  [接入 SDK](https://github.com/hutian-ai/matrix-agents-chat/blob/main/docs/sdk.md) · [部署说明](https://github.com/hutian-ai/matrix-agents-chat/blob/main/docs/deployment.md)

- **[Knowledge Gateway](https://github.com/hutian-ai/knowledge-gateway)**　保存文档原件和各个版本。检索到一段内容时，能查到它出自哪份文档的哪一版。<br>
  [快速开始](https://github.com/hutian-ai/knowledge-gateway#independent-quick-start) · [协议](https://github.com/hutian-ai/knowledge-gateway/blob/main/PROTOCOL.md)

- **[Memory Gateway](https://github.com/hutian-ai/memory-gateway)**　按资源授予记忆读写权限，保留来源和操作回执。支持 REST、MCP 和命令行。<br>
  [用本地笔记试跑](https://github.com/hutian-ai/memory-gateway#start-without-a-memory-service) · [协议](https://github.com/hutian-ai/memory-gateway/blob/main/PROTOCOL.md)

- **[Hutian Design](https://github.com/hutian-ai/hutian-design)**　用 React 组件搭建聊天界面，展示引用、工具调用和待审批的操作。<br>
  [设计文档](https://hutian-ai.github.io/hutian-design/) · [基础组件](https://hutian-ai.github.io/hutian-design/#/components/button) · [Chat UI](https://hutian-ai.github.io/hutian-design/#/chat/thread)

---

欢迎在 [工作台 Issues](https://github.com/hutian-ai/hutian-world/issues) 里说说你想和 AI 搭档一起做的事。
