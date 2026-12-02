<div align="center">

# 📊 Power BI | OneLake & SAP Data Hub

**Veritabanı Gerektirmeyen, %100 Tarayıcı Tabanlı Kurumsal Veri Modelleme, SAP OData Entegrasyon ve Performans Telemetri Stüdyosu**

[![Live Demo](https://img.shields.io/badge/🚀_Canlı_Demo-GitHub_Pages-117865?style=for-the-badge)](https://devexplorerlab.github.io/-Power-BI-OneLake-SAP-Data-Hub/)
[![GitHub Stars](https://img.shields.io/github/stars/DevExplorerLab/-Power-BI-OneLake-SAP-Data-Hub?style=for-the-badge&color=F2C811)](https://github.com/DevExplorerLab/-Power-BI-OneLake-SAP-Data-Hub/stargazers)
[![Architecture](https://img.shields.io/badge/Mimari-Client--Side_Zero--DB-0F6CBD?style=for-the-badge)](#)
[![Privacy](https://img.shields.io/badge/Güvenlik-KVKK_%2F_GDPR_PII_Maske-107C10?style=for-the-badge)](#)

<br/>

<img src="02_LinkedIn_Tekli_Gonderi_1200x628.png" alt="Power BI OneLake & SAP Data Hub Banner" width="100%" />

</div>

---

### 🎯 Proje Hakkında
**Power BI | OneLake & SAP Data Hub**, herhangi bir sunucu kurulumu veya harici veritabanı gerektirmeden doğrudan tarayıcı üzerinde çalışan; **SAP S/4HANA OData**, **REST API** ve **çoklu Excel/CSV/JSON** kaynaklarını saniyeler içinde **Yıldız Şemasına (Star Schema)**, **Mühendislik OEE** ve **İK KVKK** raporlarına dönüştüren yeni nesil bir BI çalışma alanıdır.

---

### 📸 Ekran Görüntüleri & Modül Vitrini

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="04_Carousel_Slayt2_StarSchema_1080x1350.png" alt="Star Schema ve SAP ER Modeler" width="100%" />
      <br />
      <b>1. OneLake Hub & Otomatik Yıldız Şeması (Star Schema)</b>
      <br />
      <sub>Çoklu Excel/CSV ve SAP OData tablolarını ortak anahtarlardan otomatik birleştirir.</sub>
    </td>
    <td align="center" width="50%">
      <img src="05_Carousel_Slayt3_Muhendislik_OEE_1080x1350.png" alt="Mühendislik OEE MTBF MTTR Paneli" width="100%" />
      <br />
      <b>2. Mühendislik Lensi (SAP PM / PP & OEE)</b>
      <br />
      <sub>Availability × Performance × Quality, MTBF ve MTTR metriklerini anında hesaplar.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="06_Carousel_Slayt4_IK_KVKK_1080x1350.png" alt="İK People Analytics ve KVKK Maskeleme" width="100%" />
      <br />
      <b>3. İK Lensi (SAP HCM & Tek Tıkla KVKK Maskeleme)</b>
      <br />
      <sub>Bradford Faktörü (S² × D) analizi ve TCKN/IBAN/Maaş PII gizleme kalkanı.</sub>
    </td>
    <td align="center" width="50%">
      <img src="07_Carousel_Slayt5_BPA_CTA_1080x1350.png" alt="Tabular Editor BPA ve TMDL Git CI/CD" width="100%" />
      <br />
      <b>4. Tabular Editor BPA & TMDL Git Çıktısı</b>
      <br />
      <sub>5 otomatik model kalite kuralı, tek tıkla düzeltme ve model.tmdl / model.bim ihracı.</sub>
    </td>
  </tr>
</table>

---

### 🧠 Sistem Mimarisi ve Veri Akışı

```mermaid
flowchart LR
    A[📂 Çoklu Excel / CSV / JSON] --> D{⚡ Client-Side Ingestion & Join Motoru}
    B[🔗 SAP S/4HANA OData / REST API] --> D
    C[📋 Ham Veri / SE16N Yapıştır] --> D

    D --> E[🌟 Otomatik Star Schema<br/>Fact & Dimension İlişkileri]
    D --> F[🛡️ KVKK / GDPR<br/>Otomatik PII Maskeleme]

    E --> G[⚙️ Mühendislik Lensi<br/>OEE · MTBF · MTTR]
    E --> H[👥 İK Lensi<br/>Bradford Faktörü · Attrition]
    E --> I[✅ Tabular Editor BPA<br/>model.tmdl & model.bim]
    E --> J[📈 VertiPaq Telemetri<br/>SE/FE Osiloskop & AE Akışı]
```

---

### ✨ Öne Çıkan Özellikler

* **🔗 Çoklu Veri Kaynağı Birleştirme (`+ Yanına Ekle`):**
  * Birden fazla `.xlsx`, `.xls`, `.csv`, `.json` dosyasını veya canlı SAP OData / REST URL'lerini mevcut modelin üzerine yazmadan yan yana ekler ve sekmeler halinde yönetir.
  * Ortak anahtar sütunları (`MATNR`, `KUNNR`, `PERNR`, `AUFNR`, `EQUNR` vb.) otomatik algılayarak **Star Schema** ilişkilerini kurar.
* **⚙️ Mühendislik Lensi (SAP PM / PP & OEE):**
  * Ekipman ve iş emri verilerinden otomatik olarak **OEE** ($\text{Availability} \times \text{Performance} \times \text{Quality}$), **MTBF** ve **MTTR** metriklerini hesaplar.
* **👥 İK & People Analytics Lensi (SAP HCM & KVKK):**
  * Devamsızlık ve fazla mesai kayıtlarından **Bradford Faktörü** ($S^2 \times D$) ve işten ayrılma (Attrition) risk skorlarını çıkarır.
  * **Tek Tıkla KVKK / GDPR Maskeleme:** `TCKN`, `IBAN`, `Ad Soyad`, `E-posta` ve `Maaş` sütunlarını sunum sırasında otomatik gizler.
* **✅ Tabular Editor BPA & TMDL Git CI/CD:**
  * GitHub *TabularEditor/BestPracticeRules* standartlarına göre 5 otomatik model kalite kuralını denetler, tek tıkla düzeltir ve versiyon kontrolü için **`model.tmdl`** / **`model.bim`** çıktısı üretir.
* **🔐 Veritabanısız Yerel Kullanıcı Kasası (Web Crypto SHA-256 + `.pbikey`):**
  * Harici bir veritabanı olmadan tarayıcı içinde şifreli profil oluşturma, rol bazlı çalışma alanı seçimi ve taşınabilir `.pbikey` kimlik dosyası ile cihazlar arası hesap aktarımı sunar.
* **📱 Tam Responsive (PC & Mobil Uyumlu):**
  * Masaüstünde sabit Fluent 2 gezinme rayı, mobil telefonlarda kaydırmalı şablon karuseli ve dokunmatik Yıldız Şeması tuvali sunar.

---

### 🚀 Kurulum ve Kullanım

1. Depoyu klonlayın veya `index.html` dosyasını indirin:
   ```bash
   git clone https://github.com/DevExplorerLab/-Power-BI-OneLake-SAP-Data-Hub.git
   ```
2. `index.html` dosyasını doğrudan tarayıcıda açın — **hiçbir sunucu veya veritabanı kurulumu gerekmez.**
3. **Canlı Web Erişimi (GitHub Pages):**
   * GitHub deponuzda **Settings → Pages → Build and deployment → Source: `Deploy from a branch` (`main` / `/root`)** seçerek uygulamayı saniyeler içinde yayınlayabilirsiniz:
   * 👉 `https://devexplorerlab.github.io/-Power-BI-OneLake-SAP-Data-Hub/`

---

### 🛡️ Veri Gizliliği ve Güvenlik
Tüm dosya ayrıştırma (SheetJS), Yıldız Şeması modelleme, KVKK maskeleme ve SHA-256 kimlik işlemleri **%100 istemci tarafında (tarayıcı belleğinde)** çalışır. Hiçbir kurumsal dosyanız harici bir sunucuya gönderilmez.
