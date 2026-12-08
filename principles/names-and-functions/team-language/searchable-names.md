---
type: İlke
title: Ad aranıp bulunabilir
description: Tek harfli adlar ve koda gömülü sayılar metinde kolay bulunmaz; kodun birçok yerinde kullanılan bir değişken ya da sabit aranınca bulunabilir bir ad alır.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger): Aranabilir İsimler Kullanın (sayfa 22–23)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T12:31:36Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T14:46:11Z" }
status: stable
---

## Ders

**Kodun birçok yerinde kullanılan bir değişken ya da sabite aranınca bulunabilir bir ad vermek zorunludur** [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js). Aranabilirlik bakımından uzun ad kısa addan, aranabilir her ad da koddaki bir sabitten üstündür [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js).

## Kitap ne diyor?

- **Tek harf ve sayı bulunmaz.** Tek harfli adlar ve sayısal sabitler metnin içinde kolay bulunmaz (2. bölüm, Aranabilir İsimler Kullanın, [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js)).
- **`MAX_CLASSES_PER_STUDENT` ile `7`.** İlki kolayca aranır. `7` ise dosya adlarında, başka sabit tanımlarında ve farklı amaçla kullanıldığı ifadelerde de çıkabilir. Sabit uzun bir sayıysa ve biri onu yanlış kopyaladıysa durum daha da kötüdür: ortaya çıkan hata, programcının aramasından da kaçar [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js).
- **Aranacak değişkene `e` denmez.** Aranması gerekebilecek bir değişken için `e` kötü bir seçimdir: İngilizcenin en sık harfidir ve büyük olasılıkla her metinde geçer [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js).
- **Uzunluk kapsama göre.** Ottinger'ın kişisel tercihi, tek harfli adların yalnızca kısa metotların içindeki yerel değişkenlerde kullanılmasıdır. Adın uzunluğu kapsamına karşılık gelmelidir [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js).
- **Uzayan fonksiyon, kolaylaşan arama.** Kitabın örneğinde `s += (t[j]*4)/5` yerine `realDaysPerIdealDay`, `WORK_DAYS_PER_WEEK` ve `realTaskWeeks` gibi adlar kullanılır. Fonksiyon uzar, ama `WORK_DAYS_PER_WEEK` adını bulmak, `5`'in geçtiği bütün yerleri bulup yalnız istenen anlamdakileri ayıklamaktan çok daha kolaydır. Kitap, örnekteki `sum` adının pek yararlı olmadığını ama en azından aranabilir olduğunu da belirtir [sayfa 23](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-23.js).

## Plan yaparken

- Bu değişken ya da sabit kodun birçok yerinde kullanılacak mı? Öyleyse adı aranınca yalnız bu anlamla mı bulunuyor? [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js)
- Tek harfli ad, kısa bir metodun yerel değişkeni dışında bir yerde mi kullanılıyor? [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js)

## Çiğnendiğini gösteren işaretler

- Kodun birçok yerinde aynı anlamı taşıyan ve adı olmayan bir sayı (`7`, `5`) [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js), [sayfa 23](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-23.js).
- Kısa bir metodun yerel değişkeni olmadığı hâlde tek harfli bir ad (`e`) [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js).

## Aşırıya kaçma

- Ottinger'ın kişisel tercihine göre tek harfli adlar yalnız kısa metotların içindeki yerel değişkenlerde kullanılabilir [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js).

## İlişkiler

- **dayanır:** [Uzun ama açık ad, kısa bilmeceden iyidir](../names-carry-intent/long-clear-names.md) — Aramada uzun ad kısa addan üstündür ve Ottinger adın uzunluğunu kapsamına bağlar [sayfa 22](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-22.js). Kapsam kuralının kendisi 17. bölümde, Geniş Kapsamlar için Uzun İsimler Kullanın başlığındadır [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js).
