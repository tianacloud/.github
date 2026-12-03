<p align="center">
  <a href="https://tianacloud.com"><img src="https://avatars.githubusercontent.com/u/323979827?s=200&amp;v=4" alt="Tiana" width="88" height="88"></a>
</p>

<h1 align="center">Tiana</h1>

<p align="center"><strong>官网：<a href="https://tianacloud.com">https://tianacloud.com</a></strong></p>

<p align="center">
  <strong>为个人应用而生的云底座</strong><br>
  Cloud for AI Coding
</p>

<p align="center">用 AI 开发、托管和分享你的个人 Web 应用。</p>

<p align="center">
  <a href="https://tianacloud.com">开始使用</a> ·
  <a href="https://tianacloud.com/quickstart">新手入门</a> ·
  <a href="https://github.com/tianacloud/agent-skills">Agent Skills</a> ·
  <a href="https://github.com/tianacloud/template-apps">应用模板</a>
</p>

<p align="center">简体中文 · <a href="https://github.com/tianacloud/.github/blob/main/profile/README.en.md">English</a></p>

---

## 从一个想法，到一个真正用起来的应用

AI 让写代码变得更容易，应用还需要保存数据、托管文件、运行后端、调用外部服务和发布上线。

Tiana 把这些能力放在一起，让你和 Coding Agent 从模板或现有项目出发，构建围绕自己数据的个人应用。你专注于需求和体验，Tiana 承接代码、数据与应用运行。

## 为应用提供什么

| 能力 | 用途 |
| --- | --- |
| **Serverless SQLite** | 保存应用的结构化数据，通过 SDK 或适配器接入。 |
| **Serverless Git** | 托管项目源码，保留代码的版本历史。 |
| **Web 应用托管** | 发布应用，获得可访问、可分享的网址。 |
| **后端服务与函数** | 执行需要在服务端完成的业务逻辑。 |
| **文件存储** | 保存应用使用的图片、文件与素材。 |
| **密钥管理** | 管理应用调用外部服务所需的凭据。 |
| **三方服务** | 通过后端函数调用腾讯地图、阿里云 OCR 文字识别和语音转文本；按空间开放，具体可用服务与额度以控制台为准。 |

## 和你的 Coding Agent 一起开始

1. **打开 [Tiana](https://tianacloud.com)**，注册或登录账号。
2. **安装 [Tiana Agent Skills](https://github.com/tianacloud/agent-skills)**。需要 Node.js 22.20 或更新版本；按安装器提示选择客户端，完成后重载技能或开始新会话。

   ```sh
   npx --yes @tianacloud/agent-skills@latest install
   ```

3. **告诉 Agent 你想做什么**，按提示完成授权与部署，例如：

   > 帮我做一个个人账本应用：记录收支、按月份查看统计，把数据保存到 Tiana，并发布成可以在手机浏览器打开的网页。

也可以先从应用模板开始，再通过对话调整功能。使用 DeepSeek Harness 时，可以安装 [Tiana 插件](https://github.com/tianacloud/dsh-tiana)，在侧栏浏览模板、预览项目并发布应用。

## 找到适合你的入口

| 项目 | 介绍 |
| --- | --- |
| [**agent-skills**](https://github.com/tianacloud/agent-skills) | 为 Coding Agent 提供账号、实例、SQLite、Git、后端、密钥和 Web 应用工作流。 |
| [**cli**](https://github.com/tianacloud/cli) | 登录、管理资源、操作数据库与 Git，以及发布 Web 应用的命令行工具。 |
| [**dsh-tiana**](https://github.com/tianacloud/dsh-tiana) | DeepSeek Harness 插件：从模板定制应用，或部署已有项目。 |

### SDK 与 SQLite 接入

JavaScript / TypeScript 应用可使用 [**serverless-js**](https://github.com/tianacloud/serverless-js)（`@tianacloud/serverless`），通过标准 Fetch API 接入 Tiana。

| 语言 | SDK | SQLite |
| --- | --- | --- |
| Node.js | [sdk-node](https://github.com/tianacloud/sdk-node) | [sdk-node-sqlite](https://github.com/tianacloud/sdk-node-sqlite) |
| Python | [sdk-python](https://github.com/tianacloud/sdk-python) | [sdk-python-sqlite](https://github.com/tianacloud/sdk-python-sqlite) |
| Go | [sdk-go](https://github.com/tianacloud/sdk-go) | [sdk-go-sqlite](https://github.com/tianacloud/sdk-go-sqlite) |
| Rust | [sdk-rust](https://github.com/tianacloud/sdk-rust) | [sdk-rust-sqlite](https://github.com/tianacloud/sdk-rust-sqlite) |

## 一起完善 Tiana

遇到问题或有功能建议，欢迎在对应仓库提交 Issue；代码改进也欢迎通过 Pull Request 交流。安装步骤、接口说明和许可证以各仓库文档为准。

<p align="center"><a href="https://tianacloud.com">让想法上线，让应用融入日常。</a></p>
