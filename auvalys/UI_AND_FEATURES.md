# Auvalys `v5.0.2` — UI, Liquid Glass, Dynamic Island & Live Poster Architecture

Diekstrak secara statis dari `Auvalys-5.0.2.apk` (`com.auvalys.music`, `versionCode: 502`).

---

## 1. Struktur Modul & Activity UI (`com.auvalys.music.feature.*`)

| Komponen / Activity | Fungsi |
|---|---|
| `MainActivity` | Host utama Jetpack Compose UI |
| `feature/poster/PosterActivity` | Pembuat Poster Lagu & Live Poster (gambar + video) |
| `feature/lyrics/share/ShareVideoActivity` | Pembuat & eksportir Video Lirik (`Movies/Auvalys`) |
| `feature/ambient/AmbientActivity` | Mode Ambient layar penuh |
| `feature/night/NightActivity` | Layar Malam (*Night mode display*) |
| `feature/lockscreen/LockScreenActivity` | Tampilan pemutar di Lock Screen |
| `feature/widget/Widget{1x1,2x2,2x4,4x1,4x2}Provider` | Home Screen Widget (5 ukuran) + `WidgetSettingsActivity` |

---

## 2. Liquid Glass Engine (`v5.0.2` AGSL Shaders)

Dibandingkan versi sebelumnya, `Auvalys 5.0.2` menyederhanakan uniform `size` + `angle` dan meng-upgrade **Chromatic Aberration** menjadi **7-Tap Spectral Dispersion** (Red, Orange, Yellow, Green, Cyan, Blue, Purple).

### A. Refraction + 7-Tap Spectral Dispersion Shader
```glsl
uniform shader content;

uniform float2 size;
uniform float2 offset;
uniform float4 cornerRadii;
uniform float refractionHeight;
uniform float refractionAmount;
uniform float depthEffect;
uniform float chromaticAberration;

float radiusAt(float2 coord, float4 radii) {
    if (coord.x >= 0.0) {
        if (coord.y <= 0.0) return radii.y;
        else return radii.z;
    } else {
        if (coord.y <= 0.0) return radii.x;
        else return radii.w;
    }
}

float sdRoundedRect(float2 coord, float2 halfSize, float radius) {
    float2 cornerCoord = abs(coord) - (halfSize - float2(radius));
    float outside = length(max(cornerCoord, 0.0)) - radius;
    float inside = min(max(cornerCoord.x, cornerCoord.y), 0.0);
    return outside + inside;
}

float2 gradSdRoundedRect(float2 coord, float2 halfSize, float radius) {
    float2 cornerCoord = abs(coord) - (halfSize - float2(radius));
    if (cornerCoord.x >= 0.0 || cornerCoord.y >= 0.0) {
        return sign(coord) * normalize(max(cornerCoord, 0.0));
    } else {
        float gradX = step(cornerCoord.y, cornerCoord.x);
        return sign(coord) * float2(gradX, 1.0 - gradX);
    }
}

float circleMap(float x) {
    return 1.0 - sqrt(1.0 - x * x);
}

half4 main(float2 coord) {
    float2 halfSize = size * 0.5;
    float2 centeredCoord = (coord + offset) - halfSize;
    float radius = radiusAt(coord, cornerRadii);

    float sd = sdRoundedRect(centeredCoord, halfSize, radius);
    if (-sd >= refractionHeight) {
        return content.eval(coord);
    }
    sd = min(sd, 0.0);

    float d = circleMap(1.0 - -sd / refractionHeight) * refractionAmount;
    float gradRadius = min(radius * 1.5, min(halfSize.x, halfSize.y));
    float2 grad = normalize(gradSdRoundedRect(centeredCoord, halfSize, gradRadius) + depthEffect * normalize(centeredCoord));

    float2 refractedCoord = coord + d * grad;
    float dispersionIntensity = chromaticAberration * ((centeredCoord.x * centeredCoord.y) / (halfSize.x * halfSize.y));
    float2 dispersedCoord = d * grad * dispersionIntensity;

    half4 color = half4(0.0);

    half4 red = content.eval(refractedCoord + dispersedCoord);
    color.r += red.r / 3.5;
    color.a += red.a / 7.0;

    half4 orange = content.eval(refractedCoord + dispersedCoord * (2.0 / 3.0));
    color.r += orange.r / 3.5;
    color.g += orange.g / 7.0;
    color.a += orange.a / 7.0;

    half4 yellow = content.eval(refractedCoord + dispersedCoord * (1.0 / 3.0));
    color.r += yellow.r / 3.5;
    color.g += yellow.g / 3.5;
    color.a += yellow.a / 7.0;

    half4 green = content.eval(refractedCoord);
    color.g += green.g / 3.5;
    color.a += green.a / 7.0;

    half4 cyan = content.eval(refractedCoord - dispersedCoord * (1.0 / 3.0));
    color.g += cyan.g / 3.5;
    color.b += cyan.b / 3.0;
    color.a += cyan.a / 7.0;

    half4 blue = content.eval(refractedCoord - dispersedCoord * (2.0 / 3.0));
    color.b += blue.b / 3.0;
    color.a += blue.a / 7.0;

    half4 purple = content.eval(refractedCoord - dispersedCoord);
    color.r += purple.r / 7.0;
    color.b += purple.b / 3.0;
    color.a += purple.a / 7.0;

    return color;
}
```

### B. Specular Rim Highlight Shader (Angle-based)
```glsl
uniform float2 size;
uniform float4 cornerRadii;
layout(color) uniform half4 color;
uniform float angle;
uniform float falloff;

// (radiusAt & gradSdRoundedRect sama seperti di atas)

half4 main(float2 coord) {
    float2 halfSize = size * 0.5;
    float2 centeredCoord = coord - halfSize;
    float radius = radiusAt(coord, cornerRadii);

    float gradRadius = min(radius * 1.5, min(halfSize.x, halfSize.y));
    float2 grad = gradSdRoundedRect(centeredCoord, halfSize, gradRadius);
    float2 normal = float2(cos(angle), sin(angle));
    float d = dot(grad, normal);
    float intensity = pow(abs(d), falloff);
    return color * intensity;
}
```

---

## 3. Dynamic Island Overlay

- Memerlukan izin `android.permission.SYSTEM_ALERT_WINDOW` (`Settings.canDrawOverlays(context)`).
- Menggunakan `WindowManager.LayoutParams`:
  - `type = WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY` (`2038`)
  - `format = PixelFormat.TRANSLUCENT` (`-3`)
  - `gravity = 0x00800033` (`Gravity.RELATIVE_LAYOUT_DIRECTION or Gravity.TOP or Gravity.START`)
- Mendukung konfigurasi ukuran, radius, posisi/kamera snap, animasi pill ↔ expanded card, serta sinkronisasi dengan widget (`Dynamic Island dan widget`).

---

## 4. Poster Lagu & Live Poster Song (AI + Video Pipeline)

Fitur **Poster** (`PosterActivity`) dan **Video Lirik / Live Poster** (`ShareVideoActivity`) di `Auvalys 5.0.2` berjalan **100% on-device** menggunakan **ONNX Runtime** (`libonnxruntime.so`, `libonnxruntime4j_jni.so`) dan **Android MediaCodec**:

1. **AI Subject Segmentation (Depth Effect / Pemisahan Orang):**
   - Asset: `assets/poster/modnet.aumn` → diekstrak menjadi `modnet-v1.onnx.part`.
   - Model **MODNet** memisahkan subjek/orang dari background foto atau frame video sehingga teks judul lagu / lirik bisa ditempatkan **di belakang subjek** (*depth effect*).
2. **AI Super-Resolution Upscaler:**
   - Asset: `assets/poster/realesr.aumn` → diekstrak menjadi `realesr-general-x4v3-v1.onnx.part`.
   - Model **Real-ESRGAN (`realesr-general-x4v3`)** untuk meningkatkan resolusi gambar/poster sebelum disimpan.
3. **Video Encoding & Output:**
   - Menggunakan `MediaCodec` + `MediaMuxer` dengan codec video `"video/avc"` (H.264) dan audio `"audio/mp4a-latm"` (AAC).
   - Output disimpan langsung ke Galeri:
     - **Poster Gambar:** `Pictures/Auvalys`
     - **Live Poster / Video Lirik:** `Movies/Auvalys`
