---
type: İlke
title: Sınırdaki arayüz sistemde dolaştırılmaz
description: Üçüncü taraf bir arayüz sistemin içinde elden ele geçirilmez; onu kullanan sınıfta ya da yakın sınıf ailesinde tutulur, uygulamanın ihtiyacına göre biçilmiş bir sınıfla sarmalanır ya da bir adaptörle çevrilir. Kontrol ettiğin şeye bağımlı olmak, kontrol etmediğin şeye bağımlı olmaktan daha iyidir.
tags: [clean-code]
x-book: "Clean Code, 8. bölüm Sınırlar (James Grenning): Üçüncü Taraf Kod Kullanmak, Temiz Sınırlar (sayfa 114–115, 120); 7. bölüm Hata Yönetimi (Michael Feathers): İstisna Sınıflarını Çağıranın İhtiyaçlarına Göre Tanımlayın (sayfa 109)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:39:32Z" }
status: draft
---

## Ders

**Grenning, `Map` gibi bir sınır arayüzünü sistemde elden ele geçirmemeyi önerir: arayüz, kullanıldığı sınıfta ya da yakın sınıf ailesinde kalmalı, dışa açık arayüzlere ne argüman olarak girmeli ne de onlardan dönmelidir** [sayfa 115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js). Ona göre kontrol ettiğin bir şeye bağımlı olmak daha iyidir; aksi hâlde kontrol etmediğin şey sonunda seni kontrol etmeye başlayabilir [sayfa 120](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-120.js).

## Kitap ne diyor?

- **Doğal gerilim.** Üçüncü taraf paket sağlayanlar geniş bir kitleye uymak için arayüzlerini geniş tutar, kullananlar ise kendi ihtiyacına odaklı bir arayüz ister. Bu gerilim sistemin sınırlarında sorun çıkarabilir (8. bölüm Sınırlar, James Grenning: Üçüncü Taraf Kod Kullanmak, [sayfa 114](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-114.js)).
- **Geniş arayüzün riski.** Elden ele dolaşan bir `Map`'i alan herkes `clear()` ile onu boşaltabilir ve içine her türden nesne koyabilir [sayfa 114](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-114.js). Arayüz bir gün değişirse düzeltilecek yer sayısı çok olur; Grenning, Java'ya jenerik türler geldiğinde gereken değişikliğin büyüklüğü yüzünden onları kullanamayan sistemler gördüklerini söyler [sayfa 115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js).
- **`Sensors` sınıfı.** `Map`, uygulamanın ihtiyacına göre biçilmiş bir `Sensors` sınıfının içine alınınca sınırdaki arayüz gizlenir ve uygulamanın geri kalanını çok az etkileyerek değişebilir. Böyle bir sınıf daha kolay anlaşılır, daha zor yanlış kullanılır ve tasarım ile iş kurallarını zorunlu kılabilir [sayfa 115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js).
- **Az başvuru noktası.** Üçüncü taraf sınırlar, kodda onlara başvuran çok az yer bırakılarak yönetilir: `Map`'teki gibi sarmalanır ya da kendi arayüzümüzden sağlanan arayüze çeviren bir adaptör kullanılır. İki durumda da kod kendini daha iyi anlatır ve üçüncü taraf kod değişince daha az bakım noktası kalır (Temiz Sınırlar, [sayfa 120](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-120.js)).
- **Hata yönetiminde de.** Michael Feathers'ın yazdığı 7. bölüm de üçüncü taraf arayüzleri sarmalamayı en iyi uygulamalardan biri sayar (7. bölüm Hata Yönetimi, Michael Feathers: İstisna Sınıflarını Çağıranın İhtiyaçlarına Göre Tanımlayın, [sayfa 109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js)); bu, [İstisna bağlam taşır ve çağıranın ihtiyacına göre tanımlanır](../../names-and-functions/error-handling/exception-context-and-classes.md) kartında anlatılır.

## Plan yaparken

- Üçüncü taraf bir tür, onu kullanan sınıfın dışına, dışa açık bir arayüzden taşınıyor mu? [sayfa 115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js)
- Üçüncü taraf kodun ayrıntılarını bilen yerlerin sayısı az mı? [sayfa 120](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-120.js)

## Çiğnendiğini gösteren işaretler

- Sistemin her yerinde tekrar eden, `Map`'ten nesne alıp tür dönüştüren kod [sayfa 115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js).
- Dışa açık arayüzlerden döndürülen ya da onlara verilen sınır arayüzleri [sayfa 115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js).

## Aşırıya kaçma

- Her `Map` kullanımının böyle sarmalanması gerekmez. Öneri, sınırdaki arayüzü sistemin içinde dolaştırmamaktır [sayfa 115](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-115.js).
