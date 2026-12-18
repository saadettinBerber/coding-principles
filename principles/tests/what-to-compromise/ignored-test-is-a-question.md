---
type: İlke
title: Yoksayılan test bir belirsizlik hakkında sorudur
description: Gereksinim net olmadığında bir davranış ayrıntısı hakkındaki soru, yorum satırına alınmış ya da @Ignore ile işaretlenmiş bir test olarak sorulabilir; hangisinin seçileceği, belirsizliğin derlenebilen bir şeyle ilgili olup olmadığına bağlıdır.
tags: [clean-code]
x-book: "Clean Code, 4. bölüm Yorumlar: Sonuçlara Dair Uyarı (sayfa 58); 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın (sayfa 269); 17. bölüm Kokular ve Sezgisel Kurallar, Yorumlar: Yorum Satırına Alınmış Kod; Testler: Yoksayılan Bir Test, Bir Belirsizlikle İlgili Bir Sorudur, Testler Hızlı Olmalıdır (sayfa 287, 313–314)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:35:06Z" }
status: draft
---

## Ders

**Kitaba göre, gereksinimler net olmadığı için emin olunamayan bir davranış ayrıntısı, yorum satırına alınmış ya da `@Ignore` ile işaretlenmiş bir testle soru olarak kayda geçirilebilir. Hangi biçimin seçileceğini, belirsizliğin derlenebilen bir şeyle ilgili olup olmadığı belirler** (17. bölüm Kokular ve Sezgisel Kurallar, Testler: Yoksayılan Bir Test, Bir Belirsizlikle İlgili Bir Sorudur, [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)).

## Kitap ne diyor?

- **SerialDate'teki iki kısaltma.** Martin "tues" ve "thurs" kısaltmalarını sınayan iki testi yorum satırında bırakır, çünkü bu kısaltmaların desteklenmesi gerektiği ona göre net değildir (16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın, [sayfa 269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-269.js)). ◇ Kitap bu örneği yoksayılan test kuralına bağlamaz; bağlamak bizim çıkarımımızdır.
- **Gerekçe yazılabilir.** Yorumlar bölümündeki bir örnekte yorum, uzun süren bir testin neden kapatıldığını açıklar; Martin bugün böyle bir testi `@Ignore("Takes too long to run")` gibi açıklayıcı bir dizgiyle kapatacağını söyler (4. bölüm Yorumlar: Sonuçlara Dair Uyarı, [sayfa 58](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-58.js)). Bu örnek [Bazı yorumlar kapladıkları yeri hak eder](../../names-and-functions/when-to-comment/good-comments.md) kartında da geçer. ◇ Bu test bir belirsizlik yüzünden değil, uzun sürdüğü için kapatılır.

## Plan yaparken

- Gereksinimi belirsiz bir davranış, yoksayılan bir test olarak soru biçiminde kayda geçiyor mu? [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)
- ◇ Yoksayılan testin neden kapalı olduğu yanında yazıyor mu? Kitap bunu uzun süren bir test örneğinde gösterir [sayfa 58](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-58.js).

## Çiğnendiğini gösteren işaretler

- ◇ Neden kapatıldığı belli olmayan yoksayılan test. Yorumlar bölümündeki örnekte gerekçe yorumda ya da `@Ignore` dizgisinde yazar [sayfa 58](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-58.js).

## Aşırıya kaçma

- Yorum satırına alma biçiminin bir sınırı vardır. Kitap yorum satırına alınmış koda karşı serttir: kimse silmeye cesaret edemediği için orada durup çürür ve görüldüğünde silinmelidir (17. bölüm Kokular ve Sezgisel Kurallar, Yorumlar: Yorum Satırına Alınmış Kod, [sayfa 287](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-287.js)). ◇ Bu kuralı yorum satırına alınmış testlere uygulamak bizim çıkarımımızdır. Yorum satırına alınmış SerialDate testleri için bkz. [Başka yere ait bilgi yorumda eskiyebilir](../../names-and-functions/lying-comments/misplaced-comments.md).
- ◇ Yavaş olduğu için gerekçesi yazılarak kapatılan test de bir uyarıdır: kitaba göre yavaş test koşturulmaz ve işler sıkışınca paketten ilk çıkarılan odur (17. bölüm Kokular ve Sezgisel Kurallar, Testler: Testler Hızlı Olmalıdır, [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js)); bkz. [Testler hızlıdır](../first/fast.md). İki kuralı birlikte okumak bizim çıkarımımızdır.
