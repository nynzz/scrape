# Auvalys API Reference (`v5.0.2`)

Diekstrak secara statis dari `Auvalys-5.0.2.apk` (`com.auvalys.music`, `versionCode: 502`).

---

## 1. Music Streaming & Catalog

| Provider | Base URL / Endpoint | Keterangan |
|---|---|---|
| **YouTube Music (InnerTube)** | `https://music.youtube.com/youtubei/v1/` | API utama katalog, search, browse, playlist, radio, & streaming |
| **YouTube Visitor ID** | `/youtubei/v1/visitor_id?prettyPrint=false` | Pengambilan `visitorData` |
| **Spotify Pathfinder** | `https://api-partner.spotify.com/pathfinder/v2/query` | Query metadata / katalog Spotify |
| **Spotify Client Token** | `https://clienttoken.spotify.com/v1/clienttoken` | Token klien web Spotify |
| **Apple Music Catalog** | `https://amp-api.music.apple.com/v1/catalog/` | Metadata katalog Apple Music |
| **iTunes Search** | `https://itunes.apple.com/search` | Pencarian lagu/album/artwork iTunes |

---

## 2. Multi-Provider Lyrics

| Provider | Endpoint |
|---|---|
| **LrcLib** | `https://lrclib.net/api/search` |
| **KuGou** | `https://lyrics.kugou.com/search`, `https://lyrics.kugou.com/download` |
| **BetterLyrics** | `https://api.betterlyrics.org/getLyrics` |
| **Unison (BetterLyrics)** | `https://unison.betterlyrics.org`, `https://unison.boidu.dev/lyrics` |
| **Lrc.red** | `https://lrc.red/search.json`, `https://lrc.red/s/` |
| **Binimum Lyrics** | `https://lyrics-api.binimum.org/` |
| **PaxSenix (Apple Music Lyrics)** | `https://lyrics.paxsenix.org/apple-music/lyrics` |

---

## 3. Translation & AI Providers (BYOK)

| Layanan | Endpoint |
|---|---|
| **Google Translate** | `https://translate.googleapis.com/translate_a/single?client=gtx&sl=auto&dt=t&tl=` |
| **DeepL (Free / Pro)** | `https://api-free.deepl.com/v2/translate`, `https://api.deepl.com/v2/translate` |
| **OpenAI** | `https://api.openai.com/v1/chat/completions` |
| **Anthropic (Claude)** | `https://api.anthropic.com/v1/messages` |
| **Google Gemini (OpenAI Compat)** | `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions` |
| **xAI (Grok)** | `https://api.x.ai/v1/chat/completions` |
| **OpenRouter** | `https://openrouter.ai/api/v1/chat/completions` |
