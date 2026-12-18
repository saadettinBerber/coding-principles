---
type: Konu
title: Değişim için düzenleme
description: Temiz bir sistemde sınıflar değişikliğin riskini azaltacak biçimde düzenlenir; buna girişmeyi asıl tetiklemesi gereken, sistemdeki değişikliğin kendisidir. İdeal bir sistem var olan kod değiştirilerek değil genişletilerek büyür. Üst sınıf ayrıntıyı ve genel olarak türevlerini bilmez, çok biçimli olabilecek fonksiyon statik yapılmaz.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Değişim İçin Düzenleme (sayfa 147–149); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Yanlış Soyutlama Seviyesindeki Kod, Üst Sınıfların Türevlerine Bağımlı Olması, Uygunsuz Statik (sayfa 290–291, 296)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:18:24Z" }
status: draft
---

## Soru

**Sınıflar değişikliğin riskini azaltacak biçimde nasıl düzenlenir ve bu düzenlemeye ne zaman girişilir?**

## Ders

**Kitaba göre temiz bir sistemde sınıflar değişikliğin riskini azaltacak biçimde düzenlenir. Yalnız bir alt kümeyle ilgili görünen private metotlar iyileştirme fırsatlarına işaret edebilir; ama harekete geçmeyi asıl tetiklemesi gereken, sistemdeki değişikliğin kendisidir** [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js). İdeal bir sistemde yeni özellikler var olan kodu değiştirerek değil, sistemi genişleterek eklenir [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js).

◇ Konunun kaynağı 10. bölüm Sınıflar'ın Değişim İçin Düzenleme başlığı ile 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar'daki üç kuraldır. 10. bölüm Sınıflar'ın Değişimden Yalıtma başlığı Testler grubunda, [Değişken ayrıntı bir soyutlamanın arkasına alınır](../../tests/test-behind-abstraction/isolate-from-change.md) kartında yazıldı. O başlık ayrıntının etkisini arayüzler ve soyut sınıflarla yalıtmayı ve testte sabit bir uygulama vermeyi anlatır [sayfa 149–150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js).

## İlkeler

1. [Sınıfı yeniden düzenlemenin asıl tetikleyicisi değişikliğin kendisi olmalıdır](change-is-the-trigger.md): Sınıf mantıksal olarak tamam sayılıyorsa sorumlulukları ayırmaya gerek yoktur; açılması gerektiğinde tasarımı düzeltmek düşünülür.
2. [İdeal sistem değiştirilerek değil, genişletilerek büyür](open-closed.md): Sınıflar genişletmeye açık, değişikliğe kapalı olmalıdır.
3. [Üst sınıf ayrıntıyı ve genel olarak türevlerini bilmez](base-knows-no-details.md): Genel kavramlar üst sınıfta, ayrıntılar türevlerde durur; ayrım eksiksiz olmalıdır.
4. [Çok biçimli olabilecek fonksiyon statik yapılmaz](prefer-nonstatic.md): Kararsız kalınınca fonksiyon statik yapılmaz.

## ◇ Kitabın söylemedikleri

- Kitap `Sql` örneğinde genişletmeyi alt sınıflarla gösterir; kalıtım ile bileşim arasında ne zaman hangisinin seçileceğini tartışmaz [sayfa 147–149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).
- Kitap bir sınıfın "öngörülebilir gelecekte" değişip değişmeyeceğinin nasıl kestirileceğini söylemez [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).

## İlişkiler

- **dayanır:** [Sezgisel kurallarla düşün](../../reason-with-heuristics.md) — Yalnız bir alt kümeye hizmet eden private metotlar iyileştirme fırsatlarını bulmak için yararlı bir sezgisel kural olabilir, ama harekete geçmeyi asıl tetiklemesi gereken sistemdeki değişikliktir [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).
