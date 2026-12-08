---
type: İlke
title: Fonksiyonun adı argümanlarını anlatmaya yardım eder
description: İyi bir ad, fonksiyonun amacını ve argümanlarının sırasını ve amacını açıklamaya çok yardım edebilir; tek argümanlı fonksiyonda ad ile argüman bir fiil–isim çifti kurmalıdır; anahtar kelime biçiminde argümanların adları fonksiyonun adına katılır.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: İkili Fonksiyonlar, Fiiller ve Anahtar Kelimeler (sayfa 42–43); 2. bölüm Anlamlı İsimler (Tim Ottinger): Metot İsimleri (sayfa 25)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T13:21:11Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T17:14:43Z" }
status: stable
---

## Ders

**Bir fonksiyon için iyi ad seçmek, fonksiyonun amacını ve argümanlarının sırasını ve amacını açıklamaya çok yardım edebilir** [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js).

## Kitap ne diyor?

- **Fiil–isim çifti.** Tek argümanlı fonksiyonda fonksiyon ile argüman çok güzel bir fiil–isim çifti kurmalıdır. `write(name)` çok çağrışımlıdır: bu "name" her neyse, "yazılıyor"dur. Daha da iyi bir ad `writeField(name)` olabilir; "name"in bir "alan" olduğunu da söyler (3. bölüm, Fiiller ve Anahtar Kelimeler, [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js)).
- **Anahtar kelime biçimi.** `writeField` adı, fonksiyon adının anahtar kelime biçimine bir örnektir: argümanların adları fonksiyonun adına kodlanır. Örneğin `assertEquals`, `assertExpectedEqualsActual(expected, actual)` olarak yazılsa daha iyi olabilir. Bu, argümanların sırasını hatırlama sorununu büyük ölçüde hafifletir [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js).
- **Argümanı söyleyen fabrika metodu.** ◇ 2. bölümde Ottinger kurucular için benzer bir öneri verir: kurucular aşırı yüklendiğinde argümanları betimleyen adlı statik fabrika metotları kullanılır. `Complex.FromRealNumber(23.0)`, `new Complex(23.0)`'dan genellikle iyidir (2. bölüm Anlamlı İsimler, Tim Ottinger: Metot İsimleri, [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js)).

## Plan yaparken

- Tek argümanlı fonksiyonun adı ile argümanı birlikte bir fiil–isim çifti gibi okunuyor mu? [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js)
- Argümanların sırası karıştırılabiliyorsa, adları fonksiyonun adına katılabilir mi? [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js)

## Çiğnendiğini gösteren işaretler

- Argümanlarının sırası ezberlenmesi gereken fonksiyon. Kitaba göre `assertEquals(expected, actual)`'daki sıra, öğrenilmesi pratik isteyen bir gelenektir [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js); anahtar kelime biçimi bu sorunu büyük ölçüde hafifletir [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js).
