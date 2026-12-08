---
type: Tutum
title: Sezgisel kurallarla düşün
description: Kokular, sezgisel kurallar ve sayılar karar vermez, karar için işaret verir; her değişikliğin gerekçesini bil ve kurallar çatıştığında bağlama göre karar ver.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar: giriş, Fonksiyonlar: Çok Fazla Argüman, Genel Kurallar: Sınırlarda Yanlış Davranış, Tekrar, Karartılmış Niyet, Sonuç (sayfa 285–295, 314); 1. bölüm Temiz Kod: Temiz Kod Sanatı mı?, Sonuç (sayfa 6–7, 15); 3. bölüm Fonksiyonlar (sayfa 34, 40); 5. bölüm Biçimlendirme (sayfa 76–77, 85–86); 10. bölüm Sınıflar (Jeff Langr ile) (sayfa 136–138); 12. bölüm Ortaya Çıkış (Jeff Langr) (sayfa 172, 176); 15. bölüm JUnit'in İç Yapısı (sayfa 260); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 275–281)"
generated: { by: "claude/opus-5.5", at: "2026-11-30T10:54:22Z" }
status: draft
---

## Ders

**Temiz kod bir kural listesini izleyerek yazılmaz. Kokular ve sezgisel kurallar bir değer sistemini ima eder.**

Kokular ve sezgisel kurallar, Martin'in yeniden düzenlerken bir değişikliği neden yaptığını not ettiği gerekçelerdir [sayfa 286](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-286.js). ◇ Onları bağlama göre tartan bir geliştiricinin elinde işe yararlar.

## Kitap ne diyor?

- **Liste gerekçelerden doğdu.** Martin her değişiklikte kendine neden yaptığını sordu ve gerekçeyi yazdı [sayfa 286](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-286.js).
- **Kuralları öğrenmek seni zanaatkâr yapmaz.** Temiz kod kurallar izlenerek yazılmaz. Profesyonellik, disiplini süren değerlerden gelir. Liste tam değildir, bir değer sistemini ima eder (17. bölüm, Sonuç, [sayfa 314](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-314.js)).
- **İyiyi tanımak, yazabilmek değildir.** Temiz kod yazmak, emekle kazanılan bir "kod duyusu" ister. Kitap bunu veremeyeceğini söyler ve pratik yapmayı öğütler [sayfa 6–7](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-6.js), [sayfa 15](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-15.js).
- **Sayılar yasa değildir, çekinceyle verilir.**
  - Fonksiyon uzunluğu için Martin araştırma kaynağı gösteremez, kendi deneyimine dayanır. Fonksiyon "neredeyse hiç" 20 satıra varmamalıdır [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js).
  - Dosya ve satır sayıları yedi projenin incelenmesinden gelir [sayfa 76](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-76.js), [sayfa 85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js).
  - Dosyalar tipik olarak 200 satır, üst sınır 500 satır olabilir. Bu katı bir kural değil, "çok arzu edilen" bir hedeftir [sayfa 77](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-77.js).
  - 80 karakterlik satır sınırı biraz keyfîdir. Martin kendi sınırını 120 koyar [sayfa 85–86](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js).
  - Üç argümandan mümkünse kaçınılır. Üçten fazlası çok özel bir gerekçe ister [sayfa 40](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-40.js).
- **Sınıf satırla değil sorumlulukla ölçülür.** Beş metotlu bir sınıf bile fazla sorumluluk taşıyabilir [sayfa 136–138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js).
- **Kurallar çatışabilir, karar bağlamdadır.** SerialDate'te bir tabloyu taşımak bir kuralı çiğner, ötekini sağlar. Martin kararı belirleyen gerekçeyi açıkça yazar [sayfa 275](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-275.js). Bir adımında "fazla zekice" davrandığını da kabul eder [sayfa 281](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-281.js).

## Plan yaparken

- Bu değişiklik hangi kokuya ya da kurala cevap veriyor ve gerekçesi ne? Kural adı tek başına yetmez [sayfa 286](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-286.js).
- Bir eşik aşıldıysa (satır, argüman, dosya boyutu) gerçek bir sorun mu var, yoksa yalnızca bir sayı mı? Sınıflarda sorumlulukları say [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js), [sayfa 77](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-77.js), [sayfa 136](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-136.js).
- İki kural ters yönde çekiyor mu? Kararı neyin belirlediğini yaz [sayfa 275](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-275.js).
- Düzeltme uygulandıktan sonra kod hâlâ iyi okunuyor mu, yoksa yeniden mi ele alınmalı? [sayfa 260](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-260.js)
- Çatışmada öncelik sırası: önce testler, sonra tekrar, sonra ifade gücü, en son sınıf ve metot sayısı ([basit tasarımın dört kuralı](simple-design.md), [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js), [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)).

## Çiğnendiğini gösteren işaretler

- Gerekçesini söylemeden yalnızca kural adı anan bir plan [sayfa 286](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-286.js).
- Eşiği geçti ya da kaldı sınavı gibi kullanmak: "her fonksiyon 20 satırın altında olacak". Kitap fonksiyon, dosya ve satır uzunluğu sayılarını çekinceli sözcüklerle verir [sayfa 34](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-34.js), [sayfa 77](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-77.js), [sayfa 85](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-85.js).
- Sınıf büyüklüğünü satır ya da metot sayısıyla ölçmek [sayfa 138](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-138.js).
- Standart öyle dediği için her sınıfa arayüz yazmak ya da minik sınıflar yığmak [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js).
- Sınır durumlarında sezgiye güvenmek (17. bölüm, Genel Kurallar: Sınırlarda Yanlış Davranış, [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)).

## Aşırıya kaçma

- Yargı, her kuralı gevşetmek demek değildir. Kitap bazı kuralları kesin söyler: Üçten fazla argüman "çok şüphelidir" (17. bölüm, Fonksiyonlar: Çok Fazla Argüman, [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js)). Tekrar ciddiye alınmalıdır (17. bölüm, Genel Kurallar: Tekrar, [sayfa 289](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-289.js)).
- ◇ "Eşik bir alarmdır, ölçü değildir" bizim ifademizdir. Kitap "alarm" demez, sayıları çekinceli sözcüklerle verir.

## İlişkiler

- **dayanır:** [Basit tasarımın dört kuralı](simple-design.md) — Kuralların önem sırası, sezgisel kurallar çatıştığında karar verdirir [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js), [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js).
- **hizmet eder:** [Sonraki okuyucu için yaz](write-for-the-next-reader.md) — ◇ Kokuların çoğu okuyucuyu korur. Örnek: Karartılmış Niyet, yazarın niyetini gizleyen kodu anlatır [sayfa 295](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-295.js).
