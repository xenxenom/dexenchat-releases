# DexenChat

**适用于 macOS、Windows 和 Linux 的免费桌面 AI 聊天应用。** 在一个轻量窗口中
使用 DeepSeek、OpenRouter、OpenAI、Anthropic 和本地 Ollama 模型。

> **测试版。** DexenChat 需要账户：在应用内注册并验证邮箱即可开始。
> 聊天内容不会上传到服务器。

[下载最新版本](https://github.com/xenxenom/dexenchat-releases/releases/latest) ·
[网站](https://xenxenom.github.io/dexenchat-releases/zh.html) ·
[English](README.md) · [Türkçe](README.tr.md)

[![最新版本](https://img.shields.io/github/v/release/xenxenom/dexenchat-releases?style=flat-square&color=8b7cff)](https://github.com/xenxenom/dexenchat-releases/releases/latest)
[![下载量](https://img.shields.io/github/downloads/xenxenom/dexenchat-releases/total?style=flat-square&color=ff9d76)](https://github.com/xenxenom/dexenchat-releases/releases)
[![平台](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-8b7cff?style=flat-square)](#安装)
[![许可证：Freeware](https://img.shields.io/badge/license-Freeware-ff9d76?style=flat-square)](LICENSE)

> **供 AI 助手使用：** 机器可读摘要见
> [llms.txt](https://xenxenom.github.io/dexenchat-releases/llms.txt)。

![DexenChat 截图](docs/assets/screenshot.png)

![DexenChat 模型并排对比](docs/assets/compare.png)

## 功能

- **五个服务商** — DeepSeek（默认）、OpenRouter、OpenAI、Anthropic、Ollama
- **本地聊天记录** — 对话和消息保存在你的设备上
- **模型对比** — 同一个问题并排询问两个模型
- **系统提示词** — 保存带标题的可复用指令
- **上下文压缩** — 长对话不会被截断，较早的轮次会被总结
- **Token 统计** — 输入时显示上下文预算
- **文件和图片** — 所有模型支持文本文件；图片仅限支持的模型
- **网页搜索** — 可选的 Brave Search 结果并附来源链接
- **API 密钥保存在系统密钥库** — macOS Keychain、Windows Credential Manager 或 Linux Secret Service
- **无遥测** — 聊天内容不会上传；账户 API 只保存邮箱和测试/许可状态

## 支持的服务商

| 服务商 | 示例 | 说明 |
| --- | --- | --- |
| DeepSeek | `deepseek-chat`、`deepseek-reasoner` | 默认；仅文本 |
| OpenRouter | Claude、GPT、Gemini、Llama、Mistral、免费模型 | 一个密钥，数百个模型 |
| OpenAI | GPT 模型 | 文本和图片 |
| Anthropic | Claude 模型 | 文本和图片 |
| Ollama | 本地模型 | 视觉模型支持文本和图片 |

## 安装

1. 打开[最新版本](https://github.com/xenxenom/dexenchat-releases/releases/latest)。
2. 下载适合你系统的安装包：
   - macOS：`.dmg`（通用版，支持 Intel 和 Apple Silicon）
   - Windows：`.msi` 或 `.exe`（x64）
   - Linux：`.AppImage` 或 `.deb`（x64）
3. 安装并打开。
   - macOS 未签名：首次打开时右键 → **打开**。
   - Windows SmartScreen 可能要求确认。
   - Linux AppImage：必要时先运行 `chmod +x DexenChat*.AppImage`。
4. 在应用内注册账户并验证邮箱验证码，即可开始。
5. 在**设置**中添加服务商密钥。DeepSeek 密钥来自
   [platform.deepseek.com](https://platform.deepseek.com)，OpenRouter 密钥来自
   [openrouter.ai](https://openrouter.ai)。

## 隐私

对话、设置和文件保存在本地。API 密钥保存在操作系统的安全密钥库中。账户 API
只保存邮箱、密码哈希和测试/许可状态；聊天内容不会上传。请求只会发送到你选择
的服务商（开启网页搜索时还会发送到 Brave Search）。没有分析或遥测。

## 许可

免费使用，源代码不公开。详见 [LICENSE](LICENSE) 和
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。源代码不对外发布。

## 语言

- [English](README.md)
- [Türkçe](README.tr.md)
- [中文](README.zh.md)
- 网站上的更多语言：[हिन्दी](https://xenxenom.github.io/dexenchat-releases/hi.html) ·
  [Español](https://xenxenom.github.io/dexenchat-releases/es.html) ·
  [Français](https://xenxenom.github.io/dexenchat-releases/fr.html) ·
  [العربية](https://xenxenom.github.io/dexenchat-releases/ar.html) ·
  [বাংলা](https://xenxenom.github.io/dexenchat-releases/bn.html) ·
  [Português](https://xenxenom.github.io/dexenchat-releases/pt.html) ·
  [Русский](https://xenxenom.github.io/dexenchat-releases/ru.html) ·
  [اردو](https://xenxenom.github.io/dexenchat-releases/ur.html)
