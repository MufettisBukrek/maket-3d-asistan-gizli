# Giriş – Geçiş – Kalış (1/100) — Masa Başı 3D Montaj Asistanı

Üç küplü mimari maket projesinin **83 kesilmiş parçasını** ve **12 montaj adımını** telefon, tablet ve bilgisayarda etkileşimli olarak inceleyip adım adım kurmanızı sağlayan **Three.js r128** tabanlı 3D montaj rehberi.

> **Canlı Demo:** https://mufettisbukrek.github.io/maket-3d-asistan-gizli/lhc1nj2y16/

[![Canlı Demo](https://img.shields.io/badge/Canl%C4%B1%20Demo-3D%20Montaj%20Asistan%C4%B1-ff7a1a?style=for-the-badge)](https://mufettisbukrek.github.io/maket-3d-asistan-gizli/lhc1nj2y16/)
![Ölçek](https://img.shields.io/badge/%C3%96l%C3%A7ek-1%3A100-38bdf8?style=flat-square)
![Parça](https://img.shields.io/badge/Par%C3%A7a-83-22c55e?style=flat-square)
![Adım](https://img.shields.io/badge/Montaj%20Ad%C4%B1m%C4%B1-12-f59e0b?style=flat-square)

---

## Öne Çıkan Özellikler

- **Adım Adım ve Tek Tek Parça Modu:** 12 ana montaj adımı arasında geçiş yapabilir, her adım içinde parçaları tek tek inceleyip otomatik oynatabilirsiniz.
- **İlerleme Takibi:** Parçaları *yapıştırıldı* olarak işaretleyebilir (`0/83`), dilediğinizde sıfırlayabilirsiniz.
- **Elimdeki Parça Ne? Hızlı Bulucu:** Parça kodu (`G6`, `T14`, `T6B`, `K13` vb.) veya `mm` ölçüsü (`53`, `75`, `88` vb.) yazarak parçayı sahnede anında bulabilirsiniz.
- **9 Hazır Kamera Açısı:** *Perspektif*, *Ön (-Y)*, *Arka (+Y)*, *Sağ (+X)*, *Sol (-X)*, *Üst Plan*, *İç Rampa*, *İç Merdiven* ve *L-Perde*.
- **3 Görünüm Modu:** *LEGO Vurgu*, *Gerçekçi Maket* ve *X-Ray*.
- **Yatay Z-Kesit Dilimleyici:** `0–140 mm` arası serbest kesit ve hazır kot kısayolları (*140 Tümü*, *82 Galeri*, *52 Rampa*, *26 Giriş*).
- **Patlatılmış Görünüm (Explode):** `%0–%100` arasında parçaları birbirinden ayırarak birleşim mantığını görebilirsiniz.
- **3D Ölçüler & 1 cm Izgara:** Seçili parçanın `X / Y / Z` mesafelerini 3D olarak ve altlık üzerinde `10 mm` kareli kılavuz ızgarayı açabilirsiniz.
- **Yapıştırıcı Kenar Vurgusu:**
  - Yeşil: *Solventsiz Tutkal*
  - Pembe: *Pritt*
  - Mavi: *Çift Taraflı Bant*
- **Atölye & Mobil Dostu Arayüz:** *Ekranı Açık Tut* (Wake Lock), *HUD Gizle*, *Tam Ekran* ve büyük dokunmatik butonlar.

---

## Maket ve Sirkülasyon Özeti

| Özellik | Değer |
| :--- | :--- |
| **Proje Adı** | Giriş – Geçiş – Kalış (3 Küplü Mimari Maket) |
| **Ölçek / Revizyon** | `1/100` · `v2.1` |
| **Altlık Ölçüsü** | `300 × 300 × 4 mm` |
| **Toplam Parça / Adım** | `83` parça · `12` montaj adımı |
| **Giriş Rampası (`G10`)** | `z = 0 → 10 mm` (`11.31°`) |
| **Geçiş Rampası (`T8`)** | `z = 10 → 36 mm` (`19.12°`, ≤ 20°) |
| **Kalış İç Merdiveni (`K13/K14`)** | `z = 36 → 69 mm` (`11` rıht × `3 mm`, `28.81°`) |
| **Arka Açık Teras (`K16`)** | `z = 69 mm` |

---

## Kullanım İpuçları

- **Kamera:** Sürükleyerek döndürün, kaydırarak/iki parmakla yakınlaştırın, sağ tık/iki parmak sürükleme ile kaydırın.
- **Klavye:** `Sol Ok` / `Sağ Ok` tuşları ile önceki ve sonraki montaj adımına geçin.
- **Dokunmatik / Mobil:** Harici CDN bağımlılığı yoktur; **Three.js r128** ve **OrbitControls** doğrudan depo içindeki `./libs/` klasöründen yüklenir.

---

## Depo Yapısı

```text
.
├── .nojekyll
├── index.html                  # Kök bilgi sayfası
├── robots.txt
├── README.md
└── lhc1nj2y16/
    ├── index.html              # Masa Başı 3D Montaj Asistanı
    └── libs/
        ├── three.min.js        # Three.js r128 (yerel)
        └── OrbitControls.js    # OrbitControls r128 (yerel)
```
