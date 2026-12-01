# Changelog

## 0.2.0 — 2026-12-01

Beta release.

### Accounts

- Email + password registration with a 6-digit email verification code
- Password reset by email code
- Automatic access after email verification; admin can still block or hold an account
- Argon2id password hashing, JWT access tokens, rotating refresh tokens
- Transactional email through Resend

### App

- Login, registration, verification, reset and pending-access screens
- Session tokens stored in the operating system keychain
- English is the default interface; English and Turkish are complete
- All chat, provider, attachment, compaction and search features from 0.1.0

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
