---
type: Konu
title: Nelerden ödün verilir?
description: Test kodunda bellek ve işlemci verimliliğinden ödün verilebilir, temizlikten hiçbir zaman verilmez. Önemsiz görünen test atlanmaz; belirsiz bir gereksinim yoksayılan bir testle sorulabilir, ama başarısız bir testi sonra geçirmek üzere devre dışı bırakmak bir güvenlik önlemini geçersiz kılmaktır.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Çifte Standart (sayfa 127, 129–130); 4. bölüm Yorumlar: Sonuçlara Dair Uyarı (sayfa 58); 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın; Sonra Doğrusunu Yapın (sayfa 268–270, 284); 17. bölüm Kokular ve Sezgisel Kurallar, Yorumlar: Yorum Satırına Alınmış Kod; Genel Kurallar: Güvenlik Önlemlerinin Geçersiz Kılınması; Testler: Önemsiz Testleri Atlamayın, Yoksayılan Bir Test, Bir Belirsizlikle İlgili Bir Sorudur, Testler Hızlı Olmalıdır (sayfa 287, 289, 313–314)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:35:06Z" }
status: draft
---

## Soru

**Test kodunda nelerden ödün verilebilir, nelerden hiçbir zaman verilmez?**

## Ders

**Testte uygun olup üretimde belki hiç yapılmayacak şeyler genellikle bellek ya da işlemci verimliliğiyle ilgilidir, temizlikle hiçbir zaman** [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js). Önemsiz testler atlanmaz [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js). Belirsiz bir gereksinim yoksayılan bir testle sorulabilir [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js); ama başarısız testleri sonra geçirmek üzere devre dışı bırakmak bir güvenlik önlemini geçersiz kılmaktır [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).

◇ Konunun kaynakları 9. bölüm Birim Testleri'nin Çifte Standart başlığı ile 17. bölüm Kokular ve Sezgisel Kurallar'ın Testler, Genel Kurallar ve Yorumlar gruplarındaki kurallardır. Örnekler 16. bölüm SerialDate'i Yeniden Düzenleme [sayfa 268–270](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js), [sayfa 284](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-284.js) ile 4. bölüm Yorumlar'dan [sayfa 58](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-58.js) gelir. Kitap bu kurallarla gerilimli örnekler de verir: Martin geçmeyen testleri bir süre yorum satırında tutar ve bazı satırları test edilmeye değmeyecek kadar önemsiz bulur; kartlar bu gerilimi kendi Aşırıya kaçma bölümlerinde anar. Kuralları "gevşeyebilen" ve "gevşemeyen" diye bir araya getirmek bizim düzenimizdir.

## İlkeler

1. [Testte verimlilikten ödün verilebilir, temizlikten verilmez](dual-standard.md): Test kodu üretim kodu kadar verimli olmak zorunda değildir, ama basit, öz ve anlatımlı kalır.
2. [Önemsiz görünen test atlanmaz](dont-skip-trivial-tests.md): Önemsiz testi yazmak kolaydır, belgeleme değeri maliyetinden yüksektir.
3. [Yoksayılan test bir belirsizlik hakkında sorudur](ignored-test-is-a-question.md): Net olmayan bir gereksinim, yoksayılan bir test olarak sorulabilir.
4. [Başarısız test susturulmaz](dont-silence-failing-tests.md): Başarısız testi sonra geçirmek üzere kapatmak bir güvenlik önlemini geçersiz kılmaktır.

## ◇ Kitabın söylemedikleri

- Kitap verimlilikten verilen ödünün test paketini yavaşlatıp yavaşlatamayacağını söylemez. Ayrı bir kural olarak yavaş testin koşturulmayacağını ve testlerin hızlı tutulması gerektiğini söyler [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js).
- Kitap yoksayılan bir testin ne kadar süre kapalı kalabileceğini ya da nasıl izleneceğini söylemez; yorum satırına alınmış kod için ise görüldüğünde silinmesini ister [sayfa 287](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-287.js).
- Kitap kendi kodumuzda neyin test edilmeyeceğine dair genel bir kural vermez. Önemsiz testleri atlamamayı ister [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js), ama Martin bazı satırları test edilmeye değmeyecek kadar önemsiz bulur [sayfa 284](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-284.js).

## İlişkiler

- **hizmet eder:** [Testlere aynı özeni göster](../../give-tests-the-same-care.md) — Test arayüzünün kodu da basit, öz ve anlatımlı olmalıdır [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js); testte gevşetilebilecek olan hiçbir zaman temizlik değildir [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js).
