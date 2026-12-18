---
type: İlke
title: İdeal sistem değiştirilerek değil, genişletilerek büyür
description: Açık-kapalı ilkesine göre sınıflar genişletmeye açık, değişikliğe kapalı olmalıdır. Sql sınıfının her public metodu kendi alt sınıfına taşınınca her sınıf çok basitleşir ve güncelleme desteği var olan hiçbir sınıfa dokunmadan yeni bir alt sınıfla gelebilir. Kitaba göre ideal bir sistemde yeni özellik, var olan kod değiştirilerek değil sistem genişletilerek eklenir.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Değişim İçin Düzenleme (sayfa 147–149); 3. bölüm Fonksiyonlar: Switch İfadeleri (sayfa 38)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:18:24Z" }
status: draft
---

## Ders

**Kitap, sistemi yeni ya da değişen bir özellik eklenirken mümkün olduğunca az yere dokunulacak biçimde kurmayı ister. Ona göre ideal sistemde yeni özellik, var olan kodu değiştirerek değil, sisteme yeni parça ekleyerek gelir** (10. bölüm Sınıflar, Jeff Langr ile birlikte: Değişim İçin Düzenleme, [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js)).

## Kitap ne diyor?

- **Bölünen `Sql`.** Yeni tasarımda eski `Sql` sınıfının her public metodu kendi alt sınıfına taşınır; yalnız bir yerde gereken private metotlar oraya gider, ortak private davranış da `Where` ve `ColumnList` adlı iki yardımcı sınıfa ayrılır [sayfa 147–148](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).
- **Basitlik ve sınama kolaylığı.** Kitaba göre böylece her sınıf son derece basitleşir, anlaşılması neredeyse hiç zaman almaz, bir fonksiyonun ötekini bozma riski küçülür ve birbirinden yalıtılmış sınıfların mantığını sınamak kolaylaşır [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js).
- **Güncelleme, yeni bir alt sınıf.** Güncelleme cümleleri eklenme zamanı geldiğinde var olan sınıfların hiçbirinin değişmesi gerekmez; bu mantık yeni bir `UpdateSql` alt sınıfında yazılır ve başka hiçbir kod bozulmaz [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js).
- **İki ilke birden.** Yeniden yapılandırılan `Sql` hem tek sorumluluk ilkesini hem de açık-kapalı ilkesini destekler: sınıflar genişletmeye açık, değişikliğe kapalı olmalıdır [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js).

## Plan yaparken

- Yeni özellik, var olan sınıfların içini değiştirerek mi yoksa yeni bir sınıf ekleyerek mi geliyor? [sayfa 149](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-149.js)

## Çiğnendiğini gösteren işaretler

- Her yeni cümle türünün, var olan bir sınıfa yeni metotlar eklenerek karşılandığı tasarım [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).
- Yeni bir tür eklendiğinde değişmek zorunda kalan bir switch ifadesi; kitap bunun açık-kapalı ilkesini çiğnediğini söyler (3. bölüm Fonksiyonlar: Switch İfadeleri, [sayfa 38](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-38.js)).

## İlişkiler

- **dayanır:** [Sınıfı yeniden düzenlemenin asıl tetikleyicisi değişikliğin kendisi olmalıdır](change-is-the-trigger.md) — `Sql`'i bölmenin tetikleyicisi, güncelleme desteği için sınıfı açma ihtiyacıdır [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).
