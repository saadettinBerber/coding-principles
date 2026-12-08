---
type: İlke
title: Ölü kod silinir
description: Ölü kod çalıştırılmayan koddur; tasarım değiştikçe tam olarak güncellenmez, zamanla kokar. Hiç çağrılmayan metotlar, kullanılmayan değişkenler ve benzeri karmaşa silinir; kaynak kod denetim sistemi silinen kodu hâlâ hatırlar.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Ölü Kod (sayfa 292), Karmaşa (sayfa 293); Fonksiyonlar: Ölü Fonksiyon (sayfa 288); 15. bölüm JUnit'in İç Yapısı (sayfa 262); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 268, 275, 281)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:22:59Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T13:32:25Z" }
status: stable
---

## Ders

**Ölü kod bulduğunuzda doğru olanı yapın: ona düzgün bir cenaze töreni yapıp sistemden silin** [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js).

## Kitap ne diyor?

- **Nerede bulunur.** Ölü kod çalıştırılmayan koddur. Gerçekleşmesi olanaksız bir koşulu sınayan `if`'in gövdesinde, hiç istisna fırlatmayan bir `try`'ın `catch` bloğunda, hiç çağrılmayan küçük yardımcı metotlarda ya da hiç gerçekleşmeyen `switch/case` durumlarında bulunur (17. bölüm, Genel Kurallar: Ölü Kod, [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js)).
- **Neden kokar.** Ölü kod bir süre sonra kokmaya başlar; ne kadar eskiyse koku o kadar ağırlaşır. Çünkü tasarım değiştiğinde ölü kod tam olarak güncellenmez. Hâlâ derlenir, ama yeni kurallara ve geleneklere uymaz; sistemin farklı olduğu bir zamanda yazılmıştır [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js).
- **Ölü fonksiyon.** Hiç çağrılmayan metotlar atılmalıdır. Ölü kodu ortalıkta tutmak israftır. Fonksiyonu silmekten korkmayın; kaynak kod denetim sisteminiz onu hâlâ hatırlar (Fonksiyonlar: Ölü Fonksiyon, [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js)).
- **Karmaşa.** Hiçbir gerçekleştirimi olmayan bir varsayılan kurucu, kullanılmayan değişkenler, hiç çağrılmayan fonksiyonlar ve bilgi katmayan yorumlar karmaşadır ve kaldırılmalıdır. Kaynak dosyalar temiz, iyi düzenlenmiş ve karmaşadan arınmış tutulur (Genel Kurallar: Karmaşa, [sayfa 293](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-293.js)).
- **İşlevsiz `if`.** 15. bölümde Martin +1'leri kaldırırken `compactString`'teki bir `if`'in değişiklikten önce işlevsiz olduğunu görür, çünkü `suffixIndex` hiçbir zaman birden küçük olamıyordu. İki `if`'i yoruma alıp testleri çalıştırır; testler geçince gereksiz `if`'leri kaldırarak fonksiyonu çok daha basit hâle getirir (15. bölüm JUnit'in İç Yapısı, [sayfa 262](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-262.js)).
- **Silmeden önce kullanım.** 16. bölümde Martin bir metodun kullanım yerlerini arayıp kullanılmadığını görür [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js); bir tabloyu çerçevenin hiçbir yerinde kullanılmadığı için siler [sayfa 275](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-275.js). `weekInMonthToString` metodunu bir dizi yeniden düzenlemeyle silip çağıranlarını `weekInMonth` sayıcısının `toString` metoduna yönlendirdikten sonra, bu fonksiyonun tek kullanıcılarının kendi değiştirdiği testler olduğunu fark eder; "biraz fazla zekice" davrandığını söyler ve testleri de siler. Ardından `relativeToString`'i testlerden başka kimsenin çağırmadığını belirleyince fonksiyonu ve testlerini doğrudan siler (16. bölüm SerialDate'i Yeniden Düzenleme, [sayfa 281](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-281.js)).

## Plan yaparken

- Değiştirilecek kod hâlâ kullanılıyor mu, yoksa silinebilir mi? [sayfa 268](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-268.js), [sayfa 281](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-281.js)
- Değişiklikten sonra hiç çağrılmayan bir metot, gerçekleşmesi olanaksız bir koşul ya da hiç gerçekleşmeyen bir switch durumu kalıyor mu? [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js)

## Çiğnendiğini gösteren işaretler

- Gerçekleşmesi olanaksız bir koşulun gövdesi ya da hiç istisna fırlatmayan bir `try`'ın `catch` bloğu [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js).
- Hiç çağrılmayan metotlar ve kullanılmayan değişkenler [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js), [sayfa 293](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-293.js).
- Gerçekleştirimi olmayan bir varsayılan kurucu [sayfa 293](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-293.js).
