---
type: Konu
title: "F.I.R.S.T.: temiz testin beş kuralı"
description: Temiz testler beş kurala daha uyar; hızlıdır, birbirinden bağımsızdır, her ortamda tekrarlanabilir, sonucunu kendisi söyler ve onu geçirecek üretim kodundan hemen önce yazılır.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: giriş, Test Güdümlü Geliştirmenin Üç Yasası, F.I.R.S.T. (sayfa 122, 132–133); 13. bölüm Eşzamanlılık (Brett L. Schuchert): İş Parçacıklı Kodu Test Etme (sayfa 186–188); 17. bölüm Kokular ve Sezgisel Kurallar, Testler: Testler Hızlı Olmalıdır (sayfa 314)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:31:49Z" }
status: draft
---

## Soru

**Temiz test hangi beş kurala uyar?**

## Ders

**Temiz testler, F.I.R.S.T. kısaltmasını oluşturan beş kurala daha uyar: Hızlı (Fast), Bağımsız (Independent), Tekrarlanabilir (Repeatable), Kendini Doğrulayan (Self-Validating) ve Zamanında (Timely)** [sayfa 132–133](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js). Kitap kısaltmanın kaynağı olarak Object Mentor eğitim materyallerini gösterir [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).

◇ Konunun ana kaynağı 9. bölüm Birim Testleri'nin F.I.R.S.T. başlığıdır. Aynı bölümün girişi ve Test Güdümlü Geliştirmenin Üç Yasası başlığı, Tekrarlanabilir ve Zamanında kartlarında yardımcı kanıttır. Hızlı kuralını 17. bölümün Testler grubu tamamlar. Tekrarlanabilir kuralına, Brett L. Schuchert'in yazdığı 13. bölüm Eşzamanlılık'ın İş Parçacıklı Kodu Test Etme başlığındaki iki öneri eklendi; eşzamanlılığın geri kalanı Sistemler grubuna kalır. Kuralların çoğunun ortak noktası, testlerin sık koşturulabilmesi ve başarısızlıklarına güvenilebilmesidir; bu ortak noktayı kurmak bizim çıkarımımızdır.

## İlkeler

1. [Testler hızlıdır](fast.md): Yavaş testler seyrek koşturulur; sorunlar geç bulunur ve sonunda kod çürümeye başlar.
2. [Testler birbirinden bağımsızdır](independent.md): Hiçbir test başka bir testin koşullarına dayanmaz; testler istediğiniz herhangi bir sırada koşturulabilir.
3. [Testler her ortamda tekrarlanabilir](repeatable.md): Ortama bağlı testin başarısızlığına hep bir bahane bulunur; ortam yokken de koşturulamaz.
4. [Testler sonucunu kendisi söyler](self-validating.md): Test ya geçer ya kalır; günlük dosyası okumak ya da çıktıyı elle karşılaştırmak gerekmez.
5. [Testler zamanında yazılır](timely.md): Test, onu geçirecek üretim kodundan hemen önce yazılır.

## ◇ Kitabın söylemedikleri

- Kitap "hızlı" için bir süre ölçütü vermez [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js), [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js).
- Tekrarlanabilirlik maddesi örnek olarak üretim, kalite güvence ve ağ bağlantısı olmayan dizüstü bilgisayar ortamlarını sayar [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js). Dosya yolu ya da satır sonu karakteri gibi ortam farklarından söz etmez.
- Kitap ara sıra başarısız olan testler için geçene kadar yeniden koşturma ya da karantina gibi bir yöntem vermez. Testleri tekrar tekrar koşturmayı yalnız hatayı ortaya çıkarmak için önerir ve başarısızlığın izinin sürülmesini ister [sayfa 186](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-186.js).

## İlişkiler

- **hizmet eder:** [Testlere aynı özeni göster](../../give-tests-the-same-care.md) — Temiz testler bu beş kurala daha uyar [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).
- **hizmet eder:** [Küçük adımlarla iyileştir](../../refine-through-small-steps.md) — Testler yavaş koşunca sık koşturulmaz ve kodu temizlemekte kendini o kadar özgür hissetmezsin [sayfa 132](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-132.js).
