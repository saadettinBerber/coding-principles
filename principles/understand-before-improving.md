---
type: Tutum
title: İyileştirmeden önce anla
description: Testlerin geçmesi kodu anladığını göstermez; değiştirmeden önce kodun ne yaptığını, değerlerin ne anlama geldiğini ve çözümün neden doğru olduğunu bil.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Sınırlarda Yanlış Davranış, Ölü Kod, Algoritmayı Anlayın, Sihirli Sayıları Adlandırılmış Sabitlerle Değiştirin, Kesin Olun (sayfa 289–301); Testler: Bir Kapsam Aracı Kullanın! (sayfa 313); 15. bölüm JUnit'in İç Yapısı (sayfa 252–262); 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın (sayfa 268–275); 8. bölüm Sınırlar (James Grenning): Sınırları Keşfetmek ve Öğrenmek (sayfa 116–118)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T10:54:22Z" }
status: draft
---

## Ders

**Testler geçiyor diye kodu anladığını sanma. Çözümün doğru olduğunu bil.**

İyileştirme, kodun ne yaptığını ve hangi koşullarda doğru çalıştığını anlamaya dayanır. Bu anlayış okuyarak, deneyerek ve yeni testler yazarak kurulur. Yeniden düzenleme onu derinleştirir.

## Kitap ne diyor?

- **Testlerin geçmesi yetmez.** Çözümün doğru olduğunu bilmek gerekir (17. bölüm, Genel Kurallar: Algoritmayı Anlayın, [sayfa 297–298](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js)).
- **"Çalışır" demek yetmez.** Programlama çoğu zaman bir keşif yolculuğudur. Kurcalayarak çalıştırmakta yanlış bir şey yoktur. Ama pek çok tuhaf kod, ne olup bittiği düşünülmeden yeterince if ve bayrak eklenerek çalıştırıldığı için ortaya çıkar. "Çalışır" sözcüğünü tırnak içinde bırakmak yetmez [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js).
- **Anlamanın en iyi yolu çoğu zaman yeniden düzenlemektir.** Fonksiyon, nasıl çalıştığı apaçık olacak kadar temiz hâle getirilir [sayfa 298](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-298.js). Algoritmanın ihtiyaca uygun olup olmadığından emin olmamak olağandır. Kodunun ne yaptığından emin olmamak ise tembelliktir [sayfa 298](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-298.js).
- **Tam kapsam bile okumanın yerini tutmaz.** JUnit'teki `ComparisonCompactor` sınıfının test kapsamı yüzde yüzdür [sayfa 254](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-254.js). Yine de `suffixIndex`'in aslında 1'den başlayan bir uzunluk olduğu ancak kod okununca anlaşılır. Bu, +1'leri açıklar ve hiç çalışamayan koşulları ortaya çıkarır [sayfa 261–262](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-261.js). ◇ Kapsam ile anlayış arasındaki bu karşıtlığı kitap kendisi kurmaz.
- **Anlamak için önce kapsam artırılır.** SerialDate'in testleri geçiyordu ama kodun yaklaşık yarısını kapsıyordu. Martin sınıfı tamamen anlamak için önce kapsamı büyüttü ve yanlış bir algoritma buldu (16. bölüm, Önce, Çalıştırın, [sayfa 268–269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js)).
- **Yabancı kod ayrı öğrenilir.** Üçüncü taraf kodu öğrenmek ve onu bütünleştirmek aynı anda yapılınca iki kat zordur. Öğrenme testleri kontrollü deneylerdir ve her yeni sürümde yeniden koşturulur (8. bölüm, James Grenning, [sayfa 116–118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js)).

## Plan yaparken

- Değişecek koddaki her değer, bayrak ve koşulun ne anlama geldiğini ve neden var olduğunu bir cümleyle söyleyebiliyor musun? [sayfa 261](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-261.js), [sayfa 298](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-298.js)
- Dokunulacak kodu hangi testler kapsıyor? Hiç çalışmayan dallar var mı? (17. bölüm, Testler: Bir Kapsam Aracı Kullanın!, [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js); [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js))
- Sınır durumlarını biliyor musun, yoksa sezgiye mi güveniyorsun? (17. bölüm, Genel Kurallar: Sınırlarda Yanlış Davranış, [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js))
- Kodu taşımadan ya da silmeden önce onu kimin kullandığını aradın mı? [sayfa 273](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-273.js), [sayfa 275](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-275.js)
- Davranışı belirsiz bir dış kütüphane varsa, üretimde kullanmadan önce öğrenme testi planlandı mı? [sayfa 116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js)

## Çiğnendiğini gösteren işaretler

- Testler yeşile dönene kadar if ve bayrak eklenen düzeltmeler [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js).
- Doğruluğun tek kanıtının "testler geçiyor" olması [sayfa 298](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-298.js).
- Kimsenin anlamını bilmediği sihirli sayılar (17. bölüm, Genel Kurallar: Sihirli Sayıları Adlandırılmış Sabitlerle Değiştirin, [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js)).
- Hiç gerçekleşemeyen koşullar ve ölü kod (17. bölüm, Genel Kurallar: Ölü Kod, [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js); [sayfa 262](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-262.js)).
- Bir kararın neden verildiğini söyleyememek (17. bölüm, Genel Kurallar: Kesin Olun, [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js)).

## Aşırıya kaçma

- ◇ Kitap, anlayışın ne kadar derinleşeceği için genel bir sınır koymaz. Ölçüyü değişikliğin gerektirdiği kadar tutmak bizim çıkarımımızdır.
- Üçüncü taraf kodu test etmek bizim işimiz değildir. Öğrenme testleri, işimize yaradığı için yazılır [sayfa 116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js).

## İlişkiler

- **dayanır:** [Testlere aynı özeni göster](give-tests-the-same-care.md) — Kapsam ve öğrenme testleri, kodu anlamanın aracıdır [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js), [sayfa 116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js).
- **hizmet eder:** [Sonraki okuyucu için yaz](write-for-the-next-reader.md) — Algoritmayı anlamanın vardığı yer, nasıl çalıştığı apaçık olan koddur [sayfa 298](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-298.js).
