---
type: İlke
title: Çağrı zincirleri ve geçişli gezinmeden kaçınılır
description: a.getB().getC() gibi, çoğu zaman tren kazası denen çağrı zincirleri genellikle özensiz sayılır ve kaçınılmalıdır. Bir modül yalnız doğrudan iş birlikçilerini bilmeli, sistemin bütün gezinme haritasını bilmemelidir; çok sayıda modül aynı zinciri kullanırsa araya yeni bir nesne koymak zorlaşır ve mimari katılaşır.
tags: [clean-code]
x-book: "Clean Code, 6. bölüm Nesneler ve Veri Yapıları: Tren Kazaları (sayfa 98); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Geçişli Gezinmeden Kaçının (sayfa 306–307)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:07:43Z" }
status: draft
---

## Ders

**Kitabın istediği, bir modülün yalnız kendi doğrudan iş birlikçilerini tanımasıdır: A, B'yi kullanıyor ve B de C'yi kullanıyorsa, A'nın kullanıcıları C'den habersiz kalmalıdır. Hiçbir modül sistemin bütün gezinme haritasını taşımamalıdır** (17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Geçişli Gezinmeden Kaçının, [sayfa 306](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-306.js)).

## Kitap ne diyor?

- **Tren kazası.** Bir dönüş değeri üzerinden ötekine uzanan çağrı zincirleri, art arda bağlanmış vagonları andırdığı için çoğu zaman tren kazası diye anılır. Kitap bu zincirleri genellikle özensiz bir üslup sayar, onlardan kaçınılmasını ve çoğunlukla parçalara ayrılmasını önerir (6. bölüm Nesneler ve Veri Yapıları: Tren Kazaları, [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js)).
- **Parçalamak bilgiyi azaltmaz.** Martin zinciri ara değişkenlere ayırdıktan sonra da modülün aynı iç yapıyı bildiğini belirtir; bu yüzden parçalanmış kod da, türler nesneyse Demeter ihlalidir [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js).
- **Mimari katılaşır.** Pek çok modül `a.getB().getC()` biçimini kullanıyorsa, B ile C arasına bir Q koymak için bütün örnekleri bulup değiştirmek gerekir. Kitaba göre mimariler böyle katılaşır: çok fazla modül mimari hakkında çok fazla şey bilir (Geçişli Gezinmeden Kaçının, [sayfa 306–307](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-306.js)).
- **Utangaç kod.** Kitap bu kurala bazen Demeter yasası dendiğini, Pragmatik Programcıların ise "utangaç kod yazmak" dediğini aktarır. İstenen, doğrudan iş birlikçilerin ihtiyaç duyulan bütün hizmetleri sunmasıdır; çağrılacak metodu bulmak için nesne grafiğinde dolaşmak gerekmemelidir [sayfa 306–307](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-306.js).

## Plan yaparken

- Yeni kod, bir nesneye ulaşmak için başka nesnelerin içinden geçen bir çağrı zinciri kullanıyor mu? [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js)
- Aynı gezinme yolu birçok modülde tekrarlanıyor mu; o yolun ortasına yeni bir nesne girerse kaç yer değişir? [sayfa 306–307](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-306.js)

## Çiğnendiğini gösteren işaretler

- Davranışı olan nesneler üzerinde `a.getB().getC().doSomething()` biçiminde çağrılar [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js), [sayfa 306](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-306.js).
- Bir ara nesne eklemek için sistemin dört bir yanında aynı zincirin aranıp değiştirilmesi [sayfa 307](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-307.js).

## Aşırıya kaçma

- Zincirdeki türler davranışı olmayan veri yapılarıysa Demeter yasası uygulanmaz; aynı yol public alanlarla `ctxt.options.scratchDir.absolutePath` biçiminde yazılsaydı muhtemelen ihlal diye sorgulanmazdı [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js).

## İlişkiler

- **dayanır:** [Yalnız arkadaşlarla konuşulur](talk-to-friends.md) — Kitap tren kazasını Demeter yasası tartışmasının içinde verir; zincirin ihlal olup olmadığı türlerin nesne mi veri yapısı mı olduğuna bağlıdır [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js).
