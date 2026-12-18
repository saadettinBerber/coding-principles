---
type: Konu grubu
title: Sınıflar
description: Satırlar ve fonksiyonlar ne kadar özenli yazılırsa yazılsın, kod düzeninin daha üst seviyelerine dikkat edilmedikçe kod temiz olmaz; grup nesne ile veri yapısı arasındaki seçimi, Demeter yasasını, sınıfın boyutunu ve bütünlüğünü ve değişikliğin riskini azaltan düzeni kapsar.
tags: [clean-code]
x-book: "Clean Code, 6. bölüm Nesneler ve Veri Yapıları; 10. bölüm Sınıflar (Jeff Langr ile birlikte); 12. bölüm Ortaya Çıkış (Jeff Langr); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar grubu"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:05:38Z" }
status: draft
---

## Soru

**Bir sınıf verisini gizlemeli mi açmalı mı, başka nesnelerin içini ne kadar bilmeli, ne kadar büyük olmalı ve değişikliğin riskini azaltmak için nasıl düzenlenmeli?**

## Ders

**Kitaba göre ifadeler ve fonksiyonlar ne kadar özenle yazılmış olursa olsun, kodun daha üst düzeydeki düzeni ihmal edildikçe temiz koda varılamaz** (10. bölüm Sınıflar, Jeff Langr ile birlikte: giriş, [sayfa 135](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-135.js)). İstenen, az sayıda büyük sınıf yerine her biri tek bir sorumluluğu taşıyan, değişmek için tek bir nedeni olan ve birkaç başka sınıfla iş birliği yapan çok sayıda küçük sınıftır (Tek Sorumluluk İlkesi, [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js)).

Sınıfın verisini gizleyip gizlemeyeceği de bir seçimdir. Martin'e göre nesneler "davranışı dışarı açar ve veriyi gizler"; veri yapıları ise veriyi açar ve kayda değer bir davranış sunmaz. Martin seçimi, sistemin o bölümünde yeni tür mü yoksa yeni davranış mı ekleme esnekliği istendiğine bağlar (6. bölüm Nesneler ve Veri Yapıları: Sonuç, [sayfa 101](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-101.js)).

◇ Grubu bu bankanın düzeni kurar. Konular sınıfın verisini nasıl gösterdiğinden başlar; kimlerle konuştuğuna ve kullandığı nesnelerin iç yapısını ne kadar bildiğine, ne kadar büyük ve bütünlüklü olduğuna ve değişikliğin riskini nasıl azalttığına doğru ilerler. 10. bölümün Sınıf Düzeni ve Kapsülleme başlıkları üçüncü konuya girer. Kent Beck'in basit tasarım için dört kuralı (12. bölüm Ortaya Çıkış, Jeff Langr) kökteki [Basit tasarımın dört kuralı](../simple-design.md) düğümündedir; bu grupta yalnız yardımcı kaynaktır. 10. bölümün Değişimden Yalıtma başlığı Testler grubunda, [Soyutlamanın arkasından test](../tests/test-behind-abstraction/overview.md) konusunda yazıldı.

## Konular

1. [Nesne mi, veri yapısı mı?](objects-and-data-structures/overview.md): Bir tür verisini gizleyip davranış mı sunmalı, yoksa verisini açıp kayda değer bir davranış sunmadan mı kalmalı?
2. [Yabancılarla konuşma: Demeter yasası](law-of-demeter/overview.md): Bir modül, kullandığı nesnelerin iç yapısını ne kadar bilmeli?
3. [Küçük sınıf, tek sorumluluk](small-classes/overview.md): Bir sınıf ne kadar büyük olmalı, büyüklüğü neyle ölçülür?
4. [Bütünlüğü korumak küçük sınıflar doğurur](cohesion/overview.md): Bir sınıfın değişkenleri ve metotları ne zaman birbirine aittir, bütünlük azalınca ne yapılır?
5. [Değişim için düzenleme](organizing-for-change/overview.md): Sınıflar değişikliğin riskini azaltacak biçimde nasıl düzenlenir ve bu düzenlemeye ne zaman girişilir?

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../write-for-the-next-reader.md) — Karmaşıklığı düzenlemenin öncelikli amacı, geliştiricinin nereye bakacağını bilmesi ve bir anda yalnız doğrudan etkilenen karmaşıklığı anlamasıdır; büyük ve çok amaçlı sınıflar ise okuyucuyu o an bilmesi gerekmeyen şeylerin içinden geçmeye zorlar [sayfa 139–140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js).
