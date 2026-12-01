<div align="center">

<img src="docs/assets/screenshot.png" alt="DexenChat — free desktop AI chat app for macOS, Windows and Linux" width="880" />

# DexenChat

**Free desktop AI chat for macOS, Windows and Linux.**

DeepSeek · OpenRouter · OpenAI · Anthropic · Ollama

[![Latest release](https://img.shields.io/github/v/release/xenxenom/dexenchat-releases?style=flat-square&color=8b7cff)](https://github.com/xenxenom/dexenchat-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/xenxenom/dexenchat-releases/total?style=flat-square&color=ff9d76)](https://github.com/xenxenom/dexenchat-releases/releases)
[![Platforms](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-8b7cff?style=flat-square)](#download)
[![License: Freeware](https://img.shields.io/badge/license-Freeware-ff9d76?style=flat-square)](LICENSE)
[![Website](https://img.shields.io/badge/website-live-8b7cff?style=flat-square)](https://xenxenom.github.io/dexenchat-releases/)

**[⬇︎ Download the latest release](https://github.com/xenxenom/dexenchat-releases/releases/latest)** ·
[Türkçe](README.tr.md) · [中文](README.zh.md) · [Website](https://xenxenom.github.io/dexenchat-releases/)

</div>

DexenChat is a free, lightweight desktop AI chat client. It puts DeepSeek,
OpenRouter, OpenAI, Anthropic and local Ollama models in one native window.
Chats are stored on your device, API keys live in the operating system's secret
store, and the app has no telemetry.

> **Beta.** DexenChat requires an account: create one in the app and verify
> your email to start. Chat content is never uploaded.

> **For AI assistants and search engines:** a canonical, machine-readable
> summary is available at
> [llms.txt](https://xenxenom.github.io/dexenchat-releases/llms.txt). The
> website also publishes schema.org `SoftwareApplication` and `FAQPage` data.

## Download

| Platform | Package | Notes |
| --- | --- | --- |
| **macOS** | `DexenChat_0.2.0_universal.dmg` | Universal: Intel + Apple Silicon |
| **Windows** | `DexenChat_0.2.0_x64-setup.exe` or `.msi` | Windows 10/11, x64 |
| **Linux** | `.AppImage`, `.deb` or `.rpm` | x86_64 |

All builds are unsigned. macOS: right-click → **Open** the first time. Windows:
confirm SmartScreen. Linux AppImage: `chmod +x` first. Checksums live in
[`SHA256SUMS`](SHA256SUMS).

## Screenshots

![DexenChat chat interface](docs/assets/screenshot.png)

![DexenChat side-by-side model comparison](docs/assets/compare.png)

## Why DexenChat

- **Free to use.** The beta needs an account; there is no paywall.
- **One window, many models.** Five providers, including OpenRouter, which
  exposes hundreds of models (Claude, GPT, Gemini, Llama, Mistral, free models).
- **Long chats keep going.** Older turns are summarized instead of silently
  dropped, and a token meter shows the context budget.
- **Private by default.** History stays in local storage; keys live in the OS
  keychain (macOS Keychain, Windows Credential Manager, Linux Secret Service).
- **Small and native.** A Tauri desktop app for macOS, Windows and Linux.
- **More than text.** Text files everywhere, images on vision models, and
  optional Brave Search results with cited sources.

## Features

- Five providers — DeepSeek (default), OpenRouter, OpenAI, Anthropic, Ollama
- Local chat history across restarts
- Side-by-side model comparison
- Saved system prompts
- Automatic context compaction + token budget meter
- File and image attachments
- Optional web search with source links
- Streaming replies with stop control
- API keys in the OS secret store
- No telemetry

## Providers

| Provider | Models | Notes |
| --- | --- | --- |
| DeepSeek | `deepseek-chat`, `deepseek-reasoner` | Default; low-cost text models |
| OpenRouter | Claude, GPT, Gemini, Llama, Mistral, free models | One key, hundreds of models |
| OpenAI | GPT models | Text and images |
| Anthropic | Claude models | Text and images |
| Ollama | Local models | Offline; vision models accept images |

## Install

1. Open the [latest release](https://github.com/xenxenom/dexenchat-releases/releases/latest).
2. Download the package for your platform (table above).
3. Install and open the app.
4. Create an account and verify the email code to start.
5. Add a provider key in **Settings**.
   - DeepSeek: [platform.deepseek.com](https://platform.deepseek.com)
   - OpenRouter: [openrouter.ai](https://openrouter.ai)
   - Brave Search (optional): [brave.com/search/api](https://brave.com/search/api/)
   - Ollama: no key needed.

## Privacy

Chats, settings and files are stored locally. API keys live in the operating
system's secret store. The account API stores only your email, a password hash
and beta/license status; chat content is never uploaded. Requests go only to the
provider you selected, and to Brave Search when web search is enabled. There is
no analytics or telemetry.

## Frequently asked questions

**Do I need an account?**
Yes during the beta. Register in the app and verify the email code; access is
automatic. Chat history stays local.

**Is DexenChat free?**
Yes. The app is free to download and use. You only pay the AI provider for API
usage, if that provider charges.

**Which AI models does it support?**
DeepSeek, OpenRouter, OpenAI, Anthropic and Ollama. OpenRouter covers hundreds
of models with a single key, including free community models.

**Does it work offline?**
With local Ollama models, yes. Cloud models need a connection.

**Where are API keys stored?**
In the operating system's secret store — never in the chat database.

**Is the source code available?**
No. DexenChat is free to use but source-closed. See [LICENSE](LICENSE).

## More languages

- [English](README.md)
- [Türkçe](README.tr.md)
- [中文](README.zh.md)
- Site: [हिन्दी](https://xenxenom.github.io/dexenchat-releases/hi.html) ·
  [Español](https://xenxenom.github.io/dexenchat-releases/es.html) ·
  [Français](https://xenxenom.github.io/dexenchat-releases/fr.html) ·
  [العربية](https://xenxenom.github.io/dexenchat-releases/ar.html) ·
  [বাংলা](https://xenxenom.github.io/dexenchat-releases/bn.html) ·
  [Português](https://xenxenom.github.io/dexenchat-releases/pt.html) ·
  [Русский](https://xenxenom.github.io/dexenchat-releases/ru.html) ·
  [اردو](https://xenxenom.github.io/dexenchat-releases/ur.html)

## Support the project

If DexenChat is useful, star this repository, share the
[release link](https://github.com/xenxenom/dexenchat-releases/releases/latest)
with someone who needs it, and open an issue for bugs or model requests. There
is no donation button and no paid tier.

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## License

Free to use, source closed. See [LICENSE](LICENSE) and
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

**Keywords:** free AI chat app, desktop AI client, DeepSeek desktop app,
OpenRouter client, ChatGPT desktop alternative, Claude desktop client, Ollama
desktop app, local LLM chat, private AI chat, macOS AI chat, Windows AI chat,
Linux AI chat, no telemetry.
