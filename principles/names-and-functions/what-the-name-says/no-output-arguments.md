---
type: İlke
title: Çıktı argümanından genel olarak kaçınılır
description: Argümanlar en doğal olarak girdi diye okunur; çıktı olan bir argüman çoğu zaman okuyucuyu ikinci kez bakmaya zorlar. Genel olarak çıktı argümanlarından kaçınılır; fonksiyon bir şeyin durumunu değiştirmek zorundaysa ait olduğu nesnenin durumunu değiştirir.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Sık Görülen Tekli Formlar (sayfa 41), Çıkış Argümanları (sayfa 45); 17. bölüm Kokular ve Sezgisel Kurallar, Fonksiyonlar: Çıkış Argümanları (sayfa 288)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T17:27:05Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:13:30Z" }
status: stable
---

## Ders

**Genel olarak çıktı argümanlarından kaçınılmalıdır. Fonksiyon bir şeyin durumunu değiştirmek zorundaysa, ait olduğu nesnenin durumunu değiştirmelidir** [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js).

## Kitap ne diyor?

- **Argüman girdi diye okunur.** Argümanlar en doğal biçimde fonksiyonun girdisi olarak yorumlanır. Martin, birkaç yıldan uzun süredir programlama yapan okuyucunun, aslında girdi değil çıktı olan bir argüman karşısında ikinci kez baktığından emin olduğunu söyler (3. bölüm, Çıkış Argümanları, [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js)).
- **`appendFooter(s)`.** Bu fonksiyon `s`'yi bir şeye altbilgi olarak mı ekler, yoksa `s`'ye bir altbilgi mi ekler? `s` girdi mi, çıktı mı? İmza (`public void appendFooter(StringBuffer report)`) soruyu açıklığa kavuşturur, ama yalnızca fonksiyonun bildirimine bakmak pahasına. Fonksiyonun imzasına baktıran her şey ikinci kez bakmaya denktir; bu bilişsel bir kesintidir ve kaçınılmalıdır [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js).
- **`this` çıktı argümanı gibi davranır.** Nesneye yönelik programlamadan önceki günlerde çıktı argümanları bazen gerekliydi. Nesneye yönelik dillerde bu ihtiyacın büyük kısmı ortadan kalkar, çünkü `this` bir çıktı argümanı gibi davranmak üzere tasarlanmıştır. Bu yüzden `appendFooter`'ın `report.appendFooter()` biçiminde çağrılması daha iyi olurdu [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js).
- **Dönüşüm dönüş değeri olarak görünür.** Bir fonksiyon girdi argümanını dönüştürecekse, dönüşüm dönüş değeri olarak görünmelidir: `StringBuffer transform(StringBuffer in)`, gövdesi yalnızca girdiyi döndürse bile `void transform(StringBuffer out)`'tan iyidir (Sık Görülen Tekli Formlar, [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js)).
- **17. bölümde.** Çıktı argümanları sezgiye aykırıdır; okuyucular argümanların çıktı değil girdi olmasını bekler. Fonksiyon bir şeyin durumunu değiştirmek zorundaysa, çağrıldığı nesnenin durumunu değiştirsin (17. bölüm, Fonksiyonlar: Çıkış Argümanları, [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js)).

## Plan yaparken

- Fonksiyonun argümanlarından biri, fonksiyonun içinde değiştirilip çıktı olarak mı kullanılıyor? [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js)
- Bu değişiklik, argümanın kendi nesnesine taşınıp `report.appendFooter()` gibi çağrılabilir mi? [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js)

## Çiğnendiğini gösteren işaretler

- Çağrısından argümanın girdi mi çıktı mı olduğu anlaşılmayan fonksiyon: `appendFooter(s)` [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js).
- Ne yaptığını anlamak için okuyucuyu fonksiyonun imzasına baktıran çağrı [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js).

## Aşırıya kaçma

- Kitap çıktı argümanlarından "genel olarak" kaçınılmasını ister. Nesneye yönelik programlamadan önce bazen gerekli olduklarını, nesneye yönelik dillerde bu ihtiyacın büyük kısmının ortadan kalktığını söyler [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js).
