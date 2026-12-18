---
type: Konu
title: Kapsam ve uç durumlar
description: Test paketi bozulabilecek her şeyi sınayana kadar yetersizdir; kapsam aracı boşlukları gösterir, sınır koşulları sezgiye bırakılmadan tek tek sınanır, bir fonksiyonda hata bulununca o fonksiyonu kapsamlıca sınamak akıllıcadır ve başarısızlıkların deseni bazen teşhise yardım eder.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Test Güdümlü Geliştirmenin Üç Yasası, Testler -likleri Mümkün Kılar, Test Başına Tek Kavram (sayfa 122, 124, 132); 15. bölüm JUnit'in İç Yapısı: JUnit Framework'ü (sayfa 254); 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın; Sonra Doğrusunu Yapın (sayfa 268–269, 284); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Sınırlarda Yanlış Davranış; Testler: Yetersiz Testler, Bir Kapsam Aracı Kullanın!, Sınır Koşullarını Test Edin, Hataların Yakınını Kapsamlı Biçimde Test Edin, Başarısızlık Desenleri Aydınlatıcıdır, Test Kapsamı Desenleri Aydınlatıcı Olabilir (sayfa 289, 313–314)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:37:40Z" }
status: draft
---

## Soru

**Bir test paketi ne zaman yetersizdir, sınır koşulları ve hataların çevresi nasıl sınanır?**

## Ders

**Sınanmamış koşullar ya da doğrulanmamış hesaplamalar kaldıkça testler yetersizdir** [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js). Kapsam aracı boşlukları gösterir [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js). Her sınır koşulu aranıp sınanır [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js). Bir fonksiyonda hata bulununca o fonksiyonu kapsamlıca sınamak akıllıcadır; başarısızlıkların deseni de bazen teşhise yardım eder [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js).

◇ Konunun kaynağı 17. bölüm Kokular ve Sezgisel Kurallar'ın Testler grubundaki altı kural (Yetersiz Testler, Bir Kapsam Aracı Kullanın!, Sınır Koşullarını Test Edin, Hataların Yakınını Kapsamlı Biçimde Test Edin, Başarısızlık Desenleri Aydınlatıcıdır, Test Kapsamı Desenleri Aydınlatıcı Olabilir) ile Genel Kurallar'daki Sınırlarda Yanlış Davranış'tır. Örnekler, Martin'in bu kurallara yeri geldikçe atıf yaptığı 16. bölüm SerialDate'i Yeniden Düzenleme'den, ayrıca 15. bölüm JUnit'in İç Yapısı ile 9. bölüm Birim Testleri'nden gelir. Kapsam aracı ile kapsam desenlerini tek kartta toplamak bizim düzenimizdir.

◇ Buradaki sınır koşulları kodun uç durumlarıdır; 8. bölümün üçüncü taraf kodla sınırı [Sınırlar ve öğrenme testleri](../boundaries-and-learning-tests/overview.md) konusundadır.

## İlkeler

1. [Test paketi bozulabilecek her şeyi sınar](insufficient-tests.md): "Yeterli gibi görünüyor" ölçüt değildir; geçen testler de yetersiz olabilir.
2. [Kapsam aracı test stratejisindeki boşlukları gösterir](coverage-tool.md): Kapsanmayan kod boşluğu gösterir, başarısız testin nedenine de ipucu verebilir.
3. [Sınır koşulları tek tek sınanır](boundary-conditions.md): Algoritmanın ortası çoğu zaman doğrudur, sınırları yanlış değerlendirilir.
4. [Hatanın bulunduğu fonksiyon kapsamlıca sınanır](test-near-bugs.md): Hatalar toplanma eğilimindedir; bir hata bulununca fonksiyonu kapsamlıca sınamak akıllıcadır.
5. [Başarısızlık deseni sorunu gösterebilir](patterns-of-failure.md): Eksiksiz ve makul sıralı test durumları teşhise yardım edebilecek desenleri açığa çıkarır.

## ◇ Kitabın söylemedikleri

- Kitap hedef bir kapsam yüzdesi vermez.
- Kitap, kapsanan satırın ürettiği sonucun gerçekten doğrulanıp doğrulanmadığını ölçen yöntemlerden söz etmez; yalnız doğrulanmamış hesaplamaların testleri yetersiz kıldığını söyler [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).
- Kitap uç durum ve hata testlerinin nerede tutulacağına ya da nasıl adlandırılacağına dair bir kural vermez. Yalnız testlerin kodla aynı kaynak paketine konduğunu söyler [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js) ve JUnit örneğinde `testBug609972` gibi hata numarasıyla adlandırılmış bir testi yorumsuz gösterir [sayfa 254](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-254.js).
- Kitap, bir hata bulununca önce onu gösteren testi yazmayı ayrı bir kural olarak vermez. Bu, başarısız bir birim testi yazılmadıkça üretim kodu yazılmamasını isteyen birinci yasadan çıkarılabilir [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js); Martin de `SerialDate`'te hatayı önce kapalı bir testle gösterir, sonra düzeltir [sayfa 268–269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js).

## İlişkiler

- **hizmet eder:** [Testlere aynı özeni göster](../../give-tests-the-same-care.md) — Test kapsamı ne kadar yüksekse koddaki değişiklikten duyulan korku o kadar azdır (9. bölüm Birim Testleri: Testler -likleri Mümkün Kılar, [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js)).
- **hizmet eder:** [İyileştirmeden önce anla](../../understand-before-improving.md) — Martin `SerialDate`'i tümüyle anlamak ve yeniden düzenlemek için çok daha geniş bir test kapsamı gerektiğini söyler [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js).
