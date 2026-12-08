---
type: İlke
title: Tekrar her zaman kopya gibi görünmez
description: Tekrarın en bariz biçimi aynı kod öbekleridir; daha incesi farklı modüllerde hep aynı koşulları sınayan switch ya da if/else zincirleri, daha da incesi kod satırları benzemeyen ama algoritması benzeyen modüllerdir. Her biçimin çözümü ayrıdır.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Tekrar (sayfa 290); 12. bölüm Ortaya Çıkış (Jeff Langr): Tekrar Olmaması (sayfa 173–175)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:22:59Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:32:25Z" }
status: stable
---

## Ders

**Tekrarın en bariz biçimi aynı kod öbekleridir. Daha ince biçimleri de vardır: hep aynı koşulları sınayan switch ya da if/else zincirleri ve benzer algoritmalar. Bunlar da tekrardır ve ele alınmalıdır** [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js).

## Kitap ne diyor?

- **Üç biçim, üç çözüm.** 17. bölüm tekrarı, fark edilmesi giderek zorlaşan üç biçimde sayar (17. bölüm, Genel Kurallar: Tekrar, [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js)):

  | Biçim | Çözüm |
  |---|---|
  | Biri fareyle aynı kodu tekrar tekrar yapıştırmış gibi görünen aynı kod öbekleri | Basit metotlar |
  | Çeşitli modüllerde tekrar tekrar ortaya çıkan ve hep aynı koşul kümesini sınayan switch/case ya da if/else zinciri | Çok biçimlilik |
  | Benzer algoritmaları olan ama benzer kod satırlarını paylaşmayan modüller | Şablon Metot ya da Strateji deseni |

- **Desenler ve tekrar.** Martin'e göre son on beş yılda ortaya çıkan tasarım desenlerinin çoğu, tekrarı ortadan kaldırmanın iyi bilinen yollarından ibarettir. Codd normal formları veritabanı şemalarındaki tekrarı kaldırmanın bir stratejisidir; nesneye yönelimlilik de modülleri düzenlemenin ve tekrarı kaldırmanın bir stratejisidir. Şaşırtıcı olmayan biçimde yapısal programlama da öyledir [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js).
- **Benzetilebilir satırlar ve gerçekleştirim tekrarı.** 12. bölüme göre birbirinin aynısı görünen satırlar elbette tekrardır. Benzer satırlar daha kolay yeniden düzenlenmek için çoğu zaman birbirine daha da benzetilebilir. Tekrar gerçekleştirim tekrarı biçiminde de olabilir: `isEmpty` ayrı bir boolean tutmak yerine `size()`'a bağlanabilir (12. bölüm Ortaya Çıkış, Jeff Langr: Tekrar Olmaması, [sayfa 173](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-173.js)).
- **Birkaç satırlık tekrar bile.** Temiz bir sistem kurmak, birkaç satırlık tekrarı bile kaldırma iradesi ister. `scaleToOneDimension` ve `rotate` metotlarının sonundaki ortak satırlar `replaceImage` metoduna çıkarılır [sayfa 173–174](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-173.js). Bu kadar küçük ölçekte ortaklık çıkarınca tek sorumluluk ilkesinin ihlalleri fark edilmeye başlar; böyle küçük ölçekte yeniden kullanım sistemin karmaşıklığını çarpıcı biçimde azaltabilir. Küçük ölçekte yeniden kullanımı sağlamayı anlamak, büyük ölçekte yeniden kullanımı başarmak için şarttır [sayfa 174](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-174.js).
- **Şablon Metot örneği.** `accrueUSDivisionVacation` ile Avrupa bölümünün tatil hesabı, yasal asgari sınırların hesaplanması dışında büyük ölçüde aynıdır. Şablon Metot deseniyle ortak algoritma `VacationPolicy` sınıfındaki `accrueVacation`'da kalır; alt sınıflar yalnızca tekrarlanmayan kısmı, `alterForLegalMinimums`'ı doldurur [sayfa 174–175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-174.js).

## Plan yaparken

- Planlanan kodda aynı koşul kümesini sınayan bir switch ya da if/else zinciri başka modüllerde de var mı? [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js)
- Kod satırları benzemese de algoritması sistemde zaten var olan bir modüle benziyor mu? [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js)
- Benzer satırlar birbirine benzetilip ortak bir metoda çıkarılabilir mi? [sayfa 173](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-173.js)

## Çiğnendiğini gösteren işaretler

- Aynı koşulları sınayan switch ya da if/else zincirlerinin birden çok modülde görünmesi [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js).
- Yalnızca bir adımı farklı olan, büyük ölçüde aynı algoritmalar: `accrueUSDivisionVacation` ve Avrupa bölümünün eşi [sayfa 174](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-174.js).
- Aynı bilgiyi iki ayrı yerde tutan gerçekleştirim: `size` için bir sayaç ve `isEmpty` için ayrı bir boolean [sayfa 173](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-173.js).
