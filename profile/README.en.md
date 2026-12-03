<p align="center">
  <a href="https://tianacloud.com"><img src="https://avatars.githubusercontent.com/u/323979827?s=200&amp;v=4" alt="Tiana" width="88" height="88"></a>
</p>

<h1 align="center">Tiana</h1>

<p align="center"><strong>Website: <a href="https://tianacloud.com">https://tianacloud.com</a></strong></p>

<p align="center">
  <strong>Cloud for AI Coding</strong><br>
  A cloud foundation for personal apps
</p>

<p align="center">Build with AI. Host your app. Make it part of your day.</p>

<p align="center">
  <a href="https://tianacloud.com">Get started</a> ·
  <a href="https://tianacloud.com/quickstart">Quick start</a> ·
  <a href="https://github.com/tianacloud/agent-skills">Agent Skills</a> ·
  <a href="https://github.com/tianacloud/template-apps">App templates</a>
</p>

<p align="center"><a href="https://github.com/tianacloud/.github/blob/main/profile/README.md">简体中文</a> · English</p>

---

## Turn an idea into an app you actually use

AI makes code easier to write. Apps still need somewhere to store data and files, run backend logic, call external services, and go live.

Tiana brings those pieces together. Start with a template or an existing project, then work with your coding agent to build a personal app around your own data. Focus on what the app should do; Tiana provides the cloud foundation for its code, data, and runtime.

## What you can build on

| Capability | Purpose |
| --- | --- |
| **Serverless SQLite** | Store structured application data and connect through SDKs or adapters. |
| **Serverless Git** | Host project source code and preserve its version history. |
| **Web hosting** | Publish your app with a URL you can open and share. |
| **Backend services and functions** | Run business logic that belongs on the server. |
| **File storage** | Store the images, files, and assets your app uses. |
| **Secrets management** | Manage credentials for external services your app calls. |
| **Third-party services** | Call Tencent Maps, Alibaba Cloud OCR, and speech-to-text from backend functions. Access is enabled per workspace; check the console for available services and quotas. |

## Start with your coding agent

1. **Open [Tiana](https://tianacloud.com)** and create an account or sign in.
2. **Install [Tiana Agent Skills](https://github.com/tianacloud/agent-skills)**. Requires Node.js 22.20 or later. Select your client in the installer, then reload its skills or start a new session.

   ```sh
   npx --yes @tianacloud/agent-skills@latest install
   ```

3. **Describe what you want to build**, then follow the authorization and deployment steps. For example:

   > Build me a personal expense tracker. Record income and expenses, show monthly summaries, store the data in Tiana, and publish a web app I can open on my phone.

You can also start from an app template and customize it through conversation. For DeepSeek Harness, install the [Tiana plugin](https://github.com/tianacloud/dsh-tiana) to browse templates, preview projects, and publish apps from the sidebar.

## Explore the projects

| Project | What it provides |
| --- | --- |
| [**agent-skills**](https://github.com/tianacloud/agent-skills) | Coding-agent workflows for accounts, instances, SQLite, Git, backends, secrets, and web apps. |
| [**cli**](https://github.com/tianacloud/cli) | Sign in, manage resources, work with databases and Git, and publish web apps. |
| [**dsh-tiana**](https://github.com/tianacloud/dsh-tiana) | A DeepSeek Harness plugin for customizing templates and deploying existing projects. |

### SDKs and SQLite access

For JavaScript / TypeScript apps, [**serverless-js**](https://github.com/tianacloud/serverless-js) (`@tianacloud/serverless`) provides access to Tiana through the standard Fetch API.

| Language | SDK | SQLite |
| --- | --- | --- |
| Node.js | [sdk-node](https://github.com/tianacloud/sdk-node) | [sdk-node-sqlite](https://github.com/tianacloud/sdk-node-sqlite) |
| Python | [sdk-python](https://github.com/tianacloud/sdk-python) | [sdk-python-sqlite](https://github.com/tianacloud/sdk-python-sqlite) |
| Go | [sdk-go](https://github.com/tianacloud/sdk-go) | [sdk-go-sqlite](https://github.com/tianacloud/sdk-go-sqlite) |
| Rust | [sdk-rust](https://github.com/tianacloud/sdk-rust) | [sdk-rust-sqlite](https://github.com/tianacloud/sdk-rust-sqlite) |

## Build with us

Found an issue or have a feature request? Open an issue in the relevant repository. Pull requests are welcome. Each repository documents its own installation steps, interfaces, and license.

<p align="center"><a href="https://tianacloud.com">Bring your ideas online. Make your apps your own.</a></p>
