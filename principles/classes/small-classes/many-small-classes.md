---
type: İlke
title: Sistem az sayıda büyük değil, çok sayıda küçük sınıftan kurulur
description: Çok sayıda küçük sınıfı olan bir sistemin öğrenilecek parçası, az sayıda büyük sınıfı olandan fazla değildir; fark, aletlerin etiketli küçük çekmecelere mi yoksa birkaç dolu çekmeceye mi konduğudur. Amaç, geliştiricinin nereye bakacağını bilmesi ve yalnız etkilenen karmaşıklığı anlamasıdır. Ama küçük tutma çabası da aşırıya kaçabilir; anlamsız dogmalara direnilmelidir.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Tek Sorumluluk İlkesi (sayfa 139–140); 12. bölüm Ortaya Çıkış (Jeff Langr): Küçük Sınıflar ve Metotlar (sayfa 176)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:10:40Z" }
status: draft
---

## Ders

**Kitabın tercihi birkaç büyük sınıf değil, çok sayıda küçük sınıftır. Bu sınıfların her biri tek bir sorumluluğu sarar, tek bir değişme nedeni taşır ve sistemin istenen davranışını birkaç komşusuyla birlikte üretir** (10. bölüm Sınıflar, Jeff Langr ile birlikte: Tek Sorumluluk İlkesi, [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js)).

## Kitap ne diyor?

- **Büyük resim korkusu.** Birçok geliştirici, çok sayıda küçük sınıfın büyük resmi anlamayı zorlaştıracağından, bir işi anlamak için sınıftan sınıfa dolaşmak gerekeceğinden çekinir [sayfa 139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js).
- **Aynı sayıda parça.** Kitaba göre çok sayıda küçük sınıfı olan bir sistemin hareketli parçası, birkaç büyük sınıfı olandan fazla değildir; öğrenilecek şey aynıdır. Soru, aletlerin her biri iyi tanımlanmış ve etiketlenmiş küçük çekmecelerde mi yoksa her şeyin atıldığı birkaç çekmecede mi durmasının tercih edildiğidir [sayfa 139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js).
- **Nereye bakılacağını bilmek.** Karmaşıklığı düzenlemenin öncelikli amacı, geliştiricinin nereye bakacağını bilmesi ve bir anda yalnız doğrudan etkilenen karmaşıklığı anlamasıdır. Büyük, çok amaçlı sınıflar ise o an bilinmesi gerekmeyen pek çok şeyin içinden geçmeyi dayatır [sayfa 139–140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js).

## Plan yaparken

- Değişikliği yapacak geliştirici hangi sınıfa bakacağını bilebilecek mi, yoksa ilgisiz ayrıntıların içinden mi geçecek? [sayfa 139–140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js)

## Çiğnendiğini gösteren işaretler

- O an bilinmesi gerekmeyen pek çok şeyi okumayı gerektiren büyük, çok amaçlı sınıf [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js).

## Aşırıya kaçma

- Jeff Langr'a göre sınıfları ve metotları küçük tutma çabası gereğinden fazla minik sınıf ve metot üretebilir. Yüksek sınıf ve metot sayıları da bazen anlamsız dogmaların sonucudur: her sınıfa bir arayüz isteyen kodlama standardı ya da alanları ve davranışı hep ayrı veri ve davranış sınıflarına bölmekte diretmek gibi. Bu dogmalara direnilmelidir. Sınıf ve metot sayısını düşük tutmak basit tasarımın en düşük öncelikli kuralıdır (12. bölüm Ortaya Çıkış, Jeff Langr: Küçük Sınıflar ve Metotlar, [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)).

## İlişkiler

- **dayanır:** [Sınıfın değişmek için tek bir nedeni olmalıdır](single-responsibility.md) — Çok sayıda küçük sınıfın her biri tek bir sorumluluğu kapsüller ve değişmek için tek bir nedeni vardır [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js).
