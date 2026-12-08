---
type: İlke
title: Kod yukarıdan aşağıya basamak basamak okunur
description: Her fonksiyonun ardından bir alt soyutlama düzeyindeki fonksiyonların gelmesi istenir; böylece program, fonksiyon listesinde aşağı inerken her seferinde bir düzey inerek bir hikâye gibi okunur.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Tek Bir Şey Yap (sayfa 36), Kodu Yukarıdan Aşağıya Okumak: Basamak Kuralı (sayfa 37), SetupTeardownIncluder örneği (sayfa 50–52); 15. bölüm JUnit'in İç Yapısı (sayfa 265)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T12:34:35Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T12:47:17Z" }
status: stable
---

## Ders

**Kodun yukarıdan aşağıya anlatılan bir hikâye gibi okunması istenir: her fonksiyonun ardından bir sonraki soyutlama düzeyindeki fonksiyonlar gelir** [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js). Martin buna Basamak Kuralı der [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js).

## Kitap ne diyor?

- **Bir dizi "TO" paragrafı.** Program, her biri o anki soyutlama düzeyini anlatan ve bir alt düzeydeki paragraflara gönderme yapan bir dizi "TO" paragrafı gibi okunabilmelidir (3. bölüm, Kodu Yukarıdan Aşağıya Okumak: Basamak Kuralı, [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js)). "TO", LOGO dilinde fonksiyon tanımını başlatan sözcüktür [sayfa 36](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-36.js).
- **Örnekte basamaklar.** Kurulum ve temizlik sayfalarını eklemek üç adıma iner: kurulumları, test sayfasının içeriğini ve temizlikleri eklemek. Kurulumları eklemek iki adıma iner: test takımıysa takım kurulumunu, sonra olağan kurulumu eklemek. Takım kurulumunu eklemek de üst sayfalarda "SuiteSetUp" sayfasını aramaya ve onun yolunu eklemeye iner [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js).
- **Zor ama anahtar.** Martin'e göre programcıların bu kurala uymayı ve tek düzeyde kalan fonksiyonlar yazmayı öğrenmesi çok zordur. Ama bu, fonksiyonları kısa tutmanın ve tek iş yapmalarını sağlamanın anahtarıdır [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js).
- **Bölüm sonundaki örnek.** Bölümün sonundaki `SetupTeardownIncluder` sınıfında her fonksiyon bir sonrakini tanıtır ve her biri tutarlı bir soyutlama düzeyinde kalır [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js), [sayfa 50–52](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-50.js).
- **Kullanıldığı yerin ardından.** 15. bölümde Martin yeniden düzenlediği sınıftaki fonksiyonları, her fonksiyonun tanımı kullanıldığı yerin hemen ardından gelecek biçimde sıralar (15. bölüm JUnit'in İç Yapısı, [sayfa 265](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-265.js)).

## Plan yaparken

- Yeni fonksiyon, onu çağıran fonksiyonun ardından mı geliyor? [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js), [sayfa 265](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-265.js)
- Dosya yukarıdan aşağı okununca her fonksiyonda bir düzey mi iniliyor? [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js)

## Çiğnendiğini gösteren işaretler

- Ardından bir sonraki soyutlama düzeyindeki fonksiyonlar gelmeyen bir fonksiyon sırası [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js).

## İlişkiler

- **hizmet eder:** [Fonksiyonda tek soyutlama düzeyi](one-level-of-abstraction.md) — Kodu yukarıdan aşağıya bir dizi "TO" paragrafı gibi okutmak, soyutlama düzeyini tutarlı tutmanın etkili bir tekniğidir [sayfa 37](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-37.js).
