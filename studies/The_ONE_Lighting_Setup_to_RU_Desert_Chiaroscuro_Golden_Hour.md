---
title: "Desert Chiaroscuro: Golden Hour Silhouette Lighting Setup"
description: "Chiaroscuro & Noir study: Desert Chiaroscuro: Golden Hour Silhouette Lighting Setup — key/fill 8:1 veya daha yüksek; dolgu ışığı yoktur, tam kontrastlı gölge-ışık ayrımı., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighti"
source_id: "The_ONE_Lighting_Setup_to_RULE_Them_All_phoXujgFLQ4"
category: "chiaroscuro_noir"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [chiaroscuro_noir, lighting, color-grading, blender, unreal-engine, remotion]
---

# Desert Chiaroscuro: Golden Hour Silhouette Lighting Setup

> **Category:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; dolgu ışığı yoktur, tam kontrastlı gölge-ışık ayrımı.`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, geniş boşlukta tek başına kalma ve sessiz bir hikayenin başlangıcı hissiyle izleyiciyi içine çeker; gölge ve ışık arasındaki güç dengesinde gizem ve melanşoli bir arada yaşanır.
- **Emotional Keywords:** `izolasyon`, `gizem`, `sessizlik`, `dramatik`, `sıcaklık`, `tek başına kalma`
- **Tension & Warmth:** Derin gölgeler ve yüksek kontrast izleyicide bir gerilim yaratırken, altın sarısı ışık sıcak bir duygusal bağ kurar; bu karışım, izleyiciyi aynı anda merak ve huzur arasında tutar.
- **Atmospheric Reference:** Klasik western ve modern desert-noir filmlerinin atmosferini anımsatan, kare içinde boşluğun ve tek figürün ön planda olduğu sinematik bir his.

## 2. Physical Lighting Setup
- **Key Light:** Güneş, arka-üstten (back-top) ve sağdan gelen sert doğal ışık; figürü tam karanlık siluet haline getirir, gölge uzun ve keskin olur.
- **Fill & Negative Fill:** Dolgu ışığı yoktur; negatif dolgu (shadow blocker) olarak sahnenin kendi karanlık gölgeleri kullanılır, böylece kontrast maksimize edilir.
- **Rim & Separation:** Güneşin arka kenardan gelen ışığı, figürün omuz ve baş etrafında ince bir altın sarısı kenar ışığı (rim) oluşturur, bu da figürü arka plandan ayırır.
- **Practical Motivation:** Sahne içindeki tek görünür ışık kaynağı güneş; doğal ışık kaynağı olarak motivasyon sağlar ve sahnenin gerçekçiliğini korur.
- **Volumetrics & Atmosphere:** Ortamda ince toz veya sis hüzmesi var; güneş ışığı bu partikülleri vurgulayarak hacimsel bir derinlik ve atmosferik kalınlık yaratır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#D09030` `#F0F0F0` `#D07030` `#D0D0B0`
- **Shadow Tint:** Derin siyah-kahverengi, hafif mavi-gri gölge eğilimi | **Highlight Tint:** Altın sarı, pembe-sarı, krem tonlu parlak alanlar
- **Harmony:** Complementary Teal-Orange (gölge mavi-gri ile parlak alan altın sarı arasındaki zıtlık)
- **Grading Notes:** S-curve kontrast artırılmış, filmic rolloff uygulanmış; doygunluk orta seviyede, gölgeler derinleştirilmiş, parlak alanlarda hafif halation/bloom var.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler biraz daha kararlaştırıldı (shadow_luma_delta: -1.0)
  - *Gamma (Midtones):* Orta tonlar koyulaştırıldı (midtone_luma_delta: -11.0)
  - *Gain (Highlights):* Parlak alanlar kısmen koyulaştı (highlight_luma_delta: -13.0)
  - *Contrast / S-Curve:* Kontrast aralığı daraldı (contrast_range_delta: -8.0), S-curve sertliği artırıldı
  - *Saturation:* Doygunluk neredeyse değişmedi (saturation_delta_pct: 0.6)
  - *Halation / Bloom:* Parlak kenarlarda hafif bir bloom/halation var, after'da biraz daha belirgin

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışığı, güç: 5.0 W/m², boyut: 0.1, spread: 0°, Kelvin: 5500K (Blackbody), yön: arka-üstten sağdan
- **World & Volume:** World: Nishita Sky, güneş açısı: 45°, Principled Volume Density: 0.02, Anisotropy: 0.3, toz partikül yoğunluğu
- **Compositor:** Glare (Fog Glow), Lens Distortion (hafif), Color Balance (gölgelere mavi-gri, parlaklara altın sarı)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `6.2` lux | Source Angle `0.65°` | Temp `4200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.015`
- **Post Process Volume:** EV100 `[-2.0, 1.5]` | Bloom `0.45` | Vignette `0.43`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(1.01) brightness(0.97) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.30 0.30 0.30 0 0 0.25 0.25 0.25 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(1.01) brightness(0.97) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Arka-üstten gelen sert ana ışık figürü siluete dönüştürür ve gölgeyi derinleştirir.**
  - *Effect:* İzleyicide gizem ve izolasyon hissi yaratır; figürün kimliği gizlenir, odaklama boşluğa kayar.
  - *Parameter:* `Sun ışık yönü ve boyutu (küçük boyut = sert gölge)`
- **Negatif dolgu kullanımı kontrastı maksimize eder, orta tonları koyulaştırır.**
  - *Effect:* Dramatik gerilim artar, sahne daha ağır ve sinematik hissettirir.
  - *Parameter:* `Fill ışığının kapatılması / negatif fill panel ekleme`
- **Arka kenar ışığı (rim) figürü arka plandan ayırır ve derinlik verir.**
  - *Effect:* İzleyici figürü daha net algılar, sahne iki boyutlu görünmez.
  - *Parameter:* `Rim Light (Area Light, arka kenardan, düşük güç)`
- **Hacimsel toz/sis, güneş ışığını saçlayarak atmosferik derinlik yaratır.**
  - *Effect:* Sahne daha geniş ve havalandırılmış hissettirir, izleyici ortamın içinde hissetmeye başlar.
  - *Parameter:* `Principled Volume Density ve Anisotropy`

### Anti-Patterns to Avoid
- ⚠️ Dolgu ışığı eklemek gölgeleri açar ve dramatik kontrastı bozar.
- ⚠️ Aşırı doygunluk, altın sarı tonunu yapay ve kitsch hale getirir.
- ⚠️ Merkezden gelen düz ışık siluet etkisini yok eder, figürün gizemi kaybolur.
- ⚠️ Vignette eksikliği kenarlarda dikkat dağıtabilir, odaklama figüre kaymaz.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
