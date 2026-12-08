---
type: İlke
title: Ad yanlış ipucu vermez
description: Yerleşik anlamı farklı olan sözcükler, türünü yanlış söyleyen adlar ve birbirine çok benzeyen adlar okuyucuyu yanlış sonuca götürür.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger): Yanlış Bilgi Vermekten Kaçının (sayfa 19–20)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T11:16:14Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T11:31:01Z" }
status: stable
---

## Ders

**Ad okuyucuyu yanlış bir sonuca götürmez.** Yerleşik anlamı bizim kastettiğimizden farklı olan sözcüklerden kaçınılır [sayfa 19](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-19.js).

## Kitap ne diyor?

- **Yerleşik anlam yanıltır.** `hp`, `aix` ve `sco` Unix platformlarının ya da türevlerinin adlarıdır. Hipotenüs için `hp` uygun bir kısaltma gibi görünse de yanıltıcı olabilir (2. bölüm, Yanlış Bilgi Vermekten Kaçının, [sayfa 19](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-19.js)).
- **Tür sözcüğü doğru olmalı.** Hesapları tutan yapı gerçekten bir `List` değilse ona `accountList` denmez; `accountGroup` ya da `accounts` daha iyidir. Gerçekten liste olsa bile kap türünü ada yazmamak muhtemelen daha iyidir [sayfa 19](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-19.js).
- **Benzer kavram benzer yazılır.** `XYZControllerForEfficientHandlingOfStrings` ile `XYZControllerForEfficientStorageOfStrings` arasındaki farkı görmek zaman alır. Benzer kavramları benzer yazmak bilgidir, tutarsız yazmak yanlış bilgidir [sayfa 20](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-20.js).
- **Otomatik tamamlama adı seçtirir.** Geliştirici nesneyi büyük olasılıkla yalnızca adına bakarak seçer, yorumları görmez. Bu yüzden çok benzer şeylerin adlarının alfabetik sırada yan yana düşmesi ve farklarının göze çarpması çok yararlıdır [sayfa 20](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-20.js).
- **Küçük `l` ve büyük `O`.** Değişken adı olarak 1 ve 0 rakamlarına neredeyse tıpatıp benzerler. Farkı görmek için başka bir yazı tipi önermek, sonraki her geliştiriciye ayrıca anlatılması gereken bir alışkanlık olur. Adı değiştirmek sorunu kesin olarak çözer [sayfa 20](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-20.js).

## Plan yaparken

- Adın alışılmış anlamı (bir platform, `List`, bir tür) adlandırdığı şeyle örtüşüyor mu? [sayfa 19](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-19.js)
- Yeni ad, başka bir şeyin adına çok benziyor mu? [sayfa 20](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-20.js)
- Ada `List` gibi bir kap türü yazıyor muyum? [sayfa 19](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-19.js)

## Çiğnendiğini gösteren işaretler

- Gerçekte o tür olmayan bir şeyde `...List` gibi tür sözcükleri [sayfa 19](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-19.js).
- Ortasında birkaç harfle ayrışan adlar [sayfa 20](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-20.js).
- Değişken adı olarak `l` ya da `O`, özellikle bir arada [sayfa 20](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-20.js).
