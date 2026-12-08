---
type: İlke
title: Bir seçim için tek switch, gözden uzak
description: Switch doğası gereği her zaman N iş yapar ve küçük yazmak zordur; her zaman kaçınılamaz ama alt düzey bir sınıfa gömülüp hiç tekrarlanmaması sağlanabilir. Belli bir seçim türü için birden fazla switch olmaz; o tek switch, sistemin geri kalanındaki switch'lerin yerini alan çok biçimli nesneler oluşturur.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Switch İfadeleri (sayfa 37–39); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: If/Else veya Switch/Case Yerine Çok Biçimliliği Tercih Edin (sayfa 299), Yapı, Kuraldan Üstündür (sayfa 301); 6. bölüm Nesneler ve Veri Yapıları: Veri/Nesne Karşı Simetrisi (sayfa 95–97)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:22:59Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:32:25Z" }
status: stable
---

## Ders

**Switch'ten her zaman kaçınamayız, ama her switch'in alt düzey bir sınıfa gömülmesini ve hiç tekrarlanmamasını sağlayabiliriz. Bunu çok biçimlilikle yaparız** [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js).

## Kitap ne diyor?

- **Switch N iş yapar.** Küçük bir switch yazmak zordur; yalnızca iki durumlu bir switch bile Martin'in tek bir blok ya da fonksiyon için istediğinden büyüktür. Tek bir iş yapan switch yazmak da zordur, çünkü switch'ler doğası gereği her zaman N iş yapar. Martin buna if/else zincirlerini de katar (3. bölüm, Switch İfadeleri, [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js)).
- **`calculatePay(Employee e)`.** Çalışanın türüne göre ücret hesaplayan bu fonksiyonun birkaç sorunu vardır: büyüktür ve yeni çalışan türleri eklendikçe büyür; açıkça birden fazla iş yapar; değişmek için birden fazla nedeni olduğundan Tek Sorumluluk İlkesini çiğner; yeni türler eklendikçe değişmek zorunda olduğundan Açık Kapalı İlkesini çiğner. Belki de en kötü sorunu, `isPayday(Employee e, Date date)` ve `deliverPay(Employee e, Money pay)` gibi aynı zararlı yapıyı taşıyacak sınırsız sayıda başka fonksiyonun bulunabilmesidir [sayfa 38](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-38.js).
- **Soyut fabrikanın bodrumu.** Çözüm, switch'i bir Soyut Fabrikanın bodrumuna gömüp kimseye göstermemektir. `EmployeeFactoryImpl` switch'i `Employee`'nin uygun alt türlerini oluşturmak için kullanır; `calculatePay`, `isPayday` ve `deliverPay` `Employee` üzerinden çok biçimli olarak çağrılır [sayfa 38–39](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-38.js).
- **Martin'in genel kuralı.** Switch'ler yalnızca bir kez görünüyorsa, çok biçimli nesneler oluşturmak için kullanılıyorsa ve sistemin geri kalanı onları görmesin diye bir kalıtım ilişkisinin arkasına gizlenmişse hoş görülebilir [sayfa 38–39](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-38.js).
- **Tek switch kuralı.** 17. bölüme göre çoğu kişi switch'i, durum için doğru çözüm olduğu için değil, akla ilk gelen kaba kuvvet çözümü olduğu için kullanır; bu sezgisel kural switch'ten önce çok biçimliliği düşünmeyi hatırlatır. Martin'in kendi kullandığı "tek switch" kuralına göre belli bir seçim türü için birden fazla switch olamaz; o switch'teki durumlar, sistemin geri kalanındaki benzer switch'lerin yerini alan çok biçimli nesneler oluşturmalıdır (17. bölüm, Genel Kurallar: If/Else veya Switch/Case Yerine Çok Biçimliliği Tercih Edin, [sayfa 299](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-299.js)).
- **Yapı, kuraldan üstün.** Güzel adlandırılmış enum'larla kurulmuş switch/case'ler, soyut metotları olan temel sınıflardan aşağıdır. Kimse switch/case'i her seferinde aynı biçimde yazmaya zorlanmaz, ama temel sınıf somut sınıfların bütün soyut metotları gerçekleştirmesini zorlar (Genel Kurallar: Yapı, Kuraldan Üstündür, [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js)).

## Plan yaparken

- Yeni bir switch ya da if/else zinciri, sistemde aynı seçimi yapan başka bir switch'in kopyası mı? [sayfa 299](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-299.js)
- Switch, çok biçimli nesneler oluşturan tek bir yere, örneğin bir fabrikaya, çekilebilir mi? [sayfa 38](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-38.js)
- Sistemin bu kısmına daha çok yeni tür mü, yoksa yeni fonksiyon mu eklenecek? [sayfa 97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js), [sayfa 299](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-299.js)

## Çiğnendiğini gösteren işaretler

- Aynı tür alanına göre dallanan switch'lerin birden çok fonksiyonda tekrarlanması: `calculatePay`, `isPayday`, `deliverPay` [sayfa 38](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-38.js).
- Yeni bir tür eklendiğinde değişmek zorunda kalan, giderek büyüyen switch [sayfa 38](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-38.js).

## Aşırıya kaçma

- 6. bölüme göre veri yapılarını kullanan yordamsal kodun da yeri vardır. Yordamsal kod, var olan veri yapılarını değiştirmeden yeni fonksiyon eklemeyi kolaylaştırır; nesneye yönelik kod ise var olan fonksiyonları değiştirmeden yeni sınıf eklemeyi. Karmaşık bir sistemde yeni fonksiyon eklemek istenen zamanlar da olacaktır ve o zaman yordamsal kod ve veri yapıları daha uygundur. Olgun programcılar her şeyin nesne olduğu fikrinin bir efsane olduğunu bilir (6. bölüm Nesneler ve Veri Yapıları, Veri/Nesne Karşı Simetrisi, [sayfa 96–97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-96.js)).
- 17. bölümde Martin, 6. bölümde söylediğini hatırlatır: yeni tür eklemekten çok yeni fonksiyon eklemenin olası olduğu kısımlarda switch'ler büyük olasılıkla uygundur. Ama fonksiyonların türlerden daha değişken olduğu durumlar görece seyrektir; bu yüzden her switch'e şüpheyle bakılmalıdır [sayfa 299](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-299.js).
- Martin her durumun kendine özgü olduğunu ve genel kuralının bir ya da birkaç parçasını çiğnediği zamanlar olduğunu söyler [sayfa 39](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-39.js).

## İlişkiler

- **dayanır:** [Fonksiyon tek iş yapar](../small-functions/do-one-thing.md) — Tek bir iş yapan switch yazmak zordur, çünkü switch'ler doğası gereği her zaman N iş yapar [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js).
