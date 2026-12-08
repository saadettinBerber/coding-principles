---
type: İlke
title: İstisna bağlam taşır ve çağıranın ihtiyacına göre tanımlanır
description: Her istisna hatanın kaynağını ve yerini belirlemeye yetecek bağlam sağlamalıdır; yığın izi başarısız işlemin amacını söyleyemez. Uygulamada istisna sınıfı tanımlarken en önemli kaygı nasıl yakalanacakları olmalıdır. Çoğu zaman bir kod alanı için tek istisna sınıfı yeterlidir.
tags: [clean-code]
x-book: "Clean Code, 7. bölüm Hata Yönetimi (Michael Feathers): İstisnalarla Birlikte Bağlam Sağlayın (sayfa 107), İstisna Sınıflarını Çağıranın İhtiyaçlarına Göre Tanımlayın (sayfa 107–109); 14. bölüm Ardışık İyileştirme (sayfa 196, 239, 242)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:46:00Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:04:32Z" }
status: stable
---

## Ders

**Fırlattığınız her istisna, hatanın kaynağını ve yerini belirlemeye yetecek bağlam sağlamalıdır** [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js). **Bir uygulamada istisna sınıfları tanımlarken en önemli kaygımız, onların nasıl yakalanacağı olmalıdır** [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js).

## Kitap ne diyor?

- **Yığın izi yetmez.** Java'da her istisnadan bir yığın izi alınabilir, ama yığın izi başarısız işlemin amacını söyleyemez. Bilgilendirici hata iletileri oluşturup istisnalarla birlikte geçirin: başarısız işlemi ve hatanın türünü belirtin. Uygulamada günlük tutuluyorsa, `catch`'te hatayı günlüğe yazabilmeye yetecek bilgiyi geçirin (7. bölüm Hata Yönetimi, Michael Feathers: İstisnalarla Birlikte Bağlam Sağlayın, [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)).
- **Sınıflandırma.** Hataları sınıflandırmanın birçok yolu vardır: kaynağına göre, yani hangi bileşenden geldiğine göre, ya da türüne göre, yani cihaz, ağ ya da programlama hatası olmasına göre. Ama istisna sınıflarını tanımlarken en önemli kaygı nasıl yakalanacakları olmalıdır (İstisna Sınıflarını Çağıranın İhtiyaçlarına Göre Tanımlayın, [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)).
- **`ACMEPort` örneği.** Üçüncü taraf bir kütüphaneyi çağıran kod, fırlatılabilecek üç istisnayı ayrı ayrı yakalar ve her `catch`'te hemen hemen aynı işi yapar. Feathers'a göre bu tekrar şaşırtıcı değildir: çoğu istisna durumunda yapılan iş, asıl neden ne olursa olsun görece standarttır; hata kaydedilir ve işin sürebildiğinden emin olunur [sayfa 108](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-108.js).
- **`LocalPort` sarmalayıcısı.** Yapılan iş istisnadan bağımsız olarak kabaca aynı olduğu için, çağrılan API sarmalanıp ortak bir istisna türü döndürmesi sağlanarak kod epey sadeleştirilebilir. `LocalPort`, `ACMEPort` sınıfının fırlattığı istisnaları yakalayıp `PortDeviceFailure`'a çeviren basit bir sarmalayıcıdır; çağıran kod tek bir `catch` yazar [sayfa 108](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-108.js).
- **Sarmalamanın kazancı.** Feathers'a göre üçüncü taraf API'leri sarmalamak en iyi uygulamalardan biridir. Ona bağımlılık en aza iner ve ileride çok bedel ödemeden başka bir kütüphaneye geçilebilir; kendi kodunuzu test ederken üçüncü taraf çağrıları taklit etmek kolaylaşır; belli bir satıcının API tasarım kararlarına bağlı kalınmaz [sayfa 109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js).
- **Kaç istisna sınıfı.** Belli bir kod alanı için çoğu zaman tek bir istisna sınıfı yeterlidir; hataları istisnayla gönderilen bilgi ayırt edebilir. Farklı sınıfları yalnızca bir istisnayı yakalayıp ötekinin geçmesine izin vermek istediğiniz zamanlar varsa kullanın [sayfa 109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js).
- **14. bölümdeki uygulama.** Martin'e göre `Args` örneğindeki istisna kodu çirkindir ve aslında `Args` sınıfına ait değildir; `Args`'ın dışarı fırlattığı `ParseException` da aslında `Args`'a ait değildir. Bu yüzden bütün istisnaları tek bir `ArgsException` sınıfında birleştirip kendi modülüne taşır (14. bölüm Ardışık İyileştirme, [sayfa 239](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-239.js)). Sonunda `Args`'ın fırlattığı tek istisna `ArgsException` olur [sayfa 242](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-242.js). ◇ Hangi argümanda hata çıktığı bilgisi, istisna yukarı çıkarken `setErrorArgumentId` ile eklenir; kod bu yolla istisnaya bağlam katar [sayfa 196](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-196.js).

## Plan yaparken

- Fırlatılacak istisna, başarısız işlemi ve hatanın türünü söyleyen bir ileti taşıyor mu? [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)
- İstisna sınıfları, çağıranın onları nasıl yakalayacağına göre mi tanımlanıyor? [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)
- Çağıran her istisnada aynı işi mi yapacak? Öyleyse çağrılan API ortak bir istisna türü veren bir sarmalayıcıya alınabilir mi? [sayfa 108](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-108.js)
- Ayrı bir istisna sınıfı gerçekten gerekli mi, yoksa hataları istisnayla gönderilen bilgi mi ayırt eder? [sayfa 109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js)

## Çiğnendiğini gösteren işaretler

- Hemen hemen aynı işi yapan art arda `catch` blokları [sayfa 108](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-108.js).
- Başarısız işlemin amacını söylemeyen, yalnızca yığın izine kalan istisna [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js).

## Aşırıya kaçma

- Tek istisna sınıfı çoğu zaman yeterlidir, her zaman değil: bir istisnayı yakalayıp ötekinin geçmesine izin vermek istenen zamanlar varsa farklı sınıflar kullanılır [sayfa 109](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-109.js).

## İlişkiler

- **hizmet eder:** [Tekrar, kaçırılmış bir soyutlama fırsatıdır](../duplication-and-dead-code/duplication-is-missed-abstraction.md) — Feathers'a göre üç `catch` bloğu çok tekrar içerir; API'yi ortak bir istisna türü veren bir sarmalayıcıya almak kodu epey sadeleştirir [sayfa 108](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-108.js).
