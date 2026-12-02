# 📊 Power BI | OneLake & SAP Data Hub

![Architecture](https://img.shields.io/badge/Architecture-Client--Side%20Zero--DB-117865?style=flat-square)
![Design](https://img.shields.io/badge/UI-Microsoft%20Fluent%202-0F6CBD?style=flat-square)
![SAP](https://img.shields.io/badge/Integration-SAP%20S%2F4HANA%20OData-F2C811?style=flat-square&logoColor=black)
![Governance](https://img.shields.io/badge/Privacy-KVKK%20%2F%20GDPR%20PII%20Masking-107C10?style=flat-square)
![Responsive](https://img.shields.io/badge/Device-Desktop%20%26%20Mobile%20Ready-242424?style=flat-square)

**Power BI | OneLake & SAP Data Hub**, herhangi bir sunucu kurulumu veya harici veritabanı gerektirmeden doğrudan tarayıcı üzerinde çalışan; **SAP S/4HANA OData**, **REST API** ve **çoklu Excel/CSV/JSON** kaynaklarını saniyeler içinde **Yıldız Şemasına (Star Schema)**, **Mühendislik OEE** ve **İK KVKK** raporlarına dönüştüren kurumsal bir veri modelleme stüdyosudur.

---

### 🎯 Neden Geliştirildi?
Kurumsal ekiplerde (Üretim Mühendisliği, Bakım, İnsan Kaynakları ve BI ekipleri) veriye ulaşmak ve modellemek genellikle üç büyük engele takılır:
1. **Kurulum ve Erişim Bariyeri:** Ağır masaüstü araçları veya karmaşık ETL sunucuları olmadan hızlı veri birleştirme ihtiyacı.
2. **Veri Gizliliği (KVKK / GDPR):** Personel ve müşteri verilerini dış sunuculara yüklemeden yerel ortamda analiz etme zorunluluğu.
3. **Domain Odaklı Hazır Metrik Eksikliği:** Mühendisler için OEE/MTBF/MTTR, İK ekipleri için Bradford Faktörü ve BI mimarları için Tabular Editor BPA / TMDL çıktılarının tek çatı altında bulunmaması.

---

### ✨ Öne Çıkan Özellikler

* **🔗 Çoklu Veri Kaynağı Birleştirme (`+ Yanına Ekle`):**
  * Birden fazla `.xlsx`, `.xls`, `.csv`, `.json` dosyasını veya canlı SAP OData / REST URL'lerini mevcut modelin üzerine yazmadan yan yana birleştirir.
  * Ortak anahtar sütunları (`MATNR`, `KUNNR`, `PERNR`, `AUFNR`, `EQUNR` vb.) otomatik algılayarak **Star Schema** ilişkilerini kurar.
* **⚙️ Mühendislik Lensi (SAP PM / PP & OEE):**
  * Ekipman ve iş emri verilerinden otomatik olarak **OEE** ($\text{Availability} \times \text{Performance} \times \text{Quality}$), **MTBF** ve **MTTR** metriklerini hesaplar.
* **👥 İK & People Analytics Lensi (SAP HCM & KVKK):**
  * Devamsızlık ve fazla mesai kayıtlarından **Bradford Faktörü** ($S^2 \times D$) ve işten ayrılma (Attrition) risk skorlarını çıkarır.
  * **Tek Tıkla KVKK / GDPR Maskeleme:** `TCKN`, `IBAN`, `Ad Soyad`, `E-posta` ve `Maaş` sütunlarını sunum ve analiz sırasında otomatik maskeler.
* **✅ Tabular Editor BPA & TMDL Git CI/CD:**
  * GitHub *TabularEditor/BestPracticeRules* standartlarına göre 5 otomatik model kalite kuralını denetler, tek tıkla düzeltir ve versiyon kontrolü için **`model.tmdl`** / **`model.bim`** çıktısı üretir.
* **📈 VertiPaq Telemetri & After Effects Akış Zaman Çizelgesi:**
  * Storage Engine (SE) / Formula Engine (FE) gecikme osiloskobunu, sütun bazlı RAM sıkıştırmasını ve SAP T-Code (`IW38`, `CO11N`, `PA30`, `VA01`, `SE16N`) yanıt sürelerini canlı izler.
* **🔐 Veritabanısız Yerel Kullanıcı Kasası (Web Crypto SHA-256 + `.pbikey`):**
  * Harici bir veritabanı olmadan tarayıcı içinde şifreli profil oluşturma, rol bazlı çalışma alanı seçimi ve taşınabilir `.pbikey` kimlik dosyası ile cihazlar arası hesap aktarımı sunar.

---

### 🚀 Hızlı Başlangıç (Kurulum Gerektirmez)

1. Bu depoyu klonlayın veya `index.html` dosyasını indirin:
   ```bash
   git clone https://github.com/DevExplorerLab/-Power-BI-OneLake-SAP-Data-Hub.git
