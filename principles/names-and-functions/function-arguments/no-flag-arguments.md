---
type: İlke
title: Bayrak argümanı yerine iki fonksiyon
description: Bir fonksiyona boolean vermek, fonksiyonun birden fazla iş yaptığını ilan eder; davranışı seçen argüman boolean, enum ya da tam sayı olabilir. Genel olarak davranışı seçmek için fonksiyona kod geçirmektense çok sayıda fonksiyon yazmak daha iyidir.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Bayrak Argümanları (sayfa 41, 50–51); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 278); 17. bölüm Kokular ve Sezgisel Kurallar, Fonksiyonlar: Bayrak Argümanları (sayfa 288); Genel Kurallar: Seçici Argümanlar (sayfa 294–295)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T13:21:11Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T17:14:43Z" }
status: stable
---

## Ders

**Bayrak argümanları çirkindir. Bir fonksiyona boolean geçirmek gerçekten berbat bir alışkanlıktır: metodun imzasını hemen karmaşıklaştırır ve fonksiyonun birden fazla iş yaptığını yüksek sesle ilan eder** [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js). Bayrak doğruysa bir şey, yanlışsa başka bir şey yapar [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js).

## Kitap ne diyor?

- **`render(true)`.** Bölümün sonundaki örnekte bayrak kalmıştır: `render(boolean isSuite)` [sayfa 50–51](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-50.js). Martin'e göre `render(true)` çağrısı zavallı bir okuyucu için düpedüz kafa karıştırıcıdır. Fareyi çağrının üzerine getirip imzayı görmek biraz yardım eder, ama fazla değil. Fonksiyon ikiye bölünmeliydi: `renderForSuite()` ve `renderForSingleTest()` (3. bölüm, Bayrak Argümanları, [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js)).
- **17. bölümde.** Boolean argümanlar fonksiyonun birden fazla iş yaptığını yüksek sesle ilan eder; kafa karıştırıcıdırlar ve kaldırılmalıdırlar (17. bölüm, Fonksiyonlar: Bayrak Argümanları, [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js)).
- **Sarkan `false`.** Bir fonksiyon çağrısının sonunda sarkan bir `false` argümanından daha iğrenç pek az şey vardır: ne anlama gelir, `true` olsaydı neyi değiştirirdi? Seçici argümanın amacını hatırlamak zordur; üstelik her seçici argüman birçok fonksiyonu tek fonksiyonda birleştirir. Seçici argümanlar, büyük bir fonksiyonu birkaç küçük fonksiyona bölmekten kaçınmanın tembel bir yoludur (Genel Kurallar: Seçici Argümanlar, [sayfa 294](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-294.js)).
- **`calculateWeeklyPay(boolean overtime)`.** Fazla mesai bir buçuk kat ödeniyorsa `true`, normal saat ücretiyle ödeniyorsa `false` ile çağrılan bu fonksiyonun asıl kusuru, yazarın `straightPay()` ve `overTimePay()` gibi ayrı fonksiyonlar yazma fırsatını kaçırmasıdır [sayfa 294–295](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-294.js).
- **Seçici yalnız boolean değildir.** Seçici argüman enum, tam sayı ya da fonksiyonun davranışını seçmek için kullanılan başka bir türden argüman olabilir. Genel olarak, davranışı seçmek için bir fonksiyona kod geçirmektense çok sayıda fonksiyona sahip olmak daha iyidir [sayfa 295](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-295.js).
- **Biçim seçen bayrak.** 16. bölümde Martin, bir metodun ikizini bayrakla çağırdığı kalıbı yeniden görür. Ona göre bir fonksiyona argüman olarak bayrak geçirmek genellikle kötü bir fikirdir; özellikle de bayrak yalnızca çıktının biçimini seçiyorsa (16. bölüm SerialDate'i Yeniden Düzenleme, [sayfa 278](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-278.js)).

## Plan yaparken

- Yeni fonksiyon davranışını seçen bir boolean, enum ya da tam sayı mı alıyor? [sayfa 294–295](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-294.js)
- Çağrı yerinde tek başına duran bir `true` ya da `false`, ne anlama geldiğini söylüyor mu? [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js), [sayfa 294](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-294.js)
- Bayraklı fonksiyon, her biri tek iş yapan iki fonksiyona bölünebilir mi? [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js)

## Çiğnendiğini gösteren işaretler

- `render(true)` ya da `calculateWeeklyPay(false)` gibi, anlamı imzaya bakmadan anlaşılmayan çağrılar [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js), [sayfa 294](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-294.js).
- Argüman olarak geçirilen bayrak; kitaba göre bu genellikle kötü bir fikirdir, özellikle bayrak yalnızca çıktının biçimini seçiyorsa [sayfa 278](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-278.js).

## Aşırıya kaçma

- Martin bölümün sonundaki örnekte bayrağı bırakır, çünkü çağıranlar bayrağı zaten gönderiyordu ve yeniden düzenlemenin kapsamını o fonksiyon ve altıyla sınırlı tutmak istemişti. Yine de fonksiyonu ikiye bölmeleri gerektiğini söyler [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js).

## İlişkiler

- **dayanır:** [Fonksiyon tek iş yapar](../small-functions/do-one-thing.md) — Bayrak argümanı fonksiyonun birden fazla iş yaptığını yüksek sesle ilan eder [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js).
