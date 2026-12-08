---
type: İlke
title: Farklı adlar farklı anlam taşır
description: Adlar farklı olmak zorundaysa anlamları da farklı olmalı; sayı dizisi, gürültü sözcükleri ve yalnız derleyiciyi memnun eden değişiklik ayrım değildir.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger): Anlamlı Ayrımlar Yapın (sayfa 20–21); 17. bölüm Kokular ve Sezgisel Kurallar, İsimler: Belirsizliğe Yer Bırakmayan İsimler (sayfa 312)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T11:16:14Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T11:31:01Z" }
status: stable
---

## Ders

**Adlar farklı olmak zorundaysa anlamları da farklı olmalıdır.** Sayı dizisi ya da gürültü sözcüğü eklemek derleyiciyi memnun eder, okuyucuya bir şey söylemez [sayfa 20](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-20.js).

## Kitap ne diyor?

- **Yalnız derleyici için ayrım.** `class` adı dolu diye bir değişkene `klass` demek, kitabın deyişiyle gerçekten iğrenç bir uygulamadır (2. bölüm, Anlamlı Ayrımlar Yapın, [sayfa 20](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-20.js)).
- **Sayı dizisi bilgi taşımaz.** `a1`, `a2` gibi adlar yanıltmaz ama hiçbir şey de söylemez. Karakter kopyalayan bir fonksiyonun argümanlarına `source` ve `destination` demek okumayı kolaylaştırır [sayfa 21](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-21.js).
- **Gürültü sözcükleri.** `Product` varken `ProductInfo` ya da `ProductData` eklemek adları ayırır, anlamlarını ayırmaz. Değişken adında `variable`, tablo adında `table` sözcüğü asla geçmez [sayfa 21](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-21.js).
- **Hangisini çağıracağım?** `getActiveAccount()`, `getActiveAccounts()` ve `getActiveAccountInfo()` bir arada olunca programcı hangisini çağıracağını adlardan çıkaramaz [sayfa 21](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-21.js).
- **Ad, fonksiyonların farkını söylemeli.** `doRename` içinde `renamePage` çağrılınca iki ad, aralarındaki fark hakkında hiçbir şey söylemez (17. bölüm, İsimler: Belirsizliğe Yer Bırakmayan İsimler, [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js)).

## Plan yaparken

- Var olan bir adın yanına yeni bir ad koyuyorsam, ikisinin farkını sözcüklerle söyleyebiliyor muyum? [sayfa 21](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-21.js)
- Bir adı yalnızca çakışmadan kaçmak için mi değiştiriyorum (`klass`, `a1`)? [sayfa 20–21](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-20.js)
- Yeni ad, var olana yalnızca `Info`, `Data` ya da bir tür sözcüğü mü ekliyor? [sayfa 21](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-21.js)

## Çiğnendiğini gösteren işaretler

- `a1`, `a2` gibi argüman adları [sayfa 21](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-21.js).
- Yalnızca `Info` ya da `Data` gibi bir gürültü sözcüğüyle ayrışan kardeş sınıf ve fonksiyonlar [sayfa 21](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-21.js).
- Ayrımı belirleyen bir kural yokken aynı kod tabanında `moneyAmount` ile `money`, `customerInfo` ile `customer` [sayfa 21](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-21.js).

## Aşırıya kaçma

- Gerçek bir ayrım taşıdığı sürece önek kuralı sorun değildir: yerel değişkene `a`, argümana `the` öneki gibi. Sorun, `zork` zaten var diye ikincisine `theZork` demektir. Kitap bir dipnotta, Martin'in bu önek alışkanlığını C++'ta kullandığını, ama modern IDE'ler gereksiz kıldığı için bıraktığını da ekler [sayfa 21](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-21.js).
