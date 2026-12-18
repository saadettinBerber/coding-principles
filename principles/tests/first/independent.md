---
type: İlke
title: Testler birbirinden bağımsızdır
description: Hiçbir test bir sonrakinin koşullarını hazırlamaz; her test tek başına ve istediğiniz herhangi bir sırada koşturulabilir. Birbirine bağlı testlerde ilk başarısızlık bir zincir başlatır, teşhisi zorlaştırır ve sonraki testlerin yakalayacağı kusurları gizler.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: F.I.R.S.T., Bağımsız (sayfa 132)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:31:49Z" }
status: draft
---

## Ders

**Testler birbirine dayanmaz; her biri tek başına ve istediğiniz herhangi bir sırada koşturulabilmelidir** [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).

## Kitap ne diyor?

- **Başarısızlık zinciri.** Bağımlı testlerde ilk başarısızlık arkasından başkalarını getirir; teşhis zorlaşır ve sonraki testlerin yakalayacağı kusurlar gizlenir (9. bölüm Birim Testleri: F.I.R.S.T., Bağımsız, [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js)).

## Plan yaparken

- Yeni test, başka bir testin bıraktığı duruma mı dayanıyor? [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js)
- Testler tek başına ve herhangi bir sırada koşturulabiliyor mu? [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js)

## Çiğnendiğini gösteren işaretler

- Başka bir testin hazırladığı koşullara dayanan test [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).
- Bir test kırılınca ardından gelen başarısızlık zinciri [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).
