---
type: İlke
title: Ölü kilit, dört koşuldan biri kırılarak önlenir
description: Ölü kilit için karşılıklı dışlama, kilitlen ve bekle, önalım olmaması ve döngüsel bekleme koşullarının dördü birden gerekir; herhangi biri kırılırsa ölü kilit olamaz. Her kırma yolunun bir bedeli vardır; en yaygını, bütün iş parçacıklarının kaynakları aynı küresel sırayla almasıdır.
tags: [clean-code]
x-book: "Clean Code, Ek A Eşzamanlılık II (Brett L. Schuchert): Ölü Kilit, Karşılıklı Dışlama, Kilitlen ve Bekle, Önalım Yok, Döngüsel Bekleme, Karşılıklı Dışlamayı Kırmak, Kilitlen ve Bekleyi Kırmak, Önalımı Kırmak, Döngüsel Beklemeyi Kırmak (sayfa 335–339)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:38:03Z" }
status: draft
---

## Ders

**Schuchert'e göre ölü kilidi gerçekten çözmek için ona neyin yol açtığını anlamak gerekir. Ölü kilit için dört koşulun hepsi birden geçerli olmalıdır; herhangi biri kırılırsa ölü kilit mümkün olmaz** (Ek A Eşzamanlılık II, Brett L. Schuchert: Ölü Kilit, [sayfa 336–337](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-336.js)).

## Kitap ne diyor?

- **Örnek.** Biri veritabanı, öteki ana depo bağlantıları için onar kişilik iki havuzu olan bir uygulamada, oluşturma işlemi bağlantıları bir sırayla, güncelleme işlemi ters sırayla alır. On oluşturma ve on güncelleme aynı anda ilk bağlantılarını aldıktan sonra kesintiye uğrarsa her grup ötekinin tuttuğu bağlantıyı bekler [sayfa 335–336](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-335.js).
- **Dört koşul.** Karşılıklı dışlama (kaynak aynı anda birden çok iş parçacığınca kullanılamaz ve sayısı sınırlıdır), kilitlen ve bekle (iş parçacığı gereken her şeyi alıp işini bitirene kadar elindekini bırakmaz), önalım yok (bir iş parçacığı kaynağı ötekinin elinden alamaz) ve döngüsel bekleme (iki iş parçacığı birbirinin tuttuğu kaynağı bekler) [sayfa 336–337](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-336.js).
- **Kırma yolları ve bedelleri.** Karşılıklı dışlama, aynı anda kullanılabilen kaynaklarla, kaynak sayısını artırarak ya da hiçbirine el koymadan önce hepsinin boş olduğunu denetleyerek kırılabilir; ama çoğu kaynak sınırlıdır. Kilitlen ve bekle, meşgul bir kaynak görülünce her şeyi bırakıp baştan başlayarak kırılır; açlık ve canlı kilit doğurabilir, ama başka her şey başarısız olunca neredeyse her zaman uygulanabilir. Önalım genellikle sahibinden kaynağı istemeyle kırılır; isteklerin yönetimi zor olabilir [sayfa 337–338](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-337.js).
- **En yaygın yol.** Kitaba göre en yaygın yaklaşım döngüsel beklemeyi kırmaktır: bütün iş parçacıkları kaynakların küresel bir sırası üzerinde anlaşıp onları bu sırayla alırsa ölü kilit olanaksızdır. Bunun da sorunları olabilir: alma sırası kullanım sırasına uymayabilir ve kaynaklar gereğinden uzun kilitli kalabilir; ikinci kaynağın kimliği ilkinden çıkıyorsa sıralama hiç mümkün olmayabilir (Döngüsel Beklemeyi Kırmak, [sayfa 338–339](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-338.js)).

## Plan yaparken

- Birden çok kaynağı tutan işlemler, kaynakları herkesin uyduğu aynı sırayla mı alıyor? [sayfa 338](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-338.js)
- Seçilen önleme yolunun bedeli (açlık, canlı kilit, gereğinden uzun tutulan kaynak) biliniyor mu? [sayfa 338–339](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-338.js)

## Çiğnendiğini gösteren işaretler

- Aynı kaynakları farklı sırayla alan iki işlem [sayfa 335–336](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-335.js).

## Aşırıya kaçma

- Hiçbir yol bedelsiz değildir. Kitap, ölü kilitten kaçınma yollarından kimisinin iş parçacıklarını aç bıraktığını, kimisinin işlemciyi yorup yanıt süresini uzattığını söyler. En iyi stratejiyi bulmak için iş parçacığıyla ilgili kısmı ayarlanabilir ve denenebilir biçimde ayrı tutmayı önerir [sayfa 339](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-339.js).
