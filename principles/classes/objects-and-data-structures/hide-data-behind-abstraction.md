---
type: İlke
title: Veri, değişken başına getter ve setter ile değil soyut bir arayüzle gizlenir
description: Gerçekleştirimi gizlemek, değişkenlerin önüne bir fonksiyon katmanı koymaktan ibaret değildir; sınıf, kullanıcısının verinin nasıl saklandığını bilmeden özünü işleyebileceği soyut bir arayüz sunar. En kötü seçenek, düşünmeden getter ve setter eklemektir.
tags: [clean-code]
x-book: "Clean Code, 6. bölüm Nesneler ve Veri Yapıları: giriş, Veri Soyutlama, Veri/Nesne Karşı Simetrisi (sayfa 93–95, 97); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Çok Fazla Bilgi (sayfa 291–292)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:05:38Z" }
status: draft
---

## Ders

**Martin'e göre gerçekleştirimi gizlemek yalnızca değişkenlerin önüne bir fonksiyon katmanı eklemekten ibaret değildir; bir soyutlama işidir. Sınıf değişkenlerini getter ve setter'larla öylece dışarı itmez; kullanıcısına, verinin nasıl saklandığını bilmeden özünü işleyebileceği soyut arayüzler sunar** (6. bölüm Nesneler ve Veri Yapıları: Veri Soyutlama, [sayfa 94](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-94.js)).

## Kitap ne diyor?

- **Private olmanın nedeni.** Değişkenler, kimse onlara bağımlı olmasın ve türleri ya da gerçekleştirimleri serbestçe değiştirilebilsin diye private tutulur. Martin, buna rağmen pek çok programcının nesnelerine otomatik olarak getter ve setter ekleyip private değişkenleri public gibi açmasını sorgular (6. bölüm Nesneler ve Veri Yapıları: giriş, [sayfa 93](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-93.js)).
- **Nokta örneği.** Soyut `Point` arayüzünden noktanın dik mi kutupsal koordinatlarla mı tutulduğu anlaşılamaz; arayüz yine açıkça bir veri yapısını temsil eder, ama ondan fazlasını da yapar: koordinatların tek tek okunmasına, birlikte ve atomik olarak ayarlanmasına izin veren bir erişim politikası koyar. Somut `Point` ise gerçekleştirimini açığa vurur; değişkenleri private olsa ve her birine bir getter ile setter yazılsa bile durum değişmez (Veri Soyutlama, [sayfa 94](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-94.js)).
- **Yakıt örneği.** Yakıt seviyesini somut değerlerle veren araç arayüzü büyük olasılıkla yalnız değişken erişimcilerinden ibarettir; kalan yakıtı yüzde olarak veren soyut arayüzde ise verinin biçimi hakkında hiçbir ipucu yoktur. Martin ikinci seçeneği tercih eder ve bunun yalnız arayüzlerle ya da getter ve setter'larla sağlanamayacağını, verinin en iyi nasıl temsil edileceği üzerine ciddi biçimde düşünmek gerektiğini ekler [sayfa 94–95](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-94.js).
- **Küçük arayüz.** İyi tanımlanmış modüllerin arayüzü küçüktür ve azla çok iş yaptırır; geniş ve derin arayüzler bağımlılığı artırır. Kitap veriyi, yardımcı fonksiyonları, sabitleri ve geçici değişkenleri gizlemeyi ve arayüzü sıkı ve küçük tutmayı ister (17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Çok Fazla Bilgi, [sayfa 291–292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-291.js)).

## Plan yaparken

- Yeni sınıf her değişkenine bir getter ve setter mı ekliyor, yoksa verinin özünü soyut bir arayüzle mi sunuyor? [sayfa 94–95](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-94.js)
- Sınıfın arayüzü olabildiğince az şey açığa çıkarıyor mu? [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js)

## Çiğnendiğini gösteren işaretler

- Düşünmeden eklenmiş getter ve setter'lar; kitaba göre en kötü seçenek budur [sayfa 95](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-95.js).
- Basit bir iş için çok sayıda çağrı gerektiren geniş ve derin arayüz [sayfa 291](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-291.js).

## Aşırıya kaçma

- Her tür bir nesne olmak zorunda değildir. Martin, her şeyin nesne olduğu düşüncesini olgun programcıların inanmadığı bir efsane sayar; bazen istenen, prosedürlerin işlediği basit veri yapılarıdır (Veri/Nesne Karşı Simetrisi, [sayfa 97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js)). Bkz. [Nesne ile veri yapısı neredeyse birbirinin karşıtıdır](data-object-anti-symmetry.md).
