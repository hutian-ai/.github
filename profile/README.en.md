<p align="center"><a href="https://github.com/hutian-ai">简体中文</a> · <strong>English</strong></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/hutian-ai/.github/main/profile/assets/hutian-moon-gate.webp" alt="Hutian 壶天. A shared world. Work that lasts. The emerald mark sits above a mountain lake." width="100%" />
</p>

## Hutian · 壶天

We’re building open-source infrastructure for long-term collaboration between people and AI.

**Persistent teammates. Shared knowledge. Work that lasts.**

> “Why did we change that bridge from three arches to one?”

A month later, we want you to be able to return to the same conversation and ask the AI teammate who helped you draw the bridge. Together, you can pull up both drawings, revisit the decision, and decide what to sketch next.

## [Hutian World](https://github.com/hutian-ai/hutian-world)

Hutian World is a web workspace for long-term collaboration with AI teammates. Each teammate keeps its identity, so you can pick up the conversation even after moving the work to another computer.

Share a sketch in a group chat, ask one teammate to revise it, then quote the reply and ask another to review it. You choose which machine runs the task, which documents to consult, and whether to use memory.

**Try it locally.** This early version is designed for a trusted local environment. The interface is in Chinese.<br>
[Installation](https://github.com/hutian-ai/hutian-world#independent-installation) · [Working in chat](https://github.com/hutian-ai/hutian-world#chat-work) · [Scheduled tasks](https://github.com/hutian-ai/hutian-world#scheduled-work)

## Open-source infrastructure

Building your own app? Each of these five projects is available under the MIT license and can be used independently of Hutian World.

- **[Harness Dock](https://github.com/hutian-ai/harness-dock)** runs tasks on the computer you choose. The TypeScript SDK brings progress updates, approval requests, and results back to your app.<br>
  [Docs](https://hutian-ai.github.io/harness-dock/) · [Run your first task](https://hutian-ai.github.io/harness-dock/sdk/#quick-connect) · [Downloads and releases](https://github.com/hutian-ai/harness-dock/releases)

- **[Matrix Agents Chat](https://github.com/hutian-ai/matrix-agents-chat)** brings people and AI teammates into the same Matrix room. Quote a reply and hand it off to the next teammate.<br>
  [SDK guide](https://github.com/hutian-ai/matrix-agents-chat/blob/main/docs/sdk.md) · [Deployment](https://github.com/hutian-ai/matrix-agents-chat/blob/main/docs/deployment.md)

- **[Knowledge Gateway](https://github.com/hutian-ai/knowledge-gateway)** keeps original documents and their versions so you can trace a search result to the exact version it came from.<br>
  [Quick start](https://github.com/hutian-ai/knowledge-gateway#independent-quick-start) · [Protocol](https://github.com/hutian-ai/knowledge-gateway/blob/main/PROTOCOL.md)

- **[Memory Gateway](https://github.com/hutian-ai/memory-gateway)** lets you grant read and write access to each memory resource. Track sources and operation receipts through REST, MCP, or the CLI.<br>
  [Try local notes](https://github.com/hutian-ai/memory-gateway#start-without-a-memory-service) · [Protocol](https://github.com/hutian-ai/memory-gateway/blob/main/PROTOCOL.md)

- **[Hutian Design](https://github.com/hutian-ai/hutian-design)** provides React components for building chat interfaces with citations, tool calls, and approval prompts.<br>
  [Docs](https://hutian-ai.github.io/hutian-design/) · [Components](https://hutian-ai.github.io/hutian-design/#/components/button) · [Chat UI](https://hutian-ai.github.io/hutian-design/#/chat/thread)

---

What would you like to build with an AI teammate? [Tell us in Hutian World Issues](https://github.com/hutian-ai/hutian-world/issues).
