<div align="center">

# Wio

Telefon, tablet, Android TV ve LG webOS televizyonlar için reklamsız, sade bir medya oynatıcı.

[![Android](https://img.shields.io/badge/Android%20%26%20Android%20TV-v1.0.0-22c55e?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Wiojelt/Wio-Releases/releases/tag/android-v1.0.0)
[![LG webOS](https://img.shields.io/badge/LG%20webOS-v1.24.1-6366f1?style=for-the-badge)](https://github.com/Wiojelt/Wio-Releases/releases/tag/v1.24.1)
[![Telegram](https://img.shields.io/badge/Telegram-%40wiolandcs3-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/wiolandcs3)

[Android ve Android TV](#android-ve-android-tv) · [LG webOS](#lg-webos) · [Kurulum](#kurulum) · [Destek](#destek)

</div>

---

## Android ve Android TV

<div align="center">
<img src="./assets/wio-android-preview.gif" alt="Wio Android TV ekran önizlemesi" width="900" />
</div>

Tek uygulama, her ekran: telefonda dokunarak, televizyonda kumandayla kullanılır.

### İndir · v1.0.0

| Dosya | Hangi cihaz için | Boyut |
| :--- | :--- | :--- |
| [**Wio-Android-arm64-v8a.apk**](https://github.com/Wiojelt/Wio-Releases/releases/download/android-v1.0.0/Wio-Android-arm64-v8a.apk) | Güncel telefon, tablet ve Android TV cihazları **(önerilen)** | 50.3 MB |
| [**Wio-Android-armeabi-v7a.apk**](https://github.com/Wiojelt/Wio-Releases/releases/download/android-v1.0.0/Wio-Android-armeabi-v7a.apk) | Eski telefonlar ve uygun fiyatlı TV kutuları | 49.0 MB |

Hangisini seçeceğinizden emin değilseniz önce **arm64-v8a** sürümünü deneyin. "Uygulama yüklenmedi" uyarısı alırsanız **armeabi-v7a** sürümünü kurun.

### Neler var

- **Profiller:** Açılışta profil seçimi; her profilin kendi favorileri ve izleme geçmişi.
- **Canlı TV:** Kategorilere ayrılmış kanallar, kanal logoları ve yayın akışı.
- **Film ve diziler:** Kategori rafları, sıralama, yıla göre filtreleme ve yeni bölümler için takvim.
- **Platformlar:** YouTube, Twitch ve Kick canlı yayınları uygulamanın içinden.
- **Müzik:** Eşzamanlı şarkı sözleri ve ekranı dolduran Ambiyans görünümü.
- **Oynatıcı:** Altyazı, ses dili ve kalite seçimi; alt çubuktaki düğmeleri isteğinize göre düzenleyebilirsiniz.
- **Android TV:** Tüm ekranlar kumandanın yön tuşlarıyla gezilebilir, seçili öğe her zaman belirgindir.

---

## LG webOS

<div align="center">
<img src="./assets/wiotv-preview.gif" alt="Wio TV LG webOS ekran önizlemesi" width="900" />
</div>

LG akıllı televizyonlar için ayrı olarak hazırlanan **Wio TV**, standart kumanda ve Magic Remote ile tam uyumludur.

### İndir · v1.24.1

| Dosya | Hangi televizyon için |
| :--- | :--- |
| [**WioTV-webOS-1.24.1.ipk**](https://github.com/Wiojelt/Wio-Releases/releases/download/v1.24.1/WioTV-webOS-1.24.1.ipk) | 4K / UHD LG televizyonlar **(önerilen)** · arayüz `1920×1080` |
| [**WioTV-webOS-1.24.1-fhd720.ipk**](https://github.com/Wiojelt/Wio-Releases/releases/download/v1.24.1/WioTV-webOS-1.24.1-fhd720.ipk) | Full HD LG televizyonlar · arayüz `1280×720` |

### Neler var

- **Kumandaya göre tasarlandı:** Yön tuşları ve Magic Remote işaretçisiyle rahat kullanım.
- **Kesintisiz oynatma:** Canlı önizlemeden tam ekrana geçiş, görüntü oranı, ses dili ve altyazı seçimi.
- **Profiller ve aile kontrolü:** Profile özel favoriler ve geçmiş, açılışta profil seçimi, PIN kilidi.
- **Hafif:** Eski ve yeni webOS modellerinde düşük bellekle kararlı çalışır.

---

## Kurulum

**Android telefon ve tablet**
1. Yukarıdaki tablodan cihazınıza uygun APK dosyasını indirin.
2. Dosyayı açın; istenirse tarayıcınıza "bilinmeyen uygulamaları yükleme" izni verin.
3. **Yükle**'ye dokunun.

**Android TV ve TV kutuları**
1. Televizyona Play Store'dan **Downloader** uygulamasını kurun.
2. Downloader'a APK indirme bağlantısını yazın, dosya inince **Yükle**'yi seçin.

**LG webOS**

`.ipk` dosyası televizyona Geliştirici Modu ile yüklenir. Adım adım anlatım Telegram kanalımızda: [@wiolandcs3](https://t.me/wiolandcs3)

<details>
<summary><b>Dosya doğrulama (SHA-256)</b></summary>

<br/>

İndirdiğiniz dosyanın değiştirilmediğini kontrol etmek isterseniz, aşağıdaki değerlerle karşılaştırabilirsiniz.

| Dosya | SHA-256 |
| :--- | :--- |
| `Wio-Android-arm64-v8a.apk` | `6be80aa433194ec54e7a661ee8881a3b19810ce56ae55d756b2046bd4c294a3a` |
| `Wio-Android-armeabi-v7a.apk` | `4fd30ca2dc5b030ad958aeeddb37bd6ce1ee1b2c769a4ae9d0439c62e74ce9b9` |
| `WioTV-webOS-1.24.1.ipk` | `6d0c1d65b9d5ac80305578dbbf01b749c58c565023d219119a5b232736f5d053` |
| `WioTV-webOS-1.24.1-fhd720.ipk` | `b7dec773df4c9c6048b9e17c9a12cace2f370ebadd247afe8581104b3bc4fc25` |

Windows: `certutil -hashfile DOSYA_ADI SHA256` · macOS / Linux: `shasum -a 256 DOSYA_ADI`

</details>

---

## Destek

Duyurular, kurulum yardımı ve geri bildirim için:

- **Telegram kanalı:** [@wiolandcs3](https://t.me/wiolandcs3)
- **Yönetici:** [@wioj3lt](https://t.me/wioj3lt)
- **webOS uygulama sayfası:** [wiojelt.art/wiotv](https://wiojelt.art/wiotv/)
- **Gizlilik politikası:** [wiojelt.art/wiotv/privacy.html](https://wiojelt.art/wiotv/privacy.html)
- **E-posta:** info@wiojelt.art

---

## Yasal bilgilendirme

Wio yalnızca kişisel bir medya oynatıcı yazılımıdır. Uygulamanın içinde önceden yüklenmiş kanal, film, dizi veya başka bir medya içeriği bulunmaz. Eklenen içeriklerin yasal olmasından kullanıcının kendisi sorumludur.

---

## Teşekkürler

Bu projeyi geliştirirken yararlandığımız açık kaynak kütüphaneler ve servisler:

- **Android:** [AndroidX Media3 / ExoPlayer](https://github.com/androidx/media) · [Jetpack Compose](https://developer.android.com/compose) · [Kotlin](https://github.com/JetBrains/kotlin)
- **webOS:** [hls.js](https://github.com/video-dev/hls.js) · [Babel](https://github.com/babel/babel) · [esbuild](https://github.com/evanw/esbuild) · [webOS Homebrew](https://github.com/webosbrew)
- **Ortak:** [SponsorBlock](https://github.com/ajayyy/SponsorBlock) · [NewPipe](https://github.com/TeamNewPipe/NewPipe) · [LRCLIB](https://github.com/tranxuanthang/lrclib) · [OpenSubtitles](https://www.opensubtitles.org/) · [TMDB](https://www.themoviedb.org/)

Hata bildirip öneri gönderen herkese ayrıca teşekkürler.
