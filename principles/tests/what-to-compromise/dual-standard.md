---
type: İlke
title: Testte verimlilikten ödün verilebilir, temizlikten verilmez
description: Test arayüzünün kodu da basit, öz ve anlatımlı olmalıdır, ama üretim kodu kadar verimli olmak zorunda değildir. Testte uygun olup üretimde belki hiç yapılmayacak şeyler genellikle bellek ya da işlemci verimliliğiyle ilgilidir, temizlikle hiçbir zaman.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Testleri Temiz Tutmak, Çifte Standart (sayfa 124, 127, 129–130)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:35:06Z" }
status: draft
---

## Ders

**Martin'e göre test arayüzünün kodu da basit, öz ve anlatımlı olmalıdır; ama üretim kodu kadar verimli olmak zorunda değildir** [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js). Testte uygun olup üretimde belki hiç yapılmayacak şeyler genellikle bellek ya da işlemci verimliliğiyle ilgilidir, temizlikle hiçbir zaman [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js).

## Kitap ne diyor?

- **Farklı ortam, farklı ihtiyaç.** Martin, Çifte Standart başlığında, bölümün başında anlattığı ekibin bir bakıma haklı olduğunu kabul eder: test kodu test ortamında çalışır ve o ortamın ihtiyaçları üretimdekinden çok farklıdır (9. bölüm Birim Testleri: Çifte Standart, [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js)).
- **`getState` örneği.** Ortam denetimi testlerinin kullandığı `getState` verimli değildir; Martin verimlilik için gerekecek `StringBuffer`'ı çirkin bulur. Üretimdeki sistem gömülü ve kaynakları büyük olasılıkla kısıtlıdır, test ortamı ise muhtemelen değildir [sayfa 129](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-129.js).

## Plan yaparken

- Test kodunda planlanan gevşeme verimlilikle mi ilgili, yoksa temizlikle mi? [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js)
- Test yardımcısı, verimlilikten ödün verirken yine basit, öz ve anlatımlı mı? [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js)

## Çiğnendiğini gösteren işaretler

- "Nasılsa test" diye temizliği gevşetilen test kodu. Kitaba göre testte gevşetilebilecek olan hiçbir zaman temizlik değildir [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js).

## İlişkiler

- **dayanır:** [Kirli test, hiç test olmamasından iyi değildir](../why-clean-tests/dirty-tests.md) — Kitaba göre test kodu ikinci sınıf değildir ve üretim kodu kadar temiz tutulmalıdır (Testleri Temiz Tutmak, [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js)).
