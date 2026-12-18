---
type: İlke
title: Henüz var olmayan kod için istenen arayüz tanımlanır
description: Bilinenle bilinmeyen arasındaki sınırda beklemek yerine iş bilinmeyenden uzakta başlar; sınıra varılınca keşke elimizde olsaydı denen arayüzü kendimiz tanımlarız. Bu arayüz bizim kontrolümüzdedir ve onu kullanan kodun okunur kalmasına yardım eder; gerçek API gelince bir adaptör aradaki boşluğu kapatır, arayüz test için sahte bir uygulamaya da izin verir.
tags: [clean-code]
x-book: "Clean Code, 8. bölüm Sınırlar (James Grenning): Henüz Var Olmayan Kodu Kullanmak, Temiz Sınırlar (sayfa 118–120)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:39:32Z" }
status: draft
---

## Ders

**Sınırın öbür yanı henüz bilinmiyorsa, keşke elimizde olsaydı dediğimiz arayüzü kendimiz tanımlarız. Bunun iyi yanlarından biri arayüzün bizim kontrolümüzde olmasıdır; onu kullanan kod böylece daha okunur kalır ve asıl amacına odaklanır** [sayfa 118–119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js).

## Kitap ne diyor?

- **Bilinmeyenle bilinen arasındaki sınır.** Bazen sınırın öbür yanında ne olduğunu şimdilik bilmek mümkün değildir. Grenning'in içinde olduğu ekip, arayüzü henüz tanımlanmamış bir verici alt sistemi beklemek yerine işine kodun bilinmeyen kısmından uzak bir yerden başladı (8. bölüm Sınırlar, James Grenning: Henüz Var Olmayan Kodu Kullanmak, [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)).
- **İstenen arayüz.** Çalıştıkça sınıra dayandılar ve vericiye ne söylemek istediklerini fark ettiler; beklememek için kendi `Transmitter` arayüzlerini, frekans ve veri akışı alan bir `transmit` metoduyla tanımladılar [sayfa 119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js).
- **Adaptör.** Verici API'si tanımlanınca aradaki boşluğu `TransmitterAdapter` kapattı. Adaptör deseniyle yazılan bu sınıf API ile etkileşimi kapsüller ve API değiştikçe değişecek tek bir yer sunar [sayfa 119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js).
- **Test için dikiş noktası.** Bu tasarım, `CommunicationsController` sınıflarını uygun bir `FakeTransmitter` sahte nesnesiyle test etmeye izin verir. Gerçek API gelince de onu doğru kullandığımızı gösteren sınır testleri yazılabilir [sayfa 119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js).

## Plan yaparken

- Henüz tanımlanmamış bir alt sisteme bağlı iş, bilinmeyen kısımdan uzak bir yerden mi başlıyor? [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)
- Sınıra varılınca istenen arayüz kendimiz tarafından tanımlanıyor mu? [sayfa 119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js)
- Gerçek API geldiğinde onunla konuşan kod tek bir adaptörde mi toplanıyor? [sayfa 119](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-119.js)

## Çiğnendiğini gösteren işaretler

- ◇ Başka bir ekibin arayüzü tanımlanana kadar duran iş. Kitaptaki ekip, işinin tıkanmasını istemediği için beklemedi [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js).

## İlişkiler

- **hizmet eder:** [Sınırdaki arayüz sistemde dolaştırılmaz](wrap-the-boundary.md) — Üçüncü taraf sınırlar ya sarmalanır ya da kendi arayüzümüzden sağlanan arayüze çeviren bir adaptörle yönetilir (Temiz Sınırlar, [sayfa 120](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-120.js)).
