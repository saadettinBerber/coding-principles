---
type: Konu
title: Eşzamanlılık savunma ilkeleri
description: Eşzamanlılık kodu öteki koddan ayrı tutulur ve iş parçacığı yönetimi az yerde toplanır. Paylaşılan veri en aza indirilir; kütüphane ve temel çalışma modelleri tanınır; kapanış erken düşünülür.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): Eşzamanlılık Savunma İlkeleri, Tek Sorumluluk İlkesi, Türeme: Verinin Kapsamını Sınırlayın, Türeme: Verinin Kopyalarını Kullanın, Türeme: İş Parçacıkları Mümkün Olduğunca Bağımsız Olmalı, Kütüphanenizi Tanıyın, İş Parçacığına Güvenli Koleksiyonlar, Çalışma Modellerinizi Tanıyın, Doğru Kapanış Kodu Yazmak Zordur, Sonuç (sayfa 180–186, 190); Ek A Eşzamanlılık II (Brett L. Schuchert): İstemci/Sunucu Örneği: Sunucu Gözlemleri, Sonuç; Kütüphanenizi Tanıyın (sayfa 319–321, 326–329)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:35:57Z" }
status: draft
---

## Soru

**Eşzamanlı kod hangi ilkelerle sade ve güvenli tutulur; hangi kütüphaneler ve çalışma modelleri bilinmelidir?**

## Ders

**Schuchert sistemleri eşzamanlı kodun sorunlarından korumak için bir dizi ilke ve teknik verir** (13. bölüm Eşzamanlılık, Brett L. Schuchert: Eşzamanlılık Savunma İlkeleri, [sayfa 180](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-180.js)). İlki, eşzamanlılık kodunu öteki koddan ayrı tutmaktır [sayfa 181](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js). Bölümün sonucu da aynı yere döner: önce ve her şeyden önce tek sorumluluk ilkesine uyulur, iş parçacığından haberli kod habersiz koddan ayrılır ve küçük, odaklı tutulur (Sonuç, [sayfa 190](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-190.js)).

◇ Konunun kaynağı Brett L. Schuchert'in 13. bölüm Eşzamanlılık'taki Eşzamanlılık Savunma İlkeleri, Kütüphanenizi Tanıyın, Çalışma Modellerinizi Tanıyın ve Doğru Kapanış Kodu Yazmak Zordur başlıkları ile Ek A'daki İstemci/Sunucu Örneği'nin Sunucu Gözlemleri ve Sonuç başlıkları ile Kütüphanenizi Tanıyın bölümüdür. Senkronize bölümler, metotlar arası bağımlılıklar ve ölü kilit "Kilitler ve ölü kilit" konusuna kalır.

## İlkeler

1. [Eşzamanlılık kodu öteki koddan ayrı tutulur](separate-concurrency-code.md): İş parçacığı yönetimi az sayıda, iyi denetlenen yerde toplanır.
2. [Paylaşılan veri en aza indirilir](minimize-shared-data.md): Erişim sınırlanır, kopyalar kullanılır, iş parçacıkları bağımsız tutulur.
3. [Eşzamanlılık kütüphanesi tanınır](know-your-library.md): Güvenli koleksiyonlar, Executor ve mümkün olduğunda kilitlemeyen çözümler kullanılır; güvenli olmayan sınıflar bilinir.
4. [Temel çalışma modelleri öğrenilir](know-execution-models.md): Sorunların çoğu muhtemelen üç temel sorunun bir çeşidi olacaktır.
5. [Kapanış erken düşünülür](think-about-shutdown-early.md): Düzgün kapanış muhtemelen düşünülenden zordur ve beklenenden uzun sürer.

## ◇ Kitabın söylemedikleri

- Kitabın kütüphane örnekleri ve paket önerileri Java 5'e göredir (`java.util.concurrent`, `Executor`, atomik sınıflar); genel öneri, elde olan sınıfları gözden geçirmektir. Sonraki Java sürümlerinin ya da başka dillerin araçlarını anmaz [sayfa 182–183](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-182.js).
- Kitap kopya kullanmanın ek yükünün ne zaman kazancı aştığını ölçmenin yolunu vermez; denemenin değerli olduğunu söyler [sayfa 182](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-182.js).

## İlişkiler

- **dayanır:** [İyileştirmeden önce anla](../../understand-before-improving.md) — Bölümün sonucuna göre eşzamanlılık sorunlarının olası kaynakları bilinmeli, kütüphane öğrenilmeli ve temel algoritmalar tanınmalıdır (Sonuç, [sayfa 190–191](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-190.js)).
- **dayanır:** [Sınıfın değişmek için tek bir nedeni olmalıdır](../../classes/small-classes/single-responsibility.md) — Kitap savunma ilkelerinin ilki olarak tek sorumluluk ilkesini verir: eşzamanlılık tasarımı kendi başına bir değişme nedenidir [sayfa 181](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js).
