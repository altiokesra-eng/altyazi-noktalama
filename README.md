# Altyazıya Noktalama Ekleme

Küçük harfli ve noktalamasız Türkçe metne **nokta, virgül ve soru işaretini** otomatik olarak geri koyan bir sistem. Otomatik konuşma tanıma (ASR) sistemlerinin ürettiği altyazılar çoğu zaman noktalama içermez; bu proje bu eksikliği gidermeyi amaçlar.

Gerçek ses kullanılmamıştır. Universal Dependencies (UD) Türkçe ağaç bankalarındaki metinlerin noktalaması silinerek kontrollü bir deney kurulmuş, model bu noktalamayı geri tahmin etmeyi öğrenmiştir.

- **Ders:** Doğal Dil İşleme, dönem projesi (Konu 17), Afyon Kocatepe Üniversitesi Bilgisayar Mühendisliği
- **Ekip:** Dilara Cebe, Büşra Arslan, Esra Altıok, Esra Karaduman
- **Öğretim üyesi:** Özkan Aslan

## Sonuçlar

| Yöntem | UD test genel F1 | UD test cümle sınırı F1 | TED test genel F1 |
| --- | --- | --- | --- |
| Ezber (en sık işaret) | 0,523 | 0,685 | — |
| CRF | 0,600 | 0,757 | — |
| BERTurk (UD ile eğitilmiş) | 0,750 | 0,856 | 0,644 |
| **XLM-RoBERTa large (UD + TED ile eğitilmiş, seçilen model)** | **0,774** | **0,877** | **0,710** |

Genel F1, üç işaretin (nokta, virgül, soru işareti) birlikte hesaplanan mikro F1 değeridir. Cümle sınırı F1, nokta ve soru işaretini tek sınıf sayar. Ayrıntılı sonuçlar, hata örnekleri ve sınırlılıklar proje raporundadır.

## Not defterleri

Bütün adımlar Google Colab not defterleriyle yapılmıştır. Not defterleri çıktılarıyla birlikte kaydedildiği için çalıştırmadan da sonuçlar görülebilir. Bağlantılar not defterini doğrudan Colab'da açar.

| Sıra | Not defteri | Ne yapar? | GPU |
| --- | --- | --- | --- |
| 1 | [01_veri_indirme](https://colab.research.google.com/github/altiokesra-eng/altyazi-noktalama/blob/main/01_veri_indirme.ipynb) | UD 2.19 Türkçe ağaç bankalarını (BOUN, IMST, Kenet, Penn, FrameNet) indirir, istatistiklerini çıkarır | Gerekmez |
| 2 | [02_veri_hazirlama](https://colab.research.google.com/github/altiokesra-eng/altyazi-noktalama/blob/main/02_veri_hazirlama.ipynb) | Noktalamayı siler, her kelimeye etiket verir (YOK, VİRGÜL, NOKTA, SORU), metni 64 kelimelik parçalara böler | Gerekmez |
| 3 | [03_basit_yontemler](https://colab.research.google.com/github/altiokesra-eng/altyazi-noktalama/blob/main/03_basit_yontemler.ipynb) | Basit karşılaştırma yöntemleri: Ezber ve CRF | Gerekmez |
| 4 | [04_berturk_egitimi](https://colab.research.google.com/github/altiokesra-eng/altyazi-noktalama/blob/main/04_berturk_egitimi.ipynb) | BERTurk modelini ince ayarlar | Gerekir |
| 5 | [05_test_ve_hata_analizi](https://colab.research.google.com/github/altiokesra-eng/altyazi-noktalama/blob/main/05_test_ve_hata_analizi.ipynb) | Test sonuçları, hazır bir Türkçe noktalama modeliyle karşılaştırma, BERTurk'ün hata analizi | İsteğe bağlı |
| 6 | [06_ted_verisi](https://colab.research.google.com/github/altiokesra-eng/altyazi-noktalama/blob/main/06_ted_verisi.ipynb) | TED2020 Türkçe konuşma metinlerini indirir ve aynı şekilde hazırlar | Gerekmez |
| 7 | [07_deneyler](https://colab.research.google.com/github/altiokesra-eng/altyazi-noktalama/blob/main/07_deneyler.ipynb) | Ek veri ve büyük model deneyleri (A, A2, B, C, D); en iyi modeli seçip kaydeder | Gerekir |
| 8 | [09_son_model_hata_analizi](https://colab.research.google.com/github/altiokesra-eng/altyazi-noktalama/blob/main/09_son_model_hata_analizi.ipynb) | Seçilen modelin (D) hata analizi | Gerekmez |
| 9 | [08_demo](https://colab.research.google.com/github/altiokesra-eng/altyazi-noktalama/blob/main/08_demo.ipynb) | Seçilen modelle Gradio web arayüzünü açar | Önerilir |

## Gereksinimler

- Bir Google hesabı ve **Google Colab**. Kütüphanelerin çoğu (PyTorch, Transformers, scikit-learn, pandas, matplotlib) Colab'da hazır gelir. Ek kütüphaneler not defterinin içinde kurulur: `sklearn-crfsuite` (03) ve `gradio` (08).
- **GPU:** 04 ve 07 için gereklidir. Deneyler L4 GPU ile yapılmıştır; en uzun deney (D) L4'te yaklaşık 23 dakika sürer. Arayüz için T4 GPU yeterlidir.
- **Google Drive'da en az 4 GB boş alan.** Veriler, modeller ve sonuçlar Drive'a kaydedilir; en büyük dosya yaklaşık 2,2 GB'lık XLM-RoBERTa large modelidir.

## Nasıl çalıştırılır?

1. Yukarıdaki tablodan sıradaki not defterini Colab'da açın.
2. GPU gereken not defterlerinde **Çalışma zamanı → Çalışma zamanı türünü değiştir** menüsünden bir GPU seçin.
3. **Çalışma zamanı → Tümünü çalıştır**'a basın ve Google Drive erişimine izin verin.
4. Not defterlerini tablodaki sırayla çalıştırın. Her not defteri bir öncekinin Drive'a kaydettiği dosyaları kullanır.

Not defterleri Drive'da şu klasörü kullanır (ilk not defteri oluşturur):

```
MyDrive/altyazi-noktalama/
├── veri/          UD ağaç bankaları, TED2020 ve hazırlanmış veri
├── modeller/      Eğitilmiş modeller (en_iyi_model: seçilen model)
├── tahminler/     Yöntemlerin test tahminleri
└── sonuclar/      Tablolar (csv) ve grafikler (png)
```

Rastgelelik tohumu sabittir (42). Yine de GPU hesaplamalarındaki küçük farklar yüzünden tekrar çalıştırıldığında sonuçlar 0,01 civarında değişebilir.

## Veri

Veri dosyaları lisans ve kullanım koşulları nedeniyle bu depoya **konmamıştır**; not defterleri onları resmî kaynaklarından indirir.

- **Universal Dependencies 2.19, Türkçe ağaç bankaları:** UD'nin GitHub depolarından indirilir ([universaldependencies.org](https://universaldependencies.org)). IMST CC BY-NC-SA 4.0, diğerleri CC BY-SA 4.0 lisanslıdır.
- **TED2020 (en–tr):** OPUS üzerinden indirilir ([indirme bağlantısı](https://object.pouta.csc.fi/OPUS-TED2020/v1/moses/en-tr.txt.zip)). TED'in kullanım koşullarına tabidir.

## Kullanılan modeller

- BERTurk: [dbmdz/bert-base-turkish-cased](https://huggingface.co/dbmdz/bert-base-turkish-cased)
- XLM-RoBERTa large: [FacebookAI/xlm-roberta-large](https://huggingface.co/FacebookAI/xlm-roberta-large)
- Karşılaştırma için hazır model: [uygarkurt/bert-restore-punctuation-turkish](https://huggingface.co/uygarkurt/bert-restore-punctuation-turkish)

Eğitilmiş modeller, GitHub'ın dosya boyutu sınırını aştığı için depoya konmamıştır; 04 ve 07 numaralı not defterleriyle yeniden eğitilebilir.

## Yapay zekâ kullanımı

Bu projedeki kodlar ve bu belge, ekip tarafından Anthropic'in Claude modeli yardımıyla hazırlanmıştır. Kullanımın ayrıntıları proje raporunun "Üretken Yapay Zekâ Kullanım Beyanı" bölümündedir.

## Lisans

Kodlar MIT lisansıyla paylaşılmıştır (bkz. [LICENSE](LICENSE)). Veri setleri ve modeller kendi lisanslarına tabidir.
