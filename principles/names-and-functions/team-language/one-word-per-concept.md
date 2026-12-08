---
type: İlke
title: Bir kavram, bir sözcük
description: Bir soyut kavram için tek sözcük seçilip ona bağlı kalınır; aynı sözcük iki ayrı anlam için kullanılmaz, benzer işler benzer adlarla yapılır.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger): Her Kavram İçin Tek Kelime Seçin, Kelime Oyunlarından Kaçının (sayfa 26–27); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Tutarsızlık (sayfa 292)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T12:31:36Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T14:46:11Z" }
status: stable
---

## Ders

**Bir soyut kavram için bir sözcük seçilir ve ona bağlı kalınır. Aynı sözcük iki ayrı amaç için kullanılmaz** [sayfa 26](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-26.js).

## Kitap ne diyor?

- **Tek sözcük.** Farklı sınıflarda eşdeğer metotların `fetch`, `retrieve` ve `get` diye adlandırılması kafa karıştırır (2. bölüm, Her Kavram İçin Tek Kelime Seçin, [sayfa 26](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-26.js)).
- **Tutarlı sözlük.** Tutarlı bir sözlük, kodu kullanacak programcılar için büyük bir kolaylıktır. Aynı projede `DeviceManager`, `ProtocolController` ve `Driver` olabilir; kitap, benzer kavramlar için neden `Controller` ya da `Manager` gibi aynı sözcüğün kullanılmadığını sorar [sayfa 26](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-26.js).
- **Kelime oyunu yok.** Aynı sözcüğü iki farklı fikir için kullanmak aslında bir kelime oyunudur. Birçok sınıftaki `add` metotlarının parametre listeleri ve dönüş değerleri anlamca eşdeğerse sorun yoktur. Ama tek parametresini bir koleksiyona koyan yeni bir metoda tutarlı görünsün diye `add` demek kelime oyunu olur; anlam farklı olduğu için `insert` ya da `append` gibi bir ad seçilir (Kelime Oyunlarından Kaçının, [sayfa 26–27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-26.js)).
- **Göz gezdirilecek kod.** Yazar olarak amaç, kodu olabildiğince kolay anlaşılır kılmaktır: kod yoğun bir inceleme değil, hızlı bir göz gezdirme istemelidir [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js).
- **Tutarsızlık kokusu.** Martin'e göre bir işi belli bir yolla yaptıysan benzer bütün işleri de aynı yolla yap; bu, en az sürpriz ilkesine dayanır. Seçilen kurallara dikkat edilir ve seçildikten sonra onlara uymaya devam edilir. Bir metodun adı `processVerificationRequest` ise başka istek türlerini işleyen metotlar da `processDeletionRequest` gibi benzer adlar alır. Bu basit tutarlılık güvenilir biçimde uygulandığında kodu çok daha kolay okunur ve değiştirilir kılabilir (17. bölüm, Genel Kurallar: Tutarsızlık, [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js)).

## Plan yaparken

- Bu kavram için kod tabanında zaten bir sözcük var mı? Yeni ad onu mu kullanıyor? [sayfa 26](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-26.js)
- Yeni metot, aynı adı taşıyan metotlarla anlamca eşdeğer mi? Değilse başka bir ad seçildi mi? [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js)
- Benzer işler benzer adlarla mı yapılıyor? [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js)

## Çiğnendiğini gösteren işaretler

- Aynı işi yapan metotların sınıftan sınıfa `fetch`, `retrieve`, `get` diye değişmesi [sayfa 26](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-26.js).
- Anlamı farklı olduğu hâlde tutarlı görünsün diye aynı adı taşıyan metot [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js).

## Aşırıya kaçma

- Tutarlılık, anlamı farklı işleri aynı ada zorlamak değildir: anlam farklıysa ad da farklı olur [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js).
