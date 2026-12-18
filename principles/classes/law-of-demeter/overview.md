---
type: Konu
title: "Yabancılarla konuşma: Demeter yasası"
description: Bir modül, üzerinde işlem yaptığı nesnelerin iç yapısını bilmemelidir; yalnız doğrudan iş birlikçileriyle konuşur, çağrı zincirleriyle başka nesnelerin içinde gezinmez, nesneye ne yapacağını söyler ve başka bir sınıfın verisini kıskanmaz, bazen kaçınılmaz olsa da. Yasa nesneler içindir, veri yapıları için değil.
tags: [clean-code]
x-book: "Clean Code, 6. bölüm Nesneler ve Veri Yapıları: Demeter Yasası, Tren Kazaları, Melez Yapılar, Yapıyı Gizleme (sayfa 97–100); 16. bölüm SerialDate'i Yeniden Düzenleme: Sonra Doğrusunu Yapın (sayfa 278); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Özellik Kıskançlığı, Geçişli Gezinmeden Kaçının (sayfa 293–294, 306–307)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T22:07:43Z" }
status: draft
---

## Soru

**Bir modül, kullandığı nesnelerin iç yapısını ne kadar bilmeli?**

## Ders

**Kitaba göre bir modül, üzerinde işlem yaptığı nesnelerin iç yapısını bilmemelidir; nesneler iç yapılarını erişimcilerle açığa koymamalıdır** [sayfa 97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js). Modüller yalnız doğrudan iş birlikçilerini bilmeli, sistemin gezinme haritasını bilmemelidir [sayfa 306](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-306.js). Bir nesneye iç yapısı sorulmaz, ne yapacağı söylenir [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js). Kuralın ne zaman uygulanacağı da bir karardır: zincirdeki türler davranışsız veri yapılarıysa Demeter yasası uygulanmaz [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js).

◇ Konunun kaynağı Martin'in 6. bölüm Nesneler ve Veri Yapıları'ndaki Demeter Yasası, Tren Kazaları ve Yapıyı Gizleme başlıkları ile 17. bölüm Kokular ve Sezgisel Kurallar'ın Özellik Kıskançlığı ve Geçişli Gezinmeden Kaçının kurallarıdır. Özellik Kıskançlığı'nı bu konuya koymak bizim düzenimizdir; kitap onu 6. bölümde yalnız bir dipnotta, melez yapılarla birlikte anar [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js).

## İlkeler

1. [Yalnız arkadaşlarla konuşulur](talk-to-friends.md): Metot yalnız kendi sınıfının metotlarını ve kendi kurduğu, argüman olarak aldığı ya da sınıfın örnek değişkeninde tutulan nesnelerin metotlarını çağırmalıdır.
2. [Çağrı zincirleri ve geçişli gezinmeden kaçınılır](train-wrecks.md): Tren kazaları genellikle özensiz sayılır; çok modülün aynı gezinme yolunu bilmesi mimariyi katılaştırır.
3. [Nesneye iç yapısı sorulmaz, ne yapacağı söylenir](tell-dont-ask.md): Bilginin neden istendiği sorulur ve iş nesneye yaptırılır.
4. [Metot başka sınıfın verisini kıskanmaz](feature-envy.md): Metot kendi sınıfının verisiyle ilgilenir; ama bu kural bazen zorunlu olarak çiğnenir.

## ◇ Kitabın söylemedikleri

- Kitap akıcı arayüzler ya da her çağrının aynı nesneyi döndürdüğü zincirler gibi, art arda çağrının iç yapıyı açmadığı durumları ayrıca ele almaz; Demeter yasasını yalnız nesne ile veri yapısı ayrımı üzerinden sınırlar [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js).
- Kitap, nesneye bilgi soran seçeneğin (`getAbsolutePathOfScratchDirectoryOption` gibi) metot patlamasına yol açabileceğini söyler [sayfa 99](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-99.js); iş yaptıran metotların (`createScratchFileStream` gibi) da zamanla çoğalıp çoğalmayacağını tartışmaz.

## İlişkiler

- **hizmet eder:** [Sezgisel kurallarla düşün](../../reason-with-heuristics.md) — Kitap Demeter yasasını iyi bilinen bir sezgisel kural olarak verir [sayfa 97](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-97.js); bir kodun ihlal olup olmadığı türlerin nesne mi veri yapısı mı olduğuna bağlıdır [sayfa 98](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-98.js), Özellik Kıskançlığı da bazen zorunlu bir kötülüktür [sayfa 294](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-294.js).
