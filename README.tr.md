# TurkMedSTT: tıbbi kelimeleri bilen Türkçe konuşma tanıma

<p>
  <img src="https://github.com/yagmurtncr/turkmedstt/actions/workflows/ci.yml/badge.svg" alt="CI" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="Lisans: MIT" />
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white" alt="Python 3.9+" />
  <img src="https://img.shields.io/badge/Model-Whisper%20Large%20V3-EE4C2C?logo=pytorch&logoColor=white" alt="Whisper Large V3" />
  <a href="https://huggingface.co/turkmedstt"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-turkmedstt-FFD21E" alt="Hugging Face" /></a>
</p>

[English](README.md) · **Türkçe**

## Bu nedir?

Bir doktor Türkçe not dikte ettiğinde, genel konuşma tanıma modelleri ilaç adlarını ve tıbbi terimleri sık sık yanlış duyar. TurkMedSTT, OpenAI'ın Whisper Large V3 modeline önce Türkçeyi, sonra tıbbı öğretiyor ve sonucu gerçek kayıtlarla sınıyor:

- **Daha doğru Türkçe:** gündelik Türkçede temel modele göre yaklaşık **%35 daha az kelime hatası**.
- **Daha çok tıbbi terim:** zor tıbbi terimlerle dolu 516 gerçek kayıtta tıbbi model, her konuşmacıda terimlerin **6,5 ile 8,6 puan daha fazlasını** doğru yakalıyor.
- **Okunur çıktı:** küçük bir son işlemci büyük harf ve noktalama ekliyor, emin olduğu hataları düzeltiyor.
- **Açık:** modeller, veriler, bir demo ve bir sıralama tablosu [Hugging Face](https://huggingface.co/turkmedstt) üzerinde.

![TurkMedSTT nasıl çalışır](docs/images/how_it_works_tr.svg)

TurkMedSTT, Türkçe konuşma tanımayı hem genel hem tıbbi alanda inceleyen bir bitirme projesidir. Whisper Large V3 tabanlı iki model geliştirir, 20 açık konuşma tanıma modelini ortak bir değerlendirme protokolüyle karşılaştırır ve kelime/karakter hata oranlarının ötesinde, çıktının anlamı ve duygusal tonu ne kadar koruduğunu ölçen **AcoSemantic** değerlendirmesini uygular.

<details>
<summary>Ayrıntılı sistem mimarisi</summary>

![TurkMedSTT sistem mimarisi](docs/figures/diagram_system_architecture.png)

</details>

## Ekip

- Muhammed Kumcu — [@muhammedkumcu](https://github.com/muhammedkumcu)
- Nur Yağmur Tuncer — [@yagmurtncr](https://github.com/yagmurtncr)

Danışman: Doç. Dr. Ayşe Berna Altınel Girgin

## Ne üretildi?

- **M1 — Genel Türkçe model:** genel Türkçe verilerle LoRA ince ayarı
- **M2 — Tıbbi Türkçe model:** M1'in üzerine genel ve tıbbi verilerle ikinci aşama LoRA ince ayarı
- **medv3 veri seti:** 3.236 sentetik Türkçe tıbbi konuşma kaydı
- **Genel Türkçe karşılaştırma:** 20 model, 1.060 kayıt ve 21.200 model–kayıt sonucu
- **AcoSemantic değerlendirme:** çıktıda anlamın ve duygusal tonun korunmasını ölçen tamamlayıcı ölçütler
- **Okunabilirlik son işlemcisi:** konuşma tanımanın ardından büyük harf, noktalama ve emin olunan kelime düzeltmeleri uygulayan V1 Genel ve V2 Tıbbi modeller
- **Demo ve sıralama tablosu:** modelleri denemek ve sonuçları filtrelemek için Hugging Face Space uygulamaları

## Öne çıkan sonuçlar

320 kayıtlık bağımsız bir genel Türkçe testte M1, temel modele göre WER'i 0,1213'ten 0,0792'ye, CER'i 0,0546'dan 0,0226'ya indirdi: **WER'de %34,7**, **CER'de %58,6** göreli iyileşme. M2 bu genel dil kazanımlarını korudu.

| Model | WER ↓ | CER ↓ |
|---|---|---|
| M0 · Whisper Large V3 (temel) | 0,1213 | 0,0546 |
| M1 · Genel Türkçe | **0,0792** (−%34,7) | **0,0226** (−%58,6) |
| M2 · Genel + Tıbbi | 0,0795 | 0,0228 |

<sub>Bağımsız genel Türkçe test seti, n = 320 gerçek kayıt. Düşük olan daha iyidir.</sub>

![M0, M1 ve M2 için genel Türkçe WER ve CER](docs/figures/fig_general_turkish_clean.png)

![Doğru yakalanan tıbbi terimler](docs/images/medical_terms_tr.svg)

Eğitim cümlelerinden farklı 516 gerçek konuşma kaydından oluşan zor tıbbi terim testinde M2, üç konuşmacının tamamında temel modelden daha düşük WER üretti. Eşleştirilmiş bootstrap analizinde M0–M2 WER farkı 0,0203; %95 güven aralığı [0,0122, 0,0284], p < 0,0001.

![Gerçek konuşma tıbbi testi: M0, M1 ve M2 için WER ve tıbbi terim yakalama](docs/figures/fig_real_speech_m012.png)

<sub>Ayrı bir alan dışı gerçek konuşma testi (120 kayıt, 3 konuşmacı): M2 en düşük WER'i (0,085) ve en yüksek tıbbi terim yakalama oranını (0,933) verdi.</sub>

Ayrıntılı tablolar ve değerlendirme notları için [Sonuçlar](docs/RESULTS.md) sayfasına bakın.

## Yayınlar

- N. Y. Tuncer, M. Kumcu, A. B. Altınel, M. Pınar. **TurkMedSTT: Parameter-Efficient Turkish Clinical Speech Recognition via Synthetic Data.** *10th International Artificial Intelligence and Data Processing Symposium (IDAP 2026)*, 2026.

## Hugging Face

- [TurkMedSTT organizasyonu](https://huggingface.co/turkmedstt)
- [M1 — Genel Türkçe model](https://huggingface.co/turkmedstt/whisper-large-v3-turkish-general)
- [M2 — Tıbbi Türkçe model](https://huggingface.co/turkmedstt/whisper-large-v3-turkish-medical)
- [medv3 tıbbi veri seti](https://huggingface.co/datasets/turkmedstt/medv3-turkish-medical-asr)
- [Genel Türkçe karşılaştırma verisi](https://huggingface.co/datasets/turkmedstt/turkish-asr-benchmark)
- [Konuşma tanıma demosu](https://huggingface.co/spaces/turkmedstt/turkmedstt-demo)
- [Etkileşimli sıralama tablosu](https://huggingface.co/spaces/turkmedstt/turkish-asr-leaderboard)
- [V1 Genel Türkçe son işlemci](https://huggingface.co/turkmedstt/turkish-asr-readability-postprocessor-v1)
- [V2 Tıbbi son işlemci](https://huggingface.co/turkmedstt/turkish-medical-asr-readability-postprocessor-v2)

Depoyu hafif tutmak için model ağırlıkları, ses kayıtları ve yayımlanan veri dosyaları burada **tekrarlanmaz**; yukarıdaki Hugging Face bağlantılarından erişilebilir.

## Okunabilirlik son işlemcisi

`postprocessing/` modülü, ham konuşma tanıma çıktısını serbestçe yeniden yazmadan daha okunur hâle getiren tek kontrol noktalı, çok görevli bir belirteç düzenleyicisi içerir.

Genel Türkçe V1, test WER'ini `0,06179`'dan `0,04277`'ye indirdi. Tıbbi V2, kontrollü tıbbi metin bozulmalarında WER'i `0,31106`'dan `0,18352`'ye indirdi. V2 henüz gerçek tıbbi konuşma tanıma çıktısında **doğrulanmadı**.

Ayrıntılar: [son işlemci README'si](postprocessing/README.md) ve [nihai sonuçlar](postprocessing/reports/RESULTS.md).

<details>
<summary><b>Depo yapısı</b></summary>

```text
apps/                 Hugging Face demo ve sıralama tablosu uygulamaları
configs/              Nihai karşılaştırma model listesi
docs/figures/         Sistem şemaları ve temel sonuç grafikleri
docs/images/          README şemaları ve grafikleri
docs/thesis/          Bitirme raporu (DOCX ve PDF)
docs/presentation/    Proje sunumu (PPTX)
results/              Karşılaştırma, ince ayar ve gerçek konuşma sonuç özetleri
scripts/              Veri hazırlama, eğitim, değerlendirme ve yayın betikleri
postprocessing/       Türkçe okunabilirlik son işlem modeli ve sonuçları
static/               Yerel FastAPI arayüzü için statik dosyalar
turkmed_stt/          Ana Python paketi
```
</details>

<details>
<summary><b>Yerel kurulum</b></summary>

Python 3.9 veya üstü önerilir. GPU ile değerlendirme ve eğitim için CUDA uyumlu bir PyTorch kurulumu gerekir.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Yerel FastAPI uygulaması:

```powershell
uvicorn turkmed_stt.app:app --reload
```

Hugging Face demo uygulaması:

```powershell
pip install -r apps/demo/requirements.txt
python apps/demo/app.py
```

Karşılaştırma betikleri, yerel ses dosyalarını gösteren bir manifest bekler. Ses kayıtları bu depoda olmadığından manifest yollarını kendi verinize göre ayarlayın. Komut örnekleri ve yöntem notları: [Yeniden üretilebilirlik](docs/REPRODUCIBILITY.md).
</details>

<details>
<summary><b>Depoda bulunmayanlar</b></summary>

- Ham ve işlenmiş ses kayıtları
- Whisper temel modeli, LoRA bağdaştırıcıları ve birleştirilmiş model ağırlıkları
- Kişisel bilgiler, erişim anahtarları ve makineye özgü dosyalar
- Ara raporlar, geçici deney çıktıları, önbellekler ve yinelenen belgeler
</details>

## Etik ve kullanım kapsamı

Bu çalışma araştırma ve eğitim amaçlıdır. Modeller **tıbbi cihaz değildir** ve doğrulama yapılmadan klinik karar, tanı ya da tedavi için kullanılmamalıdır. Konuşma tanıma çıktısı, özellikle ilaç adları, dozlar, sayılar ve uzmanlık terimleri için bir insan tarafından gözden geçirilmelidir.

## Lisans ve atıf

Kaynak kodu MIT Lisansı ile yayımlanmıştır. Model ve veri seti lisansları ilgili Hugging Face sayfalarında belirtilmiştir. Akademik kullanım için [`CITATION.cff`](CITATION.cff) dosyasındaki bilgileri kullanın.

Bu birleştirilmiş depo, [`muhammedkumcu/turkmedstt`](https://github.com/muhammedkumcu/turkmedstt) deposundaki temel TurkMedSTT çalışmasını korur ve okunabilirlik son işlem modülüyle genişletir.
