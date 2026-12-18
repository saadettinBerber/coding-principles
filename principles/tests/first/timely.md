---
type: İlke
title: Testler zamanında yazılır
description: Birim testi, onu geçirecek üretim kodundan hemen önce yazılır; test sonradan yazılırsa kodun test edilmesi zor çıkabilir, kimi kod test edilemez diye bırakılabilir ya da kod test edilebilir tasarlanmamış olabilir.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Test Güdümlü Geliştirmenin Üç Yasası; F.I.R.S.T., Zamanında (sayfa 122, 133)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:31:49Z" }
status: draft
---

## Ders

**Birim testi, onu geçirecek üretim kodundan hemen önce yazılır** [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js).

## Kitap ne diyor?

- **Sonra yazılan test.** Test sonradan yazılırsa kodun test edilmesi zor çıkabilir; kimi kod test edilemez diye bırakılabilir ya da kod baştan test edilebilir tasarlanmamış olabilir (9. bölüm Birim Testleri: F.I.R.S.T., Zamanında, [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js)).
- **Üç yasayla aynı yön.** Test güdümlü geliştirmenin birinci yasası da başarısız bir birim testi yazılmadıkça üretim kodu yazılmamasını ister (Test Güdümlü Geliştirmenin Üç Yasası, [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js)). ◇ Kitap Zamanında kuralını üç yasaya açıkça bağlamaz; ikisini birlikte okumak bizim çıkarımımızdır.

## Plan yaparken

- Test, onu geçirecek üretim kodundan hemen önce yazılıyor mu? [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js)

## Çiğnendiğini gösteren işaretler

- Sonradan "test edilemeyecek kadar zor" sayılıp testsiz bırakılan üretim kodu [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js).
- Test edilebilir olmayacak biçimde tasarlanmış üretim kodu [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js).

## İlişkiler

- **dayanır:** [Test, üretim kodunun birkaç saniye önünden gider](../why-clean-tests/tests-ahead-of-code.md) — ◇ Kitap iki kuralı birbirine bağlamaz; ama ikisi de testin üretim kodundan önce yazılmasını ister [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js), [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js).
