---
type: İlke
title: Temiz testin ölçüsü okunabilirliktir
description: Bir testi temiz yapan üç şey okunabilirlik, okunabilirlik ve okunabilirliktir; test az ifadeyle çok şey söyler, amacıyla ilgisiz ayrıntıları ve tekrarı okuyucunun önünden kaldırır. İyi yazılmış test, sınıfın ne yaptığını örnekle belgeler.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Temiz Testler (sayfa 124, 126–127); 12. bölüm Ortaya Çıkış (Jeff Langr): İfade Gücü (sayfa 175)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:10:49Z" }
status: draft
---

## Ders

**Bir testi temiz yapan üç şey vardır: okunabilirlik, okunabilirlik ve okunabilirlik** [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js). Testte okunurluk belki üretim kodundakinden de çok önemlidir ve her kodda olduğu gibi açıklık, sadelik ve ifade yoğunluğundan gelir; amaç az ifadeyle çok şey söylemektir [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).

## Kitap ne diyor?

- **Kötü örnek.** FitNesse'ten alınan üç testin (Listing 9-1) anlaşılması zordur. `addPage` ve `assertSubString` çağrılarında çok tekrar vardır. Daha önemlisi kod, testin ifade gücünü bozan ayrıntılarla doludur (9. bölüm Birim Testleri: Temiz Testler, [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js)).
- **Gürültü.** Metinleri `PagePath` nesnelerine çeviren `PathParser` çağrıları testle ilgisizdir ve niyeti bulanıklaştırır. Yanıtlayıcıyı kurmak, yanıtı alıp türünü dönüştürmek de gürültüdür; istek adresinin kaba biçimde kurulması da eleştirilir. Martin bu kodun yazılmasına kendisinin de yardım ettiğini söyler [sayfa 126](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-126.js).
- **Okunmak için yazılmamış.** Okuyucu, testin ne anlattığına varmadan önce ayrıntılara boğulur [sayfa 126](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-126.js).
- **Aynı iş, temiz hâli.** Yeniden düzenlenen testler (Listing 9-2) aynı işi yapar, ama ayrıntıların çoğundan arınmıştır ve yalnız ihtiyaç duyduğunu kullanır; böylece hızla anlaşılır [sayfa 126–127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-126.js).
- **Örnekle belge.** Jeff Langr'a göre iyi yazılmış testler, bir sınıfın ne işe yaradığını okuyana hızla gösteren örnekle belgedir (12. bölüm Ortaya Çıkış, Jeff Langr: İfade Gücü, [sayfa 175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js)).

## Plan yaparken

- Planlanan testi okuyan, testin neyi sınadığını ayrıntılara boğulmadan hızla anlayabilecek mi? [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js)
- Testin amacıyla ilgisiz dönüşümler, nesne kurulumu ve tür dönüştürmeleri testin gövdesinden çıkarılıyor mu? [sayfa 126](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-126.js)
- Testler arasındaki tekrar gideriliyor mu? [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js)

## Çiğnendiğini gösteren işaretler

- Testler boyunca tekrar tekrar yazılan aynı çağrılar [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).
- Testle ilgisiz dönüşümler, nesne kurulumu ve tür dönüştürmeleriyle dolu test gövdesi [sayfa 126](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-126.js).
- Neyi sınadığını anlamak için önce bir yığın ayrıntının çözülmesi gereken test [sayfa 126](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-126.js).
