---
type: İlke
title: Nesne ile veri yapısı neredeyse birbirinin karşıtıdır
description: Nesneler verilerini soyutlamaların arkasına gizleyip davranış sunar, veri yapıları verilerini açar ve anlamlı davranışları yoktur. Prosedürel kod yeni fonksiyon eklemeyi, nesne yönelimli kod yeni tür eklemeyi kolaylaştırır; tersleri zorlaşır. Martin'e göre fonksiyonların türlerden daha sık değiştiği durumlar görece seyrektir.
tags: [clean-code]
x-book: "Clean Code, 6. bölüm Nesneler ve Veri Yapıları: Veri/Nesne Karşı Simetrisi, Sonuç (sayfa 95–97, 101); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: If/Else veya Switch/Case Yerine Çok Biçimliliği Tercih Edin (sayfa 299)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:05:38Z" }
status: draft
---

## Ders

**Martin'e göre nesne ile veri yapısının tanımları birbirini tamamlar ve neredeyse tam karşıttır: biri veriyi saklayıp onu işleyen fonksiyonları sunar, öteki veriyi ortaya koyar ve anlamlı bir fonksiyon taşımaz** (6. bölüm Nesneler ve Veri Yapıları: Veri/Nesne Karşı Simetrisi, [sayfa 95](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-95.js)). Bu karşıtlık değişikliğin maliyetinde görülür: veri yapılarına dayanan prosedürel kodda yeni bir fonksiyon ucuz, yeni bir yapı pahalıdır; nesne yönelimli kodda yeni bir sınıf ucuz, yeni bir fonksiyon pahalıdır [sayfa 97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js).

## Kitap ne diyor?

- **Şekil örneği.** Prosedürel çözümde davranışsız üç şekil sınıfı vardır ve bütün davranış `Geometry` sınıfındadır. Ona bir `perimeter()` eklemek şekillere de onlara bağlı sınıflara da dokunmaz; ama yeni bir şekil eklemek `Geometry`'deki bütün fonksiyonları değiştirmeyi gerektirir [sayfa 95–96](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-95.js). Nesne yönelimli çözümde `area()` çok biçimlidir: yeni şekil hiçbir fonksiyonu etkilemez, yeni fonksiyon ise bütün şekilleri değiştirir [sayfa 96](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-96.js).
- **Ziyaretçi deseninin bedeli.** Bir dipnotta, deneyimli tasarımcıların bu sorunu Ziyaretçi deseni ya da çift gönderimle aştığı, ama bu tekniklerin kendi maliyetleri olduğu ve genellikle yapıyı yeniden prosedürel bir programa döndürdüğü söylenir [sayfa 96](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-96.js).
- **Seçim eklenmek istenene göre.** Karmaşık bir sistemde yeni fonksiyonlardan çok yeni veri türleri eklemek istenen zamanlar olur; o zaman nesneler uygundur. Yeni veri türlerinden çok yeni fonksiyon eklemek istenen zamanlar da olur; o zaman prosedürel kod ve veri yapıları daha uygundur [sayfa 97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js). Bölümün sonucuna göre iyi geliştiriciler bu konuyu önyargısız kavrar ve işe uygun olanı seçer (Sonuç, [sayfa 101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js)).

## Plan yaparken

- Sistemin bu bölümüne daha çok yeni tür mü eklenmek istenecek, yeni fonksiyon mu? Seçilen yapı bu değişikliği kolaylaştırıyor mu? [sayfa 97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js)

## Çiğnendiğini gösteren işaretler

- ◇ Her yeni şekil, durum ya da kayıt türü için aynı fonksiyonların hepsinin değiştirilmesi; ya da her yeni işlem için bütün sınıfların değiştirilmesi. Kitap bunu iki yapının bedeli olarak verir [sayfa 96–97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-96.js); sık yaşanıyorsa yanlış yapının seçildiğine işaret saymak bizim çıkarımımızdır.

## Aşırıya kaçma

- Prosedürel yapının yeri vardır, ama Martin onu istisna sayar. 17. bölümde 6. bölüme dönerek fonksiyonların türlerden daha sık değiştiği durumların görece seyrek olduğunu, bu yüzden her switch ifadesine şüpheyle bakılması gerektiğini söyler (17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: If/Else veya Switch/Case Yerine Çok Biçimliliği Tercih Edin, [sayfa 299](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-299.js)). Bkz. [Bir seçim için tek switch, gözden uzak](../../names-and-functions/duplication-and-dead-code/one-switch.md).

