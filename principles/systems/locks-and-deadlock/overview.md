---
type: Konu
title: Kilitler ve ölü kilit
description: Senkronize bölümler olabildiğince küçük tutulur. Senkronize metotlar arasındaki bağımlılıklar ince hatalara yol açar; kilit genellikle sunucuda tutulur. İş bağımsız parçalara bölünebiliyorsa geçirim, bekleme işlemle örtüştürülerek artırılabilir. Ölü kilit dört koşulun birlikte varlığını ister; biri kırılarak önlenir, ama her yolun bir bedeli vardır.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): Efsaneler ve Yanılgılar, Senkronize Metotlar Arasındaki Bağımlılıklardan Sakının, Senkronize Bölümleri Küçük Tutun, Sonuç (sayfa 179, 185, 191); Ek A Eşzamanlılık II (Brett L. Schuchert): Kütüphanenizi Tanıyın, Metotlar Arasındaki Bağımlılıklar Eşzamanlı Kodu Bozabilir, Geçirimi Artırmak, Ölü Kilit ve alt başlıkları (sayfa 328–339)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:38:03Z" }
status: draft
---

## Soru

**Senkronize kod nasıl küçük tutulur, metotlar arası bağımlılıklar ve ölü kilit nasıl önlenir, geçirim nasıl artırılır?**

## Ders

**Schuchert'e göre kilitler pahalıdır ama kritik bölümler korunmalıdır; senkronize bölümler olabildiğince küçük tutulur** [sayfa 185](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-185.js). Paylaşılan bir nesnede birden çok metot kullanmaktan kaçınılır [sayfa 185](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-185.js); gerekirse kilit genel olarak sunucuda tutulur [sayfa 332](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-332.js). Ölü kilit için dört koşulun hepsi gerekir; herhangi biri kırılırsa olamaz [sayfa 337](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-337.js).

◇ Konunun kaynağı Brett L. Schuchert'in 13. bölüm Eşzamanlılık'taki Senkronize Metotlar Arasındaki Bağımlılıklardan Sakının ve Senkronize Bölümleri Küçük Tutun başlıkları ile Ek A Eşzamanlılık II'deki metotlar arası bağımlılıklar, geçirim ve ölü kilit bölümleridir; geçirim kartı 13. bölümün Efsaneler ve Yanılgılar başlığına da dayanır. Ek A'nın İstemci Tabanlı Kilit bölümü bankada [Tekrar, kaçırılmış bir soyutlama fırsatıdır](../../names-and-functions/duplication-and-dead-code/duplication-is-missed-abstraction.md) kartında da anılır.

## İlkeler

1. [Senkronize bölümler olabildiğince küçük tutulur](keep-synchronized-sections-small.md): Olabildiğince çok değil, olabildiğince az senkronize etmek daha iyidir.
2. [Metotlar arası bağımlılık kilidi genellikle sunucuda tutulur](server-based-locking.md): İstemci tabanlı kilit risklidir; kitap genel olarak sunucu tabanlı kilidi önerir.
3. [Geçirim, girdi ve çıktı beklemesi işlemle örtüştürülerek artırılabilir](increase-throughput.md): Bağımsız işler birden çok iş parçacığıyla örtüştürülebilir.
4. [Ölü kilit, dört koşuldan biri kırılarak önlenir](deadlock-conditions.md): En yaygın yol, kaynakları herkesin aynı sırayla almasıdır.

## ◇ Kitabın söylemedikleri

- Kitap ölü kilidin çalışan bir sistemde nasıl teşhis edileceğini, örneğin iş parçacığı dökümlerinin nasıl okunacağını anlatmaz; yalnız hata ayıklama ifadeleri eklemenin kodu değiştirip ölü kilidi başka bir duruma kaydırabileceği uyarısını yapar [sayfa 336](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-336.js) ve önleme koşullarına odaklanır [sayfa 336–339](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-336.js).
- Kitap kilitlerin bekleme süresi sınırıyla alınmasından söz etmez; kilitlen ve bekle koşulunu meşgul kaynakta her şeyi bırakıp baştan başlayarak kırmayı anlatır [sayfa 338](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-338.js).

## İlişkiler

- **dayanır:** [İyileştirmeden önce anla](../../understand-before-improving.md) — 13. bölümün sonucuna göre kilitlenmesi gereken bölgeleri bulup yalnız onları kilitlemek, bir şeyin paylaşılıp paylaşılmadığını derinlemesine anlamayı gerektirir (Sonuç, [sayfa 191](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-191.js)).
