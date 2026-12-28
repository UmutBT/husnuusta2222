# Kestane Şekerci Hüsnü Usta · Web Sitesi (Lonca Ödevi)

Bursa'da 1952'den beri kestane şekeri yapan Hüsnü Usta için hazırlanan tek sayfalık site.

## Teslim Bilgileri

> [!IMPORTANT]
> Depo ve canlı adresi her üye **ayrı ayrı** teslim eder. Aşağıdaki `KULLANICI` kısmını kendi GitHub adınızla değiştirin.

| | Bağlantı |
| :--- | :--- |
| **Takım deposu** | https://github.com/KULLANICI/Web-Tasar-m-Lonca-devi |
| **Canlı adres (GitHub Pages)** | https://KULLANICI.github.io/Web-Tasar-m-Lonca-devi/ |
| **Figma dosyası** | [Hüsnü Usta Ana Sayfa Tasarımı](https://www.figma.com/design/wLGplRkhArkXN5IXI3j6uG/Web-Tasar%C4%B1m-Figma-%C3%96devi?node-id=0-1&t=J9xfssv2mOefvmPu-1) |

### Müşteri Özeti

| | |
| :--- | :--- |
| **Olmazsa olmaz** | Hikâye bölümü (1952'den beri), zaman çizgisi ve aile albümü |
| **Zorluk** | Sahibi yaşlı (78). Büyük, okunaklı yazı ve kocaman düğmeler gerekiyor. |
| **Hedef kitle** | 45 yaş üstü, geleneksel lezzet arayanlar ve Bursa'ya gelip hediye almak isteyenler |
| **Hocanın notu** | Yazı en az 18px, satır aralığı 1.6, zaman çizgisi telefonda dikey (`column`) |

---

## 1. Hafta 8 · İskelet ve Daraltma

* **Beş kutu:** `header.ust-bant` → `section.kahraman` → `section.kartlar` → `div.icerik-alani` (`main` + `aside`) → `footer.alt-bilgi`
* **Flexbox:** `.sayfa` dikey flex (`flex-direction: column`). Üst bant, kahraman, içerik + yan sütun ve alt bilgi de flex ile yerleşir. İçerik ve yan sütun `flex-wrap: wrap` sayesinde dar ekranda alt alta geçer.
* **İçerik:** Müşteri dosyasındaki hikâye metni, zaman çizgisi ve kutu fiyatları kullanıldı.
* **Daraltma testi:** 280px, 320px, 375px, 414px, 768px, 1024px, 1280px ve 1440px genişliklerde ölçüldü. Hiçbirinde yatay kaydırma çıkmıyor (`scrollWidth = innerWidth`).

## 2. Hafta 9 · Kartlar Grid ile ve Grid Garden

```css
.kartlar {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}
```

| Ekran | Sütun sayısı |
| :--- | :---: |
| Telefon (280px - 430px) | 1 |
| Tablet (768px) | 3 |
| Masaüstü (1024px ve üstü) | 3 (3 kutu olduğu için; 4. kutu eklenirse 4) |

### Grid Garden

> [!WARNING]
> **Eklenecek:** cssgridgarden.com'u (Türkçe) bitirince son ekranın görüntüsünü `grid-garden.png` adıyla bu klasöre koyun ve aşağıdaki satırın başındaki `<!--` ve `-->` işaretlerini silin.

<!-- ![Grid Garden son ekran](grid-garden.png) -->

---

## 3. Hafta 10 · Stil Rehberi ve Erişilebilirlik Raporu

### Zorluk Satırı
**Yaşlı kullanıcı:** 78 yaşındaki Hüsnü Usta ve 45 yaş üstü müşteriler.

* En az `18px` yazı (`html { font-size: 112.5% }`, yani `1rem = 18px`) ve `1.6` satır aralığı
* Kocaman düğmeler (`min-height: 60px`)
* Yüksek kontrast: tüm metinler en az 4.5:1
* Bilgi yalnızca renkle verilmez; hata ve başarı mesajlarında ⚠ / ✓ işareti ve yazı da var (renk körlüğü)

### 5 Renkli Palet (`:root`)

| Değişken | Renk | Kullanım |
| :--- | :--- | :--- |
| `--ana` | `#0f2a1d` | Ana zemin (koyu orman yeşili) |
| `--ikincil` | `#17382a` | Kart ve yan kutu zemini |
| `--koyu` | `#08170f` | Üst bant, alt bilgi, form alanları, düğme yazısı |
| `--yazi` | `#f5ecd6` | Ana metin (krem) |
| `--vurgu` | `#d8914a` | Bakır kazan rengi: düğmeler, fiyatlar, çizgiler |

Açık/soluk tonlar yeni renk eklemeden `color-mix()` ile bu beş renkten türetilir.

### 2 Yazı Tipi
* `--font-baslik: Georgia, "Times New Roman", serif`: başlıklar için geleneksel, tırnaklı yazı tipi
* `--font-govde: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif`: gövde metni için ekranda kolay okunan tırnaksız yazı tipi

### Lighthouse Erişilebilirlik Raporu
<!-- Yeniden tasarımdan sonra F12 → Lighthouse → Accessibility ile tekrar ölçüp puanı güncelleyin. -->
* **Lighthouse erişilebilirlik puanı:** **100 / 100**
* **Yeniden tasarım sonrası kontrol:** Lighthouse'un erişilebilirlik denetiminde kullandığı **axe-core 4.10** motoru (WCAG 2.1 A/AA + en iyi uygulamalar) masaüstü (1280px) ve mobil (600px) genişlikte çalıştırıldı: **43 kural geçti, 0 ihlal.**

#### Düzeltilen 3 Şey
1. **Kontrast ve yazı boyutu:** Zemin (`#0f2a1d`) ile metin (`#f5ecd6`) arasında 11.8:1 kontrast sağlandı. Gövde yazısı `18px`, satır aralığı `1.6` yapıldı.
2. **Klavye odağı ve atlama bağlantısı:** Tüm bağlantı ve düğmelere belirgin `:focus-visible` çizgisi, sayfa başına "Ana içeriğe atla" bağlantısı eklendi.
3. **Dokunma hedefleri ve anlamsal etiketler:** Düğmeler en az `60px`, menü bağlantıları en az `48px` yüksekliğe getirildi. `<nav>`, `<section>` ve `<aside>` bölgelerine `aria-label` / `aria-labelledby` eklendi.

---

## 4. Hafta 11 · Figma Ana Sayfa Tasarımı ve Kod Eşleşmesi

* **Figma dosyası:** [Hüsnü Usta Ana Sayfa Tasarımı (Figma)](https://www.figma.com/design/wLGplRkhArkXN5IXI3j6uG/Web-Tasar%C4%B1m-Figma-%C3%96devi?node-id=0-1&t=J9xfssv2mOefvmPu-1)
* **Tasarlanan bölümler:** Üst bant, kahraman, kartlar, içerik + yan sütun, alt bilgi
* **Eşlenen bölüm:** Kartlar (kutu fiyatları)
* **Kullanılan stil rehberi:** `--ana`, `--ikincil`, `--vurgu`, `--yazi`, `--font-baslik` (Georgia), `--font-govde` (Segoe UI)

| Figma Tasarımı (Kartlar) | Canlı Sayfa (Kartlar) |
| :---: | :---: |
| ![Figma kartlar tasarımı](figma-kartlar.png) | ![Canlı site kartlar görünümü](site-kartlar.png) |

---

## 5. Hafta 12 · İstem Karşılaştırması ve Kod Denetim Raporu

**Yeni bölüm:** Sipariş ve İletişim Formu (`#siparis-formu`)

### 5.1. Yazılan İstemler

| | İstem |
| :--- | :--- |
| **Kötü istem** | *"Siteme bir iletişim formu yap."* |
| **İyi istem** | *"Kestane Şekerci Hüsnü Usta sitesi için `--ana` (`#0f2a1d`), `--ikincil` (`#17382a`), `--koyu` (`#08170f`), `--vurgu` (`#d8914a`) ve `--yazi` (`#f5ecd6`) CSS değişkenlerini kullanan bir Sipariş ve İletişim Formu oluştur. Müşteri 78 yaşında olduğu için tüm metinler en az `18px`, satır aralığı `1.6` olsun; her `<input>` için `<label>` bulunsun ve gönder düğmesi büyük (`min-height: 60px`) tasarlanıp odak (`:focus-visible`) halkası eklensin."* |

**Kötü istemin sonucu:** Beyaz zeminli, `13px` yazılı, `<label>` yerine sadece `placeholder` kullanan, site temasıyla uyumsuz standart bir form.
**İyi istemin sonucu:** Site renklerini kullanan, büyük yazılı, etiketli ve mobil uyumlu bir sipariş formu; ancak aşağıdaki denetimde 6 hata çıktı.

### 5.2. Denetim Listesi ile Puanlama

Her madde 10 puan. Kısmen sağlanan madde 5 puan.

| # | Denetim maddesi | Kötü istem | İyi istem | Düzeltilmiş hâli |
| :-: | :--- | :-: | :-: | :-: |
| 1 | Site paletini CSS değişkenleriyle kullanıyor | 0 | 10 | 10 |
| 2 | Yazı boyutu en az 18px | 0 | 10 | 10 |
| 3 | Satır aralığı tüm alanlarda 1.6 | 0 | 5 | 10 |
| 4 | Her alanın görünür bir `<label>`'ı var | 0 | 10 | 10 |
| 5 | `label for` ↔ `input id` eşleşiyor | 0 | 0 | 10 |
| 6 | Metin ve düğme kontrastı en az 4.5:1 | 10 | 5 | 10 |
| 7 | Düğme en az 60px, kolay tıklanır | 0 | 0 | 10 |
| 8 | Klavye odağı görünür | 10 | 0 | 10 |
| 9 | Telefonda taşma yok, mobil uyumlu | 10 | 10 | 10 |
| 10 | Gönderimde doğrulama ve geri bildirim var | 0 | 0 | 10 |
| | **Toplam** | **30 / 100** | **50 / 100** | **100 / 100** |

**Sonuç:** İyi istem, kötü isteme göre 20 puan daha iyi sonuç verdi ve müşteriye özel içeriği (kutu seçenekleri, fiyatlar, Türkçe metinler) doğru üretti. Ama istemde açıkça yazan kurallar (label eşleşmesi, 60px düğme, odak çizgisi) bile tam uygulanmadı. Yapay zekâ çıktısı **denetlenmeden** siteye eklenmemeli.

### 5.3. Bulunan Hatalar ve Düzeltmeler (her hata +10 XP)

| # | Bulunan hata / eksiklik | Neden hata? (Denetim kriteri) | Yapılan düzeltme |
| :-: | :--- | :--- | :--- |
| **1** | `<label>` etiketlerinde `for`, `<input>` alanlarında `id` eşleşmesi eksikti. | Etikete tıklayınca kutuya odaklanılamıyor, ekran okuyucu alan adını okuyamıyordu. | Tüm `for`/`id` çiftleri eşlendi (`ad-soyad`, `telefon`, `kutu-secim`, `notunuz`). |
| **2** | Gönder düğmesinde beyaz (`#ffffff`) yazı bakır (`#d8914a`) zemin üzerindeydi. | Kontrast 4.5:1'in altındaydı (WCAG AA). | Düğme yazısı `var(--koyu)` ve kalın yapıldı (7:1). |
| **3** | `<select>` ve `<textarea>` alanlarında `line-height` varsayılan değerde kalmıştı. | "Satır aralığı 1.6" kuralına aykırıydı. | Tüm form alanlarına `line-height: 1.6` verildi. |
| **4** | Klavyeyle gezinirken odak çizgisi (`outline`) gizlenmişti. | Klavye erişilebilirliğini bozuyordu. | `:focus-visible` için `3px solid var(--vurgu)` çerçeve tanımlandı. |
| **5** | Düğme yüksekliği varsayılan boyutta (`36px`) kalmıştı. | "Düğmeler kocaman olsun" isteğine aykırıydı. | `.dugme` sınıfıyla `min-height: 60px`, telefonda `width: 100%` yapıldı. |
| **6** | Form gönderilince sayfa yenileniyor, geri bildirim verilmiyordu. | Kullanıcı talebinin alındığını anlayamıyordu. | `role="status"` ve `aria-live="polite"` ile durum mesajı eklendi. |
| **7** | `form.css` içinde `.siparis-bolumu` ve `.form-kapsayici` kuralları iki kez yazılmıştı. | Tekrar eden kod bakımı zorlaştırır, ikinci blok birincinin bir kısmını sessizce eziyordu. | Yinelenen bloklar silindi. |
| **8** | Durum mesajı `1.1rem` (17.6px) idi. | `1rem` 16px olduğu için "en az 18px" kuralının altında kalıyordu. | `html { font-size: 112.5% }` ile `1rem = 18px` yapıldı. Artık hiçbir yazı 18px'in altında değil. |
| **9** | Form alanı kenarlığı (`#355e4a`) koyu zemine karşı 2.5:1 kontrastlıydı. | Form kontrollerinde en az 3:1 gerekir (WCAG 1.4.11). Yaşlı göz kutunun sınırını seçemiyordu. | Kenarlık paletten türetilen açık tona çekildi (en az 3.7:1). |
| **10** | Paletin dışında sabit renkler kullanılmıştı (`#355e4a`, `#b8b09c`, `#ff9b9b`, `#f0aa62`). | Stil rehberindeki 5 renk kuralına aykırıydı. | Hepsi `color-mix()` ile palet değişkenlerinden türetildi. |
| **11** | Hata (kırmızı) ve başarı (turuncu) mesajı yalnızca renkle ayırt ediliyordu. | Renk körü kullanıcı ikisini ayıramıyordu. | Mesajlara ⚠ / ✓ işareti ve açıklayıcı yazı eklendi. |
| **12** | Telefon alanına "abc" yazınca bile form gönderiliyordu. | Ekip yanlış numarayla müşteriye ulaşamazdı. | En az 10 rakam kontrolü eklendi. |
| **13** | Hatalı alan işaretlenmiyor, imleç oraya gitmiyordu. | Kullanıcı hangi alanı düzelteceğini bulamıyordu. | `aria-invalid`, alan altı hata yazısı (`aria-describedby`) eklendi; imleç ilk hatalı alana taşınıyor. |
| **14** | Zorunlu alanlar belirtilmemişti. | Kullanıcı neyi doldurmak zorunda olduğunu bilmiyordu. | Etiketlere "(zorunlu)" yazısı eklendi. |

**Toplam:** 14 hata = **+140 XP**
