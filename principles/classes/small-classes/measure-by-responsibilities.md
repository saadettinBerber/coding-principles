---
type: İlke
title: Sınıfın büyüklüğü sorumluluklarıyla ölçülür
description: Sınıfların birinci kuralı küçük olmaları, ikincisi bundan da küçük olmalarıdır. Fonksiyonda satır sayılır, sınıfta sorumluluk; az metotlu bir sınıf da çok sorumluluk taşıyabilir. Öz bir ad bulunamıyorsa sınıf muhtemelen büyüktür; sınıf ayrıca "eğer", "ve", "veya", "ama" kullanmadan yaklaşık 25 kelimeyle anlatılabilmelidir.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Sınıflar Küçük Olmalı!, Tek Sorumluluk İlkesi (sayfa 136–138); 12. bölüm Ortaya Çıkış (Jeff Langr): Küçük Sınıflar ve Metotlar (sayfa 176)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:10:40Z" }
status: draft
---

## Ders

**Kitaba göre sınıfların birinci kuralı küçük olmaları, ikinci kuralı bundan da küçük olmalarıdır. Fonksiyonların boyutu fiziksel satırlarla ölçülür; sınıflarda ise sorumluluklar sayılır** (10. bölüm Sınıflar, Jeff Langr ile birlikte: Sınıflar Küçük Olmalı!, [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js)).

## Kitap ne diyor?

- **Tanrı sınıfı.** Yetmiş kadar public metodu olan `SuperDashboard` için çoğu geliştirici fazla büyük der; bazıları ona "Tanrı sınıfı" diyebilir [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js). Ama sınıf yalnız beş metottan oluşsaydı da büyük olurdu, çünkü metodu az olsa da sorumluluğu çoktur [sayfa 138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js).
- **Ad bir ölçüdür.** Kitap ad koymayı, sınıfın büyüklüğüne karar vermeye yardım eden muhtemelen ilk araç sayar: ad sınıfın sorumluluklarını anlatmalıdır. Kısa ve öz bir ad çıkmıyorsa sınıf büyük olabilir; ad bulanıklaştıkça sorumluluk sayısı da artmaya yatkındır. `Processor`, `Manager`, `Super` gibi "kaypak sözcükler" çoğu zaman sorumlulukların yanlışlıkla bir araya toplandığını ele verir [sayfa 138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js).
- **Yirmi beş kelime.** Bir sınıf "eğer", "ve", "veya" ya da "ama" kullanmadan yaklaşık 25 kelimeyle kısaca anlatılabilmelidir. `SuperDashboard`'ın tarifindeki ilk "ve", çok sorumluluğu olduğunun işaretidir [sayfa 138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js).

## Plan yaparken

- Yeni sınıfa öz ve belirli bir ad bulunabiliyor mu? [sayfa 138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js)
- Sınıf, "ve", "veya", "eğer", "ama" kullanmadan yaklaşık 25 kelimeyle anlatılabiliyor mu? [sayfa 138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js)

## Çiğnendiğini gösteren işaretler

- Adında `Processor`, `Manager` ya da `Super` gibi kaypak sözcükler geçen sınıf [sayfa 138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js).
- Yaklaşık 25 kelimelik tarifinde "ve", "veya", "eğer" ya da "ama" gereken sınıf [sayfa 138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js).

## Aşırıya kaçma

- Jeff Langr'a göre sınıfları ve metotları küçük tutma çabası gereğinden fazla minik sınıf ve metot üretebilir (12. bölüm Ortaya Çıkış, Jeff Langr: Küçük Sınıflar ve Metotlar, [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)). Bkz. [Sistem az sayıda büyük değil, çok sayıda küçük sınıftan kurulur](many-small-classes.md).

## İlişkiler

- **dayanır:** [Sınıfın değişmek için tek bir nedeni olmalıdır](single-responsibility.md) — Tek sorumluluk ilkesi hem sorumluluğun bir tanımını hem de sınıf boyutu için bir kılavuz verir (Tek Sorumluluk İlkesi, [sayfa 138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js)).
