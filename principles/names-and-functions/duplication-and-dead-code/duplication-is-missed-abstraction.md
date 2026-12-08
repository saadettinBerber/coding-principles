---
type: İlke
title: Tekrar, kaçırılmış bir soyutlama fırsatıdır
description: Koddaki her tekrar kaçırılmış bir soyutlama fırsatıdır; büyük olasılıkla bir alt rutine, belki de doğrudan başka bir sınıfa dönüşebilir. Tekrar iyi tasarlanmış bir sistemin baş düşmanıdır; kitabın örneğinde kodu şişirir, algoritma değişirse her kopyada değişiklik ister ve atlama hatasına fırsat verir. Elden geldiğince bulunup ortadan kaldırılır.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Tekrar (sayfa 289–290); 3. bölüm Fonksiyonlar: Kendini Tekrar Etme (sayfa 48); 1. bölüm Temiz Kod (sayfa 10); 9. bölüm Birim Testleri: Test Başına Tek Assert (sayfa 130); 12. bölüm Ortaya Çıkış (Jeff Langr): Tekrar Olmaması (sayfa 173), Küçük Sınıflar ve Metotlar (sayfa 176); Ek A Eşzamanlılık II (Brett L. Schuchert): İstemci Tabanlı Kilit (sayfa 317, 331)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:22:59Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:32:25Z" }
status: stable
---

## Ders

**Kodda her tekrar gördüğünüzde, bu kaçırılmış bir soyutlama fırsatıdır. O tekrar büyük olasılıkla bir alt rutine, belki de doğrudan başka bir sınıfa dönüşebilir** [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js). **Tekrarı elinizden geldiği her yerde bulun ve ortadan kaldırın** [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js).

## Kitap ne diyor?

- **En önemli kurallardan biri.** Martin'e göre bu, kitabın en önemli kurallarından biridir ve çok ciddiye alınmalıdır. Yazılım tasarımı üzerine yazan hemen her yazar ondan söz eder: Dave Thomas ve Andy Hunt ona "Kendini Tekrar Etme" ilkesi der, Kent Beck onu Aşırı Programlama'nın temel ilkelerinden biri yapıp "bir kez ve yalnızca bir kez" diye adlandırır, Ron Jeffries onu bütün testlerin geçmesinin hemen altında ikinci sıraya koyar (17. bölüm, Genel Kurallar: Tekrar, [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)).
- **Soyutlamanın kazancı.** Tekrarı böyle bir soyutlamaya katlamak tasarımın dilinin sözcük dağarcığını genişletir. Başka programcılar da oluşturduğunuz soyut olanakları kullanabilir [sayfa 289–290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js). Soyutlama düzeyi yükseldiği için kod yazmak hızlanır ve hataya daha az açık olur [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js).
- **Tekrarın bedeli.** 3. bölümün başındaki uzun fonksiyonda bir algoritma `SetUp`, `SuiteSetUp`, `TearDown` ve `SuiteTearDown` için dört kez tekrarlanır. Kopyalar başka kodla iç içe geçmiş ve birebir aynı olmadığı için tekrarı fark etmek kolay değildir. Yine de tekrar bir sorundur: kodu şişirir, algoritma değişirse dört kat değişiklik ister ve bir şeyin atlanmasından doğan hata için dört kat fırsat yaratır. Tekrar `include` metoduyla giderilince bütün modülün okunurluğu artar (3. bölüm, Kendini Tekrar Etme, [sayfa 48](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-48.js)).
- **Tasarımın baş düşmanı.** 12. bölümde Jeff Langr'a göre tekrar, iyi tasarlanmış bir sistemin baş düşmanıdır; ek iş, ek risk ve gereksiz ek karmaşıklık demektir (12. bölüm Ortaya Çıkış, Jeff Langr: Tekrar Olmaması, [sayfa 173](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-173.js)).
- **Bütün kötülüklerin kökü olabilir.** Martin'e göre tekrar yazılımdaki bütün kötülüklerin kökü olabilir; birçok ilke ve uygulama onu denetlemek ya da ortadan kaldırmak için ortaya çıkmıştır. Codd'un veritabanı normal formları verideki tekrarı kaldırır; nesneye yönelik programlama kodu temel sınıflarda toplar; yapısal, görünüm yönelimli ve bileşen yönelimli programlama da kısmen tekrarı ortadan kaldırma stratejileridir [sayfa 48](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-48.js).
- **Kodda temsil edilmeyen fikir.** 1. bölümde Ron Jeffries en çok tekrara odaklandığını söyler: aynı şey tekrar tekrar yapılıyorsa, zihnimizdeki bir fikir kodda iyi temsil edilmiyordur. Jeffries o fikrin ne olduğunu bulup onu daha açık ifade etmeye çalışır (1. bölüm Temiz Kod, [sayfa 10](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-10.js)).

## Plan yaparken

- Yazılacak kod, sistemde zaten var olan bir kodu tekrarlıyor mu? [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)
- Tekrar bir alt rutine ya da sınıfa dönüştürülebilir mi? [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)
- Aynı şey tekrar tekrar mı yapılıyor? Öyleyse zihindeki hangi fikir kodda iyi temsil edilmiyor ve nasıl daha açık ifade edilir? [sayfa 10](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-10.js)

## Çiğnendiğini gösteren işaretler

- Başka kodla iç içe geçmiş, birebir aynı olmayan ama aynı algoritmayı taşıyan kopyalar [sayfa 48](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-48.js).
- Algoritma değişince birden çok yerde aynı değişikliği gerektiren kod [sayfa 48](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-48.js).

## Aşırıya kaçma

- 9. bölümde Martin, testleri bölünce çıkan tekrarı Şablon Metot deseniyle ya da ortak kurulumla gidermeyi düşünür. Ama bu, böyle küçük bir sorun için fazla mekanizma gibi görünür; sonunda birden çok assert içeren testi tercih eder (9. bölüm Birim Testleri, Test Başına Tek Assert, [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js)).
- 12. bölüme göre tekrarı gidermek, kodun ifade gücü ve tek sorumluluk ilkesi gibi temel kavramlar bile aşırıya götürülebilir; sınıfları ve metotları küçük tutma çabası çok fazla minik sınıf ve metot üretebilir (12. bölüm Ortaya Çıkış, Jeff Langr: Küçük Sınıflar ve Metotlar, [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)).
- Ek A'da Brett L. Schuchert [sayfa 317](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-317.js) istemci tarafında kilitlemenin getirdiği tekrarın "Kendini Tekrar Etme" ilkesini çiğnediğini, ama kod iş parçacığına güvenli olmayan üçüncü taraf araçlar kullanıyorsa gerekli olabileceğini söyler (Ek A Eşzamanlılık II: İstemci Tabanlı Kilit, [sayfa 331](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-331.js)).
