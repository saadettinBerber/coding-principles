---
type: İlke
title: Sınır koşulu tek yerde işlenir
description: Sınır koşullarını izlemek zordur; onları işleyen kod tek bir yerde toplanır, kodun her yanına sızmaz. Kitabın örneğinde iki kez geçen level + 1, nextLevel gibi bir adı olan değişkene alınır.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Sınır Koşullarını Kapsülleyin (sayfa 304); 15. bölüm JUnit'in İç Yapısı (sayfa 261–262)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:22:59Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:32:25Z" }
status: stable
---

## Ders

**Sınır koşullarını izlemek zordur. Onlarla ilgili işlemleri tek bir yerde toplayın, kodun her yanına sızmalarına izin vermeyin. Oraya buraya saçılmış +1 ve -1 sürüleri istemeyiz** [sayfa 304](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-304.js).

## Kitap ne diyor?

- **`nextLevel`.** FIT adlı yazılımdan alınan örnekte `level + 1` hem `if (level + 1 < tags.length)` koşulunda hem de `new Parse(body, tags, level + 1, offset + endTag)` çağrısında, yani iki kez geçer. Bu, `nextLevel` gibi bir adı olan bir değişkende kapsüllenmesi gereken bir sınır koşuludur: `int nextLevel = level + 1;` (17. bölüm, Genel Kurallar: Sınır Koşullarını Kapsülleyin, [sayfa 304](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-304.js)).
- **+1'lerin kaynağı.** 15. bölümde Martin `computeCommonSuffix`'teki +1'lerin nedenini bulur: `suffixIndex` gerçek bir uzunluk değil, 1'den başlayan bir sayıdır (15. bölüm JUnit'in İç Yapısı, [sayfa 261](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-261.js)). +1'leri, tam yerinde duran `charFromEnd`'deki bir -1 ile ve `suffixOverlapsPrefix`'teki iki `<=` işleciyle değiştirir. Bu da `suffixIndex`'in adını `suffixLength` yapmaya olanak verir ve kodun okunurluğunu çok artırır [sayfa 262](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-262.js).

## Plan yaparken

- Aynı +1 ya da -1 hesabı kodda birden çok yerde mi geçiyor? [sayfa 304](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-304.js)
- Sınır hesabı tek bir yerde, adı olan bir değişkende toplanabilir mi? [sayfa 304](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-304.js)
- +1'ler, bir değişkenin gerçek bir uzunluk değil 1'den başlayan bir sayı olmasından mı doğuyor? [sayfa 261](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-261.js)

## Çiğnendiğini gösteren işaretler

- Bir koşulda ve bir çağrıda ayrı ayrı yinelenen `level + 1` gibi bir sınır hesabı [sayfa 304](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-304.js).
- Kodun her yanına dağılmış +1 ve -1'ler [sayfa 304](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-304.js).
