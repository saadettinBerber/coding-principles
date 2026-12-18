---
type: İlke
title: Hatanın bulunduğu fonksiyon kapsamlıca sınanır
description: Hatalar bir araya toplanma eğilimindedir; bir fonksiyonda hata bulununca o fonksiyonu kapsamlıca sınamak akıllıcadır, çünkü hata büyük olasılıkla yalnız değildir.
tags: [clean-code]
x-book: "Clean Code, 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın (sayfa 269); 17. bölüm Kokular ve Sezgisel Kurallar, Testler: Hataların Yakınını Kapsamlı Biçimde Test Edin (sayfa 314)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:37:40Z" }
status: draft
---

## Ders

**Kitaba göre hatalar kümelenme eğilimindedir; bir fonksiyonda hata çıkınca o fonksiyonun tamamını sınamak akıllıcadır, çünkü hatanın yanında başkaları da olabilir** (17. bölüm Kokular ve Sezgisel Kurallar, Testler: Hataların Yakınını Kapsamlı Biçimde Test Edin, [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js)).

## Kitap ne diyor?

- **Daha önce de onarılmıştı.** Martin'in `SerialDate`'te sınır hatası bulduğu fonksiyon, değişiklik geçmişine göre daha önce de onarılmıştı: `getPreviousDayOfWeek`, `getFollowingDayOfWeek` ve `getNearestDayOfWeek` içindeki "hatalar" düzeltilmişti. Martin bu kurala atıf yapar (16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın, [sayfa 269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-269.js)).
- **Testi genişletmek.** `getNearestDayOfWeek`'i sınayan test başta bu kadar uzun ve kapsamlı değildi. İlk vakaların hepsi geçmediği için Martin ona çok sayıda vaka ekler [sayfa 269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-269.js).

## Plan yaparken

- Bir hata düzeltilirken aynı fonksiyonun geri kalanı da kapsamlıca sınanıyor mu? [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js)

## Çiğnendiğini gösteren işaretler

- Bulunan hatanın yalnız kendisini sınayan, fonksiyonun geri kalanına dokunmayan test; kitap fonksiyonun kapsamlı bir testini önerir [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js).
- ◇ Daha önce onarılmış bir fonksiyonda bulunan yeni bir hata. Kitap bunu hataların kümelendiğine örnek olarak verir [sayfa 269](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-269.js); önceki onarımın kapsamlı test edilmediğinin işareti saymak bizim çıkarımımızdır.
