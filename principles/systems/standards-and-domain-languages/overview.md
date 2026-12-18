---
type: Konu
title: Standartlar ve alana özgü diller
description: Standartlar akıllıca, kanıtlanabilir bir değer kattıklarında kullanılır; Wampler pek çok ekibin daha hafif tasarımlar yeterli olacakken EJB2'yi bir standart olduğu için kullandığını söyler. Sistem kendi alanının dilini konuşur; iyi bir alana özgü dil, alan kavramı ile kod arasındaki iletişim boşluğunu en aza indirir.
tags: [clean-code]
x-book: "Clean Code, 11. bölüm Sistemler (Kevin Dean Wampler): Standartları Akıllıca Kullanın, Kanıtlanabilir Değer Kattıklarında; Sistemler Alana Özgü Dillere İhtiyaç Duyar (sayfa 168–169); 3. bölüm Fonksiyonlar: Sonuç (sayfa 49); 9. bölüm Birim Testleri: Alana Özgü Test Dili (sayfa 127)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:26:57Z" }
status: draft
---

## Soru

**Bir standart ne zaman benimsenir, sistem kendi alanının dilini nasıl konuşur?**

## Ders

**Wampler standartları akıllıca, kanıtlanabilir bir değer kattıklarında kullanmayı önerir; pek çok ekibin daha hafif tasarımlar yeterli olacakken EJB2'yi bir standart olduğu için kullandığını söyler** [sayfa 168](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js). İyi bir alana özgü dil, alan kavramı ile onu gerçekleştiren kod arasındaki iletişim boşluğunu en aza indirir; etkili kullanıldığında da niyeti uygun soyutlama düzeyinde göstermeyi sağlar [sayfa 168–169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js).

◇ Konunun kaynağı Kevin Dean Wampler'ın 11. bölüm Sistemler'de, Sonuç'tan önceki son iki başlığıdır. İki başlık da Wampler'ın bina inşaatı benzetmesine dayanır; onları bir konuda toplamak bizim düzenimizdir.

Alana özgü dil fikri kitabın başka yerlerinde de geçer. Martin'e göre her sistem, programcıların onu anlatmak için tasarladığı alana özgü bir dille kurulur (3. bölüm Fonksiyonlar: Sonuç, [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js)); bkz. [İsimler ve fonksiyonlar](../../names-and-functions/overview.md). Testler için de alana özgü bir dil kurulur (9. bölüm Birim Testleri: Alana Özgü Test Dili, [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js)); bkz. [Testler kendi alana özgü dilini kurar](../../tests/writing-clean-tests/testing-language.md).

## İlkeler

1. [Standart, kanıtlanabilir değer kattığında benimsenir](use-standards-wisely.md): Standartlar yeniden kullanımı kolaylaştırır, ama standart oldukları için seçilmez.
2. [Sistem kendi alanının dilini konuşur](domain-specific-languages.md): İyi bir alana özgü dil, alan kavramı ile kod arasındaki iletişim boşluğunu en aza indirir.

## ◇ Kitabın söylemedikleri

- Kitap bir standardın "kanıtlanabilir değerinin" nasıl gösterileceğini, hangi ölçüyle karşılaştırılacağını söylemez [sayfa 168](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js).
- Kitap alana özgü bir dili kurmanın ve sürdürmenin bedelinden, ne zaman ayrı bir betik dili ne zaman bir API seçileceğinden söz etmez; bir dipnotta örnek olarak bir kaynak ve JMock'u gösterir [sayfa 168–169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js).

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Etkili kullanılan alana özgü diller, geliştiricinin kodun niyetini uygun soyutlama düzeyinde göstermesini sağlar [sayfa 169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js).
