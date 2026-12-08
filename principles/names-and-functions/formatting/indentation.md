---
type: İlke
title: Girinti kapsamı gösterir
description: Kaynak dosya bir ana hat gibi kapsamlardan oluşan bir hiyerarşidir; satırlar hiyerarşideki konumlarıyla orantılı girintilenir ve programcılar kapsamları bu girintiyle görür. Martin kısa if'ler, döngüler ve fonksiyonlar için girintiyi bozup kapsamları tek satıra indirmekten kaçınır; boş gövdeli bir döngüde noktalı virgülü kendi satırına girintiler.
tags: [clean-code]
x-book: "Clean Code, 5. bölüm Biçimlendirme: Girinti (sayfa 88–89), Boş Kapsamlar (sayfa 90)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:52:44Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-06T09:08:17Z" }
status: stable
---

## Ders

**Bu kapsam hiyerarşisini görünür kılmak için kaynak kod satırlarını hiyerarşideki konumlarıyla orantılı olarak girintileriz** [sayfa 88](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-88.js).

## Kitap ne diyor?

- **Kapsam hiyerarşisi.** Kaynak dosya bir ana hatta benzeyen bir hiyerarşidir: bilgi dosyanın bütününe, dosyadaki sınıflara, sınıflardaki metotlara ve metotlardaki bloklara aittir; bu hiyerarşinin her düzeyi bir kapsamdır. Dosya düzeyindeki ifadeler, örneğin çoğu sınıf bildirimi, hiç girintilenmez; metotlar sınıfın bir düzey sağına, gerçekleştirimleri de metot bildiriminin bir düzey sağına yazılır (5. bölüm Biçimlendirme: Girinti, [sayfa 88](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-88.js)).
- **Programcılar girintiye güvenir.** Programcılar satırları solda hizalayarak hangi kapsamda olduklarını görür; bu sayede ilgisiz kapsamların üstünden hızla atlarlar ve yeni metot, değişken, hatta sınıf bildirimleri için sol kenarı tararlar. Girinti olmasaydı programlar insanlar için neredeyse okunamaz olurdu [sayfa 88](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-88.js). `FitNesseServer` sınıfının girintili hâlinin yapısını göz hızla seçer; girintisiz hâli ise yoğun bir çalışma olmadan neredeyse anlaşılmazdır [sayfa 89](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-89.js).
- **Girintiyi bozmak.** Kısa if ifadeleri, kısa while döngüleri ya da kısa fonksiyonlar için girinti kuralını bozmak bazen çekici gelir. Martin bu isteğe her yenik düştüğünde neredeyse her zaman geri dönüp girintiyi yeniden koymuştur; bu yüzden kapsamları tek satıra indirmekten kaçınır [sayfa 89](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-89.js).
- **Boş kapsamlar.** Bazen bir while ya da for ifadesinin gövdesi boştur. Martin bu yapılardan hoşlanmaz ve kaçınmaya çalışır; kaçınamadığında boş gövdenin düzgün girintilenmesini ve süslü parantezle çevrilmesini sağlar. Aynı satırda bir while döngüsünün sonunda sessizce duran bir noktalı virgülle kaç kez yanıldığını anlatamaz: o noktalı virgülü kendi satırında girintileyerek görünür kılmazsanız görmek çok zordur (Boş Kapsamlar, [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js)). ◇ Kitaptaki örnekte noktalı virgül kendi satırında girintilidir, ama süslü parantez yoktur [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js).

## Plan yaparken

- Satırların girintisi kapsam hiyerarşisini doğru gösteriyor mu? [sayfa 88](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-88.js)
- Kısa bir if, döngü ya da fonksiyon tek satıra mı sıkıştırılıyor? [sayfa 89](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-89.js)
- Boş gövdeli bir döngü varsa, gövde kendi satırında görünür mü? [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js)

## Çiğnendiğini gösteren işaretler

- Girintisiz kapsamlar; girintisiz bir dosya yoğun bir çalışma olmadan neredeyse anlaşılmazdır [sayfa 89](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-89.js).
- Tek satıra indirilmiş kısa kapsamlar; Martin bunlardan kaçınır, çünkü bu isteğe her yenik düştüğünde neredeyse her zaman geri dönüp girintiyi yeniden koymuştur [sayfa 89](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-89.js).
- Aynı satırda bir döngünün sonunda duran noktalı virgül [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js).

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Girinti olmasaydı programlar insanlar için neredeyse okunamaz olurdu [sayfa 88](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-88.js).
