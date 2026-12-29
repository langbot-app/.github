<p align="center">
  <a href="https://langbot.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/langbot-app/.github/main/profile/assets/brand/readme-dark-en.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/langbot-app/.github/main/profile/assets/brand/readme-light-en.png">
      <img src="https://raw.githubusercontent.com/langbot-app/.github/main/profile/assets/brand/readme-light-en.png" width="100%" alt="LangBot — AI agents that work in your chats.">
    </picture>
  </a>
</p>

<p align="center">让 AI 在对话里干活</p>

<p align="center">
  <a href="https://github.com/langbot-app/LangBot"><img src="https://img.shields.io/github/stars/langbot-app/LangBot?style=social" alt="GitHub Stars"></a>
  <a href="https://github.com/langbot-app/LangBot/releases/latest"><img src="https://img.shields.io/github/v/release/langbot-app/LangBot" alt="Release"></a>
  <a href="https://discord.gg/wdNEHETs87"><img src="https://img.shields.io/discord/1335141740050649118?logo=discord&label=Discord&color=%235462eb" alt="Discord"></a>
  <a href="https://x.com/langbotapp"><img src="https://img.shields.io/badge/X-%40langbotapp-000000?logo=x&logoColor=white" alt="X (@langbotapp)"></a>
</p>

---

**[LangBot](https://github.com/langbot-app/LangBot)** brings AI assistants into **Slack, Discord, Telegram, WeChat, QQ, Lark** and other chat apps to look after your community, take routine work off your team and answer customer questions. It is open source: you can host it yourself or use it online.

<p align="center">
  <img src="https://raw.githubusercontent.com/langbot-app/LangBot/master/res/langbot-overview.png" alt="LangBot web dashboard showing the workflow editor, live debug chat, monitoring, and model settings" width="720"/>
</p>

### Highlights

- **In the chat apps people already use.** Nobody has to switch tools or install a new app, and you manage all chat platforms from one web dashboard.
- **Connects the AI you already have.** Pick models from OpenAI, Anthropic Claude, Gemini or DeepSeek, run local models with Ollama, connect existing Dify, Coze or n8n apps, or load your own documents into a knowledge base.
- **Workflows for repeatable tasks.** Describe what you need to the Workspace assistant, and it builds the flow on a visual canvas, runs a test and enables it after you confirm.
- **Built for business and team operations.** Includes exception handling, rate limiting, access control, sensitive-word filtering, message and model call logs, usage monitoring, alerts, role-based workspace collaboration and CSV export. Licensed under Apache 2.0 for commercial use, with enterprise support available.

### Get Started

#### LangBot Cloud (Recommended)

[![Deploy on LangBot Cloud](https://raw.githubusercontent.com/langbot-app/LangBot/master/res/langbot-cloud.svg)](https://cloud.langbot.app)

[cloud.langbot.app](https://cloud.langbot.app)

Use LangBot online without renting a server or writing code. The free tier includes LangBot Models so you do not need your own API key, and platforms like QQ connect with a QR scan.

#### Self-host with one command

macOS / Linux:

```bash
curl -fsSL https://langbot.app/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://langbot.app/install.ps1 | iex
```

This installs [lbctl](https://github.com/langbot-app/langbot-cli), the LangBot CLI, and deploys LangBot natively (Python is set up automatically) or with Docker. No admin rights are needed. When it finishes, open `http://localhost:5300` and upgrade any time with `lbctl upgrade`.

#### Self-host with Docker Compose

With Git, Docker, and Docker Compose installed, run:

```bash
git clone https://github.com/langbot-app/LangBot
cd LangBot/docker
docker compose --profile all up -d
```

For either self-hosted option, open `http://localhost:5300` (or `http://YOUR_SERVER_IP:5300` for a remote server), pick a chat app, choose an AI and send a test message. See the [getting started guide](https://langbot.app/docs/en/insight/guide/) and [Docker deployment guide](https://langbot.app/docs/en/deploy/langbot/docker/) for details.

### Links

| | |
|---|---|
| 🌐 **Website** | [langbot.app](https://langbot.app) |
| 📖 **Documentation** | [langbot.app/docs](https://langbot.app/docs/en/insight/guide/) |
| ☁️ **Cloud** | [cloud.langbot.app](https://cloud.langbot.app) |
| 🧩 **Extension Marketplace** | [space.langbot.app/market](https://space.langbot.app/market) |
| 🗺️ **Roadmap** | [langbot.app/en/roadmap](https://langbot.app/en/roadmap) |
| 📝 **Blog** | [langbot.app/en/blog](https://langbot.app/en/blog) |

### Repositories

| Repository | Description |
|---|---|
| [**LangBot**](https://github.com/langbot-app/LangBot) | Core platform, web dashboard, documentation, plugin SDK and official plugins |
| [**langbot-cli**](https://github.com/langbot-app/langbot-cli) | `lbctl`, the LangBot command-line tool |

### Community

- [Discord](https://discord.gg/wdNEHETs87) (chat with the community and get help)
- [QQ Group (1030838208)](https://qm.qq.com/q/IrlV8QFacU) (中文社区)
- [Roadmap](https://langbot.app/en/roadmap) (see what's planned and vote on upcoming features)

---

<p align="center"><sub>Made with ❤️ by the LangBot community</sub></p>
