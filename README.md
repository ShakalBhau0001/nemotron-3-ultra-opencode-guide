# 🚀 Nemotron 3 Ultra + OpenCode Guide

**Run NVIDIA Nemotron 3 Ultra in your terminal for free, using OpenCode and NVIDIA's hosted API. No local GPU required.**

![License](https://img.shields.io/badge/License-MIT-green.svg)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-blue)
![Level](https://img.shields.io/badge/Level-Beginner%20Friendly-brightgreen)

> ⚠️ NVIDIA currently lists a free endpoint, but availability, limits and trial terms can change.

---

## 🧠 Philosophy

- **Simple** – short steps, copy-paste friendly commands
- **Safe** – your API key never goes into the repo
- **Honest** – free access can change, so always check the official pages

---

## 📑 Table of Contents

- [Quick Start (5 Minutes)](#-quick-start-5-minutes)
- [What You Need](#-what-you-need)
- [Step-by-Step Setup](#-step-by-step-setup)
- [Manual Configuration](#️-manual-configuration-optional)
- [Useful OpenCode Commands](#-useful-opencode-commands)
- [Troubleshooting](#-troubleshooting)
- [FAQ](#-faq)
- [Security Tips](#-security-tips)
- [Important Details](#-important-details)
- [Official Links](#-official-links)
- [Roadmap](#️-roadmap)
- [License](#-license)

---

## ⚡ Quick Start (5 Minutes)

Already comfortable with the terminal? Here is the short version:

```bash
# 1. Install OpenCode
npm install -g opencode-ai

# 2. Go to your project folder and start OpenCode
cd /path/to/your/project
opencode

# 3. Inside OpenCode
/connect        # choose NVIDIA, paste your API key
/models         # select nvidia/nemotron-3-ultra-550b-a55b
```

Then type your first coding task and press Enter. New to this? Follow the detailed steps below.

---

## ✅ What You Need

| Requirement                               | Details                                                          |
| ----------------------------------------- | ---------------------------------------------------------------- |
| Terminal                                  | Terminal (macOS/Linux), PowerShell or Windows Terminal (Windows) |
| NVIDIA account                            | Free, sign up on NVIDIA's website                                |
| NVIDIA API key                            | Generated from the model page (Step 1)                           |
| OpenCode                                  | Installed in Step 2                                              |
| Node.js (only for the npm install method) | Install from nodejs.org                                          |
| GPU                                       | **Not needed**, the model runs on NVIDIA's servers               |
| Internet                                  | Required, every request goes to NVIDIA's hosted API              |

---

## 📁 Repository Structure

```
nemotron-3-ultra-opencode-guide/
├── README.md                # This guide
├── opencode.json            # Manual config template (no real key)
├── .gitignore               # Keeps your real opencode.json out of git
└── LICENSE                  # MIT License
```

---

## 🪜 Step-by-Step Setup

### 🔑 Step 1: Get Your NVIDIA API Key

1. Open the official NVIDIA Nemotron 3 Ultra model page
2. Sign in or create a free NVIDIA account
3. Click **Generate API Key**
4. Copy the key and keep it somewhere safe

Your key looks like this:

```
nvapi-xxxxxxxxxxxxxxxx
```

> 🔒 Never share your API key publicly or paste it into screenshots, issues or commits.

---

### 📦 Step 2: Install OpenCode

Pick **one** method.

**Option A: Install script (macOS / Linux)**

```bash
curl -fsSL https://opencode.ai/install | bash
```

**Option B: npm (all platforms, needs Node.js)**

```bash
npm install -g opencode-ai
```

**Check that it installed:**

```bash
opencode --version
```

If you see a version number, you are good. If you get "command not found", close and reopen your terminal, then try again.

> 💡 **Windows users:** if the install script does not work, use Option B (npm) in PowerShell. Check the OpenCode docs for the currently recommended Windows setup.

---

### 🔌 Step 3: Connect NVIDIA to OpenCode

Go to the folder where you want to work and start OpenCode:

```bash
cd /path/to/your/project
opencode
```

Inside OpenCode, run:

```
/connect
```

1. Select **NVIDIA** from the provider list
2. Paste your API key (`nvapi-...`) when asked
3. Press Enter

---

### 🤖 Step 4: Select Nemotron 3 Ultra

Inside OpenCode, run:

```
/models
```

Search for and select:

```
nvidia/nemotron-3-ultra-550b-a55b
```

---

### 💻 Step 5: Start Building

Type your first task, for example:

```
Build a premium landing page with a glossy 3D object.
Use a modern, polished UI with smooth animations,
responsive design, and production-quality code.
```

OpenCode will now work with Nemotron 3 Ultra as your terminal coding agent.

**Prompt tips for better results:**

- Be specific: mention the language, framework and features you want
- Break big tasks into smaller steps
- Ask it to explain changes before editing important files

---

## ⚙️ Manual Configuration (Optional)

Prefer a config file over `/connect`? Edit this file:

| OS            | Path                                           |
| ------------- | ---------------------------------------------- |
| macOS / Linux | `~/.config/opencode/opencode.json`             |
| Windows       | `%USERPROFILE%\.config\opencode\opencode.json` |

1. Copy [`opencode.json`](opencode.json) from this repo
2. Save it as `opencode.json` at the path above
3. Replace `nvapi-YOUR_KEY_HERE` with your own key
4. Run `opencode` and select the model with `/models`

> ⚠️ Never commit your real `opencode.json`. It is already listed in `.gitignore`.

---

## ⌨️ Useful OpenCode Commands

| Command              | What it does                         |
| -------------------- | ------------------------------------ |
| `/connect`           | Add or change a provider and API key |
| `/models`            | Choose which model to use            |
| `opencode --version` | Check the installed version          |

Run `/help` inside OpenCode to see the full list of commands.

---

## 🛠️ Troubleshooting

| Problem                         | What to try                                                                                                             |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `opencode: command not found`   | Close and reopen the terminal. For npm installs, make sure Node.js is installed and npm's global folder is in your PATH |
| Model not showing in `/models`  | Re-run `/connect`, select NVIDIA again, then search the exact ID `nvidia/nemotron-3-ultra-550b-a55b`                    |
| `401` / `403` / invalid API key | Generate a new key, copy it again without extra spaces, and re-run `/connect`                                           |
| `429` / rate limit errors       | The free endpoint has limits. Wait a few minutes and try again                                                          |
| Slow or timed-out responses     | Check your internet, try a shorter prompt, or retry later                                                               |
| Free access stopped working     | NVIDIA may have changed trial terms. Check the official model page                                                      |
| Config file not detected        | Check the file path for your OS and confirm the JSON is valid (no missing commas or quotes)                             |

---

## ❓ FAQ

**Is it really free?**
  NVIDIA currently lists the endpoint as free, but this can change. Check NVIDIA's page and trial terms.

**Do I need a GPU?**
  No. The model runs on NVIDIA's servers. You only need internet and a terminal.

**Where is my API key stored?**
  `/connect` stores it locally on your machine. With manual config, it sits in your `opencode.json`.

**Can I use this on Windows?**
  Yes, the npm method works in PowerShell. See the OpenCode docs for the latest Windows guidance.

**Can I use another model later?**
  Yes. Run `/models` and pick any model available from your connected providers.

---

## 🔒 Security Tips

- Never push your real `opencode.json` or `.env` to GitHub
- If you accidentally leak a key, **revoke it and generate a new one immediately**
- Do not share screenshots that show your API key
- Review code that the AI writes before running it, especially shell commands

---

## 📊 Important Details

| Item              | Value                                                                 |
| ----------------- | --------------------------------------------------------------------- |
| Model ID          | `nvidia/nemotron-3-ultra-550b-a55b`                                   |
| API Endpoint      | `https://integrate.api.nvidia.com/v1`                                 |
| Context           | Up to 1M tokens                                                       |
| Total Parameters  | 550B-class (NVIDIA lists 561B in endpoint specs)                      |
| Active Parameters | 55B                                                                   |
| Use Cases         | Agentic reasoning, coding, planning, tool calling, long-context tasks |

---

## 🔗 Official Links

- [NVIDIA Nemotron 3 Ultra model page](https://build.nvidia.com/)
- [OpenCode Documentation](https://opencode.ai/docs/)
- [OpenCode NVIDIA Provider Guide](https://opencode.ai/docs/providers/)
- NVIDIA Model Card (available on the model page)

---

## 🗺️ Roadmap

- [ ] Quick start and step-by-step setup
- [ ] Troubleshooting and FAQ
- [ ] Add screenshots of each step
- [ ] Add detailed Windows (PowerShell) walkthrough
- [ ] Add more example prompts

---

## 🤝 Contributing

Found a mistake or a broken link? Open an issue or send a pull request. Please never include real API keys.

---

## 📜 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

 ## ⚠️ Disclaimer
 
> NVIDIA's hosted endpoint is currently listed as free, but access, quotas, availability and trial terms may change. Usage is subject to NVIDIA's applicable API Trial Terms and the model's license.

> This guide is for educational and informational purposes only. No income, employment or other outcome is guaranteed.

> NVIDIA, Nemotron, OpenCode and other product names are trademarks of their respective owners.

---

## 🪪 Author

> **Creator: Shakal Bhau**

> **GitHub: [ShakalBhau0001](https://github.com/ShakalBhau0001)**

---

## ⭐ Support

If you like this project, consider giving it a ⭐ on GitHub!

---
