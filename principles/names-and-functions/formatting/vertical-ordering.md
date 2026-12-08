---
type: İlke
title: Çağrılar aşağı doğru akar
description: Genel olarak fonksiyon çağrı bağımlılıklarının aşağıyı göstermesini isteriz; çağrılan fonksiyon çağıranın altında olmalıdır; bu, dosyada üst düzeyden alt düzeye güzel bir akış yaratır. En önemli kavramlar önce ve olabildiğince az kirletici ayrıntıyla gelir, alt düzey ayrıntılar en sonda kalır.
tags: [clean-code]
x-book: "Clean Code, 5. bölüm Biçimlendirme: Dikey Mesafe (sayfa 82–83), Dikey Sıralama (sayfa 84–85); 10. bölüm Sınıflar (Jeff Langr ile birlikte): Sınıf Düzeni (sayfa 136); 15. bölüm JUnit'in İç Yapısı (sayfa 265)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:52:44Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-06T09:08:17Z" }
status: stable
---

## Ders

**Genel olarak fonksiyon çağrı bağımlılıklarının aşağı yönü göstermesini isteriz. Yani çağrılan bir fonksiyon, çağıran fonksiyonun altında olmalıdır. Bu, kaynak kod modülünde üst düzeyden alt düzeye doğru güzel bir akış yaratır** [sayfa 84](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-84.js).

## Kitap ne diyor?

- **Gazete gibi.** Gazete haberlerinde olduğu gibi en önemli kavramların önce gelmesini ve olabildiğince az kirletici ayrıntıyla anlatılmasını, alt düzey ayrıntıların en sonda gelmesini bekleriz. Bu, ayrıntılara gömülmeden ilk birkaç fonksiyondan ana fikri kaparak kaynak dosyalara göz gezdirmemizi sağlar (5. bölüm Biçimlendirme: Dikey Sıralama, [sayfa 84–85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-84.js)).
- **`WikiPageResponder`.** En üstteki fonksiyon altındakileri çağırır, onlar da kendi altlarındakileri. Bu, çağrılan fonksiyonları bulmayı kolaylaştırır ve bütün modülün okunurluğunu çok artırır (Dikey Mesafe, [sayfa 82](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-82.js)). Martin'e göre belki daha iyi örnekler 15. ve 3. bölümdeki listelerdir [sayfa 85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js).
- **Diller.** Martin dipnotta bunun, fonksiyonların kullanılmadan önce tanımlanmasını ya da en azından bildirilmesini zorunlu kılan Pascal, C ve C++ gibi dillerin tam tersi olduğunu belirtir [sayfa 84](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-84.js).
- **Uygulamada.** 15. bölümün sonunda `ComparisonCompactor` modülü bir grup çözümleme ve bir grup birleştirme fonksiyonuna ayrılır; fonksiyonlar, her birinin tanımı kullanıldığı yerin hemen ardından gelecek biçimde topolojik olarak sıralanır (15. bölüm JUnit'in İç Yapısı, [sayfa 265](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-265.js)). 10. bölümün yazarları herkese açık bir fonksiyonun çağırdığı özel yardımcıları hemen o fonksiyonun ardına koymayı sever (10. bölüm Sınıflar, Jeff Langr ile birlikte: Sınıf Düzeni, [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js)).

## Plan yaparken

- Planlanan fonksiyonlar, çağıran yukarıda ve çağrılan aşağıda olacak biçimde mi dizilecek? [sayfa 84](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-84.js)
- Dosyanın ilk birkaç fonksiyonu ana fikri veriyor mu? [sayfa 85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js)

## Çiğnendiğini gösteren işaretler

- Çağrılan fonksiyonların çağıranlarının üstünde durduğu düzen [sayfa 84](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-84.js).

## Aşırıya kaçma

- Kural "genel olarak" ve "mümkünse" geçerlidir [sayfa 82](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-82.js), [sayfa 84](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-84.js).

## İlişkiler

- **dayanır:** [Kod yukarıdan aşağıya basamak basamak okunur](../small-functions/stepdown-rule.md) — 10. bölümün yazarlarına göre özel yardımcıları çağıran fonksiyonun ardına koymak basamak kuralına uyar ve programın bir gazete haberi gibi okunmasına yardım eder [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js).
