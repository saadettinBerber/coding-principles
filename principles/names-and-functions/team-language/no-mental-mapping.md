---
type: İlke
title: Okuyucu adı kafasında çevirmez
description: Ad, okuyucunun bildiği başka bir kavrama çevirmesi gereken bir yer tutucu ya da yalnız yazarın anladığı bir şaka olmaz; netlik zekâdan önce gelir.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger): Zihinsel Eşleştirmeden Kaçınmak (sayfa 25), Şirinlik Yapmayın (sayfa 26)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T12:31:36Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T14:46:11Z" }
status: stable
---

## Ders

**Okuyucu, adları kafasında bildiği başka adlara çevirmek zorunda kalmamalıdır** [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js). Profesyonel programcı netliğin her şeyden önce geldiğini bilir ve başkalarının anlayacağı kod yazar [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js).

## Kitap ne diyor?

- **Sorunun kaynağı.** Zihinsel çeviri genellikle adların ne problem alanının ne de çözüm alanının terimlerinden seçilmesinden doğar (2. bölüm, Zihinsel Eşleştirmeden Kaçınmak, [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js)).
- **Tek harfli adlar.** Çoğu bağlamda tek harfli ad kötü bir seçimdir; okuyucunun asıl kavrama çevirmesi gereken bir yer tutucudur. Bir değişkene yalnızca `a` ve `b` dolu olduğu için `c` demekten daha kötü bir gerekçe olamaz [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js).
- **Akıl oyunu.** Zeki insanlar bazen zihinsel hokkabazlık yeteneklerini göstermekten hoşlanır. Kitap alaycı bir dille, `r`'nin "host ve şeması çıkarılmış, küçük harfe çevrilmiş URL" olduğunu güvenilir biçimde aklında tutabilen birinin açıkça çok zeki olması gerektiğini söyler. Zeki programcıyı profesyonelden ayıran farklardan biri, profesyonelin netliğin her şeyden önce geldiğini bilmesidir [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js).
- **Şirinlik yok.** Fazla zekice adları yalnız yazarın mizah anlayışını paylaşanlar, şakayı hatırladıkları sürece akılda tutar. Öğe silen bir fonksiyona `HolyHandGrenade` demek komik olabilir, ama belki `DeleteItems` daha iyidir. `kill()` yerine `whack()`, `abort()` yerine `eatMyShorts()` gibi argo ya da kültüre bağlı şakalar kullanılmaz. Ne demek istiyorsan onu söyle, söylediğini kastet (Şirinlik Yapmayın, [sayfa 26](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-26.js)).

## Plan yaparken

- Ad, okuyucunun ayrıca hatırlaması gereken bir eşleştirme mi istiyor? [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js)
- Ad bir şaka, argo ya da kültüre bağlı bir gönderme mi taşıyor? [sayfa 26](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-26.js)

## Çiğnendiğini gösteren işaretler

- Döngü sayacı olmadığı hâlde anlamı akılda tutulması gereken tek harfli ad (`r`, `c`) [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js).
- `HolyHandGrenade`, `whack()`, `eatMyShorts()` gibi esprili adlar [sayfa 26](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-26.js).

## Aşırıya kaçma

- Kapsamı çok küçükse ve başka bir adla çakışmıyorsa döngü sayacının `i`, `j` ya da `k` olması gelenekseldir ve kabul edilir (ama asla `l` olmaz) [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js).

## İlişkiler

- **dayanır:** [Sözcükler çözüm ya da problem alanından gelir](domain-vocabulary.md) — Zihinsel çeviri genellikle adların ne problem ne de çözüm alanından seçilmesinden doğar [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js).
