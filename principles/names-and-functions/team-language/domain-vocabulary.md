---
type: İlke
title: Sözcükler çözüm ya da problem alanından gelir
description: Programcıların bir terimi varsa ad genellikle çözüm alanından, yoksa problem alanından alınır; yerleşik kurallara uyulur, projenin ortak dilinin terimleri kodda bolca kullanılır.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger): Çözüm Alanı İsimlerini Kullanma, Problem Alanı İsimlerini Kullanma (sayfa 27); 17. bölüm Kokular ve Sezgisel Kurallar, İsimler: Mümkün Olduğunda Standart Adlandırmayı Kullanın (sayfa 311–312)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T12:31:36Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T14:46:11Z" }
status: stable
---

## Ders

**Kodu programcılar okur, bu yüzden programcı terimleri rahatça kullanılır. Yapılan iş için programcıların bir terimi yoksa ad problem alanından alınır** [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js).

## Kitap ne diyor?

- **Çözüm alanı.** Bilgisayar bilimi terimleri, algoritma ve desen adları, matematik terimleri kullanılabilir. Her adı problem alanından almak akıllıca değildir: iş arkadaşları, zaten başka bir adla bildikleri bir kavramın anlamını sormak için müşteriye gidip gelmek zorunda kalır. `AccountVisitor`, VISITOR desenini bilen bir programcıya çok şey söyler; `JobQueue`'nun ne olduğunu bilmeyen programcı da pek yoktur. Teknik şeylere teknik ad seçmek genellikle en uygun yoldur (2. bölüm, Çözüm Alanı İsimlerini Kullanma, [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js)).
- **Problem alanı.** Programcıların bir terimi yoksa ad problem alanından alınır; böylece kodun bakımını yapan programcı en azından bir alan uzmanına anlamını sorabilir. Çözüm ve problem alanı kavramlarını ayırmak, iyi bir programcının ve tasarımcının işinin parçasıdır. Problem alanı kavramlarıyla daha çok ilgili kodun adları problem alanından gelmelidir (Problem Alanı İsimlerini Kullanma, [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js)).
- **Standart adlandırma.** Mevcut bir kurala ya da kullanıma dayanan adlar daha kolay anlaşılır. DECORATOR deseni kullanılıyorsa süsleyen sınıfların adında `Decorator` geçmelidir; `Modem`'i süsleyen `AutoHangupModemDecorator` buna örnektir. Desenler yalnızca bir tür standarttır. Java'da nesneyi metne çeviren fonksiyonlar çoğu zaman `toString` adını alır; böyle kurallara uymak, kendi kuralını uydurmaktan iyidir (17. bölüm, İsimler: Mümkün Olduğunda Standart Adlandırmayı Kullanın, [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js)).
- **Projenin ortak dili.** Ekipler bir proje için çoğu zaman kendi standart adlarını oluşturur; Eric Evans buna projenin ortak dili (ubiquitous language) der. Kod bu dilin terimlerini bolca kullanmalıdır. Proje için özel anlam taşıyan adlar ne kadar çok kullanılırsa okuyucu kodun neden söz ettiğini o kadar kolay anlar [sayfa 311–312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js).

## Plan yaparken

- Bu kavram için programcıların bilinen bir terimi (desen, algoritma, matematik terimi) var mı? [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js)
- Yoksa ad, bir alan uzmanının tanıyacağı iş teriminden mi geliyor? [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js)
- Kullanılan desen ya da dil kuralı (`Decorator`, `toString`) adda görünüyor mu? [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js)
- Ad, ekibin proje için kullandığı ortak dildeki terimle aynı mı? [sayfa 311–312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js)

## Çiğnendiğini gösteren işaretler

- Programcıların bilinen bir terimi varken, anlamı için müşteriye sorulması gereken bir iş terimi [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js).
- Yerleşik bir kural varken kendi uydurduğu adla yazılmış kod [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js).

## Aşırıya kaçma

- Kitaba göre teknik ad seçmek genellikle en uygun yoldur; problem alanı kavramlarıyla daha çok ilgili kodun adları ise problem alanından gelmelidir [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js).
