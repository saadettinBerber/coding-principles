---
type: İlke
title: Genel uygulamada denetlenmeyen istisna kullanılır
description: Denetlenen istisnalar bir miktar fayda sağlayabilir, ama sağlam yazılım için gerekli olmadıkları artık açıktır. Bedelleri Açık/Kapalı İlkesinin ihlalidir; alt düzeydeki bir değişiklik birçok üst düzeyde imza değişikliğine zorlayabilir ve kapsülleme bozulur. Kritik bir kütüphane bazen istisna olabilir; genel uygulama geliştirmede bağımlılık maliyeti faydasından ağır basar.
tags: [clean-code]
x-book: "Clean Code, 7. bölüm Hata Yönetimi (Michael Feathers): Denetlenmeyen İstisnaları Kullanın (sayfa 106–107)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T13:46:00Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-05T14:04:32Z" }
status: stable
---

## Ders

**Denetlenen istisnalar bir miktar fayda sağlayabilir. Ama sağlam yazılım üretmek için gerekli olmadıkları artık açıktır** [sayfa 106](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-106.js).

## Kitap ne diyor?

- **Tartışma bitti.** Feathers'a göre denetlenen istisnalar Java'nın ilk sürümünde harika bir fikir gibi görünüyordu: her metodun imzası çağıranına geçirebileceği bütün istisnaları listeleyecek, imza kodun yapabileceğiyle uyuşmazsa kod derlenmeyecekti. C#'ta, C++'ta, Python'da ve Ruby'de denetlenen istisna yoktur; yine de bu dillerin hepsinde sağlam yazılım yazılabilir. Bu yüzden denetlenen istisnaların bedeline değip değmediğine gerçekten karar vermek gerekir (7. bölüm Hata Yönetimi, Michael Feathers: Denetlenmeyen İstisnaları Kullanın, [sayfa 106](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-106.js)).
- **Bedel: Açık/Kapalı İlkesinin ihlali.** Bir metot denetlenen bir istisna fırlatıyorsa ve `catch` üç düzey yukarıdaysa, aradaki her metodun imzası o istisnayı bildirmek zorundadır. Bu, yazılımın alt düzeyindeki bir değişikliğin birçok üst düzeyde imza değişikliğine zorlayabileceği anlamına gelir. Değişen modüller, umursadıkları hiçbir şey değişmediği hâlde yeniden derlenip dağıtılmalıdır; sonuç, en alttan en üste ilerleyen bir değişiklik çığıdır [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js).
- **Kapsülleme bozulur.** Fırlatmanın yolundaki bütün fonksiyonlar o alt düzey istisnanın ayrıntılarını bilmek zorundadır. Feathers'a göre istisnaların amacı hataları uzaktan ele almaya olanak vermek olduğu için, denetlenen istisnaların kapsüllemeyi böyle bozması yazıktır [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js).

## Plan yaparken

- Planlanan bir istisna, fırlatıldığı yer ile yakalandığı yer arasındaki her metodun imzasını değiştirecek mi? [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)
- Yazılan kod kritik bir kütüphane mi, yoksa genel bir uygulama mı? [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js)

## Çiğnendiğini gösteren işaretler

- Alt düzeydeki bir değişiklik yüzünden birçok üst düzey metodun imzasının değişmesi [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js).
- Umursadıkları hiçbir şey değişmediği hâlde yeniden derlenip dağıtılan modüller [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js).

## Aşırıya kaçma

- Kritik bir kütüphane yazıyorsanız denetlenen istisnalar bazen işe yarayabilir, çünkü onları yakalamak zorunludur. Feathers'ın yargısı genel uygulama geliştirme içindir: orada bağımlılık maliyeti faydasından ağır basar [sayfa 107](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-107.js).
