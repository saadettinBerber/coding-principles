---
type: İlke
title: Testler değişimi mümkün kılar
description: Kodu esnek, bakımı kolay ve yeniden kullanılabilir tutan birim testleridir; testi olan değişiklikten korkmaz ve kötü tasarımı bile iyileştirebilir. Testler kirlendikçe kodu değiştirme yeteneği azalır; testler çürürse kod da çürür.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Testleri Temiz Tutmak, Testler -likleri Mümkün Kılar, Sonuç (sayfa 123–124, 133); 12. bölüm Ortaya Çıkış (Jeff Langr): Basit Tasarım Kuralları 2–4: Yeniden Düzenleme (sayfa 172)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T20:45:13Z" }
verified: { by: "human:aliasimcoskun", at: "2026-12-17T21:08:18Z" }
status: stable
---

## Ders

**Kodu esnek, bakımı kolay ve yeniden kullanılabilir tutan şey birim testleridir. Testler bu niteliklerin hepsini mümkün kılar, çünkü testler değişimi mümkün kılar** [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).

## Kitap ne diyor?

- **Testsiz her değişiklik olası bir hatadır.** Testi olan, kodu değiştirmekten korkmaz. Mimari ne kadar esnek, tasarım ne kadar düzgün bölümlenmiş olursa olsun, testi olmayan geliştirici fark edilmeyen hata sokma korkusuyla değişiklikten çekinir (9. bölüm Birim Testleri: Testler -likleri Mümkün Kılar, [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js)).
- **Kapsam arttıkça korku azalır.** Testler varken bu korku neredeyse tümüyle kalkar. Mimarisi parlak olmayan, tasarımı karışık ve anlaşılmaz bir kod bile neredeyse bedelsiz değiştirilebilir. Hatta o mimari ve tasarım korkusuzca iyileştirilebilir [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).
- **Temiz tasarımın anahtarı.** Üretim kodunu kapsayan otomatik bir birim testi paketi, tasarımı ve mimariyi olabildiğince temiz tutmanın anahtarıdır [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).
- **Kirli test, kirli kod.** Testler kirliyse kodu değiştirme yeteneği kısıtlanır ve kodun yapısını iyileştirme yeteneği kaybolmaya başlar. Testler ne kadar kirliyse kod da o kadar kirlenir. Sonunda testler kaybedilir ve kod çürür [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).
- **Belki üretim kodundan da önemli.** Bölümün sonucuna göre testler bir projenin sağlığı için üretim kodu kadar önemlidir, belki daha da önemlidir, çünkü üretim kodunun esnekliğini, bakılabilirliğini ve yeniden kullanılabilirliğini korur ve artırır. Testlerin çürümesine izin verilirse kod da çürür (Sonuç, [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js)).
- **Temizlik testlere dayanır.** Jeff Langr'ın yazdığı 12. bölüme göre testler olduğu anda kodu ve sınıfları temiz tutma gücü kazanılır. Her birkaç satırdan sonra durulur, tasarım zayıfladıysa temizlenir ve hiçbir şeyin bozulmadığını göstermek için testler koşturulur. Testlerin varlığı, temizliğin kodu bozacağı korkusunu ortadan kaldırır (12. bölüm Ortaya Çıkış, Jeff Langr: Basit Tasarım Kuralları 2–4: Yeniden Düzenleme, [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js)).

## Plan yaparken

- Değiştirilecek kodu kapsayan otomatik testler var mı? [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js)
- Yeniden düzenleme adımları, her birkaç satırdan sonra testlerin koşturulacağı biçimde mi? [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js)

## Çiğnendiğini gösteren işaretler

- Bozma korkusuyla değiştirilmeyen ya da temizlenmeyen kod [sayfa 123–124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).
- Testsiz yapılan değişiklik. Kitaba göre testler olmadan her değişiklik olası bir hatadır [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).
