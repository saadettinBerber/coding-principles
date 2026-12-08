---
type: Tutum
title: Küçük adımlarla iyileştir
description: Kodu önce testler altında çalıştır, sonra küçük ve davranışı koruyan adımlarla, her adımdan sonra testleri koşturarak temizle; temizliği sonraya bırakma.
tags: [clean-code]
x-book: "Clean Code, 14. bölüm Ardışık İyileştirme: Bunu Nasıl Başardım?, Böylece Durdum, Kademecilik Üzerine, Sonuç (sayfa 200–250); 1. bölüm Temiz Kod: Karmaşanın Toplam Maliyeti, İzci Kuralı (sayfa 4–5, 14); 3. bölüm Fonksiyonlar: Böyle Fonksiyonları Nasıl Yazarsınız? (sayfa 49); 9. bölüm Birim Testleri (sayfa 124); 11. bölüm Sistemler (Kevin Dean Wampler) (sayfa 158); 12. bölüm Ortaya Çıkış (Jeff Langr) (sayfa 172); 15. bölüm JUnit'in İç Yapısı (sayfa 265); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 268–284); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Güvenlik Önlemlerinin Geçersiz Kılınması (sayfa 289)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T10:54:22Z" }
status: draft
---

## Ders

**Önce çalıştır, sonra temizle. Temizliği küçük adımlarla, her adımdan sonra testleri koşturarak yap.**

Çalışan kod, bitmiş kod değildir. İlk taslak kirli olur. Onu temizlemek işin parçasıdır ve sonraya bırakılmaz.

## Kitap ne diyor?

- **Çalışması yetmez.** Çalışan kod çoğu zaman kötü biçimde bozuktur (14. bölüm, Sonuç, [sayfa 250](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-250.js)).
- **Önce kirli yaz, sonra temizle.** [sayfa 200](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-200.js) Martin fonksiyonlarını da baştan temiz yazmaz. Uzun ve karışık çıkarlar, sonra testler geçmeye devam ederken inceltilir (3. bölüm, Böyle Fonksiyonları Nasıl Yazarsınız?, [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js)).
- **Büyüme acıtınca dur.** Yeni özellik eklemek yapıyı bozmaya başlayınca Martin özellik eklemeyi bırakıp yeniden düzenledi. Devam etseydi, düzeltilemeyecek kadar büyük bir karmaşa kalacaktı (Böylece Durdum, [sayfa 212](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-212.js)).
- **Büyük değişiklik programı mahveder.** Bir programı mahvetmenin en iyi yollarından biri, iyileştirme adına yapısında büyük değişiklikler yapmaktır. Martin sistemi her an çalışır tutarak çok sayıda çok küçük değişiklik yapar (Kademecilik Üzerine, [sayfa 212–213](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-212.js)). Bir yerde yaklaşık 30 küçük adım atar, her adım arasında testler geçer [sayfa 242](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-242.js).
- **Ekle, dur, düşün, temizle.** Her birkaç satırdan sonra durulur ve tasarımın bozulup bozulmadığına bakılır. Bozulduysa temizlenir ve testler koşturulur (12. bölüm, Jeff Langr, [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js)).
- **İzci Kuralı.** Kamp yerini bulduğundan daha temiz bırak. Temizlik büyük olmak zorunda değildir (1. bölüm, İzci Kuralı, [sayfa 14](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-14.js)).
- **Önce çalıştır, sonra doğrusunu yap.** SerialDate'te Martin önce test kapsamını artırdı, sonra her değişiklikten sonra testleri koşturarak temizledi (16. bölüm, [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js), [sayfa 270](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-270.js)).
- **Sistemler de adım adım büyür.** Sistemi ilk seferde doğru kurmak bir efsanedir. İlgiler ayrık tutulursa mimari kademeli büyüyebilir (11. bölüm, Kevin Dean Wampler, [sayfa 158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-158.js)).

## Plan yaparken

- Mevcut davranışı sabitleyen testler var mı? Yoksa yeniden düzenlemeden önce yazılsın [sayfa 213](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-213.js), [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js).
- Değişiklik, her biri sistemi çalışır bırakan ve ardından testlerin koşturulduğu adımlara bölündü mü? [sayfa 213](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-213.js)
- Bir adım bir testi kırarsa, sonraki adıma geçmeden düzeltilmesi plana yazıldı mı? [sayfa 215](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-215.js)
- Özellik ekledikçe yapı bozuluyorsa, bir sonraki eklemeden önce yeniden düzenleme molası var mı? [sayfa 212](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-212.js)
- Dokunulan kod için en küçük temizlik hangisi: bir ad, bölünen bir fonksiyon, silinen bir tekrar? [sayfa 14](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-14.js)
- ◇ Planda büyük bir yeniden tasarım adımı varsa, geri alınabilir küçük hamlelere bölündü mü?

## Çiğnendiğini gösteren işaretler

- Kod çalışınca biten, temizlik adımı olmayan plan [sayfa 201](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-201.js), [sayfa 250](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-250.js).
- "Sonra temizleriz" sözü. LeBlanc yasası: Sonra, hiçbir zaman demektir [sayfa 4](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-4.js).
- Birçok şeyi aynı anda yeniden yapılandıran ya da sıfırdan yazmayı öneren plan [sayfa 212](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-212.js). Kitap, sıfırdan yeniden tasarım yarışının on yıl sürebildiğini ve yeni sistemin de karmaşaya dönebildiğini anlatır [sayfa 5](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-5.js).
- Sonra geçirilmek üzere kapatılan başarısız testler (17. bölüm, Genel Kurallar: Güvenlik Önlemlerinin Geçersiz Kılınması, [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)).
- Testsiz temizlik [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js), [sayfa 213](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-213.js).

## Aşırıya kaçma

- Bir adım kodu yalnızca biraz iyileştirebilir. Martin ilk düzenlemeden sonra sonucu "biraz hayal kırıklığı" bulur [sayfa 231](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-231.js). Bir şeyi sonra çıkarmak üzere eklemek yeniden düzenlemede olağandır [sayfa 233](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-233.js). Bir düzenleme bir öncekini geri alabilir [sayfa 265](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-265.js).
- Her karar kusursuz olmaz. Martin, hata iletisi biçimlemesini `ArgsException` içine koymayı açıkça "bir uzlaşma" diye niteler [sayfa 250](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-250.js).
- ◇ Kitap adım büyüklüğü için bir sayı vermez.

## İlişkiler

- **dayanır:** [Testlere aynı özeni göster](give-tests-the-same-care.md) — Küçük adımlar, istenince koşturulabilen ve davranışın değişmediğini doğrulayan testler ister [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js), [sayfa 213](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-213.js).
- **dayanır:** [İyileştirmeden önce anla](understand-before-improving.md) — Martin SerialDate'i temizlemeden önce, onu tamamen anlamak için test kapsamını artırdı [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js).
- **hizmet eder:** [Sonraki okuyucu için yaz](write-for-the-next-reader.md) — İzci Kuralı kodu bulduğundan temiz bırakır [sayfa 14](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-14.js). Martin SerialDate düzenlemesinin sonunda, kodu sonra okuyacak kişinin işinin kolaylaşacağını umar [sayfa 284](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-284.js).
