---
type: İlke
title: Test paketi bozulabilecek her şeyi sınar
description: Test paketi bozulabilecek her şeyi sınamalıdır; keşfedilmemiş bir koşul ya da doğrulanmamış bir hesaplama kaldıkça testler yetersizdir. "Yeterli gibi görünüyor" bir ölçüt değildir.
tags: [clean-code]
x-book: "Clean Code, 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın (sayfa 268); 17. bölüm Kokular ve Sezgisel Kurallar, Testler: Yetersiz Testler (sayfa 313)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:37:40Z" }
status: draft
---

## Ders

**Kitaba göre test paketi, bozulması mümkün olan her şeyi sınamalıdır; sınanmamış bir koşul ya da sonucu denetlenmemiş bir hesap kaldıkça paket eksiktir** (17. bölüm Kokular ve Sezgisel Kurallar, Testler: Yetersiz Testler, [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)).

## Kitap ne diyor?

- **"Yeterli gibi görünüyor" ölçüt değildir.** Kitaba göre birçok programcı bir pakette kaç test olacağına bu duyguyla karar verir [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).
- **Geçen testler de yetersiz olabilir.** `SerialDate`'in birim testlerinin hepsi geçiyordu, ama Martin onların her şeyi sınamadığını görür ve bu kurala atıf yapar. Örneğin `MonthCodeToQuarter` metodu hiç kullanılmıyordu, dolayısıyla testler onu sınamıyordu (16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın, [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js)).
- **Anlamak için kapsam.** Martin sınıfı tümüyle anlamak ve yeniden düzenlemek için çok daha geniş bir test kapsamı gerektiğini söyler ve tümüyle bağımsız birim testlerinden oluşan kendi paketini yazar [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js).

## Plan yaparken

- Değişikliğin bozabileceği her koşul ve hesaplama bir testle sınanıyor mu? [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)
- Yeniden düzenlenecek kodun testleri gerçekten her şeyi sınıyor mu, yoksa yalnız geçiyorlar mı? [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js)

## Çiğnendiğini gösteren işaretler

- "Yeterli gibi görünüyor" ölçütüyle boyutlanan test paketi [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).
- Hepsi geçtiği hâlde kodun bir kısmını hiç sınamayan testler [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js).
