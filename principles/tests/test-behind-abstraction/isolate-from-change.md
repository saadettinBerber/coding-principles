---
type: İlke
title: Değişken ayrıntı bir soyutlamanın arkasına alınır
description: Somut ayrıntılara bağımlılık sistemi test etmeyi zorlaştırır; ayrıntının etkisi arayüzler ve soyut sınıflarla yalıtılabilir. Kitabın örneğinde sınıf arayüzü kurucusundan alır ve test ona sabit davranan bir uygulama verir; bu yolla test edilebilen bir sistem daha esnek olur.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile): Değişimden Yalıtma (sayfa 149–150); 12. bölüm Ortaya Çıkış (Jeff Langr): Küçük Sınıflar ve Metotlar (sayfa 176)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:44:28Z" }
status: draft
---

## Ders

**Somut ayrıntılara olan bağımlılıklar sistemi test etmeyi zorlaştırır** [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js). Bu ayrıntıların etkisi arayüzler ve soyut sınıflarla yalıtılabilir [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js); kitabın örneğinde sınıf arayüzü kurucusundan alır ve test ona sabit davranan bir uygulama verir [sayfa 150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js).

## Kitap ne diyor?

- **Oynak yanıt.** `Portfolio` değerini doğrudan `TokyoStockExchange` API'sinden türetirse testler bu sorgunun oynaklığından etkilenir. Her beş dakikada başka bir yanıt veren bir şeye test yazmak zordur (10. bölüm Sınıflar, Jeff Langr ile: Değişimden Yalıtma, [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js)).
- **Tek metotlu arayüz.** Tek metot bildiren bir `StockExchange` arayüzü tanımlanır, `TokyoStockExchange` onu uygular ve `Portfolio` kurucusunda bir `StockExchange` alır [sayfa 149–150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js).
- **Bir tablo kadar basit.** Testin uygulaması her sembolün değerini sabitler; örneğin Microsoft için her zaman 100 dolar döndürür. Beş Microsoft hissesi olan portföy için test 500 dolar bekler [sayfa 150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js).
- **Bu yolla test edilebilen sistem esnektir.** Kitaba göre bir sistemi bu biçimde sınamaya yetecek ayrışma, onu esnekleştirir ve yeniden kullanıma açar; öğeler birbirinden ve değişimden yalıtıldığı için her birini anlamak da kolaylaşır. Tasarım, sınıfların somut ayrıntılara değil soyutlamalara bağımlı olmasını isteyen bağımlılığın tersine çevrilmesi ilkesine de uyar [sayfa 150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js).

## Plan yaparken

- Değişken ya da dış bir ayrıntıya bağlı sınıf, o ayrıntıyı bir arayüz üzerinden mi kullanıyor? [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js)
- Test, arayüzün sabit davranan bir uygulamasını sınıfa kurucusundan verebiliyor mu? [sayfa 150](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-150.js)

## Çiğnendiğini gösteren işaretler

- Sonucu dış bir kaynağın o anki yanıtına göre değişen, bu yüzden yazılması zor test [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js).

## Aşırıya kaçma

- Her sınıfa arayüz açılmaz. Jeff Langr, her sınıf için bir arayüz isteyen kodlama standardı gibi dogmalara direnilmesini ve daha pragmatik bir yaklaşım benimsenmesini ister (12. bölüm Ortaya Çıkış, Jeff Langr: Küçük Sınıflar ve Metotlar, [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)).
