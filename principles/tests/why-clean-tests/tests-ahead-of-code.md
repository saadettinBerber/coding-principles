---
type: İlke
title: Test, üretim kodunun birkaç saniye önünden gider
description: Test güdümlü geliştirmenin üç yasası testle üretim kodunu belki otuz saniyelik bir döngüde birlikte yazdırır; başarısız bir test olmadan üretim kodu yazılmaz, test başarısız olmaya, kod da o testi geçirmeye yetecek kadar yazılır.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Test Güdümlü Geliştirmenin Üç Yasası (sayfa 122–123); F.I.R.S.T., Zamanında (sayfa 133)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T20:45:13Z" }
verified: { by: "human:aliasimcoskun", at: "2026-12-17T21:08:18Z" }
status: stable
---

## Ders

**Test güdümlü geliştirmenin üç yasası testle üretim kodunu belki otuz saniyelik bir döngüde birlikte yazdırır. Testler üretim kodunun yalnız birkaç saniye önündedir** [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).

## Kitap ne diyor?

- **Önce test, buzdağının görünen kısmıdır.** Herkes test güdümlü geliştirmenin üretim kodundan önce birim testi yazmayı istediğini bilir. Ama bu kural buzdağının yalnız görünen kısmıdır (9. bölüm Birim Testleri: Test Güdümlü Geliştirmenin Üç Yasası, [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js)).
- **Üç yasa.** Önce başarısız bir birim testi gelir, o olmadan üretim kodu yazılmaz. Test yalnız başarısız olacak kadar yazılır, derlenmemek de başarısızlık sayılır. Üretim kodu da yalnız o testi geçirecek kadar yazılır [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js).
- **Hacim bir yönetim sorunu olabilir.** Böyle çalışınca her gün düzinelerce, her ay yüzlerce, her yıl binlerce test yazılır ve testler üretim kodunun neredeyse tamamını kapsar. Boyutça üretim koduyla yarışabilen bu testlerin hacmi bile göz korkutucu bir yönetim sorunu yaratabilir [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).

## Plan yaparken

- Her üretim kodu değişikliği önce başarısız olan bir testle mi başlıyor? [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js)
- Adımlar, testle onu geçiren kodun birlikte yazılabileceği kadar küçük mü? [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js)
- Planlanan testler, bakımı gereken kod olarak hesaba katılıyor mu? Kitaba göre testler üretim koduyla birlikte değişmek zorundadır ve bakım maliyetleri büyüyebilir [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js). ◇ Bunu plana koymak bizim çıkarımımızdır.

## Çiğnendiğini gösteren işaretler

- Kendisi için önce başarısız bir test yazılmamış üretim kodu [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js).
- Başarısız testi geçirmeye yetenden fazla yazılmış üretim kodu [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js).
- Üretim kodundan sonra yazılan testler. Kitaba göre testler sonra yazılırsa üretim kodunun test edilmesi zor bulunabilir, kod test edilebilir tasarlanmayabilir (9. bölüm Birim Testleri: F.I.R.S.T., Zamanında, [sayfa 133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-133.js)).
