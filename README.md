# Altın Portföyüm (v9 — APK & PWA Dağıtım Paketi)

Bu klasör, **GitHub Pages + PWABuilder** ile başkalarının kurabileceği Android APK oluşturmak için eksiksiz hazırlanmıştır.

## Kurulum Adımları

1. GitHub'da herkese açık (`Public`) yeni bir depo oluşturun (örnek: `altin-portfoyum`).
2. Bu paketteki **tüm dosya ve klasörleri** (`.nojekyll` ve `.well-known` dahil) deponun ana dizinine yükleyin.
   - macOS Finder kullanıyorsanız gizli dosyaları görmek için `Cmd + Shift + .` kısayoluna basın.
3. Depo ayarlarından **Settings > Pages > Build and deployment** bölümünde Branch olarak **`main`** ve **`/ (root)`** seçip **Save** deyin.
4. 1–2 dakika içinde oluşan `https://<kullanici-adin>.github.io/<depo-adin>/` adresini **https://www.pwabuilder.com/** adresine yapıştırıp **Package for stores > Android > Generate Package** ile ZIP paketini indirin.
5. PWABuilder paketinin içinden çıkan **`assetlinks.json`** dosyasını GitHub deponuzdaki `.well-known/assetlinks.json` dosyasının üzerine kaydedin (adres çubuğunu kaldırıp tam ekran APK çalışması için).
6. PWABuilder paketinin içindeki **`.apk`** dosyasını kullanıcılara paylaşın. (`.keystore` dosyasını ve şifresini güvenli bir yerde saklayın.)

## İleride Güncelleme Yapmak
Yeni bir sürüm (v10 vb.) çıkardığınızda sadece GitHub'daki `index.html` dosyasını güncellemeniz yeterlidir; mevcut APK yüklü herkes internet bağlantısıyla anında yeni sürümü alır.
