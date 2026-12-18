---
type: İlke
title: Kapanış erken düşünülür
description: Sürekli çalışan bir sistem yazmak, bir süre çalışıp düzgünce kapanan bir sistem yazmaktan farklıdır. Düzgün kapanışı doğru yapmak zor olabilir; yaygın sorunlardan biri, hiç gelmeyen bir sinyali bekleyen iş parçacıklarıyla ölü kilittir. Kapanış erken düşünülür, erken çalışır hâle getirilir ve var olan algoritmalar incelenir.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): Doğru Kapanış Kodu Yazmak Zordur (sayfa 186)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:35:57Z" }
status: draft
---

## Ders

**Schuchert kapanışın baştan ele alınmasını ister: erkenden tasarlanıp erkenden çalıştırılmalıdır. Ona göre bu iş tahminden uzun sürer ve muhtemelen sanıldığından zordur; bu yüzden bilinen algoritmalara bakmak gerekir** (13. bölüm Eşzamanlılık, Brett L. Schuchert: Doğru Kapanış Kodu Yazmak Zordur, [sayfa 186](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-186.js)).

## Kitap ne diyor?

- **Kapanış zor olabilir.** Kitap hiç durmayacak bir sistemle bir süre çalışıp düzgünce duracak bir sistemi ayrı işler sayar; ikincisinde sık görülen sorun, gelmeyecek bir sinyali bekleyen iş parçacıklarının ölü kilide girmesidir [sayfa 186](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-186.js).
- **İki örnek.** Çocuk iş parçacıklarının bitmesini bekleyen bir ana iş parçacığı, çocuklardan biri ölü kilitte kalırsa sonsuza dek bekler. Kapanma emri alan bir üretici-tüketici çiftinde üretici hemen kapanırken tüketici üreticiden ileti beklerken takılıp kapanış sinyalini hiç alamayabilir [sayfa 186](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-186.js).
- **Zamanın çoğu.** Kitaba göre bu durumlar hiç de alışılmadık değildir; düzgün kapanan eşzamanlı kod yazmak gerekiyorsa zamanın epey bir kısmının kapanışı doğru yapmaya gideceği beklenmelidir [sayfa 186](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-186.js).

## Plan yaparken

- Eşzamanlı bileşenin nasıl kapanacağı erkenden mi tasarlanıp çalıştırılıyor, yoksa sona mı bırakılıyor? [sayfa 186](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-186.js)

## Çiğnendiğini gösteren işaretler

- Kapanış sırasında hiç gelmeyecek bir sinyali ya da bir çocuk iş parçacığını sonsuza dek bekleyen iş parçacığı [sayfa 186](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-186.js).
