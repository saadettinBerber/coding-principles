---
type: İlke
title: Sınıfın değişmek için tek bir nedeni olmalıdır
description: Tek sorumluluk ilkesine göre bir sınıfın ya da modülün değişmek için tek bir nedeni olmalıdır. Değişme nedenlerini aramak çoğu zaman daha iyi soyutlamaları gösterir. İlke daha basit kavramlardan biri olduğu hâlde çoğu zaman en çok çiğnenen sınıf tasarım ilkesidir; çünkü çoğumuz program çalışınca işin bittiğini sanırız.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Tek Sorumluluk İlkesi, Değişim İçin Düzenleme (sayfa 138–139, 147); 12. bölüm Ortaya Çıkış (Jeff Langr): Küçük Sınıflar ve Metotlar (sayfa 176)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:10:40Z" }
status: draft
---

## Ders

**Tek sorumluluk ilkesine göre bir sınıfın ya da modülün değişmek için bir, yalnız bir nedeni olmalıdır. Kitaba göre ilke hem sorumluluğun ne olduğunu tanımlar hem de sınıfın boyutu için bir kılavuz verir** (10. bölüm Sınıflar, Jeff Langr ile birlikte: Tek Sorumluluk İlkesi, [sayfa 138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js)).

## Kitap ne diyor?

- **İki neden, bir sınıf.** Görünüşte küçük `SuperDashboard`'ın değişmek için iki nedeni vardır: her sürümde güncellenmesi gerekecek gibi görünen sürüm bilgisini tutar ve Java Swing bileşenlerini yönetir. Swing kodu her değiştiğinde sürüm numarası da değişecektir, ama tersi her zaman doğru değildir [sayfa 139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js).
- **Nedenleri aramak soyutlama bulur.** Değişme nedenlerini belirlemeye çalışmak, çoğu zaman koddaki daha iyi soyutlamaları görmeye yardım eder. Sürümle ilgili üç metot kolayca ayrı bir `Version` sınıfına çıkarılabilir ve bu sınıfın başka uygulamalarda yeniden kullanılma olasılığı yüksektir [sayfa 139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js).
- **Neden bu kadar çok çiğnenir?** Kitaba göre ilke nesne yönelimli tasarımın önemli ve daha basit kavramlarından biridir, ama çoğu zaman en çok çiğnenen sınıf tasarım ilkesidir. Yazılımı çalıştırmak ile temizlemek iki ayrı iştir; çoğumuz program çalışınca işin bittiğini sanır, geri dönüp aşırı yüklenmiş sınıfları tek sorumluluklu birimlere ayırmak yerine bir sonraki soruna geçeriz [sayfa 139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js).

## Plan yaparken

- Sınıfı değiştirecek nedenler tek tek sayıldığında birden fazla neden çıkıyor mu? [sayfa 138–139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js)
- Program çalıştıktan sonra geri dönülüp aşırı yüklenmiş sınıflar tek sorumluluklu birimlere ayrılıyor mu? [sayfa 139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js)

## Çiğnendiğini gösteren işaretler

- Biri değişince öteki de değişmek zorunda olmayan iki kaygıyı bir arada tutan sınıf; kitabın örneğinde sürüm bilgisi ile Swing bileşenleri [sayfa 139](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-139.js). ◇ Örneği genel bir sınamaya çevirmek bizim çıkarımımızdır.

## Aşırıya kaçma

- Jeff Langr'a göre tek sorumluluk ilkesi kadar temel bir kavram bile aşırıya kaçırılabilir (12. bölüm Ortaya Çıkış, Jeff Langr: Küçük Sınıflar ve Metotlar, [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)).
- Sınıf mantıksal olarak tamam sayılıyorsa sorumlulukları ayırmak için kaygılanmaya gerek yoktur; harekete geçmeyi asıl tetiklemesi gereken sistemdeki değişikliktir (10. bölüm Sınıflar: Değişim İçin Düzenleme, [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js)); bkz. [Sınıfı yeniden düzenlemenin asıl tetikleyicisi değişikliğin kendisi olmalıdır](../organizing-for-change/change-is-the-trigger.md).
