---
type: İlke
title: Ad, sorulara cevap verir
description: Bir ad neden var olduğunu, ne yaptığını ve nasıl kullanıldığını söyler; açıklamak için yorum gereken ad niyetini göstermiyordur.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger): Niyet Belirten İsimler Kullanın (sayfa 18–19); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Fonksiyon Adları Ne Yaptığını Söylemeli, Sihirli Sayıları Adlandırılmış Sabitlerle Değiştirin (sayfa 297, 300)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T11:16:14Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T11:31:01Z" }
status: stable
---

## Ders

**Ad, okuyucunun "bu neden var, ne yapar, nasıl kullanılır?" sorularına cevap verir.** Açıklamak için yorum gereken ad niyetini göstermiyordur [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js).

## Kitap ne diyor?

- **Yorum ölçütü.** `int d; // geçen gün sayısı` satırındaki `d` hiçbir şey söylemez. `elapsedTimeInDays` ya da `daysSinceCreation` neyin, hangi birimle ölçüldüğünü kendisi söyler (2. bölüm, Niyet Belirten İsimler Kullanın, [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js)).
- **Sorun basitlik değil, örtüklük.** `getThem` fonksiyonunun kodu basittir ama ne yaptığı anlaşılmaz. `theList` içinde ne olduğu, bir öğenin sıfırıncı alt indisinin ve 4 değerinin ne anlama geldiği kodda yazmaz. Ottinger kendi türettiği bir sözcükle buna "örtüklük" (implicity) der: bağlamın kodda açıkça yazılmamış olması [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js).
- **Kavramlara ad vermek kodu çok iyileştirir.** Mayın tarlası örneğinde `theList` `gameBoard`, `getThem` `getFlaggedCells`, `x[0] == 4` de `cell[STATUS_VALUE] == FLAGGED` olur. Kodun basitliği değişmez ama kod çok daha açık hâle gelir. Sonraki adımda bir `Cell` sınıfı, sihirli sayıları `isFlagged` metodunun arkasına gizler [sayfa 19](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-19.js).
- **Fonksiyon adları için de geçerli.** Ne yaptığını anlamak için fonksiyonun gövdesine ya da belgesine bakmak gerekiyorsa daha iyi bir ad aranır ya da işlev, daha iyi adlı fonksiyonlara yerleşecek biçimde yeniden düzenlenir (17. bölüm, Genel Kurallar: Fonksiyon Adları Ne Yaptığını Söylemeli, [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js)).

## Plan yaparken

- Yeni ya da değişen her ad, yorum olmadan neden var olduğunu, ne yaptığını ve nasıl kullanıldığını söylüyor mu? [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js)
- Mantıkta çıplak bir sayı ya da dizin var mı? Adlandırılmış bir sabit ya da metot olmalı mı? [sayfa 19](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-19.js) (17. bölüm, Genel Kurallar: Sihirli Sayıları Adlandırılmış Sabitlerle Değiştirin, [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js))
- ◇ Planda ya da commit mesajında bir adı açıklamak zorunda kalıyorsam, önce adı değiştirmeli miyim?

## Çiğnendiğini gösteren işaretler

- Bir bildirimin yanına adı açıklamak için yazılmış yorum [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js).
- `theList`, `x` gibi adlar ve mantıkta `x[0] == 4` gibi açıklanmamış değerler [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js).
- Değerlerin ne anlama geldiğinin kodda hiç yazmaması. Kitaba göre bu cevaplar kodda olabilirdi [sayfa 19](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-19.js).

## Aşırıya kaçma

- Kapsamı çok küçükse ve başka bir adla çakışmıyorsa döngü sayacına geleneksel olarak `i`, `j` ya da `k` denebilir, ama asla `l` denmez [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js).
- Açık kaldıkları sürece kısa adlar genellikle uzunlardan iyidir [sayfa 30](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-30.js). Bu dengeyi [Uzun ama açık ad, kısa bilmeceden iyidir](long-clear-names.md) kartı anlatır.
