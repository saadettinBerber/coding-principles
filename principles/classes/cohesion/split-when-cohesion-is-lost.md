---
type: İlke
title: Bütünlüğünü kaybeden sınıf bölünür
description: Fonksiyonları küçük, parametre listelerini kısa tutmak bazen metotların yalnız bir alt kümesinin kullandığı örnek değişkenlerini çoğaltır; bu neredeyse her zaman büyük sınıftan çıkmaya çalışan bir sınıf olduğunu gösterir. Belirli değişkenleri paylaşan birkaç fonksiyon kendi başına bir sınıftır; sınıflar bütünlüğünü kaybedince bölünür.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Bütünlük, Bütünlüğü Korumak Çok Sayıda Küçük Sınıf Doğurur, Değişim İçin Düzenleme (sayfa 140–141, 147)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:12:29Z" }
status: draft
---

## Ders

**Yalnız bazı metotların kullandığı örnek değişkenleri birikmeye başladıysa, kitaba göre bu neredeyse her zaman büyük sınıfın içinde dışarı çıkmak isteyen en az bir sınıf daha olduğunun işaretidir. Önerilen, değişkenleri ve metotları paylaşıp yeni sınıfların her biri daha bütünlüklü olacak biçimde ayırmayı denemektir** (10. bölüm Sınıflar, Jeff Langr ile birlikte: Bütünlük, [sayfa 140–141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js)).

## Kitap ne diyor?

- **Küçük fonksiyonun yan etkisi.** Fonksiyonları küçük ve parametre listelerini kısa tutma stratejisi, bazen metotların yalnız bir alt kümesinin kullandığı örnek değişkenlerini çoğaltabilir [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js).
- **Dört değişkenli örnek.** Büyük bir fonksiyondan, onun dört yerel değişkenini kullanan bir parçayı çıkarmak istediğimizi düşünelim. Kitaba göre dördünü de argüman olarak geçirmek gerekmez; sınıfın örnek değişkenlerine yükseltilirlerse kod argümansız çıkarılır. Ama sınıf, yalnız birkaç fonksiyonun paylaşması için duran değişkenler biriktirdikçe bütünlüğünü kaybeder (Bütünlüğü Korumak Çok Sayıda Küçük Sınıf Doğurur, [sayfa 141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js)).
- **O fonksiyonlar bir sınıftır.** Kitabın vardığı yer şudur: aynı değişkenleri ortak kullanmak isteyen fonksiyonlar zaten ayrı bir sınıf olmaya adaydır; bütünlüğünü yitiren sınıf bölünmelidir. Büyük bir fonksiyonu parçalamak da çoğu zaman yanında birkaç küçük sınıf çıkarma fırsatı getirir ve programın düzenini daha açık kılar [sayfa 141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js).

## Plan yaparken

- Fonksiyon çıkarırken örnek değişkenine yükseltilen değerler yalnız birkaç metot tarafından mı kullanılıyor; o metotlar ayrı bir sınıf olabilir mi? [sayfa 141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js)

## Çiğnendiğini gösteren işaretler

- Metotların yalnız bir alt kümesinin kullandığı örnek değişkenlerinin çoğalması [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js).

## Aşırıya kaçma

- Bölmenin asıl tetikleyicisi değişikliktir: kitaba göre sınıfın yalnız bir kısmına hizmet eden private metotlar iyileştirilecek yeri gösteren yararlı bir ipucudur, ama harekete geçirmesi gereken sistemdeki değişikliğin kendisidir; mantıksal olarak tamam sayılan bir sınıf bölünmeyebilir (Değişim İçin Düzenleme, [sayfa 147](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-147.js)). Bkz. [Sınıfı yeniden düzenlemenin asıl tetikleyicisi değişikliğin kendisi olmalıdır](../organizing-for-change/change-is-the-trigger.md).

## İlişkiler

- **dayanır:** [Sınıfın metotları değişkenlerini paylaşır](cohesion.md) — Bölme kararının ölçüsü bütünlüktür: yeni sınıflar daha bütünlüklü olacak biçimde ayrılır [sayfa 141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js).
