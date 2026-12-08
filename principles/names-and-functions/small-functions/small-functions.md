---
type: İlke
title: Fonksiyon küçüktür
description: Fonksiyonların ilk kuralı küçük olmaları, ikinci kuralı bundan da küçük olmalarıdır; fonksiyon 20 satıra bile neredeyse hiç ulaşmamalıdır. Martin bunu araştırmaya değil kırk yıla yakın deneyimine dayandırır.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Küçük Olmalı!, Yapısal Programlama (sayfa 32–35, 48–49); 12. bölüm Ortaya Çıkış (Jeff Langr): Küçük Sınıflar ve Metotlar (sayfa 176)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T12:34:35Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T12:47:17Z" }
status: stable
---

## Ders

**Fonksiyonların ilk kuralı küçük olmaları, ikinci kuralı bundan da küçük olmalarıdır** [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js). Fonksiyonlar 100 satır olmamalı, 20 satıra bile neredeyse hiç ulaşmamalıdır [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js).

## Kitap ne diyor?

- **Deneyim, araştırma değil.** Martin bu iddiayı gerekçelendiremeyeceğini, çok küçük fonksiyonların daha iyi olduğunu gösteren bir araştırma gösteremeyeceğini açıkça söyler. Dayanağı kırk yıla yakın deneyimidir: 3.000 satırlık canavarlar, 100 ila 300 satırlık pek çok fonksiyon ve 20 ila 30 satırlık fonksiyonlar yazmış, uzun deneme yanılmayla fonksiyonların çok küçük olması gerektiğini öğrenmiştir (3. bölüm, Küçük Olmalı!, [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js)).
- **Ekran ölçüsü eskidi.** Seksenlerde bir fonksiyonun bir ekranı geçmemesi gerektiği söylenirdi. O zaman VT100 ekranları 24 satırdı ve editör bunun 4 satırını kullanırdı. Bugün bir ekrana 100 satır ya da daha fazlası sığabilir; yine de fonksiyonlar 100 satır olmamalıdır [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js).
- **İki, üç, dört satır.** Martin 1999'da Kent Beck'in kendisine gösterdiği Sparkle adlı küçük bir Java/Swing programını anlatır. Her fonksiyonu iki, üç ya da dört satırdı. Her biri apaçık anlaşılır, bir hikâye anlatır ve okuyucuyu ikna edici bir sırayla bir sonrakine götürürdü. Martin'e göre fonksiyonlar bu kadar kısa olmalıdır. Programın bir kopyası kalmamıştır; örnek Martin'in hafızasına dayanır [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js).
- **Dokuz satırlık hâl de kısaltılır.** Bölümün açılışındaki uzun fonksiyonda tekrarlanan kod, garip metinler ve bayraklarla yönetilen iç içe `if`'ler vardır [sayfa 32–33](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-32.js). Birkaç metot çıkarma, yeniden adlandırma ve küçük bir yeniden yapılandırmayla niyeti dokuz satıra iner [sayfa 33](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-33.js). Martin'e göre fonksiyonlar genellikle bundan da kısa olmalıdır; dokuz satırlık hâl, birkaç satırlık bir hâle kısaltılmalıdır [sayfa 35](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-35.js).
- **Küçük fonksiyonda tek çıkış kuralı gevşer.** Dijkstra'ya göre her fonksiyonun ve fonksiyondaki her bloğun tek girişi ve tek çıkışı olmalıdır (Yapısal Programlama, [sayfa 48](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-48.js)). Martin'e göre bu kurallar fonksiyonlar çok küçükken pek az fayda sağlar; önemli bir faydayı ancak büyük fonksiyonlarda sağlar. Fonksiyonlar küçük tutulursa ara sıra birden fazla `return`, `break` ya da `continue` zarar vermez, bazen daha anlatımlı bile olabilir. `goto` ise yalnızca büyük fonksiyonlarda anlam taşıdığı için kaçınılmalıdır [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js).

## Plan yaparken

- Yeni ya da değişen fonksiyon 20 satıra yaklaşıyor mu? [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js)
- Her fonksiyon apaçık anlaşılıyor ve okuyucuyu bir sonrakine götürüyor mu? [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js)

## Çiğnendiğini gösteren işaretler

- Yüz satırlık fonksiyon; 20 satıra ulaşan fonksiyon [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js).
- Tekrarlanan kod, garip metinler ve bayraklarla yönetilen iç içe `if`'ler barındıran fonksiyon [sayfa 32–33](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-32.js).

## Aşırıya kaçma

- 12. bölüme göre tekrarı ayıklamak, ifade gücü ve tek sorumluluk ilkesi gibi temel kavramlar bile aşırıya götürülebilir. Sınıfları ve metotları küçük tutma çabası gereğinden fazla minik sınıf ve metot üretebilir; bu yüzden bu kural fonksiyon ve sınıf sayısını da düşük tutmayı önerir. Yüksek sınıf ve metot sayısı bazen anlamsız dogmatizmin sonucudur; böyle dogmalara direnilmeli, daha pragmatik bir yaklaşım benimsenmelidir. Ama bu kural basit tasarımın dört kuralı arasında en düşük öncelikli olandır: testler, tekrarın ayıklanması ve ifade gücü daha önemlidir (12. bölüm Ortaya Çıkış, Jeff Langr: Küçük Sınıflar ve Metotlar, [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)).
