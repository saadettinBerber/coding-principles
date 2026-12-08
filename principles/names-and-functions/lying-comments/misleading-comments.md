---
type: İlke
title: Yorum kesin ve açık yazılır
description: Bazen en iyi niyetle yazılmış bir yorum doğru olacak kadar kesin değildir; okunması koddan zor bu ince yanlış bilgi, öbür programcının fonksiyonu yanlış beklentiyle çağırmasına yol açabilir. Anlamı için başka bir modüle bakmayı gerektiren yorum iletişim kuramamıştır; bir yorumun kendi açıklamasına ihtiyaç duyması da yazıktır. Yazmaya değer bir yorum iyi yazılmaya da değer.
tags: [clean-code]
x-book: "Clean Code, 4. bölüm Yorumlar: Mırıldanma (sayfa 59–60), Yanıltıcı Yorumlar (sayfa 63), Bariz Olmayan Bağlantı (sayfa 70); 17. bölüm Kokular ve Sezgisel Kurallar, Yorumlar: Kötü Yazılmış Yorum (sayfa 287)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:29:49Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:40:27Z" }
status: stable
---

## Ders

**Bazen bir programcı, en iyi niyetle, yorumunda doğru olacak kadar kesin olmayan bir ifade kullanır** [sayfa 63](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-63.js).

## Kitap ne diyor?

- **`waitForClose` örneği.** Fonksiyonun başlık yorumu, metodun `this.closed` true olduğunda döndüğünü söyler [sayfa 60](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-60.js). Oysa metot `this.closed` true hâle gelir gelmez dönmez: `this.closed` zaten true ise döner, değilse kör bir zaman aşımı boyunca bekler ve `this.closed` hâlâ true değilse istisna fırlatır. Okunması kodun gövdesinden zor bir yorumdaki bu ince yanlış bilgi, başka bir programcının fonksiyonu `this.closed` true olur olmaz döneceği beklentisiyle çağırmasına yol açabilir. O programcı da kendini, kodunun neden bu kadar yavaş çalıştığını anlamaya çalıştığı bir hata ayıklama oturumunda bulur (4. bölüm Yorumlar: Yanıltıcı Yorumlar, [sayfa 63](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-63.js)).
- **Mırıldanma.** Sırf öyle hissettiğiniz ya da süreç istediği için yorum eklemek kötü bir çözümdür. Yorum yazmaya karar verirseniz, onun yazabileceğiniz en iyi yorum olması için gereken zamanı harcayın (Mırıldanma, [sayfa 59](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-59.js)). FitNesse'teki bir örnekte boş bir `catch` bloğundaki "No properties files means all defaults are loaded" yorumu, varsayılanları kimin yüklediği gibi soruları cevapsız bırakır. Anlamını bulmak için başka bir modüle bakmayı gerektiren her yorum iletişim kuramamıştır ve kapladığı yeri hak etmez [sayfa 60](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-60.js).
- **Bariz olmayan bağlantı.** Yorum ile anlattığı kod arasındaki bağlantı açık olmalıdır. `pngBytes` dizisinin boyutunu anlatan yorum; filtre baytının ne olduğu, +1 ile mi *3 ile mi ilgili olduğu, bir pikselin bir bayt olup olmadığı ve neden 200 eklendiği gibi soruları cevapsız bırakır. Yorumun amacı kendini açıklamayan kodu açıklamaktır; bir yorumun kendi açıklamasına ihtiyaç duyması yazıktır (Bariz Olmayan Bağlantı, [sayfa 70](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-70.js)).
- **Kötü yazılmış yorum.** 17. bölüme göre yazmaya değer bir yorum iyi yazılmaya da değer. Yorum yazacaksanız onun yazabileceğiniz en iyi yorum olması için zaman ayırın: sözcüklerinizi özenle seçin, dil bilgisini ve noktalamayı doğru kullanın, lafı uzatmayın, apaçık olanı söylemeyin, kısa tutun (17. bölüm, Yorumlar: Kötü Yazılmış Yorum, [sayfa 287](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-287.js)).

## Plan yaparken

- Yorum, kodun davranışını tam olarak mı söylüyor? Örneğin "true olduğunda döner" derken, kodun "zaten true ise döner, değilse zaman aşımını bekler" davranışını gizliyor mu? [sayfa 63](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-63.js)
- Yorumun anlamı başka bir modüle bakmadan anlaşılıyor mu? [sayfa 60](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-60.js)
- Yorum ile anlattığı kod arasındaki bağlantı okuyucuya açık mı? [sayfa 70](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-70.js)
- Yorum yazılacaksa, yazılabilecek en iyi yorum olması için zaman ayrıldı mı? [sayfa 59](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-59.js), [sayfa 287](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-287.js)

## Çiğnendiğini gösteren işaretler

- Kodun davranışından ince biçimde ayrılan ve okunması koddan zor bir yorum [sayfa 63](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-63.js).
- Anlamı için başka bir modüle bakmayı gerektiren yorum [sayfa 60](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-60.js).
- Okuyucuda cevapsız sorular bırakan, kendisi açıklama isteyen yorum [sayfa 70](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-70.js).
- Sırf öyle hissedildiği ya da süreç istediği için eklenmiş yorum [sayfa 59](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-59.js).

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — İnce bir yanlış bilgi, başka bir programcının fonksiyonu yanlış beklentiyle çağırıp hata ayıklamaya düşmesine yol açabilir [sayfa 63](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-63.js).
