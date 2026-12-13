# 🌍 Jeopolitik Fay Hatları (Geopolitical Faultlines)

> **Dünya siyasetini yapısal bir mercekle okumak, aktif savaşları haritalandırmak, potansiyel parlama noktalarını (flashpoints) erken tespit etmek ve olası küresel/bölgesel sonuçları çok boyutlu senaryolarla modellemek için oluşturulmuş açık kaynaklı araştırma ve strateji deposu.**

[![Durum](https://img.shields.io/badge/Durum-Aktif%20Ara%C5%9Ft%C4%B1rma-brightgreen)](#)
[![Kapsam](https://img.shields.io/badge/Fay%20Hatlar%C4%B1-12%20B%C3%B6lge-blue)](data/fay-hatlari-izleme-matrisi.csv)
[![Metodoloji](https://img.shields.io/badge/Metodoloji-4%20Katmanl%C4%B1%20Analiz-orange)](#-amac%C4%B1m%C4%B1z-ve-okuma-metodolojisi)
[![Odak](https://img.shields.io/badge/Odak-K%C3%BCresel%20%26%20T%C3%BCrkiye-red)](#-t%C3%BCrkiye-a%C3%A7%C4%B1s%C4%B1ndan-okuma-%C3%A7er%C3%A7evesi)

---

## 🎯 Amacımız ve Okuma Metodolojisi

Günlük haber akışının gürültüsü, çoğu zaman olayların arkasındaki yapısal nedenleri gizler. Bu depo, uluslararası sistemdeki güç kaymalarını ve çatışma dinamiklerini dört temel katman üzerinden analiz etmeyi hedefler:

1. **Tarihsel ve Yapısal Kökler:** Etnik, mezhepsel, sınırsal ve kaynak temelli derin fay hatları.
2. **Aktörler ve Vekalet Ağları:** Sahadaki yerel güçler ile arkalarındaki bölgesel/küresel destekçilerin çıkar denklemi.
3. **Jeoekonomik Kaldıraçlar:** Deniz boğazları (*chokepoints*), enerji koridorları, kritik mineraller, yarı iletkenler ve tedarik zinciri darboğazları.
4. **Senaryo Modellemesi:** Düşük yoğunluklu uzama, tam ölçekli tırmanma ve diplomatik çözüm olasılıklarının küresel sisteme ve **Türkiye'ye** etkileri.

```mermaid
flowchart LR
    A[Tarihsel & Yapısal Kökler] --> B[Aktörler & Vekalet Ağları]
    B --> C[Jeoekonomik Kaldıraçlar]
    C --> D[Senaryo Modellemesi]
    D --> E[Küresel Sistem Etkisi]
    D --> F[Türkiye Stratejik Etkisi]
```

---

## 🗂️ Depo Mimarisi (Repository Structure)

```text
Jeopolitik-Fay-Hatlari/
├── README.md
├── CONTRIBUTING.md
├── docs/
│   ├── 01-aktif-savaslar/
│   │   ├── orta-dogu-iran-israil-gazze-lubnan.md
│   │   ├── kizildeniz-ve-yemen.md
│   │   ├── rusya-ukrayna-savasi.md
│   │   ├── sudan-ic-savasi.md
│   │   ├── myanmar-ic-savasi.md
│   │   └── sahel-ve-kongo-hatti.md
│   ├── 02-potansiyel-parlama-noktalari/
│   │   ├── tayvan-bogazi-ve-guney-cin-denizi.md
│   │   ├── kore-yarimadasi.md
│   │   ├── etiyopya-eritre-afrika-boynuzu.md
│   │   ├── pakistan-afganistan-kesmir-hatti.md
│   │   ├── arktik-ve-gronland-rekabeti.md
│   │   └── latin-amerika-venezuela-guyana.md
│   ├── 03-senaryo-matrisleri/
│   │   ├── kuresel-enerji-ve-bogazlar-krizi.md
│   │   ├── yariletken-ve-tedarik-zinciri-soku.md
│   │   └── turkiye-jeopolitik-etki-analizi.md
│   └── 04-metodoloji-ve-kavramlar/
│       ├── asimetrik-savas-ve-iha-doktrini.md
│       ├── silahlandirilmis-karsilikli-bagimlilik.md
│       └── deniz-bogazlari-chokepoints.md
└── data/
    └── fay-hatlari-izleme-matrisi.csv
```

---

## 🔥 Aktif Fay Hatları: Mevcut Savaşlar (2026 Görünümü)

Küresel ölçekte onlarca yerel çatışma sürerken, uluslararası sistemi ve küresel ekonomiyi doğrudan sarsan ana cepheler şunlardır:

| Fay Hattı / Cephe | Ana Taraflar | Çatışma Türü | Küresel ve Bölgesel Etki | Detaylı Analiz |
| --- | --- | --- | --- | --- |
| **Doğu Avrupa (Ukrayna)** | Rusya ↔ Ukrayna (Batı destekli) | Devletlerarası konvansiyonel ve yıpratma savaşı | Avrupa güvenlik mimarisinin çöküşü, tahıl/enerji koridorları, İHA ve elektronik harp doktrin dönüşümü. | [İncele →](docs/01-aktif-savaslar/rusya-ukrayna-savasi.md) |
| **Orta Doğu (İran–İsrail–Lübnan–Gazze)** | ABD & İsrail ↔ İran & Direniş Ekseni | Çok cepheli bölgesel savaş ve hava/füze düellosu | Hürmüz Boğazı riski, enerji fiyat şokları, Orta Doğu güç dengesinin yeniden çizilmesi. | [İncele →](docs/01-aktif-savaslar/orta-dogu-iran-israil-gazze-lubnan.md) |
| **Kızıldeniz ve Yemen** | Husiler (Ensarullah) ↔ Suudi Koalisyonu / ABD-İngiltere / STC | Vekalet savaşı ve asimetrik deniz ablukası | Bâbü'l-Mendeb Boğazı'nın tıkanması, Süveyş trafiğinin Ümit Burnu'na kayması, küresel navlun artışı. | [İncele →](docs/01-aktif-savaslar/kizildeniz-ve-yemen.md) |
| **Kuzeydoğu Afrika (Sudan)** | Sudan Silahlı Kuvvetleri (SAF) ↔ Hızlı Destek Kuvvetleri (RSF) | İç savaş ve dış aktörlerin kaynak/etki rekabeti | Dünyanın en büyük yerinden edilme ve kıtlık krizi, Kızıldeniz güvenliği ve altın kaynakları. | [İncele →](docs/01-aktif-savaslar/sudan-ic-savasi.md) |
| **Güneydoğu Asya (Myanmar)** | Askerî Cunta ↔ Etnik Silahlı Örgütler & Halk Savunma Güçleri | Çok parçalı iç savaş | Çin ve Hindistan sınır güvenliği, nadir toprak elementleri tedariki ve bölgesel mülteci akını. | [İncele →](docs/01-aktif-savaslar/myanmar-ic-savasi.md) |
| **Sahra Altı Afrika (Sahel & Kongo)** | Mali/Burkina Faso/Nijer Cuntaları, JNIM, IŞİD, M23 | Asimetrik isyan, kaynak ve nüfuz savaşı | Batı etkisinin çekilmesi, Rusya'nın Afrika kolordusu varlığı, kobalt/uranyum tedariki ve Avrupa'ya göç baskısı. | [İncele →](docs/01-aktif-savaslar/sahel-ve-kongo-hatti.md) |

---

## ⚠️ Potansiyel Parlama Noktaları (Nerede Savaş Çıkabilir?)

Henüz tam ölçekli bir savaşa dönüşmemiş ancak yanlış bir hesaplama veya tetikleyici olayla küresel kriz yaratabilecek yüksek riskli bölgeler ve olası sonuçları:

### 1. [Tayvan Boğazı ve Güney Çin Denizi](docs/02-potansiyel-parlama-noktalari/tayvan-bogazi-ve-guney-cin-denizi.md)
* **Gerilim Kaynağı:** Pekin'in Tayvan üzerindeki egemenlik iddiası, ABD'nin savunma taahhütleri ve Güney Çin Denizi'nde Filipinler ile yaşanan deniz sürtüşmeleri.
* **Çıkarsa Ne Olur? (Senaryo Analizi):**
  * *Kısa Vade:* Küresel gelişmiş yarı iletken (çip) üretiminin %60'tan fazlası ve dünya deniz ticaretinin üçte biri durma noktasına gelir.
  * *Orta/Uzun Vade:* ABD, Japonya, Avustralya ve Filipinler'in dahil olduğu büyük güç çatışması riski; 1929 Buhranı'nı aşan küresel tedarik ve finans çöküşü.

### 2. [Afrika Boynuzu (Etiyopya – Eritre – Somali Hattı)](docs/02-potansiyel-parlama-noktalari/etiyopya-eritre-afrika-boynuzu.md)
* **Gerilim Kaynağı:** Denize kıyısı olmayan Etiyopya'nın Kızıldeniz'e erişim arayışı, Somaliland ile liman anlaşması ve Tigray sonrası Eritre ile artan askerî yığınak.
* **Çıkarsa Ne Olur? (Senaryo Analizi):**
  * *Kısa Vade:* Sudan iç savaşıyla birleşerek tüm Doğu Afrika'yı saran bölgesel bir yangına dönüşür.
  * *Orta/Uzun Vade:* Bâbü'l-Mendeb'in Afrika yakası tamamen istikrarsızlaşır; Türkiye'nin Somali'deki askerî üssü ve enerji/uzay projeleri doğrudan güvenlik riskiyle karşılaşır.

### 3. [Güney Asya (Pakistan – Afganistan ve Keşmir Hattı)](docs/02-potansiyel-parlama-noktalari/pakistan-afganistan-kesmir-hatti.md)
* **Gerilim Kaynağı:** Afganistan topraklarındaki TTP örgütü nedeniyle Pakistan-Taliban sınır çatışmaları ve nükleer güçler Hindistan ile Pakistan arasındaki kırılgan ateşkes.
* **Çıkarsa Ne Olur? (Senaryo Analizi):**
  * *Kısa Vade:* Orta Asya – Güney Asya ticaret ve enerji hatları (TAPI vb.) rafa kalkar.
  * *Orta/Uzun Vade:* Hindistan-Pakistan hattında bir tırmanma durumunda nükleer caydırıcılık eşiğinin test edilmesi ve küresel gıda/iklim zincirini etkileyecek bölgesel yıkım.

### 4. [Kore Yarımadası](docs/02-potansiyel-parlama-noktalari/kore-yarimadasi.md)
* **Gerilim Kaynağı:** Kuzey Kore'nin nükleer ve kıtalararası balistik füze doktrinini sertleştirmesi, Rusya ile askerî teknoloji ortaklığı ve Güney Kore-ABD tatbikatları.
* **Çıkarsa Ne Olur? (Senaryo Analizi):**
  * *Kısa Vade:* Seul ve Tokyo'nun füze tehdidi altına girmesi, Doğu Asya finans piyasalarının kilitlenmesi.
  * *Orta/Uzun Vade:* Japonya ve Güney Kore'nin kendi nükleer silahlanma programlarını başlatması ve Asya-Pasifik'te nükleer silahlanmanın yayılması.

### 5. [Arktik Bölgesi ve Grönland Rekabeti](docs/02-potansiyel-parlama-noktalari/arktik-ve-gronland-rekabeti.md)
* **Gerilim Kaynağı:** Buzulların erimesiyle açılan yeni Kuzey Deniz Rotası, nadir toprak elementleri ve ABD–Rusya–Çin arasındaki egemenlik/üs rekabeti.
* **Çıkarsa Ne Olur? (Senaryo Analizi):**
  * *Kısa Vade:* Transatlantik ittifak içi diplomatik krizler ve askerî tatbikatların artması.
  * *Orta/Uzun Vade:* Süveyş ve Panama kanallarına alternatif olacak Arktik ticaret yolunun silahlandırılması.

### 6. [Latin Amerika (Venezuela – Guyana / Essequibo Hattı)](docs/02-potansiyel-parlama-noktalari/latin-amerika-venezuela-guyana.md)
* **Gerilim Kaynağı:** Venezuela'nın Guyana kontrolündeki petrol zengini Essequibo bölgesi üzerindeki tarihsel egemenlik iddiası ve açık deniz enerji blokları üzerindeki rekabet.
* **Çıkarsa Ne Olur? (Senaryo Analizi):**
  * *Kısa Vade:* Karayipler ve Güney Amerika'da enerji üretimi kesintiye uğrar; ABD ve Brezilya'nın doğrudan güvenlik müdahalesi gündeme gelir.
  * *Orta/Uzun Vade:* Batı Yarımküre'de yeni nesil enerji güvenliği krizi ve büyük güçlerin Latin Amerika'da yeniden konuşlanması.

---

## 📊 Senaryo Matrisleri ve Kavramsal Çerçeve

### Senaryo Matrisleri
* [Küresel Enerji ve Boğazlar Krizi](docs/03-senaryo-matrisleri/kuresel-enerji-ve-bogazlar-krizi.md) — Çoklu boğaz tıkanıklığı, petrol/LNG fiyat şokları ve alternatif enerji koridorları.
* [Yarı İletken ve Tedarik Zinciri Şoku](docs/03-senaryo-matrisleri/yariletken-ve-tedarik-zinciri-soku.md) — Tayvan, kritik mineraller ve sanayi üretiminde zincirleme kesinti modellemesi.
* [Türkiye Jeopolitik Etki Analizi](docs/03-senaryo-matrisleri/turkiye-jeopolitik-etki-analizi.md) — Tüm fay hatlarının Türkiye'nin güvenlik, ekonomi, enerji ve savunma sanayii eksenlerine konsolide etkisi.

### Metodoloji ve Kavramlar
* [Asimetrik Savaş ve İHA Doktrini](docs/04-metodoloji-ve-kavramlar/asimetrik-savas-ve-iha-doktrini.md) — Düşük maliyetli insansız sistemlerin, sürü teknolojilerinin ve elektronik harbin savaş ekonomisini dönüştürmesi.
* [Silahlandırılmış Karşılıklı Bağımlılık (Weaponized Interdependence)](docs/04-metodoloji-ve-kavramlar/silahlandirilmis-karsilikli-bagimlilik.md) — Finansal ağlar, yaptırımlar, teknoloji ihracat kontrolleri ve tedarik darboğazlarının jeopolitik silaha dönüşmesi.
* [Deniz Boğazları (Chokepoints)](docs/04-metodoloji-ve-kavramlar/deniz-bogazlari-chokepoints.md) — Küresel deniz ticaretinin stratejik düğüm noktaları ve alternatif kara/kutup koridorları.

### Veri Seti
* [Fay Hatları İzleme Matrisi (`data/fay-hatlari-izleme-matrisi.csv`)](data/fay-hatlari-izleme-matrisi.csv) — Tüm aktif savaşların ve parlama noktalarının risk skoru, aktörleri, kritik boğazları ve Türkiye etki düzeylerini içeren yapılandırılmış veri tablosu.

---

## 🧭 Kilit Deniz Boğazları (Chokepoints) Matrisi

Dünya siyasetinde savaşların ekonomik etkisini belirleyen ana unsur, çatışmanın şu küresel darboğazlara olan mesafesidir:

| Boğaz / Kanal | Kontrol / Risk Bölgesi | Geçen Küresel Hacim | Kapanma Senaryosunun İlk Etkisi |
| --- | --- | --- | --- |
| **Hürmüz Boğazı** | İran – Umman – BAE | Dünya deniz yolu petrolünün ~%20'si | Petrol fiyatlarında ani sıçrama, küresel enflasyon dalgası. |
| **Bâbü'l-Mendeb** | Yemen (Husiler) – Cibuti – Eritre | Küresel konteyner ticaretinin ~%12'si | Avrupa-Asya tedarik zincirinde 2 haftalık gecikme ve navlun krizi. |
| **Malakka Boğazı** | Endonezya – Malezya – Singapur | Çin ve Doğu Asya enerji ithalatının ~%80'i | Çin ekonomisinin enerji boğulması ve Asya üretim durması. |
| **Tayvan Boğazı** | Çin – Tayvan | Küresel konteyner filosunun ~%50'si & ileri çipler | Teknoloji, otomotiv ve savunma sanayiinde çip kıtlığı. |
| **Türk Boğazları** | Türkiye | Karadeniz tahıl ve enerji ihracatı | Küresel gıda fiyatları ve Avrasya enerji transitinde kesinti. |

---

## 🇹🇷 Türkiye Açısından Okuma Çerçevesi

Bu depodaki tüm analizlerin sonunda **"Bu fay hattındaki kırılma Türkiye'yi nasıl etkiler?"** sorusuna üç eksende yanıt aranır:

1. **Tedarik ve Koridor Etkisi:** Deniz yolları tıkandıkça *Orta Koridor* ve *Kalkınma Yolu* gibi kara/demir yolu alternatiflerinin stratejik değer kazanması.
2. **Savunma Sanayii ve Doktrin:** Asimetrik savaş, sürü İHA'lar, hava savunma katmanları ve elektronik harp sistemlerinin sahadaki gerçek test sonuçları.
3. **Denge Diplomasisi:** NATO üyeliği, Rusya/İran ile komşuluk ilişkileri ve Körfez/Afrika açılımları arasındaki çok eksenli manevra alanı.

---

## 🤝 Katkı ve Analiz Standardı

Depoya yeni bir fay hattı dosyası veya senaryo analizi eklenirken şu ilkelere uyulur (detaylar için [CONTRIBUTING.md](CONTRIBUTING.md)):

* **Durum Etiketi:** Her dosya `[AKTİF SAVAŞ]`, `[DONMUŞ ÇATIŞMA]` veya `[YÜKSEK RİSKLİ PARLAMA NOKTASI]` etiketiyle sınıflandırılır.
* **Veri ve Kaynak Disiplini:** ACLED, UCDP, International Crisis Group (ICG), SIPRI ve açık kaynak istihbarat (OSINT) verileri esas alınır.
* **Nesnel Dil:** Olaylar ideolojik veya duygusal sıfatlarla değil; aktörlerin kapasiteleri, çıkarları ve sahadaki somut sonuçları üzerinden modellenir.

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>Jeopolitik Fay Hatlari — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/Jeopolitik-Fay-Hatlari#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/Jeopolitik-Fay-Hatlari#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
