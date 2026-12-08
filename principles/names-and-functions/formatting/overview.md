---
type: Konu
title: Okunacak biçimde dizmek
description: Kod biçimlendirme iletişimle ilgilidir ve iletişim profesyonel geliştiricinin ilk işidir. Dosyanın gazete haberi gibi yukarıdan aşağı okunması istenir ve küçük tutulması çok arzu edilir; boş satır kavramları ayırır, ilişkili kod yakın durur, çağrılar aşağı akar. Satırlar kısa tutulmaya çalışılır, boşluk ilişkiyi, girinti kapsamı gösterir; ekipte ekibin kuralı geçerlidir ve dosyadaki ek diller en aza indirilir.
tags: [clean-code]
x-book: "Clean Code, 5. bölüm Biçimlendirme (sayfa 75–92); 3. bölüm Fonksiyonlar (sayfa 34); 4. bölüm Yorumlar (sayfa 69); 10. bölüm Sınıflar (Jeff Langr ile birlikte) (sayfa 136); 15. bölüm JUnit'in İç Yapısı (sayfa 265); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 270, 275); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar (sayfa 288, 292, 299–300)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:52:44Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-06T09:08:17Z" }
status: stable
---

## Soru

**Bir dosya yukarıdan aşağı okunacak biçimde nasıl dizilir?**

## Ders

Okuyucular kodumuza baktığında düzenden, tutarlılıktan ve ayrıntıya gösterilen özenden etkilensin, profesyonellerin çalıştığını fark etsin isteriz. Onun yerine bir grup sarhoş denizcinin yazdığı gibi görünen karmakarışık bir kod yığını görürlerse, ayrıntıya gösterilen aynı özensizliğin projenin her yönüne sindiği sonucuna varmaları olasıdır (5. bölüm Biçimlendirme, [sayfa 75](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-75.js)).

**Kod biçimlendirme önemlidir. Görmezden gelinemeyecek kadar önemlidir, körü körüne bir inanç gibi ele alınamayacak kadar da önemlidir. Kod biçimlendirme iletişimle ilgilidir ve iletişim profesyonel geliştiricinin ilk işidir** (Biçimlendirmenin Amacı, [sayfa 76](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-76.js)). Belki çalışmasını sağlamanın profesyonel geliştiricinin ilk işi olduğunu düşündünüz; Martin kitabın sizi bu düşünceden vazgeçirmiş olmasını umar. Bugün yazdığınız işlevin bir sonraki sürümde değişme olasılığı yüksektir, ama kodunuzun okunurluğu bundan sonra yapılacak bütün değişiklikler üzerinde derin bir etki bırakır. Kodunuz ayakta kalmasa da üslubunuz ve disiplininiz kalır [sayfa 76](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-76.js).

Kodun düzgün biçimlendirilmesine özen gösterilmeli: biçimi yöneten bir dizi basit kural seçilip tutarlı biçimde uygulanmalıdır. Ekipte çalışılıyorsa ekip tek bir kural takımında anlaşmalı ve herkes ona uymalıdır; kuralları uygulayan otomatik bir araç da yardımcı olur [sayfa 76](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-76.js).

◇ Konunun kaynağı 5. bölümdür; ekip kuralları ve dosyadaki diller için 17. bölümün Genel Kurallar grubundaki kurallar eklenir. Fonksiyonların soyutlama düzeyine göre yukarıdan aşağı dizilmesi Küçük ve tek işli fonksiyon konusundaki basamak kuralındadır.

## İlkeler

1. [Dosya gazete haberi gibi okunur](newspaper-metaphor.md): Adın tek başına doğru modülde olup olmadığımızı söylemesini; üstte üst düzey kavramların ve algoritmaların, aşağı indikçe artan ayrıntının, en altta en alt düzey fonksiyonların durmasını isteriz.
2. [Küçük dosya tercih edilir](small-files.md): Önemli sistemler tipik olarak 200, en çok 500 satırlık dosyalardan kurulabilir görünür; bu katı bir kural değil, çok arzu edilen bir hedeftir.
3. [Boş satır ayırır, sıkı satır bağlar](vertical-openness-and-density.md): Her boş satır yeni bir kavramın görsel ipucudur; sıkı ilişkili satırlar dikey olarak yoğun görünmelidir.
4. [Birbirine bağlı kod yakın durur](vertical-distance.md): Yakından ilişkili kavramlar dikey olarak yakın tutulur; değişkenler kullanıldıkları yere yakın, örnek değişkenleri herkesin bildiği tek bir yerde bildirilir.
5. [Çağrılar aşağı doğru akar](vertical-ordering.md): Genel olarak çağrılan fonksiyonun çağıranın altında olmasını isteriz; böylece dosya üst düzeyden alt düzeye akar.
6. [Satırlar kısa tutulmaya çalışılır](short-lines.md): Programcılar kısa satırları açıkça tercih eder; Martin'e göre 80 biraz keyfidir, satırların 100'e, hatta 120'ye uzanmasına karşı değildir, ötesi büyük olasılıkla özensizliktir.
7. [Yatay boşluk ilişkiyi gösterir](horizontal-spacing.md): Boşluk güçlü ilişkiliyi birleştirir, zayıf ilişkiliyi ayırır; hizalanması gereken uzun bir liste varsa sorun listenin uzunluğudur.
8. [Girinti kapsamı gösterir](indentation.md): Satırlar kapsam hiyerarşisindeki konumlarıyla orantılı girintilenir; Martin kısa kapsamları bile tek satıra indirmekten kaçınır.
9. [Ekipte ekibin kuralı geçerlidir](team-rules.md): Ekip tek bir biçim üslubunda anlaşır ve herkes ona uyar; okuyucu bir dosyada gördüğü biçim işaretlerinin öbürlerinde de aynı anlama geldiğine güvenebilmelidir.
10. [Kaynak dosyada ek diller en aza indirilir](one-language-per-file.md): İdeal olan dosyada tek dil olmasıdır; gerçekte büyük olasılıkla birden fazla dil gerekir, ama sayıları ve kapsamları azaltılır.

## ◇ Kitabın söylemedikleri

- Kitap, yerel değişkenleri kısa fonksiyonların başında bildirme önerisini [sayfa 80](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-80.js) ilk kullanımın hemen üstünde bildirme önerisiyle [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js) karşılaştırmaz.
- Kitap, işleç önceliğini gösteren ince boşlukların biçimlendirme araçlarınca silinmesini [sayfa 86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-86.js) ekip kurallarının biçimlendiriciye işlenmesiyle [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js) birlikte ele almaz.

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Kodun okunurluğu bundan sonra yapılacak bütün değişiklikler üzerinde derin bir etki bırakır [sayfa 76](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-76.js).
