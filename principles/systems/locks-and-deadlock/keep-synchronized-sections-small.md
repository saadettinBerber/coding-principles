---
type: İlke
title: Senkronize bölümler olabildiğince küçük tutulur
description: Kilitler gecikme ve ek yük getirdiği için pahalıdır; ama kritik bölümler korunmalıdır. Senkronizasyonu en küçük kritik bölümün ötesine yaymak çekişmeyi artırır ve performansı düşürür; kitaba göre olabildiğince çok değil, olabildiğince az senkronize etmek her zaman daha iyidir.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): Senkronize Bölümleri Küçük Tutun (sayfa 185); Ek A Eşzamanlılık II (Brett L. Schuchert): Geçirimi Artırmak (sayfa 333–334)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:38:03Z" }
status: draft
---

## Ders

**Schuchert iki gerçeği yan yana koyar: kilit bedavaya gelmez, çünkü bekletir ve yük ekler; korunması gereken kritik bölüm de korunmasız bırakılamaz. Çıkış yolu, kritik bölümleri az ve senkronize bölümleri olabildiğince küçük tutmaktır** (13. bölüm Eşzamanlılık, Brett L. Schuchert: Senkronize Bölümleri Küçük Tutun, [sayfa 185](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-185.js)).

## Kitap ne diyor?

- **Kilit pahalıdır.** `synchronized` bir kilit getirir ve aynı kilitle korunan bölümlerden aynı anda yalnız bir iş parçacığı geçer. Kitaba göre kilitler gecikme ve ek yük getirdiği için pahalıdır; bu yüzden koda `synchronized` serpiştirmek istenmez [sayfa 185](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-185.js).
- **Acemi çözümü.** Bazı acemi programcılar kritik bölüm sayısını azaltmak için onları çok büyük tutar; kitaba göre senkronizasyonu en küçük kritik bölümün ötesine yaymak çekişmeyi artırır ve performansı düşürür [sayfa 185](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-185.js).
- **Ek A'daki örnek.** Sayfa içeriklerini getiren `PageIterator` birçok iş parçacığı arasında paylaşılabilir. Kitaba göre örnekteki senkronize blok çok küçüktür ve yalnız `PageIterator`'ın derinindeki kritik bölümü içerir; olabildiğince çok değil, olabildiğince az senkronize etmek her zaman daha iyidir (Ek A Eşzamanlılık II, Brett L. Schuchert: Geçirimi Artırmak, [sayfa 334](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-334.js)).

## Plan yaparken

- Senkronize blok yalnız gerçekten korunması gereken kritik bölümü mü kapsıyor? [sayfa 185](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-185.js)

## Çiğnendiğini gösteren işaretler

- Kritik bölüm sayısını azaltmak için en küçük kritik bölümün ötesine uzatılmış, çok büyük tutulan kritik bölüm [sayfa 185](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-185.js).
