---
type: Konu
title: Nesne mi, veri yapısı mı?
description: Nesneler davranışı açığa çıkarıp veriyi gizler, veri yapıları veriyi açığa çıkarır ve kayda değer davranışları yoktur; biri yeni tür eklemeyi, öteki yeni fonksiyon eklemeyi kolaylaştırır. Veri, değişken başına getter ve setter ile değil soyut bir arayüzle gizlenir, ikisinin melezinden kaçınılır, veri aktarım nesnesi saf bir veri yapısı olarak kalır.
tags: [clean-code]
x-book: "Clean Code, 6. bölüm Nesneler ve Veri Yapıları: giriş, Veri Soyutlama, Veri/Nesne Karşı Simetrisi, Melez Yapılar, Veri Aktarım Nesneleri, Aktif Kayıt, Sonuç (sayfa 93–97, 99–101); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Çok Fazla Bilgi, If/Else veya Switch/Case Yerine Çok Biçimliliği Tercih Edin (sayfa 291–292, 299)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:05:38Z" }
status: draft
---

## Soru

**Bir tür verisini gizleyip davranış mı sunmalı, yoksa verisini açıp kayda değer bir davranış sunmadan mı kalmalı?**

## Ders

**Martin'e göre nesneler davranışı açığa çıkarıp veriyi gizler; bu, var olan davranışlara dokunmadan yeni tür eklemeyi kolaylaştırır, yeni davranış eklemeyi zorlaştırır. Veri yapıları ise veriyi açığa koyar ve kayda değer davranışları yoktur; yeni davranış eklemek kolay, yeni yapı eklemek zordur** (6. bölüm Nesneler ve Veri Yapıları: Sonuç, [sayfa 101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js)). Bazen yeni tür ekleme esnekliği istenir, başka zamanlarda yeni davranış ekleme esnekliği; iyi geliştiriciler bunu önyargısız kavrayıp işe uygun olanı seçer [sayfa 101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js). Martin 17. bölümde fonksiyonların türlerden daha sık değiştiği durumların görece seyrek olduğunu ekler [sayfa 299](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-299.js).

◇ Konunun kaynağı Martin'in 6. bölüm Nesneler ve Veri Yapıları'nın Demeter yasası dışındaki başlıkları ile 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar'daki Çok Fazla Bilgi ve If/Else veya Switch/Case Yerine Çok Biçimliliği Tercih Edin kurallarıdır. Demeter Yasası, Tren Kazaları ve Yapıyı Gizleme başlıkları [Yabancılarla konuşma: Demeter yasası](../law-of-demeter/overview.md) konusundadır.

## İlkeler

1. [Veri, değişken başına getter ve setter ile değil soyut bir arayüzle gizlenir](hide-data-behind-abstraction.md): Sınıf, verinin nasıl saklandığını göstermeden özünü işlemeyi sağlayan soyut bir arayüz sunar.
2. [Nesne ile veri yapısı neredeyse birbirinin karşıtıdır](data-object-anti-symmetry.md): Biri yeni tür, öteki yeni fonksiyon eklemeyi kolaylaştırır; seçim, eklenmek istenen değişikliğe göre yapılır.
3. [Yarı nesne, yarı veri yapısı melezlerden kaçınılır](avoid-hybrids.md): Melez yapılar iki dünyanın en kötü yanlarını birleştirir.
4. [Veri aktarım nesnesi saf bir veri yapısıdır](data-transfer-objects.md): Çoğu zaman ham veriyi nesnelere çeviren aşamaların ilkidir; iş kuralı taşımaz.

## ◇ Kitabın söylemedikleri

- Kitap, sistemin belli bir bölümüne ileride yeni türlerin mi yeni fonksiyonların mı ekleneceğinin nasıl kestirileceğini anlatmaz. Genel bir eğilim verir: fonksiyonların türlerden daha sık değiştiği durumlar görece seyrektir [sayfa 299](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-299.js).
- Kitap Ziyaretçi deseni gibi çözümlerin ne zaman maliyetine değdiğini söylemez; yalnız kendi maliyetleri olduğunu ve yapıyı genellikle prosedürel bir programa döndürdüğünü belirtir [sayfa 96](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-96.js).

## İlişkiler

- **hizmet eder:** [Sezgisel kurallarla düşün](../../reason-with-heuristics.md) — Her şeyin nesne olduğu fikri bir efsanedir [sayfa 97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js); iyi geliştiriciler nesne ile veri yapısı arasındaki seçimi önyargısız, eldeki işe göre yapar [sayfa 101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js).
