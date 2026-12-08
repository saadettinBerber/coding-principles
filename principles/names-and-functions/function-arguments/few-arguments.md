---
type: İlke
title: Argüman sayısı az tutulur
description: İdeal argüman sayısı sıfırdır, sonra bir, hemen ardından iki gelir; üç argümandan mümkün olduğunca kaçınılır, üçten fazlası çok özel bir gerekçe ister ve o zaman bile kullanılmamalıdır. Argümanlar kavramsal güç gerektirir ve testi zorlaştırır.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Fonksiyon Argümanları, Argüman Listeleri (sayfa 40, 43); 14. bölüm Ardışık İyileştirme (sayfa 231); 17. bölüm Kokular ve Sezgisel Kurallar, Fonksiyonlar: Çok Fazla Argüman (sayfa 288); Genel Kurallar: Yapılandırılabilir Veriyi Yüksek Seviyelerde Tutun (sayfa 306)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T13:21:11Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T17:14:43Z" }
status: stable
---

## Ders

**Bir fonksiyon için ideal argüman sayısı sıfırdır. Sonra bir gelir, hemen ardından iki. Üç argümandan mümkün olduğunca kaçınılmalıdır. Üçten fazlası çok özel bir gerekçe ister ve o zaman bile kullanılmamalıdır** [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js).

## Kitap ne diyor?

- **Kavramsal güç.** Martin'e göre argümanlar zordur, çok kavramsal güç ister; bu yüzden örnekten neredeyse hepsini çıkarmıştır. `StringBuffer`'ı argüman olarak geçirmek yerine sınıf alanı yapar, çünkü argüman olsaydı okuyucular onu her gördüklerinde yorumlamak zorunda kalırdı (3. bölüm, Fonksiyon Argümanları, [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js)).
- **Argüman başka düzeyde.** `includeSetupPage()`, `includeSetupPageInto(newPageContent)`'ten kolay anlaşılır. Argüman fonksiyonun adından farklı bir soyutlama düzeyindedir ve okuyucuyu o noktada pek önemli olmayan bir ayrıntıyı, yani `StringBuffer`'ı, bilmeye zorlar [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js).
- **Test birleşimleri.** Argümanlar test açısından daha da zordur. Argüman yoksa bütün birleşimleri sınamak çok kolaydır, bir argümanla pek zor değildir, iki argümanla biraz daha zorlaşır. İkiden fazla argümanla uygun değerlerin her birleşimini sınamak göz korkutucu olabilir [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js).
- **17. bölümdeki sıralama.** Fonksiyonların az sayıda argümanı olmalıdır. En iyisi hiç argüman olmamasıdır; onu bir, iki ve üç izler. Üçten fazlası çok şüphelidir ve önyargıyla kaçınılmalıdır (17. bölüm, Fonksiyonlar: Çok Fazla Argüman, [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js)). ◇ Bu sıralama üçü kabul edilenler arasında sayar; üçten mümkün olduğunca kaçınma isteği 3. bölümdedir [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js).
- **Aynı biçimde işlenen değişken argümanlar tek sayılır.** Değişken sayıdaki argümanların hepsi aynı biçimde işleniyorsa, bunlar tek bir liste argümanına denktir. Bu yüzden `String.format("%s worked %.2f hours.", name, hours)` aslında iki argümanlıdır. Değişken argümanlı fonksiyonlar bir, iki, hatta üç argümanlı olabilir; ama onlara bundan fazla argüman vermek hata olur (Argüman Listeleri, [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js)).
- **Bir örnekte iki argüman bile kirli.** 14. bölümde Martin bir metodu taşımak için iki alanı argüman olarak geçirmesi gerektiğini görür, bunu kirli sayar ve iki yerine bir argüman geçirmeyi tercih eder (14. bölüm Ardışık İyileştirme, [sayfa 231](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-231.js)).

## Plan yaparken

- Yeni ya da değişen fonksiyon üç ya da daha fazla argüman mı alıyor? [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js)
- Argüman, kitabın `StringBuffer` örneğindeki gibi, fonksiyonun adından farklı bir soyutlama düzeyinde bir ayrıntıyı okuyucuya mı taşıyor? [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js)
- Argüman sayısı, sınanacak birleşimleri göz korkutucu hâle getiriyor mu? [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js)

## Çiğnendiğini gösteren işaretler

- Üçten fazla argüman alan fonksiyon [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js), [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js).
- Kitabın `includeSetupPageInto(newPageContent)` örneğindeki gibi, o noktada pek önemli olmayan bir ayrıntıyı argüman olarak taşıyan çağrı [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js).

## Aşırıya kaçma

- Yüksek soyutlama düzeyinde bilinen ve beklenen bir varsayılan ya da yapılandırma değeri alt düzey bir fonksiyona gömülmez; üst düzey fonksiyondan çağrılan alt düzey fonksiyona argüman olarak verilir (17. bölüm, Genel Kurallar: Yapılandırılabilir Veriyi Yüksek Seviyelerde Tutun, [sayfa 306](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-306.js)). ◇ Kitap bu kuralı argüman sayısıyla ilişkilendirmez; bu bankada argüman sayısını azaltma çabasının sınırı olarak anılır.
