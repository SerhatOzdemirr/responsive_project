# 🌿 Aura Verde — Çevre Etkinlikleri Web Uygulaması

Aura Verde; sahil temizliği, ağaç dikimi, bisiklet turu gibi çevre etkinliklerini listeleyen, kullanıcıların etkinliklere katılmasını, favorilere eklemesini ve günlük "yeşil görevler" ile rozet kazanmasını sağlayan çok sayfalı bir front-end projesidir.

Proje, **CENG311 (Web Programlama)** dersi kapsamında sprint'ler hâlinde geliştirilmiştir. Repoda her sprint'in son hâli ayrı bir klasörde durur; **en güncel sürüm `Ceng311_Project_Sprint4/`** klasörüdür.

---

## İçindekiler

- [Özellikler](#özellikler)
- [Kullanılan Teknolojiler](#kullanılan-teknolojiler)
- [Sayfalar](#sayfalar)
- [Klasör Yapısı](#klasör-yapısı)
- [Sprint Geçmişi](#sprint-geçmişi)
- [Projeyi Çalıştırma](#projeyi-çalıştırma)
- [Bilinen Eksikler](#bilinen-eksikler)

---

## Özellikler

- **Dinamik içerik:** Yaklaşan etkinlikler ve günlük görevler, jQuery `$.getJSON` ile yerel JSON dosyalarından yüklenir (`assets/data/`).
- **Harici API:** Profil sayfasındaki kullanıcı bilgileri (ad, e-posta, konum) [JSONPlaceholder](https://jsonplaceholder.typicode.com/) API'sinden AJAX ile çekilir.
- **Favoriler ve ilerleme:** Seçilen etkinlik, favori etkinlikler ve tamamlanan görev sayısı `localStorage`'da tutulur; sayfa yenilense de kaybolmaz.
- **Rozet sistemi:** Tamamlanan görev sayısına göre ilerleme çubuğu (jQuery UI Progressbar) ve rozet güncellenir.
- **Form doğrulama:** Giriş/kayıt ve iletişim formları jQuery Validate ile doğrulanır.
- **Etkileşimli arayüz:** Typed.js ile yazı animasyonu, Slick Carousel ile slayt gösterisi, jQuery UI Datepicker ile tarih seçimi, STK kartlarında çevirme (flip) efekti.

## Kullanılan Teknolojiler

| Alan | Teknoloji |
| --- | --- |
| Yapı ve stil | HTML5, CSS3 |
| Programlama | JavaScript (ES6), jQuery |
| Arayüz bileşenleri | jQuery UI (Datepicker, Progressbar), Slick Carousel, Typed.js |
| Form doğrulama | jQuery Validate |
| Veri | AJAX, JSON, `localStorage`, JSONPlaceholder API |
| İkon ve font | Font Awesome 6, Google Fonts (Open Sans, Roboto) |

## Sayfalar

| Sayfa | İçerik |
| --- | --- |
| `index.html` | Ana sayfa: yazı animasyonu, slayt gösterisi, yaklaşan etkinlikler (JSON'dan) |
| `events.html` | Tüm etkinliklerin listesi |
| `eventdetail.html` | Seçilen etkinliğin detayı, favorilere ekleme |
| `profile.html` | Kullanıcı bilgisi (API), sekmeler, günlük görevler, rozet ilerlemesi, favoriler |
| `contact.html` | İletişim formu ve tarih seçici |
| `support.html` | Desteklenebilecek çevre kuruluşları (TEMA, ÇEVKO, Greenpeace vb.) ve yorum alanı |
| `signup.html` | Giriş ve kayıt formları |

## Klasör Yapısı

```
responsive_project/
├── ResponsiveWebDesignProject/   # İlk sürüm: yalnızca HTML + CSS
├── Ceng311_Project_Sprint3/      # Sprint 3: jQuery, eklentiler, assets düzeni
└── Ceng311_Project_Sprint4/      # Sprint 4 (güncel sürüm)
    ├── index.html, events.html, eventdetail.html,
    │   profile.html, contact.html, support.html, signup.html
    └── assets/
        ├── css/          # style.css + sayfaya özel stil dosyaları
        ├── data/         # upcoming-events.json, tasks.json
        ├── images/       # backgrounds, event-images, logo, other-images
        └── js/
            ├── main.js           # Etkinlik, görev, favori ve sekme mantığı
            ├── external-api.js   # JSONPlaceholder'dan kullanıcı bilgisi
            ├── jquery-ui/        # jQuery UI başlatma (ui-init.js)
            └── plugins/          # form-validate.js, carousel.js, typed-init.js
```

## Sprint Geçmişi

| Klasör | Öne çıkanlar |
| --- | --- |
| `ResponsiveWebDesignProject` | Sayfaların HTML/CSS ile ilk tasarımı, tek bir `style.css` |
| `Ceng311_Project_Sprint3` | jQuery ve jQuery UI eklendi; form doğrulama, carousel ve typed eklentileri; dosyalar `assets/` altında düzenlendi; iletişim sayfası eklendi |
| `Ceng311_Project_Sprint4` | Etkinlik ve görev verileri JSON dosyalarına taşındı; harici API entegrasyonu; `localStorage` ile favoriler ve rozet ilerlemesi; CSS sayfa bazında ayrıldı |

## Projeyi Çalıştırma

Proje herhangi bir kurulum gerektirmez, ancak JSON dosyaları AJAX ile yüklendiği için **sayfaları doğrudan çift tıklayarak (`file://`) açmak yerine yerel bir sunucu üzerinden** açın. Aksi hâlde tarayıcı JSON isteklerini engeller ve etkinlikler/görevler görünmez.

```bash
git clone https://github.com/SerhatOzdemirr/responsive_project.git
cd responsive_project/Ceng311_Project_Sprint4

# Seçeneklerden biri:
python -m http.server 8000        # sonra http://localhost:8000
npx serve .                       # Node.js yüklüyse
```

VS Code kullanıyorsanız **Live Server** eklentisiyle `index.html`'i açmanız da yeterlidir.

> Font Awesome, Google Fonts, jQuery Validate, Slick ve Typed.js CDN üzerinden yüklendiği için ve profil bilgileri harici API'den geldiği için internet bağlantısı gereklidir.

## Bilinen Eksikler

- Stil dosyalarında `@media` sorgusu bulunmuyor; sayfalar viewport ayarı ve esnek yerleşimle uyum sağlıyor, ancak küçük ekranlarda ayrıca test edilmeli.
- `ResponsiveWebDesignProject/images/people-planting-tree-countryside.jpg` yaklaşık 12 MB; sıkıştırılması sayfa yükleme süresini belirgin şekilde kısaltır.
- Etkinlik ve görev içerikleri örnek (kurgusal) verilerdir.
