---
type: İlke
title: İşe try-catch-finally ile başlamak iyi bir alışkanlıktır
description: İstisnalar programda bir kapsam tanımlar; try blokları bir bakıma işlemlere benzer ve catch, try'da ne olursa olsun programı tutarlı bir durumda bırakmak zorundadır. İstisna fırlatabilecek kod yazarken işe try-catch-finally ile başlamak, kodu kullanacak kişinin neyi beklemesi gerektiğini tanımlamaya yardım eder.
tags: [clean-code]
x-book: "Clean Code, 7. bölüm Hata Yönetimi (Michael Feathers): Önce Try-Catch-Finally İfadenizi Yazın (sayfa 105–106)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:46:00Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:04:32Z" }
status: stable
---

## Ders

**İstisna fırlatabilecek kod yazarken işe bir try-catch-finally ifadesiyle başlamak iyi bir alışkanlıktır. Bu, `try`'da çalışan kodda ne ters giderse gitsin, o kodu kullanan kişinin ne beklemesi gerektiğini tanımlamanıza yardım eder** [sayfa 105](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-105.js).

## Kitap ne diyor?

- **İstisna bir kapsam tanımlar.** Feathers'a göre istisnalarla ilgili en ilginç şeylerden biri, programda bir kapsam tanımlamalarıdır. Bir try-catch-finally ifadesinin `try` kısmında kod çalıştırdığınızda, yürütmenin herhangi bir noktada kesilip `catch`'te sürebileceğini söylemiş olursunuz (7. bölüm Hata Yönetimi, Michael Feathers: Önce Try-Catch-Finally İfadenizi Yazın, [sayfa 105](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-105.js)).
- **İşlem gibi.** Bir bakıma `try` blokları işlemlere benzer. `try`'da ne olursa olsun, `catch` programı tutarlı bir durumda bırakmak zorundadır [sayfa 105](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-105.js).
- **Testle kurulan kapsam.** Feathers, bir dosyadan kayıt okuyan `retrieveSection` metodunu testle kurar [sayfa 105–106](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-105.js):
  1. Geçersiz bir dosya adında `StorageException` beklendiğini söyleyen bir test yazılır.
  2. Boş liste döndüren bir taslak yazılır; istisna fırlatmadığı için test başarısız olur.
  3. Uygulama dosyayı açmayı dener, `catch (Exception e)` ile yakalar ve `StorageException` fırlatır; test geçer.
  4. Yakalanan tür, `FileInputStream` kurucusunun gerçekte fırlattığı `FileNotFoundException`'a daraltılır; `stream.close()` çağrısı `try` bloğunun içindedir.
  5. Kapsam try-catch yapısıyla tanımlandığı için gereken mantığın geri kalanı test güdümlü geliştirmeyle kurulabilir. Bu mantık hiçbir şeyin ters gitmediğini varsayabilir [sayfa 106](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-106.js).
- **Önce istisnaya zorlayan test.** İstisnaya zorlayan testler yazmaya çalışın, sonra testleri karşılamak için yakalayıcıya davranış ekleyin. Bu, önce `try` bloğunun işlem kapsamını kurmanızı sağlar ve o kapsamın işlem niteliğini korumanıza yardım eder [sayfa 106](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-106.js).

## Plan yaparken

- Yazılacak kod istisna fırlatabilir mi? Öyleyse kodu kullanan kişi bir şey ters gittiğinde neyle karşılaşacak? [sayfa 105](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-105.js)
- `catch`, `try`'da ne olursa olsun programı tutarlı bir durumda bırakıyor mu? [sayfa 105](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-105.js)
- İstisnaya zorlayan bir test, yakalayıcının davranışından önce yazılabilir mi? [sayfa 106](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-106.js)

## Çiğnendiğini gösteren işaretler

- Programı tutarsız bir durumda bırakabilen bir `catch` [sayfa 105](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-105.js).
