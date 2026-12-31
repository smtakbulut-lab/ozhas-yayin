# Özhas Türkiye haritası 2603

Türkiye'nin internetsiz açılan yol haritası. Harita bilgisi: Mart 2026. 99 parça, 380 MB. Özhas uygulaması bu dosyaları kendisi indirir; elle indirmeye gerek yoktur.

*Offline road map of Türkiye, map data as of March 2026, 99 files, 380 MB. The app downloads the files by itself.*

## Kaynak ve lisans / Sources and licence

- **© OpenStreetMap contributors**, [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Bu dosyalar OpenStreetMap verisinden türetilmiştir ve aynı lisansla, ODbL 1.0 ile sunulur. / These files are derived from OpenStreetMap data and are offered under the same licence, ODbL 1.0.
- Ara kaynak / intermediate source: [Protomaps basemap tileset](https://docs.protomaps.com/basemaps/downloads), değiştirilmiştir / modified. Bu yayın Protomaps'in kendi ürünü değildir. / This is not a Protomaps product.
- Uzak görünüşteki orman ve arazi örtüsü / land cover at low zoom: © ESA WorldCover project, contains modified Copernicus Sentinel data processed by the ESA WorldCover consortium, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), sadeleştirilmiştir / simplified.
- [Natural Earth](https://www.naturalearthdata.com), kamu malı / public domain.

Veri olduğu gibi sunulur, doğruluğu için güvence verilmez. / Provided as is, without warranty.

## Ne değişti / What was changed

Yalnız ekranda kullanılan katmanlar ve adlar bırakıldı; 14. kademe, kaynağın dört ayrıntılı (15.) karosundan birleştirildi; çizgiler gözle fark edilmeyecek kadar sadeleştirildi; Türkiye dışında kalan karolar çıkarıldı.

*Only the layers and names drawn on screen were kept; zoom 14 was merged from the four zoom 15 tiles of the source; lines were slightly simplified; tiles outside Türkiye were left out.*

## Dosya düzeni / File format (OZH1)

`8_X_Y-<özet>.ozh`: 8. kademedeki X/Y karesi ve altı (8–14). `0_0_0-<özet>.ozh`: uzak görünüş (0–7). `<özet>` dosyanın SHA-256 özetinin ilk 12 hanesidir. Sayılar büyük uçludur (big endian).

| Alan / Field | Boy / Size |
|---|---|
| `OZH1` | 4 bayt |
| kök kademe / root zoom, en son kademe / max zoom | u8, u8 |
| sürüm / version | u16 |
| kök x, kök y / root x, root y | u32, u32 |
| sözlük boyu / dictionary length S | u32 |
| dizin sayısı / number of index entries N | u32 |
| sözlük / zlib preset dictionary | S bayt |
| dizin / index: N × (yer / offset u32, boy / length u32) | 8 × N bayt |
| karolar / tiles | zlib (preset dictionary) → Mapbox Vector Tile 2 |

Dizin sırası / index position (k = z − kök): `((1 << 2k) − 1) / 3 + ((y & (1 << k) − 1) << k) + (x & (1 << k) − 1)`. Yer 0 ise karo yoktur / offset 0 means no tile. Katman adları OpenMapTiles düzenine yakındır / layer names follow OpenMapTiles loosely: `water, waterway, landcover, landuse, aeroway, transportation, building, place, poi`.
