---
type: İlke
title: Blokların içi tek satırdır
description: if, else ve while bloklarının içi tek satır olmalıdır ve bu satır muhtemelen adı açıklayıcı bir fonksiyon çağrısıdır; fonksiyon iç içe yapı barındıracak kadar büyük olmamalı, girinti bir ya da iki düzeyi geçmemelidir.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Bloklar ve Girintileme (sayfa 35)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T12:34:35Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T12:47:17Z" }
status: stable
---

## Ders

**`if`, `else`, `while` ve benzeri blokların içi tek satır olmalıdır. Muhtemelen bu satır bir fonksiyon çağrısıdır** [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js).

## Kitap ne diyor?

- **Küçüklüğün sonucu.** Martin bunu küçüklük kuralının bir sonucu olarak sunar: küçüklük, blokların içinin tek satır olması gerektiği anlamına gelir (3. bölüm, Bloklar ve Girintileme, [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js)).
- **Çağrı belge olur.** Bu hem kapsayan fonksiyonu küçük tutar hem de belgeleyici bir değer katar, çünkü blokta çağrılan fonksiyonun güzel, açıklayıcı bir adı olabilir [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js).
- **Girinti bir ya da iki.** Buradan fonksiyonların iç içe yapıları barındıracak kadar büyük olmaması gerektiği çıkar. Bu yüzden bir fonksiyonun girinti düzeyi bir ya da ikiden fazla olmamalıdır; bu da fonksiyonu okumayı ve anlamayı kolaylaştırır [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js).
- **Örnek.** Bölümün kısaltılmış örneğinde `if` bloğu tek bir çağrıdır: `if (isTestPage(pageData)) includeSetupAndTeardownPages(pageData, isSuite);` [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js).

## Plan yaparken

- Yeni `if`, `else` ya da `while` bloğunun içi tek satır mı? Değilse içerik, adı açıklayıcı bir fonksiyona çıkarılabilir mi? [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js)
- Fonksiyonun girintisi ikinci düzeyi geçiyor mu? [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js)

## Çiğnendiğini gösteren işaretler

- Birkaç satırlık `if`, `else` ya da `while` blokları [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js).
- İç içe yapılar barındıran, girintisi ikiden derine inen fonksiyon [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js).

## İlişkiler

- **dayanır:** [Fonksiyon küçüktür](small-functions.md) — Kitap blokların tek satır olmasını küçüklük kuralından çıkarır [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js).
