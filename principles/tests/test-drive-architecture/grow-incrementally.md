---
type: İlke
title: Sistem ilk seferde doğru kurulmaz, artımlı büyür
description: Sistemleri ilk seferde doğru yapma fikri bir efsanedir; yalnız bugünün hikâyeleri gerçekleştirilmeli, yarınınkiler için sistem yeniden düzenlenip genişletilmelidir. Şehirler de artımlı büyür; yazılımda kaygılar doğru ayrılırsa mimari bile artımlı büyüyebilir.
tags: [clean-code]
x-book: "Clean Code, 11. bölüm Sistemler (Kevin Dean Wampler): Ölçeği Büyütmek (sayfa 157–158, 160)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:46:04Z" }
status: draft
---

## Ders

**Wampler'a göre sistemi "ilk seferde doğru" kurmak bir efsanedir. Yapılması gereken yalnız bugünün hikâyelerini gerçekleştirmek, yarının hikâyeleri geldiğinde de sistemi yeniden düzenleyip genişletmektir** [sayfa 158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-158.js). Kod düzeyinde bunu test güdümlü geliştirme, yeniden düzenleme ve ürettikleri temiz kod sağlar [sayfa 158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-158.js).

## Kitap ne diyor?

- **Şehirler de büyüyerek kurulur.** Yollar önce dardır, zamanla genişletilir; elektrik, su gibi hizmetler nüfus arttıkça gelir. Wampler, ileride büyüyeceği umuduyla küçük bir kasabanın ortasına altı şeritli otoban döşemenin masrafını kimsenin savunamayacağını hatırlatır (11. bölüm Sistemler, Kevin Dean Wampler: Ölçeği Büyütmek, [sayfa 157–158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js)).
- **Yazılım fiziksel sistemlerden farklıdır.** Wampler'a göre yazılım sistemleri bu bakımdan eşsizdir: kaygıların ayrılması doğru sürdürülürse mimarileri de artımlı büyüyebilir [sayfa 158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-158.js).
- **Karşı örnek.** İlk EJB mimarileri kaygıları yeterince ayırmadığı için organik büyümenin önüne gereksiz engeller koydu [sayfa 158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-158.js). EJB2'de iş mantığı ağır bir konteynere sıkı bağlı olduğundan yalıtılmış birim testi zordu: ya konteyner zahmetle taklit edilir ya da testler gerçek bir sunucuya dağıtılarak çok zaman harcanırdı [sayfa 160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js).

## Plan yaparken

- Plan bugünün ihtiyacını mı karşılıyor, yoksa öngörülen büyüme için baştan altyapı mı kuruyor? [sayfa 158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-158.js)
- Kaygılar, sistemin sonradan büyümesine izin verecek kadar ayrık mı? [sayfa 158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-158.js)

## Çiğnendiğini gösteren işaretler

- "İlk seferde doğru" kurulmaya çalışılan sistem [sayfa 158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-158.js).
- Altyapıya sıkı bağlı olduğu için yalıtılmış birim testi zor yazılan iş mantığı [sayfa 160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js).
