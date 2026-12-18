---
type: İlke
title: Sınıfın metotları değişkenlerini paylaşır
description: Sınıfların az sayıda örnek değişkeni olmalı ve her metot bunlardan en az birini işlemelidir. Genel olarak bir metot ne kadar çok değişkeni işlerse sınıfına o kadar bütünlüklüdür. Genel olarak bütünlüğün tam olması ne önerilir ne mümkündür, ama yüksek olması istenir.
tags: [clean-code]
x-book: "Clean Code, 10. bölüm Sınıflar (Jeff Langr ile birlikte): Bütünlük (sayfa 140)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:12:29Z" }
status: draft
---

## Ders

**Kitaba göre sınıfların az sayıda örnek değişkeni olmalı ve sınıfın her metodu bu değişkenlerden birini ya da birkaçını işlemelidir. Genel olarak bir metot ne kadar çok değişkeni işlerse, sınıfına o kadar bütünlüklüdür** (10. bölüm Sınıflar, Jeff Langr ile birlikte: Bütünlük, [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js)).

## Kitap ne diyor?

- **Tam bütünlük.** Her değişkenin her metotta kullanıldığı sınıf en yüksek bütünlüktedir [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js).
- **Yüksek bütünlük ne demek?** Yüksek bütünlükte metotlar ve değişkenler birbirine dayanır ve birlikte tek bir mantıksal birim oluşturur [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js).
- **`Stack` örneği.** Kitabın `Stack` sınıfı çok bütünlüklüdür: üç metodundan yalnız `size()` iki değişkeni birden kullanmaz [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js).

## Plan yaparken

- Yeni sınıfın her metodu sınıfın değişkenlerinden en az birini işliyor mu? [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js)

## Çiğnendiğini gösteren işaretler

- ◇ Sınıfın hiçbir değişkenini kullanmayan metotlar. Kitap her metodun değişkenlerden en az birini işlemesini ister [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js); bunu bir işaret saymak bizim çıkarımımızdır.

## Aşırıya kaçma

- Kitaba göre en yüksek bütünlükte sınıflar kurmak genel olarak ne önerilir ne de mümkündür; istenen, bütünlüğün yüksek olmasıdır [sayfa 140](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-140.js).
