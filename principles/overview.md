---
type: Felsefe
title: Clean Code felsefesi
description: Kod, onu sonra okuyacak ve değiştirecek kişi için özenle yazılır; bu bankadaki her tutum ve ilke bu fikre bağlanır.
tags: [clean-code]
x-book: "Clean Code, 1. bölüm Temiz Kod (sayfa 1–15); 12. bölüm Ortaya Çıkış (Jeff Langr) (sayfa 171–176); 17. bölüm Kokular ve Sezgisel Kurallar, Sonuç (sayfa 314)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T10:54:22Z" }
status: draft
---

## Ders

**Kod, onu sonra okuyacak ve değiştirecek kişi için özenle yazılır.**

Kitap kendi konusunu tek sözcükle "özen" (care) diye koyar [sayfa 10](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-10.js). Kitabın andığı tanımlardan birinde Dave Thomas temiz kodu, yazarından başka bir geliştiricinin okuyup geliştirebildiği kod diye tanımlar [sayfa 9](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-9.js). Kod okumaya harcanan zaman, yazmaya harcanandan çok daha fazladır. Bu yüzden hızlı gitmenin yolu, kodu kolay okunur tutmaktır [sayfa 14](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-14.js).

## Neden önemli?

- **Karmaşa ekibi durdurur.** Kötü kod biriktikçe ekip yavaşlar, sonunda neredeyse hiç ilerleyemez [sayfa 4](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-4.js). Teslim tarihini tutturmanın tek yolu, kodu her zaman olabildiğince temiz tutmaktır [sayfa 6](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-6.js).
- **"Sonra temizlerim" olmaz.** LeBlanc yasası: Sonra, hiçbir zaman demektir [sayfa 4](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-4.js).
- **Kurallar tek başına yetmez.** Temiz kod bir kural listesini izleyerek yazılmaz. Profesyonellik, disiplini süren değerlerden gelir [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js). İyi kodu tanımak, onu yazabilmek demek değildir. Bunun için emekle kazanılan bir "kod duyusu" ve pratik gerekir [sayfa 6–7](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-6.js), [sayfa 15](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-15.js).

## Tutumlar

**Felsefe beş tutumla uygulanır.**

◇ Beş tutum ve aralarındaki bağlar, bu bankanın kitaptan çıkardığı düzendir. Her tutumun kanıtı kendi sayfasındadır.

1. [Sonraki okuyucu için yaz](write-for-the-next-reader.md): Kodun niyeti, problemi bizim kadar bilmeyen okuyucuya da açık olmalı.
2. [İyileştirmeden önce anla](understand-before-improving.md): Testlerin geçmesi yetmez. Kodun ne yaptığını ve neden doğru olduğunu bil.
3. [Sezgisel kurallarla düşün](reason-with-heuristics.md): Kokular ve sayılar karar vermez, karar için işaret verir. Her değişikliğin gerekçesini bil.
4. [Küçük adımlarla iyileştir](refine-through-small-steps.md): Önce çalıştır, sonra her adımdan sonra testleri koşturarak temizle. Temizliği sonraya bırakma.
5. [Testlere aynı özeni göster](give-tests-the-same-care.md): Test kodu üretim kodu kadar önemlidir. Değişikliği güvenli kılan odur.

◇ Tutumların ortak ölçüsü [basit tasarımın dört kuralı](simple-design.md): Tüm testleri çalıştırır, tekrar içermez, programcının niyetini ifade eder, sınıf ve metot sayısını en aza indirir. Kitap kuralları bu önem sırasıyla verir [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).

## Bu banka

- **Kaynak:** Clean Code'un Türkçe okuyucusundaki kitap metni (`clean-code-tr`, `data/pages/page-N.js`). Her iddia sayfa bağlantısıyla verilir.
- **`◇` işareti:** Kitapta geçmeyen, bizim çıkarımımız olan her şeyi gösterir.
- **Kısaltma yok:** Kurallar, bölümler ve sayfalar adıyla yazılır.
- **Katmanlar:** Kök felsefe ve tutumlar, konu grupları (`<grup>/overview.md`), konu notları (`<grup>/<konu>/overview.md`) ve ilke kartları (`<grup>/<konu>/<ilke>.md`). Her konu notu bir soruyu cevaplar ve kartlarını listeler. Her kart tek bir ilkedir.
- **Bölümler:** Her düğüm türü kendi bölümleriyle, bu sırayla yazılır:
  - **Tutum:** Ders, Kitap ne diyor?, Plan yaparken, Çiğnendiğini gösteren işaretler, Aşırıya kaçma, İlişkiler.
  - **Konu grubu:** Soru, Ders, Konular (henüz yazılmamış konular bağlantısız listelenir), İlişkiler.
  - **Konu:** Soru, Ders, İlkeler, `◇` Kitabın söylemedikleri (varsa), İlişkiler.
  - **İlke:** Ders, Kitap ne diyor?, Plan yaparken, Çiğnendiğini gösteren işaretler, Aşırıya kaçma (kitap bir sınır veriyorsa), İlişkiler (varsa).
- **İlişkiler:** `dayanır` ve `hizmet eder`. Ok daha temel olana ya da amaca gider. Konu grubu ve konu notu hizmet ettiği tutuma bağlanır; kart konusuna, konu grubuna klasörden bağlıdır.
- **Dışarıda kalanlar:** Software Engineering at Google karşılaştırmaları şimdilik girmez, ileride ayrı bir kaynak olarak eklenir. Belli bir projenin deneyimi girmez.

## Aşırıya kaçma

- Kitap görüşlerini kesin hükümler gibi sunar, ama onları bir "düşünce okulu"nun görüşleri sayar. Hiçbir okul mutlak doğru değildir [sayfa 12–13](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-12.js).
- Tekrarı silmek, ifade gücü ve tek sorumluluk bile aşırıya götürülebilir. Dogmaya direnilir, pragmatik olunur [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js).
