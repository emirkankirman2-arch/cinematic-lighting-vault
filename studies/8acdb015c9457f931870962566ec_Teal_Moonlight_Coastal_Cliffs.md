---
title: "Teal-Moonlight Coastal Cliffs – High Contrast Chiaroscuro Landscape"
description: "Cinematic Mood study: Teal-Moonlight Coastal Cliffs – High Contrast Chiaroscuro Landscape — key/fill 8:1+ yüksek dramatik kontrast (Chiaroscuro), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "8acdb015c9457f931870962566ec42ca"
category: "cinematic_mood"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Teal-Moonlight Coastal Cliffs – High Contrast Chiaroscuro Landscape

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1+ yüksek dramatik kontrast (Chiaroscuro)`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, soğuk teşvikli bir gece ışığında veya erken sabahın mavi ışığında yakalanmış bir kıyı manzarasıyla izleyiciyi sessiz bir merak ve hafif bir yalnızlık hissine sürükler.
- **Emotional Keywords:** `merak`, `sessizlik`, `yalnızlık`, `gizem`, `huzur`
- **Tension & Warmth:** Derin gölgeler ve soğuk teal-mavi tonlar izleyicide düşük sıcaklıkla yüksek duygusal gerilim yaratır; ışık ve gölge arasındaki keskin geçiş, manzarayı dramatik ve kurgusal bir atmosferde sunar.
- **Atmospheric Reference:** Fantastik bir anime veya sinematik oyun ortamının açılış karesi gibi; doğanın büyüleyici ve biraz tehlikeli yüzünü sergileyen, hikaye odaklı bir mood sunar.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, geniş ve yumuşak bir gökyüzü ışığı; serin mavi-tonlu, yüksek dinamik aralıkta, gölgeleri yumuşak ama belirgin şekilde tanımlayan bir ana ışık.
- **Fill & Negative Fill:** Sol taraftaki yüksek kaya duvarları negatif dolgu olarak çalışır; gölgeleri daha da koyulaştırır ve sahneye derinlik katar. Hafif bir gökyüzü dolgu ışığı, gölgelerin tamamen siyah kalmasını engeller.
- **Rim & Separation:** Kaya kenarları ve yeşil otların üst kenarlarında ince bir mavi-yeşil kenar ışığı (rim) var; bu, ön planı arka plandan ayırır ve hacim hissi verir.
- **Practical Motivation:** Gökyüzü ve bulutlar doğal ışık kaynağı olarak motivasyon sağlar; deniz yüzeyindeki yansımalar da secondary bir ışık kaynağı gibi davranır.
- **Volumetrics & Atmosphere:** Uzak dağlar ve deniz horizontunda hafif bir atmosferik sis var; ışık hüzmesi, mesafe hissi ve derinliği artırır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#70D0F0` `#90F0F0` `#103030` `#B0F0F0` `#509090`
- **Shadow Tint:** Derin teal-mavi (#103030) | **Highlight Tint:** Açık mavi-cyan (#90F0F0)
- **Harmony:** Analogous Cool (Teal-Blue-Green) with high contrast
- **Grading Notes:** Gölgeler koyu teal-tonlu, orta tonlar canlı yeşil-mavi, parlak alanlar hafif cyan. S-curve kontrast yüksek; doygunluk orta-seviyede, filmic rolloff ile doğal bir bitiş.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha koyu ve teal-tonlu hale getirilmiş; detay koruma amaçlı hafif bir lift uygulanmış.
  - *Gamma (Midtones):* Orta tonlar canlılaştırılmış; yeşil ve mavi tonlar arasında daha net ayrım sağlanmış.
  - *Gain (Highlights):* Parlak alanlar (deniz, gökyüzü) hafifçe açılmış; highlight clipping önlenmiş.
  - *Contrast / S-Curve:* Yüksek kontrastlı S-curve uygulanmış; gölgeler ve parlak alanlar arasındaki mesafe artırılmış.
  - *Saturation:* Yeşil ve mavi tonlarda orta seviyede doygunluk artışı; sahnede canlılık sağlanmış.
  - *Halation / Bloom:* Deniz yüzeyinde ve gökyüzünde hafif bir bloom/halation efekti var; ışık hüzmesi yumuşatılmış.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışığı, Strength: 3.5, Size: 0.15, Spread: 15°, Color Temperature: 6500K (serin mavi), Position: sağ üst, 45° açı
- **World & Volume:** World: Nishita Sky, Sun Direction: sağ üst, Volume: Principled Volume Density 0.012, Anisotropy 0.3, Hafif sis
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1 0.02, Color Balance (Lift: teal, Gain: cyan), Vignette

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `6500 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.015`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.45` | Vignette `0.45`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.15) brightness(0.94) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.30 0 0 0.30 0.45 0.40 0 0 0.25 0.35 0.55 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #70D0F044 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(16,48,48,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 70% 25%, #90F0F033 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.15) brightness(0.94) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #70D0F044 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 70% 25%, #90F0F033 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(16,48,48,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölgeler ve serin tonlu ana ışık, gizem ve sessizlik hissiyatını artırır.**
  - *Effect:* İzleyiciyi manzaraya çeker, duygusal gerilim ve huzur arasında denge kurar.
  - *Parameter:* `Sun Strength 3.5, World Nishita, Volume Density 0.012`
- **Negatif dolgu (kaya duvarları) gölgeleri derinleştirir ve sahneye hacim katar.**
  - *Effect:* Derinlik ve izolasyon hissi yaratır; izleyici sahnede yalnız kalmış gibi hissetir.
  - *Parameter:* `Shadow blocker geometry, Light Paths Max Bounces 8`
- **Kenar ışığı (rim) ön planı arka plandan ayırır ve hacim hissi verir.**
  - *Effect:* Sahne daha üç boyutlu ve sinematik görünür; izleyicinin odaklanmasını sağlar.
  - *Parameter:* `Rim Light Area, Size 2.0, Strength 1.2, Color #70D0F0`

### Anti-Patterns to Avoid
- ⚠️ Gölgelerin tamamen siyahlaşması (crushed shadows) detay kaybına yol açar.
- ⚠️ Sıcak (amber/orange) ışık eklemek sahnenin soğuk gecelik atmosferini bozar.
- ⚠️ Aşırı doygunluk, doğal filmic görünümü bozar ve çizgi film gibi bir his verir.
- ⚠️ Vignette'nin çok güçlü olması kenarları kırpılmış hissettirir.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
