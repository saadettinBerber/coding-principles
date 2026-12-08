---
type: İlke
title: Boş satır ayırır, sıkı satır bağlar
description: Her satır grubu tam bir düşünceyi anlatır ve düşünceler birbirinden boş satırlarla ayrılmalıdır; her boş satır yeni ve ayrı bir kavramın görsel ipucudur. Açıklık kavramları ayırıyorsa dikey yoğunluk yakın ilişkiyi gösterir; sıkı ilişkili kod satırları dikey olarak yoğun görünmelidir.
tags: [clean-code]
x-book: "Clean Code, 5. bölüm Biçimlendirme: Kavramlar Arasında Dikey Açıklık (sayfa 78–79), Dikey Yoğunluk (sayfa 79–80)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:52:44Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-06T09:08:17Z" }
status: stable
---

## Ders

**Açıklık kavramları ayırıyorsa, dikey yoğunluk yakın ilişkiyi gösterir. Bu yüzden sıkı ilişkili kod satırları dikey olarak yoğun görünmelidir** [sayfa 79](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-79.js).

## Kitap ne diyor?

- **Boş satır.** Neredeyse bütün kod soldan sağa ve yukarıdan aşağı okunur. Her satır bir ifadeyi ya da bir yan cümleyi, her satır grubu tam bir düşünceyi anlatır; bu düşünceler birbirinden boş satırlarla ayrılmalıdır. Her boş satır yeni ve ayrı bir kavramı gösteren görsel bir ipucudur; listeyi tararken gözünüz boş satırdan sonraki ilk satıra çekilir (5. bölüm Biçimlendirme: Kavramlar Arasında Dikey Açıklık, [sayfa 78](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-78.js)).
- **`BoldWidget`.** Paket bildirimi, importlar ve fonksiyonlar boş satırlarla ayrılır; boş satırlar kaldırılınca kodun okunurluğu dikkat çekici biçimde bulanıklaşır [sayfa 78](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-78.js). Gözlerinizin odağını kaçırdığınızda etki daha da belirginleşir; iki liste arasındaki fark yalnızca biraz dikey açıklıktır [sayfa 79](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-79.js).
- **Dikey yoğunluk.** `ReporterConfig` örneğinde yararsız yorumlar iki örnek değişkeni arasındaki yakın ilişkiyi bozar. Yorumsuz hâlini okumak çok daha kolaydır: Martin'e göre, en azından onun için, bir bakışa sığar; başını ya da gözlerini pek oynatmadan bunun iki değişkeni ve bir metodu olan bir sınıf olduğunu görür (Dikey Yoğunluk, [sayfa 79](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-79.js)).

## Plan yaparken

- Her düşünce, yani birbirine ait satır grubu, öbürlerinden boş satırla ayrılıyor mu? [sayfa 78](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-78.js)
- Sıkı ilişkili satırların arasına yararsız yorumlar girip ilişkiyi bozuyor mu? [sayfa 79](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-79.js)

## Çiğnendiğini gösteren işaretler

- Paket bildirimi, importlar ve fonksiyonlar arasında boş satır olmadan art arda yazılmış kod [sayfa 78](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-78.js).
- Birbirine bağlı iki değişkeni ayıran yararsız yorumlar [sayfa 79](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-79.js).

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Her boş satır, okuyucuya yeni ve ayrı bir kavramı gösteren görsel bir ipucudur [sayfa 78](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-78.js).
