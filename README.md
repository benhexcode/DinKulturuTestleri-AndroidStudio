# Din Kültürü Testleri – Android Studio Projesi

9, 10 ve 11. sınıf din kültürü ve ahlak bilgisi test oyunlarını tek uygulamada toplayan WebView tabanlı projedir (çevrimdışı, açık tema).

## Android Studio'da açma
File > Open > `DinKulturuTestleri` klasörü > Sync. `local.properties` yoksa Android SDK yolunu `sdk.dir=...` ile tanımlayın.

## .aab oluşturma
Build > Generate Signed App Bundle / APK > Android App Bundle > release.

## Play Store için
- `applicationId "com.dinkulturu.testoyunu"` değerini kendi benzersiz paket adınızla değiştirin.
- Her yeni yüklemede `versionCode` değerini artırın.

## İçerik
`app/src/main/assets/`: `index.html` (ana menü) ve tema test sayfaları (`dkab9_unite1.html` ...).
