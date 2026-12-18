---
type: İlke
title: Başarısızlık deseni sorunu gösterebilir
description: Bazen bir sorun, test durumlarının başarısız olma desenine bakarak teşhis edilebilir; eksiksiz ve makul sıralanmış test durumları bu desenleri açığa çıkarır.
tags: [clean-code]
x-book: "Clean Code, 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın (sayfa 269); 17. bölüm Kokular ve Sezgisel Kurallar, Testler: Başarısızlık Desenleri Aydınlatıcıdır (sayfa 314)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:37:40Z" }
status: draft
---

## Ders

**Hangi test durumlarının nasıl başarısız olduğuna bakmak bazen sorunu teşhis ettirir; kitap bunu test durumlarını eksiksiz tutmanın bir gerekçesi sayar, çünkü eksiksiz ve makul sıralı durumlar desenleri ortaya çıkarır** (17. bölüm Kokular ve Sezgisel Kurallar, Testler: Başarısızlık Desenleri Aydınlatıcıdır, [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js)).

## Kitap ne diyor?

- **Örnek desenler.** Girdisi beş karakterden uzun bütün testlerin ya da ikinci argümana negatif sayı geçen bütün testlerin başarısız olması böyle bir desendir. Bazen test raporundaki kırmızı ve yeşil deseni bile çözümü buldurur [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js).
- **SerialDate'te.** Hangi test durumlarının yorum satırına alındığına bakınca, en yakın gün gelecekteyse algoritmanın başarısız olduğu görülür; Martin bunun bir tür sınır koşulu hatası olduğunu söyler (16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın, [sayfa 269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-269.js)).

## Plan yaparken

- Test durumları bir desen gösterecek kadar eksiksiz ve makul bir sırada mı? [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js)

## Çiğnendiğini gösteren işaretler

- ◇ Hangi durumların neden başarısız olduğu okunamayan, eksik ya da gelişigüzel dizilmiş test durumları. Kitap eksiksiz ve makul sıralı test durumlarının desenleri açığa çıkardığını söyler [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js).
