---
type: Konu
title: Hata yönetimi mantığı gizlemez
description: Hata yönetimi önemlidir, ama mantığı gölgeliyorsa yanlıştır. Hata kodu yerine istisna fırlatılır, hata yönetimi tek bir iş olarak kendi fonksiyonuna alınır, istisnalar bağlam taşır ve çağıranın ihtiyacına göre tanımlanır. İşi yarıda kesmek istenmeyen özel durum bir nesneye alınır, null döndürmek yerine başka yol düşünülür, null geçirmek varsayılan olarak yasaklanır ve kararlar kesin verilir.
tags: [clean-code]
x-book: "Clean Code, 7. bölüm Hata Yönetimi (Michael Feathers) (sayfa 103–112); 3. bölüm Fonksiyonlar (sayfa 46–48); 1. bölüm Temiz Kod (sayfa 7–8); 4. bölüm Yorumlar (sayfa 65); 14. bölüm Ardışık İyileştirme (sayfa 196, 198, 239, 242); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 270, 276); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar (sayfa 301)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:46:00Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:04:32Z" }
status: stable
---

## Soru

**Hatalar, kodun asıl mantığını gizlemeden nasıl ele alınır?**

## Ders

**Hata yönetimi önemlidir, ama mantığı gölgeliyorsa yanlıştır** [sayfa 103](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-103.js). Michael Feathers'a göre birçok kod tabanına hata yönetimi tamamen hâkimdir: her yere dağılmış hata yönetimi yüzünden kodun ne yaptığını görmek neredeyse imkânsızdır [sayfa 103](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-103.js). Temiz kod okunabilirdir, ama sağlam da olmalıdır; bunlar çelişen hedefler değildir. Hata yönetimi ana mantıktan bağımsız olarak ele alınabilen ayrı bir ilgi alanı olarak görülürse sağlam ve temiz kod yazılabilir [sayfa 112](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-112.js).

1. bölümde Martin'in aktardığı Bjarne Stroustrup'a göre hata yönetimi açıkça ifade edilmiş bir stratejiye göre eksiksiz olmalıdır [sayfa 7](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-7.js). Martin'e göre kısaltılmış hata yönetimi, programcıların ayrıntıları geçiştirmesinin yollarından biridir [sayfa 8](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-8.js).

◇ Konunun ana kaynağı Michael Feathers'ın yazdığı 7. bölümdür [sayfa 103](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-103.js); hata kodları ve `try/catch` üzerine dört başlık 3. bölümden, kesin karar 17. bölümden gelir. Martin bu kuralları 4., 14. ve 16. bölümlerdeki örneklerde uygular. Komut sorgu ayrımı Fonksiyon adının söylediği konusunda; üçüncü taraf kodun sınırlarının geniş ele alınışı ise sonraki bir konudadır.

## İlkeler

1. [Hata kodu yerine istisna fırlatılır](exceptions-over-error-codes.md): Hata kodu çağıranı karmaşaya boğar ve hemen denetlenmesi gerekir; istisnayla hata işleme kodu mutlu yoldan ayrılabilir.
2. [Hata yönetimi tek bir iştir](error-handling-is-one-thing.md): Hataları yöneten fonksiyon başka bir şey yapmamalıdır; `try` ve `catch` gövdeleri kendi fonksiyonlarına çıkarılır.
3. [İşe try-catch-finally ile başlamak iyi bir alışkanlıktır](try-catch-finally-first.md): `try` blokları bir bakıma işlemlere benzer; `catch` programı tutarlı bir durumda bırakmak zorundadır.
4. [Genel uygulamada denetlenmeyen istisna kullanılır](unchecked-exceptions.md): Denetlenen istisnaların bedeli Açık/Kapalı İlkesinin ihlalidir; genel uygulama geliştirmede bağımlılık maliyeti faydasından ağır basar, kritik bir kütüphanede bazen işe yarayabilirler.
5. [İstisna bağlam taşır ve çağıranın ihtiyacına göre tanımlanır](exception-context-and-classes.md): İstisna, başarısız işlemi ve hatanın türünü söyler; uygulamada istisna sınıfı tanımlarken en önemli kaygı nasıl yakalanacağı olmalıdır.
6. [İşi yarıda kesmek istenmeyen özel durum nesneye alınır](define-normal-flow.md): İşi yarıda kesmek istenmediğinde özel durum, Özel Durum Deseniyle bir nesnenin içinde kapsüllenir.
7. [Null döndürmek kötüdür, null geçirmek daha kötüdür](no-null.md): Null döndürmek yerine istisna ya da özel durum nesnesi düşünülür; null geçirmek varsayılan olarak yasaklanır.
8. [Karar kesin verilir](be-precise.md): Kodda verilen kararın nedeni ve istisnalarla nasıl başa çıkılacağı bilinir; belirsizlik giderilmelidir.

## ◇ Kitabın söylemedikleri

- Kitap, kendi örneklerinin bu kurallardan ayrıldığı yerleri tartışmaz. 14. bölümdeki `ArgsException` denetlenen bir istisnadır [sayfa 198](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-198.js). 7. bölümdeki `retrieveSection` örneğinde `catch` bloğundan sonra bir `return` gelir [sayfa 106](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-106.js), oysa 3. bölüme göre `catch/finally` bloklarından sonra hiçbir şey olmamalıdır [sayfa 47](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-47.js).
- 7. bölümün try-catch-finally başlığındaki örnekte `finally` bloğu yoktur; akış `close` çağrısını `try` bloğunun içine koyar [sayfa 106](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-106.js). Kitap bu örnekte kaynağın hata durumunda nasıl kapatılacağını ele almaz.

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Her yere dağılmış hata yönetimi yüzünden kodun ne yaptığını görmek neredeyse imkânsız hâle gelir [sayfa 103](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-103.js).
