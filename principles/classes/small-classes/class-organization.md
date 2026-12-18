---
type: İlke
title: Sınıf değişkenleriyle başlar, kapsülleme son çare olarak gevşer
description: Standart Java kuralına göre sınıf önce değişkenlerini, sonra public fonksiyonlarını listeler; yazarlar bir public fonksiyonun çağırdığı private yardımcıları hemen onun ardına koymayı sever. Değişkenler ve yardımcılar private tutulur; aynı paketteki bir test erişmek zorundaysa gevşetilebilir, ama önce private'lığı korumanın yolu aranır.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Sınıf Düzeni, Kapsülleme (sayfa 136)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:10:40Z" }
status: draft
---

## Ders

**Kitap private'ı tercih eder ama bunu bir fanatizme çevirmez: aynı paketteki bir testin bir değişkene ya da yardımcı fonksiyona erişmesi gerekiyorsa görünürlük protected ya da paket düzeyine indirilebilir. Bundan önce private'ı koruyacak bir yol aranır; kitabın sözüyle kapsüllemeyi gevşetmek "her zaman son çaredir"** (10. bölüm Sınıflar, Jeff Langr ile birlikte: Kapsülleme, [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js)).

## Kitap ne diyor?

- **Önce değişkenler.** Standart Java düzeninde sınıf değişkenleriyle açılır: önce varsa public statik sabitler, ardından private statikler, en son private örnek değişkenleri. Public bir değişkeni haklı çıkaracak neden kitaba göre nadirdir (Sınıf Düzeni, [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js)).
- **Yardımcı, çağıranın ardından.** Public fonksiyonlar değişkenlerin arkasından gelir; yazarlar bir public fonksiyonun kullandığı private yardımcıları hemen onun altına koymayı sever, böylece kod basamak kuralına uyar ve bir gazete haberi gibi okunur [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js). Aynı düzen [Kod yukarıdan aşağıya basamak basamak okunur](../../names-and-functions/small-functions/stepdown-rule.md) ve [Dosya gazete haberi gibi okunur](../../names-and-functions/formatting/newspaper-metaphor.md) kartlarındadır.
- **Testler önce gelir.** Kapsüllemenin gevşetilebilmesinin gerekçesi, kitabın deyişiyle testlerin onlar için "her şeyin üstünde" olmasıdır [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js).

## Plan yaparken

- Bir testin erişebilmesi için private bir üyenin görünürlüğü artırılıyorsa, önce private'lığı koruyan bir yol denendi mi? [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js)
- Yeni bir public değişken için iyi bir neden var mı? [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js)

## Çiğnendiğini gösteren işaretler

- Gerekçesiz public değişkenler [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js).
- ◇ Kendisini çağıran public fonksiyondan uzağa konmuş private yardımcılar. Kitap bunu bir tercih olarak verir [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js); bir işaret saymak bizim çıkarımımızdır.
