---
type: İlke
title: Küçük dosya tercih edilir
description: Yedi projenin dosya boyutları arasında çok büyük farklar vardır. Önemli sistemler tipik olarak 200 satırlık, en çok 500 satırlık dosyalardan kurulabilir görünüyor; bu katı bir kural olmasa da çok arzu edilir görülmelidir. Küçük dosyaları anlamak genellikle büyük dosyalardan daha kolaydır.
tags: [clean-code]
x-book: "Clean Code, 5. bölüm Biçimlendirme: Dikey Biçimlendirme (sayfa 76–77); 10. bölüm Sınıflar (Jeff Langr ile birlikte): Sınıflar Küçük Olmalı! (sayfa 136)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:52:44Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-06T09:08:17Z" }
status: stable
---

## Ders

**Görünen o ki önemli sistemler, tipik olarak 200 satır uzunluğunda, üst sınırı 500 satır olan dosyalardan kurulabiliyor. Bu katı ve değişmez bir kural olmasa da çok arzu edilir görülmelidir. Küçük dosyaları anlamak genellikle büyük dosyalardan daha kolaydır** [sayfa 77](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-77.js).

## Kitap ne diyor?

- **Yedi proje.** Martin JUnit, FitNesse, testNG, Time and Money, JDepend, Ant ve Tomcat projelerinin dosya boyutlarını karşılaştırır: boyutların aralığı çok geniştir ve üslupta dikkat çekici farklar vardır. Örneğin FitNesse'te ortalama dosya boyutu 65 satır civarındadır ve dosyaların yaklaşık üçte biri 40 ile 100 satırın biraz üstü arasındadır; en büyük dosya yaklaşık 400, en küçüğü 6 satırdır. Grafik logaritmik ölçeklidir (5. bölüm Biçimlendirme: Dikey Biçimlendirme, [sayfa 76](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-76.js)). Martin dipnotta dosya uzunluğu dağılımının normal olmadığını, bu yüzden grafikteki standart sapmanın matematiksel olarak kesin olmadığını bildiğini; kesinlik değil yalnızca bir fikir edinmeye çalıştığını söyler [sayfa 76](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-76.js).
- **Küçük ve büyük dosyalar.** JUnit, FitNesse ve Time and Money görece küçük dosyalardan oluşur: hiçbiri 500 satırı aşmaz ve çoğu 200 satırdan kısadır. Tomcat ve Ant'ta ise birkaç bin satırlık dosyalar vardır ve yarıya yakını 200 satırın üstündedir. FitNesse 50.000 satıra yakın bir sistemdir [sayfa 77](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-77.js).
- **Dosya ve sınıf.** Java'da dosya boyutu sınıf boyutuyla yakından ilişkilidir [sayfa 76](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-76.js). 10. bölüme göre fonksiyonlarda boyutu fiziksel satırları sayarak ölçtük; sınıflarda başka bir ölçü kullanılır, sorumluluklar sayılır (10. bölüm Sınıflar, Jeff Langr ile birlikte: Sınıflar Küçük Olmalı!, [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js)).

## Plan yaparken

- Planlanan dosya tipik olarak 200 satır civarında ve 500 satırın altında kalıyor mu? [sayfa 77](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-77.js)
- ◇ Dosyayı büyüten şey, sınıfın sorumluluklarının artması mı? [sayfa 76](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-76.js), [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js)

## Çiğnendiğini gösteren işaretler

- ◇ Tomcat ve Ant'takiler gibi birkaç bin satırlık dosyalar; tipik 200, en çok 500 satırlık aralığın çok dışındadır [sayfa 77](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-77.js).

## Aşırıya kaçma

- 200 ve 500 satır katı ve değişmez bir kural değildir [sayfa 77](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-77.js).

## İlişkiler

- **dayanır:** [Sezgisel kurallarla düşün](../../reason-with-heuristics.md) — Dosya boyutu sınırı katı ve değişmez bir kural değil, çok arzu edilen bir hedeftir [sayfa 77](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-77.js).
