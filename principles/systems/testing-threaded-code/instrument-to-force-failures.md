---
type: İlke
title: Hataları ortaya çıkarmak için kod titretilir
description: Eşzamanlı koddaki kusurlar çoğunlukla basit testlerde görünmez, çünkü olası binlerce yoldan çok azı başarısız olur. Koda bekleme, uyuma ya da sırayı bırakma gibi çağrılar elle ya da otomatik araçlarla eklenerek iş parçacıkları farklı sıralarla çalıştırılır; iyi testlerle titretmenin birleşimi hata bulma şansını çok artırabilir.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): Başarısızlığı Zorlamaya Çalışarak Kodunuzu Enstrümanlayın, Elle Kodlanan, Otomatik (sayfa 188–190); Ek A Eşzamanlılık II (Brett L. Schuchert): Çok İş Parçacıklı Kodu Test Etme, İş Parçacığı Tabanlı Kodu Test Etmek İçin Araç Desteği (sayfa 339–342)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:42:04Z" }
status: draft
---

## Ders

**Schuchert'e göre iş parçacığı hataları seyrek, düzensiz ve tekrarlanması güç olabilir, çünkü kırılgan bir bölümden geçen binlerce olası yoldan pek azı gerçekten başarısız olur. Koda yürütme sırasını etkileyen çağrılar eklenirse kusuru yakalama şansı artar; öneri, hataları kökünden bulmak için titretme stratejileri kullanmaktır** (13. bölüm Eşzamanlılık, Brett L. Schuchert: Başarısızlığı Zorlamaya Çalışarak Kodunuzu Enstrümanlayın, [sayfa 188](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-188.js); Otomatik, [sayfa 190](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-190.js)).

## Kitap ne diyor?

- **Elle titretmek.** `wait()`, `sleep()`, `yield()` ve `priority()` çağrıları koda elle gömülebilir; kitaba göre kod böyle bir çağrıyla bozuluyorsa zaten bozuktu (bir dipnotta bunun kesin olmadığını, sanal makinenin iş parçacıklarını kesintiye uğratmayı güvence altına almadığını ekler). Bu yaklaşımın sorunlarını da sayar: yerleri elle bulmak gerekir, çağrının nereye ve hangisinin konacağı belli değildir, üretimde bırakılırsa kodu yavaşlatır ve kusuru bulup bulmamak şansa kalır (Elle Kodlanan, [sayfa 189](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-189.js)).
- **Otomatik titretmek.** Görünüme yönelik bir çatı, CGLIB ya da ASM gibi araçlarla kod programla enstrümanlanabilir. Örneğin `ThreadJigglePoint` sınıfının üretimde hiçbir şey yapmayan bir gerçekleştirimi, testte ise rastgele uyuyan, sırayı bırakan ya da geçen bir gerçekleştirimi olur. Kitaba göre testler rastgele titretmeyle bin kez çalıştırılırsa bazı kusurlar kökünden bulunabilir; IBM'in ConTest aracı benzer işi daha gelişmiş biçimde yapar (Otomatik, [sayfa 189–190](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-189.js)).
- **Basit bir test yetmez.** Ek A'da iki iş parçacığının aynı sayacı artırdığı bozuk kod için yazılan test sorunun koşullarını kurar, ama sorun o kadar seyrek çıkar ki test onu çoğunlukla yakalayamaz: bir milyon yinelemeli on çalıştırmada sorun yalnız bir kez ortaya çıktı ve test başka bir makinede büyük olasılıkla yeniden ayarlanmalıdır (Ek A Eşzamanlılık II, Brett L. Schuchert: Çok İş Parçacıklı Kodu Test Etme, [sayfa 339–341](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-339.js)).
- **ConTest ile.** Ek A'nın yazarı Schuchert'in anlattığına göre kod ConTest ile enstrümanlanınca başarısızlık oranı on milyon yinelemede yaklaşık birden otuz yinelemede yaklaşık bire çıktı (İş Parçacığı Tabanlı Kodu Test Etmek İçin Araç Desteği, [sayfa 342](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-342.js)).

## Plan yaparken

- Eşzamanlı kodun testlerinde iş parçacıklarının sırası titretilerek değiştiriliyor mu, ve titretme üretimde kapalı mı? [sayfa 189–190](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-189.js)

## Çiğnendiğini gösteren işaretler

- Elle eklenmiş `sleep()` ya da `yield()` çağrılarının üretim koduna kalması; kitap bunun kodu gereksiz yere yavaşlattığını söyler [sayfa 189](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-189.js).

## Aşırıya kaçma

- Gelişmiş bir araç şart değildir: kitaba göre basit bir rastgele titretme düzeneği, biraz basit kalsa da daha gelişmiş bir aracın yerine makul bir seçenek olabilir (Otomatik, [sayfa 190](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-190.js)).
