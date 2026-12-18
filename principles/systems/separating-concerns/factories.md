---
type: İlke
title: Uygulama nesneyi ne zaman kuracağını seçer, nasıl kurulacağını bilmez
description: Bazen bir nesnenin ne zaman kurulacağına uygulama karar vermelidir. O zaman Soyut Fabrika deseni kullanılabilir; kurmanın zamanı uygulamada kalır, kurulumun ayrıntıları ise uygulama kodunun dışında, main tarafında tutulur ve bağımlılıklar yine main'den uygulamaya doğru akar.
tags: [clean-code]
x-book: "Clean Code, 11. bölüm Sistemler (Kevin Dean Wampler): Bir Sistemin Oluşturulmasını, Kullanılmasından Ayırmak, Main'in Ayrılması, Fabrikalar, Bağımlılık Enjeksiyonu (sayfa 155–157)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:25:12Z" }
status: draft
---

## Ders

**Wampler'a göre bazen bir nesnenin ne zaman kurulacağından uygulama sorumlu olmalıdır. O zaman Soyut Fabrika deseni kullanılabilir: kurmanın zamanı uygulamaya bırakılır, ama kurulumun ayrıntıları uygulama kodundan ayrı tutulur** (11. bölüm Sistemler, Kevin Dean Wampler: Fabrikalar, [sayfa 155–156](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js)).

## Kitap ne diyor?

- **Sipariş örneği.** Bir sipariş işleme sisteminde uygulama, bir `Order`'a eklenecek `LineItem` örneklerini kendisi kurmak zorundadır [sayfa 155–156](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js).
- **Bağımlılık yönü.** Fabrikanın gerçekleştirimi main tarafında durduğu için bağımlılıklar main'den uygulamaya akar; uygulama `LineItem`'ın nasıl kurulduğunu bilmez, ama ne zaman kurulacağını ve kurucuya hangi uygulamaya özgü argümanların gideceğini o belirler [sayfa 156](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-156.js).
- ◇ **Aynı ayrımın üç yolu.** Wampler kurmayı kullanmaktan ayırmanın bir yolu olarak her şeyi main'e taşımayı [sayfa 155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js), güçlü bir düzenek olarak da bağımlılık enjeksiyonunu [sayfa 157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js) anlatır; fabrikayla birlikte bunları "üç yol" diye toplamak bizim düzenimizdir. Main ve enjeksiyon Testler grubunda [Nesneyi kurmak kullanmaktan ayrılır](../../tests/test-behind-abstraction/separate-construction.md) kartında işlendi.

## Plan yaparken

- Uygulamanın bir nesneyi ne zaman kuracağına kendisi karar vermesi gerekiyorsa, kurulumun ayrıntıları bir fabrikanın arkasında, uygulama kodunun dışında mı duruyor? [sayfa 156](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-156.js)

## Çiğnendiğini gösteren işaretler

- Somut bir sınıfı kendisi kurduğu için o sınıfa ve kurucusunun gerektirdiği her şeye sabit biçimde bağlanan kod; kitaba göre böyle bir kod, o tür hiç kullanılmasa bile bu bağımlılıklar çözülmeden derlenemez (Bir Sistemin Oluşturulmasını, Kullanılmasından Ayırmak, [sayfa 155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js)).
