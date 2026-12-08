ASİSTANIM - ANDROID APK OLUŞTURMA

Bu paket, Android Studio kurmadan GitHub Actions ile APK derlemek için hazırlandı.

1) https://github.com adresinde ücretsiz hesap açın veya giriş yapın.
2) Sağ üstte + > New repository seçin.
3) Repository name alanına asistanim-android yazın. Public veya Private seçip Create repository deyin.
4) Add file > Upload files seçin.
5) Bu ZIP'i bilgisayarda açın. İçindeki tüm dosya ve klasörleri ( .github klasörü dahil ) GitHub yükleme alanına sürükleyin.
6) Commit changes düğmesine basın.
7) Repository içindeki Actions sekmesine girin. "Asistanım APK oluştur" iş akışını açın.
8) Çalışma tamamlanınca sayfanın altındaki Artifacts bölümünden Asistanim-APK dosyasını indirin.
9) İnen ZIP'i açın. app-debug.apk dosyasını Android telefona gönderip kurun.

NOTLAR:
- İlk derleme birkaç dakika sürebilir.
- GitHub Actions herkese açık depolarda ücretsizdir; özel depolarda ücretsiz dakika sınırları uygulanabilir.
- APK debug imzalıdır. Kendi telefonunuza test kurulumu içindir; Play Store yayını için ayrıca release imzası gerekir.
- Uygulamadaki yapay zekâ ve Home Assistant özellikleri için ilgili API anahtarı/erişim ayarları uygulama içinden ayrıca yapılmalıdır. API anahtarınızı GitHub'a veya herkese açık depoya koymayın.
