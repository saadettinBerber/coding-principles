---
type: İlke
title: Üçüncü taraf kod öğrenme testleriyle tanınır
description: Üçüncü taraf kodu öğrenmek de bütünleştirmek de zordur, ikisini birlikte yapmak iki kat zordur; yeni şeyleri üretim kodunda denemek yerine, API'yi uygulamada kullanılacağı biçimde çağıran ve ne kadar anlaşıldığını sınayan öğrenme testleri yazılabilir.
tags: [clean-code]
x-book: "Clean Code, 8. bölüm Sınırlar (James Grenning): Sınırları Keşfetmek ve Öğrenmek, log4j'yi Öğrenmek (sayfa 116–118)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:39:32Z" }
status: draft
---

## Ders

**Grenning, bir kütüphaneyi üretim kodunda kurcalamak yerine onu ne kadar anladığımızı yoklayan birkaç test yazmayı önerir; Jim Newkirk bunlara öğrenme testleri der** [sayfa 116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js). Bu testler API'yi uygulamada nasıl çağıracaksak öyle çağırır ve anlayışımızı sınayan küçük deneyler olur [sayfa 116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js).

## Kitap ne diyor?

- **İki zor iş birlikte.** Kullandığımız üçüncü taraf kod için test yazmak yararımıza olabilir. Kodu öğrenmek de bütünleştirmek de zordur; ikisini aynı anda yapmak iki kat zordur ve hatanın kimin kodunda olduğunu arayan uzun hata ayıklama oturumlarına yol açabilir (8. bölüm Sınırlar, James Grenning: Sınırları Keşfetmek ve Öğrenmek, [sayfa 116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js)).
- **log4j örneği.** Grenning `log4j`'yi konsola "hello" yazmasını bekleyen bir testle tanımaya başlar. Her adımda biraz daha belge okunur, yeni bir test denenir ve kütüphanenin tuhaf, belki hatalı sayılabilecek davranışları ortaya çıkar (log4j'yi Öğrenmek, [sayfa 116–117](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js)). Sonunda öğrenilenler birkaç basit birim testinde toplanır; bu bilgi uygulamanın kendi günlük sınıfına kapsüllenebilir ve uygulamanın geri kalanı `log4j` sınır arayüzünden yalıtılabilir [sayfa 117–118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-117.js).

## Plan yaparken

- Yeni bir kütüphane, üretim kodunda denenmeden önce onu uygulamadaki gibi çağıran testlerle tanınıyor mu? [sayfa 116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js)
- Öğrenilenler, uygulamanın geri kalanını kütüphanenin arayüzünden yalıtan bir sınıfa kapsülleniyor mu? [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)

## Çiğnendiğini gösteren işaretler

- Kütüphaneyi öğrenmekle bütünleştirmenin aynı anda yapıldığı, hatanın kimin kodunda olduğunun aranıp durduğu uzun hata ayıklama oturumları [sayfa 116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js).

## Aşırıya kaçma

- Üçüncü taraf kodu sınamak bizim işimiz değildir; öğrenme testleri API'den ne elde etmek istediğimize odaklanır [sayfa 116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js).

## İlişkiler

- **hizmet eder:** [Sınırdaki arayüz sistemde dolaştırılmaz](wrap-the-boundary.md) — Öğrenilen bilgi kendi sınıfımıza kapsüllenince uygulamanın geri kalanı `log4j` sınır arayüzünden yalıtılabilir [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js).
- **hizmet eder:** [Sınır, üretim kodunun kullandığı biçimde testlerle korunur](boundary-tests.md) — Üçüncü taraf paketin yeni sürümü çıkınca davranış farkını görmek için koşturulan, öğrenme testleridir [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js).
