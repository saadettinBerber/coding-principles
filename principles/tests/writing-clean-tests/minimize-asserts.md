---
type: İlke
title: Testteki assert sayısı en aza indirilir
description: Her testte tek assert isteyen düşünce okulunun kuralı iyi bir kılavuzdur, katı bir kural değildir; tek assert'e bölmek tekrar ve fazla mekanizma getiriyorsa Martin birden fazla assert'ü yeğler. Söylenebilecek en iyi şey, assert sayısının en aza indirilmesidir.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Test Başına Tek Assert, Test Başına Tek Kavram (sayfa 130–132)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:10:49Z" }
status: draft
---

## Ders

**Bir testteki assert sayısı en aza indirilmelidir** [sayfa 131](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-131.js). Martin tek assert kuralını iyi bir kılavuz sayar, ama bir testte birden fazla assert kullanmaktan çekinmez [sayfa 131](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-131.js).

## Kitap ne diyor?

- **Düşünce okulu.** Bir düşünce okuluna göre her JUnit test fonksiyonunda tek bir assert olmalıdır. Kural aşırı katı görünebilir, ama avantajı ortam denetimi testlerinde görülür: her test hızla anlaşılan tek bir sonuca varır (9. bölüm Birim Testleri: Test Başına Tek Assert, [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js)).
- **Bölmek tekrar getirir.** XML yanıtını sınayan test (Listing 9-2), her biri kendi doğrulaması olan iki teste bölünebilir (Listing 9-7). Ama böyle bölmek çok tekrar eden kod üretir [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js).
- **Tekrarı gidermek fazla mekanizma ister.** Tekrar, Şablon Metot (Template Method) deseniyle ya da ortak kısımları `@Before` fonksiyonuna taşıyan ayrı bir test sınıfıyla giderilebilir. Martin bunu böyle küçük bir sorun için fazla mekanizma bulur ve Listing 9-2'deki birden fazla assert'ü yeğler [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js).
- **Kılavuz, kural değil.** Martin tek assert kuralını iyi bir kılavuz sayar ve genellikle onu destekleyen bir test dili kurmaya çalışır, ama birden fazla assert'ten çekinmez [sayfa 131](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-131.js).

## Plan yaparken

- Testteki assert'lerin sayısı en aza inmiş mi? [sayfa 131](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-131.js)
- Tek assert'e bölmek tekrar getiriyor mu, tekrarı gidermek de kalıtım gibi fazla mekanizma istiyor mu? [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js)

## Çiğnendiğini gösteren işaretler

- ◇ Aynı kavram için gereğinden çok assert sıralayan ve hızla anlaşılan tek bir sonuca varmayan test. Kitap tek assert'ün avantajını testlerin hızla anlaşılan tek bir sonuca varmasında görür [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js) ve kavram başına assert sayısının en aza indirilmesini önerir [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).

## Aşırıya kaçma

- Tek assert katı bir kural gibi uygulanmaz. Bölmek çok tekrar üretiyor ve tekrarı gidermek böyle küçük bir sorun için fazla mekanizma istiyorsa Martin birden fazla assert'ü yeğler [sayfa 130–131](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js).

## İlişkiler

- **dayanır:** [Her test tek bir kavramı sınar](one-concept-per-test.md) — Sorun birden fazla assert değil, birden fazla kavramdır; muhtemelen en iyi kural, kavram başına assert sayısını en aza indirmek ve her testte tek kavram sınamaktır [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).
