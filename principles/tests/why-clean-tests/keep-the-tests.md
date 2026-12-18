---
type: İlke
title: Test atılmaz, kodla birlikte saklanır
description: Martin bir zamanlar elle denediği sürücü programı, yani testini, çalıştığını görünce attı; bugün kodun her köşesini sınayan otomatik bir test yazar, testleri kodla aynı kaynak paketine koyar ve kodla çalışan herkesin onları rahatça koşturabilmesini sağlar.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri, giriş (sayfa 121–122)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T20:45:13Z" }
verified: { by: "human:aliasimcoskun", at: "2026-12-17T21:08:18Z" }
status: stable
---

## Ders

**Martin bugün testini atmaz. Testleri kodla aynı kaynak paketine koyar ve kodla çalışan herkesin onları rahatça koşturabilmesini sağlar** [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js). Eskiden birim testleri, programın çalıştığından emin olmak için yazılıp atılan kısa kod parçalarıydı [sayfa 121](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-121.js).

## Kitap ne diyor?

- **Eskiden testler atılırdı.** 1997'de kimse test güdümlü geliştirmeyi duymamıştı. Çoğu programcı için birim testleri, programın "çalıştığından" emin olmak için yazılıp bir kenara atılan kısa kod parçalarıydı. Sınıflar yazıldıktan sonra onları denemek için o ana özgü bir kod uydurulurdu. Bu genellikle programla elle etkileşim kurmayı sağlayan basit bir sürücü programdı (9. bölüm Birim Testleri, [sayfa 121](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-121.js)).
- **Martin'in zamanlayıcısı.** Martin, doksanların ortasında gerçek zamanlı gömülü bir sistem için yazdığı zamanlayıcıyı klavyeyi dinleyen bir sürücü programla elle denedi. Buna "testim" der. Çalıştığını görüp meslektaşlarına gösterdikten sonra test kodunu attı [sayfa 121–122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-121.js).
- **Bugün olsa.** Martin bugün o kodun her köşesinin beklediği gibi çalıştığını doğrulayan bir test yazacağını söyler. Kodu işletim sisteminden yalıtır, zamanlama fonksiyonlarını taklit eder (mock) ve zamanı testin içinden adım adım ilerletir [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js).
- **Testler herkes için rahatça koşturulabilir.** Test paketi geçince Martin, kodla çalışması gereken herkesin testleri rahatça koşturabilmesini sağlar. Testleri ve kodu aynı kaynak paketine birlikte koyar [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js).
- **Yol bitmedi.** Çevik ve test güdümlü geliştirme hareketleri pek çok programcıyı otomatik birim testi yazmaya yöneltti. Ama testi disipline katma telaşında pek çok programcı, iyi test yazmanın daha ince ve bir o kadar önemli noktalarını kaçırdı [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js).

## Plan yaparken

- Değişiklik elle bir denemeyle mi, yoksa kodla birlikte saklanacak otomatik bir testle mi doğrulanıyor? [sayfa 121–122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-121.js)
- Testler kodla aynı kaynak paketine giriyor ve kodla çalışan herkes onları rahatça koşturabiliyor mu? [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js)

## Çiğnendiğini gösteren işaretler

- Elle denenip sonra atılan sürücü program ya da deneme kodu [sayfa 121–122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-121.js).
- Koddan ayrı tutulan ya da kodla çalışan başkalarının rahatça koşturamadığı testler [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js).
