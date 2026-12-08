---
type: İlke
title: Ad, bulunduğu soyutlama düzeyini korur
description: Ad, işin nasıl yapıldığını ele vermez; içinde bulunduğu sınıfın ya da fonksiyonun soyutlama düzeyini yansıtır.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, İsimler: İsimleri Uygun Soyutlama Seviyesinde Seçin (sayfa 311); 3. bölüm Fonksiyonlar: Fonksiyon Argümanları (sayfa 40)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T11:16:14Z" }
verified: { by: "human:saadettinBerber", at: "2026-11-30T11:31:01Z" }
status: stable
---

## Ders

**Uygulamayı ele veren ad seçilmez. Ad, bulunduğu sınıfın ya da fonksiyonun soyutlama düzeyini yansıtır** [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js).

## Kitap ne diyor?

- **Modem örneği.** `dial(phoneNumber)` ve `getConnectedPhoneNumber()` ilk bakışta yerinde görünür, birçok uygulama için de yerindedir. Ama bazı modemler çevirmeyle değil, kablolu modemler gibi kalıcı olarak bağlıdır. Belki bazıları da bir USB bağlantısı üzerinden anahtara port numarası göndererek bağlanır. O zaman telefon numarası yanlış soyutlama düzeyinde kalır (17. bölüm, İsimler: İsimleri Uygun Soyutlama Seviyesinde Seçin, [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js)).
- **Söz vermeyen ad.** `connect(connectionLocator)` ve `getConnectedLocator()` telefon numarası hakkında söz vermez. Yine de telefon numarasıyla kullanılabilir [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js).
- **Her geçişte büyük olasılıkla bulunur.** Kodun üzerinden her geçişte büyük olasılıkla fazla alçak bir düzeyde adlandırılmış bir değişken bulunur. Okunabilir kod, sürekli iyileştirmeye bağlılık ister [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js).
- **Argüman da düzeyi korur.** `includeSetupPageInto(newPageContent)` çağrısındaki argüman, fonksiyon adından farklı bir soyutlama düzeyindedir (3. bölüm, Fonksiyon Argümanları, [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js)).

## Plan yaparken

- Ad, yalnızca bazı uygulamaların sahip olduğu bir mekanizmaya (örneğin telefon numarasına) söz veriyor mu? [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js)
- Bu geçişte fazla alçak düzeyde adlandırılmış bir değişken var mı? [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js)
- ◇ İkinci bir uygulama türü ya da çağıran gelirse bu ad bozulur mu?

## Çiğnendiğini gösteren işaretler

- Her uygulama için geçerli olmayan bir ayrıntıyı (telefon numarası gibi) taşıyan ad [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js).
- Bir düzeydeki fonksiyon adının, daha alçak düzeyde bir argüman alması [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js).

## Aşırıya kaçma

- Özgül adlar birçok uygulama için yerindedir [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js). ◇ Genel ad, ancak başka bağlantı türleri olduğunda gerekir.
- Kitap, uygun soyutlama düzeyinde ad seçmenin zor olduğunu söyler: İnsanlar soyutlama düzeylerini karıştırmakta fazlasıyla başarılıdır [sayfa 311](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-311.js).
- ◇ Kitap, bir adın ne zaman genelleştirileceğine dair kural vermez.
