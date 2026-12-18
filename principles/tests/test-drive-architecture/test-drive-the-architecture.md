---
type: İlke
title: Alan mantığı sade nesnelerle yazılırsa mimari test güdümlü büyür
description: Alan mantığı kod düzeyinde mimari kaygılardan ayrılmış sade nesnelerle yazılabiliyorsa mimari gerçek anlamda test güdümlü geliştirilebilir; gerektikçe, basitten karmaşığa. Baştan büyük tasarım gerekmez, hatta zararlıdır; bir proje safça basit ama iyi ayrışmış bir mimariyle başlayabilir.
tags: [clean-code]
x-book: "Clean Code, 11. bölüm Sistemler (Kevin Dean Wampler): Ölçeği Büyütmek, Sistem Mimarisini Test Güdümlü Geliştirin (sayfa 158, 166–167)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:46:04Z" }
status: draft
---

## Ders

**Wampler'ın koşulu şudur: alan mantığı, mimariyle ilgili kaygılara kod düzeyinde hiç bulaşmayan sade nesnelerle yazılabiliyorsa mimarinin kendisi de testle sürülebilir; ihtiyaç doğdukça yeni teknolojiler eklenerek basitten karmaşığa büyütülebilir** [sayfa 166–167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js).

## Kitap ne diyor?

- **Baştan büyük tasarım gerekmez.** Wampler'a göre baştan büyük tasarım (Big Design Up Front) gereksizdir, hatta zararlıdır. İki nedeni vardır: verilen emekten vazgeçmeye karşı duyulan direnç ve erken seçilen mimarinin sonraki tasarım düşüncesine kendi kalıbını dayatması. İkisi de değişime uyum sağlamayı engeller (11. bölüm Sistemler, Kevin Dean Wampler: Sistem Mimarisini Test Güdümlü Geliştirin, [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js)).
- **Bina değil, yazılım.** İnşaat ilerledikten sonra bina mimarı iskeleti kökten değiştiremez. Yazılımda ise yapı kaygılarını iyi ayırmışsa köklü değişiklikler bile ekonomik olarak yapılabilir [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js).
- **Safça basit başlangıç.** Wampler'a göre bir proje "safça basit" ama iyi ayrışmış bir mimariyle başlayabilir; çalışan hikâyeler hızla teslim edilir, ölçek büyüdükçe altyapı eklenir [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js).
- **Gereğinden ağır API.** Wampler, iyi tasarlanmış API'lerin bile gerçekten gerekmediklerinde aşırıya kaçabileceğini söyler. İyi bir API çoğu zaman görünmez olmalı ki ekip yaratıcı çabasının çoğunu hikâyelere verebilsin [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js).
- **Özet.** Wampler'ın vardığı yer, her biri sade nesnelerle yazılmış ayrı kaygı alanlarının olabildiğince az müdahale eden araçlarla birleştirildiği bir mimaridir; böyle bir mimari de kod gibi testle sürülebilir [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js).

## Plan yaparken

- Alan mantığı, çatı ya da altyapı kaygılarından ayrı, sade nesnelerle mi yazılıyor? [sayfa 166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js)
- Yeni bir altyapı ya da teknoloji, ihtiyaç doğduğunda mı ekleniyor? [sayfa 166–167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js)

## Çiğnendiğini gösteren işaretler

- Hiçbir şey gerçekleştirilmeden önce her şeyin baştan tasarlanması [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js).
- Gerçekten gerekmediği hâlde seçilen ve ekibin dikkatini hikâyelerden alan bir API ya da çatı [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js).

## Aşırıya kaçma

- Önden tasarım iyi bir uygulamadır; kaçınılan, hiçbir şey gerçekleştirmeden her şeyi baştan tasarlamaktır [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js).
- Bu, projeye pusulasız çıkmak demek değildir. Kapsam, hedefler, takvim ve sistemin genel yapısı hakkında bazı beklentiler vardır; korunması gereken, koşullar değiştiğinde yön değiştirebilmektir [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js).

## İlişkiler

- **dayanır:** [Sistem ilk seferde doğru kurulmaz, artımlı büyür](grow-incrementally.md) — Kaygıların ayrılması doğru sürdürülürse yazılım mimarisi artımlı büyüyebilir [sayfa 158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-158.js).
