# MANGA Plus by SHUEISHA API Reference (`v2.8.0`)

Diekstrak secara statis dari `jp.co.shueisha.mangaplus.apk` (di dalam `MANGA+Plus+by+SHUEISHA_2.8.0_APKPure.xapk`, `versionCode: 271`).

---

## 1. Base URLs & Format Payload

| Tipe | URL |
|---|---|
| **API Utama (Protobuf)** | `https://jumpg-api.tokyo-cdn.com/api/` |
| **Webfront** | `https://jumpg-webfront.tokyo-cdn.com` |
| **Web API Store** | `https://jumpg-webapi.tokyo-cdn.com/www/store` |
| **MANGA Plus Creators** | `https://mangaplus-creators.jp/asp-mp-api/v1/headline_` |
| **Web Portal** | `https://mangaplus.shueisha.co.jp/` |

### Query Parameter Wajib (Global)
Dari builder URL di `classes4.dex`, setiap request ke `jumpg-api.tokyo-cdn.com/api/` menyertakan parameter:
```text
https://jumpg-api.tokyo-cdn.com/api/<endpoint>?os=android&os_ver=<SDK_INT>&app_ver=271
```
- `os`: `android`
- `os_ver`: `Build.VERSION.SDK_INT` (misal `34` / `35`)
- `app_ver`: `271` (sesuai `versionCode` APK `2.8.0`)

> **Catatan Format:** Endpoint `jumpg-api.tokyo-cdn.com/api/` mengembalikan response biner **Protocol Buffers (Protobuf)**, bukan JSON.

---

## 2. Home & Featured

| Endpoint | Keterangan |
|---|---|
| `home_v6` | Feed utama halaman Home |
| `featured` | Daftar judul unggulan (*Featured*) |
| `featured_banner` | Banner carousel unggulan |
| `recommended_title_list` | Daftar rekomendasi judul |
| `update_title_list` | Daftar judul yang baru update |

---

## 3. Daftar Judul, Search & Ranking

| Endpoint | Keterangan |
|---|---|
| `title_list/all_v3` | Katalog seluruh judul manga |
| `title_list/rankingV2` | Peringkat judul (*Hottest* / *Trending*) |
| `title_list/search` | Pencarian judul manga |
| `title_list/bookmark` | Daftar bookmark |
| `title_list/favorite_titles` | Daftar judul favorit |
| `title_list/history` | Riwayat baca |
| `popular_weekly_title_list` | Populer mingguan (Creators / Independen) |
| `popular_monthly_title_list` | Populer bulanan |
| `new_post_title_list` | Rilisan / postingan baru |
| `monthly_challenge_title_list` | Daftar *Monthly Challenge* |

---

## 4. Detail Judul, Reader & Komentar

| Endpoint | Keterangan |
|---|---|
| `title_detail` | Detail manga (v1) |
| `title_detail_v4` | Detail manga & daftar chapter (v4) |
| `manga_viewer_v3` | Data halaman gambar chapter untuk reader (v3) |
| `comment` | Daftar komentar pada chapter |
| `comment_like` | Aksi like pada komentar |

---

## 5. Subscription & WebView

| Endpoint | Keterangan |
|---|---|
| `subscription` | Info paket langganan (*MANGA Plus MAX*) |
| `introduce_subscription` | Halaman pengenalan langganan |
| `web_view` | Konten webview internal |
