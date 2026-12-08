---
type: İlke
title: Ekipte ekibin kuralı geçerlidir
description: Her programcının sevdiği biçim kuralları vardır, ama ekipte çalışıyorsa ekibin kuralı geçerlidir. Ekip tek bir biçim üslubunda anlaşmalı ve herkes onu kullanmalıdır; okuyucu bir dosyada gördüğü biçim işaretlerinin öbürlerinde de aynı anlama geldiğine güvenebilmelidir. Standardı anlatan bir belgeye gerek olmamalıdır, örnekleri kod verir.
tags: [clean-code]
x-book: "Clean Code, 5. bölüm Biçimlendirme: Takım Kuralları, Uncle Bob'un Biçimlendirme Kuralları (sayfa 90–92); 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Tutarsızlık (sayfa 292), Standart Kurallara Uyun (sayfa 299–300)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:52:44Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-06T09:08:17Z" }
status: stable
---

## Ders

**Her programcının kendi sevdiği biçim kuralları vardır; ama bir ekipte çalışıyorsa geçerli olan ekibin kuralıdır** [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js).

## Kitap ne diyor?

- **Tek üslup.** Başlık bir sözcük oyunudur. Bir geliştirici ekibi tek bir biçim üslubunda anlaşmalı ve ekipteki herkes o üslubu kullanmalıdır. Yazılımın tutarlı bir üslubu olmasını isteriz; birbiriyle anlaşamayan bir grup bireyin yazdığı gibi görünmesini istemeyiz (5. bölüm Biçimlendirme: Takım Kuralları, [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js)).
- **FitNesse.** Martin 2002'de FitNesse projesine başladığında ekiple oturup bir kodlama üslubu belirledi; bu yaklaşık 10 dakika sürdü. Süslü parantezlerin yerine, girinti boyutuna, sınıfların, değişkenlerin ve metotların nasıl adlandırılacağına karar verdiler; sonra bu kuralları geliştirme ortamlarının kod biçimlendiricisine işlediler ve o zamandan beri onlara bağlı kaldılar. Bunlar Martin'in tercih ettiği kurallar değil, ekibin kararıydı; ekibin bir üyesi olarak onlara uydu [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js).
- **Güvenilir işaretler.** İyi bir yazılım sistemi güzel okunan belgelerden oluşur; tutarlı ve akıcı bir üslupları olmalıdır. Okuyucu, bir kaynak dosyada gördüğü biçim işaretlerinin öbürlerinde de aynı anlama geldiğine güvenebilmelidir. İstediğimiz son şey, kaynak koda farklı bireysel üslupların karmaşasıyla daha fazla karmaşıklık eklemektir [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js).
- **Kod, standart belgesidir.** Martin'in kişisel olarak kullandığı kurallar çok basittir ve `CodeAnalyzer` listesinde gösterilir; Martin bunu, kodun en iyi kodlama standardı belgesi olduğuna bir örnek sayar (Uncle Bob'un Biçimlendirme Kuralları, [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js)). 17. bölüme göre her ekip sektörün yaygın normlarına dayanan bir kodlama standardına uymalıdır; standart, örnek değişkenlerinin nerede bildirileceğini, sınıfların, metotların ve değişkenlerin nasıl adlandırılacağını, süslü parantezlerin nereye konacağını belirler. Ekibin bu kuralları anlatan bir belgeye ihtiyacı olmamalıdır, çünkü örnekleri kodları verir (17. bölüm, Genel Kurallar: Standart Kurallara Uyun, [sayfa 299](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-299.js)). Ekipteki herkes bu kurallara uymalıdır; bu da her üyenin, herkes aynı yerde anlaştığı sürece süslü parantezlerin nereye konduğunun hiç önemli olmadığını kavrayacak olgunlukta olmasını gerektirir [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js).
- **Tutarlılık.** Bir şeyi belli bir biçimde yapıyorsanız benzer her şeyi aynı biçimde yapın; bu, en az şaşırtma ilkesine dayanır. Seçtiğiniz kurallara dikkat edin ve seçtikten sonra onlara uymayı sürdürmeye dikkat edin (17. bölüm, Genel Kurallar: Tutarsızlık, [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js)).

## Plan yaparken

- Planlanan değişiklik ekibin üzerinde anlaştığı biçim kurallarına uyuyor mu? [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js)
- Ekip, kurallarını anlatmak için ayrı bir belgeye ihtiyaç duyuyor mu, yoksa örnekleri kod mu veriyor? [sayfa 299](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-299.js)

## Çiğnendiğini gösteren işaretler

- Birbiriyle anlaşamayan bireylerin yazdığı gibi görünen, farklı bireysel üslupların karıştığı kod [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js).
- Süslü parantezin yeri gibi konularda ekibin kuralı yerine kişisel tercihe uyulması [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js), [sayfa 300](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-300.js).

## İlişkiler

- **dayanır:** [Fonksiyon beklenen davranışı gerçekleştirir](../what-the-name-says/least-surprise.md) — Benzer her şeyi aynı biçimde yapmak en az şaşırtma ilkesine dayanır [sayfa 292](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-292.js).
- **hizmet eder:** [Sonraki okuyucu için yaz](../../write-for-the-next-reader.md) — Okuyucu bir dosyada gördüğü biçim işaretlerinin öbürlerinde de aynı anlama geldiğine güvenebilmelidir [sayfa 90](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-90.js).
