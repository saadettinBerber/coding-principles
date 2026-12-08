---
type: İlke
title: Gerekçe, iyi adlandırmadan sonra da yorum isteyebilir
description: Asal sayı örneğinde adımlar adlandırılmış fonksiyonlara ayrıldıktan sonra modülde yalnızca iki açıklayıcı yorum kalır. Martin karekök sınırının gerekçesini anlatan yorumu neredeyse kesinlikle gerekli bulur ve bu noktayı açık yapan basit bir ad ya da farklı bir kod yapısı bulamadığını belirtir. Yine de karekök kullanımının herkesin anlama çabasına değdiğine ikna olmuş değildir.
tags: [clean-code]
x-book: "Clean Code, 4. bölüm Yorumlar: Örnek (sayfa 71–74)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:12:46Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:19:39Z" }
status: stable
---

## Ders

**İkinci yorum neredeyse kesinlikle gereklidir. Karekökün döngü sınırı olarak kullanılmasının gerekçesini açıklar. Bu noktayı açık yapan ne basit bir değişken adı ne de farklı bir kod yapısı bulabildim** [sayfa 74](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-74.js).

## Kitap ne diyor?

- **Kötü bir örnek.** Martin `GeneratePrimes` modülünü kötü kodlama ve yorumlama tarzının bir örneği olsun diye yazmıştır. Bir zamanlar çoğumuzun onu "iyi belgelenmiş" sayacağını, şimdi ise küçük bir karmaşa olarak gördüğümüzü söyler. Kent Beck bu kodu birkaç düzine istekli öğrencinin önünde çok daha hoş bir biçime getirmiş, Martin örneği daha sonra kendi yazılarına uyarlamıştır (4. bölüm Yorumlar: Örnek, [sayfa 71](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-71.js)).
- **İki yorum kalır.** Yeniden düzenlenmiş `PrimeGenerator`'da yorum kullanımı belirgin biçimde kısıtlanmıştır: bütün modülde yalnızca iki yorum vardır ve ikisi de açıklayıcıdır [sayfa 72](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-72.js). Adımları `uncrossIntegersUpTo`, `crossOutMultiples` ve `putUncrossedIntegersIntoResult` gibi fonksiyon adları taşır [sayfa 73](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-73.js).
- **Birinci yorum.** Sınıfın başındaki yorum, kullanılan algoritmanın Eratosthenes Kalburu olduğunu ve nasıl işlediğini anlatır [sayfa 72](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-72.js). İlk yorumun `generatePrimes` fonksiyonunun kendisi gibi okunduğu için gereksiz olduğunu savunmak kolaydır. Yine de Martin yorumun okuyucuyu algoritmaya alıştırdığını düşünür ve onu bırakma eğilimindedir [sayfa 74](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-74.js).
- **İkinci yorum.** `determineIterationLimit` içindeki yorum şunu söyler: dizideki her katın, dizi boyutunun kareköküne eşit ya da ondan küçük bir asal çarpanı vardır; bu yüzden o kökten büyük sayıların katlarını işaretlemek gerekmez [sayfa 73](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-73.js). Martin bu yorumu neredeyse kesinlikle gerekli bulur, çünkü bu noktayı açık yapan basit bir ad ya da farklı bir kod yapısı bulamamıştır [sayfa 74](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-74.js).
- **Karekökten kuşku.** Öte yandan karekök kullanımı bir gösteriş olabilir. Martin, yinelemeyi karekökle sınırlayarak gerçekten o kadar zaman kazanıp kazanmadığını ve karekök hesabının kazandığından fazla zaman alıp alamayacağını sorar; bunun üzerinde düşünmeye değer. Karekökü yineleme sınırı olarak kullanmak Martin'in içindeki eski C ve assembly hacker'ını tatmin eder, ama herkesin onu anlamak için harcayacağı zamana ve çabaya değdiğine ikna olmuş değildir [sayfa 74](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-74.js).

## Plan yaparken

- Adlandırma ve kod yapısı denendikten sonra açıklanamayan bir gerekçe kalıyor mu? [sayfa 74](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-74.js)
- Kalan yorum okuyucuyu algoritmaya alıştırıyor mu, yoksa yalnızca kodu yeniden mi okutuyor? [sayfa 74](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-74.js)
- Martin'in karekök için sorduğu gibi, yorumla açıklanan seçim okuyucunun onu anlamak için harcayacağı zamana ve çabaya değiyor mu? [sayfa 74](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-74.js)

## Çiğnendiğini gösteren işaretler

- ◇ Adlandırma ve kod yapısı denendiği hâlde gerekçesi açıklamasız kalan bir seçim, örneğin döngü sınırının karekök olması; Martin böyle bir gerekçeyi anlatan yorumu neredeyse kesinlikle gerekli bulur [sayfa 74](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-74.js).

## Aşırıya kaçma

- Martin bu örnekte karekök sınırının kendisinden de kuşku duyar: herkesin onu anlamak için harcayacağı zamana ve çabaya değdiğine ikna olmuş değildir [sayfa 74](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-74.js).

## İlişkiler

- **dayanır:** [Önce kod kendini anlatır](explain-in-code.md) — Martin ikinci yorumu, bu noktayı açık yapan basit bir değişken adı ya da farklı bir kod yapısı bulamadığı için gerekli bulur [sayfa 74](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-74.js).
