---
type: İlke
title: Paylaşılan veri en aza indirilir
description: Paylaşılan verinin güncellendiği yer ne kadar çoksa birini korumayı unutma, koruma çabasını tekrarlama ve hatanın kaynağını bulamama olasılığı o kadar artar; paylaşılabilecek verinin erişimi sıkıca sınırlanır. Veriyi hiç paylaşmamak için kopyalar kullanılabilir ve iş parçacıkları olabildiğince bağımsız yazılır.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): Türeme: Verinin Kapsamını Sınırlayın; Türeme: Verinin Kopyalarını Kullanın; Türeme: İş Parçacıkları Mümkün Olduğunca Bağımsız Olmalı, Senkronize Bölümleri Küçük Tutun (sayfa 181–182, 185)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:35:57Z" }
status: draft
---

## Ders

**Schuchert'e göre paylaşılan nesnenin aynı alanını değiştiren iki iş parçacığı birbirine karışabilir. Kritik bölümler korunabilir, ama sayıları sınırlı tutulmalıdır; kitabın önerisi kapsüllemeye sıkı sarılmak ve paylaşılabilecek veriye erişimi olabildiğince daraltmaktır** (13. bölüm Eşzamanlılık, Brett L. Schuchert: Türeme: Verinin Kapsamını Sınırlayın, [sayfa 181](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js)).

## Kitap ne diyor?

- **Çok yer, çok risk.** Paylaşılan verinin güncellenebildiği yer arttıkça bu yerlerden birini korumayı unutma, her şeyin korunduğundan emin olmak için çabayı tekrarlama ve zaten bulunması güç hataların kaynağını belirleyememe olasılığı artar [sayfa 181](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js).
- **Kopya kullanmak.** Paylaşılan veriden kaçınmanın iyi bir yolu onu hiç paylaşmamaktır: bazen nesnelerin kopyaları salt okunur kullanılabilir, bazen de birden çok iş parçacığının sonuçları kopyalarda toplanıp tek bir iş parçacığında birleştirilebilir. Ek nesnelerin maliyetinden kaygı duyuluyorsa denemek değerlidir; kitaba göre kopyalar kodu kilitlemeden kurtarıyorsa kazanç büyük olasılıkla ek yükü karşılar (Türeme: Verinin Kopyalarını Kullanın, [sayfa 181–182](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js)).
- **Bağımsız iş parçacıkları.** Kitap, iş parçacıklarını her biri kendi dünyasında yaşayacak ve veri paylaşmayacak biçimde yazmayı düşünmeyi önerir; servlet'lerin bütün bilgilerini metot parametreleri olarak alması bunun örneğidir. Öneri, veriyi bağımsız iş parçacıklarının işleyebileceği bağımsız alt kümelere bölmeye çalışmaktır (Türeme: İş Parçacıkları Mümkün Olduğunca Bağımsız Olmalı, [sayfa 182](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-182.js)).

## Plan yaparken

- Paylaşılan veriyi güncelleyen yerler sayılabiliyor mu, ve her biri korunuyor mu? [sayfa 181](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js)
- Veri paylaşmak yerine kopya kullanmak ya da veriyi bağımsız alt kümelere bölmek mümkün mü? [sayfa 181–182](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js)

## Çiğnendiğini gösteren işaretler

- Aynı paylaşılan veriyi pek çok yerden güncelleyen, her birinde ayrı koruma gerektiren kod [sayfa 181](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js).

## Aşırıya kaçma

- Kopyaların bedeli deneyle görülür: kitap ek nesne oluşturmanın maliyetinden kaygı duyulabileceğini kabul eder ve bunun gerçekten sorun olup olmadığını denemeyi önerir. Bağımsızlığın da sınırı vardır: servlet kullanan uygulamaların çoğu sonunda veritabanı bağlantıları gibi paylaşılan kaynaklarla karşılaşır [sayfa 182](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-182.js).

- Kritik bölümlerin sayısını azaltmak için onları büyütmek çözüm değildir: kitaba göre senkronizasyonu en küçük kritik bölümün ötesine yaymak çekişmeyi artırır ve performansı düşürür (Senkronize Bölümleri Küçük Tutun, [sayfa 185](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-185.js)); bkz. [Senkronize bölümler olabildiğince küçük tutulur](../locks-and-deadlock/keep-synchronized-sections-small.md).

## İlişkiler

- **dayanır:** [Veri, değişken başına getter ve setter ile değil soyut bir arayüzle gizlenir](../../classes/objects-and-data-structures/hide-data-behind-abstraction.md) — Kitabın önerisi kapsüllemeye sıkı sarılmaktır [sayfa 181](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js); ◇ bunu 6. bölümün veri gizleme kartına bağlamak bizim çıkarımımızdır.
