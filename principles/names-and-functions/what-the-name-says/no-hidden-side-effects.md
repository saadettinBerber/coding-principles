---
type: İlke
title: Yan etki bir yalandır
description: Fonksiyon tek bir şey yapacağına söz verip kendi sınıfının değişkenlerinde, argümanlarında ya da sistem genelindeki değişkenlerde gizlice değişiklik yapmaz; böyle yan etkiler çoğu zaman garip zamansal ve sıra bağımlılıklarına yol açar. Zamansal bağımlılık kaçınılmazsa fonksiyonun adında açıkça görünmelidir.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Yan Etki Yaratmayın (sayfa 44); 15. bölüm JUnit'in İç Yapısı (sayfa 258)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T17:27:05Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:13:30Z" }
status: stable
---

## Ders

**Yan etkiler yalandır. Fonksiyon tek bir şey yapacağına söz verir, ama başka gizli şeyler de yapar** [sayfa 44](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-44.js).

## Kitap ne diyor?

- **Gizli değişiklikler.** Fonksiyon bazen kendi sınıfının değişkenlerinde beklenmedik değişiklikler yapar, bazen de bunları fonksiyona geçirilen parametrelerde ya da sistem genelindeki değişkenlerde yapar. Her iki durumda da bunlar, çoğu zaman garip zamansal bağımlılıklara ve sıra bağımlılıklarına yol açan sinsi ve zararlı yalanlardır (3. bölüm, Yan Etki Yaratmayın, [sayfa 44](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-44.js)).
- **`checkPassword` örneği.** Kullanıcı adı ile parolayı eşleştiren `checkPassword`, parola doğruysa `Session.initialize()` da çağırır. Adı parolayı kontrol ettiğini söyler, oturumu başlattığını ima etmez. Bu yüzden adına inanıp yalnızca kullanıcıyı doğrulamak isteyen biri, mevcut oturum verilerini silme riskiyle karşı karşıya kalır [sayfa 44](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-44.js).
- **Yan etki zamansal bağımlılık yaratır.** Bu yan etki yüzünden `checkPassword` yalnızca belirli zamanlarda, yani oturumu başlatmanın güvenli olduğu zamanlarda çağrılabilir. Yanlış sırada çağrılırsa oturum verileri istemeden kaybolabilir. Zamansal bağımlılıklar kafa karıştırır, özellikle de bir yan etki olarak gizlendiklerinde [sayfa 44](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-44.js).
- **Adın gizlediği hata denetimi.** 15. bölümde Martin `compact` adlı bir fonksiyonun adını tuhaf bulur: fonksiyon dizgileri sıkıştırır, ama `canBeCompacted` yanlış dönerse hiç sıkıştırmayabilir. Bu ad, hata denetiminin yan etkisini gizler. Fonksiyon üstelik biçimlendirilmiş bir ileti döndürdüğü için adı `formatCompactedComparison` olmalıdır (15. bölüm JUnit'in İç Yapısı, [sayfa 258](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-258.js)).

## Plan yaparken

- Fonksiyon, adının söylemediği bir değişkeni, argümanı ya da sistem genelindeki bir değeri değiştiriyor mu? [sayfa 44](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-44.js)
- Fonksiyon yalnızca belirli bir anda ya da sırada güvenle çağrılabiliyor mu? [sayfa 44](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-44.js)

## Çiğnendiğini gösteren işaretler

- Adı bir denetim yaptığını söyleyen ama oturum başlatmak gibi başka bir iş de yapan fonksiyon: `checkPassword` içinde `Session.initialize()` [sayfa 44](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-44.js).
- Yanlış sırada çağrılınca veri kaybettirebilecek fonksiyon [sayfa 44](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-44.js).

## Aşırıya kaçma

- Zamansal bir bağımlılık kaçınılmazsa, bu fonksiyonun adında açıkça belirtilmelidir. Örnekte fonksiyonun adı `checkPasswordAndInitializeSession` yapılabilir, ama Martin bunun "Tek Bir Şey Yap" kuralını kesinlikle çiğnediğini kabul eder [sayfa 44](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-44.js).

## İlişkiler

- **dayanır:** [Fonksiyon tek iş yapar](../small-functions/do-one-thing.md) — ◇ Yan etki, fonksiyonun söz verdiği tek işin dışına gizlice çıkmasıdır: kitaba göre yan etkili fonksiyon tek bir şey yapacağına söz verir, ama başka gizli şeyler de yapar [sayfa 44](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-44.js).
