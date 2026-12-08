---
type: İlke
title: Birbirine bağlı kod yakın durur
description: Yakından ilişkili kavramlar dikey olarak birbirine yakın tutulur; okuyucuyu dosyalar ve sınıflar arasında zıplatmaktan kaçınılır. Yerel değişkenler kullanıldıkları yere yakın, kısa fonksiyonlarda fonksiyonun başında bildirilir; örnek değişkenleri sınıfın başında, herkesin bildiği tek bir yerdedir. Birbirini çağıran ya da benzer işler yapan fonksiyonlar yakın durur.
tags: [clean-code]
x-book: "Clean Code, 5. bölüm Biçimlendirme: Dikey Mesafe (sayfa 80–84); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 275); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Dikey Ayrım (sayfa 292)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:52:44Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-06T09:08:17Z" }
status: stable
---

## Ders

**Birbiriyle yakından ilişkili kavramlar dikey olarak birbirine yakın tutulmalıdır** [sayfa 80](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-80.js).

## Kitap ne diyor?

- **Okuyucuyu zıplatmamak.** Bir sınıfta bir fonksiyondan ötekine atlayıp dosyalarda aşağı yukarı gezerek fonksiyonların nasıl ilişkili olduğunu anlamaya çalışırken zamanınızı ve zihinsel enerjinizi parçaların nerede olduğunu bulmaya ve hatırlamaya harcarsınız. Okuyucularımızı kaynak dosyalarımız ve sınıflarımız arasında zıplamaya zorlamaktan kaçınmak isteriz. Aralarındaki dikey mesafe, her birinin öbürünün anlaşılması için ne kadar önemli olduğunun bir ölçüsü olmalıdır (5. bölüm Biçimlendirme: Dikey Mesafe, [sayfa 80](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-80.js)). Yakından ilişkili kavramlar çok iyi bir neden olmadıkça ayrı dosyalara bölünmemelidir; korumalı değişkenlerden kaçınılmasının nedenlerinden biri de budur [sayfa 80](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-80.js).
- **Değişken bildirimleri.** Değişkenler kullanıldıkları yere olabildiğince yakın bildirilmelidir. Fonksiyonlarımız çok kısa olduğu için yerel değişkenler her fonksiyonun başında yer almalıdır; döngü denetim değişkenleri genellikle döngü ifadesinin içinde bildirilmelidir [sayfa 80](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-80.js). Nadir durumlarda, biraz uzunca bir fonksiyonda bir değişken bir bloğun başında ya da bir döngünün hemen öncesinde bildirilebilir [sayfa 81](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-81.js). 17. bölüme göre yerel değişkenler ilk kullanımlarının hemen üstünde bildirilmeli ve küçük bir dikey kapsamları olmalıdır; kullanıldıkları yerden yüzlerce satır uzakta bildirilmiş yerel değişkenler istemeyiz. Özel fonksiyonlar ilk kullanımlarının hemen altında tanımlanmalıdır; özel bir fonksiyonu bulmak, ilk kullanımından aşağı doğru taramaktan ibaret olmalıdır (17. bölüm, Genel Kurallar: Dikey Ayrım, [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js)).
- **Örnek değişkenleri.** Örnek değişkenleri ise sınıfın başında bildirilmelidir. Bu, dikey mesafelerini artırmamalıdır, çünkü iyi tasarlanmış bir sınıfta hepsi değilse bile birçok metot onları kullanır. C++'ta örnek değişkenlerini en alta koyan makas kuralı yaygındı; Java'daki yaygın kural ise hepsini sınıfın başına koymaktır. Önemli olan, örnek değişkenlerinin herkesin bildiği tek bir yerde bildirilmesidir. JUnit'in `TestSuite` sınıfında iki örnek değişkeni sınıfın ortasında bildirilmiştir; okuyucu onlara ancak tesadüfen rastlar [sayfa 81](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-81.js).
- **Bağımlı fonksiyonlar.** Bir fonksiyon ötekini çağırıyorsa ikisi dikey olarak yakın durmalıdır ve mümkünse çağıran çağrılanın üstünde olmalıdır. Bu kural güvenilir biçimde izlenirse okuyucular fonksiyon tanımlarının kullanıldıkları yerin hemen ardından geleceğine güvenebilir [sayfa 82](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-82.js).
- **Kavramsal yakınlık.** Bazı kod parçaları öbürlerinin yanında olmak ister; aralarında kavramsal bir yakınlık vardır ve yakınlık ne kadar güçlüyse aralarındaki dikey mesafe o kadar az olmalıdır. Bu yakınlık bir fonksiyonun ötekini çağırması gibi doğrudan bir bağımlılıktan doğabilir; bir grup fonksiyonun benzer bir iş yapmasından da doğabilir. JUnit'in `assertTrue` ve `assertFalse` fonksiyonları ortak bir adlandırma düzenini paylaştıkları ve aynı temel işin çeşitlerini yaptıkları için güçlü bir kavramsal yakınlık taşır; birbirlerini çağırmaları ikinci plandadır [sayfa 84](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-84.js).
- **16. bölümde.** Martin bir tabloyu `SpreadsheetDate`'e taşıyıp taşımamayı tartar. Taşımama gerekçesi tablonun belli bir gerçekleştirime özgü olmamasıdır; öbür yanda `SpreadsheetDate` dışında bir gerçekleştirim olmadığı için tablo kullanıldığı yere yakın taşınmalıdır. Martin'i ikna eden tutarlılıktır: tutarlı olmak için tabloyu özel yapıp `julianDateOfLastDayOfMonth` gibi bir fonksiyonla açmak gerekir, ama kimsenin böyle bir fonksiyona ihtiyacı yok gibi görünür. Üstelik yeni bir `DayDate` gerçekleştirimi gerekirse tablo kolayca `DayDate`'e geri taşınabilir. Bu yüzden Martin tabloyu taşır (16. bölüm SerialDate'i Yeniden Düzenleme, [sayfa 275](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-275.js)).

## Plan yaparken

- Yakından ilişkili kod parçaları birbirine yakın mı, yoksa okuyucu aralarında zıplamak zorunda mı kalacak? [sayfa 80](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-80.js)
- Yerel değişkenler kullanıldıkları yere yakın mı bildiriliyor? [sayfa 80](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-80.js), [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js)
- Örnek değişkenleri herkesin bildiği tek bir yerde mi? [sayfa 81](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-81.js)
- Çağıran fonksiyon, çağırdığı fonksiyonun yakınında ve üstünde mi? [sayfa 82](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-82.js)

## Çiğnendiğini gösteren işaretler

- Sınıfın ortasında, ancak tesadüfen rastlanacak bir yerde bildirilmiş örnek değişkenleri [sayfa 81](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-81.js).
- Kullanıldıkları yerden yüzlerce satır uzakta bildirilmiş yerel değişkenler [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js).
- Okuyucuyu bir fonksiyondan ötekine, dosyalar arasında zıplatan düzen [sayfa 80](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-80.js).

## Aşırıya kaçma

- Yerel değişkenleri fonksiyonun başında bildirme önerisi fonksiyonların çok kısa olmasına dayanır; nadir durumlarda biraz uzunca bir fonksiyonda değişken bir bloğun başında ya da döngünün hemen öncesinde bildirilebilir [sayfa 80](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-80.js), [sayfa 81](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-81.js).
- Kural ayrı dosyalara ait kavramlar için işlemez [sayfa 80](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-80.js).

## İlişkiler

- **dayanır:** [Fonksiyon küçüktür](../small-functions/small-functions.md) — Yerel değişkenlerin fonksiyonun başında durması, fonksiyonların çok kısa olmasına dayanır [sayfa 80](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-80.js).
