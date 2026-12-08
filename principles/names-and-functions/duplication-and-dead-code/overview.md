---
type: Konu
title: Tekrar, switch ve ölü kod
description: Tekrar kaçırılmış bir soyutlama fırsatıdır ve elden geldiğince ayıklanır; her zaman kopya gibi görünmez. Bir seçim türü için en fazla bir switch olur ve o switch alt düzey bir sınıfa gömülür, sınır koşulları tek yerde işlenir, hiç çalışmayan kod silinir.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Switch İfadeleri, Kendini Tekrar Etme (sayfa 37–39, 48); 1. bölüm Temiz Kod (sayfa 10); 6. bölüm Nesneler ve Veri Yapıları (sayfa 95–97); 9. bölüm Birim Testleri (sayfa 130); 12. bölüm Ortaya Çıkış (Jeff Langr) (sayfa 172–176); 15. bölüm JUnit'in İç Yapısı (sayfa 261–262); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 268, 275, 281); 17. bölüm Kokular ve Sezgisel Kurallar, Fonksiyonlar (sayfa 288) ve Genel Kurallar (sayfa 289–290, 292–293, 299, 301, 304); Ek A Eşzamanlılık II (Brett L. Schuchert) (sayfa 317, 331)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:22:59Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:32:25Z" }
status: stable
---

## Soru

**Tekrar ve gereksiz kod nasıl ayıklanır?**

## Ders

**Tekrar, kitabın en önemli kurallarından biridir ve çok ciddiye alınmalıdır** [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js). Koddaki her tekrar, kaçırılmış bir soyutlama fırsatıdır [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js). Martin konuyu yeterince anlattığını düşünür ve şöyle toparlar: tekrarı elinizden geldiği her yerde bulun ve ortadan kaldırın [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js). Hiç çalışmayan kod bulunduğunda sistemden silinir [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js).

◇ Konunun ana kaynağı 17. bölümün Genel Kurallar grubundaki Tekrar, Ölü Kod ve Sınır Koşullarını Kapsülleyin kurallarıyla 3. bölümün Switch İfadeleri ve Kendini Tekrar Etme başlıklarıdır. 6. bölüm switch kuralını yordamsal kodun yeriyle dengeler. Jeff Langr'ın yazdığı 12. bölüm tekrar kuralını basit tasarımın kuralları içinde işler [sayfa 173](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-173.js) ve sınırını da çizer [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js). Martin kuralları 15. ve 16. bölümlerdeki yeniden düzenlemelerde uygular. Yoruma alınmış kod bu grubun yorumlarla ilgili konularındadır.

## İlkeler

1. [Tekrar, kaçırılmış bir soyutlama fırsatıdır](duplication-is-missed-abstraction.md): Tekrar iyi tasarlanmış bir sistemin baş düşmanıdır; büyük olasılıkla bir alt rutine, belki de doğrudan başka bir sınıfa dönüşebilir.
2. [Tekrar her zaman kopya gibi görünmez](forms-of-duplication.md): Aynı kod öbekleri basit metotlarla, tekrarlanan switch ya da if/else zincirleri çok biçimlilikle, benzer algoritmalar Şablon Metot ya da Strateji deseniyle ele alınmalıdır.
3. [Bir seçim için tek switch, gözden uzak](one-switch.md): Switch doğası gereği N iş yapar; bir kez görünüyorsa, çok biçimli nesneler oluşturuyorsa ve kalıtımın arkasına gizlenmişse hoş görülebilir.
4. [Sınır koşulu tek yerde işlenir](encapsulate-boundary-conditions.md): Sınır koşullarını izlemek zordur; onları işleyen kod tek bir yerde toplanır, kodun her yanına dağılmaz.
5. [Ölü kod silinir](delete-dead-code.md): Hiç çalışmayan kod zamanla kokar; bulunduğunda silinir, kaynak kod denetim sistemi onu hâlâ hatırlar.

## ◇ Kitabın söylemedikleri

- Kitap, bugün benzer görünen iki kod parçasının gerçekten aynı bilgiyi mi taşıdığını yoksa ileride ayrı ayrı mı değişeceğini ayırt etmeyi ele almaz. Benzer satırların çoğu zaman birbirine daha da benzetilip yeniden düzenlenebileceğini söyler [sayfa 173](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-173.js).
- Kitap, ölü kodu silmeden önce kullanılmadığından nasıl emin olunacağını kural olarak vermez. 16. bölümde Martin bir metodun kullanılmadığını kullanım yerlerini arayarak görür [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js), bir tabloyu çerçevenin hiçbir yerinde kullanılmadığı için siler [sayfa 275](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-275.js), bir fonksiyonu da testlerden başka kimsenin çağırmadığını belirledikten sonra siler [sayfa 281](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-281.js). 15. bölümde gereksiz görünen iki `if`'i önce yoruma alıp testleri çalıştırır, testler geçince kaldırır [sayfa 262](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-262.js).

## İlişkiler

- **dayanır:** [Basit tasarımın dört kuralı](../../simple-design.md) — Tekrar içermemek, Kent Beck'in basit tasarım kurallarından biridir ve bütün testleri çalıştırmaktan sonra ikinci sıradadır [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).
- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — 3. bölümdeki tekrar `include` metoduyla giderilince bütün modülün okunurluğu artar [sayfa 48](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-48.js).
