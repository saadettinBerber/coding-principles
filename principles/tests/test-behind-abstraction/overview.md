---
type: Konu
title: Soyutlamanın arkasından test
description: Somut ayrıntılara bağımlılık sistemi test etmeyi zorlaştırır; değişken ayrıntı bir arayüzün arkasına alınır, sınıf ona dışarıdan bağlanır ve test sabit davranan bir uygulama verir. Nesneyi kurmak kullanmaktan ayrılır; test yazmak da tasarımı bu yöne iter.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile): Değişimden Yalıtma (sayfa 149–150); 11. bölüm Sistemler (Kevin Dean Wampler): Bir Sistemin Oluşturulmasını, Kullanılmasından Ayırmak, Main'in Ayrılması, Bağımlılık Enjeksiyonu, Ölçeği Büyütmek (sayfa 154–155, 157, 160); 8. bölüm Sınırlar (James Grenning): Henüz Var Olmayan Kodu Kullanmak (sayfa 118–119); 9. bölüm Birim Testleri: giriş (sayfa 122); 12. bölüm Ortaya Çıkış (Jeff Langr): Basit Tasarım Kuralı 1: Tüm Testleri Çalıştırır; Küçük Sınıflar ve Metotlar (sayfa 172, 176)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:44:28Z" }
status: draft
---

## Soru

**Değişken bir ayrıntıya bağlı kod nasıl test edilir?**

## Ders

**Somut ayrıntılara olan bağımlılıklar sistemi test etmeyi zorlaştırır** [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js). Ayrıntının etkisi bir arayüzün arkasına alınarak yalıtılabilir; kitabın örneğinde sınıf arayüzü kurucusundan alır ve test ona sabit davranan bir uygulama verir [sayfa 149–150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js). Nesneleri kurmak, onları kullanmaktan ayrı tutulur [sayfa 154](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-154.js). Jeff Langr'a göre test yazdıkça bağlaşımı azaltan ilke ve araçlara daha çok başvurulur [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).

◇ Konunun kaynakları 10. bölüm Sınıflar'ın Değişimden Yalıtma başlığı; Kevin Dean Wampler'ın yazdığı 11. bölüm Sistemler'in Bir Sistemin Oluşturulmasını, Kullanılmasından Ayırmak, Main'in Ayrılması ve Bağımlılık Enjeksiyonu başlıkları; Jeff Langr'ın yazdığı 12. bölüm Ortaya Çıkış'ın Basit Tasarım Kuralı 1: Tüm Testleri Çalıştırır ve Küçük Sınıflar ve Metotlar başlıklarıdır. 11. bölümden kurmayı kullanmaktan ayıran başlıklar alındı; Fabrikalar başlığı ile görünümler Sistemler grubunun [Kaygıları ayırmak](../../systems/separating-concerns/overview.md) konusuna, ölçek ve mimari [Mimariyi test güdümlü geliştirmek](../test-drive-architecture/overview.md) konusuna kalır.

## İlkeler

1. [Değişken ayrıntı bir soyutlamanın arkasına alınır](isolate-from-change.md): Test, arayüzün sabit davranan bir uygulamasını verir; böyle ayrışmış sistem daha esnektir.
2. [Nesneyi kurmak kullanmaktan ayrılır](separate-construction.md): Kullanıldığı yerde kurulan ağır nesne testi sorunlu kılabilir; kurulum main'e taşınır ya da bağımlılık dışarıdan verilir.
3. [Test yazmak bağlaşımı azaltır](tests-drive-decoupling.md): Sıkı bağlaşım test yazmayı zorlaştırır; test yazdıkça tasarım iyileşir.

## ◇ Kitabın söylemedikleri

- Kitap test ikizlerinin türleri arasında ayrım yapmaz. "Test ikizi" ve "taklit nesne" adlarını geçerken kullanır ve test ikizi için Meszaros'un kitabına gönderme yapar [sayfa 155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js); başka yerlerde `FakeTransmitter` gibi sahte bir nesne [sayfa 119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js) ve `FixedStockExchangeStub` adlı bir test sınıfı [sayfa 150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js) geçer.
- Kitap gerçek bir uygulamanın ne zaman bir test ikizine tercih edileceğine dair genel bir kural vermez; yalnız örnekler verir: dışarıdan gelen değişken bir yanıt [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js), kurulması ağır bir nesne [sayfa 155](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-155.js), henüz var olmayan bir alt sistem [sayfa 119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js) ve zamanı denetim altına alma ihtiyacı [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js).
- Kitap, testte kullanılan sabit uygulamanın gerçek uygulamaya sadık kalmasının nasıl sağlanacağını söylemez. En yakın öneri, gerçek arayüzü doğru kullandığımızı gösteren sınır testleridir [sayfa 118–119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js); bkz. [Sınırlar ve öğrenme testleri](../boundaries-and-learning-tests/overview.md).

## İlişkiler

- **hizmet eder:** [Testlere aynı özeni göster](../../give-tests-the-same-care.md) — Değişimden yalıtılarak test edilebilecek kadar ayrışmış bir sistem daha esnek olur ve yeniden kullanımı teşvik eder [sayfa 150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js).
- **dayanır:** [Basit tasarımın dört kuralı](../../simple-design.md) — Test yazdıkça bağlaşımı azaltan ilke ve araçlara başvurulur; test yazmak daha iyi tasarıma götürür [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).
