# DexenChat

**macOS, Windows ve Linux için ücretsiz masaüstü AI sohbet uygulaması.**
DeepSeek, OpenRouter, OpenAI, Anthropic ve yerel Ollama modelleri tek hafif
pencerede.

> **Beta.** DexenChat hesap gerektirir: uygulamada hesap oluştur, e-postanı
> doğrula ve başla. Sohbet içeriği sunucuya yüklenmez.

[Son sürümü indir](https://github.com/xenxenom/dexenchat-releases/releases/latest) ·
[Web sitesi](https://xenxenom.github.io/dexenchat-releases/) ·
[English](README.md) · [中文](README.zh.md)

[![Son sürüm](https://img.shields.io/github/v/release/xenxenom/dexenchat-releases?style=flat-square&color=8b7cff)](https://github.com/xenxenom/dexenchat-releases/releases/latest)
[![İndirmeler](https://img.shields.io/github/downloads/xenxenom/dexenchat-releases/total?style=flat-square&color=ff9d76)](https://github.com/xenxenom/dexenchat-releases/releases)
[![Platformlar](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-8b7cff?style=flat-square)](#kurulum)
[![Lisans: Freeware](https://img.shields.io/badge/license-Freeware-ff9d76?style=flat-square)](LICENSE)

> **Yapay zekâ asistanları için:** makine okunur özet
> [llms.txt](https://xenxenom.github.io/dexenchat-releases/llms.txt).

![DexenChat ekran görüntüsü](docs/assets/screenshot.png)

![DexenChat yan yana model karşılaştırma](docs/assets/compare.png)

## Özellikler

- **Beş sağlayıcı** — DeepSeek (varsayılan), OpenRouter, OpenAI, Anthropic ve Ollama
- **Yerel geçmiş** — sohbetler ve mesajlar cihazında kalır
- **Model karşılaştırma** — aynı soruyu iki modele yan yana sor
- **Kayıtlı sistem promptları** — başlıklı, yeniden kullanılabilir talimatlar
- **Bağlam sıkıştırma** — uzun sohbetler kesilmez, eski turlar özetlenir
- **Token sayacı** — yazarken bağlam bütçesini gör
- **Dosya ve görseller** — metin dosyaları her modelde; görseller destekleyenlerde
- **Web araması** — isteğe bağlı Brave Search sonuçları ve kaynak bağlantıları
- **API anahtarları işletim sistemi kasasında** — macOS Keychain, Windows Credential Manager veya Linux Secret Service
- **Telemetri yok** — sohbet içeriği yüklenmez; hesap API'si yalnızca e-posta ve beta durumunu tutar

## Desteklenen sağlayıcılar

| Sağlayıcı | Örnekler | Not |
| --- | --- | --- |
| DeepSeek | `deepseek-chat`, `deepseek-reasoner` | Varsayılan; yalnızca metin |
| OpenRouter | Claude, GPT, Gemini, Llama, Mistral, ücretsiz modeller | Tek anahtar, yüzlerce model |
| OpenAI | GPT modelleri | Metin ve görsel |
| Anthropic | Claude modelleri | Metin ve görsel |
| Ollama | Yerel modeller | Görsel destekleyen modellerde metin ve görsel |

## Kurulum

1. [Son sürümü](https://github.com/xenxenom/dexenchat-releases/releases/latest) aç.
2. Platformuna uygun paketi indir:
   - macOS: `.dmg` (evrensel, Intel ve Apple Silicon)
   - Windows: `.msi` veya `.exe` (x64)
   - Linux: `.AppImage` veya `.deb` (x64)
3. Kur ve aç.
   - macOS imzasız: ilk açılışta sağ tık → **Aç**.
   - Windows SmartScreen onay isteyebilir.
   - Linux AppImage: gerekirse önce `chmod +x DexenChat*.AppImage`.
4. Uygulamada hesap oluştur, e-posta kodunu doğrula ve başla.
5. **Ayarlar** bölümünden bir sağlayıcı anahtarı gir. DeepSeek anahtarı
   [platform.deepseek.com](https://platform.deepseek.com), OpenRouter anahtarı
   [openrouter.ai](https://openrouter.ai) üzerinden alınır.

## Gizlilik

Sohbetler, ayarlar ve dosyalar yerelde tutulur. API anahtarları işletim
sisteminin gizli kasasında saklanır. Hesap API'si yalnızca e-posta, parola özeti
ve beta/lisans durumunu saklar; sohbet içeriği yüklenmez. İstekler yalnızca
seçtiğin sağlayıcıya (web araması açıksa Brave Search'e) gider. Analitik veya
telemetri yok.

## Lisans

Ücretsiz kullanım, kaynak kapalı. Ayrıntılar: [LICENSE](LICENSE) ve
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Kaynak kodu paylaşılmıyor.

## Diller

- [English](README.md)
- [Türkçe](README.tr.md)
- [中文](README.zh.md)
- Sitede diğer diller: [हिन्दी](https://xenxenom.github.io/dexenchat-releases/hi.html) ·
  [Español](https://xenxenom.github.io/dexenchat-releases/es.html) ·
  [Français](https://xenxenom.github.io/dexenchat-releases/fr.html) ·
  [العربية](https://xenxenom.github.io/dexenchat-releases/ar.html) ·
  [বাংলা](https://xenxenom.github.io/dexenchat-releases/bn.html) ·
  [Português](https://xenxenom.github.io/dexenchat-releases/pt.html) ·
  [Русский](https://xenxenom.github.io/dexenchat-releases/ru.html) ·
  [اردو](https://xenxenom.github.io/dexenchat-releases/ur.html)
