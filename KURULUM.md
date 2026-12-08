# Asistanım: APK kurulum rehberi

Gerekenler: bilgisayarda Node.js ve Android Studio. Ayrıca Claude API anahtarı (console.anthropic.com, Claude aboneliğinden ayrı, kullandıkça ücretlenir) ve cihazlar için Home Assistant.

## 1. Proje
```
mkdir asistanim && cd asistanim
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android @capacitor-community/speech-recognition @capacitor-community/text-to-speech
```
Bu klasöre `www/index.html` ve `capacitor.config.json` dosyalarını koy (aynı adlarla).

## 2. Android projesi
```
npx cap add android
npx cap sync
npx cap open android
```

## 3. İzinler
`android/app/src/main/AndroidManifest.xml` içinde `<manifest>` altına ekle:
```
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS"/>
```
`<application ...>` etiketine şunu ekle (evdeki http adresine bağlanmak için): `android:usesCleartextTraffic="true"`

## 4. APK
Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s). Çıkan `app-debug.apk` dosyasını telefona atıp kur.

## 5. Home Assistant (cihazlar için)
1. Evdeki cihazları Home Assistant'a ekle (TV, robot süpürge, akıllı priz bağlı kahve makinesi, ışıklar).
2. Home Assistant'ta profilinden "Long-Lived Access Token" oluştur.
3. Uygulamada Cihazlar sekmesine API anahtarını, Home Assistant adresini ve bu token'ı yaz.
4. Evin dışında kullanacaksan Home Assistant'a güvenli uzaktan erişim (Nabu Casa ya da VPN) kur.

Not: Kilit ve alarm cihazları güvenlik için bilerek kontrol dışı bırakıldı.
