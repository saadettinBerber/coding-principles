---
type: İlke
title: Kapsam aracı test stratejisindeki boşlukları gösterir
description: Kapsam aracı az sınanmış modülleri, sınıfları ve fonksiyonları gösterir; geçen testlerin uğramadığı kod, başarısız testlerin nedenine de ipucu verebilir. Yüzdenin düşmesi her zaman daha az sınamak demek değildir.
tags: [clean-code]
x-book: "Clean Code, 15. bölüm JUnit'in İç Yapısı: JUnit Framework'ü (sayfa 254); 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın; Sonra Doğrusunu Yapın (sayfa 268–269, 284); 17. bölüm Kokular ve Sezgisel Kurallar, Testler: Bir Kapsam Aracı Kullanın!, Önemsiz Testleri Atlamayın, Test Kapsamı Desenleri Aydınlatıcı Olabilir (sayfa 313–314)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:37:40Z" }
status: draft
---

## Ders

**Kapsam aracı, test stratejisinin nereyi atladığını gösterir ve az sınanmış kodu bulmayı kolaylaştırır** (17. bölüm Kokular ve Sezgisel Kurallar, Testler: Bir Kapsam Aracı Kullanın!, [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)). Geçen testlerin hangi koda uğrayıp hangisine uğramadığı, başarısız bir testin nedenine ipucu verebilir (Testler: Test Kapsamı Desenleri Aydınlatıcı Olabilir, [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js)).

## Kitap ne diyor?

- **Kırmızı ve yeşil.** Çoğu geliştirme ortamı kapsanan satırları yeşil, kapsanmayanları kırmızı gösterir; gövdesi hiç çalışmamış `if` ve `catch` ifadeleri böylece hızla bulunur [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).
- **Yarım kapsam.** Clover, `SerialDate`'in testlerinin 185 çalıştırılabilir ifadeden yalnız 91'ini çalıştırdığını gösterdi. Martin'in yazdığı yeni testler, bir kısmı yorum satırındayken bile 170'ini çalıştırdı (16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın, [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js)).
- **Kapsam deseni bir hatayı gösterir.** Clover'ın raporunda 719. satır hiç çalışmıyordu; bu, 718. satırdaki `if`'in her zaman yanlış olduğunu gösterdi. Koda bakınca da `adjust` değişkeninin hep negatif olduğu ve algoritmanın tümüyle yanlış olduğu görüldü [sayfa 269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-269.js).
- **Tam kapsam Martin'e güven verir.** `ComparisonCompactor`'ün testleri kodun yüzde yüzünü çalıştırır. Martin bunun kendisine kodun çalıştığına dair yüksek bir güven ve yazarların zanaatına saygı verdiğini söyler (15. bölüm JUnit'in İç Yapısı: JUnit Framework'ü, [sayfa 254](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-254.js)).

## Plan yaparken

- Değişikliğin dokunduğu kodun kapsamı bir kapsam aracıyla görülüyor mu? [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)
- Başarısız bir test teşhis edilirken geçen testlerin hiç çalıştırmadığı koda bakılıyor mu? [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js)

## Çiğnendiğini gösteren işaretler

- Gövdesi hiçbir testte çalışmamış `if` ve `catch` blokları [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).

## Aşırıya kaçma

- Yüzdenin düşmesi her zaman daha az sınamak demek değildir. `DayDate`'in kapsamı yüzde 84,9'a düştü, çünkü sınıf küçülünce kapsanmayan az sayıdaki satırın ağırlığı arttı; Martin o satırları test edilmeye değmeyecek kadar önemsiz bulur (16. bölüm SerialDate'i Yeniden Düzenleme: Sonra Doğrusunu Yapın, [sayfa 284](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-284.js)). ◇ Bu, aynı kitabın önemsiz testleri atlamamayı isteyen kuralıyla gerilim içindedir; iki sözü birlikte okumak bizim çıkarımımızdır [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js); bkz. [Önemsiz görünen test atlanmaz](../what-to-compromise/dont-skip-trivial-tests.md). ◇ Yüzdeyi bir hedef değil, nedenine bakılacak bir işaret saymak bizim çıkarımımızdır.

## İlişkiler

- **hizmet eder:** [Test paketi bozulabilecek her şeyi sınar](insufficient-tests.md) — Kapsam aracı az sınanmış modülleri, sınıfları ve fonksiyonları bulmayı kolaylaştırır [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).
