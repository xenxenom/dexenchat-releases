# DexenChat

macOS için hafif, sade bir masaüstü LLM sohbet uygulaması. Anthropic, OpenAI,
DeepSeek ve Ollama tek pencerede.

**[Son sürümü indir](https://github.com/xenxenom/dexenchat-releases/releases/latest)**

## Özellikler

- Dört model sağlayıcısı: Anthropic, OpenAI, DeepSeek, Ollama
- Yerel sohbet geçmişi; uygulama kapanınca kaybolmaz
- Aynı soruyu iki modele yan yana sorma (karşılaştırma)
- Kayıtlı sistem promptları
- Uzun sohbetlerde otomatik bağlam özetleme ve token sayacı
- Dosya ve görsel ekleri (görseller destekleyen modellerde)
- Brave Search anahtarıyla web araması, kaynak bağlantılarıyla
- API anahtarları macOS Keychain'de; düz metin olarak diske yazılmaz
- Yanıtlar akış halinde gelir, ortada durdurulabilir

## Kurulum

1. `DexenChat_0.1.0_aarch64.dmg` dosyasını indir ve aç.
2. DexenChat'i Applications klasörüne sürükle.
3. Uygulama imzalı değil. macOS "geliştirici doğrulanamadı" derse Finder'da
   DexenChat'e sağ tık → **Aç** de; ya da Sistem Ayarları → Gizlilik ve Güvenlik
   → **Yine de Aç**.
4. Ayarlar'dan en az bir sağlayıcının API anahtarını gir. DeepSeek anahtarı
   platform.deepseek.com, Brave Search anahtarı brave.com/search/api adresinden
   alınır. Ollama için sunucu adresini gir.

## Gerekenler

- macOS 11 veya üzeri, Apple Silicon
- En az bir sağlayıcı anahtarı ya da yerel Ollama

## Gizlilik

Sohbetler ve ayarlar yalnızca bu cihazda tutulur. API anahtarları macOS
Keychain'de saklanır. Uygulama kendi sunucusuna veri göndermez; istekler yalnızca
seçtiğin sağlayıcıya ve web araması açıksa Brave Search'e gider. Telemetri yok.

## Lisans

Ücretsiz kullanım, kaynak kapalı. Ayrıntılar için [LICENSE](LICENSE). Üçüncü
taraf bileşenlerin lisansları [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
dosyasında. Kaynak kodu paylaşılmamaktadır.

## Sürüm

0.1.0 — ilk sürüm.
