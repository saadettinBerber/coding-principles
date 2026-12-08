---
type: İlke
title: Bazı yorumlar kapladıkları yeri hak eder
description: Yasal bilgi, bilgilendirme, niyet, netleştirme, sonuç uyarısı, TODO, önem belirtme ve herkese açık API'lerde Javadoc, kitabın gerekli ya da yararlı saydığı yorum türleridir. Ama gerçekten iyi olan tek yorum, yazmamanın bir yolunu bulduğunuz yorumdur; türlerin çoğu için kitap bir kod seçeneği ya da çekince de verir.
tags: [clean-code]
x-book: "Clean Code, 4. bölüm Yorumlar: İyi Yorumlar ve alt başlıkları (sayfa 55–59), Herkese Açık Olmayan Kodda Javadoc (sayfa 71); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 268, 270, 283)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:12:46Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:19:39Z" }
status: stable
---

## Ders

**Bazı yorumlar gerekli ya da yararlıdır. Ama şunu unutmayın: gerçekten iyi olan tek yorum, yazmamanın bir yolunu bulduğunuz yorumdur** [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js).

## Kitap ne diyor?

- **Kapladığı yeri hak eden yorumlar.** Martin, kapladıkları yeri hak ettiğini düşündüğü birkaç yorum türüne bakar (4. bölüm Yorumlar: İyi Yorumlar, [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js)):

  | Başlık | Ne katar | Kitabın çekincesi |
  |---|---|---|
  | Yasal Yorumlar | Kurumsal kodlama standartları bazen yasal nedenlerle belli yorumları zorunlu kılar; her kaynak dosyanın başındaki telif ve yazarlık bildirimleri gerekli ve makuldür [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js). | Böyle yorumlar sözleşme ya da hukuk metni olmamalıdır; mümkünse bütün koşulları yazmak yerine standart bir lisansa ya da başka bir dış belgeye gönderme yapılır [sayfa 56](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-56.js). |
  | Bilgilendirici Yorumlar | Bazen bir yorumla temel bilgi vermek yararlıdır; örneğin bir düzenli ifadenin hangi tarih ve saat biçimini tanıdığını söylemek [sayfa 56](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-56.js). | Mümkünse bilgiyi fonksiyonun adıyla iletmek daha iyidir. Tarih ve saat biçimlerini dönüştüren özel bir sınıf olsaydı yorum büyük olasılıkla gereksiz kalırdı [sayfa 56](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-56.js). |
  | Niyetin Açıklanması | Bazen bir yorum, gerçekleştirim bilgisinin ötesine geçip bir kararın ardındaki niyeti verir. Programcının çözümüne katılmayabilirsiniz, ama en azından ne yapmaya çalıştığını bilirsiniz [sayfa 56](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-56.js). | Kitap bu tür için çekince vermez. |
  | Netleştirme | Bazen belirsiz bir argümanın ya da dönüş değerinin anlamını okunur bir şeye çevirmek yardımcı olur. Standart kütüphanenin parçası ya da değiştiremeyeceğiniz bir kod söz konusuysa yardımcı bir netleştirme yorumu işe yarayabilir [sayfa 57](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-57.js). | Genel olarak argümanı ya da dönüş değerini kendi başına açık yapmanın bir yolunu bulmak daha iyidir. Netleştirme yorumunun yanlış olması ciddi bir risktir; önce daha iyi bir yol olmadığından, sonra yorumun doğru olduğundan daha da büyük özenle emin olunur [sayfa 57](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-57.js). |
  | Sonuçlara Dair Uyarı | Bazen öbür programcıları belli sonuçlara karşı uyarmak yararlıdır. Bir örnekte yorum, uzun süren bir testin neden çalıştırılmaması gerektiğini söyler; öbüründe `SimpleDateFormat`'ın iş parçacığına güvenli olmadığını söyleyen yorum, aşırı istekli bir programcının verimlilik adına statik bir başlatıcı kullanmasını önler [sayfa 58](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-58.js). | Test örneğinde Martin'e göre bugün test, `@Ignore` ve uygun bir açıklayıcı dizgiyle kapatılırdı. `SimpleDateFormat` örneğinde daha iyi çözümler olduğu itirazına hak verebileceğini söyler, ama yorumun burada verildiği hâliyle gayet makul olduğunu ekler [sayfa 58](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-58.js). |
  | TODO Yorumları | Bazen yapılacak işleri `//TODO` yorumu olarak bırakmak makul olabilir. TODO'lar programcının yapılması gerektiğini düşündüğü, ama bir nedenle o anda yapamadığı işlerdir; örneğin eskimiş bir özelliği silmeyi hatırlatmak ya da başkasından bir soruna bakmasını istemek [sayfa 58–59](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-58.js). | TODO, sistemde kötü kod bırakmanın bahanesi değildir. Kodun TODO'larla dolması istenmez; düzenli olarak gözden geçirilir ve kaldırılabilenler kaldırılır [sayfa 59](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-59.js). |
  | Önem Belirtme | Bir yorum, başka türlü önemsiz görünebilecek bir şeyin önemini vurgulamak için kullanılabilir; örneğin `trim()` çağrısının baştaki boşlukları kaldırdığı için gerçekten önemli olduğunu söyleyen yorum [sayfa 59](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-59.js). | Kitap bu tür için çekince vermez. |
  | Herkese Açık API'lerde Javadoc | İyi betimlenmiş herkese açık bir API kadar yardımcı ve tatmin edici bir şey yoktur. Herkese açık bir API yazıyorsanız ona kesinlikle iyi Javadoc'lar yazmalısınız [sayfa 59](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-59.js). | Javadoc'lar da öbür yorumlar kadar yanıltıcı, yerel olmayan ve dürüst olmayan olabilir [sayfa 59](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-59.js). Herkese açık kullanım için yazılmamış kodda ise Javadoc'lar zararlıdır: sistem içindeki sınıf ve fonksiyonlar için Javadoc sayfaları üretmek genellikle yararlı değildir ve Javadoc yorumlarının fazladan resmiyeti gereksiz kalıntı ve dikkat dağıtmadan öte bir şey değildir (Herkese Açık Olmayan Kodda Javadoc, [sayfa 71](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-71.js)). |

- **16. bölümdeki uygulama.** Martin, David Gilbert'ın sınıfı hangi sıkıntıya karşı yazdığını açılış Javadoc'undaki yorumun iyi açıkladığını söyler (16. bölüm SerialDate'i Yeniden Düzenleme, [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js)). Ele alınması gereken yasal konular olduğu için telif ve lisans yorumlarının yerinde kalması gerektiğini kabul eder [sayfa 270](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-270.js). Uzun süredir güncelliğini yitirmiş açılış yorumunu ise kısaltıp iyileştirir [sayfa 283](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-283.js).

## Plan yaparken

- Bu yorumu yazmamanın bir yolu var mı? Yazılacaksa, kitabın kapladığı yeri hak ettiğini düşündüğü türlerden birine benziyor mu: yasal bilgi, bilgilendirme, niyet, netleştirme, sonuç uyarısı, TODO, önem belirtme ya da herkese açık API belgesi? [sayfa 55](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-55.js)
- Bilgilendirici bir yorum yazılacaksa, aynı bilgi fonksiyonun adıyla ya da ayrı bir sınıfla taşınabilir mi? [sayfa 56](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-56.js)
- Netleştirme yorumu yazılacaksa, söz konusu kod değiştirilemez mi ve yorumun doğruluğu nasıl denetlenecek? [sayfa 57](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-57.js)
- Bırakılacak TODO, kötü kodu bırakmanın bahanesi mi? [sayfa 59](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-59.js)

## Çiğnendiğini gösteren işaretler

- Bütün koşulları yorumda taşıyan uzun yasal metinler [sayfa 56](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-56.js).
- Doğruluğunu denetlemek zor olduğu için ciddi risk taşıyan netleştirme yorumları [sayfa 57](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-57.js).
- TODO'larla dolu kod ya da kötü kodun bahanesi yapılan TODO [sayfa 59](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-59.js).
- Sistem içindeki, herkese açık olmayan sınıf ve fonksiyonlar için yazılmış resmî Javadoc yorumları [sayfa 71](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-71.js).

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Niyeti açıklayan yorumda programcının çözümüne katılmayabilirsiniz, ama en azından ne yapmaya çalıştığını bilirsiniz [sayfa 56](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-56.js).
