---
type: İlke
title: Eşzamanlılık kütüphanesi tanınır
description: İş parçacığına güvenli koleksiyonlar, ilişkisiz görevler için Executor çatısı ve mümkün olduğunda kilitlemeyen çözümler kullanılır; kütüphanedeki bazı sınıfların iş parçacığına güvenli olmadığı bilinir. Kitaba göre elle iş parçacığı havuzu kurmak yerine Executor kullanmak kodu daha temiz ve küçük yapar.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): Kütüphanenizi Tanıyın, İş Parçacığına Güvenli Koleksiyonlar (sayfa 182–183); Ek A Eşzamanlılık II (Brett L. Schuchert): Kütüphanenizi Tanıyın, İcracı Çerçevesi, Engel Olmayan Çözümler, İş Parçacığına Güvenli Olmayan Sınıflar (sayfa 326–329)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:35:57Z" }
status: draft
---

## Ders

**Schuchert Java 5 ile iş parçacıklı kod yazarken dört şeyi önerir: hazır iş parçacığına güvenli koleksiyonları kullanmak, ilişkisiz görevleri Executor çatısıyla çalıştırmak, mümkün olduğunda kilitlemeyen çözümleri seçmek ve kütüphanedeki bazı sınıfların iş parçacığına güvenli olmadığını bilmek** (13. bölüm Eşzamanlılık, Brett L. Schuchert: Kütüphanenizi Tanıyın, [sayfa 182](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-182.js)).

## Kitap ne diyor?

- **Güvenli koleksiyonlar.** Doug Lea'nin geliştirdiği koleksiyonlar `java.util.concurrent` paketiyle JDK'ya girdi. Kitaba göre `ConcurrentHashMap` neredeyse her durumda `HashMap`'ten iyi çalışır; dağıtım ortamı Java 5 ise işe onunla başlanabilir. Öneri, `java.util.concurrent`, `java.util.concurrent.atomic` ve `java.util.concurrent.locks` paketlerini tanımaktır (İş Parçacığına Güvenli Koleksiyonlar, [sayfa 182–183](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-182.js)).
- **Executor.** İş parçacığı havuzu kullanmadan ya da elle yazılmış bir havuzla iş parçacığı oluşturuluyorsa `Executor` düşünülmelidir; kitaba göre kodu daha temiz, izlenmesi daha kolay ve daha küçük yapar. Havuzu yönetir, gerekirse iş parçacıklarını yeniden oluşturur ve future'ları destekler (Ek A Eşzamanlılık II, Brett L. Schuchert: İcracı Çerçevesi, [sayfa 326–327](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-326.js)).
- **Kilitlemeyen çözümler.** `AtomicInteger` gibi sınıflar işlemcinin karşılaştır ve değiştir işlemine dayanır. Kitabın örneğinde `AtomicInteger` ile yeniden yazılan sınıf, `synchronized` sürümü neredeyse her zaman geçer: `synchronized` yarışan bir iş parçacığı olmasa bile kilit alır, karşılaştır ve değiştir ise orta ve yüksek çekişmede bile neredeyse her zaman kilitten ucuzdur (Engel Olmayan Çözümler, [sayfa 327–328](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-327.js)).
- **Güvenli olmayan sınıflar.** `SimpleDateFormat`, veritabanı bağlantıları, `java.util` içindeki kaplar ve servlet'ler iş parçacığına güvenli değildir. Tek tek metotları güvenli olan bir koleksiyonda bile birden çok metot çağrısını içeren işlem güvenli değildir (İş Parçacığına Güvenli Olmayan Sınıflar, [sayfa 328–329](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-328.js)). Bu boşluğun kilitle nasıl kapatılacağı için bkz. [Metotlar arası bağımlılık kilidi genellikle sunucuda tutulur](../locks-and-deadlock/server-based-locking.md).

## Plan yaparken

- Elle yazılmış bir iş parçacığı havuzu ya da kilit yerine kütüphanenin hazır bir yapısı kullanılabilir mi? [sayfa 182](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-182.js), [sayfa 326](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-326.js)
- Paylaşılan nesnelerden hangileri iş parçacığına güvenli değil? [sayfa 328](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-328.js)

## Çiğnendiğini gösteren işaretler

- ◇ Elle yazılmış iş parçacığı havuzu. Kitap bu durumda `Executor` düşünülmesini önerir [sayfa 326](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-326.js).
- Birden çok iş parçacığının ortak kullandığı bir `SimpleDateFormat` ya da veritabanı bağlantısı [sayfa 328](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-328.js).
