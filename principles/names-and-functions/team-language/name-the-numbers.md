---
type: İlke
title: Sayılar ve hesaplar da ad ister
description: Değeri kendini açıklamayan sayılar ve değerler adlandırılmış sabitlerin, ara hesaplar da anlamlı adlı değişkenlerin arkasına konur; Java'da tam sayı sabitleri yerine enum kullanılır.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Sihirli Sayıları Adlandırılmış Sabitlerle Değiştirin (sayfa 300–301), Açıklayıcı Değişkenler Kullanın (sayfa 296–297); Java: Sabitler ve Enum’lar (sayfa 308)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T12:31:36Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T14:46:11Z" }
status: stable
---

## Ders

**Kodda çıplak sayı bulundurmak genellikle kötü bir fikirdir; sayılar iyi adlandırılmış sabitlerin arkasına saklanmalıdır** [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js). Sihirli sayı yalnız sayı değildir: değeri kendini açıklamayan her öğedir [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js).

## Kitap ne diyor?

- **En eski kurallardan biri.** Martin'e göre bu, büyük olasılıkla yazılım geliştirmenin en eski kurallarından biridir (17. bölüm, Genel Kurallar: Sihirli Sayıları Adlandırılmış Sabitlerle Değiştirin, [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js)).
- **Sabitin arkasına sakla.** 86.400 `SECONDS_PER_DAY`, sayfa başına 55 satır da `LINES_PER_PAGE` sabitinin arkasına saklanmalıdır [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js).
- **Sayı olmayan sihir.** Bir testteki `7777` sayısının ne anlama geldiği açık değildir, `"John Doe"` için de niyet belli değildir. John Doe, ekibin kurduğu ve iyi bilinen test veritabanındaki 7777 numaralı ve tek saatlik ücretli çalışandır. Test `HOURLY_EMPLOYEE_ID` ve `HOURLY_EMPLOYEE_NAME` adlarıyla yazılmalıdır [sayfa 300–301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js).
- **π çıplak kalmaz.** 3,141592653589793 iyi bilinir, ama hata olasılığı onu çıplak bırakmak için fazla yüksektir: okuyucu π'yi tanıdığı için basamakları incelemez; kitap, verdiği değerdeki tek basamaklık hatayı fark edip etmediğinizi sorar. İnsanların 3,14, 3,14159, 3,142 gibi değerler kullanması da istenmez. Bu yüzden `Math.PI`'nin hazır tanımlı olması iyidir [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js).
- **Sabit yerine enum.** Java'ya enum'lar eklendiğine göre (Java 5) eski `public static final int` hilesi bırakılmalıdır. Tam sayıların anlamı kaybolabilir; enum'larınki kaybolmaz, çünkü adı olan bir sayıma aittirler. Enum'lar metot ve alan da taşıyabilir (17. bölüm, Java: Sabitler ve Enum’lar, [sayfa 308](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-308.js)).
- **Açıklayıcı değişkenler.** Martin, Kent Beck'in iki kitabına atıfla, bir programı okunur kılmanın güçlü yollarından birinin hesapları anlamlı adlı ara değişkenlere bölmek olduğunu söyler (17. bölüm, Genel Kurallar: Açıklayıcı Değişkenler Kullanın, [sayfa 296](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-296.js)). FitNesse örneğinde bir düzenli ifade eşleşmesinin iki grubu `key` ve `value` değişkenlerine atanınca hangisinin ne olduğu açıkça görünür [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js).

## Plan yaparken

- Koda girecek bir sayı ya da metin değeri, okuyucuya kendi başına anlamını söylüyor mu? [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js)
- Bir testteki değerlerin (kimlik numarası, ad) anlamı, test verisini bilmeden açık mı? [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js)
- Uzun bir hesap, anlamlı adlı ara değişkenlere bölünebilir mi? [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js)
- Java'da `public static final int` sabitleri yerine enum kullanılabilir mi? [sayfa 308](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-308.js)

## Çiğnendiğini gösteren işaretler

- Kodda açıklamasız 86400 ya da 55 gibi sayılar [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js).
- Anlamı açık olmayan `7777`, `"John Doe"` gibi test değerleri [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js).
- Elle yazılmış π basamakları [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js).
- `public static final int` ile kurulmuş sabitler [sayfa 308](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-308.js).

## Aşırıya kaçma

- Bazı sabitler o kadar kolay tanınır ki çok açık bir kodla birlikte kullanıldıklarında her zaman adlandırılmış bir sabite gerek duymaz. Bir mildeki 5280 ayak buna örnektir. Çevre formülündeki `2` için `TWO` adlı bir sabit saçmadır; bazı formüllerde sabitler çıplak yazıldığında daha iyidir [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js).
- Günlük ücret formülündeki `8` için `WORK_HOURS_PER_DAY` tartışılabilir. Martin formülün `8` ile güzel okunduğunu ve okuyucuya 17 karakter daha yüklemekte isteksiz olacağını söyler [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js).
- Açıklayıcı değişkenlerde aşırıya kaçmak zordur: fazlası eksiğinden genellikle iyidir [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js).

## İlişkiler

- **hizmet eder:** [Ad aranıp bulunabilir](searchable-names.md) — `WORK_DAYS_PER_WEEK` adını bulmak, `5`'in geçtiği bütün yerleri ayıklamaktan çok daha kolaydır [sayfa 23](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-23.js).
