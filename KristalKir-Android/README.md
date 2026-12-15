# Kristal Kır – Android APK projesi

Bu klasör, oyunu (app/src/main/assets/index.html) bir Android uygulamasına saran hazır projedir.
APK'yı iki yoldan alabilirsin.

## Yol 1: Bilgisayara hiçbir şey kurmadan (GitHub, ücretsiz)
1. github.com'da hesap aç, **New repository** de (Private olabilir). Bir isim ver, oluştur.
2. Zip'i bilgisayarında bir klasöre aç. Repo sayfasında **uploading an existing file** bağlantısına tıkla ve açtığın klasörün **içindeki** dosyaları (settings.gradle, build.gradle, gradle.properties, gradle ve app klasörleri) sürükleyip bırak. Klasörün kendisini değil içindekileri yükle, böylece settings.gradle deponun kök dizininde olur. **Commit changes** de.
3. `.github` klasörü gizli olduğu için sürüklemede gelmeyebilir. Bu yüzden: **Add file → Create new file**,
   dosya adı kutusuna `.github/workflows/build-apk.yml` yaz ve bu klasördeki aynı adlı dosyanın içeriğini yapıştırıp Commit et.
4. Üstteki **Actions** sekmesine gir. "Build APK" çalışıyor olmalı (çalışmıyorsa Build APK → **Run workflow**).
   3-5 dakika sürer.
5. Çalışma bitince (yeşil tik) içine gir, sayfanın altındaki **Artifacts** bölümünden `kristal-kir-apk` dosyasını indir.
   İçinde iki dosya olabilir: **`app-release.apk`** (önerilen, imzalı sürüm) ve `app-debug.apk` (yedek). Önce release'i dene.
6. APK'yı telefona gönder (kablo, Drive, e-posta). Aç, "Bilinmeyen kaynaklardan yüklemeye izin ver" de, kur.

## Yol 2: Android Studio (bilgisayarda)
1. Android Studio'yu kur, **Open** ile bu klasörü aç, Gradle eşitlemesini bekle.
2. **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. APK: `app/build/outputs/apk/debug/app-debug.apk`

## Hata alırsan
GitHub'da Actions → çalışmayı seç. Sayfanın üstündeki özet bölümünde **"Derleme hatası özeti"** çıkar, onu kopyalayıp gönder. Ayrıca sayfanın altındaki Artifacts bölümünden `build-log` dosyasını (tüm kayıt) indirebilirsin.
Depoda `settings.gradle`, `build.gradle`, `app` ve `gradle` klasörleri kök dizinde olmalı (bir alt klasörün içinde olsa da yeni iş akışı bulur).

## Kurulum ipuçları
- Her derleme aynı imzayı kullanır, yeni sürümü eskisinin üstüne kurabilirsin. Daha önce (eski imzalı) bir sürüm kuruluysa önce onu kaldır.
- Kurulum hatası alırsan telefonun modelini, Android sürümünü ve ekrandaki **tam hata mesajını** not et.
- Samsung'ta: Ayarlar → Güvenlik → **Otomatik engelleyici** (Auto Blocker) kapalı olmalı. Play Protect uyarısında "Yine de yükle" seç.
- Android 8+: APK'yı hangi uygulamayla açıyorsan (Chrome, Dosyalarım) ona "Bu kaynaktan yüklemeye izin ver" ver.

## Notlar
- Bu APK "debug" imzalıdır, kendi telefonunda test için yeterlidir. Play Store için ayrıca "release" imzası gerekir.
- Oyun fontları (Fredoka, Lilita One) Google Fonts'tan yüklenir. Telefon çevrimdışıysa yedek fontlar kullanılır.
- Oyundaki "reklam izle" ekranı örnek (sahte) reklamdır. Gerçek reklam için AdMob gibi bir SDK eklemek gerekir.
- Oyunu güncellemek için `app/src/main/assets/index.html` dosyasını yenisiyle değiştirip tekrar derle.
- İlerleme (açılan seviyeler, yıldızlar) telefonda uygulamanın kendi alanında saklanır.
