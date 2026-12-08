---
type: Konu
title: Yalan söyleyen yorumlar
description: Yorumlar her zaman değil, kasıtlı olarak da değil, ama çok sık yalan söyler; programcılar onları gerçekçi biçimde güncel tutamaz ve yanlış yorum hiç yorum olmamasından çok daha kötüdür. Yeterince kesin olmayan yorum yanlış beklenti doğurabilir, bilgi katmayan yorum gürültüdür ve başka yere ait bilgi yorumda eskiyebilir.
tags: [clean-code]
x-book: "Clean Code, 4. bölüm Yorumlar (sayfa 53–55, 59–71, 74); 5. bölüm Biçimlendirme (sayfa 79); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 268–270, 272, 275, 276, 283); 17. bölüm Kokular ve Sezgisel Kurallar, Yorumlar (sayfa 286–287), Fonksiyonlar (sayfa 288), Genel Kurallar (sayfa 293) ve Testler (sayfa 313)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:29:49Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:40:27Z" }
status: stable
---

## Soru

**Hangi yorumlar zarar verir, neden?**

## Ders

**Yorumlara neden bu kadar karşıyım? Çünkü yalan söylerler. Her zaman değil, kasıtlı olarak da değil, ama çok sık** [sayfa 54](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-54.js). Bir yorum ne kadar eskiyse ve anlattığı koddan ne kadar uzaktaysa, düpedüz yanlış olma olasılığı o kadar yüksektir. Nedeni basittir: programcılar onları gerçekçi biçimde güncel tutamaz. Kod değişir, parçaları bir yerden ötekine taşınır; ne yazık ki yorumlar onları her zaman izlemez, her zaman izleyemez de. Bir örnekte bir sabit ile onu anlatan yorum arasına, büyük olasılıkla sonradan eklenmiş başka örnek değişkenleri girmiştir [sayfa 54](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-54.js).

Yanlış yorumlar hiç yorum olmamasından çok daha kötüdür: kandırır ve yanıltırlar, hiç karşılanmayacak beklentiler kurarlar, artık uyulması gerekmeyen, hatta uyulmaması gereken eski kurallar koyarlar [sayfa 54](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-54.js). Martin, programcıların yorumları onarılmış, ilgili ve doğru tutacak kadar disiplinli olması gerektiğine katılır; ama o enerjinin kodu baştan yoruma ihtiyaç duymayacak kadar açık yapmaya harcanmasını tercih eder [sayfa 54](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-54.js).

Kötü yorumlar başlığına göre yorumların çoğu bu türdendir. Genellikle kötü kodun koltuk değnekleri ya da bahaneleri, yetersiz kararların gerekçeleridir; programcının kendi kendine konuşmasından pek öte bir şey değildir (4. bölüm Yorumlar: Kötü Yorumlar, [sayfa 59](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-59.js)).

◇ Konunun kaynağı 4. bölümün girişi, Kötü Yorumlar başlığının alt başlıkları ve 17. bölümün Yorumlar grubudur; Martin bu kuralları 16. bölümde SerialDate üzerinde uygular. Yorum yerine kodla anlatmak ve kapladığı yeri hak eden yorum türleri Yorum ne zaman yerini hak eder? konusundadır.

## İlkeler

1. [Yorum kesin ve açık yazılır](misleading-comments.md): En iyi niyetle yazılmış ince bir yanlış bilgi, öbür programcının fonksiyonu yanlış beklentiyle çağırmasına yol açabilir; anlamı için başka bir modüle bakmayı gerektiren yorum iletişim kuramamıştır.
2. [Bilgi katmayan yorum kodu kalabalıklaştırır](noise-comments.md): Kendini zaten anlatan bir şeyi anlatan yorum gereksizdir; okuyucu gürültü yorumlarını atlamayı öğrenir ve kod değiştikçe bu yorumlar yalan söylemeye başlar.
3. [Başka yere ait bilgi yorumda eskiyebilir](misplaced-comments.md): Yorum yanında durduğu kodu anlatır; değişiklik geçmişi, imzalar ve yoruma alınmış kod kaynak kod denetim sisteminde daha iyi tutulur. Eskimiş yorumu olabildiğince çabuk güncellemek ya da kaldırmak en iyisidir.

## ◇ Kitabın söylemedikleri

- Kitap, Martin'in 16. bölümde bazı testleri bilerek yoruma almasını yoruma alınmış kod kuralıyla karşılaştırmaz [sayfa 268–269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js). 17. bölüm de gereksinimlere dair bir soruyu yoruma alınmış bir testle ya da `@Ignore` ile ifade etmeyi anar [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).
- Kitap, bir yorumun koddan ayrıldığını ya da eskidiğini fark etmeye yarayacak bir yöntem ya da araç vermez; eskimiş bir yorumu olabildiğince çabuk güncellemenin ya da kaldırmanın en iyisi olduğunu söyler [sayfa 286](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-286.js).

## İlişkiler

- **dayanır:** [Önce kod kendini anlatır](../when-to-comment/explain-in-code.md) — Martin, yorumları güncel tutmaya harcanacak enerjinin kodu baştan yoruma ihtiyaç duymayacak kadar açık yapmaya harcanmasını tercih eder [sayfa 54](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-54.js).
