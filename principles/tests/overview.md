---
type: Konu grubu
title: Testler
description: Testler bir projenin sağlığı için üretim kodu kadar önemlidir ve üretim kodunun esnekliğini, bakım kolaylığını ve yeniden kullanılabilirliğini korur; grup temiz testin nasıl yazılacağını, testte nelerden ödün verileceğini, kapsamı, sınırları, soyutlamayı ve mimariyi kapsar.
tags: [clean-code]
x-book: "Clean Code, 8. bölüm Sınırlar (James Grenning); 9. bölüm Birim Testleri; 10. bölüm Sınıflar (Jeff Langr ile birlikte); 11. bölüm Sistemler (Kevin Dean Wampler); 12. bölüm Ortaya Çıkış (Jeff Langr); 16. bölüm SerialDate'i Yeniden Düzenleme; 17. bölüm Kokular ve Sezgisel Kurallar, Testler grubu"
generated: { by: "claude/opus-5.5", at: "2026-12-06T09:19:15Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-06T09:23:19Z" }
status: stable
---

## Soru

**Temiz test nasıl yazılır ve kod, sınırlarından mimarisine kadar nasıl test edilebilir kurulur?**

## Ders

**Testler, bir projenin sağlığı için üretim kodu kadar önemlidir. Belki daha da önemlidir, çünkü testler üretim kodunun esnekliğini, bakım kolaylığını ve yeniden kullanılabilirliğini korur ve artırır.** Martin bu yüzden testlerin sürekli temiz tutulmasını, ifade gücü yüksek ve özlü kılınmasını, testleri yazmaya yardım eden ve alana özgü bir dil gibi davranan test arayüzleri icat edilmesini ister. Testlerin çürümesine izin verirseniz kodunuz da çürür (9. bölüm Birim Testleri: Sonuç, [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js)).

Sınırlardaki kod net bir ayrıma ve beklentileri tanımlayan testlere ihtiyaç duyar (8. bölüm Sınırlar, James Grenning: Temiz Sınırlar, [sayfa 120](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-120.js)). Uygulamanın alan mantığı, kod düzeyinde her türlü mimari kaygıdan ayrılmış sade Java nesneleriyle yazılabiliyorsa mimariyi gerçek anlamda test güdümlü geliştirmek mümkündür (11. bölüm Sistemler, Kevin Dean Wampler: Sistem Mimarisini Test Güdümlü Geliştirin, [sayfa 166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js)). Wampler bu uzun tartışmayı şöyle özetler: en uygun sistem mimarisi, her biri sade Java (ya da başka bir dilin) nesneleriyle gerçekleştirilen, modüllere ayrılmış kaygı alanlarından oluşur; bu alanlar en az istilacı görünümlerle (aspect) ya da görünüm benzeri araçlarla bir araya getirilir. Bu mimari, tıpkı kod gibi test güdümlü geliştirilebilir [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js).

◇ Grubu bu bankanın düzeni kurar. Konular tek bir testin nasıl temiz yazılacağından başlar; kontrolümüz dışındaki koda, soyutlamalara ve mimariye doğru genişler. Kitap bu konuları farklı bölümlerde ve farklı yazarların kaleminden anlatır; biz onları iki ortak iplikle bir araya getiriyoruz: testler kodu değiştirmeyi güvenli kılar, test edilebilir olma isteği de kodu sınırlarından mimarisine kadar ayrıştırmaya iter.

## Konular

1. [Neden temiz test?](why-clean-tests/overview.md): Test güdümlü geliştirmenin üç yasası hangi döngüyü kurar, testler neden üretim kodu kadar temiz tutulmalı?
2. [Temiz test nasıl yazılır?](writing-clean-tests/overview.md): Bir testi okunur kılan nedir, alana özgü test dili nasıl kurulur, bir test kaç kavramı sınamalı?
3. [F.I.R.S.T.: temiz testin beş kuralı](first/overview.md): Temiz test hangi beş kurala uyar?
4. [Nelerden ödün verilir?](what-to-compromise/overview.md): Test kodunda nelerden ödün verilebilir, nelerden hiçbir zaman verilmez?
5. [Kapsam ve uç durumlar](coverage-and-edge-cases/overview.md): Bir test paketi ne zaman yetersizdir, sınır koşulları ve hataların çevresi nasıl sınanır?
6. [Sınırlar ve öğrenme testleri](boundaries-and-learning-tests/overview.md): Kontrolümüz dışındaki ya da henüz var olmayan kod nasıl öğrenilir, nasıl sınanır ve sistemin geri kalanından nasıl ayrı tutulur?
7. [Soyutlamanın arkasından test](test-behind-abstraction/overview.md): Değişken bir ayrıntıya bağlı kod nasıl test edilir?
8. [Mimariyi test güdümlü geliştirmek](test-drive-architecture/overview.md): Mimari, baştan büyük bir tasarım yapmadan, basitten karmaşığa nasıl test güdümlü geliştirilir?

## İlişkiler

- **hizmet eder:** [Testlere aynı özeni göster](../give-tests-the-same-care.md) — Testler bir projenin sağlığı için üretim kodu kadar önemlidir; testlerin çürümesine izin verirseniz kodunuz da çürür [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js).
