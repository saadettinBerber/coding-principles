---
type: İlke
title: İki ve üç argümanın bedeli vardır
description: İki argümanlı fonksiyon tek argümanlıdan zor, üç argümanlı fonksiyon ikiden belirgin biçimde zor anlaşılır; sıra, duraksama ve görmezden gelme sorunları büyür. İkili fonksiyonlar kötü değildir, ama bedelleri vardır ve imkân varsa tek argümanlı biçime çevrilmelidir; üçlü yazmadan önce çok dikkatli düşünülür.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: İkili Fonksiyonlar, Üçlüler (sayfa 42); 10. bölüm Sınıflar (Jeff Langr ile birlikte): Bütünlük, Bütünlüğü Korumak Çok Sayıda Küçük Sınıf Doğurur (sayfa 140–141)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T13:21:11Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T17:14:43Z" }
status: stable
---

## Ders

**İki argümanlı bir fonksiyon, tek argümanlı bir fonksiyondan daha zor anlaşılır** [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js). **Üç argümanlı fonksiyonlar ikililerden belirgin biçimde daha zor anlaşılır; Martin üçlü bir fonksiyon yazmadan önce çok dikkatli düşünmeyi önerir** [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js).

## Kitap ne diyor?

- **Görmezden gelinen argüman.** `writeField(name)`, `writeField(outputStream, name)`'den kolay anlaşılır. İkisinin de anlamı açıktır, ama ilki göze takılmadan anlamını bırakır; ikincisi ilk parametreyi görmezden gelmeyi öğrenene kadar kısa bir duraksama ister. Bu da sonunda sorun çıkarır, çünkü kodun hiçbir parçası görmezden gelinmemelidir: hatalar görmezden gelinen yerlerde saklanır (3. bölüm, İkili Fonksiyonlar, [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js)).
- **Sırası olan iki argüman.** İki argümanın uygun olduğu zamanlar da vardır: `new Point(0,0)` son derece makuldür, çünkü bu iki argüman tek bir değerin sıralı bileşenleridir. `outputStream` ile `name` arasında ise ne doğal bir bütünlük ne de doğal bir sıra vardır [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js).
- **Tanıdık ikililer bile.** `assertEquals(expected, actual)` gibi açık ikili fonksiyonlar bile sorunludur. İki argümanın doğal bir sırası yoktur; `expected, actual` sırası, öğrenilmesi pratik isteyen bir gelenektir [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js).
- **Tekliye çevirmek.** İkililer kötü değildir ve mutlaka yazılacaktır. Ama bir bedelleri olduğu bilinmeli ve onları tek argümanlı biçime çevirecek araçlardan yararlanılmalıdır. `writeField` metodu `outputStream`'in üyesi yapılabilir, `outputStream` sınıfın alanı yapılabilir ya da `outputStream`'i kurucusunda alan `FieldWriter` gibi yeni bir sınıf çıkarılabilir [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js). Martin kitabın dipnotunda bunu yeni yaptığını anlatır: `outputStream`'i sınıfın alanı yapmış, bütün `writeField` çağrılarını tek argümanlı biçime çevirmiş, sonuç çok daha temiz olmuştur [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js).
- **Üçlüler.** Sıra, duraksama ve görmezden gelme sorunları iki katından fazla artar. `assertEquals(message, expected, actual)`'da `message` kolayca beklenen değer sanılır; Martin onu her gördüğünde duraksadığını ve sonunda mesajı görmezden gelmeyi öğrendiğini söyler (Üçlüler, [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js)).

## Plan yaparken

- İki argüman tek bir değerin sıralı bileşenleri mi, yoksa aralarında doğal bir bağ ve sıra yok mu? [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js)
- İkili fonksiyon, argümanlardan birinin sınıfına taşınarak, argüman sınıf alanı yapılarak ya da yeni bir sınıf çıkarılarak tek argümanlı yapılabilir mi? [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js)
- Üçlü fonksiyon yazmadan önce argümanların sırası okuyucuyu duraksatıyor mu? [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js)

## Çiğnendiğini gösteren işaretler

- Okuyucunun görmezden gelmeyi öğrendiği bir argüman, örneğin `writeField(outputStream, name)`'deki `outputStream` [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js).
- Doğal sırası olmayan ve kolayca yer değiştirilen argümanlar: `assertEquals(expected, actual)` [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js).

## Aşırıya kaçma

- `new Point(0,0)` gibi tek bir değerin sıralı bileşenlerini alan iki argüman son derece makuldür [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js). `assertEquals(1.0, amount, .001)` üçlüsü de duraksatır, ama bu duraksama kayan noktalı sayıların eşitliğinin göreli olduğunu hatırlattığı için değer [sayfa 42](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-42.js).
- Argümanı sınıf alanına çevirmenin bir bedeli vardır. 10. bölüme göre fonksiyonları küçük, parametre listelerini kısa tutma stratejisi bazen yalnız metotların bir kısmının kullandığı sınıf alanlarının çoğalmasına yol açar (10. bölüm Sınıflar, Jeff Langr ile birlikte, Bütünlük, [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js)). Bu alanlar yalnızca birkaç fonksiyonun onları paylaşabilmesi için vardır ve sınıf bütünlüğünü kaybeder [sayfa 141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js). Kitabın çözümü sınıfı bölmektir: bazı değişkenleri paylaşmak isteyen birkaç fonksiyon kendi başına bir sınıftır (Bütünlüğü Korumak Çok Sayıda Küçük Sınıf Doğurur, [sayfa 141](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-141.js)).
