---
type: İlke
title: Hata kodu yerine istisna fırlatılır
description: Hata kodu ya da hata bayrağı çağıranı karmaşaya boğar; çağıran hatayı çağrının hemen ardından denetlemek zorundadır ve bunu unutmak kolaydır. Hatayla karşılaşınca istisna fırlatmak daha iyidir; hata işleme kodu mutlu yoldan ayrılabilir ve yeni istisnalar yeniden derleme gerektirmeden eklenebilir.
tags: [clean-code]
x-book: "Clean Code, 7. bölüm Hata Yönetimi (Michael Feathers): Dönüş Kodları Yerine İstisnaları Kullanın (sayfa 104–105); 3. bölüm Fonksiyonlar: Hata Kodları Yerine İstisnaları Tercih Edin (sayfa 46), Error.java Bağımlılık Mıknatısı (sayfa 47–48); 16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın (sayfa 270), Sonra Doğrusunu Yapın (sayfa 276)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:46:00Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:04:32Z" }
status: stable
---

## Ders

**Bir hatayla karşılaştığınızda istisna fırlatmak daha iyidir. Çağıran kod daha temiz olur; mantığı hata yönetimi yüzünden gölgelenmez** [sayfa 104](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-104.js).

## Kitap ne diyor?

- **Hata kodunun sorunu.** İstisnası olmayan dillerde ya bir hata bayrağı ayarlanır ya da çağıranın denetleyebileceği bir hata kodu döndürülürdü. Feathers'a göre bu yaklaşımların sorunu çağıranı karmaşaya boğmalarıdır: çağıran, hataları çağrının hemen ardından denetlemek zorundadır ve ne yazık ki bunu unutmak kolaydır (7. bölüm Hata Yönetimi, Michael Feathers: Dönüş Kodları Yerine İstisnaları Kullanın, [sayfa 104](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-104.js)).
- **Yalnızca estetik değil.** `DeviceController` örneğinde iç içe `if`'ler istisnalarla değiştirilir. Feathers'a göre kod daha iyidir, çünkü birbirine dolanmış iki ilgi alanı, cihazı kapatma algoritması ile hata yönetimi, artık ayrılmıştır; her birine ayrı ayrı bakıp bağımsız olarak anlayabilirsiniz [sayfa 105](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-105.js).
- **Derin iç içelik.** 3. bölümde Martin'e göre komut fonksiyonlarından hata kodu döndürmek, komut sorgu ayrımının ince bir ihlalidir; komutların `if` koşullarında ifade olarak kullanılmasını özendirir ve derinlemesine iç içe yapılara yol açar. Hata kodu döndürdüğünüzde çağıranın hatayla hemen ilgilenmesi gerekir. İstisna kullanılırsa hata işleme kodu mutlu yoldan ayrılabilir ve sadeleştirilebilir (3. bölüm, Hata Kodları Yerine İstisnaları Tercih Edin, [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js)).
- **Bağımlılık mıknatısı.** Hata kodu döndürmek genellikle bütün hata kodlarının tanımlandığı bir sınıf ya da enum olduğu anlamına gelir. Böyle sınıflar bir bağımlılık mıknatısıdır: birçok sınıf onları içe aktarıp kullanmak zorundadır ve enum değişince hepsi yeniden derlenip dağıtılmalıdır. Programcılar bu yüzden yeni hata eklemek istemez, eski hata kodlarını yeniden kullanır (3. bölüm, Error.java Bağımlılık Mıknatısı, [sayfa 47–48](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-47.js)).
- **Yeni istisna kolay eklenir.** Hata kodu yerine istisna kullanılınca yeni istisnalar istisna sınıfının türevleri olur; yeniden derleme ya da dağıtım gerektirmeden eklenebilirler. Martin'in dipnotuna göre bu, Açık Kapalı İlkesinin bir örneğidir [sayfa 48](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-48.js).
- **16. bölümdeki uygulama.** Martin iki testi, `weekInMonthToString` ve `relativeToString`'den hata dizgisi döndürmek yerine `IllegalArgumentException` fırlatarak geçirir (16. bölüm SerialDate'i Yeniden Düzenleme: Önce, Çalıştırın, [sayfa 270](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-270.js)). `stringToWeekdayCode` metodunun Javadoc'unun tek katkısı `-1` dönüş değerini anlatmasıdır; metot artık `IllegalArgumentException` fırlattığı için Martin Javadoc'u siler (Sonra Doğrusunu Yapın, [sayfa 276](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-276.js)).

## Plan yaparken

- Planlanan fonksiyon hatayı bir hata kodu ya da bayrakla mı bildirecek? Çağıranın bunu çağrının hemen ardından denetlemesi mi gerekecek? [sayfa 104](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-104.js)
- Hata kodları tek bir sınıfta ya da enum'da mı toplanacak? Yeni bir hata eklemek birçok sınıfın yeniden derlenmesini gerektirir mi? [sayfa 47](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-47.js)

## Çiğnendiğini gösteren işaretler

- Her çağrının sonucunu denetleyen, derinlemesine iç içe `if`'ler [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js).
- `if (deletePage(page) == E_OK)` gibi, bir komutun `if` koşulunda ifade olarak kullanılması [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js).
- Yeni hata eklemek yerine eski hata kodlarının yeniden kullanılması [sayfa 48](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-48.js).

## İlişkiler

- **hizmet eder:** [Fonksiyon ya bir şey yapar ya bir soruya cevap verir](../what-the-name-says/command-query-separation.md) — Komut fonksiyonlarından hata kodu döndürmek, komut sorgu ayrımının ince bir ihlalidir [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js).
