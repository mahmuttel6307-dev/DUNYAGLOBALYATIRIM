# DÜNYA GLOBAL YATIRIM (DGY)

![Status](https://img.shields.io/badge/status-active-success)
![License](https://img.shields.io/badge/license-MIT-blue)
![Node](https://img.shields.io/badge/node-%3E%3D16.0.0-green)
![Python](https://img.shields.io/badge/python-%3E%3D3.8-blue)

**Sınır Tanımayan Finansal Özgürlük**

DÜNYAGLOBALYATIRIM - Kazanç Sağlayacağınız Tek Adres

---

## 📋 İçindekiler

1. [Marka Kimliği](#-marka-kimliği)
2. [Hızlı Başlangıç](#-hızlı-başlangıç)
3. [Web Sitesi Ana Sayfa Yapısı](#-web-sitesi-ana-sayfa-yapısı)
4. [Yatırım Paneli (Dashboard)](#-yatırım-paneli-dashboard)
5. [Teknik Gereksinimler](#-teknik-gereksinimler)
6. [Özellikler](#-özellikler)
7. [Kurulum](#-kurulum)
8. [Ortam Değişkenleri](#-ortam-değişkenleri)
9. [API Dokümantasyonu](#-api-dokümantasyonu)
10. [Sorun Giderme](#-sorun-giderme)
11. [Yol Haritası](#-yol-haritası)
12. [Katkıda Bulunma](#-katkıda-bulunma)
13. [İletişim ve Destek](#-iletişim-ve-destek)

---

## 🎨 Marka Kimliği

### Marka Adı
**DÜNYA GLOBAL YATIRIM (DGY)**

### Slogan
> "Sınır Tanımayan Finansal Özgürlük"

### Renk Paleti

| Renk | Kod | Anlam |
|------|-----|-------|
| **Gece Mavisi** | `#0B2D5C` | Güven ve Otorite |
| **Gümüş** | `#C0C0C0` | Profesyonellik ve Şeffaflık |
| **Zümrüt Yeşili (Vurgu)** | `#1ABC9C` | Kazanç ve Yükseliş |

### Logo Konsepti
- **Tasarım**: Dünya silüeti üzerine yerleştirilmiş, yukarı yönlü bir grafik oku
- **Alternatif**: Minimalist bir "D" harfi
- **Stil**: Modern, minimalist ve teknoloji odaklı

---

## ⚡ Hızlı Başlangıç

### Yeni Başlayanlar İçin

1. **Demo Sitesini Ziyaret Edin**: [www.dunyaglobalyatirim.com](https://www.dunyaglobalyatirim.com)
2. **Kayıt Olun**: Ücretsiz hesap oluşturun
3. **Ücretsiz Demo ile Test Edin**: Gerçek para risk etmeden deneme yapın
4. **Eğitim Materyallerini Okuyun**: [Eğitim Akademisi](./docs/academy.md)

### Geliştiriciler İçin

```bash
# 1. Depoyu klonlayın
git clone https://github.com/mahmuttel6307-dev/DUNYAGLOBALYATIRIM.git
cd DUNYAGLOBALYATIRIM

# 2. Bağımlılıkları yükleyin
npm install

# 3. Ortam dosyasını ayarlayın
cp .env.example .env

# 4. Veritabanını başlatın
npm run db:migrate
npm run db:seed

# 5. Geliştirme sunucusunu başlatın
npm run dev

# Uygulama şu adreste çalışacak: http://localhost:3000
```

---

## 🌐 Web Sitesi Ana Sayfa Yapısı

### 1. Hero Bölümü (Başlık Kısmı)

```
┌─────────────────────────────────────────────────────┐
│  Arka Plan: Dünya Borsalarının Canlı Video/Grafik  │
│                                                      │
│  "Tek Tıkla Dünya Borsalarına Bağlanın"            │
│  Hisse Senedi, Kripto ve Emtia Ticaretinde         │
│  Yeni Nesil Deneyim                                │
│                                                      │
│  [Hesap Aç]  [Ücretsiz Demo Dene]                  │
└─────────────────────────────────────────────────────┘
```

**Özellikler:**
- Dinamik arka plan animasyonu
- Çağrı-To-Action (CTA) butonları
- Responsive tasarım (mobil uyumlu)

### 2. Canlı Veri Bandı

Sayfanın üst veya alt bölümünde kaydırılan göstergeler:

```
BIST 100: ▲ 8,245.50 (+0.45%) | NASDAQ: ▲ 18,950.00 (+0.28%) 
| Altın: $2,050/oz | Petrol: $78.50/bbl | BTC/USDT: $65,800.00
```

**Güncelleme Hızı:** Her 5 saniyede bir

### 3. Neden Biz? (Avantajlar) Bölümü

#### 💰 Düşük Komisyon
- Başlangıç komisyon oranı: **%0.01'den başlayan** rekabetçi oranlar
- Hacim bazlı indirimler mevcuttur

#### ⚡ Hızlı Para Çekme
- **7/24 kesintisiz** finansal işlemler
- Ortalama işlem süresi: 1-2 saat

#### 📊 Analiz Desteği
- Uzman kadrodan **günlük piyasa yorumları**
- Teknik analiz raporları
- Yatırım önerileri

### 4. Yatırım Araçları Kartları

Kullanıcının seçebileceği ana kategoriler:

| Kategori | Sembol | Açıklama |
|----------|--------|----------|
| 📈 Hisse Senetleri | STOCKS | BIST, NYSE, NASDAQ, LSE |
| 💱 Forex | FX | EUR/USD, GBP/USD, vb. |
| 💎 Değerli Madenler | METALS | Altın, Gümüş, Bakır |
| 🏦 Fonlar | FUNDS | Yatırım fonları ve ETF'ler |
| ₿ Kripto | CRYPTO | Bitcoin, Ethereum, Altcoinler |
| 🛢️ Emtia | COMMODITIES | Petrol, Doğalgaz, Tarım ürünleri |

---

## 📊 Yatırım Paneli (Dashboard)

### Kullanıcı Giriş Sonrası Görünüm

```
┌────────────────────────────────────────────────────────────┐
│                    KULLANICI PANELİ                        │
├────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────┐  ┌─────────────────────┐          │
│  │ 💰 VARLIK ÖZETİ    │  │ 📈 İZLEME LİSTESİ │          │
│  ├─────────────────────┤  ├─────────────────────┤          │
│  │ Toplam Bakiye:      │  │ THYAO    ▲ 8.95    │          │
│  │ ₺ 50,000.00        │  │ AAPL     ▲ 245.30  │          │
│  │                     │  │ Gold     ▼ 2,048.50│          │
│  │ Kar/Zarar: +₺2,500 │  │ BTC/USD  ▲ 65,800  │          │
│  │ ▲ +5.3%            │  │                     │          │
│  │                     │  │ [➕ Ekle]           │          │
│  │ Marjin: %45        │  │                     │          │
│  └─────────────────────┘  └─────────────────────┘          │
│                                                             │
│  ┌─────────────────────────────────────────┐              │
│  │ 🛒 AL/SAT MODÜLÜ                       │              │
│  ├─────────────────────────────────────────┤              │
│  │ Varlık: [AAPL      ▼]  Miktar: [100  ] │              │
│  │ İşlem Tipi: ◉ Piyasa Emri ◯ Limit Emir│              │
│  │ Fiyat: [245.30]  Tutar: ₺24,530.00    │              │
│  │                                         │              │
│  │ [SAT - Kırmızı]  [AL - Yeşil]         │              │
│  └─────────────────────────────────────────┘              │
│                                                             │
│  ┌─────────────────────────────────────────┐              │
│  │ 📰 HABER AKIŞI                         │              │
│  ├─────────────────────────────────────────┤              │
│  │ 🔴 Reuters: Fed, Faiz Oranlarını Sabit│              │
│  │ 🔴 Bloomberg: Petrol Fiyatları Yükseldi│              │
│  │ 🟢 TradingView: Altın Trend Analizi    │              │
│  │ 🟡 Bloomberg: Kripto Pazarında Hareket│              │
│  └─────────────────────────────────────────┘              │
│                                                             │
└────────────────────────────────────────────────────────────┘
```

### Dashboard Özellikleri Detaylı

| Özellik | Açıklama | Güncelleme |
|---------|----------|-----------|
| **Varlık Özeti** | Toplam bakiye, anlık kar/zarar durumu ve marjin seviyesi | Gerçek zamanlı |
| **İzleme Listesi** | Favoriye alınan varlıkların canlı grafiği | 1 saniyede bir |
| **Al/Sat Modülü** | Piyasa emri veya Limit emir giriş alanı | Anlık |
| **Haber Akışı** | Reuters/Bloomberg tabanlı finansal haberler | Her 30 saniyede |
| **İşlem Geçmişi** | Tamamlanan ve beklemede olan işlemler | Gerçek zamanlı |
| **Portföy Analizi** | Varlık dağılımı ve risk analizi | Saatlik |

---

## 🔧 Teknik Gereksinimler

### Backend Altyapısı

```
┌──────────────────────────────────────────────────┐
│         TEKNIK MİMARİ YAPISI                    │
├──────────────────────────────────────────────────┤
│                                                  │
│  Bulut Sunucusu:                                │
│  ├─ AWS (Amazon Web Services)                   │
│  ├─ Google Cloud Platform                       │
│  └─ Düşük gecikme süresi için global sunucular  │
│                                                  │
│  Veri Tabanı:                                   │
│  ├─ PostgreSQL (işlem verileri)                 │
│  ├─ Redis (hızlı veri erişimi)                  │
│  └─ MongoDB (log ve analitik)                   │
│                                                  │
│  Güvenlik:                                      │
│  ├─ SSL/TLS Şifrelemesi                         │
│  ├─ Google Authenticator (2FA)                  │
│  ├─ Biyometrik doğrulama                        │
│  └─ DDoS Koruması                               │
│                                                  │
│  Veri Kaynakları:                               │
│  ├─ TradingView (Grafik kütüphanesi)           │
│  ├─ Alpha Vantage API                           │
│  ├─ Bloomberg Terminal API                      │
│  └─ Crypto Exchanges API                        │
│                                                  │
└──────────────────────────────────────────────────┘
```

### Teknoloji Stack

| Layer | Teknoloji | Amaç |
|-------|-----------|------|
| **Frontend** | React.js / Vue.js | Kullanıcı Arayüzü |
| **Backend** | Node.js / Python | API ve İş Mantığı |
| **WebSocket** | Socket.io | Gerçek zamanlı veri |
| **Grafikler** | TradingView Lightweight Charts | Fiyat Grafikleri |
| **Güvenlik** | JWT + OAuth 2.0 | Kimlik Doğrulama |
| **Hosting** | AWS/GCP | Bulut Altyapısı |
| **Veritabanı** | PostgreSQL, Redis, MongoDB | Veri Depolama |
| **Mesajlaşma** | RabbitMQ / Kafka | İleti Kuyruğu |

### Güvenlik Protokolleri

✅ **İki Faktörlü Kimlik Doğrulama (2FA)**
- Google Authenticator
- SMS OTP
- Biyometrik doğrulama (parmak izi, yüz tanıma)

✅ **Veri Şifrelemesi**
- AES-256 şifrelemesi
- SSL/TLS sertifikaları
- End-to-End Encryption

✅ **Düzenleyici Uyum**
- 🇹🇷 CMPA (Sermaye Piyasası Kanunu) uyumluluğu
- 🇪🇺 GDPR Uyumluluğu
- KYC/AML İşlemleri
- Denetim raporları mevcuttur

---

## ⭐ Özellikler

### Ana Özellikler

- ✅ **Çok Varlıklı Ticaret**: Hisse, Forex, Kripto, Emtia
- ✅ **Gerçek Zamanlı Veriler**: 1 saniye gecikme ile canlı fiyatlar
- ✅ **Gelişmiş Grafikler**: TradingView entegrasyonu
- ✅ **Otomasyonlu İşlemler**: Algoritmalı ticaret desteği
- ✅ **Mobil Uygulaması**: iOS ve Android uyumlu
- ✅ **Çok Dil Desteği**: Türkçe, İngilizce, vb.

### Ekstra Özellikler

- 📱 Push Bildirimleri
- 📊 İleri Teknik Analiz Araçları
- 🤖 AI Tabanlı Piyasa Tavsiyesi
- 💬 Canlı Destek (Chat, E-mail, Telefon)
- 📚 Eğitim Akademisi
- 🏆 Turnuvalar ve Yarışmalar
- 🔔 Fiyat Uyarıları
- 📈 Portföy Yönetimi Araçları
- 🔍 Gelişmiş Arama ve Filtreleme

---

## 🚀 Kurulum

### Ön Gereksinimler

```bash
Node.js >= 16.0.0
npm >= 8.0.0
Python >= 3.8
PostgreSQL >= 12
Redis >= 6.0
```

### Adım Adım Kurulum

1. **Depoyu Klonlayın**
   ```bash
   git clone https://github.com/mahmuttel6307-dev/DUNYAGLOBALYATIRIM.git
   cd DUNYAGLOBALYATIRIM
   ```

2. **Bağımlılıkları Yükleyin**
   ```bash
   npm install
   ```

3. **Ortam Değişkenlerini Ayarlayın**
   ```bash
   cp .env.example .env
   # .env dosyasını düzenleyin
   ```

4. **Veritabanını Hazırlayın**
   ```bash
   npm run db:migrate
   npm run db:seed
   ```

5. **Uygulamayı Başlatın**
   ```bash
   npm run dev
   ```

6. **Test Edin**
   ```bash
   npm run test
   ```

---

## 🔐 Ortam Değişkenleri

`.env.example` dosyasını `.env` olarak kopyalayın ve aşağıdaki değişkenleri ayarlayın:

```env
# ===== DATABASE =====
DATABASE_URL=postgresql://user:password@localhost:5432/dunyaglobalyatirim
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=postgres
DATABASE_PASSWORD=your_password
DATABASE_NAME=dunyaglobalyatirim

# ===== REDIS =====
REDIS_URL=redis://localhost:6379
REDIS_HOST=localhost
REDIS_PORT=6379

# ===== MONGODB =====
MONGODB_URI=mongodb://localhost:27017/dgy_logs

# ===== API KEYS =====
ALPHA_VANTAGE_API_KEY=your_api_key
TRADING_VIEW_API_KEY=your_api_key
BLOOMBERG_API_KEY=your_api_key
CRYPTO_COMPARE_API_KEY=your_api_key

# ===== SECURITY =====
JWT_SECRET=your_super_secret_jwt_key_minimum_32_characters
SESSION_SECRET=your_session_secret_key
JWT_EXPIRATION=7d

# ===== EMAIL =====
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password
SMTP_FROM=noreply@dunyaglobalyatirim.com

# ===== AWS =====
AWS_REGION=eu-west-1
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_S3_BUCKET=dgy-bucket

# ===== APPLICATION =====
NODE_ENV=development
PORT=3000
APP_NAME=DUNYAGLOBALYATIRIM
APP_URL=http://localhost:3000
FRONTEND_URL=http://localhost:3000

# ===== LOGGING =====
LOG_LEVEL=debug
LOG_FORMAT=combined

# ===== FEATURES =====
ENABLE_2FA=true
ENABLE_BIOMETRIC=true
ENABLE_AI_RECOMMENDATIONS=true
```

---

## 📚 API Dokümantasyonu

Detaylı API dokümantasyonu için aşağıdaki dosyaları kontrol edin:

- [API Referansı](./docs/api/README.md)
- [Geliştirici Rehberi](./docs/DEVELOPER_GUIDE.md)
- [Sık Sorulan Sorular](./docs/FAQ.md)
- [WebSocket Olayları](./docs/api/websocket-events.md)

### API Uç Noktaları (Örnekler)

```
GET     /api/v1/markets           - Tüm pazarları listele
GET     /api/v1/markets/:symbol   - Belirli pazarın detaylarını al
POST    /api/v1/trades            - Yeni işlem oluştur
GET     /api/v1/trades            - Kullanıcının işlemlerini listele
GET     /api/v1/portfolio         - Portföy bilgilerini al
POST    /api/v1/auth/login        - Giriş yap
POST    /api/v1/auth/register     - Kayıt ol
```

Swagger UI dokümantasyonu: `http://localhost:3000/api-docs`

---

## 🔧 Sorun Giderme

### Sık Karşılaşılan Problemler

#### 1. **npm install Hatası**

**Problem:** `npm install` komutu hata veriyor
```
npm ERR! code ERESOLVE
npm ERR! ERESOLVE unable to resolve dependency tree
```

**Çözüm:**
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

#### 2. **PostgreSQL Bağlantısı Başarısız**

**Problem:** `Error: connect ECONNREFUSED 127.0.0.1:5432`

**Çözüm:**
```bash
# PostgreSQL servisini kontrol edin
sudo service postgresql status

# Başlatın (Linux/Mac)
sudo service postgresql start

# macOS (Homebrew kullanıyorsanız)
brew services start postgresql

# .env dosyasında veritabanı bilgilerini kontrol edin
DATABASE_URL=postgresql://user:password@localhost:5432/dunyaglobalyatirim
```

#### 3. **Redis Bağlantısı Başarısız**

**Problem:** `Error: connect ECONNREFUSED 127.0.0.1:6379`

**Çözüm:**
```bash
# Redis servisini başlatın
redis-server

# Kontrol edin
redis-cli ping
# Çıktı: PONG
```

#### 4. **Port Zaten Kullanımda**

**Problem:** `Error: listen EADDRINUSE: address already in use :::3000`

**Çözüm:**
```bash
# Portu kullanan işlemi bulun
lsof -i :3000

# Kapatın
kill -9 <PID>

# Veya farklı port kullanın
PORT=3001 npm run dev
```

#### 5. **JWT Token Hatası**

**Problem:** `JsonWebTokenError: invalid token`

**Çözüm:**
```bash
# .env dosyasında JWT_SECRET ayarını kontrol edin
JWT_SECRET=your_super_secret_jwt_key_minimum_32_characters
```

### Loglara Bakın

```bash
# Detaylı loglama ile başlatın
LOG_LEVEL=debug npm run dev

# Log dosyasını görüntüleyin
tail -f logs/application.log
```

---

## 🗺️ Yol Haritası

### v1.0 (Mevcut)
- ✅ Temel ticaret platformu
- ✅ Canlı fiyat verisi
- ✅ Kullanıcı kimlik doğrulama
- ✅ Dashboard ve portföy yönetimi

### v1.1 (Haziran 2026)
- 🔄 Mobil uygulaması v1.0 (iOS/Android)
- 🔄 AI tabanlı piyasa önerileri
- 🔄 Çoklu cüzdan desteği
- 🔄 Sosyal ticaret özelliği (Copy Trading)

### v1.2 (Temmuz 2026)
- ⏳ REST API Webhooks
- ⏳ Gelişmiş risk yönetimi araçları
- ⏳ Otomatik ticaret botları
- ⏳ Portföy optimizasyonu

### v1.3 (Ağustos 2026)
- ⏳ DeFi entegrasyonu
- ⏳ Blockchain analytics
- ⏳ Merkezi olmayan ticaret desteği
- ⏳ Türevin ticaret özelliği

---

## 🤝 Katkıda Bulunma

Katkılarınız çok değerli! Lütfen aşağıdaki adımları izleyin:

### 1. Fork ve Branch Oluşturun

```bash
# Depoyu fork edin (GitHub UI'de)

# Fork edilen depoyu klonlayın
git clone https://github.com/YOUR_USERNAME/DUNYAGLOBALYATIRIM.git
cd DUNYAGLOBALYATIRIM

# Feature branch oluşturun
git checkout -b feature/AmazingFeature
```

### 2. Değişiklikleri Yapın

```bash
# Kodunuzu yazın ve test edin
npm run test

# Linting kontrolü
npm run lint
```

### 3. Commit ve Push Edin

```bash
# Değişiklikleri commit edin
git commit -m 'Add AmazingFeature'

# Branch'i push edin
git push origin feature/AmazingFeature
```

### 4. Pull Request Açın

GitHub'da yeni bir Pull Request açın ve:
- Yaptığınız değişiklikleri açıklayın
- İlgili issue'ları referans edin
- Testlerin geçtiğini doğrulayın

### Katkı Kuralları

- ✅ Kodunuz linting standartlarını geçmelidir
- ✅ Yeni özellikler test içermelidir
- ✅ Commit mesajları açık ve özlü olmalıdır
- ✅ Dokümantasyonunuzu güncelleyin
- ✅ `CHANGELOG.md` dosyasını güncelleyin

---

## 📧 İletişim ve Destek

### İletişim Kanalları

| Kanal | İletişim | Yanıt Süresi |
|-------|----------|-------------|
| **E-mail** | info@dunyaglobalyatirim.com | 24 saat |
| **Telefon** | +90 (212) XXX XXXX | 1 saat |
| **Canlı Chat** | [Web Sitesinde](https://www.dunyaglobalyatirim.com) | Anında |
| **Twitter** | [@DGYatirim](https://twitter.com/DGYatirim) | 2 saat |
| **Discord** | [Sunucumuz](https://discord.gg/DGY) | Topluluk |
| **GitHub Issues** | [Issues](https://github.com/mahmuttel6307-dev/DUNYAGLOBALYATIRIM/issues) | 48 saat |

### Sosyal Medya

- 🐦 Twitter: [@DGYatirim](https://twitter.com/DGYatirim)
- 📘 Facebook: [DGY Resmi](https://facebook.com/DGY)
- 📸 Instagram: [@dgy_official](https://instagram.com/dgy_official)
- 💼 LinkedIn: [DÜNYA GLOBAL YATIRIM](https://linkedin.com/company/dgy)
- 🎥 YouTube: [DGY Channel](https://youtube.com/DGY)

### Web Siteleri

- **Ana Site**: www.dunyaglobalyatirim.com
- **Blog**: blog.dunyaglobalyatirim.com
- **Eğitim**: academy.dunyaglobalyatirim.com
- **API Docs**: api.dunyaglobalyatirim.com

---

## 📄 Lisans

Bu proje [MIT License](LICENSE) altında lisanslanmıştır.

```
MIT License

Copyright (c) 2026 DÜNYA GLOBAL YATIRIM

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 👨‍💼 Geliştirici

**Mahmut Tel**
- GitHub: [@mahmuttel6307-dev](https://github.com/mahmuttel6307-dev)
- Email: mahmut@dunyaglobalyatirim.com

---

## 📊 İstatistikler

![GitHub Stars](https://img.shields.io/github/stars/mahmuttel6307-dev/DUNYAGLOBALYATIRIM)
![GitHub Forks](https://img.shields.io/github/forks/mahmuttel6307-dev/DUNYAGLOBALYATIRIM)
![GitHub Issues](https://img.shields.io/github/issues/mahmuttel6307-dev/DUNYAGLOBALYATIRIM)
![GitHub Pull Requests](https://img.shields.io/github/issues-pr/mahmuttel6307-dev/DUNYAGLOBALYATIRIM)

---

**© 2026 DÜNYA GLOBAL YATIRIM - Sınır Tanımayan Finansal Özgürlük**

*Son Güncelleme: 10 Mayıs 2026*
