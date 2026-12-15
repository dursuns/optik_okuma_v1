# Optik Okuma – Android uygulaması

Sınav optik formlarını elle veya telefon kamerasıyla okuyup cevap anahtarına göre puanlayan uygulama.
Tüm veriler telefonda kalır, internet gerekmez.

## APK nasıl oluşturulur?

### Yol 1: GitHub ile (bilgisayara bir şey kurmadan)
1. github.com'da yeni bir depo (repository) açın ve bu klasördeki tüm dosyaları yükleyin.
   `.github` klasörünün de yüklendiğinden emin olun.
2. Deponun **Actions** sekmesinde "APK oluştur" işi kendiliğinden başlar (yaklaşık 5 dakika).
3. İş bitince sayfanın altındaki **Artifacts** bölümünden `optik-okuma-apk` dosyasını indirin.
   İçindeki `app-debug.apk` uygulamadır.

### Yol 2: Android Studio ile
1. Android Studio'yu kurun, **Open** ile bu klasörü açın ve eşitlemenin (Gradle sync) bitmesini bekleyin.
2. **Build > Build App Bundle(s) / APK(s) > Build APK(s)** seçin.
3. APK şu klasörde oluşur: `app/build/outputs/apk/debug/app-debug.apk`

## Telefona kurulum
APK dosyasını telefona gönderip açın. Telefon "bilinmeyen kaynaklardan yükleme" izni isterse
o seferlik izin verin. Uygulama Android 8 ve üzeri sürümlerde çalışır.

## Notlar
- Kamera formunu uygulamadaki **Sınav ve anahtar** sekmesinden PDF olarak indirin. Dosya
  İndirilenler klasörüne kaydedilir ve PDF görüntüleyicide açılır; oradan yazdırabilirsiniz.
- Uygulama verileri telefonda saklanır. Uygulamayı silerseniz veriler de silinir. Önemli sınavlardan
  sonra **Sonuçlar > Yedeği kopyala** ile yedek alın.
- Google Play'de yayınlamak için imzalı bir sürüm (release) gerekir. Android Studio'da
  **Build > Generate Signed App Bundle** ile oluşturabilirsiniz.

## Uygulamayı güncellemek
Uygulamanın tamamı `app/src/main/assets/index.html` dosyasındadır. Bu dosyayı değiştirip APK'yı
yeniden oluşturmanız yeterli. Yeni sürümü kurarken `app/build.gradle.kts` içindeki `versionCode`
değerini bir artırın.
