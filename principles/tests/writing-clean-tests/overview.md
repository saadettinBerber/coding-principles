---
type: Konu
title: Temiz test nasıl yazılır?
description: Temiz testin ölçüsü okunabilirliktir; test kur-işlet-denetle bölümleriyle yazılır, sistemin arayüzü üstüne kurulan ve yeniden düzenlemeyle gelişen bir test diliyle konuşur, her testte tek kavram sınar ve assert sayısını en aza indirir.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Temiz Testler, Alana Özgü Test Dili, Çifte Standart, Test Başına Tek Assert, Test Başına Tek Kavram, Sonuç (sayfa 124–128, 130–133); 12. bölüm Ortaya Çıkış (Jeff Langr): İfade Gücü (sayfa 175)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:10:49Z" }
status: draft
---

## Soru

**Bir testi okunur kılan nedir, alana özgü test dili nasıl kurulur, bir test kaç kavramı sınamalı?**

## Ders

**Bir testi temiz yapan üç şey okunabilirlik, okunabilirlik ve okunabilirliktir** [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js). Yeniden düzenlenen testlerde kurma, işletme ve denetleme bölümleri açıkça görünür [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js). Ayrıntılar, testleri yazmayı ve okumayı kolaylaştıran bir test dilinin arkasına çekilir [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js). Martin'e göre muhtemelen en iyi kural, her testte tek bir kavramı sınamak ve kavram başına assert sayısını en aza indirmektir [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js). Bölümün sonucu da testleri ifade gücü yüksek ve özlü kılmayı, alana özgü bir dil gibi davranan test arayüzleri icat etmeyi ister [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js).

◇ Konunun ana kaynağı 9. bölüm Birim Testleri'nin Temiz Testler, Alana Özgü Test Dili, Test Başına Tek Assert ve Test Başına Tek Kavram başlıklarıdır. Çifte Standart başlığındaki ortam denetimi örneği test dilini ve tek assert'ü gösterdiği için alındı; test kodunda verimlilikten verilen ödün [Nelerden ödün verilir?](../what-to-compromise/overview.md), F.I.R.S.T. kuralları [F.I.R.S.T.: temiz testin beş kuralı](../first/overview.md) konusundadır. Hata yolunu önce testle kurmak, Hata yönetimi mantığı gizlemez konusundaki [İşe try-catch-finally ile başlamak iyi bir alışkanlıktır](../../names-and-functions/error-handling/try-catch-finally-first.md) kartındadır.

## İlkeler

1. [Temiz testin ölçüsü okunabilirliktir](readable-tests.md): Test az ifadeyle çok şey söyler; amacıyla ilgisiz ayrıntı ve tekrar okuyucunun önünden kalkar.
2. [Test kur, işlet, denetle diye üç bölüme ayrılır](build-operate-check.md): Veri kurulur, işlem yapılır, sonuç denetlenir.
3. [Testler kendi alana özgü dilini kurar](testing-language.md): Sistemin arayüzü üstüne kurulan yardımcılar bir test diline dönüşür; dil baştan tasarlanmaz, yeniden düzenlemeyle gelişir.
4. [Testteki assert sayısı en aza indirilir](minimize-asserts.md): Tek assert iyi bir kılavuzdur, katı bir kural değildir.
5. [Her test tek bir kavramı sınar](one-concept-per-test.md): Sorun birden fazla assert değil, birden fazla kavramdır.

## ◇ Kitabın söylemedikleri

- Kitap okunabilirlik için ölçülebilir bir ölçüt vermez. Onu açıklık, sadelik ve ifade yoğunluğu gibi niteliklerle anlatır, kötü ve iyi testi yan yana koyarak gösterir [sayfa 124–127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).
- Kitap test fonksiyonlarının adları için bir kalıp önermez. Given-when-then adlarını yardımcı fonksiyonlarda ve senaryo yazımında kullanır [sayfa 130–132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js).
- 9. bölüm testte döngü ya da koşul kullanmak hakkında bir kural vermez.
- Kitap, test yardımcılarının sonucu belirleyen bir değeri okuyucudan saklayabileceğinden söz etmez. Martin Listing 9-3'te okuyucudan `tic`'e kafa yormamasını, yalnız son durumun "aşırı soğuk" sıcaklıkla tutarlı olup olmadığını düşünmesini ister; Listing 9-4'te `tic`'i `wayTooCold` fonksiyonunun arkasına gizler [sayfa 128](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-128.js).

## İlişkiler

- **hizmet eder:** [Testlere aynı özeni göster](../../give-tests-the-same-care.md) — Okunabilirlik birim testlerinde belki üretim kodundakinden de önemlidir [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).
- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Test dili, testleri ileride okumak zorunda kalacak kişilere yardım eder [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js); testlerin başlıca amaçlarından biri örnekle belge olmaktır (12. bölüm Ortaya Çıkış, Jeff Langr: İfade Gücü, [sayfa 175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js)).
