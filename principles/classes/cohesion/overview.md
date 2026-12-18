---
type: Konu
title: Bütünlüğü korumak küçük sınıflar doğurur
description: Sınıfın her metodu değişkenlerinden en az birini işlemelidir ve bütünlüğün yüksek olması istenir. Yalnız bazı metotların kullandığı değişkenler çoğalınca bu neredeyse her zaman büyük sınıftan çıkmaya çalışan başka bir sınıf olduğunu gösterir; bütünlüğünü kaybeden sınıf bölünür. Kitabın örneğinde bölme, testler altında küçük adımlarla yapılır.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Bütünlük, Bütünlüğü Korumak Çok Sayıda Küçük Sınıf Doğurur (sayfa 140–146); 3. bölüm Fonksiyonlar: Böyle Fonksiyonları Nasıl Yazarsınız? (sayfa 49)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:12:29Z" }
status: draft
---

## Soru

**Bir sınıfın değişkenleri ve metotları ne zaman birbirine aittir, bütünlük azalınca ne yapılır?**

## Ders

**Kitaba göre bütünlüğün yüksek olması istenir; yüksek bütünlük, sınıfın metotlarının ve değişkenlerinin birbirine dayandığı ve birlikte mantıksal bir bütün oluşturduğu anlamına gelir** [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js). Sınıflar bütünlüğünü kaybedince bölünür; büyük bir fonksiyonu küçüklere ayırmak çoğu zaman birkaç küçük sınıfı ayırma fırsatı da verir [sayfa 141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js). Kitabın `PrintPrimes` örneğinde bu bir yeniden yazma değildi; testler altında küçük adımlarla yapıldı [sayfa 146](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-146.js).

◇ Konunun kaynağı 10. bölüm Sınıflar'ın Bütünlük ve Bütünlüğü Korumak Çok Sayıda Küçük Sınıf Doğurur başlıklarıdır. `PrintPrimes` örneğini sınıf bölmenin genel yöntemi gibi okumak bizim çıkarımımızdır; Martin 3. bölümde de sınıfları testler geçmeye devam ederken ayırdığını söyler [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js).

## İlkeler

1. [Sınıfın metotları değişkenlerini paylaşır](cohesion.md): Genel olarak metot ne kadar çok değişkeni işlerse sınıfına o kadar bütünlüklüdür.
2. [Bütünlüğünü kaybeden sınıf bölünür](split-when-cohesion-is-lost.md): Belirli değişkenleri paylaşan birkaç fonksiyon kendi başına bir sınıftır.
3. [Sınıflar testler geçmeye devam ederken ayrılır](split-under-tests.md): Örnekte önce davranışı doğrulayan testler yazıldı, sonra küçük adımlarla bölündü.

## ◇ Kitabın söylemedikleri

- Kitap bütünlüğü sayıyla ölçen bir yöntem vermez; ölçüyü bir metodun işlediği değişken sayısıyla sözle tarif eder [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js).
- Kitap, bölünen sınıfların hangi pakete ya da modüle konacağına dair bir kural vermez; örnekte üç sınıf da özgün `literatePrimes` paketinde kalır [sayfa 143](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-143.js).

## İlişkiler

- **dayanır:** [Küçük adımlarla iyileştir](../../refine-through-small-steps.md) — `PrintPrimes` önce davranışını doğrulayan bir test paketiyle sarıldı, sonra her birinden sonra program çalıştırılan çok sayıda küçük değişiklikle üç sınıfa ayrıldı [sayfa 146](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-146.js).
