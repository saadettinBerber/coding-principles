---
type: İlke
title: Testler kendi alana özgü dilini kurar
description: Testler sistemi programcıların kullandığı arayüzle doğrudan sürmez; o arayüzün üstüne testleri yazmayı ve okumayı kolaylaştıran fonksiyonlar ve yardımcılar kurulur. Bu test dili baştan tasarlanmaz, ayrıntıyla kirlenmiş test kodu yeniden düzenlendikçe gelişir.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Temiz Testler, Alana Özgü Test Dili, Çifte Standart, Test Başına Tek Assert, Sonuç (sayfa 124, 126–129, 131, 133)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:10:49Z" }
status: draft
---

## Ders

**Programcıların sistemi sürmek için kullandığı arayüzlerin üstüne, testleri yazmayı rahatlatan ve okumayı kolaylaştıran fonksiyonlar ve yardımcılar kurulur. Bunlar testlerin kullandığı özel bir arayüze, bir test diline dönüşür** [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js).

## Kitap ne diyor?

- **Yazana ve okuyana yardım.** Bu test dili, programcılara hem kendi testlerini yazarken hem de o testleri sonra okumak zorunda kalacaklara yardım eder (9. bölüm Birim Testleri: Alana Özgü Test Dili, [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js)).
- **Baştan tasarlanmaz.** Test arayüzü baştan tasarlanmaz. Ayrıntıyla kirlenmiş test kodu sürekli yeniden düzenlendikçe gelişir. Martin, Listing 9-1'i Listing 9-2'ye nasıl dönüştürdüyse disiplinli geliştiricilerin de test kodlarını öyle düzenleyeceğini söyler [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js).
- **Ortam denetimi örneği.** Bir ortam denetim sisteminin testinde (Listing 9-3) okuyucunun gözü, denetlenen durumun adıyla `assertTrue` ya da `assertFalse` arasında sürekli gidip gelir. Martin bunu yorucu ve güvenilmez bulur. Yeniden düzenlenen hâlde (Listing 9-4) `tic` ayrıntısı `wayTooCold` fonksiyonunun arkasına çekilir ve beş durum tek bir dizgiyle denetlenir: büyük harf açık, küçük harf kapalı demektir (Çifte Standart, [sayfa 128](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-128.js)).
- **Zihinsel eşleştirmeye yakın.** Martin bu dizginin 2. bölümdeki Zihinsel Eşleştirmeden Kaçınmak kuralını ([Okuyucu adı kafasında çevirmez](../../names-and-functions/team-language/no-mental-mapping.md)) çiğnemeye yakın olduğunu, ama bu durumda yerinde göründüğünü söyler. Anlam bir kez öğrenilince göz dizginin üstünden kayar ve sonuç hızla yorumlanır [sayfa 128–129](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-128.js).
- **Tek assert'ü destekler.** Martin genellikle tek assert kuralını destekleyen bir alana özgü test dili kurmaya çalışır (Test Başına Tek Assert, [sayfa 131](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-131.js)).
- **Bölümün sonucu.** Martin testleri yazmaya yardım eden ve alana özgü bir dil gibi davranan test arayüzleri icat etmeyi ister (Sonuç, [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js)).

## Plan yaparken

- Testler sistemin arayüzünü doğrudan mı çağırıyor, yoksa testleri yazmayı ve okumayı kolaylaştıran yardımcılarla mı konuşuyor? [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js)
- Test yardımcıları, testlerde biriken ayrıntılar yeniden düzenlenerek mi çıkarılıyor? [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js)

## Çiğnendiğini gösteren işaretler

- Okuyucunun gözünü durum adıyla doğrulamanın yönü arasında gidip gelmeye zorlayan doğrulama dizisi [sayfa 128](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-128.js).
- Testler boyunca tekrar tekrar yazılan aynı çağrılar [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js) ve testin niyetini bulanıklaştıran dönüşüm ve kurulum ayrıntıları [sayfa 126](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-126.js).

## İlişkiler

- **hizmet eder:** [Temiz testin ölçüsü okunabilirliktir](readable-tests.md) — Test dili testleri yazmayı daha rahat, okumayı daha kolay hâle getirir [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js).
