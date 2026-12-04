# Duvar Takvimi

Saatli Maarif usulü koparmalı Türk duvar takvimi — HTML/CSS/JS + Capacitor 7, Android ana ekran widget'ı ile.

## APK nasıl alınır?
1. ZIP'i bilgisayarda **açın** (ZIP dosyasının kendisini yüklemeyin).
2. GitHub'da **New repository** ile boş bir depo oluşturun.
3. **uploading an existing file** bağlantısına tıklayıp `duvar-takvimi` klasörünün **içindekileri** sürükleyin; **Commit changes**.
4. Depoda `.github/workflows/build-apk.yml` görünüyor mu bakın. Görünmüyorsa (gizli klasör atlanmıştır):
   **Add file → Create new file**, ad olarak `.github/workflows/build-apk.yml` yazın, içeriği yapıştırıp kaydedin.
5. **Actions** sekmesinde "APK Derle" işini bekleyin (genelde birkaç dakika). Çalışmadıysa **Run workflow**.
6. Yeşil tik olan çalıştırmayı açın → en altta **Artifacts → DuvarTakvimi-APK** indirin.
7. İnen ZIP'i telefonda açın, `DuvarTakvimi.apk` dosyasına dokunun, "bilinmeyen kaynaklardan yükleme" iznini verin.
8. Uygulamayı **bir kez açın**, sonra ana ekrana uzun basın → **Widget'lar → Duvar Takvimi**.

## Bilmeniz gerekenler
- APK, depodaki `android/app/takvim-debug.keystore` ile imzalanan bir **debug** sürümüdür. Anahtar herkese açık sayılmalıdır; Play Store için ayrı, gizli bir anahtar kullanın.
- Çevrimdışı namaz vakitleri Diyanet açıları ve temkin süreleriyle hesaplanır; il merkezi esas alınır. İbadette resmî takvimi esas alın.
- Dinî günler ve hicrî ay başları 2026-2027 için tablodan gelir; sonrası yaklaşık hesaptır (`www/js/icerik.js`, `www/js/takvim.js`).
- Ayet mealleri sadeleştirilmiştir; ayet, hadis ve tarih bilgilerini yayımlamadan önce kaynağından teyit edin.
- "Tarihte Bugün" aralık ve ocak aylarının tamamını, diğer aylarda önemli günleri kapsar.
- İçerik eklemek için `www/js/icerik.js` dosyasına satır eklemeniz yeterlidir.
- Widget yenilemesi yaklaşık alarmla yapılır; pil tasarrufunda birkaç dakika gecikebilir.

## Test
    node tests/test.js
