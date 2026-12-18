---
type: Konu
title: Küçük sınıf, tek sorumluluk
description: Sınıfların birinci kuralı küçük olmalarıdır ve büyüklük sorumluluklarla ölçülür; tek sorumluluk ilkesine göre bir sınıfın değişmek için tek bir nedeni olmalıdır. Sistem çok sayıda küçük sınıftan kurulur, ama bu çaba dogmaya dönmemelidir. Sınıf değişkenleriyle başlar, kapsülleme son çare olarak gevşer.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Sınıf Düzeni, Kapsülleme, Sınıflar Küçük Olmalı!, Tek Sorumluluk İlkesi, Değişim İçin Düzenleme (sayfa 136–140, 146–147); 12. bölüm Ortaya Çıkış (Jeff Langr): Küçük Sınıflar ve Metotlar (sayfa 176); 5. bölüm Biçimlendirme: Dikey Biçimlendirme (sayfa 76–77); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Çok Fazla Bilgi, Yanlış Yerleştirilmiş Sorumluluk (sayfa 292, 295)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:10:40Z" }
status: draft
---

## Soru

**Bir sınıf ne kadar büyük olmalı, büyüklüğü neyle ölçülür?**

## Ders

**Kitaba göre sınıfların birinci kuralı küçük olmalarıdır; ama sınıfta satır değil sorumluluk sayılır** [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js). Tek sorumluluk ilkesine göre bir sınıfın değişmek için tek bir nedeni olmalıdır [sayfa 138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js). İstenen, az sayıda büyük değil çok sayıda küçük sınıftır [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js). Jeff Langr ise sınıf ve metot sayısını düşük tutmayı basit tasarımın en düşük öncelikli kuralı olarak anar ve anlamsız dogmalara direnilmesini ister [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js). Martin de 17. bölümde bir sınıfın metodu ne kadar azsa o kadar iyi olduğunu söyler [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js); bu kural [Veri, değişken başına getter ve setter ile değil soyut bir arayüzle gizlenir](../objects-and-data-structures/hide-data-behind-abstraction.md) kartında işlenir.

◇ Konunun kaynağı 10. bölüm Sınıflar'ın ilk dört başlığı ile 12. bölüm Ortaya Çıkış'ın Küçük Sınıflar ve Metotlar başlığıdır. 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar'daki Yanlış Yerleştirilmiş Sorumluluk kuralı da kodun nereye konacağını sorar; bankada [Fonksiyon beklenen davranışı gerçekleştirir](../../names-and-functions/what-the-name-says/least-surprise.md) kartında işlendi.

## İlkeler

1. [Sınıf değişkenleriyle başlar, kapsülleme son çare olarak gevşer](class-organization.md): Standart Java düzeninde önce değişkenler gelir; yazarlar yardımcıları çağıranın hemen ardına koymayı sever.
2. [Sınıfın büyüklüğü sorumluluklarıyla ölçülür](measure-by-responsibilities.md): Öz bir ad bulunamıyorsa ya da sınıf "eğer", "ve", "veya", "ama" kullanmadan yaklaşık 25 kelimeyle anlatılamıyorsa sınıf muhtemelen büyüktür.
3. [Sınıfın değişmek için tek bir nedeni olmalıdır](single-responsibility.md): Değişme nedenlerini aramak çoğu zaman daha iyi soyutlamaları gösterir.
4. [Sistem az sayıda büyük değil, çok sayıda küçük sınıftan kurulur](many-small-classes.md): Öğrenilecek parça aynıdır; fark, nereye bakılacağının bilinmesidir.

## ◇ Kitabın söylemedikleri

- Sınıflar bölümü bir sınıf için satır ya da metot sayısı sınırı vermez; ölçü sorumluluktur [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js). Dosya boyutu için bir gözlem 5. bölüm Biçimlendirme'dedir [sayfa 76–77](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-76.js); bkz. [Küçük dosya tercih edilir](../../names-and-functions/formatting/small-files.md).
- Kitap iki değişme nedeninin ne zaman aynı neden sayılacağını, sorumlulukların hangi ayrıntı düzeyinde sayılacağını genel olarak tarif etmez; ölçüyü örneklerle gösterir [sayfa 139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js), [sayfa 146–147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-146.js). Pratik bir ölçü olarak, harekete geçmeyi sistemdeki değişikliğin tetiklemesi gerektiğini söyler [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js).

## İlişkiler

- **dayanır:** [Küçük adımlarla iyileştir](../../refine-through-small-steps.md) — Küçük sınıflar, program çalıştıktan sonra geri dönüp temizleme alışkanlığına dayanır: kitaba göre çoğumuz program çalışınca işin bittiğini sanır, aşırı yüklenmiş sınıfları ayırmak yerine bir sonraki soruna geçeriz [sayfa 139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js).
