---
type: İlke
title: İşi yarıda kesmek istenmeyen özel durum nesneye alınır
description: Önceki öneriler hata tespitini programın kenarlarına iter; bu çoğu zaman harika bir yaklaşımdır, ama işi yarıda kesmek istemeyebileceğiniz zamanlar vardır. O zaman bir sınıf oluşturulur ya da bir nesne özel durumu ele alacak biçimde yapılandırılır; istemci kod istisnai davranışla uğraşmaz.
tags: [clean-code]
x-book: "Clean Code, 7. bölüm Hata Yönetimi (Michael Feathers): Normal Akışı Tanımlayın (sayfa 109–110)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:46:00Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:04:32Z" }
status: stable
---

## Ders

**Bir sınıf oluşturursunuz ya da bir nesneyi, özel bir durumu sizin yerinize ele alacak biçimde yapılandırırsınız. Böylece istemci kod istisnai davranışla uğraşmak zorunda kalmaz; o davranış özel durum nesnesinin içinde kapsüllenir** [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js).

## Kitap ne diyor?

- **Hata tespiti kenarlara itilir.** Önceki bölümlerdeki öneriler uygulanınca iş mantığı ile hata yönetimi iyice ayrılır; kodun büyük kısmı temiz, süssüz bir algoritmaya benzemeye başlar. Ama bu süreç hata tespitini programın kenarlarına iter: kendi istisnalarınızı fırlatabilmek için dış API'leri sarmalarsınız ve yarıda kesilen hesaplamalarla ilgilenmek için kodunuzun üstünde bir yakalayıcı tanımlarsınız. Feathers'a göre bu çoğu zaman harika bir yaklaşımdır, ama işi yarıda kesmek istemeyebileceğiniz zamanlar vardır (7. bölüm Hata Yönetimi, Michael Feathers: Normal Akışı Tanımlayın, [sayfa 109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js)).
- **Yemek giderleri.** Bir faturalama uygulamasında giderleri toplayan kodda, yemekler gider olarak bildirildiyse toplama katılır; bildirilmediyse çalışan o gün için günlük harcırah alır. Kod bu durumu `MealExpensesNotFound` istisnasını yakalayarak ele alır. Feathers'a göre istisna mantığı karıştırır; özel durumla uğraşmak zorunda kalmasaydık kod çok daha basit görünürdü [sayfa 109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js).
- **`PerDiemMealExpenses`.** `ExpenseReportDAO`, her zaman bir `MealExpenses` nesnesi döndürecek biçimde değiştirilir. Yemek gideri yoksa, toplam olarak günlük harcırahı döndüren bir nesne gelir: `PerDiemMealExpenses`. Böylece `try/catch` kalkar ve kod iki satıra iner [sayfa 109–110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js).

  ```java
  MealExpenses expenses = expenseReportDAO.getMeals(employee.getID());
  m_total += expenses.getTotal();
  ```

- **Özel Durum Deseni.** Buna Özel Durum Deseni denir; kitap kaynak olarak Fowler'ı gösterir [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js).

## Plan yaparken

- Bu `catch`, yemek giderinin bildirilmemesi gibi, işin sürmesi istenen bir durumu mu ele alıyor? [sayfa 109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js)
- Burada işi yarıda kesmek mi isteniyor, yoksa akışın sürmesi mi? [sayfa 109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js)
- Özel durum, her zaman bir nesne döndürülerek ve davranışı o nesneye alınarak ele alınabilir mi? [sayfa 110](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-110.js)

## Çiğnendiğini gösteren işaretler

- `MealExpensesNotFound` yakalanıp günlük harcırahın eklenmesi gibi, işin yarıda kesilmesi istenmeyen bir durumu ele alan `catch`; Feathers'a göre bu istisna mantığı karıştırır [sayfa 109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js).

## Aşırıya kaçma

- Hata tespitini kenarlara itip yarıda kalan hesaplamayı yukarıdaki bir yakalayıcıda ele almak çoğu zaman harika bir yaklaşımdır; Feathers bunun karşısına işi yarıda kesmek istemeyebileceğiniz bazı zamanları koyar [sayfa 109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js).
