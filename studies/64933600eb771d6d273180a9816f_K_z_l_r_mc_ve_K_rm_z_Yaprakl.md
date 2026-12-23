---
title: "Kızıl Örümcü ve Kırmızı Yapraklı Orman - Fantastik Karakter Sahnesi"
description: "Cinematic Mood study: Kızıl Örümcü ve Kırmızı Yapraklı Orman - Fantastik Karakter Sahnesi — key/fill 4:1 orta seviyede dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "64933600eb771d6d273180a9816fa901"
category: "cinematic_mood"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Kızıl Örümcü ve Kırmızı Yapraklı Orman - Fantastik Karakter Sahnesi

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `4:1 orta seviyede dramatik kontrast`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gizemli bir kızıl giysili karakterin kırılgan ama güçlü varlığıyla izleyiciyi bir efsanevi hikayenin içine çeker; sıcak gölge ve ışık dengesi, hem merak hem de hüzün duygusu uyandırır.
- **Emotional Keywords:** `gizem`, `hüzün`, `güç`, `eşsizlik`, `sıcaklık`
- **Tension & Warmth:** Gölgelerin derinliği ve kızıl tonların baskınlığı, izleyiciyi hem sicak bir atmosferde tutarken, karakterin gizemli duruşuyla bir gerilim ve merak hissi yaratır.
- **Atmospheric Reference:** Anime ve fantastik filmlerde görülen, karakter odaklı ve atmosferik bir sinematografi hissiyatı; kızıl yapraklar ve ışık hüzmesi, hikaye odaklı bir duygusal bağ kurar.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, yumuşak ve geniş bir ana ışık; karakterin kırmızı kaftanını ve yüz maskesini vurgulayan, altın-sarı bir sıcaklıkta.
- **Fill & Negative Fill:** Sol tarafta hafif bir dolgu ışığı var; gölgelerin tamamen kararmasını engelleyen, ama derinliği koruyan negatif dolgu kullanımı.
- **Rim & Separation:** Karakterin sağ omuz ve kaftan kenarında ince bir kenar ışığı (rim light) var; bu, karakteri arka plandan ayırarak derinlik katıyor.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı olarak gökyüzünün sıcak ışığı ve yapraklardan filtrelenen güneş ışığı düşünülebilir.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis ve toz parçacıkları; ışık hüzmesi, özellikle sağ üstteki yapraklar ve karakterin etrafında belirgin.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#705050` `#503030` `#505050` `#501030` `#B07070`
- **Shadow Tint:** Koyu burgundy ve koyu mor tonlu gölgeler | **Highlight Tint:** Altın-sarı ve pembe-sarı parlak tonlar
- **Harmony:** Complementary Kırmızı-Yeşil / Analogous Sıcak Tonlar
- **Grading Notes:** S-curve kontrast eğrisi, filmic rolloff ile gölgelerde derinlik, parlak alanlarda yumuşak bir sıcaklık; doygunluk orta seviyede, kırmızı ve mor tonlar öne çıkar.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha derinleştirilmiş, koyu burgundy tonlarında bir kayma var
  - *Gamma (Midtones):* Orta tonlar daha sıcak ve canlı, kızıl ve altın tonlar öne çıkarıldı
  - *Gain (Highlights):* Parlak alanlar hafifçe yükseltildi, karakterin kırmızı giysisi ve yapraklar daha parlak
  - *Contrast / S-Curve:* Orta seviyede S-curve, kontrast 4:1 oranında dengeli
  - *Saturation:* Kırmızı, mor ve altın tonlarda doygunluk artışı, diğer renkler daha susturulmuş
  - *Halation / Bloom:* Karakterin etrafında ve yapraklarda hafif bir bloom/halation efekti var

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 150W, Size: 2.5m, Spread: 60°, Color Temperature: 3200K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Elevation: 25°, Sun Rotation: 45°, Volume: Principled Volume Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion (k=0.05), Color Balance (Gain: #FFAE42, Lift: #501030)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(1.15) brightness(0.96) sepia(0.08)`
- **SVG `feColorMatrix`:** `0.35 0.15 0.10 0 0 0.15 0.35 0.10 0 0 0.10 0.15 0.35 0 0 0 0 0 1 0`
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
- **Ana ışık sağ üstten geniş ve yumuşak olmalı, karakterin kırmızı giysisini vurgulayacak şekilde**
  - *Effect:* İzleyiciye sıcaklık ve gizem duygusu verir
  - *Parameter:* `Area Light Size: 2.5m, Power: 150W, Color: 3200K`
- **Kenar ışığı (rim light) karakteri arka plandan ayırmalı**
  - *Effect:* Derinlik ve ayrım hissiyatı yaratır
  - *Parameter:* `Rim Light: Positioned at 45° behind character, Strength: 0.6`
- **Gölgeler koyu burgundy tonunda olmalı, tam siyah olmamalı**
  - *Effect:* Hüzün ve efsanevi atmosferi destekler
  - *Parameter:* `Shadow Tint: #501030, Fill Light Strength: 0.3`

### Anti-Patterns to Avoid
- ⚠️ Gölgelerin tamamen siyah olması, sahnenin derinliğini ve sıcaklığını azaltır
- ⚠️ Aşırı parlaklık ve kontrast, karakterin detaylarını kaybeder
- ⚠️ Soğuk mavi tonların baskın olması, sahnenin sıcak ve gizemli hissiyatını bozar

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
