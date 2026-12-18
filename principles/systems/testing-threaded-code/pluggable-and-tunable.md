---
type: İlke
title: İş parçacıklı kod takılabilir ve ayarlanabilir yazılır
description: Eşzamanlılığı destekleyen kod tek ya da çok iş parçacığıyla, gerçek nesnelerle ya da hızlı, yavaş ya da değişken hızlı test ikizleriyle ve belirli sayıda yinelemeyle çalıştırılabilecek biçimde yazılır. İş parçacığı sayısı kolayca ayarlanabilir; görev geçişlerini kışkırtmak için işlemciden fazla iş parçacığıyla çalıştırılır.
tags: [clean-code]
x-book: "Clean Code, 13. bölüm Eşzamanlılık (Brett L. Schuchert): İş Parçacıklı Kodunuzu Takılabilir Hale Getirin, İş Parçacıklı Kodunuzu Ayarlanabilir Hale Getirin, İşlemcilerden Fazla İş Parçacığıyla Çalışın (sayfa 187–188); Ek A Eşzamanlılık II (Brett L. Schuchert): Çok İş Parçacıklı Kodu Test Etme (sayfa 341)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:42:04Z" }
status: draft
---

## Ders

**Schuchert'in önerisi: iş parçacığına dayalı kod özellikle takılabilir yazılır, böylece farklı yapılandırmalarla çalıştırılabilir** (13. bölüm Eşzamanlılık, Brett L. Schuchert: İş Parçacıklı Kodunuzu Takılabilir Hale Getirin, [sayfa 187](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js)).

## Kitap ne diyor?

- **Yapılandırmalar.** Kitap şunları sayar: tek, birkaç ya da çalışırken değişen sayıda iş parçacığı; gerçek ya da test ikizi olabilen işbirlikçiler; hızlı, yavaş ya da değişken hızlı test ikizleri; belirli sayıda yinelemeyle çalıştırılabilen testler [sayfa 187](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js).
- **Ayarlanabilirlik.** İş parçacıklarının doğru dengesini bulmak genellikle deneme yanılma ister. Kitaba göre sistemin farklı yapılandırmalardaki performansını ölçmenin yolları erkenden bulunmalı ve iş parçacığı sayısı kolayca ayarlanabilmelidir; sayının sistem çalışırken değişmesine ve geçirime ve sistem kullanımına göre kendini ayarlamasına izin vermek de düşünülebilir (İş Parçacıklı Kodunuzu Ayarlanabilir Hale Getirin, [sayfa 187–188](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js)).
- **İşlemciden fazla iş parçacığı.** Görev geçişlerinde bir şeyler olur. Kitaba göre işlemci ya da çekirdek sayısından fazla iş parçacığıyla çalışmak geçişleri artırır; geçiş ne kadar sıksa eksik bir kritik bölüm ya da ölü kilit o kadar olası biçimde ortaya çıkar (İşlemcilerden Fazla İş Parçacığıyla Çalışın, [sayfa 188](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-188.js)).
- **Monte Carlo testi.** Ek A, ayarlanabilir testleri, örneğin bir test sunucusunda, ayar değerleri rastgele değiştirilerek defalarca koşturmayı önerir; tek bir başarısızlık bile kodun bozuk olduğunu gösterir. Testlere erken başlanmalı ki sürekli bütünleştirme onları erkenden koştursun, başarısızlığın koşulları da kaydedilmelidir (Ek A Eşzamanlılık II, Brett L. Schuchert: Çok İş Parçacıklı Kodu Test Etme, [sayfa 341](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-341.js)).

## Plan yaparken

- İş parçacığı sayısı, işbirlikçilerin hızı ve yineleme sayısı testten değiştirilebiliyor mu? [sayfa 187](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js)
- Testler işlemci sayısından fazla iş parçacığıyla da çalıştırılıyor mu? [sayfa 188](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-188.js)

## Çiğnendiğini gösteren işaretler

- ◇ İş parçacığı sayısı koda gömülü, yalnız tek bir yapılandırmayla çalıştırılabilen eşzamanlı kod. Kitap iş parçacığı sayısının kolayca ayarlanabilmesini önerir [sayfa 187–188](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-187.js); tersini bir işaret saymak bizim çıkarımımızdır.
