---
type: İlke
title: Sistemin her yanına dokunan kaygılar da modüler tutulur
description: Kalıcılık, güvenlik, işlem gibi kaygılar alan nesnelerinin doğal sınırlarını kesme eğilimindedir; pratikte aynı kod birçok nesneye yayılır. Görünüme yönelik programlama, görünüm denen modüler yapılarla bu kaygıların modülerliğini geri kazandırır ve davranışı hedef koda müdahale etmeden ekler.
tags: [clean-code]
x-book: "Clean Code, 11. bölüm Sistemler (Kevin Dean Wampler): Çapraz Kesim Kaygıları (sayfa 160–161)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:25:12Z" }
status: draft
---

## Ders

**Wampler, kalıcılık gibi kaygıların bir alanın nesneleri arasındaki doğal sınırları dikine kesmeye yatkın olduğunu söyler. Kalıcılık stratejisi kâğıt üzerinde tek bir modül gibi düşünülebilse de, uygulamada aynı kod birçok nesnenin içine dağılır; kitap bu tür kaygılara "çapraz kesim kaygıları" adını verir** (11. bölüm Sistemler, Kevin Dean Wampler: Çapraz Kesim Kaygıları, [sayfa 160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)).

## Kitap ne diyor?

- **Ortak strateji.** Bütün nesneler genellikle aşağı yukarı aynı stratejiyle kalıcı kılınmak istenir; kitap örnek olarak belli bir veritabanı yönetim sistemini, tablo ve sütun ad kurallarını ve tutarlı işlem anlamını sayar [sayfa 160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js).
- **İki modüler alan, ince taneli kesişim.** Kalıcılık çatısı da alan mantığı da kendi başına modüler olabilir; kitaba göre sorun, bu iki alanın ince taneli biçimde kesişmesidir [sayfa 160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js).
- **Görünümler.** Kitaba göre EJB mimarisi bu konuda görünüme yönelik programlamayı "öngörmüştü". Bu yaklaşımda bir kaygı, görünüm adı verilen modüler bir yapıda toplanır; görünüm, o kaygı için sistemin hangi noktalarında davranışın aynı biçimde değiştirilmesi gerektiğini kısa bir bildirimle ya da programla tarif eder [sayfa 160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js). Kalıcılık örneğinde hangi nesnelerin kalıcı olacağı bildirilir ve iş kalıcılık çatısına bırakılır; davranış değişiklikleri hedef kaynak kod elle düzenlenmeden uygulanır [sayfa 161](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-161.js).

## Plan yaparken

- Kalıcılık, güvenlik ya da işlem gibi bir kaygı birçok sınıfa aynı kodu kopyalayarak mı ekleniyor, yoksa görünüm gibi modüler bir yapıyla bildirimsel olarak mı belirtiliyor? [sayfa 160–161](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)

## Çiğnendiğini gösteren işaretler

- Aynı kalıcılık ya da işlem kodunun birçok alan nesnesine yayılması [sayfa 160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js).
