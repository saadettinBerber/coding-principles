---
type: İlke
title: Sınıf adı isim, metot adı fiil
description: Sınıf ve nesne adları isim ya da isim öbeğidir, metot adları fiil ya da fiil öbeğidir; erişimciler değerin adını get, set, is önekiyle taşır.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger): Sınıf İsimleri, Metot İsimleri (sayfa 25)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T12:31:36Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T14:46:11Z" }
status: stable
---

## Ders

**Sınıf ve nesne adları isim ya da isim öbeğidir, metot adları fiil ya da fiil öbeğidir** [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js).

## Kitap ne diyor?

- **Sınıf adı.** `Customer`, `WikiPage`, `Account`, `AddressParser` gibi isim ya da isim öbekleri kullanılır. Sınıf adında `Manager`, `Processor`, `Data` ya da `Info` gibi sözcüklerden kaçınılır. Sınıf adı fiil olmamalıdır (2. bölüm, Sınıf İsimleri, [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js)).
- **Metot adı.** `postPayment`, `deletePage`, `save` gibi fiil ya da fiil öbekleri kullanılır. Değer okuyan, değiştiren ya da sorgulayan metotlar o değerin adını taşır ve JavaBean standardına göre `get`, `set`, `is` öneki alır: `getName`, `setName`, `isPosted` (Metot İsimleri, [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js)).
- **Yapıcı yerine fabrika metodu.** Yapıcılar aşırı yüklendiğinde argümanları betimleyen adlı statik fabrika metotları kullanılır: `Complex.FromRealNumber(23.0)`, `new Complex(23.0)`'dan genellikle iyidir. Kullanımlarını zorlamak için ilgili yapıcıları private yapmak düşünülebilir [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js).

## Plan yaparken

- Yeni sınıfın adı bir isim mi, yoksa yaptığı işi söyleyen bir fiil mi? [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js)
- Sınıf adı `Manager`, `Processor`, `Data`, `Info` gibi bir sözcüğe mi yaslanıyor? [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js)
- Aşırı yüklenmiş yapıcılar, argümanlarını söyleyen fabrika metotlarıyla değiştirilebilir mi? [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js)

## Çiğnendiğini gösteren işaretler

- Fiil olan bir sınıf adı [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js).
- `Manager`, `Processor`, `Data` ya da `Info` gibi sözcüklerle kurulmuş sınıf adları [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js).

## Aşırıya kaçma

- Kitap bu sözcükleri "gibi" diyerek örnek verir [sayfa 25](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-25.js). ◇ Bu yüzden liste kapalı bir yasak listesi olarak okunmamalıdır. Aynı bölümün Her Kavram İçin Tek Kelime Seçin başlığı ise `DeviceManager` ve `ProtocolController` örneğini verir ve benzer kavramlar için neden aynı sözcüğün (örneğin `Controller` ya da `Manager`) kullanılmadığını sorar [sayfa 26](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-26.js). ◇ Kitap bu ikisini birlikte ele almaz.
