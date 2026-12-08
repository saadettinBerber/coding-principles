---
type: İlke
title: Küçük fonksiyon temizlerken ortaya çıkar
description: Martin bu kurallara uyan fonksiyonları baştan yazmaz; uzun ve karışık ilk taslağı, testler geçmeye devam ederken böler, adlandırır, tekrarını ayıklar ve sıralar. Fonksiyon, nasıl çalıştığı anlaşılmadan bitmiş sayılmaz.
tags: [clean-code]
x-book: "Clean Code, 3. bölüm Fonksiyonlar: Böyle Fonksiyonları Nasıl Yazarsınız? (sayfa 49); 14. bölüm Ardışık İyileştirme: Bunu Nasıl Başardım? (sayfa 200–201); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Algoritmayı Anlayın (sayfa 297–298)"
generated: { by: "claude/opus-5.5", at: "2026-12-04T12:34:35Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-04T12:47:17Z" }
status: stable
---

## Ders

**Martin bu bölümdeki kurallara uyan fonksiyonları baştan öyle yazmaz ve kimsenin yazabileceğini de sanmaz** [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js). Önce uzun ve karışık bir taslak çıkar, sonra testler geçmeye devam ederken temizlenir [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js). 14. bölümde Martin bunu bütün kod için söyler: temiz kod yazmak için önce kirli kod yazılır, sonra temizlenir; temiz ve zarif programların tek seferde yazılması beklenmez [sayfa 200](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-200.js).

## Kitap ne diyor?

- **Yazı gibi.** Yazılım yazmak başka her yazı türü gibidir: önce düşünceler yazılır, sonra iyi okunana kadar düzeltilir. İlk taslak beceriksiz ve dağınık olabilir (3. bölüm, Böyle Fonksiyonları Nasıl Yazarsınız?, [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js)).
- **Martin'in ilk taslağı.** Martin fonksiyon yazdığında ortaya uzun ve karmaşık şeyler çıkar: bol girinti, iç içe döngüler, uzun argüman listeleri, gelişigüzel adlar ve tekrar eden kod. Ama bu beceriksiz satırların her birini kapsayan bir birim testi takımı da vardır [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js).
- **Temizlik adımları.** Sonra kodu yoğurur ve inceltir: fonksiyonları ayırır, adları değiştirir, tekrarı ayıklar, metotları küçültür ve yeniden sıralar, bazen bütün sınıfları ayırır. Bunları yaparken testlerin geçmeye devam etmesini sağlar [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js).
- **Geçen test yetmez.** Programlama çoğu zaman bir keşiftir: bir şey, düşünülebilen testleri geçene kadar kurcalanır. Bunda yanlış bir şey yoktur, ama yeterli değildir (17. bölüm, Genel Kurallar: Algoritmayı Anlayın, [sayfa 297](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-297.js)). Bir fonksiyonu bitmiş saymadan önce nasıl çalıştığını anlamak gerekir; bütün testlerin geçmesi yetmez, çözümün doğru olduğu bilinmelidir. Bu anlayışa ulaşmanın çoğu zaman en iyi yolu, fonksiyonu nasıl çalıştığı apaçık görünecek kadar temiz ve anlatımlı hâle getirmektir [sayfa 298](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-298.js). Kitabın dipnotuna göre kodun nasıl çalıştığını bilmek ile algoritmanın istenen işi yapıp yapmayacağını bilmek ayrı şeylerdir: algoritmanın uygun olduğundan emin olamamak çoğu zaman hayatın bir gerçeğidir, kodun ne yaptığından emin olamamak ise tembelliktir [sayfa 298](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-298.js).

## Plan yaparken

- Plan ilk taslakla yetiniyor mu, yoksa testler geçtikten sonra fonksiyonları bölme ve adlandırma adımı var mı? [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js)
- Temizliğe başlamadan önce taslağı kapsayan testler var mı? Martin'in ilk taslağında her satır birim testleriyle kapsanır [sayfa 49](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-49.js).
- Fonksiyonun nasıl çalıştığı koddan apaçık görülüyor mu, yoksa yalnız testler geçtiği için mi bitmiş sayılıyor? [sayfa 298](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-298.js)

## Çiğnendiğini gösteren işaretler

- "Çalışınca" olduğu gibi bırakılıp bir sonraki işe geçilen kod. Kitaba göre deneyimli programcıların çoğu bunun mesleki intihar olduğunu bilir (14. bölüm Ardışık İyileştirme, Bunu Nasıl Başardım?, [sayfa 201](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-201.js)).
- Nasıl çalıştığı anlaşılmadan, yalnız testleri geçtiği için bitmiş sayılan fonksiyon [sayfa 298](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-298.js).
