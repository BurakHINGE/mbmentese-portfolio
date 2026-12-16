# 🌐 Mehmet Burak Menteşe — Personal Portfolio & Serverless RAG Assistant

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Vanilla JS](https://img.shields.io/badge/Vanilla_JS-ES6+-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-Edge_AI-F38020?style=flat&logo=cloudflare&logoColor=white)
![RAG](https://img.shields.io/badge/AI-Serverless_RAG-00F2FE?style=flat)
![BGE-M3](https://img.shields.io/badge/Embeddings-BGE--M3_(1024d)-blueviolet?style=flat)
![Llama 3.3](https://img.shields.io/badge/LLM-Llama--3.3--70B-blue?style=flat)
![Live Site](https://img.shields.io/badge/Live-mburakmentese.dev-brightgreen?style=flat)

---

## 📌 Sürüm Bilgisi | Version Info
● Current Version: 3.2.0  
● Geçerli Sürüm: 3.2.0  
● Live URL / Canlı Site: [https://mburakmentese.dev](https://mburakmentese.dev)

---

| Language / Dil | Status / Durum | Quick Jump / Hızlı Geçiş |
|---------------|----------------|--------------------------|
| 🇬🇧 English | ✅ | [Go to English Documentation](#-english) |
| 🇹🇷 Türkçe | ✅ | [Türkçe Dokümantasyona Git](#-türkçe) |

---

## 🇬🇧 English

### 📖 Overview

This repository hosts the source code and structured knowledge base of **[mburakmentese.dev](https://mburakmentese.dev)** — Mehmet Burak Menteşe's personal portfolio, technical blog, and **24/7 Serverless RAG (Retrieval-Augmented Generation) AI Assistant**.

The project is engineered from scratch without any frontend frameworks (zero React/Vue/Tailwind dependencies) and pairs a lightweight **Cyberpunk / Glassmorphism** interface with a security-hardened **Cloudflare Workers & Workers AI** RAG backend. Visitors can interact with the chatbot in **both Turkish and English** to ask questions about projects, internships, certifications, technical blog articles, and computer science concepts.

---

### 🏗️ System Architecture

Originally prototyped as a fully offline local RAG system (`FastAPI + Microsoft Foundry Local + SQLite + qwen3-embedding-0.6b + Phi-3.5-mini`), the production assistant was migrated to a **Serverless Edge Architecture** to guarantee 24/7 availability, zero local resource drain, and fluent multilingual generation.

```mermaid
flowchart LR
    A["👤 Visitor Browser\n(mburakmentese.dev)\nVanilla HTML5 / CSS3 / JS"] -->|"POST /api/chat\nStrict JSON + Origin"| B["🛡️ Cloudflare Edge Worker\nSecurity & Guardrail Layer"]
    B -->|"Normalized Query"| C["🧠 Workers AI\n@cf/baai/bge-m3\n(1024-dim Embedding)"]
    C -->|"Query Vector"| D["📐 In-Memory Vector Cache\n19 Docs → 164 Chunks\nCosine Similarity Search"]
    D -->|"Top-K Relevant Context"| E["🤖 Workers AI LLM\nLlama-3.3-70B-Instruct\n(Fallback: Llama-3.1-8B)"]
    E -->|"Output Guardrail &\nSanitized TR/EN Reply"| A
    B -.->|"Structured JSON Telemetry"| F["📊 Cloudflare Observability\n(Workers Logs)"]
```

---

### 🛡️ Defense-in-Depth AI & API Security Architecture

Exposing an interactive LLM chatbot publicly introduces both traditional web security risks and AI-specific attack vectors. The assistant is protected by a multi-layered **Defense-in-Depth** pipeline across both client and edge layers:

```mermaid
flowchart TD
    U["Incoming User Input"] --> L1["1. Client Hardening (script.js)\nDrag & Drop / Clipboard File Block • textContent XSS Safe • Cooldown"]
    L1 --> L2["2. Edge Gatekeeper\nStrict CORS / Origin Lock • Dual-Layer IP Rate Limit (Burst + Window)"]
    L2 --> L3["3. Payload & Schema Firewall\napplication/json Only • Strict Byte & Char Limits • Single-Key Schema"]
    L3 --> L4["4. Anti-Injection & Normalization\nUnicode NFKC Sanitization • TR/EN Prompt Injection & Output-Hijack Filter"]
    L4 --> L5["5. RAG Grounding & Role Isolation\nCosine Similarity Threshold • XML-Sandboxed Query • Language Lock (TR/EN)"]
    L5 --> L6["6. Output Guardrail\nSystem-Leak Check • Non-Latin/CJK Script Sanitization • Safe Refusal"]
```

- **Zero-API-Key Backend Isolation:** The Edge Worker communicates with AI models through Cloudflare's native internal `env.AI` binding—no external AI API keys exist to be leaked. The Worker source and environment configs remain strictly isolated via `.gitignore`.
- **Anti-Hijacking & Prompt Injection Defense:** Defends against direct and indirect prompt injection, system prompt extraction, persona/style hijacking, and output-appending tricks across both Turkish and English.
- **File / XSS / DoS Prevention:** Blocks file/image drag-and-drop and clipboard paste on the client, rejects non-JSON `Content-Type` (`415`), oversized payloads (`413`), and malformed schemas (`400`) on the edge, and renders all chat output safely via `textContent`.

---

### ✨ Key Engineering Highlights

- 🎨 **Zero-Dependency Vanilla Frontend:** Pure HTML5, CSS3 (Glassmorphism, CSS Grid/Flexbox responsive layout, interactive Canvas starfield), and ES6+ JavaScript.
- 🌍 **Instant Bilingual Engine (`i18n`):** Custom DOM-based Turkish/English switcher without page reloads, plus automatic TR/EN language matching inside the AI assistant.
- 📚 **Curated RAG Knowledge Base (`19 Docs → 164 Single-Chunks`):** Structured Markdown documents (`## Heading + Q&A` format) preventing *Lost in the Middle* degradation and cross-project confusion (e.g., cleanly separating JavaFX *GhostHunterINC* from Unity projects, and `mburakmentese.dev` from `marmaracyber.com`).
- 🗣️ **Colloquial Turkish Search Normalization:** Handles short, informal Turkish visitor queries (e.g., `"nerde okuyo"`, `"nereli"`, `"Kaçıncı sınıf"`) cleanly before vector search.
- 📊 **Live Observability:** Structured JSON logging on Cloudflare Workers Logs tracking matched files, cosine similarity scores, unanswered queries, and blocked injection attempts.
- 🔍 **Technical SEO:** Clean URLs, `WebSite` + `Person` + `Article` JSON-LD Schema markup, canonical tags, `robots.txt`, and prioritized `sitemap.xml`.

---

### 📂 Repository Structure

```text
mbmentese-portfolio/
├── index.html                  # Landing page (Hero, GitHub graph, Featured projects & blogs)
├── hakkimda.html               # About Me, education, experience, certifications & skills
├── projeler.html               # Projects catalog
├── blog.html                   # Technical blog catalog
├── 404.html                    # Custom 404 page
├── style.css                   # Cyberpunk / Glassmorphism & responsive styles
├── script.js                   # Starfield canvas, i18n engine, lightbox & hardened RAG Chat UI
├── projeler/                   # Dedicated project detail pages (Local RAG, GhostHunter, Library, Marmara Cyber)
├── blog/                       # Technical articles (Local RAG Parts 1–3, MAC & ARP, InfoSec Models, VPN vs Proxy)
├── backend/
│   └── docs/                   # 19 RAG-optimized Markdown knowledge base files (164 chunks)
├── Assets/                     # Favicon, project demos & blog diagrams
├── seo_script.py               # Automated canonical, JSON-LD & sitemap.xml generator
├── sitemap.xml & robots.txt    # Search engine indexing & priority hierarchy
└── CNAME                       # Custom domain configuration (mburakmentese.dev)
```

---

### 🚀 Local Preview

No build step or bundler is required for the static site:

```bash
git clone https://github.com/BurakHINGE/mbmentese-portfolio.git
cd mbmentese-portfolio
python3 -m http.server 5500
```
Open `http://localhost:5500` in your browser (or launch with VS Code **Live Server**).

---

## 🇹🇷 Türkçe

### 📖 Genel Bakış

Bu depo, **[mburakmentese.dev](https://mburakmentese.dev)** adresinde yayında olan Mehmet Burak Menteşe kişisel portfolyo web sitesinin, teknik blog arşivi kodlarının ve **7/24 çalışan Sunucusuz (Serverless) RAG Yapay Zeka Asistanı** bilgi tabanının kaynak kodlarını içerir.

Harici hiçbir ön yüz framework'ü (React, Vue, Tailwind vb.) kullanılmadan tamamen saf **HTML5, CSS3 ve Vanilla JavaScript** ile geliştirilmiş; arka uçta ise güvenlik kalkanlarıyla sertleştirilmiş **Cloudflare Workers & Workers AI** mimarisiyle birleştirilmiştir. Ziyaretçiler sağ alt köşedeki asistanla **hem Türkçe hem İngilizce** sohbet ederek projeler, stajlar, sertifikalar, teknik blog yazıları ve yazılım kavramları hakkında kanıta dayalı yanıtlar alabilirler.

---

### 🏗️ Sistem Mimarisi

İlk aşamada tamamen çevrimdışı yerel bir prototip (`FastAPI + Microsoft Foundry Local + SQLite + qwen3-embedding-0.6b + Phi-3.5-mini`) olarak geliştirilen asistan; bilgisayarın sürekli açık kalma zorunluluğunu ortadan kaldırmak, sıfır donanım maliyetiyle 7/24 hizmet vermek ve akıcı Türkçe/İngilizce yanıtlar üretmek için **Sunucusuz Edge (Cloudflare Workers AI)** mimarisine taşınmıştır.

```mermaid
flowchart LR
    A["👤 Ziyaretçi Tarayıcısı\n(mburakmentese.dev)\nVanilla HTML5 / CSS3 / JS"] -->|"POST /api/chat\nKatı JSON + Origin"| B["🛡️ Cloudflare Edge Worker\nGüvenlik & Filtre Katmanı"]
    B -->|"Normalize Edilmiş Sorgu"| C["🧠 Workers AI\n@cf/baai/bge-m3\n(1024 Boyutlu Vektör)"]
    C -->|"Soru Vektörü"| D["📐 Bellek İçi Vektör Önbelleği\n19 Doküman → 164 Parça\nKosinüs Benzerliği Araması"]
    D -->|"En Alakalı Parçalar"| E["🤖 Workers AI LLM\nLlama-3.3-70B-Instruct\n(Yedek: Llama-3.1-8B)"]
    E -->|"Çıktı Denetimi &\nTemiz TR/EN Yanıt"| A
    B -.->|"Yapılandırılmış JSON Log"| F["📊 Cloudflare Observability\n(Workers Logs)"]
```

---

### 🛡️ Derinlemesine Savunma (Defense-in-Depth) Güvenlik Mimarisi

Herkese açık bir yapay zeka sohbet kutusunu internete açmak hem klasik web güvenlik risklerini hem de yapay zekaya özgü manipülasyon tehditlerini beraberinde getirir. Sistem hem istemci hem sunucu tarafında çok katmanlı güvenlik önlemleriyle korunmaktadır:

```mermaid
flowchart TD
    U["Gelen Kullanıcı Mesajı"] --> L1["1. Ön Yüz Sertleştirme (script.js)\nDosya Sürükle-Bırak & Pano Engeli • textContent XSS Koruması • Cooldown"]
    L1 --> L2["2. Edge Kapı Kontrolü\nKatı CORS / Origin Kilidi • Çift Katmanlı IP Rate Limiting (Burst + Dakikalık)"]
    L2 --> L3["3. Paket & Şema Duvarı\nYalnızca application/json • Katı Boyut & Karakter Sınırı • Tek Anahtarlı JSON Şema"]
    L3 --> L4["4. Anti-Injection & Normalizasyon\nUnicode NFKC Temizliği • TR/EN Prompt Injection & Çıktı Manipülasyonu Filtresi"]
    L4 --> L5["5. RAG Grounding & Rol İzolasyonu\nKosinüs Benzerliği Eşiği • XML Sandboxing • Dil Kilidi (Yalnızca TR/EN)"]
    L5 --> L6["6. Çıktı Denetimi (Output Guardrail)\nSistem Sızıntı Kontrolü • Yabancı Karakter (CJK) Filtresi • Güvenli Ret"]
```

- **Anahtarsız (Zero-API-Key) Arka Uç İzolasyonu:** Worker ile yapay zeka modelleri harici bir açık API anahtarı kullanmadan Cloudflare'in dahili `env.AI` bağlantısı üzerinden haberleşir. Arka uç güvenlik kuralları ve `.env` dosyaları `.gitignore` ile herkese açık GitHub reposundan tamamen izole edilmiştir.
- **Doğrudan ve Dolaylı Prompt Injection Koruması:** Hem Türkçe hem İngilizce sistem promptu sızdırma, rol değiştirme (jailbreak), stil manipülasyonu ve cevabın sonuna istenmeyen metin ekletme (output hijacking) denemelerini çift katmanlı olarak engeller.
- **Dosya Yükleme, XSS ve Kota Koruması:** Ön yüzde dosya/görsel sürükle-bırak ve panodan yapıştırma engellenir; sunucuda JSON dışı medya tipleri (`415`), aşırı büyük paketler (`413`) ve hatalı şemalar (`400`) reddedilir; tüm mesajlar `textContent` ile güvenle ekrana basılır.

---

### ✨ Öne Çıkan Mühendislik Özellikleri

- 🎨 **Bağımlılıksız Saf Ön Yüz:** Sıfırdan yazılmış HTML5, CSS3 (Glassmorphism, Cyberpunk estetiği, CSS Grid/Flexbox mobil uyumluluk, Canvas yıldız animasyonu) ve Vanilla JS.
- 🌍 **Anlık Çift Dil Motoru (`i18n`):** Sayfa yenilenmeden çalışan TR/EN çeviri altyapısı ve ziyaretçinin sorusunun diline göre otomatik Türkçe/İngilizce yanıt üreten yapay zeka asistanı.
- 📚 **Optimize Edilmiş RAG Bilgi Tabanı (`19 Doküman → 164 Tekil Parça`):** Bağlam kaybını (*Lost in the Middle*) ve proje karışmalarını (örneğin *GhostHunterINC* ile Unity projesi veya `mburakmentese.dev` ile `marmaracyber.com` ayrımı) önlemek için `## Başlık + Soru + Cevap` formatında yapılandırılmış Markdown arşivi.
- 🗣️ **Günlük Konuşma Dili Normalizasyonu:** `"nerde okuyo"`, `"Kaçıncı sınıf"`, `"nereli"` gibi kısa ve öznesiz Türkçe soruları vektör araması öncesi otomatik normalize ederek yüksek doğrulukla eşleştirir.
- 📊 **Canlı Gözlemlenebilirlik (Observability):** Cloudflare Workers Logs üzerinden sorulan soruları, kosinüs benzerlik skorlarını, eşleşen `.md` dosyalarını ve engellenen saldırı girişimlerini canlı takip imkanı.
- 🔍 **Teknik SEO Altyapısı:** Clean URL, `WebSite` + `Person` + `Article` JSON-LD şemaları, `canonical` bağlantılar, `robots.txt` ve önceliklendirilmiş `sitemap.xml`.

---

### 🚀 Yerel Önizleme

Statik ön yüz için herhangi bir kurulum veya derleme adımı gerekmez:

```bash
git clone https://github.com/BurakHINGE/mbmentese-portfolio.git
cd mbmentese-portfolio
python3 -m http.server 5500
```
Tarayıcıda `http://localhost:5500` adresini açabilir (veya VS Code **Live Server** eklentisiyle doğrudan başlatabilirsiniz).

---

## 📌 Version History / Sürüm Geçmişi

| Version | Date | Description |
|--------:|------------|-------------|
| **v3.2.0** | 2026-12-08 | Added automatic bilingual (TR/EN) AI responses with English security guardrails, tightened indirect prompt injection / output-hijacking defenses, added colloquial Turkish query normalization, and enriched personal bio chunks (`164 chunks`) / Otomatik çift dilli (TR/EN) yapay zeka yanıtları ve İngilizce güvenlik kalkanları eklendi, dolaylı prompt injection / çıktı manipülasyonu korumaları sıkılaştırıldı, günlük Türkçe sorgu normalizasyonu ve temel kimlik parçaları (`164 parça`) eklendi |
| **v3.1.0** | 2026-12-02 | Upgraded technical SEO: added `WebSite` JSON-LD schema, enriched homepage meta tags, fixed `hakkimda.html` OpenGraph/canonical alignment, and prioritized `sitemap.xml` (`1.0` root hierarchy) / Teknik SEO güçlendirildi: `WebSite` JSON-LD şeması eklendi, ana sayfa meta etiketleri zenginleştirildi, `hakkimda.html` OpenGraph/canonical uyumu düzeltildi ve `sitemap.xml` hiyerarşisi (`1.0` ana sayfa önceliği) güncellendi |
| **v3.0.0** | 2026-11-28 | Migrated RAG backend from local FastAPI/Foundry (`Phi-3.5-mini`) to 24/7 Serverless **Cloudflare Workers & Workers AI** (`BGE-M3` + `Llama-3.3-70B-Instruct`), implemented Defense-in-Depth client/edge security layers, enabled Cloudflare Observability logs, and merged to `main` via PR #1 / RAG arka ucu yerel FastAPI/Foundry (`Phi-3.5-mini`) yapısından 7/24 çalışan sunucusuz **Cloudflare Workers & Workers AI** (`BGE-M3` + `Llama-3.3-70B-Instruct`) mimarisine taşındı, ön yüz/sunucu güvenlik katmanları ve Cloudflare Observability logları aktif edilerek PR #1 ile `main` dalına birleştirildi |
| **v2.5.0** | 2026-11-25 | Added `.gitignore` security isolation for `.env`, edge worker rules, and local artifacts; removed tracked `.db` and `__pycache__` files / `.env`, Worker güvenlik kuralları ve yerel dosyalar için `.gitignore` izolasyonu eklendi; Git takibindeki eski `.db` ve `__pycache__` dosyaları temizlendi |
| **v2.4.0** | 2026-10-21 | Completed full RAG optimization across all 19 Markdown knowledge base files (projects, detailed Q&As, 6 technical blog posts, and 45-entry portfolio-grounded glossary) with strict single-chunk formatting and disambiguation notes / 19 Markdown bilgi tabanı dosyasının tamamı (projeler, detaylı S&C'ler, 6 teknik blog ve 45 maddelik portfolyo bağlantılı sözlük) tekil parça (single-chunk) formatı ve bağlam ayrım notlarıyla RAG için optimize edildi |
| **v2.1.0** | 2026-10-13 | Integrated interactive Cyberpunk RAG Chatbot UI widget into `script.js` and `style.css` across all pages / Tüm sayfalara entegre çalışan Cyberpunk temalı interaktif RAG Chatbot arayüzü `script.js` ve `style.css` dosyalarına eklendi |
| **v2.0.0** | 2026-09-28 | Built initial offline Local RAG backend prototype (`FastAPI`, `SQLite`, `Microsoft Foundry Local`, `qwen3-embedding-0.6b`, `Phi-3.5-mini`) and structured initial Markdown docs / İlk çevrimdışı Yerel RAG arka uç prototipi (`FastAPI`, `SQLite`, `Microsoft Foundry Local`, `qwen3-embedding-0.6b`, `Phi-3.5-mini`) ve ilk Markdown bilgi tabanı oluşturuldu |
| **v1.3.0** | 2026-09-12 | Added custom domain (`mburakmentese.dev` via `CNAME`), Clean URLs, canonical tags, JSON-LD SEO schemas, `sitemap.xml`, `robots.txt`, custom `404.html`, and mobile responsive fixes / Özel alan adı (`CNAME`), Clean URL, canonical etiketler, JSON-LD SEO şemaları, `sitemap.xml`, `robots.txt`, özel `404.html` ve mobil uyumluluk düzeltmeleri eklendi |
| **v1.2.0** | 2026-09-10 | Implemented custom Vanilla JS `i18n` (TR/EN) translation engine, image lightbox gallery, and published 6 technical blog articles (Local RAG Series 1–3, MAC & ARP, InfoSec Models, VPN vs Proxy) / Saf Vanilla JS `i18n` (TR/EN) çeviri motoru, resim büyütme (lightbox) galerisi ve 6 teknik blog makalesi yayımlandı |
| **v1.1.0** | 2026-09-06 | Built dedicated project showcase pages (`Local RAG Assistant`, `GhostHunterINC`, `Library Management System`, `Marmara Cyber Website`) and GitHub contribution graph card / Proje detay sayfaları ve GitHub aktivite grafiği kartı eklendi |
| **v1.0.0** | 2026-08-28 | Initial release of personal portfolio website with Vanilla HTML5, CSS3 (Glassmorphism/Cyberpunk), and interactive Canvas starfield / Saf HTML5, CSS3 (Glassmorphism/Cyberpunk) ve etkileşimli Canvas yıldız arka planıyla kişisel portfolyo web sitesinin ilk sürümü oluşturuldu |

---

## 👨‍💻 Author / Geliştirici

**Mehmet Burak Menteşe** — Computer Engineering Student at Marmara University  
- 🌐 Website: [mburakmentese.dev](https://mburakmentese.dev)  
- 💼 LinkedIn: [linkedin.com/in/mehmetburakmentese](https://www.linkedin.com/in/mehmetburakmentese/)  
- 🐙 GitHub: [github.com/BurakHINGE](https://github.com/BurakHINGE)  
- ✍️ Medium: [medium.com/@burakmentese16](https://medium.com/@burakmentese16)  
- 📧 Email: `burakmentese16@gmail.com`
