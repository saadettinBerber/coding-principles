---
type: İlke
title: Metot başka sınıfın verisini kıskanmaz
description: Bir sınıfın metotları kendi sınıfının değişkenleri ve fonksiyonlarıyla ilgilenmeli, başka sınıflarınkiyle değil. Başka bir nesnenin verisini erişimcileriyle çekip işleyen metot o sınıfın kapsamını kıskanır; diğer her şey eşitken bu kaldırılmak istenir, ama bazen zorunlu bir kötülüktür.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Özellik Kıskançlığı (sayfa 293–294); 6. bölüm Nesneler ve Veri Yapıları: Melez Yapılar (sayfa 99); 16. bölüm SerialDate'i Yeniden Düzenleme: Sonra Doğrusunu Yapın (sayfa 278)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:07:43Z" }
status: draft
---

## Ders

**Kitaba göre bir metodun ilgi alanı kendi sınıfının değişkenleri ve fonksiyonları olmalıdır. Başka bir nesnenin verisine o nesnenin erişimci ve değiştiricileriyle uzanıp onu işleyen metot, kitabın deyişiyle o sınıfın kapsamını "kıskanır"** (17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Özellik Kıskançlığı, [sayfa 293](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-293.js)).

## Kitap ne diyor?

- **Fowler'ın kokusu.** Özellik Kıskançlığı, Martin Fowler'ın kod kokularından biridir. Kitabın örneğinde `calculateWeeklyPay`, işleyeceği veriyi almak için `HourlyEmployee` nesnesinin içine uzanır; adeta o sınıfın içinde olmayı diler [sayfa 293](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-293.js).
- **Neden istenmez?** Kıskanan metot, başka bir sınıfın içini dışarıya açar; kitap bu yüzden, başka bir etken yoksa bu kokudan kurtulmayı ister [sayfa 294](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-294.js).
- **Melezlerle bağı.** 6. bölüm, değişkenlerini erişimcilerle açan melez yapıların dışarıdaki fonksiyonları bu değişkenleri bir veri yapısı gibi kullanmaya özendirdiğini söyler; bir dipnotta buna bazen Özellik Kıskançlığı dendiğini ekler (6. bölüm Nesneler ve Veri Yapıları: Melez Yapılar, [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js)). Bkz. [Yarı nesne, yarı veri yapısı melezlerden kaçınılır](../objects-and-data-structures/avoid-hybrids.md).
- **Uygulamada.** Martin `SerialDate`'i düzenlerken `monthCodeToQuarter` metodunun bu kokuyu taşıdığını ve muhtemelen `Month` sayımına ait olduğunu söyler (16. bölüm SerialDate'i Yeniden Düzenleme: Sonra Doğrusunu Yapın, [sayfa 278](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-278.js)).

## Plan yaparken

- Yeni metot, başka bir nesnenin verisini o nesnenin erişimci ve değiştiricileriyle mi işliyor; o iş verinin sahibi olan sınıfa taşınabilir mi? [sayfa 293](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-293.js), [sayfa 278](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-278.js)

## Çiğnendiğini gösteren işaretler

- Başka bir nesnenin getter'larını art arda çağırıp onun verisiyle hesap yapan metot [sayfa 293](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-293.js).

## Aşırıya kaçma

- Özellik Kıskançlığı bazen zorunlu bir kötülüktür. `reportHours` metodu `HourlyEmployee`'yı kıskanır, ama raporun biçimini `HourlyEmployee`'ya taşımak birkaç nesne yönelimli tasarım ilkesini çiğner ve sınıfı rapor biçimindeki değişikliklere bağımlı kılar [sayfa 294](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-294.js).

## İlişkiler

- **hizmet eder:** [Veri, değişken başına getter ve setter ile değil soyut bir arayüzle gizlenir](../objects-and-data-structures/hide-data-behind-abstraction.md) — Özellik Kıskançlığı bir sınıfın iç ayrıntılarını başka bir sınıfa açtığı için kaldırılmak istenir [sayfa 294](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-294.js).
