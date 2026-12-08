---
type: İlke
title: Ad kodlama taşımaz
description: Tür, kapsam ya da proje bilgisi adın içine kodlanmaz; bu kodlamalar okuyucuya çözülecek yük bindirir ve bugünkü ortamlar bu bilgiyi zaten verir.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger): Kodlamalardan Kaçının, Macar Notasyonu, Üye Önekleri, Arayüzler ve Uygulamalar (sayfa 23–24); 17. bölüm Kokular ve Sezgisel Kurallar, İsimler: Kodlamalardan Kaçının (sayfa 312–313), Genel Kurallar: Karartılmış Niyet (sayfa 295)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T12:31:36Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T14:46:11Z" }
status: stable
---

## Ders

**Tür ya da kapsam bilgisini adın içine kodlamak, okuyucuya çözülecek fazladan bir yük bindirir** [sayfa 23](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-23.js). Bugünkü ortamlar bu bilgiyi adları bozmadan verir [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).

## Kitap ne diyor?

- **Fazladan bir dil.** Her yeni çalışandan, zaten öğrenmesi gereken kodun yanında bir de kodlama "dili" öğrenmesini istemek makul görünmez. Kodlanmış adlar nadiren söylenebilir ve kolayca yanlış yazılır (2. bölüm, Kodlamalardan Kaçının, [sayfa 23](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-23.js)).
- **Macar notasyonu.** Fortran ve ilk BASIC gibi ad uzunluğu kısıtlı dillerde kodlama zorunluluktu. Derleyicinin türleri denetlemediği Windows C API döneminde de programcıların türleri hatırlamasına destek oluyordu. Bugünkü dillerde derleyici türleri hatırlar ve denetler; daha küçük sınıflara ve daha kısa fonksiyonlara doğru bir eğilim olduğu için değişkenin tanımı genellikle görülebilir (Macar Notasyonu, [sayfa 23](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-23.js)). Bu yüzden tür kodlaması artık yalnızca engeldir: adı ya da türü değiştirmeyi ve kodu okumayı zorlaştırır, okuyucuyu yanıltabilir [sayfa 24](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-24.js). Kitabın örneğinde türü `PhoneNumber` olan değişkenin adı hâlâ `phoneString`'dir; tür değişmiş, ad değişmemiştir [sayfa 24](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-24.js).
- **Üye önekleri.** Üye değişkenlerin başına `m_` koymaya artık gerek yoktur: sınıflar ve fonksiyonlar bunu gerektirmeyecek kadar küçük olmalı, üyeleri de editör vurgulamalı ya da renklendirmelidir. İnsanlar öneki çabucak görmezden gelmeyi öğrenir; önek sonunda görülmeyen bir kalabalığa ve eski kodun işaretine dönüşür (Üye Önekleri, [sayfa 24](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-24.js)).
- **Arayüzler.** Ottinger arayüzleri süslemeden bırakmayı tercih eder. Baştaki `I` (`IShapeFactory`) en iyi ihtimalle dikkat dağıtır, en kötü ihtimalle fazla bilgi verir. Arayüz ya da uygulamadan birini kodlamak zorundaysa uygulamayı seçer: `ShapeFactoryImp`, hatta çirkin bulduğu `CShapeFactory` bile arayüzü kodlamaktan iyidir (Arayüzler ve Uygulamalar, [sayfa 24](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-24.js)).
- **Proje önekleri.** Martin, `m_` ya da `f` gibi öneklerin bugünkü ortamlarda işe yaramadığını söyler. `vis_` (visual imaging system) gibi proje ya da alt sistem kodlamaları da dikkat dağıtır ve gereksizdir (17. bölüm, İsimler: Kodlamalardan Kaçının, [sayfa 312–313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js)).
- **Gizlenen niyet.** Uzayıp giden ifadeler, Macar notasyonu ve sihirli sayılar yazarın niyetini gizler. Kitabın `m_otCalc` örneği küçük ve yoğun görünse de neredeyse hiç anlaşılmaz (17. bölüm, Genel Kurallar: Karartılmış Niyet, [sayfa 295](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-295.js)).

## Plan yaparken

- Ad, türü ya da kapsamı taşıyor mu? Tür değişince ad da değişmek zorunda kalır mı? [sayfa 24](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-24.js)
- Ad, projeye ya da alt sisteme özgü bir önek taşıyor mu? [sayfa 312–313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js)
- Arayüzle uygulamayı ayırmak gerekiyorsa, kodlanan taraf uygulama mı? [sayfa 24](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-24.js)

## Çiğnendiğini gösteren işaretler

- Türü değiştiği hâlde eski türü söyleyen ad (`PhoneNumber phoneString`) [sayfa 24](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-24.js).
- `m_dsc` gibi önekli üye adları [sayfa 24](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-24.js).
- `vis_` gibi proje ya da alt sistem önekleri [sayfa 312–313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js).

## Aşırıya kaçma

- Kitaba göre arayüzler kodlamada bazen özel bir durumdur. Ottinger'ın görüşü kişisel bir tercihtir; kodlamak zorunluysa uygulamanın kodlanmasını önerir [sayfa 24](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-24.js).

## İlişkiler

- **hizmet eder:** [Ad yüksek sesle söylenebilir](pronounceable-names.md) — Kodlanmış adlar nadiren söylenebilir [sayfa 23](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-23.js).
