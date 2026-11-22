# Which Sold More? — Tam Yığın Ürün Satış Tahmin Oyunu

[![Canlı Oyna](https://img.shields.io/badge/Canlı%20Oyna-whichsoldmore.com-10b981?style=flat-square&logo=googlechrome&logoColor=white)](https://whichsoldmore.com)
[![Durum](https://img.shields.io/badge/Durum-Kapalı%20Kaynak%20Vitrin-334155?style=flat-square)](#kapalı-kaynak-notu)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

---

## Genel Bakış

**Which Sold More?**, **[whichsoldmore.com](https://whichsoldmore.com)** adresinde canlı olarak oynanabilen hızlı tempolu bir **Daha Yüksek / Daha Düşük (Higher / Lower)** satış tahmin oyunudur. Oyuncular gerçek ürün satış verilerini karşılaştırarak kesintisiz tahmin serisi yakalamaya çalışırken, sunucu taraflı Express 5 mimarisi kart avcılığına ve skor manipülasyonuna karşı koruma sağlar.

> Bu depo **herkese açık mimari ve ürün vitrinidir**. Kaynak kodlar ve canlı veritabanı bağlantı bilgileri gizlilik gereği private repoda tutulmaktadır.

---

## Temel Özellikler

- **Çift Oyun Modu (Global & Türkiye):** **Global (EN)** ve **Türkiye (TR)** veri setleri arasında anlık geçiş; dile göre özelleştirilmiş sayı formatlama (İngilizce `K / M / B / T` ve Türkçe `B / M / Mr / Tn`) ile mod bazlı ayrı kişisel rekorlar ve liderlik tabloları.
- **Misafir Modu & Supabase Üyelik Sistemi:** Misafir olarak anında oynama veya **Supabase Auth** (`AuthModal`) ile takma ad seçip kayıt olarak rekorlarını kaydetme, liderlik tablosunda yarışma ve küfür/argo filtreli takma ad düzenleme.
- **Zafer & Oyun Sonu Deneyimi:** Tüm kartları tamamlayan oyuncular için özel zafer ekranı (`VictoryScreen`) ve yeni kişisel/genel rekor kutlamaları (`GameOverScreen`).
- **Etkileşimli Ses Motoru:** Sessize alma düğmesi, canlı ses önizlemeli ses seviyesi kaydırıcısı ve oyun içi bağlamsal ses efektleri (`click`, `correct`, `wrong`, `new-record`, `victory`).

---

## Mühendislik & Hile Önleme (Anti-Cheat) Öne Çıkanları

- **Sunucu Otoriteli Oyun Oturumları:**
  - **Kart Avcılığı (Card-Fishing) Koruması:** `POST /api/next`, aktif turda atanan hedef kartı sunucu oturumunda kilitler; istemci aynı tur için tekrar kart istese bile kolay kart seçmesini engelleyerek aynı hedef kartı döndürür.
  - **İdempotent Tur Doğrulama:** `POST /api/verify`, aynı tur ve aynı tahmin için ağ kopmalarına karşı güvenli yeniden deneme sağlarken farklı bir tahminle sonucu değiştirmeye izin vermez.
  - **Sunucu Doğrulamalı Skor Kaydı:** Oyun sonu skorları, işlemsel PostgreSQL liderlik tablosuna yazılmadan önce sunucu oturum durumuyla doğrulanır (`POST /api/score/submit`).
- **Sıkılaştırılmış Express 5 API:** `helmet` güvenlik başlıkları, sıkı CORS köken denetimi, `64kb` JSON gövde limiti ve genel API, skor gönderimi ve `/api/ping` için katmanlı hız sınırlayıcılar (rate limiting).
- **Python Veri Kürasyon Aracı:** Bölgesel ürün satış veri setleri PostgreSQL'e aktarılmadan önce Python aracı (`bot.py`) ile hazırlanır ve düzenlenir.

---

## Sistem Mimarisi

```mermaid
flowchart LR
    Client["React 19 + Vite İstemcisi (Vercel, EN/TR Arayüz, Ses Motoru)"]
    Auth["Supabase Auth (Kullanıcı Oturumları ve Takma Ad Profilleri)"]
    API["Node.js + Express 5 API (Helmet, CORS, Katmanlı Rate Limit, Anti-Cheat Oturum Deposu)"]
    DB["PostgreSQL Veritabanı (Bölgesel Ürün Veri Setleri ve İşlemsel Liderlik Tabloları)"]
    Prep["Python Veri Hazırlama Aracı (Veri Seti Kürasyonu)"]

    Client -->|"Kayıt, Giriş, Profil Güncelleme"| Auth
    Client -->|"Tur Alma, Tahmin Doğrulama, Skor Kaydı"| API
    API -->|"Doğrulanmış Sorgular ve Skor İşlemleri"| DB
    Prep -->|"Hazırlanmış EN ve TR Veri Setleri"| DB
```

---

## Teknoloji Yığını

| Katman | Teknolojiler |
|---|---|
| **Frontend** | React 19, Vite 8, JavaScript (ES Modules), CSS, Özel SFX Ses Motoru |
| **Kimlik Doğrulama** | Supabase (`@supabase/supabase-js`) |
| **Backend** | Node.js, Express 5, `helmet`, `cors`, `express-rate-limit`, `pg` |
| **Veritabanı & Veri** | PostgreSQL, Python (veri seti hazırlama) |
| **Barındırma & Araçlar** | Vercel (Frontend), `oxlint` |

---

## Canlı Oyun & İnceleme

- **Canlı Oyna:** [https://whichsoldmore.com](https://whichsoldmore.com)
- **Teknik İnceleme:** React arayüz yapısı, anti-cheat oturum yönetimi ve PostgreSQL şeması teknik görüşmelerde canlı olarak incelenebilir.

---

## Kapalı Kaynak Notu

> **Not:** Kaynak kodlar ve ortam yapılandırmaları kapalıdır. Teknik görüşme sırasında **canlı demo ve kod incelemesi (code walkthrough)** yapılabilir.
