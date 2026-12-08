---
type: Tutum
title: Testlere aynı özeni göster
description: Test kodu üretim kodu kadar önemlidir; temiz ve güvenilir testler olmadan kodu değiştirme ve iyileştirme güvencesi kaybolur.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Testleri Temiz Tutmak, Testler -likleri Mümkün Kılar, Temiz Testler, Çifte Standart (sayfa 122–133); 1. bölüm Temiz Kod: Temiz Kod Nedir? (sayfa 9); 12. bölüm Ortaya Çıkış (Jeff Langr): Basit Tasarım Kuralı 1, İfade Gücü (sayfa 172, 175); 14. bölüm Ardışık İyileştirme (sayfa 224); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 268, 284); 17. bölüm Kokular ve Sezgisel Kurallar, Ortam: Testler Birden Fazla Adım Gerektirir, Genel Kurallar: Güvenlik Önlemlerinin Geçersiz Kılınması, Testler (sayfa 287–289, 313–314)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T10:54:22Z" }
status: draft
---

## Ders

**Test kodu üretim kodu kadar önemlidir. O da düşünce, tasarım ve özen ister.**

Testler değişikliği mümkün kılar. Kirli testlerin değiştirilmesi zorlaşır. Kitaptaki bir ekip, test paketini sonunda atmak zorunda kaldı ve onunla birlikte kodu temizleme cesaretini de kaybetti [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).

## Kitap ne diyor?

- **Testi olmayan kod temiz değildir.** Martin, Dave Thomas'ın tanımına katılır: Kod ne kadar zarif ve okunur olursa olsun, testi yoksa temiz değildir (1. bölüm, [sayfa 9](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-9.js)).
- **Kirli test, hiç test olmamasından iyi değildir.** Testler kirlendikçe değiştirilmesi zorlaşır. Bir ekip test paketini sonunda tümüyle attı. Hatalar arttı ve ekip, değişiklikten korkup üretim kodunu temizlemeyi bıraktı (9. bölüm, Testleri Temiz Tutmak, [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js)).
- **Test kodu ikinci sınıf değildir.** Üretim kodu kadar düşünce, tasarım ve özen ister [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).
- **Testler değişimi mümkün kılar.** Test varsa koddaki değişiklikten korkulmaz. Esneklik, bakım kolaylığı ve yeniden kullanılabilirlik buradan gelir (Testler -likleri Mümkün Kılar, [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js)).
- **Temiz testin ölçüsü okunurluktur.** Okunurluk birim testlerinde belki üretim kodundan da önemlidir (Temiz Testler, [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js)).
- **Çifte standart çoğunlukla verimlilikte.** Test kodu üretim kodu kadar verimli olmak zorunda değildir. Fark çoğunlukla bellek ve işlemci verimliliğindedir. Temizlikte ise hiçbir zaman ödün verilmez (Çifte Standart, [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js), [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js)).
- **Test, tasarımın ilk kuralıdır.** Basit tasarımın birinci kuralı tüm testleri çalıştırmaktır. Test yazmak daha iyi tasarıma götürür (12. bölüm, Jeff Langr, [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js)).

Ayrıntılı test kuralları bu tutumun altında ayrıca ele alınır: test güdümlü geliştirmenin üç yasası [sayfa 122](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-122.js), F.I.R.S.T. kuralları (Hızlı, Bağımsız, Tekrarlanabilir, Kendini Doğrulayan, Zamanında) [sayfa 132–133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js) ve 17. bölümün Testler başlığındaki dokuz kural [sayfa 313–314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js).

## Plan yaparken

- Plan, yeşil kalması gereken testleri ve hepsini tek adımda koşturmanın yolunu söylüyor mu? [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js) (17. bölüm, Ortam: Testler Birden Fazla Adım Gerektirir, [sayfa 287](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-287.js))
- Kapsamı zayıf bir kod yeniden düzenlenecekse, önce testler güçlendiriliyor mu? [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js)
- Planlanan test değişiklikleri, üretim değişiklikleriyle aynı temizlikte mi: ad, boyut, tekrar, okunurluk? [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js), [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js)
- Davranışı koruyan bütün test paketleri koşturuluyor mu? Martin'de birim testlerinin kaçırdığını kabul testleri yakaladı [sayfa 224](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-224.js).
- Tasarımın test edilmesi zor mu (sıkı bağ, çok sorumluluk)? Kitap test edilebilirliği tasarımın yönlendiricisi sayar [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js). ◇ Bunu planda bir koku olarak işaretlemek bizim çıkarımımızdır.

## Çiğnendiğini gösteren işaretler

- Parolası "çabuk ve kirli" olan test kodu [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).
- Sonra geçirilmek üzere kapatılan başarısız testler (17. bölüm, Genel Kurallar: Güvenlik Önlemlerinin Geçersiz Kılınması, [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)).
- Yavaş olduğu için koşturulmayan test paketi (17. bölüm, Testler: Testler Hızlı Olmalıdır, [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js)).
- "Yeterli gibi görünüyor" ölçütüyle boyutlanan test paketi (17. bölüm, Testler: Yetersiz Testler, [sayfa 313](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-313.js)).
- Kodu değiştirmekten korkup temizliği bırakmak [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).

## Aşırıya kaçma

- Test yardımcıları bellek ve işlemci verimliliğinde gevşeyebilir. Temizlik gevşemez [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js), [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js).
- "Her testte tek doğrulama" yalnızca iyi bir yönergedir. Martin her testte tek kavramı yeğler [sayfa 130–132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js).
- ◇ Kapsam yüzdesi tek başına hedef değildir. Kitapta `DayDate` sınıfı küçülünce kapsam yüzde 84,9'a düştü, çünkü kapsanmayan az sayıdaki satırın ağırlığı arttı [sayfa 284](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-284.js).

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](write-for-the-next-reader.md) — Okunur testler, okuyucuya örnekle belgedir [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js), [sayfa 175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js).
