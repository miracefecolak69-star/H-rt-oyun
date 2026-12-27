# Hırt · Android uygulaması (Google Play) paketi

Bu klasör oyunun son halidir. Üç yoldan biriyle birine gönderebilirsin.

## 1) En hızlısı: link ile oyna ve ana ekrana ekle (5 dakika, ücretsiz)
1. https://app.netlify.com/drop adresine git, bu klasörü (hirt-play) sürükle bırak. Sana `https://...netlify.app` linki verir.
2. Linki arkadaşına at. Telefonda Chrome'da açınca menü > "Ana ekrana ekle" ile uygulama gibi yüklenir, tam ekran ve yatay açılır.
3. Güncelleme için: Netlify'da projenin sayfasında "Drop files to deploy" kutusuna yeni zip'i bırak, aynı link yenilenir. three.min.js pakete dahildir, oyun internetsiz de açılır.

## 2) Google Play (AAB)
1. Yukarıdaki gibi siteyi yayına al (HTTPS şart).
2. https://www.pwabuilder.com adresine URL'yi gir, "Package for stores > Android" seç, AAB'yi indir.
3. Play Console'da (25 $ tek seferlik hesap ücreti) yeni uygulama aç, AAB'yi yükle. Gizlilik politikası olarak `privacy.html` adresini ver. `privacy.html` içindeki e-posta adresini kendi adresinle değiştir.
4. PWABuilder'ın verdiği `assetlinks.json` dosyasını sitende `/.well-known/` klasörüne koy.

## 3) APK'yı doğrudan arkadaşa gönderme
PWABuilder aynı sayfadan "Android > APK (test)" da verir. Bu dosyayı WhatsApp/Drive ile gönderebilirsin, alan kişi "bilinmeyen kaynaklardan yükle" izni verip kurar.

## Notlar
- Oyundaki yapay zekâ sohbeti sadece Claude artifact içinde çalışır, bu pakette "bağlantı yok" der.
- İçerik derecelendirmede şiddet, polis, hapis ve oyun içi bahis temalarını işaretle. Muhtemel derece 12+ / 16+. Gerçek para yok.
- Veri güvenliği formunda "veri toplanmıyor" seçilebilir (oyun sadece telefonda kayıt tutar).
