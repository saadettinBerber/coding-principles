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
| **D22:** Sınıflar konu grubunun notlarını planla. Önceki not yok; konu listesi kitabın 10. bölüm Sınıflar, 6. bölüm Nesneler ve Veri Yapıları ve 12. bölüm Ortaya Çıkış bölümlerinden çıkarılır, sonra her not ayrı satıra bölünür. | Yapılmadı |
| **D23:** Sistemler konu grubunun notlarını planla. Önceki not yok; konu listesi 11. bölüm Sistemler, 8. bölüm Sınırlar, 13. bölüm Eşzamanlılık ve Ek A'dan çıkarılır, sonra her not ayrı satıra bölünür. | Yapılmadı |

</details>

<details>
<summary>Çalışma sırası ve paralel işler</summary>

| Sıra / grup | İş | Ön koşul | Dal / worktree | Dosya sahipliği |
|---|---|---|---|---|
| 6 — testler | D15–D21, sırayla | Bir önceki not onaylandı | `main` → `.` | Her iş kendi not dosyası; üst düğümdeki liste |
| 7 — planlama | D22, D23 | D21 | `main` → `.` | `decision.md` |

Paralel çalışma yok: notlar adım adım, her biri onaylandıktan sonra sıradakine geçilerek yazılır. Klasör düzeni kök düğümün "Bu banka" bölümündedir; dosya adları öneridir.

İsimler ve fonksiyonlar önce gelir, çünkü md kaynağı son HTML'den birebir alınabiliyor. `decision.md` sahibi: ana oturum.

</details>

Belge işi kendi kabul koşuluyla kapanır. Tamamlanan işin satırı iki tablodan kaldırılır; kimlikler yeniden numaralandırılmaz, eski satır git geçmişinde kalır. Açık iş kalmayınca tablolar kaldırılıp `Açık iş yok.` yazılır.
