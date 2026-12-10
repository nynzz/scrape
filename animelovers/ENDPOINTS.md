# AnimeLovers V2 API Reference (`v1.1.0`)

Diekstrak secara statis dari `AnimeLovers V2 - Nonton Anime_1.1.0_APKPure.apk` (`com.animelovers.anime`, `versionCode: 28`).

> Aplikasi ini dibangun dengan **Flutter** (Dart AOT), sehingga endpoint ada di `lib/arm64-v8a/libapp.so`, bukan di `classes.dex`.
> Dokumen ini hanya mencakup endpoint katalog (read-only). Endpoint login, VIP, chat, nobar, dan komentar sengaja tidak didokumentasikan.

---

## 1. Base URL

| Tipe | URL |
|---|---|
| API | `https://apps.animekita.org/api/v1.1.0/` |
| Website | `https://animekita.org` |
| Download host | `https://dl.animekita.org/` |
| Sumber referensi slug | `https://otakudesu.lol/anime/`, `https://otakudesu.lol/genres/` |

Semua endpoint berupa file `.php` dengan query string, bukan REST.

---

## 2. Home & Katalog

| Endpoint | Parameter | Keterangan |
|---|---|---|
| `terbaru.php` | `page` | Daftar anime update terbaru |
| `baruupload.php` | `page` | Daftar episode baru diupload |
| `hype.php` | - | Anime sedang populer |
| `rekomendasi.php` | - | Rekomendasi anime |
| `jadwal.php` | - | Jadwal rilis mingguan |
| `movie.php` | - | Daftar movie |
| `anime-list.php` | - | Daftar seluruh anime (A-Z) |
| `genreseries.php` | `page` | Daftar anime per genre |

---

## 3. Search

| Endpoint | Parameter | Keterangan |
|---|---|---|
| `search.php` | `keyword` | Pencarian anime berdasarkan judul |
| `searchimage.php` | - | Pencarian anime dari gambar (upload) |

---

## 4. Detail & Episode

| Endpoint | Parameter | Keterangan |
|---|---|---|
| `series.php` | `url` | Detail anime beserta daftar episode |
| `chapter.php` | `url` | Detail episode dan sumber streaming |

`url` berisi slug anime / episode yang didapat dari response endpoint daftar di atas.

---

## 5. Konfigurasi

| Endpoint | Keterangan |
|---|---|
| `model/app-config.php` | Konfigurasi klien aplikasi |
