# Katkı Rehberi · Contributing

Katkılar memnuniyetle karşılanır — **Türkçe veya İngilizce**, ikisi de olur.
Bu rehber kısa; amacı bir PR'ı ilk denemede geçirebilecek kadar bilgi vermek.

## Başlamadan önce

**Python 3.11+ gerekir.** Kod `zip(..., strict=)` gibi 3.10+ sözdizimi kullanıyor;
macOS'un sistemle gelen `python3`'ü 3.9'dur ve çalışmaz.

```bash
git clone https://github.com/mehmetefeaytas/anatoliaAI.git
cd anatoliaAI/app
python3 -V                     # 3.11 veya üstü olmalı
```

## Değişiklikten önce testleri koş

Deterministik çekirdek **hiçbir bağımlılık istemez** — dakikalar içinde doğrulanır:

```bash
# birim testler (normalizasyon + kural çıkarımı)
python3 -m unittest tests.test_normalize tests.test_extract

# tüm paket — 25 Ağu ölçümü: 4.052 toplandı, 3.999 geçti, 53 atlandı, 0 başarısız
python3 -m unittest discover -s tests

# değerlendirme: alan bazında P/R/F1 + zor-vaka alt kümesi
python3 -m eval.run_eval --gold data/gold/gold.sample.json
```

PR açmadan önce **tüm paketin yeşil olduğunu** kendi çıktınızla gösterin.
Atlanan testler isteğe bağlı bağımlılık isteyenlerdir (Postgres, FastAPI, model indirmesi);
çekirdek hiçbirine bağlı değil.

## PR kuralları

- **Tek konu = tek PR.** Bir düzeltme + bir özellik aynı PR'da gelmesin.
- **Kapsamı küçük tut.** İstenmemiş büyük özellikler reddedilir — bu bir tercih değil,
  aşağıdaki proje kuralının sonucu.
- **Test ekle.** Davranış değişiyorsa testi de değişsin.
- **Sayı uydurma.** README'deki her metrik kanıtına bağlı (test çıktısı, ölçüm dosyası).
  Yeni bir sayı ekliyorsan kaynağını da ekle.
- **Ölçümü çürütmek de katkıdır.** Projede iki hipotez kendi ölçümümüzle çürütüldü ve
  öyle yayımlandı. Yanlış bulduğunuz bir sonucu veriyle gelin.

## Neye katkı en çok yarar

| Alan | Neden |
|---|---|
| Yeni banka / kampanya örnekleri | Kapsamı genişletir, gold seti büyütür |
| Zor vakalar (belirsiz faiz oranı, çoklu kampanya) | En çok hatanın çıktığı yer |
| Türkçe metin normalizasyonu | Kenar durumlar hâlâ var |
| Dokümantasyon ve İngilizce çeviri | Erişimi artırır |
| Test kapsamı | Kural katmanı üretimde; testi onun güvencesi |

## Neye katkı beklemiyoruz

- LLM'i üretim yoluna sokmak. Ölçüldü ve kabul kapısından geçemedi
  ([ablasyon raporu](app/docs/rapor/ablasyon.md)). Yeni bir ölçümle gelirseniz tartışılır.
- Büyük mimari refactor. Önce issue açın, konuşalım.

## Süreç

1. Büyük bir iş yapacaksanız **önce issue açın** — boşa emek harcamayın.
2. Küçük düzeltmeler için doğrudan PR açabilirsiniz.
3. PR'lara genellikle **48 saat içinde** ilk yanıt gelir.
4. Değişiklik istenirse düzeltip aynı PR'a push edin; yeni PR açmayın.

## Lisans

Katkı vererek, katkınızın [Apache-2.0](LICENSE) altında yayımlanmasına izin vermiş olursunuz.
