---
type: İlke
title: Nesneyi kurmak kullanmaktan ayrılır
description: Sistem, nesnelerin kurulup birbirine bağlandığı başlangıç sürecini çalışma zamanı mantığından ayırmalıdır. Kullanıldığı yerde kurulan ağır bir nesne testi sorunlu kılabilir, çünkü metot çağrılmadan önce yerine bir test ikizi konması gerekir; kurulum main'e taşınabilir ya da bağımlılıklar dışarıdan verilebilir.
tags: [clean-code]
x-book: "Clean Code, 11. bölüm Sistemler (Kevin Dean Wampler): Bir Sistemin Oluşturulmasını, Kullanılmasından Ayırmak, Main'in Ayrılması, Bağımlılık Enjeksiyonu, Ölçeği Büyütmek (sayfa 154–155, 157, 160); 10. bölüm Sınıflar (Jeff Langr ile): Değişimden Yalıtma (sayfa 150); 12. bölüm Ortaya Çıkış (Jeff Langr): Basit Tasarım Kuralı 1: Tüm Testleri Çalıştırır (sayfa 172)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:44:28Z" }
status: draft
---

## Ders

**Wampler'a göre nesneleri kurup birbirine bağlayan başlangıç işi, ardından gelen çalışma zamanı mantığından ayrı tutulmalıdır** [sayfa 154](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-154.js).

## Kitap ne diyor?

- **Tembel kurulumun bedeli.** Bir nesneyi ilk kullanıldığı metodun içinde kuran tembel başlatma kurulum yükünü erteler ve null dönmeyi önler (11. bölüm Sistemler, Kevin Dean Wampler: Bir Sistemin Oluşturulmasını, Kullanılmasından Ayırmak, [sayfa 154](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-154.js)). Ama kodu kurduğu somut sınıfa ve onun bütün bağımlılıklarına sabit biçimde bağlar [sayfa 155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js).
- **Test bir sorun olabilir.** Kurulan nesne ağırsa, birim testinde metot çağrılmadan önce yerine uygun bir test ikizi ya da taklit nesne konduğundan emin olmak gerekir. Kurma mantığı çalışma mantığına karıştığı için bütün yürütme yolları test edilmelidir; metot birden fazla iş yapar ve tek sorumluluk ilkesini küçük bir ölçüde çiğner [sayfa 155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js).
- **Kurmayı main'e taşımak.** Kurulumun her yönü main'e ya da onun çağırdığı modüllere taşınabilir; uygulama nesnelerin doğru kurulup bağlandığını varsayar ve bağımlılık okları hep main'den uzağa gider (Main'in Ayrılması, [sayfa 155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js)).
- **Bağımlılık enjeksiyonu.** Bir nesne bağımlılıklarını kendisi kurmaz, bu sorumluluğu yetkili bir mekanizmaya devreder. Gerçek bağımlılık enjeksiyonunda sınıf tümüyle edilgendir; bağımlılıklarını kurucu argümanlarından ya da ayarlayıcı metotlardan alır (Bağımlılık Enjeksiyonu, [sayfa 157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js)).
- **Testte karşılığı.** `Portfolio` örneğinde sınıf `StockExchange`'i kurucusundan alır ve test ona kendi uygulamasını verir (10. bölüm Sınıflar, Jeff Langr ile: Değişimden Yalıtma, [sayfa 150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js)). Jeff Langr da test yazdıkça bağımlılık enjeksiyonu gibi araçlara daha çok başvurulduğunu söyler (12. bölüm Ortaya Çıkış, Jeff Langr: Basit Tasarım Kuralı 1: Tüm Testleri Çalıştırır, [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js)); Wampler ise ağır bir konteynere sıkı bağlı kodun yalıtılmış birim testinin zor olduğunu söyler (11. bölüm Sistemler: Ölçeği Büyütmek, [sayfa 160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)). ◇ Bağımlılığını dışarıdan alan sınıfın testte bir ikizle "kolayca" kurulabileceğini söylemek bizim çıkarımımızdır.

## Plan yaparken

- Sınıf bağımlılığını kendisi mi kuruyor, yoksa kurucu ya da ayarlayıcı üzerinden mi alıyor? [sayfa 157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js)
- Nesneleri kuran kod, çalışma mantığından ayrı bir yerde mi duruyor? [sayfa 155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js)

## Çiğnendiğini gösteren işaretler

- Kullanıldığı metodun içinde kurulan ağır nesne; birim testinde metot çağrılmadan önce yerine bir test ikizi konduğundan emin olmak gerekir [sayfa 155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js).
- Uygulamanın her yanına dağılmış, tekrar eden küçük kurulum kalıpları [sayfa 155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js).

## Aşırıya kaçma

- Tembel başlatma bütünüyle yasak değildir; bağımlılık enjeksiyonuyla birlikte bazen hâlâ yararlıdır. Çoğu enjeksiyon kabı da bir nesneyi gerekene kadar kurmaz [sayfa 157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js).
