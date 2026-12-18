---
type: İlke
title: Veri aktarım nesnesi saf bir veri yapısıdır
description: Public değişkenleri olan ve hiç fonksiyonu olmayan sınıf, veri yapısının en saf hâlidir; veritabanı ya da soketle çalışırken işe yarar ve çoğu zaman veritabanındaki ham veriyi uygulama nesnelerine çeviren aşamaların ilkidir. Aktif kayıt da bir veri yapısı olarak kalır.
tags: [clean-code]
x-book: "Clean Code, 6. bölüm Nesneler ve Veri Yapıları: Veri Aktarım Nesneleri, Aktif Kayıt (sayfa 100–101)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:05:38Z" }
status: draft
---

## Ders

**Kitap, yalnız public alanlardan oluşan ve hiç fonksiyonu olmayan sınıfı veri yapısının en saf biçimi sayar; adı bazen veri aktarım nesnesidir. Veritabanıyla konuşan ya da soketten gelen mesajı çözen kodda bu yapılar çok işe yarar** (6. bölüm Nesneler ve Veri Yapıları: Veri Aktarım Nesneleri, [sayfa 100](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-100.js)).

## Kitap ne diyor?

- **Çevirinin başı.** Kitaba göre veritabanından gelen ham veri uygulama nesnelerine birkaç aşamada çevrilir ve veri aktarım nesneleri çoğu zaman bu zincirin başında durur [sayfa 100](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-100.js).
- **Bean biçimi.** Biraz daha yaygın olan bean biçiminde değişkenler private'tır ve getter ile setter'larla değiştirilir. Martin'e göre bu yarı kapsülleme bazı katı nesne yönelimcileri rahatlatıyor gibi görünür, ama genellikle başka bir yarar sağlamaz [sayfa 100](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-100.js).
- **Aktif kayıt.** Aktif kayıtlar, genellikle `save` ve `find` gibi gezinme metotları da olan özel veri aktarım nesneleridir ve çoğunlukla bir veritabanı tablosunun ya da başka bir veri kaynağının doğrudan karşılığıdır. Kitap onlara veri yapısı gibi davranılmasını, iş kurallarının ayrı nesnelere konmasını ister (Aktif Kayıt, [sayfa 101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js)).

## Plan yaparken

- Veritabanından ya da ağdan gelen ham veri, iş kurallarını taşıyan nesnelerden ayrı bir veri yapısında mı karşılanıyor? [sayfa 100–101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-100.js)

## Çiğnendiğini gösteren işaretler

- Tablonun karşılığı olan bir sınıfa iş kuralı metotları eklenmesi [sayfa 101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js).

## İlişkiler

- **hizmet eder:** [Yarı nesne, yarı veri yapısı melezlerden kaçınılır](avoid-hybrids.md) — Aktif kayda iş kuralı koymak bir melez doğurur; çözüm onu veri yapısı olarak bırakıp iş kurallarını ayrı nesnelere koymaktır [sayfa 101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js).
