---
type: İlke
title: Fonksiyon ya bir şey yapar ya bir soruya cevap verir
description: Fonksiyon ya bir nesnenin durumunu değiştirmeli ya da o nesne hakkında bilgi döndürmelidir; ikisini birden yapmak çoğu zaman kafa karıştırır. Kitabın `set` örneğinde asıl çözüm, komutu sorgudan ayırarak belirsizliğin ortaya çıkmasını engellemektir.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Komut Sorgu Ayrımı (sayfa 45–46), Hata Kodları Yerine İstisnaları Tercih Edin (sayfa 46)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T17:27:05Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:13:30Z" }
status: stable
---

## Ders

**Fonksiyonlar ya bir şey yapmalı ya da bir soruya cevap vermelidir, ikisini birden değil. Fonksiyon ya bir nesnenin durumunu değiştirmeli ya da o nesne hakkında bilgi döndürmelidir** [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js).

## Kitap ne diyor?

- **İkisini birden yapmak.** İkisini birden yapmak çoğu zaman kafa karışıklığına yol açar (3. bölüm, Komut Sorgu Ayrımı, [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js)).
- **`set(attribute, value)`.** Bu fonksiyon adı verilen bir niteliğin değerini atar; başarılıysa `true`, böyle bir nitelik yoksa `false` döndürür. Bu, `if (set("username", "unclebob"))` gibi tuhaf ifadelere yol açar. Bu satır "username" niteliğinin daha önce "unclebob" yapılıp yapılmadığını mı soruyor, yoksa başarıyla "unclebob" yapılıp yapılmadığını mı? Çağrıdan anlamı çıkarmak zordur, çünkü "set" sözcüğünün fiil mi sıfat mı olduğu belli değildir. Yazar onu fiil olarak düşünmüştür, ama `if` içinde sıfat gibi hissettirir [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js).
- **Yeniden adlandırmak pek yardım etmez.** Fonksiyonun adını `setAndCheckIfExists` yapmak `if` ifadesinin okunuşuna pek yardım etmez. Asıl çözüm komutu sorgudan ayırmaktır, böylece belirsizlik ortaya çıkamaz: önce `attributeExists("username")` ile sorulur, sonra `setAttribute("username", "unclebob")` ile atanır [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js).
- **Hata kodu da ince bir ihlaldir.** Komut fonksiyonlarından hata kodu döndürmek, komut ile sorgu ayrımının ince bir ihlalidir; komutların `if (deletePage(page) == E_OK)` gibi `if` koşullarında ifade olarak kullanılmasını teşvik eder (Hata Kodları Yerine İstisnaları Tercih Edin, [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js)). Bu biçim fiil–sıfat karışıklığına yol açmaz, ama derinlemesine iç içe yapılara yol açar [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js). ◇ Hata kodlarının ayrıntısı bu grubun sonraki bir konusundadır.

## Plan yaparken

- Fonksiyon hem bir nesnenin durumunu değiştirip hem de o nesne hakkında bilgi, örneğin işlemin başarılı olup olmadığını, mı döndürüyor? [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js)
- Fonksiyonun çağrısı bir `if` koşulunda hem soru hem komut gibi okunabiliyor mu? [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js)
- Komut ve sorgu iki ayrı fonksiyona ayrılabilir mi? [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js)

## Çiğnendiğini gösteren işaretler

- Durumu değiştiren ve başarısını `boolean` olarak döndüren bir fonksiyonun `if` içinde çağrılması: `if (set("username", "unclebob"))` [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js).
- Bir `if` koşulunda karşılaştırılan hata kodu döndüren komut: `if (deletePage(page) == E_OK)` [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js).
