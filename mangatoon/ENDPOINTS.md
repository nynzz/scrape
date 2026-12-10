# MangaToon API Reference (`v3.39.05`)

Diekstrak secara statis dari `mangatoon-3-39-05.apk` (`mobi.mangatoon.comics.aphone`, `versionCode: 25755`).

---

## 1. Base URLs & Hosts

| Tipe | URL |
|---|---|
| API (SG) | `https://sg.mangatoon.mobi` |
| API (US West) | `https://api-us-west.mangatoon.mobi` |
| API (BR) | `https://api-br.mangatoon.mobi` |
| CDN Gambar/Media | `https://cn-e-pic.mangatoon.mobi` |
| CDN Alternatif | `https://cn.e.pic.mangatoon.mobi` |
| H5 / Webview | `https://h5.mangatoon.mobi`, `https://app-h5.mangatoon.mobi` |
| Share Link | `https://share.mangatoon.mobi/contents/detail?id=` |

---

## 2. Home & Discover

| Endpoint | Keterangan |
|---|---|
| `/api/homepage/discover` | Feed utama halaman Discover |
| `/api/homepage/banners` | Daftar banner promo / highlight di beranda |
| `/api/homepage/icons` | Ikon shortcut menu beranda |
| `/api/homepage/suggestions` | Rekomendasi konten beranda |
| `/api/homepage/commonSuggestions` | Rekomendasi umum |
| `/api/homepage/loadHomepageSuggestionItems` | Pagination item rekomendasi beranda |
| `/api/v2/mangatoon-api/extra/firstReleaseContent` | Rilisan perdana / konten baru |
| `/api/v2/mangatoon-api/recommend/watchNext` | Rekomendasi tonton/baca selanjutnya |

---

## 3. Search

| Endpoint | Keterangan |
|---|---|
| `/api/v2/mangatoon-api/search/list` | Pencarian konten (komik/novel) |
| `/api/v2/mangatoon-api/search/tab` | Tab hasil pencarian |
| `/api/v2/mangatoon-api/search/authors` | Pencarian berdasarkan kreator/penulis |
| `/api/search/autoCompleteV2` | Saran kata kunci (*autocomplete*) |
| `/api/search/hotWords` | Kata kunci populer (*trending search*) |

---

## 4. Ranking, Genre & Filter

| Endpoint | Keterangan |
|---|---|
| `/api/rankings/newContentRankingList` | Daftar peringkat konten |
| `/api/rankings/newFilters` | Filter kategori peringkat |
| `/api/v2/mangatoon-api/rank/topTags` | Tag populer di peringkat |
| `/api/channel/genres` | Daftar genre |
| `/api/channel/genreCategories` | Kategori di dalam genre |
| `/api/channel/genreFilters` | Filter halaman genre |
| `/api/channel/contentFiltersV3` | Filter konten v3 |
| `/api/channel/pages` | Halaman channel |
| `/api/content/list` | Daftar konten terfilter |
| `/api/content/filtersInChannelPageNew` | Filter di halaman channel |
| `/api/content/filtersInListPage` | Filter di halaman list |

---

## 5. Detail Konten & Episode

| Endpoint | Keterangan |
|---|---|
| `/api/content/detail` | Detail lengkap komik / novel |
| `/api/content/info` | Informasi ringkas konten |
| `/api/content/episodes` | Daftar episode / chapter |
| `/api/content/episodeExtend` | Metadata tambahan episode |
| `/api/content/extend` | Metadata tambahan konten |
| `/api/content/mayLike` | Konten serupa (*You May Also Like*) |
| `/api/content/seriesContents` | Konten dalam satu seri |
| `/api/content/highlights` | Highlight konten |
| `/api/content/getContentUpdateInfo` | Info jadwal/status update |
| `/api/content/getContentShareText` | Teks untuk fitur share |
| `/api/cartoons/pictures` | Daftar gambar episode komik |
| `/api/fictions/content` | Konten teks novel |
| `/api/animation/playUrl` | URL stream animasi |
| `/api/audio/playUrl` | URL stream audio |

---

## 6. Komentar & Komunitas (Read Endpoints)

| Endpoint | Keterangan |
|---|---|
| `/api/comments/index` | Daftar komentar pada konten/episode |
| `/api/comments/hotComments` | Komentar terpopuler |
| `/api/comments/detail` | Detail utas komentar |
| `/api/comments/getScoreComment` | Komentar ulasan/rating |
| `/api/v2/community/category/list` | Daftar kategori komunitas |
| `/api/v2/community/category/categoryTopicList` | Topik berdasarkan kategori |
| `/api/v2/community/search/posts` | Pencarian postingan komunitas |
| `/api/v2/community/search/topics` | Pencarian topik komunitas |
| `/api/v2/mangatoon-api/comics-boom-interactive/getBarrageList` | Daftar komentar *barrage* / *danmaku* |

---

## 7. Konfigurasi & Bahasa

| Endpoint | Keterangan |
|---|---|
| `/api/configurations/mangatoon_android_config.json` | Konfigurasi klien Android |
| `/api/Abtest/configs` | Konfigurasi A/B test |
| `/api/v2/mangatoon-api/common/getRecommendLanguage` | Deteksi rekomendasi bahasa (`_language`) |
