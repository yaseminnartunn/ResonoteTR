<div align="center">

<img src="./docs/media/studyo-kapak.png" alt="HaberOdası AI podcast stüdyosu tanıtım görseli" width="100%" />

# 🎙️ ResonoteTR · HaberOdası AI

**Belgelerini iki sunuculu Türkçe podcast sohbetlerine dönüştüren kaynaklı yayın stüdyosu.**

[![Canlı demo](https://img.shields.io/badge/🚀_Canlı_Demo-0f766e?style=for-the-badge)](https://resonote-tr.vercel.app)
[![Tanıtım videosu](https://img.shields.io/badge/🎬_Tanıtım_Videosu-b45309?style=for-the-badge)](./docs/media/ResonoteTR-Tanitim.mp4)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yaseminnartunn/ResonoteTR)

[![React](https://img.shields.io/badge/React-19-20232a?style=flat-square&logo=react&logoColor=61dafb)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646cff?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-0f172a?style=flat-square&logo=tailwindcss&logoColor=38bdf8)](https://tailwindcss.com/)
[![Gemini](https://img.shields.io/badge/Gemini-İsteğe_Bağlı-4285f4?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/)
[![Web Speech](https://img.shields.io/badge/Web_Speech-API-b45309?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API)
[![Vercel](https://img.shields.io/badge/Vercel-Deploy-000?style=flat-square&logo=vercel&logoColor=white)](https://vercel.com/)

[✨ Özellikler](#-özellikler) · [🧭 Mimari](#-sistem-mimarisi) · [⚡ Kurulum](#-hızlı-başlangıç) · [🎧 Kullanım](#-kullanım-rehberi) · [🎬 Video](#-tanıtım-videosu)

</div>

---

## 💡 Proje nedir?

HaberOdası AI, bir PDF veya metni incelemek isteyen kullanıcıya iki farklı sunucunun konuştuğu bir dinleme deneyimi sunar. **Deniz** moderatör olarak sorular sorar, **Barış** analist olarak bağlamı açıklar. Oynatma sırasında ilgili kaynak parçası vurgulanır ve transkript üzerinden konuşmanın başka bir bölümüne geçilebilir.

Proje, NotebookLM'in sesli özet deneyiminden esinlenen bağımsız bir eğitim prototipidir.

## ✨ Özellikler

| Özellik | Nasıl çalışır? |
|---|---|
| 📄 **Belge içe aktarma** | PDF, TXT ve Markdown dosyalarını yükle veya metni yapıştır. |
| 🎭 **İki sunucu** | Deniz ve Barış için farklı konuşma hızları ve ses tonları kullanılır. |
| 🎯 **Kaynak eşleme** | Diyalog satırları kaynak blokları ve sayfa bilgileriyle ilişkilendirilir. |
| ✨ **Canlı vurgu** | Oynatma ilerledikçe ilgili kaynak parçası görünür hale gelir. |
| 🎛️ **İki yayın tonu** | Akademik veya samimi anlatım seçilebilir. |
| 🧩 **Yerel üretim** | API anahtarı olmadan kural tabanlı senaryo oluşturulabilir. |
| 🤖 **Gemini seçeneği** | İsteğe bağlı API anahtarıyla modelden yapılandırılmış diyalog istenir. |
| ⏯️ **Oynatma kontrolleri** | Oynat, duraklat, durdur ve transkript satırları arasında geçiş yap. |

## 🖼️ Stüdyo önizlemesi

<img src="./docs/media/kaynak-esleme.png" alt="Kaynak belge ve transkript özelliklerini gösteren tanıtım çizimi" width="100%" />

*Bu görseller proje için hazırlanmış tanıtım çizimleridir. Gerçek arayüzü [canlı demoda](https://resonote-tr.vercel.app) görebilirsin.*

## 🧭 Sistem mimarisi

```mermaid
flowchart TD
    A["PDF / TXT / Markdown / Metin"] --> B["Metin çıkarma"]
    B --> C["Kaynak parçaları ve sayfalar"]
    C --> D{"Gemini anahtarı var mı?"}
    D -->|Evet| E["Gemini ile diyalog üretimi"]
    D -->|Hayır| F["Yerel senaryo üretimi"]
    E -->|Yanıt alınamazsa| F
    E --> G["Diyalog ve kaynak eşleme"]
    F --> G
    G --> H["Web Speech API oynatıcı"]
    H --> I["Kaynak vurgusu"]
    H --> J["Etkileşimli transkript"]
```

| Katman | Dosyalar | Sorumluluk |
|---|---|---|
| Arayüz | `src/components/` | Kontroller, kaynak görünümü, sunucular ve transkript |
| Oynatma | `src/hooks/usePodcastPlayer.js` | Konuşma sırası ve oynatma durumu |
| Belge işleme | `src/lib/extractPdf.js`, `chunkDocument.js` | Metin çıkarma ve parçalara ayırma |
| Senaryo | `src/lib/gemini.js`, `localScript.js`, `mockStudio.js` | Model, yerel üretim ve örnek senaryo |
| Tonlar | `src/lib/promptTemplates.js` | Yayın tonları ve model istemleri |

## ⚡ Hızlı başlangıç

**Gereksinimler:** Node.js 22.12+ ve npm.

```bash
git clone https://github.com/yaseminnartunn/ResonoteTR.git
cd ResonoteTR
npm ci
npm run dev
```

Terminalde gösterilen adresi aç. Örnek senaryo ilk açılışta hazırdır.

### 🤖 İsteğe bağlı Gemini kullanımı

Uygulamanın API anahtarı alanından anahtar girebilirsin. Yerel geliştirme için `.env.example` dosyasını `.env` olarak kopyalayıp `VITE_GEMINI_API_KEY` değerini de ayarlayabilirsin. Vite ortam değişkenleri istemci derlemesine dahil edilebilir. Paylaşılan yayınlarda kişisel anahtarını derlemeye ekleme.

Anahtar yoksa yerel senaryo yolu kullanılabilir. Gemini isteği başarısız olursa uygulama yerel üretime döner.

### 🛠️ Komutlar

| Komut | İşlev |
|---|---|
| `npm run dev` | Yerel geliştirme sunucusu |
| `npm run build` | `dist/` üretim çıktısı |
| `npm run preview` | Üretim çıktısını yerelde görüntüleme |
| `npm run lint` | Oxlint ile statik kod kontrolü |

## 🎧 Kullanım rehberi

1. **Örneği dinle.** [Canlı demoyu](https://resonote-tr.vercel.app) aç ve **Oynat** düğmesine bas.
2. **Kaynağını ekle.** **PDF / metin** ile dosya yükle veya **Metin yapıştır** seçeneğini kullan.
3. **Tonu seç.** Akademik ya da Samimi yayın tonunu belirle.
4. **Senaryoyu üret.** **Deep Dive üret** ile diyaloğu hazırla. İstersen Gemini anahtarı kullan.
5. **Takip et.** Oynatma sırasında kaynak vurgusunu izle. Transkriptte bir satıra tıklayarak o bölüme geç.

> 🔊 Sesler tarayıcı ve işletim sistemindeki konuşma sentezi seçeneklerine bağlıdır. Türkçe ses desteği ve ses karakterleri cihazlar arasında değişebilir.

## 🎬 Tanıtım videosu

[▶️ ResonoteTR tanıtım videosunu aç · 48 sn · MP4](./docs/media/ResonoteTR-Tanitim.mp4)

Video belge yükleme, senaryo üretimi, iki sunucu ve kaynak takibi akışını görsel kartlarla anlatır. Sessiz tanıtım videosudur. [YouTube yayın metni ve çekim akışı](./docs/VIDEO.md) dosyasında seslendirme taslağı bulunur.

## ☁️ Vercel

**Canlı adres:** [https://resonote-tr.vercel.app](https://resonote-tr.vercel.app)

Vercel'de projeyi içe aktarırken Vite çerçevesini, `npm run build` komutunu ve `dist` çıktı dizinini seç. Anahtarsız örnek akışı için ortam değişkeni gerekmez.

## 📁 Dizin yapısı

```text
ResonoteTR/
├── src/
│   ├── components/    # Stüdyo arayüzü
│   ├── hooks/         # Oynatma yönetimi
│   ├── lib/           # Belge, senaryo ve kaynak işlemleri
│   ├── App.jsx        # Ana uygulama
│   └── index.css      # Tema ve animasyonlar
├── docs/
│   ├── media/         # Tanıtım görselleri ve MP4
│   └── VIDEO.md       # Video anlatım taslağı
├── public/            # Statik dosyalar
├── .env.example       # Ortam değişkeni örneği
└── vite.config.js
```

## 🧪 Demo kontrol listesi

- [ ] Örnek senaryoyu oynat ve duraklat.
- [ ] Bir metin yapıştırıp yerel senaryo üret.
- [ ] Akademik ve Samimi tonlarını dene.
- [ ] Transkript satırına tıkla ve kaynak vurgusunu izle.
- [ ] `npm run build` ile üretim derlemesini kontrol et.

## 🔎 Kapsam ve sınırlamalar

Kaynak eşleme, üretilen diyaloğu belge parçalarıyla ilişkilendirmeye yardımcı olur. Yapay zekâ çıktıları ve alıntılar kullanıcı tarafından kaynakla karşılaştırılmalıdır. Proje ses sentezi için tarayıcı API'sini kullanır. Seslerin doğallığı kullanılan sisteme bağlıdır.

---

<div align="center">

**🎙️ HaberOdası AI · ResonoteTR**

[🚀 Canlı demo](https://resonote-tr.vercel.app) · [💻 Kaynak kod](https://github.com/yaseminnartunn/ResonoteTR) · [🎬 Video](./docs/media/ResonoteTR-Tanitim.mp4)

</div>
