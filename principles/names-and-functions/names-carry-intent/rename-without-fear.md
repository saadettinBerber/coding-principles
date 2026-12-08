---
type: İlke
title: İyi ad zaman alır, değiştirmekten korkulmaz
description: İyi ad aramak zaman alır ama kazandırır; birkaç ad denenir, anlam kaydıkça ad yeniden değerlendirilir ve daha iyisi bulununca değiştirilir.
tags: [clean-code]
x-book: "Clean Code, 2. bölüm Anlamlı İsimler (Tim Ottinger): Niyet Belirten İsimler Kullanın, Son Sözler (sayfa 18, 30); 3. bölüm Fonksiyonlar: Betimleyici İsimler Kullanın (sayfa 40); 17. bölüm Kokular ve Sezgisel Kurallar, İsimler: Betimleyici İsimler Seçin (sayfa 309)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T11:16:14Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T11:31:01Z" }
status: stable
---

## Ders

**İyi ad seçmek zaman alır ama harcadığından fazlasını kazandırır. Daha iyisi bulununca ad değiştirilir** [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js).

## Kitap ne diyor?

- **Özen ve değişiklik.** Adlara özen gösterilir ve daha iyileri bulununca değiştirilir (2. bölüm, Niyet Belirten İsimler Kullanın, [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js)).
- **Birkaç ad dene.** Birkaç adı sırayla yerine koyup kodu her seferinde yeniden okumak önerilir. Eclipse ya da IntelliJ gibi IDE'ler ad değiştirmeyi zahmetsiz kılar (3. bölüm, Betimleyici İsimler Kullanın, [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js)).
- **Ad ararken tasarım sıklıkla düzelir.** İyi ad aramanın kodun daha iyi bir yapıya kavuşmasıyla sonuçlanması hiç de seyrek değildir [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js).
- **Anlam kayar.** Ad seçmekte acele edilmez. Yazılım geliştikçe anlamlar kayma eğiliminde olduğu için adların uygunluğu sık sık yeniden değerlendirilir (17. bölüm, İsimler: Betimleyici İsimler Seçin, [sayfa 309](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-309.js)).
- **Korkuya gerek yok.** İnsanlar başka geliştiriciler itiraz eder diye ad değiştirmekten çekinir. Yazarlar bu korkuyu paylaşmaz; adlar daha iyiye doğru değiştiğinde minnettar olduklarını söyler. Başkasının kodunda yeniden düzenleme araçları kullanılır (2. bölüm, Son Sözler, [sayfa 30](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-30.js)).
- **Zorluk bir öğretim sorunudur.** İyi ad seçmenin en zor yanı, iyi betimleme becerisi ve ortak bir kültürel birikim istemesidir. Bu bir öğretim sorunudur; teknik, iş ya da yönetim sorunu değildir [sayfa 30](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-30.js).

## Plan yaparken

- Yeni bir ad için birkaç aday denenip kod her biriyle yeniden okundu mu? [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js)
- Var olan bir adın anlamı, seçildiğinden bu yana kaydı mı? [sayfa 309](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-309.js)
- ◇ Ad değişikliği dışarıya açık bir API'yi ya da başka bir ekibin kodunu bozar mı? Kitap bunu ele almaz.

## Çiğnendiğini gösteren işaretler

- Yalnızca biri itiraz eder diye tutulan ad [sayfa 30](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-30.js).
- Akla gelen ilk ad, hiçbir adayla karşılaştırılmadan kalmış [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js).
- Kodun amacı değiştikten sonra eskimiş bir ad [sayfa 309](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-309.js).

## Aşırıya kaçma

- Kitap, ad değiştirmenin birini şaşırtabileceğini kabul eder, ama bunun durdurmamasını söyler [sayfa 30](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-30.js).
- ◇ Kitap, dışarıya açık adların nasıl güvenle değiştirileceğini anlatmaz.

## İlişkiler

- **hizmet eder:** [Ad, sorulara cevap verir](names-answer-questions.md) — ◇ Daha iyi ad bulununca değiştirmek, adın sorulara cevap vermesini korur. Kitap ikisini aynı başlıkta ister [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js).
