# 我的 AI 能力工具箱

已收藏 6 个 AI 能力扩展项目。项目源码分别保存在我的 GitHub Fork 仓库里，本页提供中文导航。

## 项目清单

| 项目 | 我的仓库 | 能做什么 | 原项目 |
| --- | --- | --- | --- |
| Anthropic Skills | [anthropic-skills](https://github.com/maasmishel695-ctrl/anthropic-skills) | 文档处理、创意设计、开发与 MCP 构建的技能示例 | [anthropics/skills](https://github.com/anthropics/skills) |
| OpenAI Plugins | [openai-plugins](https://github.com/maasmishel695-ctrl/openai-plugins) | Codex 插件示例，包括设计、知识管理、网站及移动应用开发 | [openai/plugins](https://github.com/openai/plugins) |
| Superpowers | [superpowers](https://github.com/maasmishel695-ctrl/superpowers) | 需求梳理、计划、调试、测试和审查等 AI 编程技能 | [obra/superpowers](https://github.com/obra/superpowers) |
| Playwright MCP | [playwright-mcp](https://github.com/maasmishel695-ctrl/playwright-mcp) | 让支持 MCP 的 AI 客户端操作网页、读取网页结构和执行浏览器任务 | [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) |
| MCP 参考工具集 | [mcp-reference-servers](https://github.com/maasmishel695-ctrl/mcp-reference-servers) | 文件、Git、网页抓取、记忆和时间等参考工具实现 | [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) |
| Browser Use | [browser-use](https://github.com/maasmishel695-ctrl/browser-use) | 根据自然语言任务操作网页，提供 Python、CLI、Skills 与 MCP 入口 | [browser-use/browser-use](https://github.com/browser-use/browser-use) |

## 从哪里开始

- 想做文档或尝试创意技能：先看 Anthropic Skills 的 `skills/` 目录。
- 想增强 Codex：先看 OpenAI Plugins 的 `plugins/` 目录；每个插件有自己的技能、配置和使用条件。
- 想让 AI 帮忙写代码、调试：先看 Superpowers 的 README，按所用客户端的安装方式操作。
- 想让 AI 操作网页：比较 Playwright MCP 和 Browser Use；前者是 MCP 浏览器工具，后者是浏览器代理项目。
- 想学习制作自己的工具：看 MCP 参考工具集的 `src/` 和各工具 README；官方说明这些是教学参考实现，需要按具体用途评估后使用。

## Skills、MCP 和 Fork 的区别

- **Skills**：教 AI 完成特定任务的说明、脚本和资源，通常以 `SKILL.md` 为入口。
- **MCP**：让 AI 客户端连接并调用外部工具和数据的接口。
- **Fork**：把开源项目复制到自己的 GitHub 账号，保留来源与同步关系。

本次完成的是 GitHub 收藏与源码副本，尚未把这些项目安装到电脑或连接到 AI 客户端。Fork 不会自动启用技能。

## 下载与更新

1. 打开对应的个人仓库。
2. 查看 README，并确认支持你使用的 AI 客户端。
3. 需要下载源码时，点击绿色 **Code → Download ZIP**。
4. 需要更新副本时，点击 **Sync fork** 查看上游变化；有自己的修改时先检查差异。
5. 按各项目 README 安装所需组件并配置客户端；API 密钥仅在需要的具体服务中配置。

## 来源与许可证

各项目保留原作者、许可证和版权说明。修改、分发或用于其他项目时，请阅读对应项目及具体技能目录中的许可证。

检索日期：2026-12-24。`openai/skills` 在检索时已声明弃用并推荐 `openai/plugins`，因此本收藏选择后者。
