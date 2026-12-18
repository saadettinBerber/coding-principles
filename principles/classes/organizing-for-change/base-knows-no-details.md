---
type: İlke
title: Üst sınıf ayrıntıyı ve genel olarak türevlerini bilmez
description: Üst düzey genel kavramlar alt düzey ayrıntılardan ayrılır; bu bazen soyut sınıflar ve türevlerle yapılır ve o zaman ayrım eksiksiz olmalıdır. Üst sınıf genel olarak türevlerini de bilmemelidir; türevler ve üst sınıflar ayrı paketlerde dağıtılabilirse türevler, üst bileşenleri yeniden dağıtmadan değiştirilebilir. Türev sayısı kesin olarak sabitse ve üst sınıf onlar arasında seçim yapıyorsa istisna olabilir, ama o zaman sıkı bağlıdırlar.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Yanlış Soyutlama Seviyesindeki Kod, Üst Sınıfların Türevlerine Bağımlı Olması (sayfa 290–291)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:18:24Z" }
status: draft
---

## Ders

**Kitap genel kavramlarla ayrıntıları birbirinden ayıran soyutlamalar kurmayı önemli sayar. Bu iş bazen soyut bir üst sınıf ve türevleriyle yapılır; o durumda ayrım yarım bırakılmaz: ayrıntıya ait her şey türevlere, genele ait her şey üst sınıfa gider** (17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Yanlış Soyutlama Seviyesindeki Kod, [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js)).

## Kitap ne diyor?

- **Ayrıntı üst sınıfta durmaz.** Yalnız ayrıntılı gerçekleştirimi ilgilendiren sabitler, değişkenler ya da yardımcı fonksiyonlar üst sınıfta olmamalıdır. Kural kaynak dosyalar, bileşenler ve modüller için de geçerlidir: farklı düzeydeki kavramlar farklı kaplara konur ve birbirine karışmaz [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js).
- **`percentFull` örneği.** Doluluk kavramı bazı yığınlar için anlamlıdır, ama ne kadar dolu olduğunu bilemeyecek yığınlar da vardır; bu yüzden `percentFull` daha iyi `BoundedStack` gibi bir türev arayüzde durur. Sınırsız yığın için sıfır döndürmek bir yalan olurdu; kitaba göre yanlış konmuş bir soyutlamadan yalanla kurtulunmaz ve soyutlamaları yalıtmak geliştiricilerin en zor işlerinden biridir [sayfa 290–291](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js).
- **Üst sınıf genel olarak türevlerini bilmez.** Kavramları üst sınıf ve türevlere bölmenin en yaygın nedeni, üst düzey kavramların alt düzey kavramlardan bağımsız kalabilmesidir; bu yüzden türevlerinin adını anan üst sınıf bir sorun işaretidir. Türevler ve üst sınıflar ayrı paketlerde dağıtılır ve üst paket türev paketlerinin içeriğini bilmezse, bir türev üst bileşenler yeniden dağıtılmadan değiştirilebilir ve değişikliğin etkisi büyük ölçüde azalır (Üst Sınıfların Türevlerine Bağımlı Olması, [sayfa 291](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-291.js)).

## Plan yaparken

- Üst sınıfa ya da ortak arayüze eklenecek bir metot, bütün türevler için anlamlı mı? [sayfa 290–291](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js)
- Üst sınıf, türevlerinden herhangi birinin adını anıyor mu? [sayfa 291](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-291.js)

## Çiğnendiğini gösteren işaretler

- Üst sınıfta duran, yalnız bir gerçekleştirimi ilgilendiren sabit, değişken ya da yardımcı fonksiyon [sayfa 290](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-290.js).
- Bazı türevler için anlamsız olduğu hâlde ortak arayüze konup oralarda uydurma bir değer döndüren metot [sayfa 291](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-291.js).

## Aşırıya kaçma

- Üst Sınıfların Türevlerine Bağımlı Olması kuralının istisnaları vardır. Türevlerin sayısı kesinlikle değişmeyecekse üst sınıf aralarından seçim yapan kodu taşıyabilir; kitap bunun sonlu durum makinelerinde sık görüldüğünü söyler. Bedeli, üst sınıfla türevlerin sıkıca bağlanması ve hep aynı pakette dağıtılmasıdır [sayfa 291](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-291.js).
