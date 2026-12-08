---
type: İlke
title: Hata yönetimi tek bir iştir
description: Fonksiyonlar tek bir iş yapmalıdır ve hata yönetimi de tek bir iştir; bu yüzden hataları yöneten fonksiyon başka bir şey yapmamalıdır. try/catch blokları kodun yapısını karıştırır; gövdelerini kendi fonksiyonlarına çıkarmak daha iyidir. Fonksiyonda try varsa ilk sözcük olmalı, catch/finally bloklarından sonra hiçbir şey gelmemelidir.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Try/Catch Bloklarını Çıkarın (sayfa 46–47), Hata Yönetimi Tek Bir Şeydir (sayfa 47); 4. bölüm Yorumlar: Gürültü Yorumları (sayfa 65)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:46:00Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:04:32Z" }
status: stable
---

## Ders

**Fonksiyonlar tek bir iş yapmalıdır. Hata yönetimi de tek bir iştir. Bu yüzden hataları yöneten bir fonksiyon başka hiçbir şey yapmamalıdır** [sayfa 47](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-47.js).

## Kitap ne diyor?

- **try/catch çirkindir.** Martin'e göre `try/catch` blokları kendi başlarına çirkindir: kodun yapısını karıştırır, hata işlemeyi normal işlemle karıştırır. Bu yüzden `try` ve `catch` bloklarının gövdelerini kendi fonksiyonlarına çıkarmak daha iyidir (3. bölüm, Try/Catch Bloklarını Çıkarın, [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js)).
- **Üç fonksiyon.** Martin'in örneğinde `delete` yalnızca hata işlemeyle ilgilidir; anlaşılması kolaydır, sonra göz ardı edilebilir. `deletePageAndAllReferences` bir sayfayı bütünüyle silme adımlarıyla ilgilidir; hata yönetimi göz ardı edilebilir. `logError` hatayı günlüğe yazar. Martin'e göre bu ayrım kodu anlamayı ve değiştirmeyi kolaylaştırır [sayfa 47](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-47.js).

  ```java
  public void delete(Page page) {
    try {
      deletePageAndAllReferences(page);
    }
    catch (Exception e) {
      logError(e);
    }
  }
  ```

- **try ilk sözcüktür.** Bu kural, bir fonksiyonda `try` anahtar sözcüğü varsa onun fonksiyonun ilk sözcüğü olması ve `catch/finally` bloklarından sonra hiçbir şey olmaması gerektiği anlamına gelir (3. bölüm, Hata Yönetimi Tek Bir Şeydir, [sayfa 47](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-47.js)).
- **Yorum yerine çıkarma.** 4. bölümde Martin, bir fonksiyondaki `try/catch` bloklarından bıkmış görünen bir programcının "Give me a break!" diye yazdığı yorumu ele alır. Martin'e göre programcı, gürültülü bir yorumla içini dökmek yerine sıkıntısının kodun yapısını iyileştirerek çözülebileceğini görmeli ve o son `try/catch` bloğunu ayrı bir fonksiyona çıkarmalıydı (4. bölüm Yorumlar: Gürültü Yorumları, [sayfa 65](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-65.js)).

## Plan yaparken

- Planlanan fonksiyon hem hata yönetimini hem de asıl işi mi yapacak? [sayfa 47](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-47.js)
- `try` ve `catch` gövdeleri kendi fonksiyonlarına çıkarılabilir mi? [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js)
- Fonksiyonda `try`'dan önce ya da `catch/finally`'den sonra kod kalıyor mu? [sayfa 47](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-47.js)

## Çiğnendiğini gösteren işaretler

- Hata işlemeyi normal işlemle karıştıran, kodun yapısını bulanıklaştıran `try/catch` blokları [sayfa 46](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-46.js).
- `try/catch` bloklarından duyulan sıkıntıyı anlatan gürültülü bir yorum [sayfa 65](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-65.js).

## İlişkiler

- **dayanır:** [Fonksiyon tek iş yapar](../small-functions/do-one-thing.md) — Fonksiyonlar tek bir iş yapmalıdır ve hata yönetimi de tek bir iştir [sayfa 47](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-47.js).
