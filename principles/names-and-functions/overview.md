---
type: Konu grubu
title: İsimler ve fonksiyonlar
description: Kodun en küçük parçaları olan adlar ve fonksiyonlar okuyucuya niyetini söyler; grup yorumları, biçimlendirmeyi ve hata yönetimini de kapsar.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger); 3. bölüm Fonksiyonlar; 4. bölüm Yorumlar; 5. bölüm Biçimlendirme; 7. bölüm Hata Yönetimi (Michael Feathers); 17. bölüm Kokular ve Sezgisel Kurallar, Yorumlar, Fonksiyonlar ve İsimler grupları"
generated: { by: "claude/opus-5.5", at: "2026-11-30T11:35:22Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T11:38:50Z" }
status: stable
---

## Soru

**Kodun en küçük parçaları, adlar ve fonksiyonlar, okuyucuya niyetini nasıl söyler?**

## Ders

**Adlar ve fonksiyonlar birlikte okunur.** Ward'ın ilkesine göre temiz kod üzerinde çalıştığınızı, her rutin aşağı yukarı beklediğiniz gibi çıktığında anlarsınız. Martin'e göre bu ilkeye ulaşmada işin yarısı, tek iş yapan küçük fonksiyonlara iyi ad seçmektir [sayfa 39](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-39.js).

Martin 3. bölümün Sonuç kısmında şunu söyler: Her sistem, programcıların onu betimlemek için tasarladığı alana özgü bir dille kurulur. Fonksiyonlar bu dilin fiilleri, sınıflar da isimleridir. Usta programcılar sistemleri yazılacak programlar olarak değil, anlatılacak hikâyeler olarak görür [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js). Kitaba göre yazılımı okunur kılan şeyin yüzde 90'ı adlardır [sayfa 309](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-309.js).

◇ Grubu bu bankanın düzeni kurar. Adlar ve fonksiyonlar birbirine çok bağlı olduğu için tek grupta durur. Yorumlar, biçimlendirme ve hata yönetimi de aynı okumayı doğrudan etkilediği için bu gruba girer.

## Konular

1. [Ad niyeti taşır](names-carry-intent/overview.md): Bir ad okuyucuya ne söylemeli?
2. [Ad ekibin ortak dili](team-language/overview.md): Adlar ekipte nasıl okunur, aranır ve tutarlı kalır?
3. [Küçük ve tek işli fonksiyon](small-functions/overview.md): Fonksiyon ne kadar küçük olmalı, "tek iş" ne demek?
4. [Fonksiyon argümanları](function-arguments/overview.md): Kaç argüman olmalı, nasıl verilmeli?
5. [Fonksiyon adının söylediği](what-the-name-says/overview.md): Bir fonksiyon adının söylediğinden fazlasını yapabilir mi?
6. [Tekrar, switch ve ölü kod](duplication-and-dead-code/overview.md): Tekrar ve gereksiz kod nasıl ayıklanır?
7. [Hata yönetimi mantığı gizlemez](error-handling/overview.md): Hatalar, kodun asıl mantığını gizlemeden nasıl ele alınır?
8. [Yorum ne zaman yerini hak eder?](when-to-comment/overview.md): Yorum ne zaman gerekli, ne zaman kod yeterli?
9. [Yalan söyleyen yorumlar](lying-comments/overview.md): Hangi yorumlar zarar verir, neden?
10. [Okunacak biçimde dizmek](formatting/overview.md): Bir dosya yukarıdan aşağı okunacak biçimde nasıl dizilir?

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../write-for-the-next-reader.md) — Temiz kodda her rutin aşağı yukarı beklendiği gibi çıkar [sayfa 39](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-39.js). Yazılımı okunur kılan şeyin yüzde 90'ı adlardır [sayfa 309](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-309.js).
