---
type: Tutum
title: Sonraki okuyucu için yaz
description: Kodun niyeti ve davranışı, problemi bizim kadar bilmeyen sonraki okuyucu için açık olmalı; o okuyucu çoğu zaman aylar sonraki biziz.
tags: [clean-code]
x-book: "Clean Code, 1. bölüm Temiz Kod: Karmaşanın Toplam Maliyeti, Temiz Kod Nedir?, Biz Yazarlarız, İzci Kuralı (sayfa 4–14); 2. bölüm Anlamlı İsimler (sayfa 18); 12. bölüm Ortaya Çıkış (Jeff Langr): İfade Gücü (sayfa 175–176); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Açık Davranış Gerçekleştirilmemiş, Karartılmış Niyet (sayfa 288, 295)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T10:54:22Z" }
status: draft
---

## Ders

**Kod, onu sonra okuyacak kişi için yazılır. O kişi, yazarın bildiğini bilmez.**

Yazar kodu yazarken problemin içindedir. Sonraki bakımcılar bu derin anlayışa sahip olmayacaktır [sayfa 175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js). Yazılım projesinin maliyetinin çoğu uzun süreli bakımdadır. Kod ne kadar açıksa okuyucu onu anlamaya o kadar az zaman harcar ve bu, hataları azaltır [sayfa 175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js).

## Kitap ne diyor?

- **Yazar okuyucusuna karşı sorumludur.** Kod yazan kişi bir yazardır ve okuyucusuyla iyi iletişim kurmakla yükümlüdür (1. bölüm, Biz Yazarlarız, [sayfa 13](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-13.js)).
- **Okumak yazmaktan çok daha uzun sürer.** Martin kendi düzenleme oturumlarına bakarak okuma ile yazma oranını 10'a 1'in çok üstünde bulur. Bu yüzden kodu kolay yazmak isteyen, onu kolay okunur yapar, yazmayı zorlaştırsa bile [sayfa 13–14](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-13.js).
- **Temiz kod sürpriz içermez.** Ward Cunningham'a göre okuduğunuz her rutin, aşağı yukarı beklediğiniz şeydir. Martin bunu "hiç şaşırmazsınız" diye açar [sayfa 11–12](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-11.js).
- **Temiz kodu yazarından başkası okuyup geliştirebilir.** Dave Thomas'ın tanımı. Aynı tanım birim ve kabul testlerini, anlamlı isimleri ve en az bağımlılığı da sayar [sayfa 9](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-9.js).
- **Sonraki okuyucu büyük ihtimalle sensin.** İfade gücünün en önemli yolu denemektir: daha iyi adlar seçmek, büyük fonksiyonları bölmek, yaratılan şeye özen göstermek (12. bölüm, İfade Gücü, [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)).
- **Testler de anlatır.** Testlerin ana amaçlarından biri, örnekle belge olmaktır [sayfa 175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js).

## Plan yaparken

- ◇ Değişen kod, planın bağlamını bilmeyen birine niyetini gösterecek mi?
- Her yeni ad neden var olduğunu, ne yaptığını ve nasıl kullanıldığını söylüyor mu? Bir ad yoruma ihtiyaç duyuyorsa niyetini göstermiyordur [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js).
- Fonksiyon ve sınıflar, başka bir programcının makul olarak bekleyeceği davranışları gerçekleştiriyor mu? (17. bölüm, Genel Kurallar: Açık Davranış Gerçekleştirilmemiş, [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js))
- Değişiklikten önce hangi çevre kod okunmalı ve bu kod yeterince okunur mu? Çevresini okuyamadığın kodu yazamazsın [sayfa 14](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-14.js).
- Planlanan testler, sınıfın ne için olduğunu okuyucuya anlatıyor mu? [sayfa 175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js)

## Çiğnendiğini gösteren işaretler

- Anlaşılmak için yorum isteyen ya da hiçbir şey söylemeyen adlar [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js).
- Niyeti karartan uzun ifadeler, Macar notasyonu ve sihirli sayılar (17. bölüm, Genel Kurallar: Karartılmış Niyet, [sayfa 295](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-295.js)).
- Yalnızca yazar problemin içindeyken anlaşılan kod [sayfa 175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js).
- "Sonra temizlerim" sözü. LeBlanc yasası: Sonra, hiçbir zaman demektir [sayfa 4](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-4.js).

## Aşırıya kaçma

- İfade gücü ve tek sorumluluk bile aşırıya götürülüp çok sayıda minik sınıf ve metot üretebilir. Yüksek sınıf ve metot sayısı bazen anlamsız bir dogmanın sonucudur [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js).
- İzci Kuralı'ndaki temizlik büyük olmak zorunda değildir. Bir değişken adı, bölünen tek bir fonksiyon ya da silinen küçük bir tekrar yeter [sayfa 14](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-14.js).
