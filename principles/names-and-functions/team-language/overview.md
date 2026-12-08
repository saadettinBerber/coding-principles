---
type: Konu
title: Ad ekibin ortak dili
description: Ad ekibin konuştuğu dilin parçasıdır; söylenebilir ve aranabilir olur, kodlama taşımaz, okuyucuya çeviri yaptırmaz, bir kavram için hep aynı sözcüğü kullanır ve sözcüklerini çözüm ya da problem alanından alır.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger) (sayfa 21–27); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar (sayfa 292, 295–297, 300–301), Java (sayfa 308) ve İsimler (sayfa 311–313)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T12:31:36Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T14:46:11Z" }
status: stable
---

## Soru

**Adlar ekipte nasıl okunur, aranır ve tutarlı kalır?**

## Ders

**Programlama toplumsal bir iştir; söylenemeyen bir ad üzerine aptalca görünmeden konuşulamaz** [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js). 2. bölüme göre yazar olarak amaç, kodu olabildiğince kolay anlaşılır kılmaktır: kod yoğun bir inceleme değil, hızlı bir göz gezdirme istemelidir [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js). Martin'e göre proje için özel anlam taşıyan adlar ne kadar çok kullanılırsa okuyucu kodun neden söz ettiğini o kadar kolay anlar [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js).

◇ Bu yüzden bu bankada ad, ekibin konuştuğu ve aradığı ortak dilin parçası olarak ele alınır. Konunun ana kaynağı, Tim Ottinger'ın yazdığı 2. bölümdür [sayfa 17](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-17.js). 17. bölümün Genel Kurallar, Java ve İsimler gruplarındaki kurallar onu tamamlar. Bir adın okuyucuya ne söylemesi gerektiği "Ad niyeti taşır" konusundadır.

## İlkeler

1. [Ad yüksek sesle söylenebilir](pronounceable-names.md): Söylenemeyen bir ad üzerine aptalca görünmeden konuşulamaz.
2. [Ad aranıp bulunabilir](searchable-names.md): Tek harfli adlar ve koda gömülü sayılar metinde kolay bulunmaz.
3. [Sayılar ve hesaplar da ad ister](name-the-numbers.md): Kodda çıplak sayı genellikle kötü bir fikirdir; değeri kendini açıklamayan öğeler adlandırılmış sabit olur, ara hesaplar anlamlı adlı değişkenlere bölünür.
4. [Ad kodlama taşımaz](no-encodings.md): Tür, kapsam ya da proje bilgisi adın içine kodlanmaz.
5. [Okuyucu adı kafasında çevirmez](no-mental-mapping.md): Ad, okuyucunun başka bir kavrama çevirmesi gereken bir yer tutucu ya da yalnız yazarın anladığı bir şaka olmaz.
6. [Sınıf adı isim, metot adı fiil](nouns-and-verbs.md): Sınıf adı isim ya da isim öbeğidir, metot adı fiil ya da fiil öbeğidir.
7. [Bir kavram, bir sözcük](one-word-per-concept.md): Bir kavram için hep aynı sözcük kullanılır, aynı sözcük iki ayrı anlama verilmez.
8. [Sözcükler çözüm ya da problem alanından gelir](domain-vocabulary.md): Programcıların terimi varsa o, yoksa işin kendi terimi kullanılır; projenin ortak dili kodda bolca geçer.

## ◇ Kitabın söylemedikleri

- Kitap, ekibin ortak dilinin nasıl yazılıp güncel tutulacağını anlatmaz. Yalnız ekiplerin bu dili kurduğunu ve kodun onu bolca kullanmasını söyler [sayfa 311–312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js).
- Kitap, adların İngilizce dışında bir dilde seçilmesini ya da kodla iş dilinin farklı dillerde olmasını ele almaz.

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Amaç, kodu olabildiğince kolay anlaşılır kılmaktır; kod hızlı bir göz gezdirmeyle anlaşılmalıdır [sayfa 27](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-27.js).
- **dayanır:** [Ad niyeti taşır](../names-carry-intent/overview.md) — ◇ Bir adın ekipte nasıl yaşadığı, önce okuyucuya ne söylediğine bağlıdır.
