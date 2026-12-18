---
type: İlke
title: Eşzamanlılık kodu öteki koddan ayrı tutulur
description: Eşzamanlılık tasarımı başlı başına bir değişme nedenidir, bu yüzden öteki koddan ayrılır. İş parçacıklarını yöneten kod birkaç denetimli yerde toplanır ve yalnız bu işi yapar.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): Tek Sorumluluk İlkesi (sayfa 181); Ek A Eşzamanlılık II (Brett L. Schuchert): İstemci/Sunucu Örneği: Sunucu Gözlemleri, Sonuç (sayfa 319–321)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:35:57Z" }
status: draft
---

## Ders

**Schuchert tek sorumluluk ilkesini eşzamanlılığa uygular: eşzamanlılık tasarımı başlı başına bir değişme nedenidir, bu yüzden öteki koddan ayrılmalıdır. Kitap, eşzamanlılık ayrıntılarının üretim kodunun içine karıştırılmasının yaygın olduğunu da not eder** (13. bölüm Eşzamanlılık, Brett L. Schuchert: Tek Sorumluluk İlkesi, [sayfa 181](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js)).

## Kitap ne diyor?

- **Neden ayrı?** Kitap üç gerekçe sayar: eşzamanlılık kodunun geliştirme, değişiklik ve ayar bakımından kendi yaşam döngüsü vardır; kendine özgü, çoğu zaman daha güç zorlukları vardır; yanlış yazıldığında başarısız olabileceği yolların çokluğu, çevredeki uygulama kodu eklenmeden de onu yeterince zorlaştırır [sayfa 181](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js).
- **İstemci ve sunucu örneği.** Ek A'da iş parçacığı eklenen sunucunun `process` fonksiyonu soket bağlantılarını yönetmeyi, istemciyi işlemeyi, iş parçacığı politikasını ve kapanış politikasını bir arada taşır ve farklı soyutlama düzeylerini karıştırır; bu yüzden ne kadar küçük olursa olsun yeniden bölünmelidir (Ek A Eşzamanlılık II, Brett L. Schuchert: Sunucu Gözlemleri, [sayfa 319](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-319.js)).
- **Yönetim az yerde.** Kitaba göre temiz bir eşzamanlı sistemde iş parçacıklarını yöneten kod birkaç denetimli yerde durur ve başka iş yapmaz. Sorumluluklar ayrı sınıflara bölününce iş parçacığı stratejisini değiştirmek daha az kodu etkiler ve öteki sorumluluklar çok daha kolay sınanır; örnekte iş parçacığı işi `clientScheduler`'da toplanır ve Java 5'in `Executor` çatısına geçmek yeni bir sınıf yazıp takmayı gerektirir [sayfa 320](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-320.js).
- **Tek sorumluluk ilkesinin örneği.** İstemci/Sunucu Örneği'nin sonucuna göre bütün eşzamanlılık kodunu az sayıda sınıfta toplamak tek sorumluluk ilkesinin bir uygulamasıdır ve eşzamanlı programlamada, karmaşıklığı yüzünden, özellikle önemlidir (İstemci/Sunucu Örneği: Sonuç, [sayfa 321](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-321.js)).

## Plan yaparken

- İş parçacığı yönetimi tek bir sınıfta ya da birkaç iyi denetlenen yerde mi toplanıyor? [sayfa 320](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-320.js)
- İş mantığı, iş parçacıklarından habersiz biçimde ayrı sınanabiliyor mu? [sayfa 320](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-320.js)

## Çiğnendiğini gösteren işaretler

- Eşzamanlılık ayrıntılarının doğrudan öteki üretim kodunun içine gömülmesi [sayfa 181](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js).
- Bağlantı yönetimi, istek işleme, iş parçacığı politikası ve kapanışı tek bir fonksiyonda taşıyan sunucu kodu [sayfa 319](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-319.js).

## İlişkiler

- **dayanır:** [Sınıfın değişmek için tek bir nedeni olmalıdır](../../classes/small-classes/single-responsibility.md) — Kitap eşzamanlılık kodunu ayırmayı tek sorumluluk ilkesiyle gerekçelendirir: eşzamanlılık tasarımı kendi başına bir değişme nedenidir [sayfa 181](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-181.js).
