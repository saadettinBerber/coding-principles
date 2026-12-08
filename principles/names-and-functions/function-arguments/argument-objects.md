---
type: İlke
title: Birlikte gelen argümanlar büyük olasılıkla bir kavramın parçasıdır
description: Bir fonksiyon iki ya da üçten fazla argüman istiyor gibi görünüyorsa, bu argümanların bazıları büyük olasılıkla kendi sınıflarına sarılmalıdır; birlikte geçirilen değişkenler büyük olasılıkla kendi adını hak eden bir kavramın parçasıdır.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Argüman Nesneleri (sayfa 43)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T13:21:11Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T17:14:43Z" }
status: stable
---

## Ders

**Bir fonksiyon iki ya da üçten fazla argüman istiyor gibi görünüyorsa, bu argümanların bazılarının büyük olasılıkla kendi sınıflarına sarılması gerekir** [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js).

## Kitap ne diyor?

- **Daire örneği.** `Circle makeCircle(double x, double y, double radius)` yerine `Circle makeCircle(Point center, double radius)` yazılabilir (3. bölüm, Argüman Nesneleri, [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js)).
- **Hile değil.** Argümanlardan nesne yaparak sayılarını azaltmak hile gibi görünebilir, ama değildir. Değişken grupları, örnekteki `x` ve `y` gibi birlikte geçirildiğinde büyük olasılıkla kendi adını hak eden bir kavramın parçasıdırlar [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js).

## Plan yaparken

- Fonksiyon iki ya da üçten fazla argüman istiyor gibi mi görünüyor? [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js)
- Birlikte geçirilen argümanlar, kendi adını hak eden bir kavramın parçası mı? [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js)

## Çiğnendiğini gösteren işaretler

- Birlikte geçirilen ve büyük olasılıkla tek bir kavramın parçası olan ayrı argümanlar, örneğin bir noktanın `x` ve `y` değerleri [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js).

## İlişkiler

- **hizmet eder:** [Argüman sayısı az tutulur](few-arguments.md) — Argümanlardan nesne yapmak argüman sayısını azaltır ve kitaba göre bu bir hile değildir [sayfa 43](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-43.js).
