---
type: İlke
title: İki iş parçacığı paylaşınca tek bir satır bile çok sayıda yürütme yolu doğurur
description: İki iş parçacığının paylaştığı tek satırlık bir artırma bile binlerce olası yürütme yolu doğurur ve bunların bazıları yanlış sonuç verir. Artırma işleci atomik değildir; paylaşılan nesnelerin nerede olduğunu, hangi kodun eşzamanlı okuma ve güncelleme sorunu doğurabileceğini ve bunun nasıl önleneceğini bilmek gerekir.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): Zorluklar (sayfa 180); Ek A Eşzamanlılık II (Brett L. Schuchert): Olası Yürütme Yolları; altındaki Yol Sayısı ve Sonuç başlıkları (sayfa 321–323, 326)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:28:22Z" }
status: draft
---

## Ders

**Schuchert'e göre eşzamanlı programlamayı zorlaştıran, tek bir Java satırını bile iki iş parçacığının birçok farklı yoldan yürütebilmesi ve bu yolların bazılarının yanlış sonuç vermesidir** (13. bölüm Eşzamanlılık, Brett L. Schuchert: Zorluklar, [sayfa 180](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-180.js)).

## Kitap ne diyor?

- **Tek iş parçacığında tek yol.** Ek A'ya göre bir sayacın örneğine yalnız bir iş parçacığı erişiyorsa tek bir yürütme yolu ve tek bir güvenceli sonuç vardır (Ek A Eşzamanlılık II, Brett L. Schuchert: Olası Yürütme Yolları, [sayfa 321](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-321.js)).
- **İki iş parçacığında binlerce yol.** `lastIdUsed` alanını artırıp döndüren tek bir örneği iki iş parçacığı paylaşınca ikisinin aynı değeri alması da mümkündür. Kitap bu metot için 12.870 olası yol sayar; alan `long` olursa sayı 2.704.156'ya çıkar. Yolların çoğu doğru sonuç verir; sorun, bazılarının vermemesidir (Zorluklar, [sayfa 180](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-180.js); hesabın kendisi Ek A Yol Sayısı, [sayfa 322–323](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-322.js)).
- **Artırma atomik değildir.** Olası Yürütme Yolları bölümünün sonucuna göre neyin güvenli olduğunu bilecek kadar bellek modelini anlamak gerekir; ön ya da son artırma işlecinin atomik olduğu yaygın bir yanlış kanıdır. Bu yüzden paylaşılan nesnelerin nerede olduğu, hangi kodun eşzamanlı okuma ve güncelleme sorununa yol açabileceği ve bunun nasıl önleneceği bilinmelidir (Olası Yürütme Yolları: Sonuç, [sayfa 326](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-326.js)).

## Plan yaparken

- Birden fazla iş parçacığının eriştiği paylaşılan nesneler ve değerler nerede, ve her birinin eşzamanlı okunup güncellenmesi nasıl korunuyor? [sayfa 326](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-326.js)

## Çiğnendiğini gösteren işaretler

- Paylaşılan bir sayacın ya da alanın korunmadan, artırma işleci atomikmiş gibi güncellenmesi [sayfa 326](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-326.js).

## Aşırıya kaçma

- Bayt kodunu derinlemesine bilmek gerekmez: kitaba göre iş parçacıklarının birbirinin üstüne nasıl basabileceğini anlamak için bu tek örneği kavramak yeterlidir [sayfa 326](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-326.js).
