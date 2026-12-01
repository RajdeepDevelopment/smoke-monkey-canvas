# Smoke Monkey Canvas — Local-First Visual Multi-Agent AI & MCP Workspace 🐒

<p align="center">
  <img src="https://raw.githubusercontent.com/RajdeepDevelopment/smoke-monkey-canvas/main/docs/assets/smoke-monkey-banner.png" alt="Smoke Monkey Canvas — Local-First Visual Multi-Agent AI and MCP Workspace" width="100%" />
</p>

> **Open-source TypeScript visual multi-agent swarm canvas and Model Context Protocol (MCP) workspace built on [Smoke Monkey Harness](https://github.com/RajdeepDevelopment/smoke-monkey-harness).**
> Deploy, cron-schedule, and orchestrate autonomous AI agents locally on an infinite spatial canvas with `node:sqlite` persistence and zero cloud lock-in.
> 🌐 **Project Portal:** [rajdeepdevelopment.github.io/smoke-monkey-canvas](https://rajdeepdevelopment.github.io/smoke-monkey-canvas/) · **Harness & Simulator:** [smokemonkey.in/solutions/multi-agent-swarm-canvas](https://smokemonkey.in/solutions/multi-agent-swarm-canvas)

[![Version](https://img.shields.io/badge/version-1.4.1-blue.svg)](https://github.com/RajdeepDevelopment/smoke-monkey-canvas/releases)
[![License](https://img.shields.io/badge/license-Sustainable%20Use-orange.svg)](LICENSE.md)
[![Node.js](https://img.shields.io/badge/node-%3E%3D22.0.0-brightgreen.svg)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue.svg)](https://www.typescriptlang.org/)
[![npm](https://img.shields.io/badge/npm-%40smoke--monkey%2Fcanvas-cb3837.svg?logo=npm)](https://www.npmjs.com/package/@smoke-monkey/canvas)
[![Docker Hub](https://img.shields.io/docker/pulls/rajdeepsadhu/smoke-monkey-canvas?logo=docker&label=Docker%20Hub)](https://hub.docker.com/r/rajdeepsadhu/smoke-monkey-canvas)

<p align="center">
  <a href="https://cloud.digitalocean.com/apps/new?repo=https://github.com/RajdeepDevelopment/smoke-monkey-canvas/tree/main" target="_blank" rel="noopener noreferrer">
    <img src="https://raw.githubusercontent.com/RajdeepDevelopment/smoke-monkey-canvas/main/assets/deploy-digitalocean.svg" alt="Deploy to DigitalOcean" height="38" />
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://render.com/deploy?repo=https://github.com/RajdeepDevelopment/smoke-monkey-canvas" target="_blank" rel="noopener noreferrer">
    <img src="https://raw.githubusercontent.com/RajdeepDevelopment/smoke-monkey-canvas/main/assets/deploy-render.svg" alt="Deploy to Render" height="38" />
  </a>
</p>

---

## 🚀 Download Desktop App (1-Click Install)

Download the standalone native Tauri desktop application for offline privacy and local execution:

| Platform | Download Link | Type | Status |
|:---|:---|:---|:---|
| **🍏 macOS (Apple Silicon)** | [**⬇️ Download .dmg**](https://github.com/RajdeepDevelopment/smoke-monkey-canvas/releases/download/v1.4.1/Smoke.Monkey.Canvas_1.4.1_aarch64.dmg) | Apple Silicon Disk Image (`aarch64`) | **Latest v1.4.1** |
| **🍏 macOS (App Archive)** | [**⬇️ Download .app.tar.gz**](https://github.com/RajdeepDevelopment/smoke-monkey-canvas/releases/download/v1.4.1/Smoke.Monkey.Canvas_aarch64.app.tar.gz) | Standalone App Bundle | **Latest v1.4.1** |
| **🪟 Windows (10 / 11 64-bit)** | [**⬇️ Download .exe**](https://github.com/RajdeepDevelopment/smoke-monkey-canvas/releases/download/v1.4.1/Smoke.Monkey.Canvas_1.4.1_x64-setup.exe) / [`.msi`](https://github.com/RajdeepDevelopment/smoke-monkey-canvas/releases/download/v1.4.1/Smoke.Monkey.Canvas_1.4.1_x64_en-US.msi) / [Install Script](install-windows.ps1) | NSIS, MSI &amp; PowerShell | **Latest v1.4.1** |
| **🐧 Linux (x86_64)** | [**⬇️ Download .AppImage**](https://github.com/RajdeepDevelopment/smoke-monkey-canvas/releases/download/v1.4.1/Smoke.Monkey.Canvas_1.4.1_amd64.AppImage) / [`.deb`](https://github.com/RajdeepDevelopment/smoke-monkey-canvas/releases/download/v1.4.1/Smoke.Monkey.Canvas_1.4.1_amd64.deb) / [`.rpm`](https://github.com/RajdeepDevelopment/smoke-monkey-canvas/releases/download/v1.4.1/Smoke.Monkey.Canvas-1.4.1-1.x86_64.rpm) | AppImage, DEB, RPM &amp; [Script](install-linux.sh) | **Latest v1.4.1** |

> 🌐 **Prefer the web browser or full download portal?** Visit the **[Desktop Download Portal](https://rajdeepdevelopment.github.io/smoke-monkey-canvas/download.html)** or launch via NPX: `npx @smoke-monkey/canvas start`


## What is Smoke Monkey Canvas?

**Smoke Monkey Canvas** (`@smoke-monkey/canvas`) is a local-first, self-hosted visual workspace and GUI orchestrator for autonomous AI agents. Built in TypeScript on top of **[smoke-monkey-harness](https://github.com/RajdeepDevelopment/smoke-monkey-harness)**, it lets developers create, organize, and run multi-agent AI swarms simultaneously on an infinite drag-and-drop canvas. Each agent node maintains its own system prompt, LLM provider (Ollama, Anthropic Claude, OpenAI, Google Gemini, NVIDIA NIM, Groq, DeepSeek), cron schedule, stdio/SSE Model Context Protocol (MCP) servers, reusable skills, working directory, and persistent multi-turn SQLite chat history.

### Why Canvas?

| Problem | Canvas Solution |
|---------|----------------|
| Running agents one at a time in a terminal | Parallel agents on an infinite spatial canvas |
| Losing chat history on page refresh | Persistent multi-turn sessions per agent in SQLite |
| Cron jobs polluting interactive chat threads | Separate cron execution history with `⏰` badge |
| No visual feedback during agent execution | Live streaming via WebSocket with tool call timeline |
| Hard-coded model providers | Swap providers (NVIDIA, OpenAI, Anthropic, Groq, etc.) per agent |

---

## Features

- 🗺️ **Infinite Canvas** — drag, zoom, and organize agents spatially
- 🤖 **Multi-Agent Orchestration** — run dozens of agents simultaneously, each fully isolated
- 💬 **Persistent Chat Sessions** — multi-turn conversations survive page refreshes
- ⏰ **Cron Scheduling** — schedule agents to run automatically on any cron expression
- 🔌 **MCP Server Integration** — attach any MCP server (Firecrawl, GitHub, Slack, Tavily, etc.) per agent
- 📚 **Skills Library** — attach reusable skill documents to give agents domain expertise
- 🌊 **Live Streaming** — real-time text deltas, tool calls, and reasoning via WebSocket
- 🔑 **Multi-Provider Support** — NVIDIA, OpenAI, Anthropic, Gemini, Groq, DeepSeek, Ollama, and more
- 🗄️ **Zero-Native-Deps SQLite** — uses Node.js built-in `node:sqlite` (no native compile steps)
- 📦 **Fully Portable** — copy the directory into any project and run it

---

## Architecture

```
smoke-monkey-canvas/
├── server/                    # Express + WebSocket backend (TypeScript)
│   ├── app.server.ts          # Entry point, mounts all routers
│   └── features/
│       ├── agent/             # Agent CRUD, runner, chat sessions, cron
│       │   ├── agent.server.ts    # REST API routes
│       │   ├── agent.runner.ts    # Harness execution engine
│       │   ├── agent.db.ts        # SQLite queries (runs, sessions, messages)
│       │   ├── agent.cron.ts      # Cron scheduler
│       │   └── agent.types.ts     # Shared type definitions
│       ├── core/
│       │   ├── database.db.ts     # Bootstrap, migrations, SQLite singleton
│       │   └── ws.server.ts       # WebSocket broadcast server
│       ├── mcp/               # MCP server registry & stock MCPs
│       ├── settings/          # API key management
│       ├── skill/             # Skills library management
│       └── space/             # Canvas node positions
└── web/                       # React + Vite frontend
    └── src/features/
        ├── agent/             # Agent drawer, chat UI, history tabs
        ├── space/             # Canvas renderer, node components
        └── mcp/               # MCP configuration UI
```

**Data flow:**
1. User interacts with Canvas UI (React/Vite)
2. REST calls → Express server → SQLite (agent config, chat history)
3. Agent run → `AgentRunner` → `smoke-monkey-harness` → LLM provider
4. Events stream back → WebSocket → UI live updates

---

## Quick Start

### 📦 Fresh Local Installation (macOS, Linux & Windows)

Clone the repository and run the one-command installer for your platform:

#### 🍎 macOS:
```bash
git clone https://github.com/RajdeepDevelopment/smoke-monkey-canvas.git
cd smoke-monkey-canvas
./install-mac.sh
```
> Validates Node.js & Rust, installs workspace dependencies, compiles the frontend bundle, packages the native macOS desktop app with signed permissions, and installs it directly into `/Applications/Smoke Monkey Canvas.app`.

#### 🐧 Linux:
```bash
git clone https://github.com/RajdeepDevelopment/smoke-monkey-canvas.git
cd smoke-monkey-canvas
./install-linux.sh
```
> Checks WebKitGTK/GUI dependencies, installs all packages, builds the web distribution, and compiles the native desktop binary.

#### 🪟 Windows (PowerShell or Command Prompt):
```powershell
git clone https://github.com/RajdeepDevelopment/smoke-monkey-canvas.git
cd smoke-monkey-canvas
powershell -ExecutionPolicy Bypass -File .\install-windows.ps1
```
> *Or double-click `install-windows.bat` directly from File Explorer.*

#### 🌐 Universal Auto-Detector:
```bash
./install.sh
```
> Automatically detects your host OS (macOS, Linux, or Windows) and executes the matching platform installer.

---

### 🚀 Option 1: Global CLI & Background Daemon (Recommended)

Install globally once, then control your background Canvas from any terminal directory:

```bash
# 1. Install globally
npm install -g @smoke-monkey/canvas

# 2. Start Canvas as a background daemon (warp-cli style)
smoke-monkey start

# 3. Check status, port, and PID
smoke-monkey status

# 4. View live logs anytime
smoke-monkey logs -f

# 5. Open Web UI in browser
smoke-monkey open

# 6. Stop the background daemon
smoke-monkey stop
```

*(You can also use `canvas` or `smoke-monkey-canvas` as command aliases).*

---

### ⚡ Option 2: Instant Zero-Install with NPX

Run directly without installing:

```bash
# Start background daemon
npx @smoke-monkey/canvas start

# Check status
npx @smoke-monkey/canvas status

# Stop background daemon
npx @smoke-monkey/canvas stop
```

---

### 🐳 Option 2: Docker — Official Image (All Platforms)

Pre-built multi-arch image available on Docker Hub. Works on **Mac (Intel & Apple Silicon), Linux, and Windows** — no build step needed.

> 🐳 **[hub.docker.com/r/rajdeepsadhu/smoke-monkey-canvas](https://hub.docker.com/r/rajdeepsadhu/smoke-monkey-canvas)**

#### Quickest way — one command:

```bash
docker run -d \
  --name smoke-monkey-canvas \
  -p 3333:3333 \
  -v smoke_canvas_data:/app/data \
  rajdeepsadhu/smoke-monkey-canvas:latest
```

Then open **http://localhost:3333** 🚀

#### Using Docker Compose (Canvas + PostgreSQL)

Includes the Canvas server and an optional dedicated PostgreSQL instance running on a **unique port (`15432`)** to ensure zero conflicts with existing local databases:

```bash
# 1. Start all services in the background
docker compose up -d

# 2. View running services and health status
docker compose ps

# 3. View live server logs
docker compose logs -f canvas

# 4. Stop all services
docker compose down
```

The Web UI is accessible at **http://localhost:3333**, and SQLite database data is persisted automatically in the `smoke_canvas_data` volume.

#### Useful Docker commands

```bash
# Pull the latest image manually
docker pull rajdeepsadhu/smoke-monkey-canvas:latest

# Run with a custom port
docker run -d -p 8080:3333 -v smoke_canvas_data:/app/data rajdeepsadhu/smoke-monkey-canvas:latest

# View logs
docker logs -f smoke-monkey-canvas

# Stop & remove
docker stop smoke-monkey-canvas && docker rm smoke-monkey-canvas

# Available tags
# latest  — always the most recent stable build
# 1.0.0   — pinned release
```

> **Supported platforms:** `linux/amd64` · `linux/arm64` (Apple Silicon native)

---

### 💻 Option 3: Local Development from Source

#### Prerequisites

- **Node.js ≥ 22.0.0** (required for `node:sqlite` built-in)
- An API key for at least one LLM provider (e.g., `NVIDIA_API_KEY`, `OPENAI_API_KEY`)

#### 1. Clone & Install

```bash
git clone https://github.com/RajdeepDevelopment/smoke-monkey-canvas.git
cd smoke-monkey-canvas

# Install dependencies and build web client
npm install
npm run build
```

#### 2. Launch

```bash
npm start
```

Canvas is now running at **http://localhost:3333** 🚀

### Development Mode (hot-reload UI)

```bash
# Terminal 1 — start backend
npm start

# Terminal 2 — start frontend dev server
npm run dev:web
```

Frontend dev server runs at `http://localhost:5173` and proxies API/WS calls to the backend.

---

## ☁️ 1-Click Cloud Deployment

Deploy your personal, persistent multi-agent canvas to the cloud in under 60 seconds with verified 1-click templates:

<div align="center">

| Cloud Provider | 1-Click Deployment Button | Configuration Blueprint | Database Persistence |
| :--- | :---: | :---: | :---: |
| **DigitalOcean App Platform**<br><sub>Container runtime with zero-ops management</sub> | <a href="https://cloud.digitalocean.com/apps/new?repo=https://github.com/RajdeepDevelopment/smoke-monkey-canvas/tree/main" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/RajdeepDevelopment/smoke-monkey-canvas/main/assets/deploy-digitalocean.svg" alt="Deploy to DigitalOcean" height="36" /></a> | [`.do/deploy.template.yaml`](.do/deploy.template.yaml) | Official Docker Hub Image |
| **Render**<br><sub>Managed web service with attached persistent SSD</sub> | <a href="https://render.com/deploy?repo=https://github.com/RajdeepDevelopment/smoke-monkey-canvas" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/RajdeepDevelopment/smoke-monkey-canvas/main/assets/deploy-render.svg" alt="Deploy to Render" height="36" /></a> | [`render.yaml`](render.yaml) | Persistent Disk (`/app/data`) |
| **Koyeb**<br><sub>Serverless containers with worldwide edge routing</sub> | <a href="https://app.koyeb.com/deploy?type=docker&name=smoke-monkey-canvas&docker=docker.io/rajdeepsadhu/smoke-monkey-canvas:latest&ports=3333;http;/" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/RajdeepDevelopment/smoke-monkey-canvas/main/assets/deploy-koyeb.svg" alt="Deploy to Koyeb" height="36" /></a> | Docker Hub Official | Port 3333 HTTP |
| **Railway**<br><sub>Full infrastructure canvas with unmetered WebSockets</sub> | <a href="https://railway.com/new" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/RajdeepDevelopment/smoke-monkey-canvas/main/assets/deploy-railway.svg" alt="Deploy on Railway" height="36" /></a> | [`.railway/railway.ts`](.railway/railway.ts) | 5 GB Persistent Volume |

</div>

> 📖 **Need a complete walkthrough or custom VPS deployment?**  
> Check our full interactive guide: **[docs/deploy.html](https://rajdeepdevelopment.github.io/smoke-monkey-canvas/deploy.html)**

Production stack on any Linux VM with Docker (Caddy handles automatic TLS and the WebSocket upgrade):

```bash
cd deploy
cp .env.example .env      # set SMOKE_DOMAIN to your hostname
docker compose -f docker-compose.vps.yml up -d
```

Every provider mounts a persistent volume at `/app/data`, which is where the SQLite database lives. Without it, agents and chat history are lost on every deploy.

---

## Configuration

### Setting API Keys

API keys can be set two ways:

1. **Via the UI**: Open any agent → Settings → Provider → paste key
2. **Via environment variables**: Set before starting the server

```bash
# Supported environment variable names
export NVIDIA_API_KEY=nvapi-...
export OPENAI_API_KEY=sk-...
export ANTHROPIC_API_KEY=sk-ant-...
export GEMINI_API_KEY=AIza...
export GROQ_API_KEY=gsk_...
export OPENROUTER_API_KEY=sk-or-...
export DEEPSEEK_API_KEY=sk-...
```

Keys set in the UI are stored encrypted in SQLite at `~/.smoke-monkey/canvas.db`.

### Supported Providers

| Provider | Env Variable | Models |
|----------|-------------|--------|
| NVIDIA NIM | `NVIDIA_API_KEY` | `nvidia/nemotron-3-super-120b-a12b`, `deepseek-ai/deepseek-v4-pro`, etc. |
| OpenAI | `OPENAI_API_KEY` | `gpt-6-astra`, `gpt-6-luna`, etc. |
| Anthropic | `ANTHROPIC_API_KEY` | `claude-opus-5-5`, `claude-sonnet-5-5`, etc. |
| Google Gemini | `GEMINI_API_KEY` | `gemini-4-argon`, `gemini-3.8-flash`, etc. |
| Groq | `GROQ_API_KEY` | `openai/gpt-oss-120b`, `qwen/qwen3.8-27b`, etc. |
| DeepSeek | `DEEPSEEK_API_KEY` | `deepseek-v4-pro`, `deepseek-flash` |
| Ollama | _(no key)_ | Any local model |

---

## Creating Your First Agent

1. **Click `+ New Agent`** on the canvas toolbar
2. **Name your agent** and select a model/provider
3. **Write a system prompt** describing the agent's role
4. *(Optional)* Attach **MCP servers** (e.g., Firecrawl for web research)
5. *(Optional)* Attach **skills** from the library
6. *(Optional)* Set a **cron schedule** (e.g., `0 9 * * 1-5` for weekday morning runs)
7. **Click Run** or **type in the chat** to start an interactive session

---

## Chat Sessions & History

Each agent maintains:

- **Multi-turn chat sessions** — conversations persist across page refreshes
- **Cron execution history** — isolated from interactive chats, shown with `⏰ Cron Job` badge
- **History tab filters** — view `All`, `💬 Chats`, or `⏰ Cron Jobs` separately

The **Session system** uses SQLite (`chat_sessions`, `chat_messages` tables) so conversations are never lost, even if the server restarts.

---

## REST API

The server exposes a REST API at `http://localhost:3333/api`:

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/agents` | List all agents |
| `POST` | `/api/agents` | Create agent |
| `GET` | `/api/agents/:id` | Get agent details |
| `PATCH` | `/api/agents/:id` | Update agent config |
| `DELETE` | `/api/agents/:id` | Delete agent |
| `POST` | `/api/agents/:id/run` | Trigger manual run |
| `POST` | `/api/agents/:id/stop` | Stop running agent |
| `GET` | `/api/agents/:id/runs` | List runs (filterable by `trigger_type`) |
| `GET` | `/api/agents/runs/:runId` | Get run details + events |
| `GET` | `/api/agents/:id/sessions` | List chat sessions |
| `POST` | `/api/agents/:id/sessions` | Create new session |
| `GET` | `/api/agents/:id/sessions/:sessionId/messages` | Get session messages |
| `DELETE` | `/api/agents/:id/sessions/:sessionId` | Delete session |
| `POST` | `/api/agents/:id/mcps` | Attach MCP server |
| `DELETE` | `/api/agents/:id/mcps/:mcpId` | Detach MCP server |
| `POST` | `/api/agents/:id/skills` | Attach skill |
| `DELETE` | `/api/agents/:id/skills/:skillId` | Detach skill |

**WebSocket:** Connect to `ws://localhost:3333/ws` for live agent events.

---

## Standalone / Embedded Use

Canvas is **fully portable**. You can embed it inside another project:

```bash
# Copy or pull the canvas directory into your project
cp -r smoke-monkey-canvas ./my-project/canvas
cd ./my-project/canvas
npm install && npm --prefix web install && npm run build:web
npm start
```

It runs completely independently with its own SQLite database, web UI, and WebSocket server.

---

## License

Smoke Monkey Canvas is released under the **[Sustainable Use License (SUL)](LICENSE.md)**.

**Summary:**
- ✅ Free to use for personal projects, research, and internal business tooling
- ✅ Free to modify and redistribute non-commercially
- ❌ You may **not** offer Canvas as a commercial hosted service or SaaS product without a commercial license
- ❌ You may **not** remove or obscure license notices

For commercial licensing, contact: [rajdeep@smokemonkey.dev](mailto:rajdeep@smokemonkey.dev)

---

## Contributing

We welcome contributions! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.

- 🐛 **Found a bug?** → [Open an issue](.github/ISSUE_TEMPLATE/bug_report.md)
- 💡 **Have an idea?** → [Request a feature](.github/ISSUE_TEMPLATE/feature_request.md)
- 🔒 **Security issue?** → See [SECURITY.md](SECURITY.md)

---

## Use Canvas as an MCP Server (`canvas-mcp`)

External coding assistants (**Claude Code**, **Cursor**, **Antigravity**) can spawn agents, organize spatial zones, attach MCP tools, and delegate tasks directly on your canvas via stdio MCP:

```json
{
  "mcpServers": {
    "smoke-monkey-canvas": {
      "command": "npx",
      "args": ["-y", "@smoke-monkey/canvas", "mcp"]
    }
  }
}
```

---

## Related Projects & Official Links

| Resource | Link |
|----------|------|
| **Documentation & Overview Portal** | [rajdeepdevelopment.github.io/smoke-monkey-canvas](https://rajdeepdevelopment.github.io/smoke-monkey-canvas/) |
| **Desktop App Downloads** | [rajdeepdevelopment.github.io/smoke-monkey-canvas/download.html](https://rajdeepdevelopment.github.io/smoke-monkey-canvas/download.html) |
| **Cloud & Docker Deploy Guide** | [rajdeepdevelopment.github.io/smoke-monkey-canvas/deploy.html](https://rajdeepdevelopment.github.io/smoke-monkey-canvas/deploy.html) |
| **npm Package (`@smoke-monkey/canvas`)** | [npmjs.com/package/@smoke-monkey/canvas](https://www.npmjs.com/package/@smoke-monkey/canvas) |
| **Docker Hub Image** | [hub.docker.com/r/rajdeepsadhu/smoke-monkey-canvas](https://hub.docker.com/r/rajdeepsadhu/smoke-monkey-canvas) |
| **smoke-monkey-harness** | [github.com/RajdeepDevelopment/smoke-monkey-harness](https://github.com/RajdeepDevelopment/smoke-monkey-harness) ([smokemonkey.in](https://smokemonkey.in/solutions/multi-agent-swarm-canvas)) |
| **@smoke-monkey/ui** | [npmjs.com/package/@smoke-monkey/ui](https://www.npmjs.com/package/@smoke-monkey/ui) |

---

<p align="center">
  Built with ❤️ by <a href="https://github.com/RajdeepDevelopment">RajdeepDevelopment</a>
</p>
