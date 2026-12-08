---
type: İlke
title: Kaynak dosyada ek diller en aza indirilir
description: Bugünkü ortamlar tek bir kaynak dosyaya birçok dil koymayı mümkün kılar; bu en iyi ihtimalle kafa karıştırıcı, en kötü ihtimalle özensizdir. İdeal olan dosyada tek dil olmasıdır; gerçekte büyük olasılıkla birden fazla dil gerekir, ama ek dillerin sayısını ve kapsamını en aza indirmeye özen göstermeliyiz.
tags: [clean-code]
x-book: "Clean Code, 17. bölüm Kokular ve Sezgisel Kurallar, Genel Kurallar: Tek Kaynak Dosyada Birden Çok Dil (sayfa 288); 4. bölüm Yorumlar: HTML Yorumları (sayfa 69); 16. bölüm SerialDate'i Yeniden Düzenleme (sayfa 270)"
generated: { by: "claude/opus-5.5", at: "2026-12-05T14:52:44Z" }
verified: { by: "human:saadettinBerber", at: "2026-12-06T09:08:17Z" }
status: stable
---

## Ders

**İdeal olan, bir kaynak dosyanın bir ve yalnızca bir dil içermesidir. Gerçekçi olmak gerekirse büyük olasılıkla birden fazla dil kullanmak zorunda kalacağız; ama kaynak dosyalarımızdaki ek dillerin hem sayısını hem kapsamını en aza indirmek için özen göstermeliyiz** [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js).

## Kitap ne diyor?

- **Birçok dil.** Bugünkü programlama ortamları tek bir kaynak dosyaya birçok farklı dil koymayı mümkün kılar. Bir Java kaynak dosyası XML, HTML, YAML, Javadoc, İngilizce ve JavaScript parçaları içerebilir; bir JSP dosyası HTML'in yanında Java, bir etiket kütüphanesi sözdizimi, İngilizce yorumlar, Javadoc'lar, XML ve JavaScript içerebilir. Bu en iyi ihtimalle kafa karıştırıcı, en kötü ihtimalle özensizdir (17. bölüm, Genel Kurallar: Tek Kaynak Dosyada Birden Çok Dil, [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js)).
- **Yorumda HTML.** 4. bölüme göre kaynak kod yorumlarındaki HTML iğrençtir; yorumların, okunmasının kolay olması gereken tek yerde, düzenleyicide, okunmasını zorlaştırır. Yorumlar bir araçla çıkarılıp web sayfasına konacaksa onları uygun HTML ile süslemek programcının değil, o aracın sorumluluğu olmalıdır (4. bölüm Yorumlar: HTML Yorumları, [sayfa 69](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-69.js)). 16. bölümde Martin birden fazla dil içeren bir kaynak dosyadan rahatsız olur: bir Javadoc yorumunda Java, İngilizce, Javadoc ve HTML olmak üzere dört dil vardır ve bu kadar dille her şeyi düzgün tutmak zordur. Ona göre daha iyi bir yol, yorumun tamamını `<pre>` ile çevirmek olabilir (16. bölüm SerialDate'i Yeniden Düzenleme, [sayfa 270](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-270.js)).

## Plan yaparken

- Planlanan dosya kaç dil taşıyacak? Ek dillerin sayısı ve kapsamı azaltılabilir mi? [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js)
- Yorumlara HTML mi yazılıyor? Yorumları HTML ile süslemek, onları çıkaran araca mı bırakılmış? [sayfa 69](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-69.js)

## Çiğnendiğini gösteren işaretler

- XML, HTML, YAML, Javadoc, İngilizce ve JavaScript parçaları taşıyan bir Java kaynak dosyası [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js).
- Yorumlardaki HTML etiketleri [sayfa 69](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-69.js), [sayfa 270](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-270.js).

## Aşırıya kaçma

- İdeal olan tek dildir; ama gerçekçi olmak gerekirse büyük olasılıkla birden fazla dil gerekir, bu yüzden ek dillerin sayısı ve kapsamı en aza indirilir [sayfa 288](https://github.com/saadettinBerber/clean-code-tr/blob/fd1dc35568f5b562aac6136a7627b5a9164c6b64/data/pages/page-288.js).
