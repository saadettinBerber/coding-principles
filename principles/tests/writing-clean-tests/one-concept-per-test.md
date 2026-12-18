---
type: İlke
title: Her test tek bir kavramı sınar
description: Birbiriyle ilgisiz şeyleri art arda sınayan uzun test, okuyucuyu her bölümün neyi sınadığını çözmeye zorlar ve aradaki genel kuralı gizler; kural görününce eksik bir test de ortaya çıkar. Her test fonksiyonu tek bir kavram sınar, kavram başına assert sayısı en aza indirilir.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Test Başına Tek Kavram (sayfa 131–132)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:10:49Z" }
status: draft
---

## Ders

**Belki daha iyi bir kural, her test fonksiyonunda tek bir kavramı sınamaktır** [sayfa 131](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-131.js). Sorun birden fazla assert değil, birden fazla kavramdır. Muhtemelen en iyi kural, kavram başına assert sayısını en aza indirmek ve her test fonksiyonunda yalnız tek bir kavramı sınamaktır [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).

## Kitap ne diyor?

- **Karışık test.** Birbiriyle ilgisiz şeyleri sırayla sınayan uzun test fonksiyonları istenmez. Kitabın örneğinde `addMonths()` için "çeşitli testler" diye yorumlanmış tek bir `testAddMonths` fonksiyonu üç bağımsız şeyi sınar ve üç teste bölünmelidir. Hepsini bir arada tutmak, okuyucuyu her bölümün neden orada olduğunu ve neyi sınadığını çözmeye zorlar (9. bölüm Birim Testleri: Test Başına Tek Kavram, [sayfa 131](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-131.js)).
- **Senaryo olarak yazmak.** Martin üç testi given-when-then biçiminde yazar. Örneğin 31 gün çeken bir ayın son günüyken bir ay eklenir ve yeni ay 30 gün çekiyorsa, tarih 31 değil 30 olmalıdır [sayfa 131–132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-131.js).
- **Gizli kural, eksik test.** Senaryolar yan yana gelince aradaki genel kural görünür: ay artırılınca gün, yeni ayın son gününü aşamaz. Bu kural, yazılmamış bir durumu da gösterir: 28 Şubat'a bir ay eklenince 28 Mart çıkmalıdır [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).

## Plan yaparken

- Her test fonksiyonu tek bir kavramı mı sınıyor? [sayfa 131](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-131.js)
- Testler senaryo olarak yan yana yazıldığında aralarındaki genel kural ve eksik durum görünüyor mu? [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js)

## Çiğnendiğini gösteren işaretler

- "Çeşitli testler" gibi bir yorumla tanıtılan, birbirinden bağımsız şeyleri art arda sınayan uzun test fonksiyonu [sayfa 131](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-131.js).
- Her bölümünün neden orada olduğunu ve neyi sınadığını okuyucunun çözmesi gereken test [sayfa 131](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-131.js).
