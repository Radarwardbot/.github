# Radarwardbot

[English](README.md) · **Türkçe**

**Web siteniz için 7/24 çalışan, yapay zekâ destekli izleme ve teknik denetim ajanı.**

Radarwardbot, [Radarward](https://radarward.com) platformunun otonom ajanıdır. Erişilebilirliği, güvenliği, hızı ve teknik SEO'yu birlikte izler; sorunu kanıtıyla bulur, önem sırasına koyar ve çözümünü yazar.

## Neleri izler?

| Alan | Kontroller |
| --- | --- |
| **Erişilebilirlik** | Kesintileri art arda kontrolle doğrular, SSL ve alan adı süresini takip eder |
| **Güvenlik** | HTTPS, HSTS ve CSP gibi güvenlik başlıkları, çerez ayarları (pasif denetim) |
| **Hız** | Google PageSpeed ile ana sayfanın mobil hız puanı |
| **Teknik SEO** | Dizine eklenme engelleri, eksik başlık ve açıklamalar, kırık bağlantılar, yönlendirme hataları |
| **Yapay zekâ görünürlüğü** | Yapay zekâ botlarının erişimi, llms.txt, yapısal veri |

Radarwardbot yalnızca sahipliği doğrulanmış siteleri izler ve robots.txt kurallarına uyar. Site sahibinin onayı olmadan hiçbir şeyi değiştirmez. Anahtar kelime veya backlink aracı değildir. Ürün kendi kendine çalışan bir yazılımdır; isteyenler için ekibin yürüttüğü, isteğe bağlı “Bizim için düzelt” eklentisi vardır.

Yeni hesap Temel paketin limitleriyle açılır ve 7 gün ücretsiz denenir; kart bilgisi istenmez.

## Geliştiriciler ve yapay zekâ ajanları için

| Repo | İçerik |
| --- | --- |
| [radarward-skills](https://github.com/Radarwardbot/radarward-skills) | Claude Code, Cursor ve Codex için ücretsiz site kontrolü skill'i. Anahtar gerekmez. |
| [radarward-mcp](https://github.com/Radarwardbot/radarward-mcp) | Barındırılan MCP sunucusunun rehberi ve istemci şablonları. Okuma ve yazma araçları, Pro ve üzeri paketlerde. |
| [radarward-examples](https://github.com/Radarwardbot/radarward-examples) | Ücretsiz kontrol API'si için curl, Node.js, Python ve GitHub Actions örnekleri. |
| [radarward-check](https://github.com/Radarwardbot/radarward-check) | Tek seferlik site kontrolü için ücretsiz, açık kaynaklı komut satırı aracı ve GitHub Action. Anahtar gerekmez. |
| [awesome-website-monitoring](https://github.com/Radarwardbot/awesome-website-monitoring) | Teknik SEO ve web sitesi izleme araçları ile kaynaklarının seçilmiş listesi. |

Hemen deneyin:

```bash
npx skills add Radarwardbot/radarward-skills --skill radarward-site-check
```

## Bağlantılar

[Web sitesi](https://radarward.com) · [Ücretsiz araçlar](https://radarward.com/araclar) · [Fiyatlandırma](https://radarward.com/fiyatlandirma) · [API belgesi](https://radarward.com/api-belgesi) · [X: @radarwardbot](https://x.com/radarwardbot) · [Instagram: @radarward](https://www.instagram.com/radarward) · [info@radarward.com](mailto:info@radarward.com)

Web sitesi, panel ve API mesajları şu anda Türkçedir.
