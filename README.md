# Scrape — Mobile API Reference Documentation

Dokumentasi referensi endpoint API publik/katalog hasil inspeksi statis APK Android untuk keperluan pembelajaran, riset arsitektur API, dan referensi pengembangan aplikasi.

> **Disclaimer:** Repositori ini hanya berisi **dokumentasi struktur endpoint katalog** (tanpa skrip *bypass* autentikasi, *paywall*, VIP, koin, maupun proteksi konten berbayar).

---

## Daftar Layanan

| Layanan | Package / Versi APK | Dokumentasi |
|---|---|---|
| **MangaToon** | `mobi.mangatoon.comics.aphone` (`v3.39.05`) | [mangatoon/ENDPOINTS.md](./mangatoon/ENDPOINTS.md) |
| **MANGA Plus by SHUEISHA** | `jp.co.shueisha.mangaplus` (`v2.8.0`) | [mangaplus/ENDPOINTS.md](./mangaplus/ENDPOINTS.md) |
| **Auvalys** | `com.auvalys.music` (`v5.0.2`) | [auvalys/ENDPOINTS.md](./auvalys/ENDPOINTS.md) · [UI & Live Poster](./auvalys/UI_AND_FEATURES.md) |
| **GreenTuber** | `by.green.tuber` (`v0.2.0.5`) | [greentuber/ENDPOINTS.md](./greentuber/ENDPOINTS.md) |
| **AnimeLovers V2** | `com.animelovers.anime` (`v1.1.0`) | [animelovers/ENDPOINTS.md](./animelovers/ENDPOINTS.md) |

---

## Ringkasan Cepat: MangaToon (`v3.39.05`)

### Base URLs
- **Primary API (Regional):**
  - `https://sg.mangatoon.mobi`
  - `https://api-us-west.mangatoon.mobi`
  - `https://api-br.mangatoon.mobi`
- **Media / Asset CDN:**
  - `https://cn-e-pic.mangatoon.mobi`
  - `https://cn.e.pic.mangatoon.mobi`
- **Web / H5:**
  - `https://h5.mangatoon.mobi`
  - `https://app-h5.mangatoon.mobi`

### Konvensi Request & Response
- **Query Parameter Umum:** `_language` (kode bahasa, misal `id`, `en`, `es`, `pt`, `th`, `vi`, `zh`)
- **Format Body (`POST`):** `application/json; charset=utf-8` (mendukung `Content-Encoding: gzip`)
- **Envelope Response:**
  ```json
  {
    "status": "success",
    "data": {}
  }
  ```
  Jika gagal, server mengembalikan field `error_code` / `error-msg` / `error`.

### Fitur Utama Katalog
- **Home & Discover:** `/api/homepage/discover`, `/api/homepage/banners`, `/api/homepage/suggestions`
- **Search:** `/api/v2/mangatoon-api/search/list`, `/api/search/autoCompleteV2`, `/api/search/hotWords`
- **Ranking & New Release:** `/api/rankings/newContentRankingList`, `/api/v2/mangatoon-api/rank/topTags`, `/api/v2/mangatoon-api/extra/firstReleaseContent`
- **Genre & Filter:** `/api/channel/genres`, `/api/channel/genreFilters`, `/api/channel/contentFiltersV3`, `/api/content/list`
- **Detail & Episode:** `/api/content/detail`, `/api/content/info`, `/api/content/episodes`, `/api/content/mayLike`

Lihat daftar lengkap seluruh endpoint di [mangatoon/ENDPOINTS.md](./mangatoon/ENDPOINTS.md).
