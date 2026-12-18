---
type: İlke
title: Yarı nesne, yarı veri yapısı melezlerden kaçınılır
description: Önemli işler yapan fonksiyonları olan ama değişkenlerini doğrudan ya da erişimcilerle açığa koyan melez yapılar, hem yeni fonksiyon hem yeni veri yapısı eklemeyi zorlaştırır; iki dünyanın en kötü yanlarını birleştirir.
tags: [clean-code]
x-book: "Clean Code, 6. bölüm Nesneler ve Veri Yapıları: Melez Yapılar, Aktif Kayıt (sayfa 99, 101)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:05:38Z" }
status: draft
---

## Ders

**Melez yapılar hem yeni fonksiyon hem yeni veri yapısı eklemeyi zorlaştırır; Martin'e göre iki dünyanın en kötü yanlarını birleştirirler ve onlardan kaçınılmalıdır** (6. bölüm Nesneler ve Veri Yapıları: Melez Yapılar, [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js)).

## Kitap ne diyor?

- **Melez nedir?** Hem önemli işler gören fonksiyonları, hem de public değişkenleri ya da değişkenlerini fiilen açan erişimcileri olan yapıdır. Böyle bir yapı, dışarıdaki fonksiyonları onun değişkenlerine bir veri yapısıymış gibi uzanmaya iter. Bir dipnot, buna Fowler'ın Refactoring kitabından gelen adıyla bazen Özellik Kıskançlığı dendiğini ekler [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js). Bkz. [Metot başka sınıfın verisini kıskanmaz](../law-of-demeter/feature-envy.md).
- **Karışık tasarımın belirtisi.** Melezler, yazarının fonksiyonlara karşı mı türlere karşı mı korunması gerektiğinden emin olmadığı ya da bu sorunun farkında bile olmadığı bulanık bir tasarımı gösterir [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js).
- **Aktif kayıtta.** Geliştiriciler sık sık aktif kayıtlara iş kuralı metotları koyup onları nesne gibi kullanmaya çalışır; bu da bir melez doğurur. Çözüm, aktif kaydı veri yapısı olarak bırakmak ve iş kurallarını, iç verisini gizleyen ayrı nesnelere koymaktır (Aktif Kayıt, [sayfa 101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js)).

## Plan yaparken

- Bu sınıf verisini mi açacak, davranışını mı? İkisini birden yapıyorsa, korunmak istenen değişiklik yeni fonksiyon mu yoksa yeni tür mü? [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js)
- İş kuralları, veritabanı tablosunun karşılığı olan aktif kayıt sınıfına mı ekleniyor? [sayfa 101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js)

## Çiğnendiğini gösteren işaretler

- Önemli işler yapan, ama public değişkenleri ya da değişkenlerini fiilen açan erişimcileri de olan sınıf [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js).
- İçine iş kuralı metotları eklenmiş aktif kayıt [sayfa 101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js).

## İlişkiler

- **dayanır:** [Nesne ile veri yapısı neredeyse birbirinin karşıtıdır](data-object-anti-symmetry.md) — Melez, yazarının fonksiyonlara karşı mı türlere karşı mı korunacağını seçmediği bulanık bir tasarımın belirtisidir; iki yapının zor yanlarını birden taşır [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js).
