---
type: Konu
title: Mimariyi test güdümlü geliştirmek
description: Sistem ilk seferde doğru kurulmaz; alan mantığı mimari kaygılardan ayrılmış sade nesnelerle yazılabiliyorsa mimari de kod gibi test güdümlü, basitten karmaşığa büyütülebilir. Baştan büyük tasarım gerekmez; kararları mümkün olan son ana kadar ertelemek en iyisidir.
tags: [clean-code]
x-book: "Clean Code, 11. bölüm Sistemler (Kevin Dean Wampler): Bağımlılık Enjeksiyonu, Ölçeği Büyütmek, Çapraz Kesim Kaygıları, Java Vekilleri, Saf Java Görünüme Yönelik Programlama Çatıları, AspectJ Görünümleri, Sistem Mimarisini Test Güdümlü Geliştirin, Karar Vermeyi Optimize Edin, Sonuç (sayfa 157–169); 9. bölüm Birim Testleri: Testler -likleri Mümkün Kılar (sayfa 124)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:46:04Z" }
status: draft
---

## Soru

**Mimari, baştan büyük bir tasarım yapmadan, basitten karmaşığa nasıl test güdümlü geliştirilir?**

## Ders

**Alan mantığı mimari kaygılardan ayrılmış sade nesnelerle yazılabiliyorsa mimari gerçek anlamda test güdümlü geliştirilebilir** [sayfa 166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-166.js). Sistem ilk seferde doğru kurulmaz; yalnız bugünün hikâyeleri gerçekleştirilmeli, sistem yeniden düzenlenip genişletilerek büyütülmelidir [sayfa 158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-158.js). Kararları mümkün olan son ana kadar ertelemek en iyisidir [sayfa 168](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js). Wampler'ın son sözü ölçekten bağımsızdır: sistem de modül de tasarlanırken işe yarayabilecek en basit şey kullanılmalıdır [sayfa 169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js).

◇ Konunun kaynağı Kevin Dean Wampler'ın yazdığı 11. bölüm Sistemler'in Ölçeği Büyütmek, Sistem Mimarisini Test Güdümlü Geliştirin, Karar Vermeyi Optimize Edin ve Sonuç başlıklarıdır. Kaygıları ayırmanın araçları (vekiller, görünümler) ve standartlar Sistemler grubuna kalır. Kod ölçeğinde küçük adımlarla ilerlemek "Küçük adımlarla iyileştir" tutumundadır.

## İlkeler

1. [Sistem ilk seferde doğru kurulmaz, artımlı büyür](grow-incrementally.md): Bugünün hikâyeleri gerçekleştirilir; kaygılar doğru ayrılırsa mimari de artımlı büyüyebilir.
2. [Alan mantığı sade nesnelerle yazılırsa mimari test güdümlü büyür](test-drive-the-architecture.md): Baştan büyük tasarım gerekmez; bir proje safça basit ama iyi ayrışmış bir mimariyle başlayabilir.
3. [Kararlar mümkün olan son ana ertelenir](defer-decisions.md): Erken karar en iyi olmayan bilgiyle verilir; modülerlik ertelemeye izin verir.

## ◇ Kitabın söylemedikleri

- Kitap "mümkün olan son an"ın nasıl anlaşılacağını, yani bir kararın artık ertelenemeyeceği anı tarif etmez [sayfa 168](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-168.js).
- Kitap mimari değişirken hangi testlerin yerinde kalması gerektiğini söylemez. En yakın sözü, üretim kodunu kapsayan otomatik bir birim testi paketinin tasarımı ve mimariyi temiz tutmanın anahtarı olduğudur (9. bölüm Birim Testleri: Testler -likleri Mümkün Kılar, [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js)).
- Bölüm kaygıları ayırmanın araçlarını (bağımlılık enjeksiyonu, Java vekilleri, saf Java görünüme yönelik programlama çatıları, AspectJ görünümleri) Java örnekleriyle anlatır [sayfa 157–166](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js); kodun modüllere, paketlere ya da servislere hangi sırayla bölüneceğini anlatmaz.

## İlişkiler

- **hizmet eder:** [Testlere aynı özeni göster](../../give-tests-the-same-care.md) — Wampler'a göre iş mantığı ağır bir konteynere sıkı bağlı olduğunda yalıtılmış birim testi zorlaşır (Ölçeği Büyütmek, [sayfa 160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js)); istilacı bir mimaride ise çeviklik bozulur ve test güdümlü geliştirmenin faydaları yitirilir [sayfa 169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js).
- **dayanır:** [Küçük adımlarla iyileştir](../../refine-through-small-steps.md) — Bugünün hikâyeleri gerçekleştirilir, yarın sistem yeniden düzenlenip genişletilir; kod düzeyinde bunu test güdümlü geliştirme ve yeniden düzenleme sağlar [sayfa 158](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-158.js).
