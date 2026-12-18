---
type: İlke
title: Önemsiz görünen test atlanmaz
description: Önemsiz testleri yazmak kolaydır ve belgeleme değerleri üretme maliyetlerinden yüksektir; bu yüzden onlar da yazılır. Martin ise test edilmeye değmeyecek kadar önemsiz bulduğu bazı satırları kapsam dışında bırakır.
tags: [clean-code]
x-book: "Clean Code, 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın; Sonra Doğrusunu Yapın (sayfa 269, 284); 17. bölüm Kokular ve Sezgisel Kurallar, Testler: Önemsiz Testleri Atlamayın (sayfa 313)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:35:06Z" }
status: draft
---

## Ders

**Önemsiz testler atlanmaz: kitaba göre bu testleri yazmak kolaydır ve belgeleme değerleri onları üretmenin maliyetini aşar** (17. bölüm Kokular ve Sezgisel Kurallar, Testler: Önemsiz Testleri Atlamayın, [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)).

## Kitap ne diyor?

- **SerialDate'te.** Martin `SerialDate`'i yeniden düzenlerken gün adlarının büyük ve küçük harfe duyarlı olmaması gerektiğini sınayan testleri yazar. Bu testleri yazmanın önemsiz olduğunu söyleyip bu kurala atıf yapar; onları geçirmek daha da kolaydır (16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın, [sayfa 269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-269.js)).

## Plan yaparken

- Yazması kolay ama davranışı belgeleyen testler "önemsiz" diye atlanıyor mu? [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)

## Çiğnendiğini gösteren işaretler

- Yazması kolay olduğu hâlde "önemsiz" diye yazılmayan test [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).

## Aşırıya kaçma

- Martin `DayDate`'te kapsanmayan birkaç satırı test edilmeye değmeyecek kadar önemsiz bulur (16. bölüm SerialDate'i Yeniden Düzenleme: Sonra Doğrusunu Yapın, [sayfa 284](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-284.js)). ◇ İki sözü birlikte okumak bizim çıkarımımızdır: kural, testin belgeleme değeri maliyetini aştığında işler.
