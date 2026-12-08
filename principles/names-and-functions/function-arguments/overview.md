---
type: Konu
title: Fonksiyon argümanları
description: Argümanlar kavramsal güç gerektirir ve testi zorlaştırır; sayıları az tutulur. Tek argümanlı fonksiyon soru, dönüşüm ya da olay biçimine uyar; bayrak yerine iki fonksiyon yazılır; iki ve üç argümanın bedeli vardır; birlikte gelen argümanlar büyük olasılıkla bir kavramın parçasıdır ve iyi bir ad argümanları anlatmaya yardım eder.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Fonksiyon Argümanları ve alt başlıkları (sayfa 40–43, 50–51); 10. bölüm Sınıflar (Jeff Langr ile birlikte) (sayfa 135, 140–141); 14. bölüm Ardışık İyileştirme (sayfa 231); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 278); 17. bölüm Kokular ve Sezgisel Kurallar, Fonksiyonlar (sayfa 288) ve Genel Kurallar (sayfa 294–295, 306)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T13:21:11Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T17:14:43Z" }
status: stable
---

## Soru

**Kaç argüman olmalı, nasıl verilmeli?**

## Ders

**Bir fonksiyon için ideal argüman sayısı sıfırdır** [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js). Martin'e göre argümanlar zordur ve çok kavramsal güç ister [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js). Test açısından daha da zordurlar: argüman sayısı ikiyi geçince uygun değerlerin her birleşimini sınamak göz korkutucu olabilir [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js). İyi seçilmiş bir ad, fonksiyonun amacını ve argümanlarının sırasını ve amacını açıklamaya çok yardım edebilir [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js).

◇ Konunun ana kaynağı 3. bölümün Fonksiyon Argümanları başlığı ve alt başlıklarıdır. 17. bölümün Fonksiyonlar grubu ve Genel Kurallar grubundaki Seçici Argümanlar başlığı onu tamamlar. Argümanı sınıf alanına çevirmenin bedelini 10. bölüm verir [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js), [sayfa 141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js); bu bölüm Jeff Langr ile birlikte yazılmıştır [sayfa 135](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-135.js). Çıktı argümanlarının ayrıntısı, yan etkiler, komut ile sorgu ayrımı ve null geçirmek bu grubun sonraki konularındadır.

## İlkeler

1. [Argüman sayısı az tutulur](few-arguments.md): Sıfır en iyisidir, sonra bir, hemen ardından iki gelir; üçten mümkün olduğunca kaçınılır, üçten fazlası çok özel bir gerekçe ister.
2. [Tek argümanlı fonksiyon soru, dönüşüm ya da olay biçimine uyar](monadic-forms.md): Okuyucu tek argümanlı fonksiyonda soru ya da dönüşüm bekler; olay biçimi dikkatle kullanılır, bu biçimlere uymayanlardan kaçınılmaya çalışılır.
3. [Bayrak argümanı yerine iki fonksiyon](no-flag-arguments.md): Bayrak, fonksiyonun birden fazla iş yaptığını ilan eder; davranışı seçmek için fonksiyona kod geçirmektense çok sayıda fonksiyona sahip olmak genel olarak daha iyidir.
4. [İki ve üç argümanın bedeli vardır](dyads-and-triads.md): İki argüman tek argümandan zor, üç argüman ikiden belirgin biçimde zor anlaşılır; ikili fonksiyon imkân varsa tek argümanlı biçime çevrilir, üçlü yazmadan önce çok dikkatli düşünülür.
5. [Birlikte gelen argümanlar büyük olasılıkla bir kavramın parçasıdır](argument-objects.md): İki ya da üçten fazla argüman gerekiyor gibiyse, bazıları büyük olasılıkla kendi sınıfına sarılmalıdır.
6. [Fonksiyonun adı argümanlarını anlatmaya yardım eder](verbs-and-keywords.md): Tek argümanlı fonksiyonda ad ile argüman bir fiil–isim çifti kurmalıdır; argümanların adları fonksiyonun adına katılabilir.

## ◇ Kitabın söylemedikleri

- Kitap bazı dillerdeki adlandırılmış argümanlardan söz etmez. Argüman sırasını hatırlama sorununu, argümanların adlarını fonksiyonun adına katan anahtar kelime biçimiyle hafifletir [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js).
- Kitap, bir argümanı sınıf alanına çevirmek ile argüman olarak geçirmek arasındaki seçimi tek bir kurala bağlamaz. Martin örnekte argümanı alana çevirir [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js) ve bunu ikili fonksiyonu teke indirmenin yollarından biri olarak sayar [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js). 10. bölüm ise yalnız birkaç fonksiyon paylaşsın diye tutulan alanların sınıfın bütünlüğünü bozduğunu, o zaman sınıfın bölünmesi gerektiğini söyler [sayfa 141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js).

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Martin örnekteki `StringBuffer`'ı argüman olarak geçirmek yerine sınıf alanı yapar, çünkü argüman olsaydı okuyucular onu her gördüklerinde yorumlamak zorunda kalırdı [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js). `render(true)` gibi bir çağrı zavallı bir okuyucu için kafa karıştırıcıdır [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js); ikinci bir argüman da okuyucuyu kısa bir an duraksatır [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js).
