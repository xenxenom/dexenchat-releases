# DexenChat

**Free desktop AI chat app for macOS, Windows and Linux.** DeepSeek, OpenRouter,
OpenAI, Anthropic and local Ollama models in one lightweight window.

[Download the latest release](https://github.com/xenxenom/dexenchat-releases/releases/latest) ·
[Website](https://xenxenom.github.io/dexenchat-releases/) ·
[Türkçe](README.tr.md) · [中文](README.zh.md)

![DexenChat screenshot](docs/assets/screenshot.png)

## Features

- **Five providers** — DeepSeek (default), OpenRouter, OpenAI, Anthropic and Ollama
- **Local history** — chats and messages stay on your device
- **Model comparison** — ask one question to two models side by side
- **Saved system prompts** — reusable instructions with a title
- **Context compaction** — long chats are summarized instead of being cut off
- **Token meter** — see the estimated context budget while you type
- **Files and images** — text files everywhere; images on models that support them
- **Web search** — optional Brave Search results with cited sources
- **API keys in the OS keychain** — macOS Keychain, Windows Credential Manager or Linux Secret Service
- **No telemetry** — the app has no backend of its own

## Supported providers and models

| Provider | Examples | Notes |
| --- | --- | --- |
| DeepSeek | `deepseek-chat`, `deepseek-reasoner` | Default; text-only |
| OpenRouter | Claude, GPT, Gemini, Llama, Mistral, free models | One key, hundreds of models |
| OpenAI | GPT models | Text and images |
| Anthropic | Claude models | Text and images |
| Ollama | Local models | Text and images on vision models |

## Install

1. Open the [latest release](https://github.com/xenxenom/dexenchat-releases/releases/latest).
2. Download the package for your platform:
   - macOS: `.dmg` (universal, Intel and Apple Silicon)
   - Windows: `.msi` or `.exe` (x64)
   - Linux: `.AppImage` or `.deb` (x64)
3. Install and open the app.
   - macOS is unsigned: right-click → **Open** the first time.
   - Windows SmartScreen may ask you to confirm.
   - Linux AppImage: `chmod +x DexenChat*.AppImage` first if needed.
4. Add a provider key in **Settings**. DeepSeek keys come from
   [platform.deepseek.com](https://platform.deepseek.com); OpenRouter keys from
   [openrouter.ai](https://openrouter.ai).

## Privacy

Chats and settings are stored locally. API keys live in the operating system's
secret store. Requests go only to the provider you selected (and to Brave Search
when web search is on). There is no analytics or telemetry.

## License

Free to use, source closed. See [LICENSE](LICENSE) and
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The source code is not
published.

## Languages

- [English](README.md)
- [Türkçe](README.tr.md)
- [中文](README.zh.md)
- More languages on the site: [हिन्दी](https://xenxenom.github.io/dexenchat-releases/hi.html) ·
  [Español](https://xenxenom.github.io/dexenchat-releases/es.html) ·
  [Français](https://xenxenom.github.io/dexenchat-releases/fr.html) ·
  [العربية](https://xenxenom.github.io/dexenchat-releases/ar.html) ·
  [বাংলা](https://xenxenom.github.io/dexenchat-releases/bn.html) ·
  [Português](https://xenxenom.github.io/dexenchat-releases/pt.html) ·
  [Русский](https://xenxenom.github.io/dexenchat-releases/ru.html) ·
  [اردو](https://xenxenom.github.io/dexenchat-releases/ur.html)
