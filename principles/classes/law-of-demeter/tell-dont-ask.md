---
type: İlke
title: Nesneye iç yapısı sorulmaz, ne yapacağı söylenir
description: Bir nesnenin iç yapısında gezinmek yerine, o bilgiyi neden istediğimiz sorulur ve iş nesneye yaptırılır. Nesneye her ayrıntı için yeni bir soru metodu eklemek metot patlamasına götürebilir; ikinci yol ise ara metodun nesne değil veri yapısı döndürdüğünü varsayar.
tags: [clean-code]
x-book: "Clean Code, 6. bölüm Nesneler ve Veri Yapıları: Yapıyı Gizleme (sayfa 99–100)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:07:43Z" }
status: draft
---

## Ders

**Martin'e göre `ctxt` gerçekten bir nesneyse, onun içini sorgulamak yerine ona bir iş vermek gerekir** (6. bölüm Nesneler ve Veri Yapıları: Yapıyı Gizleme, [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js)).

## Kitap ne diyor?

- **İçe sinmeyen iki seçenek.** Geçici çalışma dizininin mutlak yolunu nesnenin içinde gezinmeden almak için iki yol düşünülür: biri `ctxt` nesnesinde metot patlamasına yol açabilir, öteki ara metodun nesne değil veri yapısı döndürdüğünü varsayar. Martin'e göre ikisi de içe sinmez [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js).
- **Neden isteniyordu?** Modülün aşağılarındaki koda bakınca yolun, verilen adla geçici bir dosya oluşturmak için istendiği görülür [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js).
- **İşi nesneye yaptırmak.** `ctxt.createScratchFileStream(classFileName)` gibi bir çağrı, nesnenin yapması makul bir iş gibi görünür. Bu yolla `ctxt` içini kendine saklar; çağıran kod da tanımaması gereken nesneler arasında dolaşmadığı için Demeter yasasını çiğnemez [sayfa 99–100](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js).
- **Karışık ayrıntı düzeyleri.** Aynı örnekte Martin, noktaların, eğik çizgilerin, dosya uzantılarının ve `File` nesnelerinin çevresindeki kodla özensizce karıştırılmasından da biraz rahatsız olur [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js).

## Plan yaparken

- Bir nesneden bilgi çekmeden önce, o bilgiyle ne yapılacağı soruluyor mu; o iş nesnenin kendisine verilebilir mi? [sayfa 99–100](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js)

## Çiğnendiğini gösteren işaretler

- Bir nesnenin içinden bilgi çekip asıl işi nesnenin dışında yapan kod [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js).
- Her yeni ihtiyaç için nesneye bilgi soran bir metot daha eklenmesi; kitap bunun metot patlamasına yol açabileceğini söyler [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js).

## İlişkiler

- **hizmet eder:** [Yalnız arkadaşlarla konuşulur](talk-to-friends.md) — İşi `ctxt` nesnesine yaptırınca çağıran fonksiyon bilmemesi gereken nesnelerin içinde dolaşıp Demeter yasasını çiğnemek zorunda kalmaz [sayfa 100](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-100.js).
