---
type: İlke
title: Çok biçimli olabilecek fonksiyon statik yapılmaz
description: Math.max gibi verisini yalnız argümanlarından alan ve çok biçimli olmasının neredeyse hiç istenmeyeceği fonksiyon statik olabilir. Ama çok biçimli olması istenebilecek bir fonksiyon statik yapılmamalıdır; genel olarak statik olmayan metotlar tercih edilir, kararsız kalınınca fonksiyon statik yapılmaz.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Uygunsuz Statik (sayfa 296)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:18:24Z" }
status: draft
---

## Ders

**Kitabın genel tavsiyesi statik olmayan metottan yanadır; emin olunamayan durumda da fonksiyon statik yapılmaz. Statik kalacak bir fonksiyon için, ileride çok biçimli davranması gerekmeyeceğinden emin olmak gerekir** (17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Uygunsuz Statik, [sayfa 296](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-296.js)).

## Kitap ne diyor?

- **İyi bir statik.** `Math.max(double a, double b)` tek bir örnek üzerinde çalışmaz; bütün verisini iki argümanından alır ve çok biçimli olmasının istenmesi neredeyse olanaksızdır [sayfa 296](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-296.js).
- **Görünüşte makul bir statik.** Ücret hesaplayan statik bir fonksiyon da bir nesne üzerinde çalışmaz ve verisini argümanlarından alır. Ama fazla mesaili ya da düz saatlik gibi farklı hesaplama algoritmaları istenebileceği için çok biçimli olmasının istenmesi makul bir olasılıktır; bu yüzden statik olmamalıdır [sayfa 296](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-296.js).

## Plan yaparken

- Statik yapılacak fonksiyonun ileride farklı algoritmalarla çalışması, yani çok biçimli olması istenebilir mi? [sayfa 296](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-296.js)

## Çiğnendiğini gösteren işaretler

- Farklı hesaplama kurallarına göre değişebilecek bir iş için yazılmış statik fonksiyon [sayfa 296](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-296.js).

## Aşırıya kaçma

- Her statik fonksiyon yanlış değildir: verisini yalnız argümanlarından alan ve çok biçimli olmasının neredeyse hiç istenmeyeceği `Math.max` gibi bir fonksiyonu nesneye bağlamak, kitabın deyişiyle saçma olurdu [sayfa 296](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-296.js).
