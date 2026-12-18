---
type: İlke
title: Geçirim, girdi ve çıktı beklemesi işlemle örtüştürülerek artırılabilir
description: Sayfaları getirmek girdi ve çıktıya, ayrıştırmak işlemciye bağlıysa ve sayfalar herhangi bir sırayla bağımsız işlenebiliyorsa, birden çok iş parçacığı okuma ile ayrıştırmayı örtüştürebilir. Kitabın idealize örneğinde üç iş parçacığı geçirimi tek iş parçacıklı çözümün üç katına çıkarır.
tags: [clean-code]
x-book: "Clean Code, Ek A Eşzamanlılık II (Brett L. Schuchert): Geçirimi Artırmak, Tek İş Parçacıklı Geçirim Hesabı, Çok İş Parçacıklı Geçirim Hesabı (sayfa 333–335); 13. bölüm Eşzamanlılık (Brett L. Schuchert): Efsaneler ve Yanılgılar (sayfa 179)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:38:03Z" }
status: draft
---

## Ders

**Schuchert'e göre sayfalar herhangi bir sırayla alınıp bağımsız işlenebiliyorsa, geçirimi artırmak için birden çok iş parçacığı kullanmak mümkündür: işlemciye bağlı ayrıştırma, girdi ve çıktıya bağlı okumayla örtüşür** (Ek A Eşzamanlılık II, Brett L. Schuchert: Çok İş Parçacıklı Geçirim Hesabı, [sayfa 335](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-335.js)).

## Kitap ne diyor?

- **Örnek.** Bir URL listesindeki sayfalar okunur, her biri istatistik için ayrıştırılır ve sonunda bir özet rapor basılır [sayfa 333](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-333.js).
- **Tek iş parçacığıyla.** Bir sayfayı getirmenin ortalama bir saniye, ayrıştırmanın yarım saniye sürdüğü ve getirmenin işlemciyi hiç, ayrıştırmanın tamamen kullandığı varsayılırsa, N sayfa tek iş parçacığıyla 1,5 × N saniye sürer (Tek İş Parçacıklı Geçirim Hesabı, [sayfa 334](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-334.js)).
- **Üç iş parçacığıyla.** İdealize bir dünyada işlemci tamamen kullanılır: her bir saniyelik okuma iki ayrıştırmayla örtüşür, saniyede iki sayfa işlenir ve geçirim tek iş parçacıklı çözümün üç katına çıkar [sayfa 335](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-335.js).

## Plan yaparken

- İş, herhangi bir sırayla ve bağımsız işlenebilen parçalara bölünebiliyor mu, ve girdi ve çıktıya bağlı kısım işlemciye bağlı kısımla örtüştürülebilir mi? [sayfa 335](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-335.js)

## Çiğnendiğini gösteren işaretler

- ◇ Bağımsız parçalardan oluştuğu hâlde, işlemci her okumayı boşta beklerken sırayla yapılan okuma ve ayrıştırma. Kitap işlemciye bağlı ayrıştırmayı girdi ve çıktıya bağlı okumayla örtüştürmenin geçirimi artırdığını gösterir [sayfa 335](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-335.js); bunu bir işaret saymak bizim çıkarımımızdır.

## Aşırıya kaçma

- Kitabın hesabı idealize bir dünya içindir [sayfa 335](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-335.js); 13. bölüm de eşzamanlılığın performansı ancak bazen ve paylaştırılacak çok bekleme süresi varsa iyileştirdiğini söyler (13. bölüm Eşzamanlılık: Efsaneler ve Yanılgılar, [sayfa 179](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-179.js)); bkz. [Eşzamanlılık her zaman hızlandırmaz, çoğu zaman tasarımı değiştirir](../why-concurrency-is-hard/myths-and-misconceptions.md).
