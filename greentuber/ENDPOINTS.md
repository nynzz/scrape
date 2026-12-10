# GreenTuber API Reference (`v0.2.0.5`)

Diekstrak secara statis dari `by.green.tuber.apk` (di dalam `GreenTuber+block+ads+on+videos_0.2.0.5_APKPure.xapk`, `versionCode: 154`).

---

## 1. Arsitektur Extractor
- GreenTuber dibangun di atas **NewPipeExtractor** (mendukung YouTube, YouTube Music, dan PeerTube/SepiaSearch).
- Beberapa URL YouTube di dalam DEX menggunakan token pemisah `_srt_` (contoh: `https://www.yo_srt_utube.com` → `https://www.youtube.com`) yang dibersihkan saat runtime.

---

## 2. YouTube & YouTube Music (InnerTube & Feeds)

| Endpoint / URL | Keterangan |
|---|---|
| `https://www.youtube.com/youtubei/v1/` | API utama InnerTube (video, browse, player, next) |
| `https://m.youtube.com/youtubei/v1/` | InnerTube mobile client |
| `https://music.youtube.com/youtubei/v1/` | InnerTube YouTube Music |
| `https://music.youtube.com/youtubei/v1/search?alt=json&key=` | Pencarian YouTube Music |
| `https://music.youtube.com/youtubei/v1/music/get_search_suggestions?alt=json&key=` | Saran pencarian YouTube Music |
| `https://suggestqueries.google.com/complete/search?client=` | Saran kata kunci pencarian Google/YouTube |
| `https://www.youtube.com/feeds/videos.xml?user=` | RSS feed video channel |
| `https://www.youtube.com/feed/trending` | Daftar video trending |
| `https://i.ytimg.com/vi/` | CDN thumbnail video |
| `/api/timedtext` | Pengambilan subtitle / caption video |
| `https://www.youtube.com/youtubei/v1/reel/reel_item_watch` | Pemutaran / detail item **YouTube Shorts** (`reelWatchEndpoint`) |
| `https://www.youtube.com/youtubei/v1/reel/reel_watch_sequence` | Feed / urutan swipe **YouTube Shorts** (`REEL_WATCH_INPUT_TYPE_SEEDLESS`) |
| `https://www.youtube.com/shorts/<videoId>` | URL web / link handler YouTube Shorts (`/shorts/`) |

---

## 3. PeerTube / SepiaSearch (Modul NewPipeExtractor)

| Endpoint / Host | Keterangan |
|---|---|
| `https://sepiasearch.org` | Mesin pencari lintas instance PeerTube |
| `https://framatube.org` | Instance default PeerTube |
| `/api/v1/videos?sort=-trending` | Video trending PeerTube |
| `/api/v1/videos?sort=-publishedAt` | Video terbaru PeerTube |
| `/api/v1/search/videos?search=` | Pencarian video PeerTube |
| `/api/v1/video-playlists/` | Playlist PeerTube |

---

## 4. Backend Konfigurasi & Telemetry GreenTuber

| Endpoint | Keterangan |
|---|---|
| `https://greentuapp.com/api.php?method=appOpen` | Event pembukaan aplikasi |
| `https://greentuapp.com/api.php?method=getFunc` | Pengambilan konfigurasi fitur |
| `https://greentuapp.com/api.php?method=getJsonForPatch` | Pengambilan JSON patch extractor |
| `https://cloud.yougreentube.com/api.php?method=getFunc` | Mirror konfigurasi fitur |
| `https://cloud.yougreentube.com/api.php?method=getJsonForPatch` | Mirror JSON patch extractor |
| `https://res.yougreentube.com` | Host resource statis |
| `https://stats.utuber.top/api/log-event` | Logging event aplikasi |
