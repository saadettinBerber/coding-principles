---
type: İlke
title: Fonksiyon beklenen davranışı gerçekleştirir
description: En az şaşırtma ilkesine göre her fonksiyon ya da sınıf, başka bir programcının makul olarak bekleyeceği davranışları gerçekleştirmelidir; bariz bir davranış eksikse okuyucular fonksiyon adlarına güvenemez ve kodun ayrıntılarını okumak zorunda kalır.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Açık Davranış Gerçekleştirilmemiş (sayfa 288–289), Tutarsızlık (sayfa 292), Yanlış Yerleştirilmiş Sorumluluk (sayfa 295–296); 12. bölüm Ortaya Çıkış (Jeff Langr): İfade Gücü (sayfa 175)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T17:27:05Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:13:30Z" }
status: stable
---

## Ders

**En Az Şaşırtma İlkesine göre her fonksiyon ya da sınıf, başka bir programcının makul olarak bekleyebileceği davranışları gerçekleştirmelidir** [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js).

## Kitap ne diyor?

- **`StringToDay`.** Bir günün adını o günü temsil eden enum'a çeviren `DayDate.StringToDay(String dayName)` fonksiyonunda Martin, `"Monday"` dizgisinin `Day.MONDAY`'e çevrilmesini, yaygın kısaltmaların da çevrilmesini ve büyük–küçük harf farkının gözetilmemesini beklerdi (17. bölüm, Genel Kurallar: Açık Davranış Gerçekleştirilmemiş, [sayfa 288–289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js)).
- **Güven kaybı.** Bariz bir davranış gerçekleştirilmediğinde kodun okuyucuları ve kullanıcıları fonksiyon adları konusundaki sezgilerine artık güvenemez. Asıl yazara güvenlerini yitirir ve kodun ayrıntılarını okumaya dönmek zorunda kalırlar [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).
- **Benzer işler aynı biçimde.** Bir şeyi belli bir biçimde yapıyorsanız, benzer bütün şeyleri de aynı biçimde yapın. Kitap bunu en az şaşırtma ilkesine dayandırır (Tutarsızlık, [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js)).
- **Kod beklendiği yerde.** En az şaşırtma ilkesi kodun nereye konacağında da devreye girer: kod, okuyucunun doğal olarak beklediği yerde olmalıdır. `getTotalHours` ile `saveTimeCard` arasında, adıyla toplamı hesapladığını ima eden hangisidir? Cevap açık olmalıdır (Yanlış Yerleştirilmiş Sorumluluk, [sayfa 295–296](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-295.js)).
- **Sorumluluğa şaşırmamak.** 12. bölüme göre bir sınıf ya da fonksiyon adını duyduğumuzda, sorumluluklarını keşfettiğimizde şaşırmamak isteriz (12. bölüm Ortaya Çıkış, Jeff Langr: İfade Gücü, [sayfa 175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js)). ◇ Bölüm bu isteği en az şaşırtma ilkesi diye adlandırmaz.

## Plan yaparken

- Başka bir programcı bu fonksiyondan, adına bakarak hangi davranışları makul olarak bekler; hepsi gerçekleştiriliyor mu? [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js)
- Benzer işler kodun başka yerlerinde nasıl yapılıyor; bu fonksiyon da aynı biçimde mi yapıyor? [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js)
- Fonksiyon, okuyucunun onu doğal olarak arayacağı yerde mi? [sayfa 295](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-295.js)

## Çiğnendiğini gösteren işaretler

- Adının çağrıştırdığı bariz bir davranışı yapmayan fonksiyon, örneğin kısaltmaları ya da büyük–küçük harf farkını tanımayan bir gün adı çevirici [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).
- Okuyucunun fonksiyon adına güvenemeyip gövdesini okumak zorunda kaldığı kod [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).

## Aşırıya kaçma

- Toplamın, rapor yazdırılırken değil zaman kartları kabul edilirken hesaplanması için bazen başarım nedenleri olabilir. Kitaba göre bu iyidir, ama fonksiyonların adları bunu yansıtmalıdır; örneğin zaman kartı modülünde bir `computeRunningTotalOfHours` fonksiyonu olmalıdır [sayfa 296](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-296.js).
