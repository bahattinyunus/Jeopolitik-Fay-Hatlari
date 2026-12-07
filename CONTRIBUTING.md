# 🤝 Katkı Rehberi ve Analiz Standardı (Contributing Guide)

**Jeopolitik Fay Hatları** deposuna yeni bir bölge analizi, senaryo matrisi veya veri güncellemesi eklerken aşağıdaki yapısal standartlara uyulması beklenir.

---

## 1. Durum Etiketleri

Her çatışma veya parlama noktası dosyası başlığında aşağıdaki etiketlerden en az birini taşımalıdır:

* `[AKTİF SAVAŞ]` — Düzenli veya asimetrik yüksek yoğunluklu sıcak çatışmanın sürdüğü cepheler.
* `[DONMUŞ ÇATIŞMA]` — Ateşkes veya fiili statüko altında olan ancak barış antlaşması bulunmayan hatlar.
* `[YÜKSEK RİSKLİ PARLAMA NOKTASI]` — Kısa veya orta vadede sıcak çatışmaya dönüşme potansiyeli yüksek gerilim bölgeleri.

---

## 2. Zorunlu Analiz Şablonu

Yeni bir fay hattı dosyası oluştururken aşağıdaki 6 bölümlü şablonu kullanın:

```markdown
# `[DURUM ETİKETİ]` Bölge / Fay Hattı Adı

| Özellik | Değer |
| --- | --- |
| **Durum Etiketi** | `[AKTİF SAVAŞ]` / `[YÜKSEK RİSKLİ PARLAMA NOKTASI]` |
| **Risk / Tırmanma Düzeyi** | X / 5 |
| **Kilit Boğaz / Darboğaz** | ... |
| **Ana Aktörler** | ... |
| **Referans Çerçevesi** | ACLED, UCDP, ICG, SIPRI, OSINT |
| **Son Güncelleme** | YYYY |

## 1. Tarihsel ve Yapısal Kökler
## 2. Aktörler, Vekalet Ağları ve Güç Dengesi
## 3. Jeoekonomik Kaldıraçlar
## 4. Senaryo Modellemesi (Baz / Tırmanma / Diplomatik Çözüm)
## 5. Türkiye Açısından Etki Analizi (Tedarik & Koridor / Savunma & Doktrin / Denge Diplomasisi)
## 6. İzleme Göstergeleri (Erken Uyarı Sinyalleri)
```

---

## 3. Veri ve Dil Disiplini

1. **Nesnel ve Analitik Üslup:** İdeolojik sıfatlar, hamaset veya tek taraflı propaganda dili kullanılmaz. Aktörlerin kapasiteleri, çıkarları ve sahadaki somut kısıtları esas alınır.
2. **Güvenilir Referanslar:** İddialar ve göstergeler ACLED, UCDP, International Crisis Group (ICG), SIPRI, CSIS, IISS, EIA, IMF PortWatch ve doğrulanabilir açık kaynak istihbarat (OSINT) çerçevelerine dayandırılır.
3. **Veri Matrisi Senkronizasyonu:** Yeni bir fay hattı dosyası eklendiğinde veya bir bölgenin risk skoru güncellendiğinde `data/fay-hatlari-izleme-matrisi.csv` dosyası ve `README.md` bağlantıları da eşzamanlı olarak güncellenmelidir.

---

## 4. Pull Request Süreci

1. Depoyu fork'layın ve açıklayıcı bir dal (*branch*) oluşturun (ör. `analiz/balkanlar-fay-hatti`).
2. Analiz dosyasını ilgili klasöre (`docs/01-aktif-savaslar/` veya `docs/02-potansiyel-parlama-noktalari/`) ekleyin.
3. `data/fay-hatlari-izleme-matrisi.csv` ve `README.md` güncellemelerini yapın.
4. Değişiklik özetini ve kaynak çerçevesini belirterek Pull Request açın.
