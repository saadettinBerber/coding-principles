---
type: İlke
title: Yalnız arkadaşlarla konuşulur
description: Demeter yasasına göre bir modül, üzerinde işlem yaptığı nesnelerin iç yapısını bilmemelidir. Bir metot yalnız kendi sınıfının metotlarını ve kendi kurduğu, argüman olarak aldığı ya da sınıfın örnek değişkeninde tutulan nesnelerin metotlarını çağırmalı; bunların döndürdüğü nesnelerin metotlarını çağırmamalıdır. Yasa nesneler içindir, veri yapıları için değil.
tags: [clean-code]
x-book: "Clean Code, 6. bölüm Nesneler ve Veri Yapıları: Demeter Yasası, Tren Kazaları (sayfa 97–99)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:07:43Z" }
status: draft
---

## Ders

**Kitap Demeter yasasını iyi bilinen bir sezgisel kural olarak verir: modül, işlediği nesnelerin içini bilmemelidir. Nesneler zaten verilerini saklayıp işlemlerini sunduğuna göre, iç yapılarını erişimciler aracılığıyla dışarı göstermeleri bu gizlemeyi bozar** (6. bölüm Nesneler ve Veri Yapıları: Demeter Yasası, [sayfa 97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js)).

## Kitap ne diyor?

- **Kimlerle konuşulur?** Daha kesin söylenirse, `C` sınıfının `f` metodu yalnız şunların metotlarını çağırmalıdır: `C`'nin kendisi, `f`'nin kurduğu nesneler, `f`'ye argüman olarak verilen nesneler ve `C`'nin örnek değişkenlerinde tutulan nesneler. Bunların döndürdüğü nesnelerin metotları çağrılmamalıdır; kısaca "yabancılarla değil, arkadaşlarla konuş" [sayfa 97–98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js).
- **Fonksiyon çok şey bilir.** Apache çatısından alınan bir örnekte modül, `ctxt`'nin seçenekleri, seçeneklerin bir geçici çalışma dizinini, dizinin de mutlak bir yolu olduğunu bilir. Martin'e göre tek bir fonksiyon için bu kadarını bilmek fazladır (Tren Kazaları, [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js)).
- **Erişimciler meseleyi bulandırır.** Aynı kod public alanlarla yazılsaydı muhtemelen Demeter ihlalini sorgulamazdık. Veri yapıları yalnız public değişkenlerle, nesneler yalnız private değişken ve public fonksiyonlarla yazılsaydı konu çok daha az karışık olurdu; ama bean gibi bazı çatılar ve standartlar basit veri yapılarına bile erişimci ister [sayfa 98–99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js).

## Plan yaparken

- Yeni bir metot, argümanlarının ya da alanlarının döndürdüğü nesnelerin üzerinde de metot çağırıyor mu? [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js)
- Zincirdeki ara türler davranışı olan nesneler mi, yoksa davranışsız veri yapıları mı? [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js)

## Çiğnendiğini gösteren işaretler

- Birbirine bağlı birkaç nesnenin iç yapısını bilen, aralarında nasıl dolaşılacağını bilen tek bir fonksiyon [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js).

## Aşırıya kaçma

- Yasa nesneler içindir. Zincirdeki türler davranışı olmayan sıradan veri yapılarıysa iç yapılarını doğal olarak açığa koyarlar ve Demeter yasası uygulanmaz [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js).

## İlişkiler

- **dayanır:** [Nesne ile veri yapısı neredeyse birbirinin karşıtıdır](../objects-and-data-structures/data-object-anti-symmetry.md) — Kodun Demeter ihlali olup olmadığı, zincirdeki türlerin nesne mi veri yapısı mı olduğuna bağlıdır [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js).
