# Sönüm Timer

Çalışırken zamanı bilinçli kullanmak isteyenler için sayaç uygulaması

**Canlı kullan:** https://electrician-faceit9.github.io/sonum-timer/

![Beş saat modeli: çentikli, çember, tek ibre, kum saati ve dijital](docs/saat-modelleri.png)

Tek bir HTML dosyası. Kurulum, hesap ya da sunucu gerektirmez.

## Çalıştırma

Yukarıdaki bağlantıyı aç ya da `index.html` dosyasını indirip tarayıcıda çalıştır. Outfit yazı tipi Google Fonts'tan gelir; internet yoksa sistem yazı tipi kullanılır, uygulama yine çalışır.

## Özellikler

- **Ritimler:** 25/5, 50/10, 90/20 ve kendi sürelerini girebildiğin Özel ritim
- **Odak niyeti:** seansa tek satırlık bir hedef yaz; sayaç çalışırken silik bir başlık olarak kalır
- **+5 dk ve Atla:** seansı uzat ya da sıradakine geç (Atla önce onay sorar). Duraklatınca veya çalışırken fareyle kadrana yaklaşınca belirir
- **Beş saat modeli:** her dakikası sönen çubuklar, kısalan çember, tek ibre, kum saati ve içi yukarıdan aşağı sönerek boşalan dijital rakamlar
- **Kum saati:** 12.096 tanelik hücresel otomata; taneler düşer, yuvarlanır, arada kalan boşluklar zamanla sıkışır
- **Üç renk paleti:** arduvaz mavisi, mat kiremit, pastel sarı. Mola renkleri seçilen palete uyar
- **Koyu ve açık tema**
- **Kediler teması:** palet menüsündeki üç renkli daire. Pastel pembe, yeşil ve mavi zeminde altı cins kedi gezer, uyur, zıplar ve yün yumağıyla oynar
- **Büyücü:** pastel sarı paletin açık temasında ekranın altında dolaşır, asasından büyü gönderir
- **Sesler:** çalışma, kısa mola ve uzun mola için ayrı başlangıç, bitiş ve duraklatma sesleri. Tek tuşla kapanır. Ses dosyası yok, Web Audio API ile üretilir
- **20-20-20:** isteğe bağlı, 20 dakikada bir 20 saniye uzağa bakma hatırlatıcısı
- **7 günlük özet:** sol alttaki tik ikonu paneli açar; çubukların boyu o gün çalışılan süreye göre uzar. Bir güne basınca o günün odakları listelenir: yapılanlar yeşil, yapılmayanlar kırmızı. Maddeye basarak işareti değiştirebilirsin
- **Günlük sayaç:** tamamlanan seansları sayar, yerel saatle gece yarısı sıfırlanır
- **Sekme ikonu:** kalan süreyi geçerli modun renginde halka olarak gösterir
- **Masaüstü bildirimi:** sayfaya bakmıyorken süre biterse haber verir. İzin ilk Başlat'ta istenir
- **Ekran açık kalır:** sayaç çalışırken ekranın uykuya geçmesini önler (tarayıcı destekliyorsa)
- Sistemdeki hareket azaltma tercihine uyar

## Kısayollar

| Tuş | İşlev |
|---|---|
| `Space` | Başlat / duraklat |
| `R` | Geçerli modu sıfırla |
| `M` | Sesi kapat / aç |
| `Esc` | Bir adım geri dön, açık menüyü ya da paneli kapat |

## Kayıtlar

Tercihler, günlük sayı, odak geçmişi ve odak niyeti yalnızca tarayıcının `localStorage` alanında tutulur, hiçbir yere gönderilmez.

## Bilinen eksikler

- Sayfa yenilenir ya da kapanırsa çalışan sayacın kalan süresi kaybolur
