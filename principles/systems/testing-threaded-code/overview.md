---
type: Konu
title: İş parçacıklı kodu test etmek
description: Kodun doğruluğunu kanıtlamak pratik değildir, ama iyi testler riski en aza indirebilir. Sorunları ortaya çıkarabilecek testler yazılır ve farklı programsal yapılandırmalar, sistem yapılandırmaları ve yüklerle sık sık çalıştırılır; bir başarısızlık, sonraki çalıştırmada test geçti diye göz ardı edilmez. Önce iş parçacıksız kod çalıştırılır, kod takılabilir ve ayarlanabilir yazılır, hataları ortaya çıkarmak için titretilir.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): İş Parçacıklı Kodu Test Etme, Sahte Başarısızlıkları Eşzamanlılık Sorunu Adayı Olarak Değerlendirin, Önce İş Parçacıklı Olmayan Kodunuzu Çalışır Hale Getirin, İş Parçacıklı Kodunuzu Takılabilir Hale Getirin, İş Parçacıklı Kodunuzu Ayarlanabilir Hale Getirin, İşlemcilerden Fazla İş Parçacığıyla Çalışın, Farklı Platformlarda Çalıştırın, Başarısızlığı Zorlamaya Çalışarak Kodunuzu Enstrümanlayın, Elle Kodlanan, Otomatik, Sonuç (sayfa 186–191); Ek A Eşzamanlılık II (Brett L. Schuchert): Çok İş Parçacıklı Kodu Test Etme, İş Parçacığı Tabanlı Kodu Test Etmek İçin Araç Desteği (sayfa 339–342)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:42:04Z" }
status: draft
---

## Soru

**İş parçacıklı kod nasıl test edilir, hatalar nasıl ortaya çıkarılır?**

## Ders

**Schuchert testten kanıt beklemez: kodun doğruluğu pratikte kanıtlanamaz, ama iyi testler riski azaltabilir; iki ya da daha fazla iş parçacığı aynı kodu ve veriyi paylaşınca bu iş çok zorlaşır. Bu yüzden sorunu yakalayabilecek testler yazılır ve farklı programsal yapılandırmalar, sistem yapılandırmaları ve yüklerle sık sık çalıştırılır; bir sonraki çalıştırmada geçen test, önceki başarısızlığı silmez** (13. bölüm Eşzamanlılık, Brett L. Schuchert: İş Parçacıklı Kodu Test Etme, [sayfa 186](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-186.js)).

◇ Konunun kaynağı Brett L. Schuchert'in 13. bölüm Eşzamanlılık'taki İş Parçacıklı Kodu Test Etme başlığı ve alt başlıkları ile Ek A Eşzamanlılık II'deki Çok İş Parçacıklı Kodu Test Etme ve İş Parçacığı Tabanlı Kodu Test Etmek İçin Araç Desteği bölümleridir. Bu başlığın iki önerisi Testler grubunda [Testler her ortamda tekrarlanabilir](../../tests/first/repeatable.md) kartında yazıldı: sahte başarısızlıkları iş parçacığı sorunu adayı saymak (Sahte Başarısızlıkları Eşzamanlılık Sorunu Adayı Olarak Değerlendirin, [sayfa 187](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js)) ve testleri bütün hedef platformlarda erken ve sık çalıştırmak (Farklı Platformlarda Çalıştırın, [sayfa 188](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-188.js)).

## İlkeler

1. [Önce iş parçacıksız kod çalışır hâle getirilir](nonthreaded-code-first.md): Eşzamanlılık dışı hatalar ile eşzamanlılık hataları aynı anda kovalanmaz.
2. [İş parçacıklı kod takılabilir ve ayarlanabilir yazılır](pluggable-and-tunable.md): Kod farklı yapılandırmalarla ve işlemciden fazla iş parçacığıyla çalıştırılabilir.
3. [Hataları ortaya çıkarmak için kod titretilir](instrument-to-force-failures.md): Yürütme sırasını değiştiren çağrılar elle ya da otomatik araçlarla eklenir.

## ◇ Kitabın söylemedikleri

- Kitap, Monte Carlo testinde başarısızlığın koşullarının özenle kaydedilmesini ister [sayfa 341](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-341.js), ama bu kayıttan hatanın nasıl yeniden üretileceğini anlatmaz.
- Kitabın araçları dönemine aittir (ConTest, CGLIB, ASM); bugünkü araçları anmaz [sayfa 189–190](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-189.js).

## İlişkiler

- **hizmet eder:** [Testlere aynı özeni göster](../../give-tests-the-same-care.md) — 13. bölümün sonucuna göre kodu enstrümanlamaya zaman ayırmak hatalı kodu bulma şansını çok artırır ve buna erken yatırım yapılmalıdır (Sonuç, [sayfa 191](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-191.js)).
- **dayanır:** [İyileştirmeden önce anla](../../understand-before-improving.md) — Kitaba göre test doğruluğu güvence altına almaz ve bir başarısızlık, sonraki çalıştırmada test geçti diye göz ardı edilmez [sayfa 186](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-186.js); ◇ bunu tutumun "testlerin geçmesi yetmez" dersine bağlamak bizim çıkarımımızdır.
- **dayanır:** [Testler her ortamda tekrarlanabilir](../../tests/first/repeatable.md) — Kitap iş parçacıklı kodun testlerini her hedef platformda erken ve sık çalıştırmayı önerir [sayfa 188](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-188.js); ◇ bunu F.I.R.S.T.'in tekrarlanabilirlik kuralına bağlamak bizim çıkarımımızdır.
