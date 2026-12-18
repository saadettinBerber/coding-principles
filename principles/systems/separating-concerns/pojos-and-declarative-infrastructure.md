---
type: İlke
title: İş mantığı sade nesnelerle yazılır, altyapı bildirimsel olarak eklenir
description: Sade Java nesneleri yalnız kendi alanlarına odaklanır ve kurumsal çatılara bağımlı değildir; bu yüzden kavramsal olarak daha basittir ve test güdümlü geliştirilmeleri daha kolaydır. Spring gibi çatılarda kalıcılık, işlem, güvenlik, önbellek gibi altyapı yapılandırma dosyalarıyla ya da API'lerle bildirimsel olarak eklenir. Elle yazılan vekiller ise hacimleri ve karmaşıklıklarıyla temiz kodu zorlaştırır.
tags: [clean-code]
x-book: "Clean Code, 11. bölüm Sistemler (Kevin Dean Wampler): Ölçeği Büyütmek, Java Vekilleri, Saf Java AOP Framework'leri, AspectJ Görünümleri (sayfa 160–166)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:25:12Z" }
status: draft
---

## Ders

**Wampler'ın Spring örneğinde iş mantığı, kurumsal çatılardan ve başka alanlardan habersiz, yalnız kendi alanını bilen sade Java nesneleriyle yazılır; bu nesneler kavramsal olarak daha basittir ve test güdümlü geliştirilmeleri daha kolaydır. Kalıcılık, işlem, güvenlik, önbellek gibi altyapı ise bu nesnelere bildirimsel yapılandırmayla ya da API'lerle eklenir** (11. bölüm Sistemler, Kevin Dean Wampler: Saf Java AOP Framework'leri, [sayfa 163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js)).

## Kitap ne diyor?

- **Elle yazılan vekilin bedeli.** Java vekilleri, tek tek nesnelerin ya da sınıfların metot çağrılarını sarmalamak gibi basit durumlara uygundur. Ama basit bir durum için bile çok ve görece karmaşık kod gerekir; kitaba göre bu hacim ve karmaşıklık temiz kod yazmayı zorlaştırır. Vekiller ayrıca sistem genelinde ilgilenilen yürütme noktalarını belirtmenin bir yolunu sunmaz [sayfa 161–163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-161.js).
- **Rus bebeği.** Spring örneğinde `Bank` alan nesnesi bir veri erişim nesnesiyle, o da bir veri kaynağıyla sarılır; istemci `Bank` ile konuştuğunu sanır, ama aslında temel davranışı genişleten iç içe süsleyicilerin en dıştakiyle konuşur. Uygulama Spring'e özgü çok az satır içerdiği için çatıdan neredeyse tamamen ayrışır [sayfa 164](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-164.js).
- **Yapılandırma okunması güç olabilir.** Wampler XML'in uzun ve zor okunur olabileceğini kabul eder, ama bu dosyalarda yazılan kuralın, arka planda üretilip görünmeyen vekil ve görünüm kodundan yine de daha basit olduğunu söyler [sayfa 164](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-164.js).
- **EJB3.** Kitaba göre EJB3 ile yeniden yazılan `Bank` EJB2'dekinden çok daha temizdir: varlık bilgisi yalnız ek açıklamalarda durur, bu da kodu berrak ve testle geliştirmeye uygun kılar [sayfa 165–166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-165.js).

## Plan yaparken

- Alan sınıfları bir konteynerin türlerinden türemek ve onun yaşam döngüsü metotlarını sağlamak zorunda mı, yoksa çatıdan habersiz sade nesneler mi? (Ölçeği Büyütmek, [sayfa 160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js); [sayfa 163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js))
- Altyapı, alan koduna elle yazılmış sarmalayıcılarla mı ekleniyor, yoksa bildirimsel olarak mı? [sayfa 162–163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-162.js)

## Çiğnendiğini gösteren işaretler

- Basit bir durum için bile çok ve görece karmaşık kod gerektiren elle yazılmış vekil [sayfa 162](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-162.js).

## Aşırıya kaçma

- En güçlü araç her zaman gerekmez. Kitaba göre AspectJ kaygıları görünümlerle ayırmanın en kapsamlı aracıdır, ama yeni araçlar, dil yapıları ve kullanım alışkanlıkları öğrenmeyi gerektirir; Spring ve JBoss'un saf Java yaklaşımları görünümlerin en yararlı olduğu durumların yüzde 80–90'ına yeter (AspectJ Görünümleri, [sayfa 166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js)).
- Ek açıklamaları kodda bırakmak da kabul edilebilir: eşleme ayrıntıları seyrek değişiyorsa birçok ekip böyle yapar ve Wampler bunun zararını EJB2'nin kodu istila etmesine göre çok küçük bulur [sayfa 166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js).

## İlişkiler

- **hizmet eder:** [Alan mantığı sade nesnelerle yazılırsa mimari test güdümlü büyür](../../tests/test-drive-architecture/test-drive-the-architecture.md) — Sade nesnelerin test güdümlü geliştirilmesi daha kolaydır [sayfa 163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js); Wampler mimariyi test güdümlü büyütmeyi de bu nesnelere dayandırır (Sistem Mimarisini Test Güdümlü Geliştirin, [sayfa 166–167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js)).
- **hizmet eder:** [Sistemin her yanına dokunan kaygılar da modüler tutulur](cross-cutting-concerns.md) — Kalıcılık, işlem, güvenlik, önbellek gibi çapraz kesim kaygıları sade nesnelere bildirimsel olarak eklenir [sayfa 163](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-163.js).
