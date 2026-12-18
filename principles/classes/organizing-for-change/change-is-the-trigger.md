---
type: İlke
title: Sınıfı yeniden düzenlemenin asıl tetikleyicisi değişikliğin kendisi olmalıdır
description: Her değişiklik sistemin geri kalanını bozma riski taşır; temiz bir sistemde sınıflar bu riski azaltacak biçimde düzenlenir. Yalnız bir alt kümeyle ilgili görünen private metotlar iyileştirme fırsatına işaret edebilir, ama harekete geçmeyi asıl tetiklemesi gereken sistemdeki değişikliktir. Sınıf mantıksal olarak tamam sayılıyorsa sorumlulukları ayırmaya gerek yoktur; sınıfı açmak gerektiği an tasarımı düzeltmek düşünülmelidir.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Değişim İçin Düzenleme (sayfa 147)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:18:24Z" }
status: draft
---

## Ders

**Kitaba göre, yalnız sınıfın küçük bir kısmıyla ilgilenen private metotlar düzeltilecek yerleri gösteren yararlı bir sezgisel kural olabilir; ama düzenlemeye girişmenin asıl gerekçesi sistemin kendisinin değişmesi olmalıdır. Bir sınıfı değiştirmek için açtığımız an, tasarımını düzeltmeyi de düşünmeliyiz** (10. bölüm Sınıflar, Jeff Langr ile birlikte: Değişim İçin Düzenleme, [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js)).

## Kitap ne diyor?

- **Değişiklik süreklidir.** Kitaba göre çoğu sistemde değişiklik hiç durmaz ve her biri sistemin geri kalanının artık beklendiği gibi çalışmaması riskini getirir; temiz bir sistemde sınıflar bu riski küçültecek biçimde düzenlenir [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).
- **Sınıfı açmanın riski.** SQL cümleleri üreten `Sql` sınıfı henüz güncelleme cümlelerini desteklemez; desteklemesi gerektiğinde sınıfı "açmak" gerekecektir. Sınıfa dokunan her değişiklik içindeki başka kodu bozabilir ve sınıfın baştan sınanmasını gerektirir [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).
- **İki değişme nedeni.** `Sql` hem yeni bir cümle türü eklendiğinde hem de var olan bir türün ayrıntısı değiştiğinde (örneğin seçme cümlesine alt sorgu desteği) değişmek zorundadır; bu iki neden, sınıfın tek sorumluluk ilkesini çiğnediğini gösterir. Bu, sınıfın düzeninden de görülür: `selectWithCriteria` gibi yalnız seçme cümleleriyle ilgili görünen private metotlar vardır [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).
- **Tamam olan sınıf.** `Sql` mantıksal olarak tamam sayılıyorsa sorumlulukları ayırmak için kaygılanmaya gerek yoktur; öngörülebilir bir gelecekte güncelleme desteği gerekmeyecekse sınıfa dokunulmamalıdır [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).

## Plan yaparken

- Plan zaten açılması gereken bir sınıfa mı dokunuyor? Öyleyse o sınıfın tasarımını düzeltmek de düşünüldü mü? [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js)
- Sınıfın değişmesine yol açacak nedenler birden fazla mı? [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js)

## Çiğnendiğini gösteren işaretler

- Değişiklik için açılan bir sınıfın, tasarımı hiç düşünülmeden yalnız yeni kod eklenerek kapatılması [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).
- ◇ Mantıksal olarak tamam olan ve değişmesi beklenmeyen bir sınıfın, yalnız private metotların verdiği ipucu yüzünden bölünmesi. Kitap böyle bir sınıf için kaygılanmaya gerek olmadığını söyler [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js); bunu bir işaret saymak bizim çıkarımımızdır.
