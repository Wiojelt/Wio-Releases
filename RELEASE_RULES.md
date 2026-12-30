# Wio Kalıcı Sürüm ve Downloader Kuralı

`Wiojelt/Wio-Releases` deposunda yapılan her güncellemede Downloader kısa kodlarının asla bozulmaması için:

1. **Sabit APK Adları (Sürüm numarası olmadan):**
   - `Wio-TV-arm64-v8a.apk` → `https://github.com/Wiojelt/Wio-Releases/releases/latest/download/Wio-TV-arm64-v8a.apk`
   - `Wio-TV-armeabi-v7a.apk` → `https://github.com/Wiojelt/Wio-Releases/releases/latest/download/Wio-TV-armeabi-v7a.apk`
   - `Wio-Android-arm64-v8a.apk` → `https://github.com/Wiojelt/Wio-Releases/releases/latest/download/Wio-Android-arm64-v8a.apk`
   - `Wio-Android-armeabi-v7a.apk` → `https://github.com/Wiojelt/Wio-Releases/releases/latest/download/Wio-Android-armeabi-v7a.apk`

2. **Tek Aktif Sürüm (`--latest`):**
   Yeni sürüm `--latest` olarak yüklendikten sonra eski release'ler `gh release delete <tag> --yes --cleanup-tag` ile silinir. Böylece `/releases/latest/download/<DOSYA_ADI>` bağlantıları her zaman son sürümü verir ve eski dosyalar karışıklık yaratmaz.

3. **Zorunlu Senkron:**
   `README.md`, `wiojelt.github.io` ve Cloudflare D1 `app_settings` yalnızca bu kalıcı bağlantıları ve güncel SHA-256 değerlerini kullanır.
