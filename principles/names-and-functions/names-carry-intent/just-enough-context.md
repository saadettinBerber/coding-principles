---
type: İlke
title: "Bağlam: ne eksik ne fazla"
description: Ad, okuyucunun ihtiyaç duyduğu kadar bağlam taşır; bağlamı iyi adlandırılmış bir sınıf, fonksiyon ya da ad alanı verir, gereğinden fazlası gürültüdür.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger): Anlamlı Bağlam Ekleme, Gereksiz Bağlam Eklemeyin (sayfa 27–30), Anlamlı Ayrımlar Yapın (sayfa 21)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T11:16:14Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T11:31:01Z" }
status: stable
---

## Ders

**Ada, okuyucunun ihtiyaç duyduğu kadar bağlam verilir, fazlası verilmez** [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js), [sayfa 30](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-30.js). Bağlam, adları iyi adlandırılmış bir sınıfa, fonksiyona ya da ad alanına koyarak verilir. Önek ancak gerekirse son çare olarak kullanılır [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js).

## Kitap ne diyor?

- **Adların çoğu tek başına anlam taşımaz.** Bağlamı vermenin yolu, onları iyi adlandırılmış bir sınıfa, fonksiyona ya da ad alanına koymaktır. Önek gerekirse son çare olarak kullanılır (2. bölüm, Anlamlı Bağlam Ekleme, [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js)).
- **Adres örneği.** `state` tek başına görülünce bir adresin parçası olduğu anlaşılmayabilir. `addrState` en azından daha büyük bir yapıya ait olduğunu gösterir. Daha iyisi bir `Address` sınıfıdır; o zaman derleyici bile bilir [sayfa 28](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-28.js).
- **Örtük bağlam açık yapılır.** `printGuessStatistics` içindeki `number`, `verb` ve `pluralModifier` ancak bütün fonksiyon okununca anlaşılır. Bir yol, bu değişkenleri `GuessStatisticsMessage` adlı bir sınıfın alanları yapmaktır. Bağlam örtüktür, açık hâle getirilmelidir [sayfa 28–29](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-28.js).
- **Gereksiz önek gürültüdür.** "Gas Station Deluxe" uygulamasında her sınıfa `GSD` öneki koymak otomatik tamamlamaya zarar verir: `G` yazınca sistemdeki bütün sınıflar listelenir (2. bölüm, Gereksiz Bağlam Eklemeyin, [sayfa 29](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-29.js)).
- **Gerekenden fazla bağlam eklenmez.** Açık kaldıkları sürece kısa adlar genellikle uzunlardan iyidir. `accountAddress` ve `customerAddress`, `Address` nesneleri için iyi adlardır, ama sınıf adı olarak zayıf kalabilir [sayfa 30](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-30.js).

## Plan yaparken

- Değişken tek başına görülse okuyucu onun hangi büyük kavrama ait olduğunu anlar mı? [sayfa 28](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-28.js)
- Bağlamı önek yerine bir sınıf, fonksiyon ya da ad alanı taşıyabilir mi? [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js)
- Her sınıfa aynı uygulama öneki mi ekleniyor? [sayfa 29](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-29.js)

## Çiğnendiğini gösteren işaretler

- Uzun bir fonksiyon boyunca kullanılan ve ancak birlikte anlam taşıyan birkaç değişken [sayfa 28](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-28.js).
- Her sınıfta aynı uygulama öneki [sayfa 29](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-29.js).
- Sınıf adı olarak kullanılan, nesne adına benzeyen `accountAddress` gibi bir ad [sayfa 30](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-30.js).

## Aşırıya kaçma

- Önek son çare olarak kabul edilir [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js). Gerçek bir ayrım taşıyan önekler de sorun değildir [sayfa 21](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-21.js).

## İlişkiler

- **hizmet eder:** [Ad, sorulara cevap verir](names-answer-questions.md) — Örtük bağlamı açık yapmak, adın "örtüklük" sorununu çözer [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js), [sayfa 28](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-28.js).
