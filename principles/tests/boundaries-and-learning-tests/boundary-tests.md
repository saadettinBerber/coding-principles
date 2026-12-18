---
type: İlke
title: Sınır, üretim kodunun kullandığı biçimde testlerle korunur
description: Öğrenme testleri bedava olmakla kalmaz, kazandırır; üçüncü taraf paketin yeni sürümü çıkınca yeniden koşturulup davranış farkını gösterir. Öğrenme testlerinin sağladığı öğrenmeye ihtiyaç olsun olmasın, temiz bir sınır arayüzü üretim kodunun kullandığı biçimde çalıştıran dışa dönük testlerle desteklenmelidir.
tags: [clean-code]
x-book: "Clean Code, 8. bölüm Sınırlar (James Grenning): Öğrenme Testleri Bedavadan da İyidir, Temiz Sınırlar (sayfa 118, 120)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:39:32Z" }
status: draft
---

## Ders

**Grenning'e göre temiz bir sınırın arkasında, arayüzü üretim kodunun kullandığı biçimde çağıran dışa dönük testler olmalıdır; öğrenme testlerine ihtiyaç olsun olmasın. Geçişi kolaylaştıran bu sınır testleri yoksa eski sürümde gereğinden uzun kalma eğilimine kapılabiliriz** [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js).

## Kitap ne diyor?

- **Bedavadan da iyi.** API zaten öğrenilecekti; öğrenme testleri bunu kolay ve yalıtılmış biçimde yapmayı sağladığı için bir maliyetleri yoktur. Üstelik kazandırırlar: üçüncü taraf paketin yeni sürümü çıkınca davranış farkı var mı diye yeniden koşturulurlar (8. bölüm Sınırlar, James Grenning: Öğrenme Testleri Bedavadan da İyidir, [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)).
- **Her sürüm bir risk.** Bütünleştirilen üçüncü taraf kodun ihtiyaçlarımıza uygun kalacağının bir güvencesi yoktur. Yazarları kendi ihtiyaçları için kodu değiştirir, hata düzeltir, yetenek ekler; paket testlerimizle bağdaşmayacak biçimde değişirse bunu hemen görürüz [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js).
- **Ayrım ve beklenti.** Grenning'e göre sınırdaki kod hem açıkça ayrılmalı hem de ondan ne beklendiğini söyleyen testlere sahip olmalıdır (Temiz Sınırlar, [sayfa 120](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-120.js)).

## Plan yaparken

- Üçüncü taraf paket güncellenecekse, öğrenme testleri yeni sürümle koşturuluyor mu? [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)
- Sınırın testleri, arayüzü üretim kodunun kullandığı biçimde mi çağırıyor? [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js)

## Çiğnendiğini gösteren işaretler

- Sınır testleri olmadığı için yeni sürüme geçmekten kaçınılan, gereğinden uzun süre eski sürümde kalınan üçüncü taraf paket [sayfa 118](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-118.js).
