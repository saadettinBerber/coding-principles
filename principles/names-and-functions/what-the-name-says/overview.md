---
type: Konu
title: Fonksiyon adının söylediği
description: Fonksiyon adının söylediğini yapar; yan etkiyi adın arkasına gizlemez, okuyucunun makul olarak beklediği davranışı gerçekleştirir, durumu çıktı argümanında değil kendi nesnesinde değiştirir, ya bir şey yapar ya bir soruya cevap verir ve zorunlu çağrı sırasını gizlemez.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Yan Etki Yaratmayın, Çıkış Argümanları, Komut Sorgu Ayrımı (sayfa 44–46); 12. bölüm Ortaya Çıkış (Jeff Langr) (sayfa 171, 175); 15. bölüm JUnit'in İç Yapısı (sayfa 258–260); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 267, 280); 17. bölüm Kokular ve Sezgisel Kurallar, Fonksiyonlar (sayfa 288), Genel Kurallar (sayfa 288–289, 292, 295–297, 302–303) ve İsimler (sayfa 312–313)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T17:27:05Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:13:30Z" }
status: stable
---

## Soru

**Bir fonksiyon adının söylediğinden fazlasını yapabilir mi?**

## Ders

**Yan etkiler yalandır: fonksiyon tek bir şey yapacağına söz verir, ama başka gizli şeyler de yapar** [sayfa 44](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-44.js). Adlar bir fonksiyonun ne olduğunu ya da ne yaptığını eksiksiz betimlemeli, yan etkileri arkalarına gizlememelidir [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js). Fonksiyonlar ya bir şey yapmalı ya da bir soruya cevap vermelidir, ikisini birden değil [sayfa 45](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js).

◇ Konunun ana kaynağı 3. bölümün Yan Etki Yaratmayın, Çıkış Argümanları ve Komut Sorgu Ayrımı başlıklarıdır. 17. bölümün İsimler, Fonksiyonlar ve Genel Kurallar gruplarındaki kurallar onu tamamlar; Martin bu kuralları 15. ve 16. bölümlerdeki yeniden düzenlemelerde uygular. Jeff Langr'ın yazdığı 12. bölüm [sayfa 171](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-171.js) de bir sınıf ya da fonksiyon adını duyunca sorumluluklarına şaşırmamak ister [sayfa 175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js); ◇ bu istek en az şaşırtma ilkesiyle örtüşür. Hata kodu döndürmenin ayrıntısı bu grubun sonraki bir konusundadır.

## İlkeler

1. [Yan etki bir yalandır](no-hidden-side-effects.md): Fonksiyon adının söylemediği gizli bir değişiklik yapmaz; zamansal bağımlılık kaçınılmazsa adında açıkça görünmelidir, ama bu "Tek Bir Şey Yap" kuralını çiğner.
2. [Ad, fonksiyonun yaptığını söyler](names-say-what-it-does.md): Ne yaptığını anlamak için gövdeye bakmak gerekiyorsa daha iyi bir ad aranmalı ya da iş daha iyi adlandırılabilecek fonksiyonlara dağıtılmalıdır.
3. [Fonksiyon beklenen davranışı gerçekleştirir](least-surprise.md): En az şaşırtma ilkesine göre fonksiyon, başka bir programcının makul olarak bekleyeceği davranışları gerçekleştirmelidir.
4. [Çıktı argümanından genel olarak kaçınılır](no-output-arguments.md): Argüman girdi diye okunur; fonksiyon bir şeyin durumunu değiştirmek zorundaysa ait olduğu nesnenin durumunu değiştirmelidir.
5. [Fonksiyon ya bir şey yapar ya bir soruya cevap verir](command-query-separation.md): Fonksiyon ya bir nesnenin durumunu değiştirmeli ya da onun hakkında bilgi döndürmelidir.
6. [Zorunlu çağrı sırası gizlenmez](visible-temporal-coupling.md): Zamansal bağımlılıklar çoğu zaman gereklidir, ama gizlenmemelidir; argümanlar çağrı sırasını açıkça gösterecek biçimde kurulur.

## ◇ Kitabın söylemedikleri

- Kitap, bir yan etki ne kadar küçük olursa adda görünmesine gerek kalmayacağına dair bir ölçüt vermez; adın fonksiyonun ne olduğunu ya da ne yaptığını eksiksiz betimlemesini ister [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).
- Kitap komut ile sorgu ayrımına açık bir istisna vermez [sayfa 45–46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-45.js).

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Bariz bir davranış gerçekleştirilmediğinde kodun okuyucuları ve kullanıcıları fonksiyon adları konusundaki sezgilerine artık güvenemez, yazara güvenlerini yitirir ve kodun ayrıntılarını okumak zorunda kalır [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js).
- **dayanır:** [Ad niyeti taşır](../names-carry-intent/overview.md) — ◇ Bir fonksiyonun adının söylediğini yapması, önce adın okuyucuya ne yaptığını söylemesine bağlıdır.
