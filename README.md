<p align="center">
  <img src="./logo.png" alt="TWEAK IDE Logo" width="120" height="120" style="border-radius: 24px;" />
</p>

<h1 align="center">TWEAK IDE <span style="font-size: 0.55em; color: #38BDF8;">v1.2.2</span></h1>

<p align="center">
  <strong>10.1+ Billion Free Cloud Tokens/Month · 100% Offline Local AI · Native Jupyter Notebooks · Visual Desktop Control</strong><br>
  <em>The Sovereign, Zero-Subscription AI IDE Built for Speed, Privacy, and Autonomous Engineering.</em>
</p>

<p align="center">
  <a href="https://github.com/sherlock-dev-ai/Tweak-IDE-Local-AI-FREE/releases/tag/v1.2.2"><img src="https://img.shields.io/badge/Release-v1.2.2-0ea5e9?style=flat-square&logo=github" alt="Release v1.2.2" /></a>
  <a href="#-free-cloud-llm-101-billion-free-tokens"><img src="https://img.shields.io/badge/Free%20Cloud%20AI-10.1B%2B%20Tokens%2Fmo-10b981?style=flat-square&logo=cloudflare" alt="10.1B+ Free Cloud Tokens" /></a>
  <a href="https://ollama.com"><img src="https://img.shields.io/badge/Local%20AI-Ollama%20Offline-8b5cf6?style=flat-square&logo=ollama" alt="Ollama Offline" /></a>
  <a href="https://discord.com/invite/5ZBsasgryX"><img src="https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Join Community Discord" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3b82f6?style=flat-square" alt="License MIT" /></a>
</p>

<p align="center">
  <a href="https://github.com/sherlock-dev-ai/Tweak-IDE-Local-AI-FREE/releases/download/v1.2.2/Tweak.IDE.Setup.1.2.2.exe">
    <img src="https://img.shields.io/badge/Download%20Tweak%20IDE%20v1.2.2-Windows%20Installer%20(.exe)-0284c7?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows Installer v1.2.2" />
  </a>
  &nbsp;
  <a href="https://discord.com/invite/5ZBsasgryX">
    <img src="https://img.shields.io/badge/Join%20Community-Discord%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Community Discord" />
  </a>
</p>

---

## ⚡ Why TWEAK IDE?

Most modern AI editors lock your best coding models behind **$20/month subscriptions**, strict token caps, or forced cloud telemetry.

**TWEAK IDE v1.2.2** gives you **both worlds completely free**:
- **☁️ Free Cloud Mode (Default — 10.1+ Billion Free Tokens/Month):** Powered by **FreeLLMAPI** (`kilo-auto/free`, NVIDIA Nemotron 3.5 Super VL, Nemotron 3 Ultra 550B, Nemotron 3.5 Lightning, ERNIE 5.5 Flash, OpenRouter Free) with **zero API key setup** and automatic multi-model failover.
- **🦙 Local Offline Mode (100% Private):** Flip the **[Cloud | Local]** toggle in 1 click to run **Ollama** (`Qwen 2.5 Coder`, `DeepSeek R1`, `Llama 3.2`, `Qwen3-VL`) completely offline on your own hardware — zero code ever leaves your machine.

---

## 🏆 TWEAK IDE vs Other AI IDEs

| Feature | **TWEAK IDE v1.2.2** | **Cursor** | **Windsurf** | **VS Code + Copilot** | **Trae** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Price** | **$0 Forever (Free)** | $20 / month | $15 / month | $10 / month | Free (Rate-limited) |
| **Free Cloud Token Pool** | **10.1B+ Tokens / mo (Zero Config)** | 500 fast reqs (Paid) | Credits capped | Capped free tier | Cloud queue limits |
| **100% Offline Local AI** | **Built-in Ollama + Auto-Daemon** | Manual proxy / limited | ❌ No | ❌ Limited | ❌ Cloud only |
| **1-Click `[Cloud \| Local]` Toggle** | **✅ Instant Header Switch** | ❌ No | ❌ No | ❌ No | ❌ No |
| **Dual Side-by-Side AI Chat** | **✅ Built-in Benchmarking** | ❌ No | ❌ No | ❌ No | ❌ No |
| **Native Jupyter `.ipynb` + Variables** | **✅ Full-Width + Variable Inspector** | Extension needed | Extension needed | Extension needed | Extension needed |
| **Desktop Control Visual Agent (Beta)** | **✅ Screen Vision + App Automation** | ❌ No | ❌ No | ❌ No | ❌ No |
| **1-Click Cloud Hosting & Dev Tunnels** | **✅ 6 Hosts + MS Dev Tunnels** | ❌ No | ❌ No | Partial (Tunnels) | ❌ No |
| **In-App GitHub Updater** | **✅ 1-Click Update Ready** | Auto-update | Auto-update | Auto-update | Auto-update |
| **Privacy & Source Sovereignty** | **✅ 100% Local-First, Zero Lock-in** | Cloud-dependent | Cloud-dependent | Cloud-dependent | Cloud-dependent |

---

## ☁️ Free Cloud LLM (10.1+ Billion Free Tokens) & Local Toggle

TWEAK IDE integrates the **FreeLLMAPI** free-tier routing architecture right out of the box:

- **Default Cloud Mode:** Fresh installs start in **Cloud** mode automatically — chat, generate code, and run multi-file edits immediately without needing a GPU or downloading multi-GB weights.
- **10.1B+ Monthly Free Token Pool:** Access free models including:
  - `FreeLLM Auto Router` (`kilo-auto/free`) — automatically routes across healthy free endpoints
  - `NVIDIA Nemotron 3.5 Super VL` (Multimodal + Coding)
  - `NVIDIA Nemotron 3 Ultra 550B` (Flagship Reasoning & Architecture)
  - `NVIDIA Nemotron 3.5 Lightning` (Ultra-low latency)
  - `Baidu ERNIE 5.5 Flash` & `OpenRouter Free`
- **Automatic Failover:** If an endpoint hits a rate limit (`429`) or transient error, TWEAK IDE automatically fails over to the next healthy free model mid-request.
- **Custom FreeLLMAPI Router Support:** Have your own self-hosted FreeLLMAPI server (`http://localhost:3001/v1`)? Configure your URL and `freellmapi-...` key in the Model Selector's **Cloud Free** tab.
- **1-Click `[Cloud | Local]` Toggle:** Switch seamlessly between **Cloud** and **Local (Ollama)** directly from the AI Assistant header.

---

## 📸 Latest Application Screenshots

### 🏠 Welcome Screen & Workspace Launcher
<p align="center">
  <img src="docs/screenshots/welcome-screen.png" alt="Tweak IDE Welcome Screen" width="92%" />
  <br>
  <em>Clean dark workspace launcher with quick open, repository cloning, mode switcher, and in-app updater.</em>
</p>

### 💻 Main Code Editor, Diff Review & AI Coding Agent
<p align="center">
  <img src="docs/screenshots/code-editor.png" alt="Tweak IDE Code Editor" width="92%" />
  <br>
  <em>Monaco Editor with multi-tab editing, Explorer, Integrated Terminal, and AI Assistant.</em>
</p>

<p align="center">
  <img src="docs/screenshots/diff-review.png" alt="Inline Diff Review & AI Agent" width="92%" />
  <br>
  <em>Inline green/red diff proposals with Accept/Reject controls and real-time task verification.</em>
</p>

### 🤖 AI Assistant & Dual Side-by-Side Chat
<p align="center">
  <img src="docs/screenshots/ai-agent.png" alt="Tweak AI Assistant" width="46%" />
  &nbsp;
  <img src="docs/screenshots/dual-chat.png" alt="Dual Chat Benchmarking" width="46%" />
  <br>
  <em>Compare Cloud FreeLLMAPI models and Local Ollama models side-by-side in Dual Chat mode.</em>
</p>

### 📓 Full-Width Jupyter Notebooks & Live Variable Inspector
<p align="center">
  <img src="docs/screenshots/notebook.png" alt="Jupyter Notebook Mode" width="46%" />
  &nbsp;
  <img src="docs/screenshots/notebook-variables.png" alt="Notebook Variables Inspector" width="46%" />
  <br>
  <em>Full-width Colab-style Python notebooks with execution ticks (✓), collapsible outputs (&gt;), and live DataFrame inspection.</em>
</p>

### 🌐 Built-In Terminal, Dev Tunnels & 1-Click Cloud Hosting
<p align="center">
  <img src="docs/screenshots/integrated-terminal.png" alt="Integrated Terminal" width="31%" />
  &nbsp;
  <img src="docs/screenshots/ports-tunnels.png" alt="Ports and Microsoft Dev Tunnels" width="31%" />
  &nbsp;
  <img src="docs/screenshots/cloud-hosting.png" alt="1-Click Cloud Hosting" width="31%" />
  <br>
  <em>PowerShell/CMD/Git Bash terminal, instant public Dev Tunnels, and 1-click deploys to Netlify, Vercel, GitHub Pages, Cloudflare, Render & Railway.</em>
</p>

### 🎨 Obsidian OLED & Custom Themes
<p align="center">
  <img src="docs/screenshots/theme-obsidian.png" alt="Obsidian OLED Theme" width="92%" />
  <br>
  <em>Four built-in themes (Obsidian OLED, Midnight, Rose Quartz, Verdant) plus full custom token editor.</em>
</p>

---

## 🆕 What's New in v1.2.2

- **☁️ FreeLLMAPI Cloud Mode by Default (10.1B+ Free Tokens/Mo):** Instant zero-config cloud AI out of the box with `[Cloud | Local]` header toggle and automatic failover.
- **🎨 Redesigned AI Assistant Header:** Clean 2-row header prevents title wrapping, displays friendly cloud model names, and keeps all controls accessible.
- **📓 Notebook Enhancements:** Full-width responsive cell layout, `>` button to minimize/expand individual cell outputs, and green checkmarks (`✓`) next to executed cells.
- **🔄 In-App Updater:** Built-in **Update** button in the TitleBar checks GitHub Releases and applies new installers in 1 click.
- **💻 Terminal Backspace & Prompt Fix:** Eliminated double-backspace echoes (`2 4 6 8` glitch) and locked prompt boundaries so `PS C:\path>` cannot be deleted.
- **🦙 Ollama `spawn EBUSY` Fix:** Safe stream flushing + OS process detection + Windows Shell launch for zero-error local Ollama setup.
- **🖥️ Hardware-Aware Beta Lab (Desktop Control):** Dynamic GPU/VRAM detection for your PC, full-screen neon control perimeter, and balanced multi-app support (Blender, Unity, Unreal, Roblox Studio, OS).

---

## 📦 Installation (Windows)

1. Download the latest installer: **[`Tweak.IDE.Setup.1.2.2.exe`](https://github.com/sherlock-dev-ai/Tweak-IDE-Local-AI-FREE/releases/download/v1.2.2/Tweak.IDE.Setup.1.2.2.exe)**
2. Run the one-click installer (no admin required).
3. Start coding immediately with **Free Cloud AI** — or toggle to **Local** anytime to use Ollama offline!

### Binary Verification (v1.2.2)
- **File:** `Tweak.IDE.Setup.1.2.2.exe`
- **Size:** `95.29 MB` (`99,914,987 bytes`)
- **SHA-256:** `6B90F86D53EB6EECBCFED31641ED749DBA68474F9ED7CA0516505141BFA12D4A`

```powershell
Get-FileHash -Path ".\Tweak.IDE.Setup.1.2.2.exe" -Algorithm SHA256
```

---

## 💬 Community & Support

Have feedback, feature requests, or want to share what you built with Tweak IDE?

<p align="center">
  <a href="https://discord.com/invite/5ZBsasgryX">
    <img src="https://img.shields.io/badge/Join%20Our%20Discord-https%3A%2F%2Fdiscord.com%2Finvite%2F5ZBsasgryX-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord Community Invite" />
  </a>
</p>

- **Discord Server:** [https://discord.com/invite/5ZBsasgryX](https://discord.com/invite/5ZBsasgryX)
- **GitHub Issues:** [Report a bug or request a feature](https://github.com/sherlock-dev-ai/Tweak-IDE-Local-AI-FREE/issues)
- **License:** [MIT License](LICENSE)
