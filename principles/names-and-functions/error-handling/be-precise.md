---
type: İlke
title: Karar kesin verilir
description: Kodda bir karar verildiğinde kesin verilir; neden verildiği ve istisnalarla nasıl başa çıkılacağı bilinir. Null dönebilecek çağrı, birden çok kayıt dönebilecek sorgu, para hesabı ve eşzamanlı güncelleme için gereken denetim ya da önlem alınır. Koddaki belirsizlik ya anlaşmazlıktan ya tembellikten doğar ve giderilmelidir.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Kesin Olun (sayfa 301)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:46:00Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:04:32Z" }
status: stable
---

## Ders

**Kodunuzda bir karar verdiğinizde onu kesin verdiğinizden emin olun. Neden verdiğinizi ve istisnalarla nasıl başa çıkacağınızı bilin. Kararlarınızın kesinliği konusunda tembellik etmeyin** [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js).

## Kitap ne diyor?

- **Kesin olmayan kararlar.** Martin beş örnek verir (17. bölüm, Genel Kurallar: Kesin Olun, [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js)):

  | Karar | Martin'in yargısı |
  |---|---|
  | Bir sorgunun ilk eşleşmesinin tek eşleşme olduğunu beklemek | Büyük olasılıkla saflık |
  | Para birimini kayan noktalı sayılarla göstermek | Neredeyse suç |
  | Eşzamanlı güncellemeyi olası görmediği için kilitten ya da işlem yönetiminden kaçınmak | En iyi ihtimalle tembellik |
  | `List` yeterken bir değişkeni `ArrayList` olarak bildirmek | Gereğinden fazla kısıtlayıcı |
  | Bütün değişkenleri varsayılan olarak `protected` yapmak | Yeterince kısıtlayıcı değil |

- **Ne yapılır.** Null döndürebilecek bir fonksiyonu çağırmaya karar verirseniz null'u denetlediğinizden emin olun. Veritabanında tek kayıt olduğunu düşündüğünüz şeyi sorgularken kodunuzun başka kayıt olmadığını denetlediğinden emin olun. Para birimiyle uğraşmanız gerekiyorsa tamsayı kullanın ve yuvarlamayı uygun biçimde ele alın; Martin'in dipnotuna göre tamsayı kullanan bir `Money` sınıfı daha da iyidir. Eşzamanlı güncelleme olasılığı varsa bir tür kilitleme mekanizması kurduğunuzdan emin olun [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js).
- **Belirsizliğin kaynağı.** Koddaki belirsizlikler ve kesinlik eksikliği ya anlaşmazlıkların ya tembelliğin sonucudur. Her iki durumda da giderilmelidir [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js).

## Plan yaparken

- Plandaki her kararın nedeni biliniyor mu? İstisnalarla nasıl başa çıkılacağı belli mi? [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js)
- Plan null dönebilecek bir çağrı, birden çok kayıt dönebilecek bir sorgu, para hesabı ya da eşzamanlı güncelleme içeriyor mu? Her biri için ne yapılacağı kararlaştırıldı mı? [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js)

## Çiğnendiğini gösteren işaretler

- İlk eşleşmeyi tek eşleşme sayan sorgu, kayan noktalı sayıyla tutulan para ya da eşzamanlı güncelleme olasılığına karşın kilit olmaması [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js).
- `List` yeterken `ArrayList` bildirimi ya da varsayılan olarak `protected` yapılan değişkenler [sayfa 301](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-301.js).
