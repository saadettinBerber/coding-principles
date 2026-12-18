---
type: Konu
title: Neden temiz test?
description: Test güdümlü geliştirmenin üç yasası testi üretim kodunun birkaç saniye önüne koyar ve binlerce test biriktirir; testler kodla birlikte değişmek zorundadır, kirli test ise zor değişir, atılır ve kodu korumasız bırakır. Testler değişimi mümkün kıldığı için üretim kodu kadar temiz tutulur.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: giriş, Test Güdümlü Geliştirmenin Üç Yasası, Testleri Temiz Tutmak, Testler -likleri Mümkün Kılar, Çifte Standart, F.I.R.S.T., Sonuç (sayfa 121–124, 127, 130, 133); 12. bölüm Ortaya Çıkış (Jeff Langr): Basit Tasarım Kuralları 2–4: Yeniden Düzenleme (sayfa 172)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T20:45:13Z" }
verified: { by: "human:aliasimcoskun", at: "2026-12-17T21:08:18Z" }
status: stable
---

## Soru

**Test güdümlü geliştirmenin üç yasası hangi döngüyü kurar, testler neden üretim kodu kadar temiz tutulmalı?**

## Ders

**Üç yasa testleri ve üretim kodunu birlikte yazdırır; testler kodun yalnız birkaç saniye önündedir** [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js). Testler üretim koduyla birlikte değişmek zorundadır ve kirli testler zor değişir [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js). Bu yüzden test kodu ikinci sınıf değildir, üretim kodu kadar temiz tutulmalıdır [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js). Testleri temiz tutmazsanız onları kaybedersiniz. Onlar olmadan da kodu esnek, bakımı kolay ve yeniden kullanılabilir tutan şeyin ta kendisini kaybedersiniz, çünkü değişimi mümkün kılan testlerdir [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).

◇ Konunun ana kaynağı 9. bölüm Birim Testleri'nin girişi ile Test Güdümlü Geliştirmenin Üç Yasası, Testleri Temiz Tutmak, Testler -likleri Mümkün Kılar ve Sonuç başlıklarıdır. Aynı bölümün Çifte Standart ve F.I.R.S.T., Zamanında başlıkları yalnız sınır ve işaret olarak kullanılır. Jeff Langr'ın yazdığı 12. bölüm Ortaya Çıkış'ın Basit Tasarım Kuralları 2–4: Yeniden Düzenleme başlığı, temizliğin neden testlere dayandığını tamamlar. Testin nasıl temiz yazılacağı ve test kodunda nelerden ödün verileceğinin geniş ele alınışı bu grubun sonraki konularındadır.

## İlkeler

1. [Test atılmaz, kodla birlikte saklanır](keep-the-tests.md): Elle denenip atılan sürücü program yerine kodla aynı pakette duran ve herkesin rahatça koşturabildiği otomatik test.
2. [Test, üretim kodunun birkaç saniye önünden gider](tests-ahead-of-code.md): Üç yasa testle kodu belki otuz saniyelik bir döngüde birlikte yazdırır; sonuç binlerce testtir.
3. [Kirli test, hiç test olmamasından iyi değildir](dirty-tests.md): Kirli test zor değişir, yük sayılır ve atılır; test kodu üretim kodu kadar temiz tutulur.
4. [Testler değişimi mümkün kılar](tests-enable-change.md): Testi olan değişiklikten korkmaz; testler çürürse kod da çürür.

## ◇ Kitabın söylemedikleri

- Kitap, kirli testin başarısızlığa götürdüğünü tek bir ekibin hikâyesiyle ve Martin'in temiz testlerle başarılı olmuş ekiplerdeki deneyimiyle anlatır; bir araştırmaya dayandırmaz [sayfa 123–124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).
- Kitap test hacminin göz korkutucu bir yönetim sorunu olabileceğini söyler [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js), ama bunun için ayrı bir yönetim yöntemi vermez. Hemen ardından testleri temiz tutmayı anlatır [sayfa 123–124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).

## İlişkiler

- **hizmet eder:** [Testlere aynı özeni göster](../../give-tests-the-same-care.md) — Test kodu en az üretim kodu kadar önemlidir; ikinci sınıf değildir, düşünce, tasarım ve özen ister [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).
- **hizmet eder:** [Küçük adımlarla iyileştir](../../refine-through-small-steps.md) — Jeff Langr'a göre testler olduğu anda her birkaç satırdan sonra tasarıma bakılır, zayıfladıysa temizlenip testler koşturulur; testler temizliğin kodu bozacağı korkusunu kaldırır [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).
