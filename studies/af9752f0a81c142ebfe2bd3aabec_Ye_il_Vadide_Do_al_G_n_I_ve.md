---
title: "Yeşil Vadide Doğal Gün Işığı ve Hacimsel Bulut Hüzmesi"
description: "Natural Daylight & Golden Hour study: Yeşil Vadide Doğal Gün Işığı ve Hacimsel Bulut Hüzmesi — key/fill 4:1 orta seviyeli kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "af9752f0a81c142ebfe2bd3aabec70cf"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Yeşil Vadide Doğal Gün Işığı ve Hacimsel Bulut Hüzmesi

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `4:1 orta seviyeli kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Açık ve geniş manzarada hafif gölgeli bir doğal ışık, izleyiciye huzur ve genişlik hissiyatı verirken, kenarlardaki koyu kaya gölgeleri sakin bir gerilim ekler.
- **Emotional Keywords:** `huzur`, `açıkhava`, `doğal`, `genişlik`, `sakin`
- **Tension & Warmth:** Orta tonların baskınlığı ve dengeleyici gölgeler, yüksek kontrastı yumuşatarak izleyiciyi rahatlatır; sıcak yeşil ve mavi tonlar sıcaklık ve temizlik duygusu oluşturur.
- **Atmospheric Reference:** Anime tarzı geniş manzara sahnesi; ışık ve gölge dengesi, sahnede huzurlu bir hikaye akışı hissi yaratır.

## 2. Physical Lighting Setup
- **Key Light:** Üst-sağdan gelen yüksek, geniş ve yumuşak gün ışığı; sert gölge yerine hafif geçişler oluşturur, renk sıcaklığı yaklaşık 5600K.
- **Fill & Negative Fill:** Güneş ışığının yansımalarıyla doğal dolgu; kenarlardaki kaya ve ağaç gölgeleri negatif dolgu olarak derinlik katar.
- **Rim & Separation:** Uzak dağların kenarlarında hafif bir kenar ışığı, ön plan ile arka plan arasındaki ayrımı belirginleştirir.
- **Practical Motivation:** Gökyüzündeki güneş ve bulutların filtrelediği doğal gün ışığı.
- **Volumetrics & Atmosphere:** Uzak dağlarda hafif atmosferik sis ve gökyüzündeki hacimsel bulut hüzmesi, derinlik hissi artırır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#90B050` `#709050` `#B0D0D0` `#303030` `#90D0D0`
- **Shadow Tint:** Soğuk koyu yeşil-siyah (#303030) | **Highlight Tint:** Açık mavi-beyaz (#B0D0D0)
- **Harmony:** Analogous Warm-Cool (yeşil-mavi)
- **Grading Notes:** Hafif S-curve kontrast, filmic rolloff ile orta tonların canlılığı korunur; doygunluk orta seviyede, parlak alanlarda hafif mavi kayma.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açılmış, koyu kaya detayları daha görünür hale getirilmiş.
  - *Gamma (Midtones):* Orta tonlar yeşil-mavi dengeyle canlandırılmış, parlaklık %5-8 artırılmış.
  - *Gain (Highlights):* Parlak alanlarda hafif mavi-beyaz kayma, gökyüzü detayları korunmuş.
  - *Contrast / S-Curve:* Orta sertlikte S-curve, gölge-parlak geçişleri yumuşatılmış.
  - *Saturation:* Yeşil ve mavi tonlarda %10-12 doygunluk artışı.
  - *Halation / Bloom:* Parlak kenarlarda çok hafif bloom/halation, doğal ışık hüzmesi hissi.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Sun ışığı, Strength 2.5, Size 0.1, Spread 15°, Blackbody 5600K
- **World & Volume:** Nishita Sky Texture, Volume Density 0.005, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion hafif, Color Balance (mavi-gölge, sarı-parlak)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `6.0` lux | Source Angle `2.0°` | Temp `5600 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.012`
- **Post Process Volume:** EV100 `[-0.5, 1.5]` | Bloom `0.35` | Vignette `0.3`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.12) saturate(1.10) brightness(1.02) sepia(0.03)`
- **SVG `feColorMatrix`:** `1.05 0 0 0 0 0 1.08 0 0 0 0 0 1.02 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #FFAE4244 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.35) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 70% 25%, #FFAE4233 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.12) saturate(1.10) brightness(1.02) sepia(0.03)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #FFAE4244 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 70% 25%, #FFAE4233 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.35) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek ve geniş ana ışık, yumuşak gölge geçişleri oluşturur.**
  - *Effect:* İzleyiciye huzur ve genişlik hissiyatı verir.
  - *Parameter:* `Sun Size ve Spread artırımı`
- **Kenarlardaki koyu gölgeler negatif dolgu olarak derinlik katar.**
  - *Effect:* Sahne katmanlı görünür, izleyici odaklanmaya teşvik edilir.
  - *Parameter:* `Shadow Blocking / Negative Fill`
- **Uzaklarda hacimsel sis ve bulut hüzmesi atmosferik perspektif sağlar.**
  - *Effect:* Derinlik ve uzaklık hissiyatı artar.
  - *Parameter:* `Principled Volume Density`

### Anti-Patterns to Avoid
- ⚠️ Aşırı sert gölgeler, doğal gün ışığı hissinin bozulmasına neden olur.
- ⚠️ Fazla doygunluk, sahnede yapay bir görünüm yaratır.
- ⚠️ Gökyüzünde aşırı parlaklık, detay kaybına yol açar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
