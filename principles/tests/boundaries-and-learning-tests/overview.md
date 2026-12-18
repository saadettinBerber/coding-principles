---
type: Konu
title: Sınırlar ve öğrenme testleri
description: Kontrolümüz dışındaki kod sistemin içinde dolaştırılmaz, az sayıda yerden sarmalanır ya da bir adaptörle çevrilir; öğrenme testleriyle tanınır ve yeni sürümde bu testler koşturulur, sınır testleri de geçişi kolaylaştırır. Henüz var olmayan kod için istenen arayüzü kendimiz tanımlarız.
tags: [clean-code]
x-book: "Clean Code, 8. bölüm Sınırlar (James Grenning): Üçüncü Taraf Kod Kullanmak, Sınırları Keşfetmek ve Öğrenmek, log4j'yi Öğrenmek, Öğrenme Testleri Bedavadan da İyidir, Henüz Var Olmayan Kodu Kullanmak, Temiz Sınırlar (sayfa 113–120); 7. bölüm Hata Yönetimi (Michael Feathers) (sayfa 109)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:39:32Z" }
status: draft
---

## Soru

**Kontrolümüz dışındaki ya da henüz var olmayan kod nasıl öğrenilir, nasıl sınanır ve sistemin geri kalanından nasıl ayrı tutulur?**

## Ders

**Grenning'e göre sınırdaki kod açıkça ayrılmalı ve ondan ne beklendiğini söyleyen testlere sahip olmalıdır. Kodun çok büyük bir kısmının üçüncü tarafa özgü ayrıntıları bilmesinden kaçınılmalıdır; kontrol ettiğin bir şeye bağımlı olmak, kontrol etmediğin bir şeye bağımlı olmaktan daha iyidir** [sayfa 120](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-120.js). Üçüncü taraf kod öğrenme testleriyle tanınabilir [sayfa 116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js); sınır da üretim kodunun kullandığı biçimde testlerle desteklenmelidir [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js).

◇ Konunun kaynağı James Grenning'in yazdığı 8. bölüm Sınırlar'ın tamamıdır; Michael Feathers'ın yazdığı 7. bölüm Hata Yönetimi'nden bir sayfa yardımcı kanıttır. [Sistemler](../../systems/overview.md) grubu bu bölümü yeniden yazmaz, bu konuya bağlanır; burada sınırın öğrenilmesi, sınanması ve ayrı tutulması ele alındı.

## İlkeler

1. [Sınırdaki arayüz sistemde dolaştırılmaz](wrap-the-boundary.md): Üçüncü taraf arayüz onu kullanan sınıfta tutulur, sarmalanır ya da bir adaptörle çevrilir.
2. [Üçüncü taraf kod öğrenme testleriyle tanınır](learning-tests.md): API'yi üretim kodunda denemek yerine, uygulamadaki gibi çağıran küçük deneylerle öğrenmek mümkündür.
3. [Sınır, üretim kodunun kullandığı biçimde testlerle korunur](boundary-tests.md): Öğrenme testleri yeni sürümde koşturulup davranış farkını gösterir; sınır testleri geçişi kolaylaştırır.
4. [Henüz var olmayan kod için istenen arayüz tanımlanır](code-that-does-not-exist-yet.md): Kontrolümüzdeki arayüz istemcinin okunur kalmasına yardım eder; adaptör boşluğu kapatır, sahte nesne test etmeyi sağlar.

## ◇ Kitabın söylemedikleri

- Kitap öğrenme testlerinin nerede tutulacağını ve her koşuda mı koşturulacağını söylemez; yalnız yeni sürüm çıkınca koşturulduklarından söz eder [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js).
- Kitap `FakeTransmitter` gibi bir sahte nesnenin gerçek uygulamaya sadık kalmasının nasıl sağlanacağını söylemez [sayfa 119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js).
- Bölümün örnekleri bir veri yapısı, bir günlük kütüphanesi ve henüz yazılmamış bir alt sistemdir; kodun her yerine yayılan bir çatının nasıl sınırlanacağı bu bölümde anlatılmaz.

## İlişkiler

- **hizmet eder:** [Testlere aynı özeni göster](../../give-tests-the-same-care.md) — Geçişi kolaylaştıracak sınır testleri yoksa eski sürümde gereğinden uzun kalma eğilimine kapılabiliriz; testler değişimi mümkün kılar [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js).
- **hizmet eder:** [İyileştirmeden önce anla](../../understand-before-improving.md) — Üçüncü taraf kodu öğrenmekle bütünleştirmeyi aynı anda yapmak iki kat zordur; öğrenme testleri API'nin ne kadar anlaşıldığını sınayan kontrollü deneylerdir [sayfa 116](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-116.js).
