---
type: İlke
title: Satırlar kısa tutulmaya çalışılır
description: Yedi projenin satır genişlikleri programcıların kısa satırları açıkça tercih ettiğini gösterir; bu, satırları kısa tutmaya çalışmamız gerektiğini düşündürür. Martin 80 sınırını biraz keyfi bulur, satırların 100'e, hatta 120'ye uzanmasına karşı değildir; ötesi büyük olasılıkla düpedüz özensizliktir.
tags: [clean-code]
x-book: "Clean Code, 5. bölüm Biçimlendirme: Yatay Biçimlendirme (sayfa 85–86); 3. bölüm Fonksiyonlar: Küçük Olmalı! (sayfa 34)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:52:44Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-06T09:08:17Z" }
status: stable
---

## Ders

**Programcılar kısa satırları açıkça tercih ediyor. Bu da satırlarımızı kısa tutmaya çalışmamız gerektiğini düşündürüyor** [sayfa 85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js).

## Kitap ne diyor?

- **Yedi proje.** Martin aynı yedi projenin satır genişliklerine bakar. Düzenlilik etkileyicidir, özellikle 45 karakter civarında: 20 ile 60 arasındaki her genişlik satırların yaklaşık yüzde 1'ini oluşturur, bu da toplam yüzde 40 eder. Belki yüzde 30'u da 10 karakterden kısadır. Ölçek logaritmik olduğu için 80 karakterin üstündeki düşüşün doğrusal görünmesi gerçekten çok anlamlıdır (5. bölüm Biçimlendirme: Yatay Biçimlendirme, [sayfa 85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js)).
- **80, 100, 120.** Eski Hollerith sınırı olan 80 biraz keyfidir; Martin satırların 100'e, hatta 120'ye uzanmasına karşı değildir, ama ötesi büyük olasılıkla düpedüz özensizliktir [sayfa 85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js). Eskiden hiçbir zaman sağa kaydırmak zorunda kalmamak gerektiği kuralına uyarmış; ama bugün monitörler bunun için fazla geniştir ve genç programcılar yazı tipini o kadar küçültebilir ki ekrana 200 karakter sığdırırlar. Martin'e göre bunu yapmayın; kendisi sınırını 120'de tutar [sayfa 85–86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js).
- **3. bölümde.** Bugün küçültülmüş bir yazı tipi ve büyük bir monitörle bir satıra 150 karakter sığdırılabilir; satırlar 150 karakter uzunluğunda olmamalıdır (3. bölüm Fonksiyonlar: Küçük Olmalı!, [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js)).

## Plan yaparken

- Yazılacak satırlar 100 ya da 120 karakterin altında kalıyor mu? [sayfa 85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js)
- Ekrana 200 karakter sığdırmak için yazı tipi küçültülüyor mu? [sayfa 86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-86.js)

## Çiğnendiğini gösteren işaretler

- 120 karakterin ötesine uzanan satırlar; Martin bunları büyük olasılıkla düpedüz özensizlik sayar [sayfa 85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js).
- Ekrana 200 karakter sığacak kadar küçültülmüş yazı tipi [sayfa 86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-86.js).

## Aşırıya kaçma

- 80 sınırı biraz keyfidir; Martin 100 ya da 120 karakterlik satırlara karşı değildir ve 120 onun kişisel sınırıdır [sayfa 85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js), [sayfa 86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-86.js).

## İlişkiler

- **dayanır:** [Sezgisel kurallarla düşün](../../reason-with-heuristics.md) — Satır uzunluğu sınırı keskin bir kural değildir: 80 biraz keyfidir, 120 Martin'in kişisel sınırıdır [sayfa 85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js), [sayfa 86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-86.js).
