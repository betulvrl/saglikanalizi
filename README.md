# saglikanalizi
Boylamsal sağlık verilerinin keşifsel veri analizi, rapor ve kodları
# Sağlık Verilerimin Keşifsel Analizi (2015–2026)

2015–2026 yılları arasındaki kendi sağlık kayıtlarımı (hastane başvuruları, tanılar ve laboratuvar tahlilleri) Excel, R ve Python ile incelediğim bir veri analizi projesi.

## Neler yaptım?

- Veriyi çevrim içi sağlık kayıt portalından alıp Excel'de temizledim ve 3 tabloya ayırdım: ziyaretler, tanılar, laboratuvar tahlilleri.
- Hangi polikliniklere ve hangi şikayetlerle gittiğimi, başvuruların mevsime, haftanın gününe ve yıllara göre dağılımını inceledim.
- Ziyaret ve tanı tablolarını birleştirip birinci basamak ile hastane arasındaki farka baktım.
- Laboratuvar sonuçlarında referans dışı değerleri ve 6 temel parametrenin (HGB, MCV, WBC, PLT, AST, Kreatinin) yıllar içindeki seyrini inceledim.
- Aynı analizleri hem R'da hem Python'da yaptım.

## Öne çıkan bulgular

- 124 başvurunun %41,9'u Aile Hekimliği'ne yapılmış, başvurular kışın yoğunlaşıyor.
- Başvuruların %89,5'i hafta içi.
- 2020'de başvuru sayısı çok düşük (pandemi), 2025'te zirve yapıyor (sınav yılım).
- Sonbahardaki göz başvuruları hastalıktan değil, yıllık göz kontrolünden geliyor.
- 728 laboratuvar ölçümünün %8,4'ü referans dışı.
- Veride, "Normal" etiketli bazı ölçümlerin referans sınırlarıyla uyuşmadığını fark ettim. Raporda bunu ayrıca not ettim.

## Kullandığım araçlar

- **Excel:** veri temizleme ve ilk inceleme
- **R:** dplyr, ggplot2 (RStudio)
- **Python:** pandas, matplotlib (Jupyter Notebook)

## Dosyalar

| Dosya | Açıklama |
| --- | --- |
| `Saglik_Verileri_R_Analizi.pdf` | Analizlerin tamamını anlatan rapor |
| `analiz.ipynb` | Python ile yaptığım analizler |

## Not

Veri kişisel sağlık bilgisi içerdiği için bu repoda paylaşılmadı, bu yüzden kodlar bu haliyle çalıştırılamaz. Sonuçlar ve grafikler raporda ve notebook çıktılarında görülebilir.
