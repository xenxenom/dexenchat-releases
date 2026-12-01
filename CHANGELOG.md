# Changelog

## 0.1.0 — 2026-12-01

First public release for macOS, Windows and Linux.

### Chat

- Five providers: DeepSeek (default), OpenRouter, OpenAI, Anthropic, Ollama
- Local chat history that survives restarts
- Side-by-side model comparison
- Saved system prompts
- Streaming replies with a stop control
- Automatic context compaction with a token budget meter

### Input and tools

- Text file attachments on every provider
- Image attachments on vision models
- Optional Brave Search web lookup with cited sources

### Privacy and platform

- API keys stored in macOS Keychain, Windows Credential Manager or Linux Secret Service
- No telemetry and no backend
- Universal macOS DMG, Windows MSI/NSIS installers, Linux AppImage/DEB/RPM packages
