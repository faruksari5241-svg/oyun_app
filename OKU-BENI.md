# TALAŞ: CNC Atölyesi - APK yapma

Bu klasör bir Capacitor projesidir. APK'yı bulutta GitHub Actions ile üretirsin; bilgisayara Android Studio kurman gerekmez.

1. github.com'da hesap aç, yeni ve boş bir depo (repository) oluştur.
2. Bu klasörün İÇİNDEKİLERİ (www klasörü, package.json, capacitor.config.json, .github klasörü, .gitignore) depoya yükle. Klasörün kendisini değil içindekileri yükle.
3. Depoda Actions sekmesine gir. "APK derle" iş akışı yükleme sonrası kendiliğinden başlar. Başlamazsa: Actions > APK derle > Run workflow.
4. 5-10 dakika sonra çalışma yeşil olunca içine gir, en altta Artifacts bölümündeki "talas-apk" dosyasını indir. İçinden app-debug.apk çıkar (zip açman gerekebilir).
5. APK'yı telefona gönder, aç. "Bilinmeyen kaynaklardan yükleme" iznini istenirse ver.

Güncelleme: www/index.html dosyasını yenisiyle değiştirip depoya yüklersen APK otomatik yeniden derlenir.
Test: www/index.html dosyasını telefonun veya bilgisayarın tarayıcısında doğrudan açabilirsin.
