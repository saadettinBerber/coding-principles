---
type: Konu
title: Ad niyeti taşır
description: Bir ad okuyucuya neden var olduğunu, ne yaptığını ve nasıl kullanıldığını söyler; yanlış ipucu vermez, gerektiği kadar bağlam taşır ve anlamı kayınca değiştirilir.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger) (sayfa 17–30); 3. bölüm Fonksiyonlar: Betimleyici İsimler Kullanın, Fonksiyon Argümanları (sayfa 39–40); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar (sayfa 297, 300) ve İsimler (sayfa 309–312)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T11:16:14Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T11:31:01Z" }
status: stable
---

## Soru

**Bir ad okuyucuya ne söylemeli?**

## Ders

**Ad, okuyucunun koda sorduğu sorulara cevap verir.** Bir ad neden var olduğunu, ne yaptığını ve nasıl kullanıldığını söyler. Açıklamak için yorum isteyen ad niyetini göstermiyordur [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js). Kitaba göre yazılımı okunur kılan şeyin yüzde 90'ı adlardır [sayfa 309](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-309.js).

◇ Konunun ana kaynağı, Tim Ottinger'ın yazdığı 2. bölümdür [sayfa 17](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-17.js). 3. bölümün fonksiyon adlarıyla ilgili kısmı ve 17. bölümün İsimler grubu onu tamamlar.

## İlkeler

1. [Ad, sorulara cevap verir](names-answer-questions.md): Ad neden var olduğunu, ne yaptığını ve nasıl kullanıldığını söyler.
2. [Ad yanlış ipucu vermez](no-misleading-names.md): Yerleşik anlamı farklı sözcükler ve birbirine çok benzeyen adlar okuyucuyu yanıltır.
3. [Farklı adlar farklı anlam taşır](meaningful-distinctions.md): Adlar farklıysa anlamları da farklıdır. Sayı dizisi ve gürültü sözcükleri ayrım değildir.
4. [Uzun ama açık ad, kısa bilmeceden iyidir](long-clear-names.md): Uzun ve betimleyici ad, kısa bir bilmeceden iyidir. Adın uzunluğu kapsamıyla ilişkili olmalıdır.
5. [Ad, bulunduğu soyutlama düzeyini korur](names-at-the-right-abstraction.md): Ad, uygulama ayrıntısını değil bulunduğu düzeyi yansıtır.
6. [Bağlam: ne eksik ne fazla](just-enough-context.md): Bağlamı iyi adlandırılmış bir sınıf, fonksiyon ya da ad alanı verir. Gereğinden fazla bağlam gürültüdür.
7. [İyi ad zaman alır, değiştirmekten korkulmaz](rename-without-fear.md): Birkaç ad denenir. Anlam kaydıkça ad değiştirilir.

## ◇ Kitabın söylemedikleri

- Kitap, bir adın ne zaman genelleştirileceğine dair kural vermez. Modem örneğinde özgül adlar "birçok uygulama için" yerindedir [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js).
- Kitap, dışarıya açık bir API'de ya da başka ekiplerin kullandığı bir adda ad değiştirmenin nasıl güvenle yapılacağını anlatmaz.

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Kitaba göre iyi adlardan kodu okuyan herkes, yazarı da dahil, memnun olur [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js).
