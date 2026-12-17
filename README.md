# Diyabet Yönetim Sistemi – Mobil Uygulama

SOA tabanlı, modüler diyabet yönetim sisteminin **React Native (Expo)** ile geliştirilmiş Android istemcisidir.
Kullanıcı öğün fotoğrafını çeker veya sesli olarak söyler; uygulama besini tanır, karbonhidrat miktarını hesaplar ve LSTM tabanlı kan şekeri tahminiyle kişiye özel insülin dozu önerir.

> Bu proje, Manisa Celal Bayar Üniversitesi Yazılım Mühendisliği bölümü bitirme tezi kapsamında geliştirilmiştir.
> Arka plan servisleri: [diyabet-backend](https://github.com/buse213/diyabet-backend)

## Özellikler

- **Fotoğraftan yemek analizi:** Kamera veya galeriden seçilen fotoğraf ResNet18 (ONNX) ile sınıflandırılır; model emin değilse (güven < 0,85) Google Gemini Vision devreye girer.
- **Sesli öğün girişi:** "1 tabak pilav yedim" gibi Türkçe ifadeler Gemini ile besin, gram ve karbonhidrat bilgisine dönüştürülür.
- **Kişisel insülin dozu önerisi:** LSTM kan şekeri tahmini ve kullanıcının ICR / ISF değerleriyle hesaplanır, kısa gerekçesiyle birlikte gösterilir.
- **Hipoglisemi koruması:** Kan şekeri 70 mg/dL altındaysa insülin önerilmez, hızlı karbonhidrat önerilir.
- **Tokluk ölçümü bildirimi:** Öğünden 2 saat sonra kan şekeri ölçümü hatırlatılır.
- **Geçmiş ve trend:** Öğün / doz geçmişi ve kan şekeri trend grafiği.
- **Sık tüketilenler:** En sık tüketilen 5 besin hızlıca seçilebilir.
- **PDF hasta raporu:** Kayıtlar doktorla paylaşılabilecek PDF rapora dönüştürülür.
- **Hesap işlemleri:** Kayıt, giriş, profil (yaş, kilo, ICR, ISF, maksimum doz) ve e-posta ile şifre sıfırlama.

## Ekran Görüntüleri

### Giriş, ana sayfa ve profil
![Giriş, ana sayfa ve profil ekranları](docs/giris-ana-profil.png)

### Yemek analizi (yerel model ve Gemini)
![Yemek analizi ekranları](docs/yemek-analizi.png)

### Hipoglisemi uyarısı, geçmiş ve trend
![Hızlı doz, geçmiş ve trend ekranları](docs/hizli-doz-gecmis.png)

### PDF hasta raporu ve tokluk bildirimi
<p>
  <img src="docs/pdf-rapor.png" alt="PDF hasta raporu" width="320"/>
  <img src="docs/bildirim.png" alt="Tokluk ölçümü bildirimi" width="420"/>
</p>

## Kullanılan Teknolojiler

| Alan | Teknoloji |
|---|---|
| Çatı | React Native 0.86, Expo SDK 57 |
| Gezinme | React Navigation (stack, bottom tabs) |
| Sunucu iletişimi | Axios / Fetch (REST, JSON, multipart/form-data) |
| Kamera ve galeri | expo-camera, expo-image-picker, expo-image-manipulator |
| Sesli komut | expo-speech-recognition |
| Bildirim | expo-notifications |
| PDF rapor | expo-print, expo-sharing |
| Grafik | react-native-chart-kit, react-native-svg |
| Yerel depolama | AsyncStorage |

## Klasör Yapısı

```
diyabet-mobil/
├── App.js                  # Gezinme yapısı ve ekranların tanımı
├── app.json                # Expo yapılandırması (uygulama adı, ikon, izinler)
├── assets/                 # Uygulama ikonu ve model dosyası
├── patches/                # patch-package yamaları
└── screens/
    ├── GirisEkrani.js       # Giriş
    ├── KayitEkrani.js       # Kayıt
    ├── SifremiUnuttum.js    # Şifre sıfırlama isteği
    ├── AnaSayfaEkrani.js    # Ana sayfa / özet
    ├── AnaEkran.js          # Yemek analizi (fotoğraf + sesli giriş)
    ├── InsulinTahmin.js     # LSTM tahmini ve doz önerisi
    ├── HizliDozEkran.js     # Hızlı doz ve hipoglisemi uyarısı
    ├── GecmisEkran.js       # Geçmiş kayıtlar ve trend grafiği
    ├── SikTuketilenler.js   # Sık tüketilen besinler
    └── ProfilEkran.js       # Profil ve kişisel katsayılar
```

## Kurulum ve Çalıştırma

Gereksinimler: Node.js 18+, Android Studio (Android SDK) ve bir Android cihaz veya emülatör.

```bash
git clone https://github.com/buse213/diyabet-mobil.git
cd diyabet-mobil
npm install
npx expo prebuild --platform android
npx expo run:android
```

### İmzalı APK oluşturma

```bash
cd android
./gradlew assembleRelease
```

APK dosyası `android/app/build/outputs/apk/release/` klasöründe oluşur.

> `android/` klasörü `npx expo prebuild` ile üretildiği için depoya eklenmemiştir.
> `android/local.properties` dosyasında Android SDK yolu (`sdk.dir`) tanımlı olmalıdır.

## Sunucu Bağlantısı

Uygulama tüm isteklerini tek bir noktaya, **API Gateway**'e gönderir:

```
https://api-gateway-gq75.onrender.com
```

Servisler Render'ın ücretsiz planında çalıştığı için, uzun süre istek gelmediğinde ilk istek 30–60 saniye gecikebilir.

## Geliştirici

**Busenur Çam** – [github.com/buse213](https://github.com/buse213)
Danışman: Doç. Dr. Yusuf Özçevik
