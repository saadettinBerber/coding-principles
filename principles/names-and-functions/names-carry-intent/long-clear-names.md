---
type: İlke
title: Uzun ama açık ad, kısa bilmeceden iyidir
description: Uzun ve betimleyici ad kısa bir bilmeceden de uzun bir yorumdan da iyidir; adın uzunluğu kapsamının uzunluğuyla ilişkili olmalıdır.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Betimleyici İsimler Kullanın (sayfa 39–40); 17. bölüm Kokular ve Sezgisel Kurallar, İsimler: Betimleyici İsimler Seçin, Belirsizliğe Yer Bırakmayan İsimler, Geniş Kapsamlar için Uzun İsimler Kullanın (sayfa 309–312); 2. bölüm Anlamlı İsimler (Tim Ottinger): Gereksiz Bağlam Eklemeyin (sayfa 30)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T11:16:14Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T11:31:01Z" }
status: stable
---

## Ders

**Uzun ve betimleyici bir ad, kısa ve bilmece gibi bir addan da, uzun bir açıklayıcı yorumdan da iyidir** [sayfa 39](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-39.js). Adın uzunluğu, kapsamının uzunluğuyla ilişkili olmalıdır [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js). ◇ Kitabın uzun ad ile kısa ad hakkındaki sözlerinin ikisi de açıklığa bağlanır.

## Kitap ne diyor?

- **Küçük fonksiyona ad bulmak kolaydır.** Ward'ın ilkesine göre temiz kodda okuduğunuz her rutin aşağı yukarı beklediğiniz şeyi yapar. Martin'e göre bu ilkeye ulaşmanın yarısı, tek iş yapan küçük fonksiyonlara iyi ad seçmektir. Fonksiyon küçüldükçe ve odağı daraldıkça ona betimleyici bir ad bulmak kolaylaşır (3. bölüm, Betimleyici İsimler Kullanın, [sayfa 39](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-39.js)).
- **Uzun addan korkma.** Uzun ve betimleyici bir ad, kısa bir bilmeceden de uzun bir yorumdan da iyidir [sayfa 39](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-39.js).
- **Adlarda tutarlı ol.** Bir modülün fonksiyon adlarında aynı sözcükler kullanılır. Aynı kalıpla kurulmuş adlar sırayla okununca bir hikâye anlatır [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js).
- **Adlar okunurluğun yüzde 90'ı.** `x` adlı fonksiyon `q`, `z`, `kk` gibi adlar ve açıklanmamış sayılarla anlaşılmaz. `score`, `frame`, `isStrike` gibi adlarla ne yapmaya çalıştığı hemen anlaşılır (17. bölüm, İsimler: Betimleyici İsimler Seçin, [sayfa 309–310](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-309.js)).
- **Belirsiz ad yerine uzun ad.** `doRename` yerine `renamePageAndOptionallyAllReferences` önerilir. Fonksiyon modülde tek yerden çağrıldığı için açıklayıcılığı uzunluğundan ağır basar (17. bölüm, İsimler: Belirsizliğe Yer Bırakmayan İsimler, [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js)).
- **Uzunluk kapsama göre.** Beş satırlık bir döngüde `i` gayet açıktır, `rollCount` ise kafa karıştırır. Adın kapsamı uzadıkça ad da uzun ve kesin olmalıdır (17. bölüm, İsimler: Geniş Kapsamlar için Uzun İsimler Kullanın, [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js)).

## Plan yaparken

- Ad, anlaşılmak için yorum istiyor mu? [sayfa 39](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-39.js), [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js)
- Ad, bu fonksiyonu içinde çağırdığı ya da yanındaki fonksiyonlardan ayırıyor mu? `doRename` ile içindeki `renamePage` buna örnektir [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js).
- Adın uzunluğu kapsamının genişliğine uyuyor mu? Kardeş adlarla aynı sözcükleri kullanıyor mu? [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js), [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js)

## Çiğnendiğini gösteren işaretler

- Açıklanmamış sayılarla karışık `x`, `q`, `z`, `kk` gibi adlar [sayfa 309–310](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-309.js).
- `doRename` gibi, içinde çağırdığı `renamePage` ile farkını söylemeyen belirsiz bir ad [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js).
- Sözcükleri birbirini tutmayan kardeş adlar [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js).

## Aşırıya kaçma

- Açık kaldıkları sürece kısa adlar genellikle uzunlardan iyidir (2. bölüm, Gereksiz Bağlam Eklemeyin, [sayfa 30](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-30.js)).
- ◇ Kitap "uzun addan korkma" ile "kısa ad genellikle daha iyidir" sözlerini açıkça uzlaştırmaz. İkisinde de ölçü açıklıktır, ayarı kapsam kuralı verir [sayfa 312](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-312.js). Bu okuma bizim çıkarımımızdır.

## İlişkiler

- **hizmet eder:** [Ad, sorulara cevap verir](names-answer-questions.md) — Uzun ve betimleyici ad, cevabı yorum olmadan taşır [sayfa 39](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-39.js), [sayfa 18](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-18.js).
