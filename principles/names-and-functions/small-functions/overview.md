---
type: Konu
title: Küçük ve tek işli fonksiyon
description: Fonksiyon küçük olmalı ve tek iş yapmalıdır; yalnız adının bir soyutlama düzeyi altındaki adımları yapan fonksiyon tek iş yapıyordur. Bloklar tek satır, koşullar adlı olmalı, kod yukarıdan aşağıya basamak basamak okunmalıdır; Martin böyle fonksiyonları ilk taslakta değil, temizlerken elde eder.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar (sayfa 32–37, 48–50); 4. bölüm Yorumlar (sayfa 71–72); 12. bölüm Ortaya Çıkış (Jeff Langr) (sayfa 171, 176); 14. bölüm Ardışık İyileştirme (sayfa 200–201); 15. bölüm JUnit'in İç Yapısı (sayfa 265); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar (sayfa 297–298, 301–302, 304–306)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T12:34:35Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T12:47:17Z" }
status: stable
---

## Soru

**Fonksiyon ne kadar küçük olmalı, "tek iş" ne demek?**

## Ders

**Fonksiyonların ilk kuralı küçük olmaları, ikinci kuralı bundan da küçük olmalarıdır** [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js). Fonksiyon yalnız adının bir soyutlama düzeyi altındaki adımları yapıyorsa tek iş yapıyordur. Fonksiyon yazmanın nedeni de daha büyük bir kavramı, yani fonksiyonun adını, bir sonraki düzeydeki adımlara ayırmaktır [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js). Martin bu kuralları fonksiyon yazmanın mekaniği sayar [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js). Asıl amaç sistemin hikâyesini anlatmaktır; fonksiyonlar bu anlatıma yardım eden açık ve kesin bir dile temiz biçimde uymalıdır [sayfa 50](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-50.js).

◇ Konunun ana kaynağı 3. bölümdür. 17. bölümün Genel Kurallar grubu onu tamamlar. Küçüklüğe karşı ağırlığı, Jeff Langr'ın yazdığı 12. bölüm verir [sayfa 171](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-171.js). 17. bölümdeki iki koşul kuralı, bloklar gibi koşulun da adı olan bir çağrıyla okunmasını istediği için bu konuya alındı. Fonksiyon adı, argümanlar, tekrar ve `switch` ifadeleri bu grubun sonraki konularındadır.

## İlkeler

1. [Fonksiyon küçüktür](small-functions.md): Fonksiyon 20 satıra bile neredeyse hiç ulaşmamalıdır; Martin bunu araştırmaya değil deneyimine dayandırır.
2. [Blokların içi tek satırdır](one-line-blocks.md): `if`, `else` ve `while` bloklarının içi tek satır olmalı; girinti bir ya da iki düzeyi geçmemelidir.
3. [Koşul adıyla ve olumlu söylenir](named-conditions.md): Mantıksal ifade, amacını anlatan bir fonksiyona çıkarılır; mümkünse olumlu kurulur.
4. [Fonksiyon tek iş yapar](do-one-thing.md): Yalnız adının bir düzey altındaki adımları yapan fonksiyon tek iş yapıyordur; bölümlere ayrılan fonksiyon birden fazla iş yapıyordur.
5. [Fonksiyonda tek soyutlama düzeyi](one-level-of-abstraction.md): Fonksiyondaki ifadelerin hepsi aynı düzeydedir; düzeyleri karıştırmak her zaman kafa karıştırır.
6. [Kod yukarıdan aşağıya basamak basamak okunur](stepdown-rule.md): Her fonksiyonun ardından bir alt düzeydeki fonksiyonların gelmesi istenir.
7. [Küçük fonksiyon temizlerken ortaya çıkar](refine-into-small-functions.md): Martin fonksiyonlarını baştan böyle yazmaz; testlerle kapsanmış ilk taslağı böler, adlandırır ve sıralar.

## ◇ Kitabın söylemedikleri

- Kitap soyutlama düzeyini yalnız göreli olarak verir: fonksiyonun adımları adının bir düzey altındadır [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js). Bir ifadenin hangi düzeyde olduğunu ölçecek bir ölçüt vermez, örnekle gösterir: `getHtml()` çok yüksek, `PathParser.render(pagePath)` orta, `.append("\n")` çok alt düzeydedir [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js).
- Kitap, küçüklük ile fonksiyon sayısı arasındaki dengenin nerede kurulacağını söylemez. Yalnız sınıf ve metot sayısını düşük tutma kuralının basit tasarımın dört kuralı arasında en düşük öncelikli olduğunu söyler [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js).

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — 12. bölüme göre kodu bir sonraki okuyucu için kolaylaştırmanın yollarından biri büyük fonksiyonları küçüklere bölmektir; o okuyucu büyük olasılıkla yine yazarın kendisidir [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js).
- **dayanır:** [Küçük adımlarla iyileştir](../../refine-through-small-steps.md) — Martin bu kurallara uyan fonksiyonları baştan yazmaz; testler geçmeye devam ederken ilk taslağı inceltir [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js).
