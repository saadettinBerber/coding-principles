# coding-principles: açık işler

---

**İlke bankasının açık işlerini, kabul koşullarını ve çalışma sırasını izle.**

Hedef: `coding-principles` deposundaki `main` dalı (GitHub, public: `saadettinBerber/coding-principles`). Yollar depo köküne göredir. Banka `principles/` klasöründedir ve `kb principles` ile sorgulanır. Kök katman (Clean Code felsefesi, beş tutum, basit tasarımın dört kuralı) yazıldı; sıradaki katman konu notlarıdır.

**Konu notu işlerinin ortak kabul koşulu:**

1. Not, kök düğümün "Bu banka" bölümündeki biçimde yazıldı.
2. Her iddia kitap sayfasına bağlandı. Kitapta olmayan her şey `◇` ile işaretlendi. Kural, bölüm ve sayfa adları kısaltmasız yazıldı.
3. Bağımsız bir alt ajan notu kitaba karşı denetledi. Bulgular sayfadan kontrol edilip düzeltildi.
4. `kb principles missing` beklenmeyen bir hedef göstermiyor, `kb principles render` hatasız çalışıyor.
5. Kullanıcı notu okuyup onayladı.

**Kaynaklar:** Kanıt yalnız Clean Code'un Türkçe okuyucusundaki kitap metnidir (`clean-code-tr`, `data/pages/page-N.js`). Kullanıcının önceki doğrulanmış notları yalnız yol gösterir; nerede olduklarını kullanıcıya sor. HTML notların md'si `notion-page --restore` ile alınır.

<details>
<summary>Yapılacak işler</summary>

| Ne yapılacak? | Yapıldı mı? |
|---|---|
| **D15:** "Temiz test nasıl yazılır?" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D16:** "F.I.R.S.T.: temiz testin beş kuralı" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D17:** "Nelerden ödün verilir?" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D18:** "Kapsam ve uç durumlar" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D19:** "Sınırlar ve öğrenme testleri" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D20:** "Soyutlamanın arkasından test" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D21:** "Mimariyi test güdümlü geliştirmek" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D22:** Sınıflar konu grubunun notlarını planla. Önceki not yok; konu listesi kitabın 10. bölüm Sınıflar, 6. bölüm Nesneler ve Veri Yapıları ve 12. bölüm Ortaya Çıkış bölümlerinden çıkarılır, sonra her not ayrı satıra bölünür. | Planlandı (D24–D29, aşağıdaki plan); kullanıcı onayı bekliyor |
| **D23:** Sistemler konu grubunun notlarını planla. Önceki not yok; konu listesi 11. bölüm Sistemler, 8. bölüm Sınırlar, 13. bölüm Eşzamanlılık ve Ek A'dan çıkarılır, sonra her not ayrı satıra bölünür. | Planlandı (D30–D36, aşağıdaki plan); kullanıcı onayı bekliyor |
| **D24:** "Sınıflar" konu grubu düğümünü ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D25:** "Nesne mi, veri yapısı mı?" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D26:** "Yabancılarla konuşma: Demeter yasası" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D27:** "Küçük sınıf, tek sorumluluk" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D28:** "Bütünlüğü korumak küçük sınıflar doğurur" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D29:** "Değişim için düzenleme" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D30:** "Sistemler" konu grubu düğümünü ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D31:** "Kaygıları ayırmak" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D32:** "Standartlar ve alana özgü diller" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D33:** "Eşzamanlılık neden zordur?" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D34:** "Eşzamanlılık savunma ilkeleri" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D35:** "Kilitler ve ölü kilit" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |
| **D36:** "İş parçacıklı kodu test etmek" notunu ekle. | Yazıldı; kullanıcı onayı bekliyor |

</details>

<details>
<summary>Sınıflar ve Sistemler gruplarının planı (D22, D23)</summary>

Her konu notu bir soruyu cevaplar. Kaynak sütunu notun ana kanıtını gösterir; kartlar yazılırken sayfalar kitaptan yeniden doğrulanır. Klasör adları öneridir.

**Sınıflar** (`principles/classes/`). Grup sorusu: Bir sınıf verisini gizlemeli mi açmalı mı, başka nesnelerin içini ne kadar bilmeli, ne kadar büyük olmalı ve değişikliğin riskini azaltmak için nasıl düzenlenmeli?

| İş | Konu | Soru | Kaynak | Klasör |
|---|---|---|---|---|
| D24 | Konu grubu düğümü | Grup sorusu | 6., 10. ve 12. bölüm; konular aşağıda | `classes/overview.md` |
| D25 | Nesne mi, veri yapısı mı? | Bir tür verisini gizleyip davranış mı sunmalı, yoksa verisini açıp kayda değer bir davranış sunmadan mı kalmalı? | 6. bölüm Nesneler ve Veri Yapıları: Veri Soyutlama, Veri/Nesne Karşı Simetrisi, Melez Yapılar, Veri Aktarım Nesneleri, Aktif Kayıt, Sonuç (sayfa 93–97, 99–101); 17. bölüm Genel Kurallar: Çok Fazla Bilgi (sayfa 291) | `classes/objects-and-data-structures/` |
| D26 | Yabancılarla konuşma: Demeter yasası | Bir modül, kullandığı nesnelerin iç yapısını ne kadar bilmeli? | 6. bölüm: Demeter Yasası, Tren Kazaları, Yapıyı Gizleme (sayfa 97–100); 17. bölüm Genel Kurallar: Özellik Kıskançlığı, Geçişli Gezinmeden Kaçının (sayfa 293–294, 306) | `classes/law-of-demeter/` |
| D27 | Küçük sınıf, tek sorumluluk | Bir sınıf ne kadar büyük olmalı, büyüklüğü neyle ölçülür? | 10. bölüm Sınıflar (Jeff Langr ile): Sınıf Düzeni, Kapsülleme, Sınıflar Küçük Olmalı!, Tek Sorumluluk İlkesi (sayfa 136–140); 12. bölüm Ortaya Çıkış (Jeff Langr): Küçük Sınıflar ve Metotlar (sayfa 176); 17. bölüm Genel Kurallar: Yanlış Yerleştirilmiş Sorumluluk (sayfa 295) | `classes/small-classes/` |
| D28 | Bütünlüğü korumak küçük sınıflar doğurur | Bir sınıfın değişkenleri ve metotları ne zaman birbirine aittir, bütünlük azalınca ne yapılır? | 10. bölüm: Bütünlük, Bütünlüğü Korumak Çok Sayıda Küçük Sınıf Doğurur (sayfa 140–147) | `classes/cohesion/` |
| D29 | Değişim için düzenleme | Sınıflar değişikliğin riskini azaltacak biçimde nasıl düzenlenir ve bu düzenlemeye ne zaman girişilir? | 10. bölüm: Değişim İçin Düzenleme (sayfa 147–149); 17. bölüm Genel Kurallar: Yanlış Soyutlama Seviyesindeki Kod, Üst Sınıfların Türevlerine Bağımlı Olması, Uygunsuz Statik (sayfa 290–291, 296) | `classes/organizing-for-change/` |

Örtüşmeler:

- 10. bölümün Değişimden Yalıtma başlığı (sayfa 149–150) "Soyutlamanın arkasından test" notunda (D20) yazıldı; D29 ona bağlanır, yeniden yazmaz.
- 12. bölüm Ortaya Çıkış kökteki "Basit tasarımın dört kuralı" düğümünde ve D20'de kullanıldı. Sınıflar grubunda yalnız yardımcı kaynaktır; ayrı bir konu notu açılmaz.
- 6. bölümün Veri/Nesne Karşı Simetrisi başlığını "Tekrar, switch ve ölü kod" konusundaki kart da kullanır; D25 o karta bağlanır.

**Sistemler** (`principles/systems/`). Grup sorusu: Bir sistem, kurulumundan eşzamanlılığına kadar sistem düzeyinde nasıl temiz tutulur?

| İş | Konu | Soru | Kaynak | Klasör |
|---|---|---|---|---|
| D30 | Konu grubu düğümü | Grup sorusu | 11. ve 13. bölüm, Ek A; 8. bölüm bağlantıyla | `systems/overview.md` |
| D31 | Kaygıları ayırmak | Kurulumun ayrıntıları ve kalıcılık, güvenlik, işlem gibi sistemin her yanına dokunan kaygılar iş mantığından nasıl ayrı tutulur? | 11. bölüm Sistemler (Kevin Dean Wampler): Bir Şehri Nasıl İnşa Edersiniz?, Fabrikalar, Çapraz Kesim Kaygıları, Java Vekilleri, Saf Java AOP Framework'leri, AspectJ Görünümleri (sayfa 154–156, 160–166) | `systems/separating-concerns/` |
| D32 | Standartlar ve alana özgü diller | Bir standart ne zaman benimsenir, sistem kendi alanının dilini nasıl konuşur? | 11. bölüm: Standartları Akıllıca Kullanın, Kanıtlanabilir Değer Kattıklarında; Sistemler Alana Özgü Dillere İhtiyaç Duyar (sayfa 168–169) | `systems/standards-and-domain-languages/` |
| D33 | Eşzamanlılık neden zordur? | Eşzamanlılık neyi çözer, hangi yanılgılar ve zorluklarla gelir? | 13. bölüm Eşzamanlılık (Brett L. Schuchert): Eşzamanlılık Neden?, Efsaneler ve Yanılgılar, Zorluklar (sayfa 178–180); Ek A Eşzamanlılık II (Brett L. Schuchert): Olası Yürütme Yolları, Yol Sayısı, Sonuç (sayfa 321–323, 326) | `systems/why-concurrency-is-hard/` |
| D34 | Eşzamanlılık savunma ilkeleri | Eşzamanlı kod hangi ilkelerle sade ve güvenli tutulur; hangi kütüphaneler ve çalışma modelleri bilinmelidir? | 13. bölüm: Eşzamanlılık Savunma İlkeleri, Kütüphanenizi Tanıyın, Çalışma Modellerinizi Tanıyın, Doğru Kapanış Kodu Yazmak Zordur (sayfa 180–186); Ek A: İstemci/Sunucu Örneği, Kütüphanenizi Tanıyın (sayfa 317–321, 326–329) | `systems/concurrency-defense/` |
| D35 | Kilitler ve ölü kilit | Senkronize kod nasıl küçük tutulur, metotlar arası bağımlılıklar ve ölü kilit nasıl önlenir, geçirim nasıl artırılır? | 13. bölüm: Senkronize Metotlar Arasındaki Bağımlılıklardan Sakının, Senkronize Bölümleri Küçük Tutun (sayfa 185); Ek A: Metotlar Arasındaki Bağımlılıklar Eşzamanlı Kodu Bozabilir, Geçirimi Artırmak, Ölü Kilit (sayfa 329–338) | `systems/locks-and-deadlock/` |
| D36 | İş parçacıklı kodu test etmek | İş parçacıklı kod nasıl test edilir, hatalar nasıl ortaya çıkarılır? | 13. bölüm: İş Parçacıklı Kodu Test Etme ve alt başlıkları, Sonuç (sayfa 186–190); Ek A: Çok İş Parçacıklı Kodu Test Etme, İş Parçacığı Tabanlı Kodu Test Etmek İçin Araç Desteği (sayfa 339–342) | `systems/testing-threaded-code/` |

Örtüşmeler:

- 8. bölüm Sınırlar (James Grenning) Testler grubundaki "Sınırlar ve öğrenme testleri" notunda (D19) tümüyle yazıldı. Sistemler grubu düğümü ona bağlanır; ayrı bir not açılmaz.
- 11. bölümün kurmayı kullanmaktan ayıran başlıkları (Main'in Ayrılması, Bağımlılık Enjeksiyonu) D20'de; Ölçeği Büyütmek, Sistem Mimarisini Test Güdümlü Geliştirin ve Karar Vermeyi Optimize Edin D21'de yazıldı. D31 bunlara bağlanır, yalnız Fabrikalar ile kaygıları ayırma araçlarını ekler.
- 13. bölümün İş Parçacıklı Kodu Test Etme başlığından iki öneri (sahte başarısızlıklar, farklı platformlar) F.I.R.S.T. notunun tekrarlanabilir kartında (D16) kullanıldı; D36 o karta bağlanır.
- Ek A'nın İstemci Tabanlı Kilit başlığı (sayfa 331) "Tekrar, kaçırılmış bir soyutlama fırsatıdır" kartında anılıyor; D35 bağlantı verir.

</details>

<details>
<summary>Çalışma sırası ve paralel işler</summary>

| Sıra / grup | İş | Ön koşul | Dal / worktree | Dosya sahipliği |
|---|---|---|---|---|
| 6 — testler | D15–D21, sırayla | Bir önceki not onaylandı | `main` → `.` | Her iş kendi not dosyası; üst düğümdeki liste |
| 7 — planlama | D22, D23 | D21 | `main` → `.` | `decision.md` |
| 8 — sınıflar | D24–D29, sırayla | D22 onaylandı; bir önceki not onaylandı | `main` → `.` | Her iş kendi not dosyası; `principles/classes/overview.md` içindeki liste |
| 9 — sistemler | D30–D36, sırayla | D23 onaylandı; bir önceki not onaylandı | `main` → `.` | Her iş kendi not dosyası; `principles/systems/overview.md` içindeki liste |

Paralel çalışma yok: notlar adım adım, her biri onaylandıktan sonra sıradakine geçilerek yazılır. Klasör düzeni kök düğümün "Bu banka" bölümündedir; dosya adları öneridir.

İsimler ve fonksiyonlar önce gelir, çünkü md kaynağı son HTML'den birebir alınabiliyor. `decision.md` sahibi: ana oturum.

</details>

Belge işi kendi kabul koşuluyla kapanır. Tamamlanan işin satırı iki tablodan kaldırılır; kimlikler yeniden numaralandırılmaz, eski satır git geçmişinde kalır. Açık iş kalmayınca tablolar kaldırılıp `Açık iş yok.` yazılır.
