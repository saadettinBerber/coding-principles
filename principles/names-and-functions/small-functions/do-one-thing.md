---
type: İlke
title: Fonksiyon tek iş yapar
description: Fonksiyon yalnız adının bir soyutlama düzeyi altındaki adımları yapıyorsa tek iş yapıyordur; içinden adı kodunu yeniden söylemeyen bir fonksiyon çıkarılabiliyorsa ya da bölümlere ayrılıyorsa birden fazla iş yapıyordur.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Tek Bir Şey Yap, Fonksiyon İçindeki Bölümler (sayfa 35–36); 4. bölüm Yorumlar (sayfa 71–72); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Fonksiyonlar Tek Bir Şey Yapmalı (sayfa 302)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T12:34:35Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T12:47:17Z" }
status: stable
---

## Ders

**Bir fonksiyon yalnız, belirtilen adının bir düzey altındaki adımları yapıyorsa tek bir şey yapıyordur** [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js). Fonksiyon yazmanın nedeni de daha büyük bir kavramı, yani fonksiyonun adını, bir sonraki soyutlama düzeyindeki adımlara ayırmaktır [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js).

## Kitap ne diyor?

- **Eski öğüt, zor soru.** Otuz yılı aşkın süredir şu ya da bu biçimde dile getirilen öğüde göre fonksiyon tek bir şey yapmalı, onu iyi yapmalı ve yalnız onu yapmalıdır. Sorun, "tek şey"in ne olduğunu bilmenin zor olmasıdır (3. bölüm, Tek Bir Şey Yap, [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js)).
- **Üç adım, tek iş.** Kısaltılmış örnek üç iş yapıyor gibi görünür: sayfanın test sayfası olup olmadığına bakar, öyleyse kurulum ve temizlik sayfalarını ekler, sayfayı HTML olarak üretir [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js). Bu üç adım fonksiyonun adından bir soyutlama düzeyi aşağıdadır; bu yüzden fonksiyon tek iş yapar [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js). Dokuz satırlık önceki hâlin ise iki soyutlama düzeyi vardır; bunu, onun küçültülebilmesi kanıtlar [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js).
- **Çıkarma sınavı.** Bir fonksiyonun içinden, adı uygulamasını yalnızca yeniden söylemeyen başka bir fonksiyon çıkarabiliyorsanız, o fonksiyon birden fazla iş yapıyordur. Kitap bunu tek işi anlamanın "bir başka yolu" olarak verir [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js).
- **Bölümler belirtidir.** Bir fonksiyonun bildirimler, ilk değer atamaları ve eleme gibi bölümlere ayrılması, birden fazla iş yaptığının açık bir belirtisidir. Tek iş yapan fonksiyon mantıklı biçimde bölümlere ayrılamaz (Fonksiyon İçindeki Bölümler, [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js)). Kitabın gösterdiği `generatePrimes` örneği 4. bölümdedir ve orada kötü kodlama ve yorumlama biçimine örnek olarak verilir. Bölümleri yorum satırlarıyla ayrılmıştır (4. bölüm Yorumlar, [sayfa 71–72](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-71.js)).
- **Bölümlü fonksiyon bölünür.** Birden çok bölümü olan ve bir dizi işlem yapan fonksiyonlar yazmak çoğu zaman cazip gelir. Bu tür fonksiyonlar birden fazla iş yapar ve her biri tek iş yapan daha küçük fonksiyonlara dönüştürülmelidir (17. bölüm, Genel Kurallar: Fonksiyonlar Tek Bir Şey Yapmalı, [sayfa 302](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-302.js)). Kitabın örneğinde çalışanları dolaşan, her birine ödeme yapılıp yapılmayacağına bakan ve ödemeyi yapan bir `pay()` fonksiyonu üç iş yapar. Kitaba göre bu kod `pay()`, `payIfNecessary` ve `calculateAndDeliverPay` olarak yazılsaydı daha iyi olurdu; bunların her biri tek iş yapar [sayfa 302](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-302.js).

## Plan yaparken

- Fonksiyonun adımları adının bir düzey altında mı? [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js)
- İçinden, adı kodu yalnızca yeniden söylemeyen bir fonksiyon çıkarılabilir mi? [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js)
- Fonksiyon bölümlere ayrılıyor mu? [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js)

## Çiğnendiğini gösteren işaretler

- Bildirimler, ilk değer atamaları gibi bölümlere ayrılmış bir fonksiyon [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js).
- Kitabın `pay()` örneğindeki gibi, çalışanları dolaşan, her birine ödeme gerekip gerekmediğine bakan ve ödemeyi de yapan fonksiyon [sayfa 302](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-302.js).

## Aşırıya kaçma

- Adı yalnız kodu yeniden söyleyen bir fonksiyon çıkarmak düzeyi değiştirmez. Kısaltılmış örnekteki `if`'i `includeSetupsAndTeardownsIfTestPage` adlı bir fonksiyona çıkarmak kodu yalnızca yeniden söyler; o örneği anlamlı biçimde küçültmek çok zordur [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js).

## İlişkiler

- **dayanır:** [Fonksiyonda tek soyutlama düzeyi](one-level-of-abstraction.md) — Fonksiyonların tek bir şey yaptığından emin olmak için içlerindeki ifadelerin hepsinin aynı soyutlama düzeyinde olması gerekir [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js).
