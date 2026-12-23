---
title: "Neo Tokyo Akira Rainy Street Grade – Teal-Moonlight Chiaroscuro"
description: "Neon & Cyberpunk Practical study: Neo Tokyo Akira Rainy Street Grade – Teal-Moonlight Chiaroscuro — key/fill 8:1 veya daha yüksek, yüksek dramatik kontrast., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "How_to_make_your_photos_look_like_NEO_TOKYO_from_AKIRA_Turned_a_rain_9-Vxb1wSuUM"
category: "neon_cyberpunk_practical"
media_type: "video"
analysis_mode: "SILENT_VISUAL_ONLY"
tags: [neon_cyberpunk_practical, lighting, color-grading, blender, unreal-engine, remotion]
---

# Neo Tokyo Akira Rainy Street Grade – Teal-Moonlight Chiaroscuro

> **Category:** [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]] | **Media:** `video` | **Mode:** `SILENT_VISUAL_ONLY` | **Key/Fill:** `8:1 veya daha yüksek, yüksek dramatik kontrast.`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Yağmurlu gece sokaklarında yalnızlık, gizem ve sızıntılı soğuk bir neo-noir huzursuzluğu.
- **Emotional Keywords:** `gizem`, `yalnızlık`, `sıcak-soğuk gerilim`, `sızıntı`, `futuristik melankoli`
- **Tension & Warmth:** Derin gölgeler ve dar ışık hüzmeleri izleyiciyi sokağa çekerken, teal-moonlight soğuğu duygusal mesafe yaratır; kırmızı neony ışıklar ise tehlike ve canlılık ipucu verir.
- **Atmospheric Reference:** Akira'nın Neo Tokyo atmosferine homage: yağmurla ıslak asfaltın yansımaları, neon işaretlerin gölgeye dökülmesi ve yüksek kontrastlı koyu tonlar.

## 2. Physical Lighting Setup
- **Key Light:** Sağ-önden gelen, düşük açıda, sert ve yönlü bir pratik neony ışık; 4800–5600 K moonlight bias, gölgeleri keskin kılar.
- **Fill & Negative Fill:** Çok az veya yok; negatif dolgu ile gölgeler koyu tutulur, orta tonlar baskılanır.
- **Rim & Separation:** Arka kenardan gelen mavi-teal kenar ışığı, figürü/sokak nesnelerini arka plandan ayırır ve yağmur damlalarını vurgular.
- **Practical Motivation:** Sokak lambaları, neony reklam işaretleri, araç farları ve ışık yansımaları; hepsi sahne içi görünür ışık kaynakları.
- **Volumetrics & Atmosphere:** Yoğun yağmur ve sis, ışık hüzmesi (bloom/halation) ve ışığın parçalanmasını artırır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#103050` `#101030` `#303030` `#105070`
- **Shadow Tint:** Derin teal-midnight blue (#101030 / #103050) | **Highlight Tint:** Soğuk mavi-teal ve kırmızı neony (#105070 / kırmızı akcent)
- **Harmony:** Complementary Teal-Orange (neon kırmızı / mavi-teal gölge)
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler erken kırpılmış (crushed blacks), orta tonlar baskılanmış, doygunluk hafifçe artırılmış, filmic rolloff var.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha koyulaştırılmış, shadow luma -7.0%
  - *Gamma (Midtones):* Orta tonlar baskılanmış, midtone luma -30.0%
  - *Gain (Highlights):* Parlak alanlar kısmi olarak kırpılmış, highlight luma -61.0%
  - *Contrast / S-Curve:* S-curve sertleştirilmiş, kontrast aralığı hafif daralmış (-5.0%)
  - *Saturation:* Doygunluk %9.9 artırılmış, özellikle neony kırmızı ve mavi tonlar
  - *Halation / Bloom:* Highlight kenar parlaması ve bloom artırılmış, yağmur yansımaları vurgulanmış

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 250W, Size 1.2m, Spread 45°, Blackbody 5200K, Position sağ-ön 30°
- **World & Volume:** World Nishita Sun 45°, Principled Volume Density 0.04, Anisotropy 0.3, Fog Color #103050
- **Compositor:** Glare (Fog Glow) 0.45, Lens Distortion k=0.08, Color Balance Lift #101030 / Gain #105070

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.22) saturate(1.10) brightness(0.88) sepia(0.04) hue-rotate(-2deg)`
- **SVG `feColorMatrix`:** `0.35 0.15 0.05 0 0  0.10 0.45 0.15 0 0  0.05 0.20 0.65 0 0  0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 78% 20%, #10507066 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(6,8,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 75% 22%, #FF2A2A30 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.22) saturate(1.10) brightness(0.88) sepia(0.04) hue-rotate(-2deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 78% 20%, #10507066 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FF2A2A30 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(6,8,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yağmur ışığı yansıtıyor → gölgeleri koyu tut, parlakları kırpma**
  - *Effect:* İzleyiciye sıcak-soğuk gerilim ve gizem verir
  - *Parameter:* `Principled Volume Density + Area Light Size`
- **Neon kenar ışığı figürü ayırır**
  - *Effect:* Derinlik ve sokağa varış hissi
  - *Parameter:* `Rim Light Position + Color #105070`
- **Teal-moonlight bias soğukluk katar**
  - *Effect:* Melankoli ve futuristik mesafe
  - *Parameter:* `Color Balance Lift #101030`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift artırmak) neo-noir gizemini bozar
- ⚠️ Sıcak amber/ton suresi eklemek Akira teal-moonlight estetiğine aykırıdır
- ⚠️ Bloom'u aşırı artırarak detayı kaybetmek
- ⚠️ Orta tonları çok fazla açmak; 8:1 kontrast kaybolur

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
