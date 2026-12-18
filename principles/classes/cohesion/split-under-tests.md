---
type: İlke
title: Sınıflar testler geçmeye devam ederken ayrılır
description: Knuth'un PrintPrimes programının WEB aracından çıkan Java çevirisi, üç ana sorumluluğa ve üç sınıfa ayrıldı. Program uzadı, ama bu bir yeniden yazma değildi; önce asıl davranışı doğrulayan bir test paketi yazıldı, sonra her birinden sonra program çalıştırılan çok sayıda küçük değişiklik yapıldı. Martin başka bir yerde de bütün sınıfları testleri hep geçer tutarak ayırdığını söyler.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Bütünlüğü Korumak Çok Sayıda Küçük Sınıf Doğurur (sayfa 141–146); 3. bölüm Fonksiyonlar: Böyle Fonksiyonları Nasıl Yazarsınız? (sayfa 49)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:12:29Z" }
status: draft
---

## Ders

**`PrintPrimes` örneğinde program sıfırdan yeniden yazılmadı; iki program aynı algoritmayı ve düzeneği kullanır. Kitaba göre önce ilk programın davranışını tam olarak doğrulayan bir test paketi yazıldı, sonra tek tek çok sayıda küçük değişiklik yapıldı ve her değişiklikten sonra davranışın değişmediğini görmek için program çalıştırıldı** (10. bölüm Sınıflar, Jeff Langr ile birlikte: Bütünlüğü Korumak Çok Sayıda Küçük Sınıf Doğurur, [sayfa 146](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-146.js)). Martin fonksiyonlarını nasıl yazdığını anlatırken de bazen bütün sınıfları ayırdığını, bunu yaparken testlerin hep geçmesini sağladığını söyler (3. bölüm Fonksiyonlar: Böyle Fonksiyonları Nasıl Yazarsınız?, [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js)).

## Kitap ne diyor?

- **Başlangıç bir karmaşa.** Örnek, Knuth'un Literate Programming kitabındaki `PrintPrimes` programının Java çevirisidir; kitap, bunun Knuth'un yazdığı hâli değil WEB aracının çıktısı olduğunu belirtir. Tek fonksiyon hâlindeki bu program kitabın deyişiyle bir karmaşadır: derin girintili, tuhaf değişkenlerle dolu ve sıkı bağlıdır; en azından birkaç küçük fonksiyona bölünmelidir [sayfa 141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js), [sayfa 143](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-143.js).
- **Üç sorumluluk, üç sınıf.** Yeniden düzenlenen program üç ana sorumluluğa ayrılır: `PrimePrinter` çalıştırma ortamını yönetir ve çağırma biçimi değişirse değişir; `RowColumnPagePrinter` sayıları sayfalara biçimlemeyi bilir ve çıktı biçimi değişirse değişir; `PrimeGenerator` asal sayı üretmeyi bilir ve algoritma değişirse değişir. `PrimeGenerator` nesne olarak örneklenmek için değil, değişkenlerini tanımlayıp gizlemek için kullanışlı bir kapsam olarak düşünülmüştür [sayfa 146](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-146.js).
- **Program uzadı.** Bir sayfayı biraz aşan program neredeyse üç sayfaya çıktı. Kitap bunun nedenlerini sayar: daha uzun ve betimleyici değişken adları, koda açıklama katmanın bir yolu olarak fonksiyon ve sınıf tanımları, okunurluk için boşluk ve biçimlendirme [sayfa 146](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-146.js).

## Plan yaparken

- Bölme işine, var olan davranışı doğrulayan bir test paketiyle mi başlanıyor? [sayfa 146](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-146.js)
- ◇ Ayrılan her sınıfın değişmesine yol açacak neden adlandırılabiliyor mu? Kitap örnekte her sınıf için bir değişme nedeni sayar [sayfa 146](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-146.js); bunu bir plan sorusuna çevirmek bizim çıkarımımızdır.

## Çiğnendiğini gösteren işaretler

- ◇ Sınıfı bölmek için programın sıfırdan yeniden yazılması ya da davranışı doğrulayan testler olmadan büyük adımlarla değiştirilmesi. Kitap örnekte bölmeyi testler altında, küçük adımlarla yapar [sayfa 146](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-146.js).

## İlişkiler

- **dayanır:** [Bütünlüğünü kaybeden sınıf bölünür](split-when-cohesion-is-lost.md) — `PrintPrimes`, büyük bir fonksiyonu birçok küçük fonksiyona ve sınıfa bölmenin örneği olarak seçildi [sayfa 141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js).
- **dayanır:** [Küçük adımlarla iyileştir](../../refine-through-small-steps.md) — Bölme, önce bir test paketi yazılıp sonra her birinden sonra program çalıştırılan çok sayıda küçük değişiklikle yapıldı [sayfa 146](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-146.js).
