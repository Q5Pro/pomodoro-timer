# 🍅 Pomodoro Zamanlayıcı

Tek dosyalık, tarayıcı tabanlı Pomodoro odaklanma zamanlayıcısı.
Odaklanma/kısa mola/uzun mola döngüsünü otomatik yönetir, oturum
istatistiklerini tutar, görsel bir ilerleme halkası gösterir.

## Özellikler

- ⭕ Animasyonlu dairesel ilerleme göstergesi
- 🔄 Odaklanma → Kısa Mola → Odaklanma → ... → (4. oturumdan sonra) Uzun
  Mola döngüsünü otomatik yönetme
- 🔔 Oturum bitince ses bildirimi
- 📊 Tamamlanan oturum sayısı ve toplam odaklanma dakikası takibi
- ⚙️ Özelleştirilebilir süre ayarları (odaklanma/kısa mola/uzun mola)
- 🏷️ Sekme başlığında geri sayım gösterimi (başka sekmede çalışırken de görünür)
- 🎨 Her moda özel renk teması (kırmızı/yeşil/mavi)

## Kullanım

Kurulum gerekmez:

```bash
open index.html        # macOS
xdg-open index.html     # Linux
```

1. "Başlat" ile odaklanma süresini başlatın
2. Süre bitince otomatik olarak mola moduna geçer (sesli bildirim ile)
3. 4 odaklanma oturumu tamamlandığında otomatik olarak "uzun mola"ya geçer
4. Alt kısımdaki ayarlardan süreleri kendi tercihinize göre değiştirebilirsiniz

## Pomodoro tekniği nedir?

Pomodoro tekniği, 25 dakikalık odaklanma blokları ile kısa molaları
birleştiren bir zaman yönetimi yöntemidir:

1. 25 dakika kesintisiz odaklan
2. 5 dakika kısa mola ver
3. Bu döngüyü 4 kez tekrarla
4. 4. döngüden sonra 15-20 dakikalık uzun bir mola ver

Bu döngü, zihinsel yorgunluğu azaltırken üretkenliği korumaya yardımcı
olur.

## Teknik notlar

- Saf JavaScript, framework veya harici kütüphane yok
- İlerleme halkası SVG `stroke-dasharray`/`stroke-dashoffset` ile çizilir
- Zamanlayıcı `setInterval` ile çalışır; sekme arka plandayken
  tarayıcının throttling davranışı nedeniyle saniye hassasiyeti hafifçe
  kayabilir (bu, tüm tarayıcı tabanlı zamanlayıcılar için geçerli bir
  sınırlamadır)

## Lisans

MIT


---

> Made in [discord.gg/codeshare](https://discord.gg/codeshare) · [astra-dev.com.tr](https://astra-dev.com.tr)
