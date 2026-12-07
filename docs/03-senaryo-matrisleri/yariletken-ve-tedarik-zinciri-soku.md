# 🔌 Senaryo Matrisi: Yarı İletken ve Kritik Tedarik Zinciri Şoku

> **Kapsam:** Tayvan Boğazı, Kore Yarımadası, Myanmar (nadir topraklar) ve Kongo/Sahel (kobalt/uranyum) fay hatlarındaki kırılmaların küresel yarı iletken, yapay zekâ, otomotiv ve savunma sanayii tedarik zincirine etkilerini modeller.

---

## 1. Yarı İletken Değer Zincirindeki Tekil Hata Noktaları (Single Points of Failure)

Modern yarı iletken tedarik zinciri, insanlık tarihinin en karmaşık ve coğrafi olarak en kırılgan üretim ağıdır. Hiçbir ülke (ABD veya Çin dahil) bu zinciri tek başına uçtan uca üretememektedir:

| Üretim Katmanı | Hakim Coğrafya / Şirketler | Yoğunlaşma Oranı | Bağlı Fay Hattı |
| --- | --- | --- | --- |
| **Çip Tasarım Yazılımları (EDA) & IP** | ABD (Synopsys, Cadence), İngiltere (ARM) | >%85 | ABD–Çin Teknoloji Savaşı |
| **Aşırı Ultraviyole Litografi (EUV)** | Hollanda (ASML) & Alman Optik (Zeiss) | %100 (Tekel) | Transatlantik İhracat Kontrolleri |
| **İleri Düğüm Üretim (<7nm Foundry)** | Tayvan (TSMC), Güney Kore (Samsung) | >%90 | Tayvan Boğazı & Kore Yarımadası |
| **Yüksek Bant Genişlikli Bellek (HBM/DRAM)** | Güney Kore (SK Hynix, Samsung), ABD (Micron) | >%85 | Kore Yarımadası |
| **Montaj, Test ve Paketleme (OSAT)** | Tayvan, Çin, Malezya | >%75 | Güney Çin Denizi |
| **Kritik Mineraller (Galyum, Germanyum, Ağır REE, Kobalt)** | Çin (işleme %70–90), Myanmar, DRC | %70–95 | Myanmar, Kongo, Çin İhracat Kısıtları |

---

## 2. Şok Senaryoları Matrisi

| Senaryo | Kapsam ve Süre | İlk 30 Gün Etkisi | 3–12 Ay Etkisi | En Çok Etkilenen Sektörler |
| --- | --- | --- | --- | --- |
| **Senaryo A: Kritik Mineral ve İhracat Kontrolü Savaşı (Mevcut Trend)** | Çin'in galyum, germanyum, grafit ve nadir toprak ihracatına lisans/kısıt getirmesi; ABD'nin ileri çip/ekipman yasağını genişletmesi | Hammadde fiyatlarında %30–100 artış, stoklama yarışı | Paralel (Batı vs. Çin) iki ayrı teknoloji ekosisteminin kalıcılaşması | Savunma elektroniği (radar/AESA), EV bataryaları, güneş panelleri |
| **Senaryo B: Tayvan Boğazı Karantinası / Kısmi Abluka** | 2–6 ay süren deniz/hava denetimi, TSMC sevkiyatlarında ciddi gecikme | Apple, Nvidia, AMD ve otomotiv üreticilerinde üretim kesintisi; teknoloji hisselerinde sert satış | Küresel akıllı telefon, sunucu ve araç üretiminde %20–40 düşüş; ikinci el donanım krizi | Yapay zekâ veri merkezleri, tüketici elektroniği, otomotiv |
| **Senaryo C: Tayvan veya Güney Kore'de Kinetik Savaş** | Üretim tesislerinin elektrik/su kesintisi veya fiziksel hasarla durması | Küresel finans piyasalarında çöküş, acil ulusal savunma üretim yasalarının devreye girmesi | Yeni fabrikaların (ABD/Japonya/AB) devreye alınması 3–5 yıl sürer; küresel GSYH'de %5–10 daralma | Tüm modern sanayi, bankacılık donanımı, telekomünikasyon, tıbbi cihazlar |

---

## 3. Tedarik Zinciri Yeniden Yapılanması: "Just-in-Time"dan "Just-in-Case"e

Küresel aktörler tekil hata noktalarını azaltmak için trilyon dolarlık sanayi politikalarına geçmiştir:
* **ABD (CHIPS and Science Act):** Arizona ve Ohio'da ileri düğüm tesisleri (TSMC, Intel, Samsung) ancak paketleme ve kimyasal tedarikte Asya bağımlılığı hâlâ yüksektir.
* **Avrupa Birliği (EU Chips Act):** Almanya'da (Dresden) otomotiv/endüstriyel çip yatırımları ve kritik hammadde yasası.
* **Çin (Yerlileşme Hamlesi):** Olgun düğümlerde (*legacy chips*, 28nm ve üstü) küresel pazarın baskın tedarikçisi haline gelme ve kendi litografi ekosistemini kurma çabası.

---

## 4. Türkiye İçin Stratejik Etkiler ve Öncelikler

1. **Otomotiv ve Beyaz Eşya İhracatı:** Türkiye'nin Avrupa'ya yönelik ana ihracat lokomotifleri olan otomotiv ve beyaz eşya, büyük ölçüde olgun düğüm (28nm–65nm) mikrodenetleyicilere bağımlıdır. Doğu Asya'daki bir şok, 2021 çip krizinden çok daha sert bir fabrika duruşuna yol açabilir.
2. **Savunma Sanayii Bağımsızlığı:** AESA radarlar (galyum nitrür — GaN), güdüm kitleri, elektro-optik sensörler ve İHA işlemcileri için yerli çip tasarımı ve kritik düğüm üretimi (TÜBİTAK BİLGEM, ASELSAN vb.) stratejik beka meselesidir.
3. **Nearshoring ve Maden İşleme Fırsatı:** Avrupa'nın Asya bağımlılığını azaltma arayışı, Türkiye'ye hem paketleme/montaj hem de Eskişehir Beylikova gibi **nadir toprak elementleri** ve bor/lityum işleme tesisleri üzerinden Batı tedarik zincirine yüksek katma değerli entegrasyon fırsatı sunmaktadır.
