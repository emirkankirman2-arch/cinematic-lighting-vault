---
title: "Üç Katmanlı Fantastik Manzara: Altın Saat, Sisli Dağ Kalesi ve Gölgeli Harabeler"
description: "Cinematic Mood study: Üç Katmanlı Fantastik Manzara: Altın Saat, Sisli Dağ Kalesi ve Gölgeli Harabeler — key/fill Üst panelde 8:1+ yüksek dramatik kontrast; orta ve alt panelde 3:1 - 4:1 arası daha dengeli oran., Blender"
source_id: "be96f0c093ce52468d201c628e2f1308"
category: "cinematic_mood"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Üç Katmanlı Fantastik Manzara: Altın Saat, Sisli Dağ Kalesi ve Gölgeli Harabeler

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `Üst panelde 8:1+ yüksek dramatik kontrast; orta ve alt panelde 3:1 - 4:1 arası daha dengeli oran.`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, izleyiciyi hem büyüleyici hem de korkunç bir hayranlık içinde bırakır; sıcak altın ışık umut ve hikaye duygusu verirken, soğuk sis ve koyu gölgeler gizem ve yalnızlık hissini güçlendirir.
- **Emotional Keywords:** `hayranlık`, `gizem`, `yalnızlık`, `macera`, `antiklik`, `sürükleyicilik`
- **Tension & Warmth:** Üst panelde sıcak altın ışık ve gölge arasındaki yüksek kontrast, izleyiciyi heyecanlandırırken; orta ve alt paneldeki soğuk sisli tonlar, sessiz bir gerilim ve keşif hali yaratarak duygusal dengeyi korur.
- **Atmospheric Reference:** Fantastik epik filmler ve anime yapımlarında görülen 'epik keşif' atmosferine uygun; kahramanın bilinmeyen bir dünyaya adım attığı anın sinematik karşılığıdır.

## 2. Physical Lighting Setup
- **Key Light:** Üst panelde sağ-altdan gelen, sert ve parlak güneş ışığı; dağ tepeleri ve heykeli vurgular. Orta ve alt panelde ise difüz, gökyüzünden gelen yumuşak ana ışık.
- **Fill & Negative Fill:** Üst panelde negatif dolgu (gölge engelleyici) kullanılarak koyu kaya yüzeyleri koyu tutulmuştur. Orta ve alt panelde sis, dolgu ışığı olarak hareket eder ve gölgeleri yumuşatır.
- **Rim & Separation:** Dağ tepeleri ve heykelin kenarlarında hafif kenar ışığı (rim) mevcuttur; bu, nesneleri arka planlardan ayırarak derinlik sağlar.
- **Practical Motivation:** Güneş ışığı (üst panel), gökyüzündeki difüz ışık (orta ve alt panel) ve sisli ortamın ışığı yansıması.
- **Volumetrics & Atmosphere:** Orta ve alt panelde yoğun hacimsel sis ve bulutlu gökyüzü; ışık hüzmesi ve sisli atmosfer, sahnede derinlik ve gizem yaratır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#505050` `#303030` `#707070` `#909090`
- **Shadow Tint:** Soğuk gri-karınkalı gölgeler (#101010, #303030) | **Highlight Tint:** Sıcak altın-sarı ve beyaz parlaklıklar (#FFAE42, #FFFFFF)
- **Harmony:** Complementary (Sıcak Altın - Soğuk Gri/Mavi) ve Analogous (Sıcak Tonlar)
- **Grading Notes:** Yüksek kontrastlı S-curve, filmic rolloff ile gölgeler koyu tutulurken parlak alanlarda hafif halation/bloom etkisi mevcut. Doygunluk orta seviyede, sıcaklık biası üst panelde belirgin.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha koyu ve yoğunlaştırılmış; detay kaybı minimumda tutulmuştur.
  - *Gamma (Midtones):* Orta tonlar hafifçe koyulaştırılmış, sahnede derinlik hissi artırılmıştır.
  - *Gain (Highlights):* Parlak alanlarda (dağ tepeleri, su yansımaları) hafif parlaklık artışı ve halation etkisi eklenmiştir.
  - *Contrast / S-Curve:* Yüksek kontrastlı S-curve uygulanmış; gölgeler ve parlaklar arasındaki ayrım güçlendirilmiştir.
  - *Saturation:* Sıcak tonlarda (altın, turuncu) doygunluk artırılmış; soğuk tonlarda (sis, gölge) doygunluk düşürülmüştür.
  - *Halation / Bloom:* Parlak kenarlarda hafif bloom/halation eklenmiş, sahnede rüyasız bir ışık hüzmesi yaratılmıştır.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 150W, Size: 2.5m, Spread: 45°, Color Temperature: 5600K (Blackbody)
- **World & Volume:** Principled Volume Density: 0.02, Anisotropy: 0.3, World: Nishita Sky, Sun Elevation: 30°
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Sıcaklık artışı parlak alanlarda)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.1) brightness(0.95) sepia(0.05)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.1) brightness(0.95) sepia(0.05)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölge ve parlaklık dengesi, sahnede dramatik gerilim yaratır.**
  - *Effect:* İzleyiciyi heyecanlandırır ve sahnedeki unsurların önemi üzerinde durur.
  - *Parameter:* `Key Light Power ve Size ayarları; Shadow Bias`
- **Sisli ortamda hacimsel ışık (volumetric), derinlik ve gizem hissini artırır.**
  - *Effect:* İzleyiciyi bilinmeyen bir dünyada keşfe çağırır, sessiz bir gerilim yaratır.
  - *Parameter:* `Principled Volume Density ve Anisotropy`
- **Kenar ışığı (rim light), nesneleri arka planlardan ayırarak üç boyutluluk sağlar.**
  - *Effect:* Sahnede derinlik hissi artar, nesneler daha somut görünür.
  - *Parameter:* `Rim Light Position ve Strength`

### Anti-Patterns to Avoid
- ⚠️ Tüm panelde tek tip ışık kullanımı (sahne içi ışık farklılığı yokluğu)
- ⚠️ Gölgelerin aşırı açık olması (kontrast kaybı, sahnenin düz görünmesi)
- ⚠️ Sıcak ve soğuk tonların karışık kullanımı (renk harmoni bozulması)
- ⚠️ Sis yoğunluğunun aşırı olması (sahne detaylarının gizlenmesi)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
