---
type: İlke
title: Test yazmak bağlaşımı azaltır
description: Sıkı bağlaşım test yazmayı zorlaştırır; test yazdıkça bağımlılığın tersine çevrilmesi ilkesi gibi ilkelere ve bağımlılık enjeksiyonu, arayüzler, soyutlama gibi araçlara daha çok başvurulur ve sistem küçük, tek amaçlı sınıflara doğru itilir. Test yazmak daha iyi tasarıma götürür.
tags: [clean-code]
x-book: "Clean Code, 12. bölüm Ortaya Çıkış (Jeff Langr): Basit Tasarım Kuralı 1: Tüm Testleri Çalıştırır; Küçük Sınıflar ve Metotlar (sayfa 172, 176)"
generated: { by: "claude/opus-5.5", at: "2026-12-17T21:44:28Z" }
status: draft
---

## Ders

**Jeff Langr'a göre sıkıca bağlı kodun testini yazmak zordur. Testler çoğaldıkça bağlaşımı azaltmak için hem ilkelere (bağımlılığın tersine çevrilmesi ilkesi) hem araçlara (bağımlılık enjeksiyonu, arayüzler, soyutlama) daha sık başvururuz; tasarım da bununla iyileşir** [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).

## Kitap ne diyor?

- **Küçük, tek amaçlı sınıflar.** Jeff Langr'a göre sistemi test edilebilir kılmak, onu küçük ve tek amaçlı sınıflara doğru iter; tek sorumluluk ilkesine uyan sınıfları test etmek daha kolaydır (12. bölüm Ortaya Çıkış, Jeff Langr: Basit Tasarım Kuralı 1: Tüm Testleri Çalıştırır, [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js)).
- **Düşük bağlaşım, yüksek bütünlük.** Testlere sahip olup onları sürekli çalıştırmayı isteyen basit bir kural, sistemin düşük bağlaşım ve yüksek bütünlük gibi temel nesne yönelimli hedeflere uymasını etkiler; test yazmak daha iyi tasarıma götürür [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).

## Plan yaparken

- Bir sınıfı test etmek zorsa, nedeni sıkı bağlaşım ya da birden çok sorumluluk mu? Kitap sıkı bağlaşımın test yazmayı zorlaştırdığını söyler [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js). ◇ Zor yazılan testi bir tasarım işareti saymak bizim çıkarımımızdır.

## Çiğnendiğini gösteren işaretler

- Sıkı bağlı olduğu için testi zor yazılan sınıf [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).

## Aşırıya kaçma

- Sınıf ve metot sayısını düşük tutmak basit tasarımın en düşük öncelikli kuralıdır; ama her sınıfa arayüz isteyen bir kodlama standardı gibi anlamsız dogmalar bazen yüksek sınıf ve metot sayılarına yol açar ve onlara direnilmelidir (12. bölüm Ortaya Çıkış, Jeff Langr: Küçük Sınıflar ve Metotlar, [sayfa 176](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-176.js)).

## İlişkiler

- **dayanır:** [Basit tasarımın dört kuralı](../../simple-design.md) — Basit tasarımın birinci kuralı tüm testleri çalıştırmaktır; testlere sahip olup onları sürekli çalıştırmak, sistemin düşük bağlaşım ve yüksek bütünlük hedeflerine uymasını etkiler [sayfa 172](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-172.js).
