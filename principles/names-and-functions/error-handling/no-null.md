---
type: İlke
title: Null döndürmek kötüdür, null geçirmek daha kötüdür
description: Null döndürmek kendimize iş çıkarır ve sorunu çağırana yıkar; tek bir eksik null denetimi uygulamayı kontrolden çıkarmaya yeter. Null döndürmek yerine istisna fırlatmak ya da özel durum nesnesi döndürmek düşünülür. Null geçirmek daha kötüdür; null bekleyen bir API ile çalışılmıyorsa varsayılan olarak yasaklanır.
tags: [clean-code]
x-book: "Clean Code, 7. bölüm Hata Yönetimi (Michael Feathers): Null Döndürmeyin (sayfa 110–111), Null Geçirmeyin (sayfa 111–112); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Kesin Olun (sayfa 301)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:46:00Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:04:32Z" }
status: stable
---

## Ders

**Metotlardan null döndürmek kötüdür, ama metotlara null geçirmek daha kötüdür** [sayfa 111](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-111.js).

## Kitap ne diyor?

- **Hataya davetiye.** Feathers, hata yönetimi üzerine her tartışmanın hataya davetiye çıkaran alışkanlıkları da anması gerektiğini düşünür; listenin başında null döndürmek gelir. Neredeyse her iki satırdan birinin null denetimi olduğu sayısız uygulama görmüştür (7. bölüm Hata Yönetimi, Michael Feathers: Null Döndürmeyin, [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js)).
- **Sorun çağırana yıkılır.** Null döndürdüğümüzde özünde kendimize iş çıkarır ve sorunları çağıranlarımızın başına sararız. Tek bir eksik null denetimi uygulamayı kontrolden çıkarmaya yeter. `registerItem` örneğinde iç içe null denetimleri arasında bir denetim eksiktir; Feathers'a göre asıl sorun denetimin eksik olması değil, çok fazla olmasıdır [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js).
- **Null yerine.** Bir metottan null döndürmeye yöneldiğinizde, istisna fırlatmayı ya da özel durum nesnesi döndürmeyi düşünün. Null döndüren bir üçüncü taraf API metodunu çağırıyorsanız, onu istisna fırlatan ya da özel durum nesnesi döndüren bir metotla sarmalamayı düşünün [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js).
- **Boş liste.** Birçok durumda özel durum nesneleri kolay bir çaredir. `getEmployees` null döndürebiliyorsa boş liste döndürecek biçimde değiştirilebilir; Java'da `Collections.emptyList()` önceden tanımlı, değiştirilemez bir liste verir. Böyle yazınca `NullPointerException` olasılığı en aza iner ve kod daha temiz olur [sayfa 111](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-111.js).
- **Null geçirmek.** Null geçirilmesini bekleyen bir API ile çalışmıyorsanız, kodunuzda elden geldiğince null geçirmekten kaçınmalısınız (Null Geçirmeyin, [sayfa 111](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-111.js)). `xProjection(p1, p2)` örneğinde biri null geçirirse yeni bir istisna türü fırlatmak `NullPointerException`'dan biraz daha iyi olabilir, ama onun için de bir yakalayıcı tanımlamak gerekir; Feathers yakalayıcının ne yapması gerektiğini ve iyi bir yol olup olmadığını sorar. Assert eklemek iyi bir belgedir, ama sorunu çözmez: biri null geçirirse yine çalışma zamanı hatası alınır [sayfa 112](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-112.js).
- **Varsayılan yasak.** Çoğu programlama dilinde, çağıranın yanlışlıkla geçirdiği bir null'u ele almanın iyi bir yolu yoktur. Bu yüzden akılcı yaklaşım null geçirmeyi varsayılan olarak yasaklamaktır. O zaman argüman listesindeki bir null'un bir sorunun işareti olduğunu bilerek kod yazılır ve dikkatsizlik hataları çok azalır [sayfa 112](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-112.js).
- **Null dönebiliyorsa.** 17. bölümde Martin'e göre null döndürebilecek bir fonksiyonu çağırmaya karar verirseniz null'u denetlediğinizden emin olmalısınız (17. bölüm, Genel Kurallar: Kesin Olun, [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js)).

## Plan yaparken

- Planlanan metot null döndürecek mi? Yerine istisna fırlatılabilir ya da boş liste gibi bir özel durum nesnesi döndürülebilir mi? [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js), [sayfa 111](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-111.js)
- Null döndüren bir üçüncü taraf metot çağrılıyor mu? Bir sarmalayıcıyla istisnaya ya da özel durum nesnesine çevrilebilir mi? [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js)
- Bir çağrıya null geçiriliyor mu? Çağrılan API null bekliyor mu? [sayfa 111](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-111.js)

## Çiğnendiğini gösteren işaretler

- Neredeyse her iki satırdan birinin null denetimi olması [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js).
- İç içe null denetimleri ve aralarında eksik kalan bir denetim [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js).
- Eksik bir denetim yüzünden çalışma zamanında `NullPointerException` alınması; Feathers'a göre biri onu en üst düzeyde yakalasa da yakalamasa da durum kötüdür [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js).

## Aşırıya kaçma

- Null geçirmekten kaçınma öğüdü, null geçirilmesini bekleyen bir API ile çalışılmayan durumlar içindir [sayfa 111](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-111.js).

## İlişkiler

- **dayanır:** [İşi yarıda kesmek istenmeyen özel durum nesneye alınır](define-normal-flow.md) — Null döndürmek yerine özel durum nesnesi döndürmek düşünülür; birçok durumda özel durum nesneleri kolay bir çaredir [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js), [sayfa 111](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-111.js).
