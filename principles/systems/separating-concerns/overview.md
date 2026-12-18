---
type: Konu
title: Kaygıları ayırmak
description: Bir şehir gibi bir sistem de uygun soyutlama düzeyleri ve modülerlikle çoğu zaman işler. Kurulumun ayrıntıları uygulamanın dışında tutulur; kalıcılık, işlem, güvenlik gibi sistemin her yanına dokunan kaygılar da modüler kalmalıdır. İş mantığı sade nesnelerle yazılır, altyapı bildirimsel olarak eklenir.
tags: [clean-code]
x-book: "Clean Code, 11. bölüm Sistemler (Kevin Dean Wampler): Bir Şehri Nasıl İnşa Edersiniz?, Bir Sistemin Oluşturulmasını, Kullanılmasından Ayırmak, Main'in Ayrılması, Fabrikalar, Bağımlılık Enjeksiyonu, Ölçeği Büyütmek, Çapraz Kesim Kaygıları, Java Vekilleri, Saf Java AOP Framework'leri, AspectJ Görünümleri, Sistem Mimarisini Test Güdümlü Geliştirin, Sonuç (sayfa 154–157, 160–167, 169)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:25:12Z" }
status: draft
---

## Soru

**Kurulumun ayrıntıları ve kalıcılık, güvenlik, işlem gibi sistemin her yanına dokunan kaygılar iş mantığından nasıl ayrı tutulur?**

## Ders

**Wampler'a göre şehirler (çoğu zaman) işler; bunun bir nedeni, bireylerin ve yönettikleri bileşenlerin büyük resmi bilmeden çalışmasını sağlayan soyutlama düzeyleri ve modülerliktir. Yazılım sistemleri ise çoğu zaman aynı kaygı ayrımına sahip değildir** (11. bölüm Sistemler, Kevin Dean Wampler: Bir Şehri Nasıl İnşa Edersiniz?, [sayfa 154](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-154.js)). Kalıcılık gibi kaygılar alan nesnelerinin doğal sınırlarını kesme eğilimindedir [sayfa 160](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-160.js). Wampler'a göre en uygun sistem mimarisi, her biri sade nesnelerle gerçekleştirilen modüler kaygı alanlarından oluşur ve bu alanlar en az müdahale eden görünümlerle birleştirilir (Sistem Mimarisini Test Güdümlü Geliştirin, [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js)).

◇ Konunun kaynağı Kevin Dean Wampler'ın 11. bölüm Sistemler'deki Bir Şehri Nasıl İnşa Edersiniz?, Fabrikalar, Çapraz Kesim Kaygıları, Java Vekilleri, Saf Java AOP Framework'leri ve AspectJ Görünümleri başlıklarıdır. Aynı bölümün Bir Sistemin Oluşturulmasını, Kullanılmasından Ayırmak, Main'in Ayrılması ve Bağımlılık Enjeksiyonu başlıkları Testler grubunda [Nesneyi kurmak kullanmaktan ayrılır](../../tests/test-behind-abstraction/separate-construction.md) kartında, sade nesnelerle mimarinin test güdümlü büyütülmesi de [Alan mantığı sade nesnelerle yazılırsa mimari test güdümlü büyür](../../tests/test-drive-architecture/test-drive-the-architecture.md) kartında yazıldı.

## İlkeler

1. [Uygulama nesneyi ne zaman kuracağını seçer, nasıl kurulacağını bilmez](factories.md): Soyut Fabrika, kurmanın zamanını uygulamaya, ayrıntısını main tarafına bırakır.
2. [Sistemin her yanına dokunan kaygılar da modüler tutulur](cross-cutting-concerns.md): Görünümler, çapraz kesim kaygılarının modülerliğini geri kazandırır.
3. [İş mantığı sade nesnelerle yazılır, altyapı bildirimsel olarak eklenir](pojos-and-declarative-infrastructure.md): Sade nesneler kavramsal olarak daha basittir; elle yazılan vekiller temiz kodu zorlaştırır.

## ◇ Kitabın söylemedikleri

- Kitap, görünümlerle eklenen ve kaynak kodda görünmeyen davranışın okuyucu ya da hata ayıklayan kişi tarafından nasıl izleneceğini tartışmaz. Yapılandırmadaki politikanın gizli vekil mantığından daha basit olduğunu [sayfa 164](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-164.js) ve niyetin ancak sade nesneler ve görünüm benzeri düzeneklerle her düzeyde açık olacağını söyler [sayfa 169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js).
- Bölümün örnekleri Java'dan ve kitabın yazıldığı dönemin araçlarındandır (Spring 2.5, EJB3, AspectJ). Kitap "sade Java (ya da başka bir dilin) nesneleri" der [sayfa 167](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-167.js) ve bir dipnotta Spring.NET'i anar [sayfa 157](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-157.js), ama başka dillerde kaygıların nasıl ayrılacağını anlatmaz.

## İlişkiler

- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Wampler'a göre niyet her soyutlama düzeyinde açık olmalıdır ve bu ancak sade nesneler yazılıp öteki kaygılar görünüm benzeri düzeneklerle koda müdahale etmeden eklendiğinde olur; alan mantığı gölgelendiğinde hatalar kolayca saklanır (Sonuç, [sayfa 169](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-169.js)).
