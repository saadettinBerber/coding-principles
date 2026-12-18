---
type: İlke
title: Metotlar arası bağımlılık kilidi genellikle sunucuda tutulur
description: Paylaşılan bir nesnenin tek tek güvenli metotları art arda çağrıldığında aradaki boşlukta başka bir iş parçacığı araya girebilir. Paylaşılan bir nesnede birden çok metot kullanmaktan kaçınılır; gerekirse kilit istemcide, sunucuda ya da bir uyarlanmış sunucuda kurulur. Kitap genel olarak sunucu tabanlı kilidi önerir.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): Senkronize Metotlar Arasındaki Bağımlılıklardan Sakının (sayfa 185); Ek A Eşzamanlılık II (Brett L. Schuchert): Kütüphanenizi Tanıyın, İş Parçacığına Güvenli Olmayan Sınıflar, Metotlar Arasındaki Bağımlılıklar Eşzamanlı Kodu Bozabilir, Başarısızlığa Katlanmak, İstemci Tabanlı Kilit, Sunucu Tabanlı Kilit (sayfa 328–333)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:38:03Z" }
status: draft
---

## Ders

**Schuchert'e göre aynı paylaşılan sınıftaki senkronize metotlar birbirine bağımlıysa ince hatalar doğar; bir sınıfta birden fazla `synchronized` metot görmek, sistemin yanlış yazılmış olabileceğinin işaretidir. Bu yüzden paylaşılan bir nesnede birden çok metot çağırmaktan mümkün olduğunca kaçınılır** (13. bölüm Eşzamanlılık, Brett L. Schuchert: Senkronize Metotlar Arasındaki Bağımlılıklardan Sakının, [sayfa 185](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-185.js)).

## Kitap ne diyor?

- **Üç yol.** Birden çok metot kullanmak gerektiğinde kod üç yoldan doğru yapılır: istemci ilk çağrıdan son çağrıya kadar sunucuyu kilitler; sunucuya, kilidi alıp bütün metotları çağıran tek bir metot eklenir; ya da değiştirilemeyen bir sunucu için kilitlemeyi yapan bir aracı kurulur [sayfa 185](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-185.js).
- **Yineleyici örneği.** Ek A'da iki iş parçacığı aynı `IntegerIterator`'ı paylaşınca biri `hasNext()` sorup yanıtı aldıktan sonra kesintiye uğrayabilir ve öteki son öğeyi alır. Kitaba göre çoğu zaman kötü bir şey olmaz; sorun yalnız son yinelemede çıktığı için özellikle sinsidir. Üç seçenek vardır: başarısızlığa katlanmak, istemciyi ya da sunucuyu değiştirmek (Ek A Eşzamanlılık II, Brett L. Schuchert: Metotlar Arasındaki Bağımlılıklar Eşzamanlı Kodu Bozabilir, [sayfa 329–330](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-329.js)).
- **İstemci tabanlı kilit risklidir.** Her istemci kilidi kendisi eklediği için kod tekrarlanır ve sunucuyu kullanan her programcının kilitlemeyi hatırlaması gerekir. Ek A'nın anlatıcısı, 1971'de çalıştığı bir sistemde haftalarca süren hata avından istemci tabanlı kilidin gerçekten kötü olduğu dersini çıkardığını anlatır (İstemci Tabanlı Kilit, [sayfa 330–332](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-330.js)).
- **Sunucu tabanlı kilit.** Kitaba göre genel olarak sunucu tabanlı kilit tercih edilmelidir: tekrarlanan kodu azaltır, tek iş parçacıklı dağıtımda güvenli olmayan bir sunucuyla değiştirilebildiği için daha iyi performansa olanak verir, hata olasılığını düşürür, politikayı tek yerde toplar ve paylaşılan değişkenlerin kapsamını daraltır. Sunucu kodu sizin değilse bir adaptör, daha da iyisi genişletilmiş arayüzlü güvenli koleksiyonlar kullanılır (Sunucu Tabanlı Kilit, [sayfa 332–333](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-332.js)).

## Plan yaparken

- Paylaşılan bir nesnede art arda yapılan çağrılar (önce sor, sonra yap) tek bir kilitli işlemde mi toplanıyor? [sayfa 185](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-185.js), [sayfa 329](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-329.js)
- Kilit her istemciye mi dağıtılıyor, yoksa sunucuda tek bir yerde mi duruyor? [sayfa 332–333](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-332.js)

## Çiğnendiğini gösteren işaretler

- Tek tek güvenli iki çağrının (örneğin `containsKey` ve `put`) arada kilit olmadan art arda kullanılması (Ek A: İş Parçacığına Güvenli Olmayan Sınıflar, [sayfa 328–329](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-328.js)); bkz. [Eşzamanlılık kütüphanesi tanınır](../concurrency-defense/know-your-library.md).
- Aynı paylaşılan nesneyi her istemcinin kendisinin kilitlemesi gereken tasarım [sayfa 331](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-331.js).

## Aşırıya kaçma

- Kitap başarısızlığa katlanmayı da bir seçenek sayar: bazen iş, başarısızlığın zarar vermeyeceği biçimde düzenlenebilir; ama bunu biraz özensiz bulur ve bellek sızıntılarını gece yarısı yeniden başlatarak temizlemeye benzetir (Başarısızlığa Katlanmak, [sayfa 330](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-330.js)). İstemci tabanlı kilit de, kod iş parçacığına güvenli olmayan üçüncü taraf araçlar kullanıyorsa gerekli olabilir [sayfa 331](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-331.js).

## İlişkiler

- **hizmet eder:** [Paylaşılan veri en aza indirilir](../concurrency-defense/minimize-shared-data.md) — Sunucu tabanlı kilit paylaşılan değişkenlerin kapsamını daraltır: istemci onların varlığını da nasıl kilitlendiklerini de bilmez [sayfa 333](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-333.js).
