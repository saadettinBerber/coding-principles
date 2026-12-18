---
type: İlke
title: Test kur, işlet, denetle diye üç bölüme ayrılır
description: Yeniden düzenlenen testler KUR-İŞLET-DENETLE desenini açıkça gösterir; önce test verisi kurulur, sonra o veri üzerinde işlem yapılır, en sonda işlemin beklenen sonucu verip vermediği denetlenir.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Temiz Testler, Test Başına Tek Assert (sayfa 126–127, 130)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:10:49Z" }
status: draft
---

## Ders

**Yeniden düzenlenen testler KUR-İŞLET-DENETLE (BUILD-OPERATE-CHECK) desenine uyar: veri kurulur, üzerinde işlem yapılır, sonuç denetlenir** [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js).

## Kitap ne diyor?

- **Üç bölüm.** Listing 9-2'deki testlerde önce `makePages` ile sayfalar kurulur, sonra `submitRequest` ile istek gönderilir, en sonda `assertResponseIsXML` ve `assertResponseContains` ile yanıt denetlenir [sayfa 126](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-126.js). Kitap bu yapıyı KUR-İŞLET-DENETLE deseni diye adlandırır (9. bölüm Birim Testleri: Temiz Testler, [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js)).
- **Given-when-then adları.** Martin bir testi ikiye bölerken yardımcı fonksiyonları yaygın given-when-then kuralına göre yeniden adlandırır: `givenPages`, `whenRequestIsIssued`, `thenResponseShouldBeXML`. Bunun testleri okumayı daha da kolaylaştırdığını söyler (Test Başına Tek Assert, [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js)). ◇ Given, when ve then adlarının kur, işlet ve denetle bölümlerine karşılık geldiği bizim çıkarımımızdır; kitap iki fikri ayrı başlıklarda anlatır.

## Plan yaparken

- Her testte kurulum, işlem ve denetim ayrı ayrı görünüyor mu? [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js)
- Test yardımcılarının adları given-when-then kuralına uyuyor mu? [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js)

## Çiğnendiğini gösteren işaretler

- ◇ Kurulumu, işlemi ve denetimi birbirinden ayırt edilemeyen test. Kitap yalnız temiz testlerde bu üç bölümün açıkça ayrıldığını söyler [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js).

## İlişkiler

- **hizmet eder:** [Temiz testin ölçüsü okunabilirliktir](readable-tests.md) — Listing 9-2'deki testleri okuyan herkes, ayrıntılar yüzünden yanılmadan ya da boğulmadan testin ne yaptığını hızla anlayabilmelidir [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js).
