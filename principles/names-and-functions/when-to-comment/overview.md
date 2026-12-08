---
type: Konu
title: Yorum ne zaman yerini hak eder?
description: Yorumlar olsa olsa zorunlu bir kötülüktür; doğru kullanımları, kendimizi kodla ifade etmedeki başarısızlığımızı telafi etmektir. Önce kod kendini anlatır; bazı yorumlar yine de kapladıkları yeri hak eder ve bir gerekçe iyi adlandırmadan sonra da yorum isteyebilir.
tags: [clean-code]
x-book: "Clean Code, 4. bölüm Yorumlar (sayfa 53–59, 67, 71–74); 10. bölüm Sınıflar (Jeff Langr ile birlikte) (sayfa 146); 12. bölüm Ortaya Çıkış (Jeff Langr) (sayfa 176); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 268, 270, 279, 283); 17. bölüm Kokular ve Sezgisel Kurallar, Yorumlar (sayfa 286) ve Genel Kurallar (sayfa 296–297)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:12:46Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:19:39Z" }
status: stable
---

## Soru

**Yorum ne zaman gerekli, ne zaman kod yeterli?**

## Ders

**Doğru yere konmuş bir yorum kadar yardımcı olabilecek bir şey yoktur. Yalan ve yanlış bilgi yayan eski, özensiz bir yorum kadar zararlı olabilecek bir şey de yoktur** [sayfa 53](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-53.js). Martin'e göre yorumlar olsa olsa zorunlu bir kötülüktür [sayfa 53](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-53.js). Yorumların doğru kullanımı, kendimizi kodla ifade etmedeki başarısızlığımızı telafi etmektir; Martin'e göre yorumlar her zaman birer başarısızlıktır. Onlara ihtiyaç duyarız, çünkü kendimizi onlar olmadan nasıl ifade edeceğimizi her zaman bulamayız; ama kullanımları kutlanacak bir şey değildir. Kendinizi kodla her ifade ettiğinizde kendinizi kutlamalı, her yorum yazdığınızda yüzünüzü buruşturup ifade yeteneğinizdeki başarısızlığı hissetmelisiniz [sayfa 54](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-54.js).

Gerçek yalnızca tek bir yerde bulunabilir: kodda. Bu yüzden yorumlar zaman zaman gerekli olsa da Martin onları en aza indirmek için önemli bir çaba harcar [sayfa 54](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-54.js). Yorum yazmak zorunda kaldığınızda iyice düşünün ve durumu tersine çevirip kendinizi kodla ifade etmenin bir yolu olup olmadığına bakın [sayfa 54](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-54.js).

◇ Konunun ana kaynağı 4. bölümün girişi, İyi Yorumlar başlığı ve bölüm sonundaki Örnek'tir; 10., 12., 16. ve 17. bölümler uygulama ve sınır ekler. Bu konu yorumun ne zaman yerini hak ettiğini anlatır; zararlı yorum türleri, gereksiz yorumlar ve yoruma alınmış kod Yalan söyleyen yorumlar konusundadır.

## İlkeler

1. [Önce kod kendini anlatır](explain-in-code.md): Yorum kötü kodu telafi etmez; çoğu durumda yorumla aynı şeyi söyleyen bir fonksiyon yeter; bazı yorumların yerini açıklayıcı değişkenler de alabilir.
2. [Bazı yorumlar kapladıkları yeri hak eder](good-comments.md): Yasal, bilgilendirici, niyet açıklayan, netleştiren, uyaran, TODO ve önem belirten yorumlar ile herkese açık API'lerde Javadoc; türlerin çoğu için kitap bir çekince de verir.
3. [Gerekçe, iyi adlandırmadan sonra da yorum isteyebilir](rationale-after-naming.md): Asal sayı örneğinde karekök sınırının gerekçesini anlatan yorum, bu noktayı açık yapan bir ad ya da kod yapısı bulunamadığı için kalır.

## ◇ Kitabın söylemedikleri

- Kitap, kodla anlatılamayan bir gerekçenin sürüm denetimindeki değişiklik iletisinde tutulmasını adıyla anmaz. 17. bölüme göre bir yorum, kaynak kod denetim sistemi ya da sorun takip sistemi gibi başka bir sistemde daha iyi tutulacak bilgiyi taşımamalıdır; yorumlar kod ve tasarım hakkındaki teknik notlara ayrılmalıdır (17. bölüm, Yorumlar: Uygunsuz Bilgi, [sayfa 286](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-286.js)).

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Martin asal sayı örneğindeki ilk yorumu, okuyucuyu algoritmaya alıştırdığını düşündüğü için bırakma eğilimindedir [sayfa 74](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-74.js).
