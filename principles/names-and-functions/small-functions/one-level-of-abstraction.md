---
type: İlke
title: Fonksiyonda tek soyutlama düzeyi
description: Fonksiyondaki ifadelerin hepsi aynı soyutlama düzeyindedir ve bu düzey adının anlattığı işin bir altıdır; düzeyler karışınca okuyucu temel kavramı ayrıntıdan ayıramayabilir ve fonksiyonda giderek daha çok ayrıntı birikme eğilimindedir.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Fonksiyon Başına Tek Soyutlama Seviyesi (sayfa 36–37); 1. bölüm Temiz Kod (sayfa 8); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Fonksiyonlar Yalnızca Tek Bir Soyutlama Seviyesi İnmelidir (sayfa 304–306)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T12:34:35Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T12:47:17Z" }
status: stable
---

## Ders

**Bir fonksiyonun içindeki ifadelerin hepsi aynı soyutlama düzeyinde yazılır; bu düzey, fonksiyonun adının anlattığı işin bir altıdır** [sayfa 304](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-304.js).

## Kitap ne diyor?

- **Üç düzey yan yana.** Bölümün uzun örneğinde `getHtml()` gibi çok yüksek, `String pagePathName = PathParser.render(pagePath)` gibi orta ve `.append("\n")` gibi son derece alt düzeyde kavramlar yan yanadır (3. bölüm, Fonksiyon Başına Tek Soyutlama Seviyesi, [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js)).
- **Karışık düzey kafa karıştırır.** Düzeyleri karıştırmak her zaman kafa karıştırır: okuyucu bir ifadenin temel bir kavram mı yoksa bir ayrıntı mı olduğunu ayırt edemeyebilir [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js). Daha kötüsü, kırık pencerelerde olduğu gibi, ayrıntılar temel kavramlarla bir kez karışınca fonksiyonda giderek daha çok ayrıntı birikme eğilimindedir [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js). ◇ Bu, 1. bölümdeki kırık pencereler benzetmesidir; kitap orada benzetmeyi Dave Thomas ile Andy Hunt'a dayandırır: kırık pencereli bir bina kimsenin onu umursamadığı izlenimini verir, sonra başkaları da umursamayı bırakır (1. bölüm Temiz Kod, [sayfa 8](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-8.js)).
- **Belki en zor kural.** 17. bölüme göre bu, sezgisel kurallar arasında yorumlanması ve uyulması belki de en zor olanıdır. Fikir yeterince açıktır, ama insanlar düzeyleri sorunsuzca karıştırmakta fazlasıyla iyidir (17. bölüm, Genel Kurallar: Fonksiyonlar Yalnızca Tek Bir Soyutlama Seviyesi İnmelidir, [sayfa 304](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-304.js)).
- **Yatay çizgi örneği.** FitNesse'teki `HruleWidget` modülünün `render` metodu en az iki düzeyi karıştırır: yatay çizginin bir boyutu olması fikri ve `HR` etiketinin söz dizimi. HTML söz dizimi `HtmlTag` modülüne bırakılınca `render` yalnız etiketi kurar. Martin bu değişiklikle ince bir hata da yakalar: eski kod etiketi XHTML standardının istediği gibi kapatmıyordu, yani `<hr/>` yerine `<hr>` üretiyordu. Martin'e göre düzeyleri ayırmak yeniden düzenlemenin en önemli işlevlerinden biridir ve iyi yapılması en zor olanlarındandır [sayfa 305](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-305.js).
- **Ayırınca yeni çizgiler görünür.** Martin'in ilk denemesi testleri geçirdi ama düzeyler hâlâ karışıktı: `HR` etiketini kurmak ile boyut değişkenini yorumlayıp biçimlendirmek [sayfa 305](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-305.js). Bir fonksiyonu soyutlama çizgileri boyunca bölmek, önceki yapının gizlediği yeni soyutlama çizgilerini çoğu zaman ortaya çıkarır [sayfa 306](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-306.js).

## Plan yaparken

- Fonksiyondaki her ifade, adının anlattığı işin bir düzey altında mı? [sayfa 304](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-304.js)
- Aynı gövdede hem üst düzey bir çağrı hem de metne satır sonu eklemek gibi alt düzey bir ayrıntı var mı? [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js)

## Çiğnendiğini gösteren işaretler

- `getHtml()` gibi bir çağrının yanında `.append("\n")` gibi bir ayrıntı [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js).
- Bir kavramla onun söz dizimi ayrıntılarını aynı metotta işleyen kod; örneğin yatay çizginin boyutu ile `HR` etiketinin yazımı [sayfa 305](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-305.js).
