---
type: İlke
title: Yatay boşluk ilişkiyi gösterir
description: Güçlü biçimde ilişkili şeyler yatay boşlukla birleştirilir, zayıf ilişkili şeyler ayrılır; Martin atama işlecinin iki yanına boşluk koyar, fonksiyon adını açılan parantezden ayırmaz; işleç önceliği de boşlukla vurgulanabilir. Martin bildirimleri ve atamaları hizalamayı yararlı bulmaz; hizalanması gereken uzun bir liste varsa sorun listenin uzunluğudur.
tags: [clean-code]
x-book: "Clean Code, 5. bölüm Biçimlendirme: Yatay Açıklık ve Yoğunluk (sayfa 86), Yatay Hizalama (sayfa 87–88)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:52:44Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-06T09:08:17Z" }
status: stable
---

## Ders

**Güçlü biçimde ilişkili şeyleri birleştirmek, daha zayıf ilişkili şeyleri ayırmak için yatay boşluk kullanırız** [sayfa 86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-86.js).

## Kitap ne diyor?

- **Atama ve çağrı.** Martin atama işleçlerinin iki yanına boşluk koyar: atamanın sol ve sağ tarafı iki ayrı ana öğedir ve boşluklar bu ayrımı belirginleştirir. Fonksiyon adı ile açılan parantez arasına boşluk koymaz, çünkü fonksiyon ve argümanları yakından ilişkilidir; ayırmak onları birleşik değil kopuk gösterir. Çağrı parantezi içindeki argümanları ayırarak virgülü vurgular ve argümanların ayrı olduğunu gösterir (5. bölüm Biçimlendirme: Yatay Açıklık ve Yoğunluk, [sayfa 86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-86.js)).
- **İşleç önceliği.** Boşluğun bir başka kullanımı işleç önceliğini vurgulamaktır. `b*b - 4*a*c` ifadesinde çarpanlar arasında boşluk yoktur, çünkü öncelikleri yüksektir; terimler, toplama ve çıkarmanın önceliği düşük olduğu için boşlukla ayrılır. Ne yazık ki kod biçimlendirme araçlarının çoğu işleç önceliğini görmez ve her yere aynı boşluğu uygular; bu yüzden böyle ince boşluklar biçimlendirmeden sonra kaybolma eğilimindedir [sayfa 86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-86.js).
- **Hizalama.** Martin assembly programcısıyken belli yapıları vurgulamak için yatay hizalama kullanırmış. Ama bu tür hizalamanın yararlı olmadığını görmüştür: hizalama yanlış şeyleri vurguluyor ve gözü gerçek niyetten uzaklaştırıyor gibi görünür; okuyucu türlere bakmadan değişken adlarını aşağı doğru okumaya yönelir. Üstelik otomatik biçimlendirme araçları genellikle bu hizalamayı ortadan kaldırır. Martin artık hizalanmamış bildirimleri ve atamaları tercih eder, çünkü önemli bir eksikliği gösterirler: hizalanması gereken uzun listeler varsa sorun hizalamanın yokluğu değil, listelerin uzunluğudur. `FitNesseExpediter`'daki bildirim listesinin uzunluğu bu sınıfın bölünmesi gerektiğini düşündürür (Yatay Hizalama, [sayfa 87](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-87.js)).

## Plan yaparken

- Boşluklar birbirine bağlı olanı birleştirip zayıf ilişkili olanı ayırıyor mu? [sayfa 86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-86.js)
- Hizalanmak istenen uzun bir bildirim listesi varsa, asıl sorun listenin uzunluğu mu? Kitap bunu `FitNesseExpediter` için sınıfın bölünmesi gerektiğine yorar [sayfa 87](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-87.js).

## Çiğnendiğini gösteren işaretler

- Fonksiyon adını açılan parantezden ayıran boşluk; Martin'e göre bu, fonksiyonla argümanlarını birleşik değil kopuk gösterir [sayfa 86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-86.js).
- Türler yerine adları ve atanan değerleri öne çıkaran sütun hizalaması [sayfa 87](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-87.js).
- Hizalamaya ihtiyaç duyan uzun bildirim listeleri [sayfa 87](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-87.js).

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Martin'e göre işleç önceliğini gösteren boşluklarla denklemler güzel okunur; hizalama ise gözü gerçek niyetten uzaklaştırıyor gibi görünür [sayfa 86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-86.js), [sayfa 87](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-87.js).
