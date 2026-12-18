---
type: İlke
title: Kirli test, hiç test olmamasından iyi değildir
description: Testler üretim koduyla birlikte değişmek zorundadır; kirli test zor değişir, yük sayılır ve sonunda atılır. Test kodu ikinci sınıf değildir, üretim kodu kadar temiz tutulur; farklı olabilecek olan genellikle bellek ve işlemci verimliliğidir, hiçbir zaman temizlik değildir.
tags: [clean-code]
x-book: "Clean Code, 9. bölüm Birim Testleri: Testleri Temiz Tutmak, Testler -likleri Mümkün Kılar, Çifte Standart (sayfa 123–124, 127, 130)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T20:45:13Z" }
verified: { by: "human:aliasimcoskun", at: "2026-12-17T21:08:18Z" }
status: stable
---

## Ders

**Kirli testlere sahip olmak, hiç teste sahip olmamakla eşdeğerdir, hatta ondan kötüdür** [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js). Test kodu ikinci sınıf vatandaş değildir. Düşünce, tasarım ve özen ister ve üretim kodu kadar temiz tutulmalıdır [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).

## Kitap ne diyor?

- **"Çabuk ve kirli."** Martin'in koçluk yaptığı bir ekip, test kodunu üretim kodunun kalite standartlarında tutmamaya açıkça karar vermişti. Değişkenlerin iyi adlandırılması, test fonksiyonlarının kısa ve açıklayıcı olması, test kodunun iyi tasarlanması beklenmiyordu. Test kodu çalıştığı ve üretim kodunu kapsadığı sürece yeterli sayılıyordu (9. bölüm Birim Testleri: Testleri Temiz Tutmak, [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js)).
- **Karar neden cazip?** Atılan testlerden otomatik birim testi paketine geçmek dev bir adımdır. Bu yüzden kirli testi hiç testten iyi saymak akla yatkın gelebilir [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).
- **Kirli test zor değişir.** Testler üretim koduyla birlikte değişmek zorundadır ve kirlendikçe onları değiştirmek zorlaşır. Ekipte yeni test eklemek yeni üretim kodundan uzun sürmeye, kırılan eski testleri geçirmek zorlaşmaya başladı. Testler bir yük gibi görüldü [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).
- **Ekip paketi atmak zorunda kaldı.** Bakım maliyeti her sürümde büyüdü ve büyüyen tahminlerin suçu testlere yüklendi. Sonunda ekip test paketini tümüyle atmak zorunda kaldı [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).
- **Testsiz kalınca kod çürüdü.** Değişikliklerin başka yerleri bozmadığını doğrulayamayan ekipte kusurlar arttı. Ekip değişiklikten korkup üretim kodunu temizlemeyi bıraktı ve kod çürüdü [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).
- **Başarısızlığın tohumu.** Test çabası ekibi yüzüstü bıraktı. Ama başarısızlığın tohumunu atan, testlerin dağınık olmasına izin verme kararıydı. Martin, testler temiz tutulsaydı çabanın başarısız olmayacağını söyler. Bunu, temiz birim testleriyle başarılı olmuş pek çok ekipte yer almasına ve bu ekiplere koçluk yapmasına dayandırır [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js).

## Plan yaparken

- Plandaki test kodu, üretim kodunun ad, boyut ve tasarım ölçütlerine tabi mi? [sayfa 123–124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js)
- ◇ Pakete yeni bir test eklemek, onu geçirecek üretim kodunu yazmaktan uzun sürüyorsa plan önce test kodunun temizlenmesini içeriyor mu? Kitap bu durumu kirli testin sonucu olarak anlatır [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js). Önce temizlemek bizim çıkarımımızdır.

## Çiğnendiğini gösteren işaretler

- Parolası "çabuk ve kirli" olan test kodu: kötü adlandırılmış değişkenler, uzun ve açıklayıcı olmayan test fonksiyonları [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).
- Pakete yeni test eklemenin, yeni üretim kodunu yazmaktan uzun sürmesi [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).
- Üretim kodu değişince kırılan ve yeniden geçirilmesi zor eski testler [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).
- Büyüyen tahminlerin suçunun testlere yüklenmesi [sayfa 123](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-123.js).

## Aşırıya kaçma

- Aynı temizlik, aynı verimlilik demek değildir. Martin bir bakıma bölümün başındaki ekibin haklı olduğunu söyler: Test arayüzünün kodu için mühendislik standartları gerçekten farklıdır. Bu kod yine basit, öz ve anlatımlı olmalıdır, ama üretim kodu kadar verimli olmak zorunda değildir, çünkü test ortamında çalışır (Çifte Standart, [sayfa 127](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-127.js)). Test ortamında uygun olup üretimde yapılmayacak şeyler genellikle bellek ve işlemci verimliliğiyle ilgilidir, hiçbir zaman temizlikle ilgili değildir [sayfa 130](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-130.js).

## İlişkiler

- **dayanır:** [Testler değişimi mümkün kılar](tests-enable-change.md) — Testleri temiz tutmazsanız onları kaybedersiniz; onlar olmadan da üretim kodunu esnek tutan şeyin ta kendisini kaybedersiniz (Testler -likleri Mümkün Kılar, [sayfa 124](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-124.js)).
