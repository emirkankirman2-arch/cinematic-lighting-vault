---
title: "You_Asked_I_Answer_-_Lighting_Looks_Unnatural_0tUKRltfOPk"
description: "Neon & Cyberpunk Practical study: You_Asked_I_Answer_-_Lighting_Looks_Unnatural_0tUKRltfOPk — key/fill High Contrast / Chiaroscuro (8:1+), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "You_Asked_I_Answer_-_Lighting_Looks_Unnatural_0tUKRltfOPk"
category: "neon_cyberpunk_practical"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [neon_cyberpunk_practical, lighting, color-grading, blender, unreal-engine, remotion]
---

# You_Asked_I_Answer_-_Lighting_Looks_Unnatural_0tUKRltfOPk

> **Category:** [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `High Contrast / Chiaroscuro (8:1+)`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Yüksek kontrastlı chiaroscuro (gölge %69) ve keskin siluet gerilimi
- **Emotional Keywords:** `chiaroscuro`, `high-contrast`, `deep-shadow`
- **Tension & Warmth:** Ölçülen dinamik aralık (114, gölge %69.0, parlaklık %16.1) ve Balanced / Neutral dengesi üzerinden odak yönlendirilir.
- **Atmospheric Reference:** Işık yönü, kontrast oranı ve renk sıcaklığıyla sahnenin ruh hali desteklenir.

## 2. Physical Lighting Setup
- **Key Light:** Tight hard/medium-hard side key (60-90 deg, high contrast 8:1+) carving silhouette
- **Fill & Negative Fill:** Controlled low fill / negative fill on shadow side
- **Rim & Separation:** Targeted edge/rim catch separating subject silhouette from backdrop
- **Practical Motivation:** Environment-motivated window, sky, or practical light direction
- **Volumetrics & Atmosphere:** Negative fill blocking bounce light to preserve deep obsidian shadow pockets

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#505050` `#707070` `#B0B0B0`
- **Shadow Tint:** Neutral charcoal shadow base | **Highlight Tint:** Balanced neutral-warm specular
- **Harmony:** Complementary / 60-30-10 tonal hierarchy
- **Grading Notes:** Preserve highlight rolloff; avoid crushed pure 0.0 blacks.
- **Before → After Active:** `False`
  - *Lift (Shadows):* Shadow Luma delta: 0.0 (Cool/neutral shadow toe deepening to carve silhouette separation)
  - *Gamma (Midtones):* Midtone Luma delta: -1.0 (Preserves skin/material tonal weight without muddy mid-gray collapse)
  - *Gain (Highlights):* Highlight Luma delta: 0.0 (Filmic soft rolloff + warm specular roll)
  - *Contrast / S-Curve:* Dynamic Range delta: 0.0 | Gentle filmic S-curve
  - *Saturation:* HSV Saturation delta: -0.0% (Selective vibrance)
  - *Halation / Bloom:* Subtle red-amber halation glow around >85% specular edges

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Dual Area + Mesh Emissive Practicals (Power 180W, Size 0.4m, Spread 45°, Cyan/Magenta Color Mix)
- **World & Volume:** Low-density Principled Volume (0.005 - 0.025) + Nishita/HDRI
- **Compositor:** Fog Glow Glare (Threshold 1.2) + subtle filmic lens vignette

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `1.8` lux | Source Angle `3.5°` | Temp `7200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.028`
- **Post Process Volume:** EV100 `[-1.8, 1.2]` | Bloom `1.15` | Vignette `0.62`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.22) saturate(1.05) brightness(0.92) sepia(0.0) hue-rotate(0deg)`
- **SVG `feColorMatrix`:** `1.04 0.00 0.00 0 0.00  0.00 1.02 0.00 0 0.00  0.00 0.00 1.00 0 0.00  0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `linear-gradient(135deg, #10101044 0%, transparent 55%, #B0B0B044 100%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8, 10, 16, 0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #10101040 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.22) saturate(1.05) brightness(0.92) sepia(0.0) hue-rotate(0deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "linear-gradient(135deg, #10101044 0%, transparent 55%, #B0B0B044 100%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #10101040 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8, 10, 16, 0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Sahne içi renkli pratik ışıkları soğuk gece ortam dolgusuyla çapraz kontrastta konumlandırın.**
  - *Effect:* Yüksek enerjili gece gerilimi ve stilize cyberpunk renk ayrımı yaratır.
  - *Parameter:* `Emissive Practicals + Saturated Dual Rim Lights`

### Anti-Patterns to Avoid
- ⚠️ 1:1 düz dolgu ışığıyla gölgeleri silip sahne derinliğini yok etmek.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
