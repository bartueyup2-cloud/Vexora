# VEXORA Android

Ücretsiz Android WebView uygulama projesi. Uygulama `https://vexora.tr.ht/` adresini açar; VEXORA alan adı içindeki gezinme uygulama içinde kalır.

## APK üretme (ücretsiz)

1. Bu klasörü bir GitHub deposuna yükleyin.
2. GitHub deposunda **Actions** sekmesini açın.
3. **Build VEXORA APK** iş akışını seçip **Run workflow** düğmesine basın.
4. İşlem tamamlanınca çalıştırmanın altındaki **Artifacts** bölümünden `VEXORA-Android-APK` dosyasını indirin.
5. ZIP içindeki `app-debug.apk` dosyasını Android telefona aktarın ve kurun. Android, bilinmeyen uygulama yükleme izni isteyebilir.

## Yerel derleme

Android Studio ile projeyi açıp Gradle senkronizasyonunu tamamlayın ve `app` > `Tasks` > `build` > `assembleDebug` görevini çalıştırın.

Not: Bu proje debug imzalı APK üretir; kişisel test ve doğrudan kurulum içindir. Google Play yayını için ayrıca release imzalama ve mağaza hazırlığı gerekir.
