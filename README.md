# Path Generator

Tarayıcıda çalışan, el çizimi hissi veren SVG çizgileri üretmek için üç araç. Her biri tek bir HTML dosyası; kurulum veya derleme gerektirmez.

| Araç | Ne yapar? |
| --- | --- |
| [Path Studio](#path-studio) | Katmanlı, fırça destekli SVG çizim editörü |
| [Artistic Underline Generator](#artistic-underline-generator) | Başlıklar için fırça ve kalem efektli alt çizgiler |
| [Scribble Generator](#scribble-generator) | Ayarlanabilir zikzak karalamalar |

## Path Studio

`custom-path-studio.html`

![Path Studio arayüzü: katmanlar, fırça ayarları ve örnek bir çizim](screenshots/path-studio.png)

- Noktalarla çizim; yumuşatma, kalınlık ve uç inceltme ayarları
- Normal, Solid Ink, Sketchy ve Neon Glow fırçaları
- Kendi görselini bitmap fırça olarak yükleme
- Çizim ve görsel katmanları, görsel kırpma
- Geri alma, ızgaraya hizalama, döndürme ve çevirme
- SVG açma, SVG kodunu kopyalama ve PNG indirme

Kopyalanan SVG kodu proje verisini de içerir. Kodu `.svg` dosyası olarak kaydedip **Open** ile açarsan düzenlemeye kaldığın yerden devam edebilirsin. Görsel katmanları SVG ve PNG çıktısında yer almaz.

<details>
<summary>Klavye kısayolları</summary>

| Kısayol | İşlev |
| --- | --- |
| `V` | Seçim |
| `G` | Taşıma |
| `P` | Kalem |
| `H` | Kılavuzları göster / gizle |
| `M` | Izgaraya hizalama |
| Ok tuşları | Seçili noktaları kaydırma |
| `Ctrl+Z` / `Ctrl+Y` | Geri al / yinele |
| `Ctrl+C` / `Ctrl+V` | Kopyala / yapıştır |
| `Shift+H` / `Shift+V` | Yatay / dikey çevir |
| `Delete` | Seçili noktaları sil |

</details>

## Artistic Underline Generator

`underline-generator.html`

![Alt çizgi üreticisinde Calligraphy stili](screenshots/underline-generator.png)

Ink Pen, Dry Brush, Calligraphy ve Scribble Loop stilleri. Genişlik, kalınlık, dağınıklık, eğim ve renk ayarlanır; sonuç hazır SVG kodu olarak kopyalanır. "Yeniden Oluştur" her seferinde farklı bir varyasyon üretir.

## Scribble Generator

`scribble-generator.html`

![Bir kartın üzerinden geçen zikzak karalama](screenshots/scribble-generator.png)

Yoğunluk, genlik, rastgelelik, kalınlık, renk ve bulanıklık ayarlarıyla zikzak çizgi oluşturur. Çizilme animasyonu önizlenebilir, ayar değerleri kod olarak kopyalanabilir.

## Kullanım

```bash
git clone https://github.com/Lawhoer/Path_Generator.git
```

İstediğin HTML dosyasını tarayıcıda aç. Stiller ve yazı tipleri CDN üzerinden yüklendiği için internet bağlantısı gerekir.

## Kullanılanlar

HTML, JavaScript, SVG ve [Tailwind CSS](https://tailwindcss.com/) (CDN).
