---
type: İlke
title: Koşul adıyla ve olumlu söylenir
description: Mantıksal bir ifade, amacını anlatan bir fonksiyona çıkarılır; koşul mümkünse olumlu kurulur, çünkü olumsuz ifadeler biraz daha zor anlaşılır.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Koşulları Kapsülleyin (sayfa 301), Olumsuz Koşullardan Kaçının (sayfa 302)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T12:34:35Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T12:47:17Z" }
status: stable
---

## Ders

**Koşulun amacını anlatan fonksiyonlar çıkarılır** [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js). **Mümkün olduğunda koşullar olumlu ifade edilir** [sayfa 302](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-302.js).

## Kitap ne diyor?

- **Mantık bağlamsız bile zordur.** Mantıksal bir ifadeyi anlamak, onu bir `if` ya da `while` içinde görmeden bile yeterince zordur. `if (shouldBeDeleted(timer))`, `if (timer.hasExpired() && !timer.isRecurrent())` ifadesine tercih edilir (17. bölüm, Genel Kurallar: Koşulları Kapsülleyin, [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js)).
- **Olumsuz biraz daha zor.** Olumsuz ifadeler olumlulara göre biraz daha zor anlaşılır. `if (buffer.shouldCompact())`, `if (!buffer.shouldNotCompact())` ifadesine tercih edilir (Olumsuz Koşullardan Kaçının, [sayfa 302](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-302.js)).

## Plan yaparken

- `if` ya da `while` içindeki mantıksal ifade amacını söylüyor mu? Söylemiyorsa amacını anlatan bir fonksiyona çıkarılabilir mi? [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js)
- Koşul olumsuz kurulmuş mu? Olumlu kurulabilir mi? [sayfa 302](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-302.js)

## Çiğnendiğini gösteren işaretler

- `&&` ve `!` ile kurulmuş, amacını söylemeyen bir koşul [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js).
- Olumsuz adlı bir metodun olumsuzlanması: `!buffer.shouldNotCompact()` [sayfa 302](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-302.js).
