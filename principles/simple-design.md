---
type: Kural seti
title: Basit tasarımın dört kuralı
description: Kent Beck'in önem sırasıyla dört kuralı; tüm testleri çalıştırır, tekrar içermez, programcının niyetini ifade eder, sınıf ve metot sayısını en aza indirir.
tags: [clean-code]
x-book: "Clean Code, 12. bölüm Ortaya Çıkış (Jeff Langr) (sayfa 171–176)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T10:54:22Z" }
status: draft
---

## Ders

**Çalışırken uyulan dört basit kural, iyi tasarımın ortaya çıkmasını kolaylaştırır. Kurallar önem sırasıyla verilir.**

Bölümü Jeff Langr yazmıştır, kurallar Kent Beck'e aittir [sayfa 171](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-171.js), [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js). Yazarlara göre kurallar, iyi tasarlanmış yazılım yaratmaya önemli ölçüde yardım eder. Tek sorumluluk ve bağımlılığın tersine çevrilmesi gibi ilkeleri uygulamayı da kolaylaştırabilir [sayfa 171](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-171.js).

## Dört kural

1. **Tüm testleri çalıştırır.** Tasarım her şeyden önce amaçlandığı gibi çalışan bir sistem üretmelidir. Doğrulanamayan bir sistemin hiç yayına alınmaması gerektiği söylenebilir (Basit Tasarım Kuralı 1, [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js)).
2. **Tekrar içermez.** Tekrar, iyi tasarlanmış bir sistemin baş düşmanıdır. Ek iş, ek risk ve gereksiz karmaşıklık demektir (Tekrar Olmaması, [sayfa 173](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-173.js)).
3. **Programcının niyetini ifade eder.** İyi adlar, küçük sınıf ve fonksiyonlar, tasarım kalıbı adları gibi standart adlandırma ve iyi yazılmış testlerle. En önemli yolu denemektir: daha iyi adlar seçmek, büyük fonksiyonları bölmek, yaratılan şeye özen göstermek (İfade Gücü, [sayfa 175–176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js)).
4. **Sınıf ve metot sayısını en aza indirir.** En düşük önceliklidir. Tekrarı silmek, ifade gücü ve tek sorumluluk gibi temel kavramlar bile aşırıya götürülüp minik sınıf ve metot yığını üretebilir (Küçük Sınıflar ve Metotlar, [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)).

## Kitap ne diyor?

- **Test edilebilirlik tasarımı yönlendirir.** Test edilebilir bir sistem küçük ve tek amaçlı sınıflara gider. Sıkı bağ test yazmayı zorlaştırır. Bu yüzden test yazdıkça bağımlılığın tersine çevrilmesi, bağımlılık enjeksiyonu, arayüz ve soyutlama kullanılır. Sonuç düşük bağ ve yüksek uyumdur [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).
- **İkinci, üçüncü ve dördüncü kural yeniden düzenleme adımıdır.** Her birkaç satırdan sonra durulur ve tasarımın bozulup bozulmadığına bakılır. Bozulduysa temizlenir ve testler koşturulur. Testler, temizliğin kodu bozacağı korkusunu kaldırır [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).
- **Tekrarın biçimleri.** Aynı satırlar, birbirine benzetilebilecek satırlar ve uygulama tekrarı. Uygulama tekrarına örnek: `isEmpty()` için ayrı bir boolean tutmak yerine `size()`'a bakmak [sayfa 173](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-173.js). Küçük ölçekte ortak kısmı çıkarmak, tek sorumluluk ihlallerini görünür kılar. Üst düzey tekrar için Şablon Metot (Template Method) kalıbı kullanılır [sayfa 174](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-174.js).
- **Deneyimin yerini tutmaz.** Basit pratikler deneyimin yerini tutamaz. Ama onlar onlarca yıllık deneyimin damıtılmış hâlidir. Yıllarca öğrenilecek ilkelere uymayı kolaylaştırır (Sonuç, [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)).

## Plan yaparken

- Planlanan davranış, her seferinde koşan testlerle doğrulanabiliyor mu? [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js)
- Bir sınıf zor test ediliyorsa sıkı bağ ya da karışık sorumluluk var mı? [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js)
- Kod eklemeden önce aynı satır, benzer satır ve uygulama tekrarı arandı mı? [sayfa 173](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-173.js)
- Sınıf ve metot sayısını azaltmak, ancak ilk üç kural sağlandıktan sonra mı düşünülüyor? Alışkanlıkla her sınıfa arayüz yazılmaz [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js).

## Çiğnendiğini gösteren işaretler

- Sürekli koşan testlerle doğrulanamayan davranış [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).
- Kopyalanıp yapıştırılmış bloklar ya da aynı bilginin iki ayrı uygulaması [sayfa 173](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-173.js).
- Sorumluluklarıyla okuyucuyu şaşırtan adlar [sayfa 175](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js).
- Her sınıfa arayüz isteyen ya da veri ile davranışı her zaman ayrı sınıflara bölen standartlar [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js).

## Aşırıya kaçma

- Tekrarı silmek, ifade gücü ve tek sorumluluk bile aşırıya götürülebilir. Böyle bir dogmaya direnilir, pragmatik olunur [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js).

## İlişkiler

- **dayanır:** [Testlere aynı özeni göster](give-tests-the-same-care.md) — Birinci kural testlerdir. İkinci, üçüncü ve dördüncü kuralın güvencesi onlardır [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).
- **hizmet eder:** [Sonraki okuyucu için yaz](write-for-the-next-reader.md) — Üçüncü kural niyeti ifade etmektir. Kodu bir sonra okuyacak olan büyük ihtimalle yazarın kendisidir [sayfa 175–176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-175.js).
