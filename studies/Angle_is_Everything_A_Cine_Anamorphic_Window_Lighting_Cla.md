---
title: "Anamorphic Window Lighting – Classroom Interior Chiaroscuro Breakdown"
description: "Chiaroscuro & Noir study: Anamorphic Window Lighting – Classroom Interior Chiaroscuro Breakdown — key/fill 8:1 veya daha yüksek (yüksek dramatik kontrast), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Angle_is_Everything_-_A_Cinematographer_s_Perspective_CLZsRyKP78k"
category: "chiaroscuro_noir"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [chiaroscuro_noir, lighting, color-grading, blender, unreal-engine, remotion]
---

# Anamorphic Window Lighting – Classroom Interior Chiaroscuro Breakdown

> **Category:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek (yüksek dramatik kontrast)`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, koyu gölgelerle sarmalanmış, sadece dışarıdan gelen pencere ışığıyla parçalanmış bir gerilim ve gizlilik hissiyatı yaratıyor; izleyici hem güvenli hem de izleniyor gibi hissetmektedir.
- **Emotional Keywords:** `gizlilik`, `gerilim`, `nostalji`, `izolasyon`, `dramatik`
- **Tension & Warmth:** Yüksek kontrastlı gölge/ışık dengesi, izleyicide merak ve biraz rahatsızlık yararken, pencere ışığının sıcaklığı insani bir bağ kuruyor.
- **Atmospheric Reference:** Klasik film noir ve anamorphik sinema atmosferinin modern bir yorumu; sınıf ortamının eski, ahşap doku ve sisli hali, sinematik bir zaman dilimi izlenimi bırakıyor.

## 2. Physical Lighting Setup
- **Key Light:** Görünmeyen dış pencere üzerinden gelen, yüksek güçlü ve geniş kaynaklı (büyük lamba) ana ışık; kamera ve eylem pencere boyunca bloklanarak, gölgeli taraf üzerinden düşük açıyla ışınlanıyor.
- **Fill & Negative Fill:** Dolgu ışığı kullanılmamış (no fill light); negatif dolgu/gölge engelleyici ile gölgeler koyu tutulmuş, kontrast korumaya çalışılmış.
- **Rim & Separation:** Pencere ışığının kenardan düşmesiyle nesneler ve karakterler arka plandan ayrılmış; hafif bir kenar ışığı (rim) varlık hissi katıyor.
- **Practical Motivation:** Sahne içindeki görünür pencereler, dışarıdan gelen büyük ışık kaynağının motivasyonu olarak kullanılıyor; görünmeyen pencere ile görünen pencereler eşzamanlı olarak ışıklandırılıyor.
- **Volumetrics & Atmosphere:** Oda içinde yoğun sis/haze; ışık hüzmesi (volumetric) pencere üzerinden girerek toz ve sis parçacıklarını görünür kılıyor.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#505050` `#305050` `#303010`
- **Shadow Tint:** Koyu gri / hafif yeşil-mavi tonlama | **Highlight Tint:** Nötral / hafif sıcak beyaz
- **Harmony:** Monokromatik koyu tonlar / Analogous Warm-Cool
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler derinleştirilmiş, parlak alanlar kısıtlanmış; filmic rolloff ile doygunluk düşük tutulmuş.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %11 daha koyulaştırılmış (shadow_luma_delta -11.0)
  - *Gamma (Midtones):* Orta tonlar %8 daha koyulaştırılmış (midtone_luma_delta -8.0)
  - *Gain (Highlights):* Parlak alanlar %3 daha koyulaştırılmış (highlight_luma_delta -3.0)
  - *Contrast / S-Curve:* Kontrast aralığı değişmemiş (contrast_range_delta 0.0), ancak S-curve eğriliği koyu tarafa kaydırılmış
  - *Saturation:* Doygunluk %2.3 artırılmış (hafif canlılık)
  - *Halation / Bloom:* Pencere ışığında hafif bloom/halation var, parlak kenarlarda yumuşak parılma

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area Light, Power 1500W, Boyut 2.0m x 2.0m, Spread 60°, Blackbody 5600K, pencere dışında konumlandırılmış
- **World & Volume:** World: Nishita Sky (göğüş koyu), Principled Volume Density 0.012, Anisotropy 0.3, sis yoğunluğu orta
- **Compositor:** Glare (Fog Glow), Lens Distortion hafif, Color Balance gölgelere hafif mavi, parlaklara hafif amber

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.22) saturate(1.02) brightness(0.90) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 80% 20%, #FFAE4255 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(6,8,14,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 75% 25%, #FFAE4238 0%, transparent 42%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.22) saturate(1.02) brightness(0.90) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 80% 20%, #FFAE4255 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 25%, #FFAE4238 0%, transparent 42%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(6,8,14,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Eylem ve kamera dış pencere boyunca bloklansa, dışarıdan gelen büyük ışık en doğal görünümü sağlar.**
  - *Effect:* İzleyiciye günlük doğal bir ışık deneyimi sunar, sahnede güvenilirlik artar.
  - *Parameter:* `Area Light boyutu ve konumu (pencere dışında geniş kaynak)`
- **Tek bir pencere yeterli değildir; görünen pencerelerle görünmeyen ışık kaynağı arasında ilişki kurulmalıdır.**
  - *Effect:* Sahne içinde ışık tutarlılığı hissi yaratır, izleyici sahnede kalır.
  - *Parameter:* `Birden fazla Area Light veya IES ile pencere eşzamanı`
- **Dolgu ışığı kullanılmamalı, negatif dolgu ile gölgeler koyu tutulmalıdır.**
  - *Effect:* Yüksek kontrast ve dramatik gölge, izleyicide gerilim ve gizlilik hissiyatı yaratır.
  - *Parameter:* `Fill Light gücü 0, Negative Fill / Light Blocker kullanımı`
- **Sis/haze eklenerek pencere ışığının hacimsel hüzmesi görünür kılınmalıdır.**
  - *Effect:* Derinlik ve atmosferik yoğunluk artar, sahnede sinematik bir hüzün oluşur.
  - *Parameter:* `Principled Volume Density 0.012, Anisotropy 0.3`

### Anti-Patterns to Avoid
- ⚠️ Sadece tek bir pencere ışığı kullanmak (tutarsızlık yaratır)
- ⚠️ Dolgu ışığı eklemek (gölgeleri açarak dramatiği bozar)
- ⚠️ Sis/haze olmadan pencere ışığını düz ışık olarak kullanmak (derinlik kaybı)
- ⚠️ Kamera pencereye doğru bakmak (ışık kaynağı doğrudan kareye girer, flare riski)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
