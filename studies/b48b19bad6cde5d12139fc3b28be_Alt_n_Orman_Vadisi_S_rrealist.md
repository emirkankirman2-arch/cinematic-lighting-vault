---
title: "Altın Orman Vadisi - Sürrealist Fantastik Manzara"
description: "Natural Daylight & Golden Hour study: Altın Orman Vadisi - Sürrealist Fantastik Manzara — key/fill 4:1 dengeli sinematik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "b48b19bad6cde5d12139fc3b28be5822"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Altın Orman Vadisi - Sürrealist Fantastik Manzara

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `4:1 dengeli sinematik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, altın saatteki ışık altında bir orman vadisinin büyüleyici ve gizemli bir huzurunu yaratıyor; izleyici hem merakla hem de sakinlikle baktığı bir fantastik ortam hissi oluşturur.
- **Emotional Keywords:** `merak`, `huzur`, `gizem`, `büyüleyicilik`, `doğal şahane`
- **Tension & Warmth:** Gölgelerin derinliği ve altın-tonlu parlaklıkların dengesi, izleyiciyi hem sıcak bir kucağa sarar hem de bilinmeyen bir ormanın sessiz gerilimini hissettirir.
- **Atmospheric Reference:** Fantastik anime veya sinematik bir fantasy film sahnesinin atmosferine uygun; doğanın büyüleyici ve kudretli yanını vurgular.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, 45 derece açıda, yumuşak ama belirgin bir ana ışık; altın-amber renk sıcaklığıyla ağaç yapraklarını ve dağ sıntılarını vurgular.
- **Fill & Negative Fill:** Sol taraftaki kaya duvarı negatif dolgu olarak gölgeleri derinleştirir; orta bölgedeki difüz ışık gölgeleri hafifçe açar.
- **Rim & Separation:** Arka plan dağları ve ağaçların kenarlarında ince bir kenar ışığı (rim) var; bu, nesneleri arka plandan ayırarak derinlik sağlar.
- **Practical Motivation:** Güneşin ağaç yapraklarının arkasından filtrelenmesiyle oluşan doğal ışık kaynağı; sahnedeki ışığın motivasyonu bu doğal güneş ışığıdır.
- **Volumetrics & Atmosphere:** Orta seviyede hacimsel sis ve ışık hüzmesi; ışınlar ağaç yaprakları arasında filtrelenerek sahnede bir hüzünlü ve büyüleyici atmosfer yaratır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#503030` `#505050` `#705050` `#503050`
- **Shadow Tint:** Koyu mor-kahverenli gölge eğilimi | **Highlight Tint:** Altın-amber parlaklık eğilimi
- **Harmony:** Analogous Warm (sıcak analog renk uyumu)
- **Grading Notes:** Yumuşak S-curve kontrast, filmic rolloff ile parlak alanların yumuşak geçişi; doygunluk orta seviyede, altın ve mor tonları öne çıkar.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açıldı, koyu mor-kahverenli tonlar korundu
  - *Gamma (Midtones):* Orta tonlar altın-amber bias ile ısıtıldı, detaylar korundu
  - *Gain (Highlights):* Parlak alanlar hafifçe kısıldı, ağaç yapraklarının altın parlaklığı vurgulandı
  - *Contrast / S-Curve:* Dengeli 4:1 kontrast, yumuşak S-curve ile filmic görünüm
  - *Saturation:* Sıcak tonlarda hafif doygunluk artışı, soğuk tonlarda koruma
  - *Halation / Bloom:* Parlak kenarlarda hafif halation/bloom efekti, ışığın hüzmesi artırıldı

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Güç: 150W, Boyut: 2.0m, Spread: 60 derece, Kelvin: 3200K (Blackbody)
- **World & Volume:** World: Nishita Sky, Volume: Principled Volume Density 0.015, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (sıcaklık artışı)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(1.15) brightness(0.96) sepia(0.08)`
- **SVG `feColorMatrix`:** `0.35 0.30 0.25 0 0 0.25 0.35 0.30 0 0 0.20 0.25 0.40 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(1.15) brightness(0.96) sepia(0.08)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığın 45 derece açıda gelmesi ve altın tonlu olması, sahnede sıcaklık ve derinlik yaratır.**
  - *Effect:* İzleyiciyi büyüleyici ve huzurlu bir ortama çeker.
  - *Parameter:* `Area Light Rotation X: 45, Color Temperature: 3200K`
- **Negatif dolgu (kaya duvarı) gölgeleri derinleştirerek kontrastı artırır.**
  - *Effect:* Gizem ve dramatik atmosferi güçlendirir.
  - *Parameter:* `Shadow Blocker / Negative Fill Plane`
- **Kenar ışığı (rim) nesneleri arka plandan ayırır ve 3 boyutluluk hissini verir.**
  - *Effect:* Derinlik ve gerçeklik hissi artar.
  - *Parameter:* `Rim Light, Strength: 0.8, Color: Warm White`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlaklık (overexposure) ağaç yapraklarının detaylarını kaybeder.
- ⚠️ Soğuk mavi tonların baskın olması sahnedeki sıcak hissi bozar.
- ⚠️ Gölgelerin tamamen siyahlaşması (crushed shadows) detay kaybına neden olur.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
