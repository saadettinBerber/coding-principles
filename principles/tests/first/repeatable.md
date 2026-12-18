---
type: İlke
title: Testler her ortamda tekrarlanabilir
description: Testler üretim ortamında, kalite güvence ortamında ve ağ bağlantısı olmayan bir dizüstü bilgisayarda koşturulabilmelidir; yoksa başarısızlıklarına hep bir bahane bulunur ve ortam yokken testler koşturulamaz.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri, giriş; F.I.R.S.T., Tekrarlanabilir (sayfa 122, 132); 13. bölüm Eşzamanlılık (Brett L. Schuchert): İş Parçacıklı Kodu Test Etme, Sahte Başarısızlıkları Eşzamanlılık Sorunu Adayı Olarak Değerlendirin, Farklı Platformlarda Çalıştırın (sayfa 186–188)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:31:49Z" }
status: draft
---

## Ders

**Testler her ortamda tekrarlanabilir olmalıdır. Kitap örnek olarak üretim ortamını, kalite güvence ortamını ve ağ bağlantısı olmayan bir dizüstü bilgisayarı sayar** [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).

## Kitap ne diyor?

- **Bahane ve engel.** Ortama bağlı testlerin başarısızlığına hep bir bahane bulunur; ortam hazır değilse testler hiç koşturulamaz (9. bölüm Birim Testleri: F.I.R.S.T., Tekrarlanabilir, [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js)).
- **Zamanı testin eline vermek.** Martin bugün zamanlayıcı kodunu işletim sisteminden yalıtacağını, zamanlama fonksiyonlarını taklit edip zamanı testin içinden adım adım ilerleteceğini söyler; böylece zaman üzerinde mutlak denetim kurar (9. bölüm Birim Testleri, giriş, [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js)). ◇ Bunun testi makinenin saatinden bağımsız, yani tekrarlanabilir kıldığı bizim çıkarımımızdır.
- **Farklı platformlarda koşturmak.** Brett L. Schuchert'in yazdığı 13. bölümde, OS X'te hazırlanan ve hata koşullarını göstermek için yazılan testler, sanal makinedeki Windows XP'de OS X'teki kadar sık başarısız olmadı; oysa kod her durumda hatalıydı. Çok iş parçacıklı kod farklı ortamlarda farklı davrandığı için testler olası her dağıtım ortamında koşturulmalıdır (13. bölüm Eşzamanlılık, Brett L. Schuchert: Farklı Platformlarda Çalıştırın, [sayfa 188](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-188.js)). ◇ Kitap bu öneriyi iş parçacıklı kod için verir ve F.I.R.S.T. kurallarına bağlamaz; tekrarlanabilirlikle ilişkilendirmek bizim çıkarımımızdır.
- **Tek seferlik başarısızlık diye bir şey yoktur.** Bir test sonraki koşuda geçti diye başarısızlığı görmezden gelinmez, izi sürülür (İş Parçacıklı Kodu Test Etme, [sayfa 186](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-186.js)). Ara sıra görülen başarısızlıkları kozmik ışına ya da donanım arızasına yazmak yerine tek seferlik olayların var olmadığını varsaymak en iyisidir (Sahte Başarısızlıkları Eşzamanlılık Sorunu Adayı Olarak Değerlendirin, [sayfa 187](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js)). ◇ Bu öneri de iş parçacıklı kod içindir; tekrarlanabilirlikle ilişkilendirmek bizim çıkarımımızdır.

## Plan yaparken

- Test, ağ bağlantısı olmayan bir dizüstü bilgisayarda da koşturulabiliyor mu? [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js)
- Zamana ya da işletim sistemine bağlı davranış testin içinden denetlenebiliyor mu? [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js)
- İş parçacıklı kodun testleri hedeflenen her platformda erken ve sık koşturuluyor mu? [sayfa 188](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-188.js)

## Çiğnendiğini gösteren işaretler

- Başarısızlığı ortama yüklenen test [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).
- Ortam kurulu olmadığı için koşturulamayan testler [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).
- ◇ Sonraki koşuda geçti diye görmezden gelinen başarısızlık; kitap bunu iş parçacıklı kod için söyler [sayfa 186–187](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-186.js).
