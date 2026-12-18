---
type: İlke
title: Önce iş parçacıksız kod çalışır hâle getirilir
description: Kodun iş parçacıkları dışında da çalıştığından emin olunur; genellikle bu, iş parçacıklarının çağırdığı ve iş parçacığından habersiz sade nesneler yazmak demektir. Eşzamanlılık dışı hatalar ile eşzamanlılık hataları aynı anda kovalanmaz.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): Önce İş Parçacıklı Olmayan Kodunuzu Çalışır Hale Getirin, Elle Kodlanan, Sonuç (sayfa 187, 189–190)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:42:04Z" }
status: draft
---

## Ders

**Schuchert'in önerisi: eşzamanlılık dışı hatalar ile eşzamanlılık hataları aynı anda kovalanmaz; önce kodun iş parçacıkları dışında çalıştığından emin olunur** (13. bölüm Eşzamanlılık, Brett L. Schuchert: Önce İş Parçacıklı Olmayan Kodunuzu Çalışır Hale Getirin, [sayfa 187](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js)).

## Kitap ne diyor?

- **Sade nesneler.** Kitap bunun yolunu genellikle iş parçacıklarının çağırdığı, iş parçacıklarından habersiz sade Java nesnelerinde görür: onlar iş parçacığı olmadan sınanabilir ve sistemin onlara konan kısmı büyüdükçe iş kolaylaşır [sayfa 187](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js).
- **Enstrümanlamanın yerini bulmak.** Sistem iş parçacığından habersiz sade nesneler ile iş parçacıklarını denetleyen sınıflar olarak bölünürse, kodu enstrümanlamak için uygun yerleri bulmak da kolaylaşır (Elle Kodlanan, [sayfa 189](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-189.js)).
- **Bölümün sonucu.** Sistem, iş parçacığından haberli kodu habersiz koddan ayıran sade nesnelere bölünür; iş parçacığından haberli kod sınanırken yalnız o sınanır, bu da onun küçük ve odaklı olması gerektiğini düşündürür (Sonuç, [sayfa 190](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-190.js)).

## Plan yaparken

- Sistemin olabildiğince büyük kısmı iş parçacıklarından habersiz nesnelerde mi duruyor ve onlar iş parçacığı olmadan sınanıyor mu? [sayfa 187](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js)

## Çiğnendiğini gösteren işaretler

- ◇ Bir hatanın iş parçacığından habersiz koddan mı yoksa iş parçacıklarının sırasından mı geldiğinin ayırt edilemediği test. Kitap iki tür hatayı aynı anda kovalamamayı önerir [sayfa 187](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js); tersini bir işaret saymak bizim çıkarımımızdır.

## İlişkiler

- **dayanır:** [Eşzamanlılık kodu öteki koddan ayrı tutulur](../concurrency-defense/separate-concurrency-code.md) — İş parçacığından habersiz sade nesneler iş parçacıklı ortamın dışında sınanabilir [sayfa 187](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js); bölümün sonucu da sistemi iş parçacığından haberli ve habersiz kod olarak ayırmayı ister [sayfa 190](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-190.js).
