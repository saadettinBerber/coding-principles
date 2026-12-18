---
type: İlke
title: Başarısız test susturulmaz
description: Güvenlik önlemlerini geçersiz kılmak risklidir; başarısız testleri devre dışı bırakıp onları sonra geçireceğini söylemek, kitaba göre kredi kartını bedava para sanmak kadar kötüdür.
tags: [clean-code]
x-book: "Clean Code, 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın (sayfa 268, 270); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Güvenlik Önlemlerinin Geçersiz Kılınması; Testler: Yoksayılan Bir Test, Bir Belirsizlikle İlgili Bir Sorudur (sayfa 289, 313)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:35:06Z" }
status: draft
---

## Ders

**Güvenlik önlemlerini geçersiz kılmak risklidir. Başarısız testleri kapatıp onları sonra geçireceğini söylemek, Martin'e göre "kredi kartlarınızın bedava para olduğunu sanmak" kadar kötüdür** (17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Güvenlik Önlemlerinin Geçersiz Kılınması, [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)).

## Kitap ne diyor?

- **Çernobil.** Kitap, güvenlik mekanizmaları bir deneyi zahmetli kıldığı için tek tek devre dışı bırakılan Çernobil'i örnek verir [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).
- **Uyarıları kapatmak.** Derleyici uyarılarını kapatmak derlemeyi geçirmeye yardım edebilir, ama bitmeyen hata ayıklama oturumları riskini taşır [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).
- **`serialVersionUID`.** Üzerinde elle denetim gerekli olabilir, ama her zaman risklidir [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).

## Plan yaparken

- Plan başarısız bir testi geçirmeyi mi, yoksa onu kapatmayı mı öngörüyor? [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)
- Derlemeyi geçirmek için derleyici uyarıları kapatılıyor mu? [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)

## Çiğnendiğini gösteren işaretler

- "Sonra geçiririm" diye devre dışı bırakılan başarısız testler [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).
- Derlemeyi geçirmek için kapatılan derleyici uyarıları [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).

## Aşırıya kaçma

- Kitap her kapalı testi kınamaz. Belirsiz bir gereksinim, yoksayılan bir test olarak sorulabilir (Testler: Yoksayılan Bir Test, Bir Belirsizlikle İlgili Bir Sorudur, [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)). Martin de `SerialDate`'te, sınıfın sahip olması gerektiğini düşündüğü davranışların geçmeyen testlerini yorum satırına alır ve yeniden düzenlerken onları geçirmeye çalışır (16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın, [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js)); "Sonra Doğrusunu Yapın" adımına geçmeden önce birim testleri geçer [sayfa 270](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-270.js). ◇ Bu örneği güvenlik önlemleri kuralıyla bağdaştırmak bizim çıkarımımızdır: orada kapatılan testler yeni yazılmış ve kısa süre içinde geçirilmiş testlerdir.
