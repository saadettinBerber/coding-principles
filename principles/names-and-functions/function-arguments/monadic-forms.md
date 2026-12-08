---
type: İlke
title: Tek argümanlı fonksiyon soru, dönüşüm ya da olay biçimine uyar
description: Tek bir girdi argümanı, argümansızdan sonraki en iyi seçenektir. Okuyucu tek argümanlı fonksiyonda argüman hakkında bir soru ya da argümanı dönüştürüp döndüren bir işlem bekler; olay biçimi dikkatle kullanılır, bu biçimlere uymayan tek argümanlı fonksiyonlardan kaçınılmaya çalışılır.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Fonksiyon Argümanları, Sık Görülen Tekli Formlar (sayfa 41)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T13:21:11Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T17:14:43Z" }
status: stable
---

## Ders

**Tek bir girdi argümanı, hiç argüman olmamasından sonraki en iyi şeydir** [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js). Tek argümanlı fonksiyonda okuyucu iki kullanım bekler: argüman hakkında bir soru ya da argümanı başka bir şeye dönüştürüp döndüren bir işlem [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js).

## Kitap ne diyor?

- **Kolay anlaşılan tek argüman.** `SetupTeardownIncluder.render(pageData)` oldukça kolay anlaşılır (3. bölüm, Fonksiyon Argümanları, [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js)).
- **Soru ve dönüşüm.** Bir fonksiyona tek argüman vermenin çok yaygın iki nedeni vardır. Argüman hakkında bir soru sorulur, örneğin `boolean fileExists("MyFile")`. Ya da argüman başka bir şeye dönüştürülüp döndürülür: `InputStream fileOpen("MyFile")` bir dosya adını `InputStream` dönüş değerine çevirir. Okuyucu bir fonksiyon gördüğünde bu iki kullanımı bekler. Bu ayrımı açık kılan adlar seçilmeli ve iki biçim her zaman tutarlı bir bağlamda kullanılmalıdır (Sık Görülen Tekli Formlar, [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js)).
- **Olay.** Biraz daha az yaygın ama yine de çok yararlı bir biçim olaydır. Bir girdi argümanı vardır, çıktı argümanı yoktur. Programın çağrıyı bir olay olarak yorumlaması ve argümanı sistemin durumunu değiştirmek için kullanması amaçlanır, örneğin `void passwordAttemptFailedNtimes(int attempts)`. Bu biçim dikkatle kullanılmalıdır: çağrının bir olay olduğu okuyucuya çok açık olmalı, adlar ve bağlamlar dikkatle seçilmelidir [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js).
- **Biçime uymayan tek argüman.** Bu biçimlere uymayan tek argümanlı fonksiyonlardan, örneğin `void includeSetupPageInto(StringBuffer pageText)`'ten kaçınmaya çalışılmalıdır. Bir dönüşüm için dönüş değeri yerine çıktı argümanı kullanmak kafa karıştırır. Fonksiyon girdisini dönüştürecekse dönüşüm dönüş değeri olarak görünmelidir. `StringBuffer transform(StringBuffer in)`, gövdesi yalnızca girdiyi döndürse bile `void transform(StringBuffer out)`'tan iyidir; en azından bir dönüşümün biçimine uyar [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js).
- **Çıktı argümanı duraksatır.** Çıktı argümanları girdi argümanlarından zor anlaşılır. Bilginin fonksiyona argümanlarla girip dönüş değeriyle çıkmasına alışığızdır; argümanlarla dışarı çıkmasını genellikle beklemeyiz. Bu yüzden çıktı argümanları çoğu zaman ikinci kez bakmaya zorlar [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js). Çıktı argümanlarının ayrıntısı bu grubun sonraki bir konusundadır.

## Plan yaparken

- Tek argümanlı yeni fonksiyon argüman hakkında bir soru mu soruyor, argümanı dönüştürüp mü döndürüyor, yoksa bir olay mı? [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js)
- Fonksiyon girdisini dönüştürüyorsa sonuç dönüş değeri olarak mı çıkıyor? [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js)
- Olay biçimindeyse çağrının bir olay olduğu adından ve bağlamından açıkça anlaşılıyor mu? [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js)

## Çiğnendiğini gösteren işaretler

- Sonucunu dönüş değeri yerine argümanının içine yazan tek argümanlı fonksiyon: `void includeSetupPageInto(StringBuffer pageText)` [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js).
- Soru ile dönüşümü adından ayırt edilemeyen fonksiyonlar [sayfa 41](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-41.js).
