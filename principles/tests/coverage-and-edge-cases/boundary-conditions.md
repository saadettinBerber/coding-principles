---
type: İlke
title: Sınır koşulları tek tek sınanır
description: Algoritmanın ortası çoğu zaman doğru kurulur, sınırları yanlış değerlendirilir; köşe ve sınır durumları sezgiye bırakılmaz, her biri aranıp ona bir test yazılır.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Test Başına Tek Kavram (sayfa 132); 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın (sayfa 269); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Sınırlarda Yanlış Davranış; Testler: Sınır Koşullarını Test Edin (sayfa 289, 314)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:37:40Z" }
status: draft
---

## Ders

**Kitap sezgiye güvenmemeyi, her sınır koşulunu arayıp her biri için bir test yazmayı ister** (17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Sınırlarda Yanlış Davranış, [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)). Çoğu zaman bir algoritmanın ortası doğru kurulur, sınırları ise yanlış değerlendirilir (Testler: Sınır Koşullarını Test Edin, [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js)).

## Kitap ne diyor?

- **Sezgi özenin yerini tutmaz.** Doğru davranışın karmaşıklığı kolay fark edilmez; geliştiriciler kodun her köşe ve sınır durumunda çalıştığını kanıtlamak yerine çoğu zaman sezgilerine güvenir. Kitaba göre gerekli özenin yerini hiçbir şey tutmaz [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).
- **SerialDate'te bir sınır hatası.** 25 Aralık 2004 bir cumartesiydi; `getFollowingDayOfWeek` ondan sonraki cumartesi olarak yine 25 Aralık'ı döndürüyordu. Martin bunu tipik bir sınır koşulu hatası diye adlandırır (16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın, [sayfa 269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-269.js)).
- **Ay sonu.** Ay ekleme örneğinde gün yeni ayın son gününü aşamaz; 28 Şubat'a bir ay eklenince 28 Mart çıkması gerektiğini sınayan test eksikti (9. bölüm Birim Testleri: Test Başına Tek Kavram, [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js)). ◇ Kitap bu örneği sınır koşulu diye adlandırmaz; öyle okumak bizim çıkarımımızdır.

## Plan yaparken

- Değişikliğin sınır koşulları ve köşe durumları tek tek listelenip her birine test yazılıyor mu? [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)

## Çiğnendiğini gösteren işaretler

- Sınır durumlarının kanıtlanmak yerine sezgiyle "çalışır" sayıldığı kod [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).
- Ortası doğru ama sınırı yanlış değerlendirilmiş algoritma [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js); kitabın örneğinde bir cumartesiden sonraki cumartesi olarak aynı günün dönmesi [sayfa 269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-269.js).
