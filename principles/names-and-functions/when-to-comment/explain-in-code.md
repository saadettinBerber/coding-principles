---
type: İlke
title: Önce kod kendini anlatır
description: Yorum yazmanın yaygın nedenlerinden biri kötü koddur; yorum kötü kodu telafi etmez, karmaşa temizlenir. Niyetin büyük kısmını kodla anlatmak birkaç saniyelik düşünce ister; çoğu durumda yorumla aynı şeyi söyleyen bir fonksiyon yeter; bazı yorumların yerini açıklayıcı değişkenler de alabilir. Kodun açıklama için yetersiz kaldığı zamanlar da vardır.
tags: [clean-code]
x-book: "Clean Code, 4. bölüm Yorumlar: Yorumlar Kötü Kodu Telafi Etmez, Kendinizi Kodla Açıklayın (sayfa 55), Fonksiyon ya da Değişken Kullanabilecekken Yorum Kullanmayın (sayfa 67); 10. bölüm Sınıflar (Jeff Langr ile birlikte) (sayfa 146); 12. bölüm Ortaya Çıkış (Jeff Langr): Küçük Sınıflar ve Metotlar (sayfa 176); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 279); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Açıklayıcı Değişkenler Kullanın (sayfa 296–297)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:12:46Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:19:39Z" }
status: stable
---

## Ders

**Niyetinizin büyük kısmını kodla açıklamak yalnızca birkaç saniyelik düşünce ister. Çoğu durumda yapılacak şey, yazmak istediğiniz yorumla aynı şeyi söyleyen bir fonksiyon oluşturmaktır** [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js).

## Kitap ne diyor?

- **Yorum kötü kodu telafi etmez.** Yorum yazmanın yaygın nedenlerinden biri kötü koddur. Bir modülün kafa karıştırıcı ve dağınık olduğunu biliriz ve "Bunu yorumlasam iyi olur" deriz. Martin'in cevabı: Hayır, onu temizleseniz iyi olur! Az yorumlu, açık ve anlatım gücü yüksek kod, çok yorumlu, dağınık ve karmaşık koddan çok daha üstündür. Yarattığınız karmaşayı açıklayan yorumlara harcayacağınız zamanı o karmaşayı temizlemeye harcayın (4. bölüm Yorumlar: Yorumlar Kötü Kodu Telafi Etmez, [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js)).
- **Kod iyi bir açıklama aracıdır.** Kodun açıklama için yetersiz bir araç olduğu zamanlar elbette vardır. Ama birçok programcı bunu, kodun neredeyse hiçbir zaman iyi bir açıklama aracı olmadığı biçiminde anlamıştır; Martin'e göre bu açıkça yanlıştır (Kendinizi Kodla Açıklayın, [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js)).
- **Yorum fonksiyona dönüşür.** `// Check to see if the employee is eligible for full benefits` yorumu ve altındaki `if ((employee.flags & HOURLY_FLAG) && (employee.age > 65))` koşulu, yorumun söylediğini söyleyen tek bir çağrıya dönüşür [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js):

  ```java
  if (employee.isEligibleForFullBenefits())
  ```

- **Yorum değişkenlere dönüşür.** Bir modülün bizim alt sistemimize bağımlı olup olmadığını soran iki satırlık yorum, yorumsuz olarak `moduleDependees` ve `ourSubSystem` adlı iki değişkenle yeniden yazılabilir. Martin'e göre özgün kodun yazarı yorumu önce yazıp kodu ona göre yazmış olabilir, ki bu pek olası değildir; ama ardından kodu yorum kaldırılabilecek biçimde yeniden düzenlemeliydi (Fonksiyon ya da Değişken Kullanabilecekken Yorum Kullanmayın, [sayfa 67](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-67.js)).
- **Açıklayıcı değişkenler.** 17. bölüme göre, Kent Beck'in de kitaplarında yazdığı gibi, bir programı okunur kılmanın güçlü yollarından biri hesaplamaları anlamlı adlı değişkenlerde tutulan ara değerlere bölmektir (17. bölüm, Genel Kurallar: Açıklayıcı Değişkenler Kullanın, [sayfa 296](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-296.js)). Bunda aşırıya kaçmak zordur; genelde daha çok açıklayıcı değişken daha azından iyidir [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js). Martin 16. bölümde biraz karmaşık bir algoritmayı daha saydam yapmak için açıklayıcı geçici değişkenler kullanır (16. bölüm SerialDate'i Yeniden Düzenleme, [sayfa 279](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-279.js)).
- **Tanımlarla açıklama.** 10. bölümdeki örnekte yeniden düzenlenen program, koda açıklama eklemenin bir yolu olarak fonksiyon ve sınıf tanımlarını kullanır (10. bölüm Sınıflar, Jeff Langr ile birlikte, [sayfa 146](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-146.js)).

## Plan yaparken

- Yazılacak yorum, kodun dağınık olduğunu bildiğimiz için mi yazılıyor? Kod temizlenebilir mi? [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js)
- Yorumun söylediğini söyleyen bir fonksiyon adı bulunabilir mi? [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js)
- Yorum, anlamlı adlı açıklayıcı değişkenlere dönüştürülebilir mi? [sayfa 67](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-67.js), [sayfa 296](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-296.js)

## Çiğnendiğini gösteren işaretler

- Kodun dağınık olduğunu bilerek üstüne yazılan açıklama yorumu [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js).
- Hemen altındaki koşulu ya da ifadeyi sözle anlatan yorum [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js), [sayfa 67](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-67.js).

## Aşırıya kaçma

- Kodun açıklama için yetersiz bir araç olduğu zamanlar elbette vardır [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js). Kitap başka bir yerde, standart kütüphanenin bir parçası ya da değiştiremeyeceğiniz bir kod söz konusuysa yardımcı bir netleştirme yorumunun işe yarayabileceğini söyler [sayfa 57](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-57.js).
- 12. bölüme göre kodun anlatım gücü gibi temel kavramlar bile aşırıya götürülebilir; sınıfları ve metotları küçük tutma çabası çok fazla minik sınıf ve metot üretebilir (12. bölüm Ortaya Çıkış, Jeff Langr: Küçük Sınıflar ve Metotlar, [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)).
