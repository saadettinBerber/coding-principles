---
type: İlke
title: Zorunlu çağrı sırası gizlenmez
description: Zamansal bağımlılıklar çoğu zaman gereklidir, ama gizlenmemelidir; fonksiyonların argümanları çağrılma sıralarını açıkça gösterecek biçimde kurulur. Her fonksiyonun bir sonrakinin ihtiyaç duyduğu sonucu ürettiği bir zincir, fonksiyonları yanlış sırada çağırmanın makul bir yolunu bırakmaz.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Gizli Zamansal Bağımlılıklar, Keyfî Olmayın (sayfa 302–303); 15. bölüm JUnit'in İç Yapısı (sayfa 259–260)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T17:27:05Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:13:30Z" }
status: stable
---

## Ders

**Zamansal bağımlılıklar çoğu zaman gereklidir, ama bağımlılık gizlenmemelidir. Fonksiyonların argümanları, hangi sırayla çağrılmaları gerektiği açıkça görülecek biçimde kurulur** [sayfa 302](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-302.js).

## Kitap ne diyor?

- **Sırayı dayatmayan kod.** `MoogDiver` sınıfının `dive` metodu `saturateGradient()`, `reticulateSplines()` ve `diveForMoog(reason)` fonksiyonlarını sırayla çağırır. Sıra önemlidir, ama kod bu zamansal bağımlılığı dayatmaz: başka bir programcı `reticulateSplines`'ı `saturateGradient`'tan önce çağırıp bir `UnsaturatedGradientException`'a yol açabilir (17. bölüm, Genel Kurallar: Gizli Zamansal Bağımlılıklar, [sayfa 303](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-303.js)).
- **Kova zinciri.** Daha iyi çözümde `saturateGradient()` bir `gradient` döndürür, `reticulateSplines(gradient)` onu alıp `splines` döndürür, `diveForMoog(splines, reason)` da bunları kullanır. Her fonksiyon bir sonrakinin ihtiyaç duyduğu sonucu ürettiği için onları yanlış sırada çağırmanın makul bir yolu kalmaz [sayfa 303](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-303.js).
- **Alanlar dursa da argüman.** Martin örnek değişkenlerini yerinde bırakır; sınıftaki özel metotların onlara ihtiyaç duyduğunu varsayar. Yine de zamansal bağımlılığı açık kılmak için argümanların yerinde olmasını ister [sayfa 303](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-303.js).
- **Keyfî görünen argüman.** 15. bölümde Martin, `prefixIndex`'i `findCommonPrefix`'in hesapladığına dayanan gizli bir zamansal bağımlılık bulur ve bunu açığa çıkarmak için `findCommonSuffix`'e `prefixIndex`'i argüman olarak verir (15. bölüm JUnit'in İç Yapısı, [sayfa 259](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-259.js)). Sonra bundan pek memnun kalmaz: argüman sırayı kurar ama sıranın neden gerekli olduğunu açıklamaz, bu yüzden biraz keyfîdir ve başka bir programcı onu geri alabilir. Martin iki fonksiyonu eski hâline getirir; `findCommonSuffix`'in adını `findCommonPrefixAndSuffix` yapar ve onu her şeyden önce `findCommonPrefix`'i çağıracak biçimde düzenler. Bu, iki fonksiyonun zamansal doğasını öncekinden çok daha çarpıcı biçimde ortaya koyar; `findCommonPrefixAndSuffix`'in ne kadar çirkin olduğunu da gösterir, Martin onu ardından temizler [sayfa 260](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-260.js).
- **Yapının nedeni görünür olmalı.** Kodu yapılandırma biçiminin bir nedeni olmalı ve bu neden kodun yapısıyla iletilmelidir. Bir yapı keyfî görünürse başkaları onu değiştirmekte kendini serbest hisseder (Genel Kurallar: Keyfî Olmayın, [sayfa 303](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-303.js)).

## Plan yaparken

- Fonksiyonlar belli bir sırayla çağrılmak zorunda mı? Bu sıra koddan görülüyor mu? [sayfa 302](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-302.js)
- Her fonksiyon bir sonrakinin ihtiyaç duyduğu sonucu döndürecek biçimde zincirlenebilir mi? [sayfa 303](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-303.js)
- Sırayı kurmak için eklenen argüman, sıranın neden gerekli olduğunu da anlatıyor mu? [sayfa 260](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-260.js)

## Çiğnendiğini gösteren işaretler

- Belli bir sırayla çağrılması gereken ama kodun bu sırayı dayatmadığı fonksiyonlar, örneğin `MoogDiver`'ın ilk hâlindeki `saturateGradient`, `reticulateSplines` ve `diveForMoog` [sayfa 303](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-303.js).
- Yanlış sırada çağrılınca zor bir hata ayıklamaya yol açacak gizli bağımlılık [sayfa 259](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-259.js).

## Aşırıya kaçma

- Kova zinciri fonksiyonların karmaşıklığını artırır; Martin buna yakınanın haklı olduğunu kabul eder. Ama ona göre bu fazladan söz dizimi karmaşıklığı, durumun gerçek zamansal karmaşıklığını görünür kılar [sayfa 303](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-303.js).
- Yalnızca sırayı kurmak için eklenen ve gerekçesini anlatmayan bir argüman keyfî görünebilir; Martin 15. bölümde böyle bir argümanı geri alır [sayfa 260](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-260.js).
