---
type: İlke
title: Ad, fonksiyonun yaptığını söyler
description: Ad, bir fonksiyonun ne olduğunu ya da ne yaptığını eksiksiz betimler; basit bir eylemden fazlasını yapan fonksiyona basit bir fiil verilmez. Ne yaptığını anlamak için gövdesine ya da belgesine bakmak gerekiyorsa daha iyi bir ad aranır ya da iş daha iyi adlandırılabilecek fonksiyonlara dağıtılır.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, İsimler: Belirsizliğe Yer Bırakmayan İsimler, İsimler Yan Etkileri Betimlemeli (sayfa 312–313); Genel Kurallar: Fonksiyon Adları Ne Yaptığını Söylemeli (sayfa 297); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 267, 280)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T17:27:05Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:13:30Z" }
status: stable
---

## Ders

**Adlar bir fonksiyonun, değişkenin ya da sınıfın ne olduğunu ya da ne yaptığını eksiksiz betimlemelidir. Yan etkiler adın arkasına gizlenmez; basit bir eylemden fazlasını yapan bir fonksiyon basit bir fiille anlatılmaz** [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).

## Kitap ne diyor?

- **`getOos`.** TestNG'den alınan `getOos` fonksiyonu bir "oos" almaktan biraz fazlasını yapar: henüz oluşturulmamışsa onu oluşturur. Bu yüzden daha iyi bir ad `createOrReturnOos` olabilir (17. bölüm, İsimler: İsimler Yan Etkileri Betimlemeli, [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)).
- **`doRename`.** Bu fonksiyonun adı ne yaptığını yalnızca geniş ve muğlak biçimde söyler; içinde `renamePage` adlı bir fonksiyonun bulunması bunu vurgular. Daha iyi bir ad `renamePageAndOptionallyAllReferences` olurdu. Bu ad uzun görünebilir ve gerçekten uzundur, ama modülde yalnızca bir yerden çağrıldığı için açıklayıcılığı uzunluğundan ağır basar (Belirsizliğe Yer Bırakmayan İsimler, [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js)).
- **`date.add(5)`.** Bu çağrı tarihe beş gün mü ekler, beş hafta mı, beş saat mi? Tarih nesnesini mi değiştirir, yoksa eskisine dokunmadan yeni bir tarih mi döndürür? Çağrıdan anlaşılmaz. Fonksiyon tarihi değiştiriyorsa `addDaysTo` ya da `increaseByDays`, yeni bir tarih döndürüyorsa `daysLater` ya da `daysSince` adını almalıdır (Genel Kurallar: Fonksiyon Adları Ne Yaptığını Söylemeli, [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js)).
- **Gövdeye bakmak zorunda kalmak.** Fonksiyonun ne yaptığını öğrenmek için gerçekleştirimine ya da belgesine bakmanız gerekiyorsa, daha iyi bir ad bulmaya çalışmalı ya da işlevleri, daha iyi adlandırılabilecek fonksiyonlara yerleştirilecek biçimde yeniden düzenlemelisiniz [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js).
- **`addDays` yerine `plusDays`.** 16. bölümde Martin, David Gilbert'in yazdığı [sayfa 267](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-267.js) ve kendisinin yeniden düzenlediği SerialDate kodunda aynı belirsizliği görür: `date.addDays(5)` tarih nesnesinin değişmediğini açıkça söylemez, nesneye beş gün eklendiğini yanlışlıkla ima edebilir. Belirsizliği kırmak için adları `plusDays` ve `plusMonths` yapar (16. bölüm SerialDate'i Yeniden Düzenleme, [sayfa 280](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-280.js)).

## Plan yaparken

- Fonksiyon adındaki fiil, yaptığı her işi karşılıyor mu? [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)
- Fonksiyonun ne yaptığını anlamak için gövdesine ya da belgesine bakmak gerekiyor mu? [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js)
- Ad, fonksiyonun nesneyi değiştirip değiştirmediğini söylüyor mu? [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js), [sayfa 280](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-280.js)

## Çiğnendiğini gösteren işaretler

- Basit bir fiille adlandırılmış ama fazlasını yapan fonksiyon: `getOos` [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).
- Ne yaptığını yalnızca geniş ve muğlak biçimde söyleyen ad: `doRename` [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js).
- Birimi ve nesneyi değiştirip değiştirmediği çağrıdan anlaşılmayan fonksiyon: `date.add(5)` [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js).

## İlişkiler

- **dayanır:** [Ad, sorulara cevap verir](../names-carry-intent/names-answer-questions.md) — 2. bölüme göre bir değişkenin, fonksiyonun ya da sınıfın adı neden var olduğunu, ne yaptığını ve nasıl kullanıldığını söylemelidir [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js).
