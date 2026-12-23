---
title: "DaVinci Resolve iPad Quick Tour – Dark UI Chiaroscuro Lighting"
description: "Color Grading & Look-Dev study: DaVinci Resolve iPad Quick Tour – Dark UI Chiaroscuro Lighting — key/fill 8:1+ yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "DaVinci_Resolve_iPAD_QUICK_TOUR_Shorts_-RtpP_dG0B0"
category: "color_grading_lookdev"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [color_grading_lookdev, lighting, color-grading, blender, unreal-engine, remotion]
---

# DaVinci Resolve iPad Quick Tour – Dark UI Chiaroscuro Lighting

> **Category:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Siyah arayüzlerin gölgelerinde gizli bir yaratıcılık ve odaklanma hissiyatı; izleyici, aydınlık ekranın karanlık ortamda tek ışık kaynağı olduğu bir odada tek başına çalışır gibi kendini hissetmektedir.
- **Emotional Keywords:** `odaklanma`, `gizlilik`, `profesyonel`, `karanlık`, `sessiz yoğunluk`
- **Tension & Warmth:** Yüksek kontrastlı karanlık gölgeler ve neutral sıcaklık, izleyicide sessiz bir gerilim ve odaklanma yaratır; sıcaklık düşük olduğu için duygusal ısı yerine teknik disiplin baskındır.
- **Atmospheric Reference:** Noir sinematosu ve modern post-produksiyon odalarının gölgeli atmosferini anımsatan, 'dark room' estetiği.

## 2. Physical Lighting Setup
- **Key Light:** Ekranın kendi aydınlığı; sol üstten hafif bir açıyla yüz ve elleri vurgulayan, geniş ama düşük yoğunluklu bir alan ışığı etkisi.
- **Fill & Negative Fill:** Çevrede dolgu ışığı yoktur; negatif dolgu (shadow blocker) olarak karanlık masa ve arka plan kullanılmış, gölgeler koyu tutulmuştur.
- **Rim & Separation:** Ellerin kenarlarında mavi-pembe bir kenar ışığı (rim) var; bu, elleri arka plandan ayırıp derinlik katmaktadır.
- **Practical Motivation:** iPad ekranı ve klavyenin arka ışığı; sahne içindeki tek görünür ışık kaynaklarıdır.
- **Volumetrics & Atmosphere:** Hacimsel sis yok; toz veya hava etkisi yok, sadece ekran parlaması ve klavyenin mavi ışığı var.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#505070` `#101030` `#303030` `#505050`
- **Shadow Tint:** Koyu mavi-siyah (#101030) | **Highlight Tint:** Gri-mavi (#505050)
- **Harmony:** Monochromatic Dark / Analogous Cool
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler derinleştirilmiş, orta tonlar hafifçe koyulaştırılmış, doygunluk düşük, filmic rolloff var.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler sabit kalmış, siyah seviyeler korumış (shadow_luma_delta: 0.0)
  - *Gamma (Midtones):* Orta tonlar %4.0 daha koyulaştırılmış
  - *Gain (Highlights):* Parlak alanlar %5.0 daha koyulaştırılmış
  - *Contrast / S-Curve:* Kontrast aralığı %39 artmış, S-curve sertleşmiş
  - *Saturation:* Doygunluk %1.9 hafifçe artmış
  - *Halation / Bloom:* Highlight kenar parlaması (bloom/halation) minimum, ekran parlaması korumış

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area Light, Power: 45W, Size: 1.2m, Spread: 60°, Color Temperature: 5600K (Neutral)
- **World & Volume:** World: Nishita Sky (sun elevation -10°), Principled Volume Density: 0.001 (minimal), Ambient Occlusion: 0.5
- **Compositor:** Glare (Fog Glow, threshold 0.8), Color Balance (shadows slightly blue), Lens Distortion (subtle), Vignette node

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `14.0` lux | Source Angle `1.2°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.39) saturate(1.019) brightness(0.87) sepia(0.02)`
- **SVG `feColorMatrix`:** `0.98 0 0 0 0 0 0.98 0 0 0 0 0 0.92 0 0 0 0 0 1.0 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 20% 20%, #50507033 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.85) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 15% 15%, #50507022 0%, transparent 35%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.39) saturate(1.019) brightness(0.87) sepia(0.02)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 20% 20%, #50507033 0%, transparent 60%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 15% 15%, #50507022 0%, transparent 35%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.85) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ekran ışığı tek motivasyon kaynağı olduğunda, çevresel gölgeleri derin tutarak odaklanma artırılır.**
  - *Effect:* İzleyici arayüzün içine çekilir, dış dünyadan izole olur.
  - *Parameter:* `Area Light strength düşük, World strength düşük, Volume density minimal`
- **Karanlık arayüzlerde kenar ışığı (rim) nesneleri arka plandan ayırır ve 3D hissi verir.**
  - *Effect:* Derinlik ve profesyonel bir 'dark room' atmosfeti yaratır.
  - *Parameter:* `Rim Light: 150° açıdan, Power: 20W, Color: cool blue`
- **Siyah gölgelerin tamamen sıfıra inmemesi (lift 0), detay kaybını önler ve filmik kaliteyi korur.**
  - *Effect:* Gölgelerde hafif detay kalması, izleyiciye rahatlama ve gerçeklik hissiyatı verir.
  - *Parameter:* `Filmic/AgX rolloff, Shadow tint #101030, not pure #000000`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri tamamen siyaha (#000000) düşürmek, detay kaybı ve kaba görünüş
- ⚠️ Ekran dışında ekstra dolgu ışığı eklemek, karanlık odanın atmosferini bozmak
- ⚠️ Yüksek doygunluklu renk filtreleri uygulamak, profesyonel post-produksiyon hissiyatını bozmak
- ⚠️ Parlak alanlarda aşırı bloom/halation eklemek, ekranın okunabilirliğini azaltmak

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
