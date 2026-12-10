# crag-adaptive-context-selection
Adaptive Context Selection in RAG Systems across Query Complexity (CRAG Benchmark)

# RAG Sistemlerinde Sorgu Karmaşıklığına Göre Uyarlamalı Bağlam Seçiminin Doğruluk ve Kaynak Tüketimi Analizi

Bu depo, **CRAG (Task 1)** kıyaslamasının sekiz sorgu karmaşıklığı kategorisinde ($N=160$ Dev, $N=788$ Test; toplam 7.092 test değerlendirmesi) sabit ve uyarlamalı bağlam seçimi stratejilerini karşılaştıran çalışmanın tüm deney kodlarını, seçilen soru kimliklerini, istatistiksel analiz tablolarını ve kör insan değerlendirme verilerini içermektedir.

## Yazarlar
- **Mehmet Ali Yurtsever** (İstanbul Gedik Üniversitesi, Yapay Zekâ Mühendisliği)
- **Dr. Öğr. Üyesi Başak Buluz Kömeçoğlu** (İstanbul Gedik Üniversitesi, Bilgisayar Mühendisliği)

## Deney Kurulumu
- **Veri Kümesi:** [CRAG – Comprehensive RAG Benchmark (Task 1 Dev v4)](https://github.com/facebookresearch/CRAG) (2.706 sorudan katmanlı örnekleme, `seed=42`)
- **Gömme & Vektör Deposu:** `BAAI/bge-small-en-v1.5` + `ChromaDB` (150 kelime parçalama, 30 kelime örtüşme, $K=20$ aday havuzu)
- **Üretici & Bağımsız Hakem:** `gpt-4o-mini` (`temperature=0.0`) & `gpt-4o` (LLM-as-a-Judge)
- **İnsan–Hakem Uyumu:** $N=100$ kör (*blind*) değerlendirme — %88,0 tam uyum, Cohen's $\kappa = 0,82$

## Depo Yapısı
- `notebooks/LLM_Final_v2.ipynb`: Parçalama, ChromaDB getirimi, Dev kalibrasyonu, LLM üretimi/hakem değerlendirmesi, istatistiksel testler (Cochran's Q, McNemar+Holm, Friedman, Wilcoxon+Holm, Bootstrap GA), Router deneyi ve 300 DPI grafik üretimi.
- `data/secilen_soru_kimlikleri_dev_test.csv`: Katmanlı örnekleme ile ayrılan 160 Dev ve 788 Test sorusunun kimlikleri.
- `data/manuel_kontrol_100_ornek.xlsx`: 100 örneklik kör insan değerlendirmesi ve `gpt-4o` hakem etiketleri.
- `data/parcalama_ve_havuz_istatistikleri.json`: Parçalama ve aday havuzu özet istatistikleri.
- `results/`: Ham deney çıktıları (`v2_nihai_deney_sonuclari.csv`), kalibrasyon ızgarası, istatistiksel test tabloları ve istem şablonları (`prompt_sablonlari_appendix.txt`).
- `figures/`: Makalede yer alan 300 DPI yayın grafikleri (`sekil1`–`sekil4`).

## Çalıştırma
1. `notebooks/LLM_Final_v2.ipynb` dosyasını Google Colab'de açın (Hücre 1–2 için T4 GPU önerilir).
2. Resmi CRAG veri kümesini indirin (betik mevcut dosya yoksa otomatik indirir).
3. OpenAI API anahtarınızı Colab Secrets (`OPENAI_API_KEY`) olarak tanımlayın ve hücreleri sırasıyla çalıştırın.
