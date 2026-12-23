---
title: "Cyberpunk 2077 Fotoğraf Işıklı Görsel Dönüşümü"
description: "Neon & Cyberpunk Practical study: Cyberpunk 2077 Fotoğraf Işıklı Görsel Dönüşümü — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "How_to_make_your_photos_look_like_CYBERPUNK_2077_IzlIQgRw72U"
category: "neon_cyberpunk_practical"
media_type: "video"
analysis_mode: "SILENT_VISUAL_ONLY"
tags: [neon_cyberpunk_practical, lighting, color-grading, blender, unreal-engine, remotion]
---

# Cyberpunk 2077 Fotoğraf Işıklı Görsel Dönüşümü

> **Category:** [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]] | **Media:** `video` | **Mode:** `SILENT_VISUAL_ONLY` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sıcak neon ışıkların karanlık beton ve cam yüzeylerle kesiştiği, yalnız ama elektrikli bir gece şehri hissiyatı.
- **Emotional Keywords:** `izolasyon`, `teknolojik heyecan`, `gizem`, `gece şehri`, `sıcak-soğuk gerilim`
- **Tension & Warmth:** Derin gölgeler izleyiciyi sarmalarken, parlak pembe ve mavi neonlar ısıtma ve canlılık ekler; bu çiftlik, hem rahatsız edici hem de çekici bir gerilim yaratır.
- **Atmospheric Reference:** Blade Runner 2049 ve Cyberpunk 2077'in neo-noir atmosferine uygun, yağmur ışığıyla cam yüzeylerde yansıyan, film grainli bir sinema hissiyatı.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-üstten gelen, sert ve yönlü mavi-pembe neon ışık; yüz ve mobilya kenarlarını keskin şekilde vurgular.
- **Fill & Negative Fill:** Sol tarafta negatif dolgu (shadow blocker) ile gölgeler koyu tutulur, orta tonlar kısıtlanır; sadece hafif bir ortam ışığı kalır.
- **Rim & Separation:** Arka plandaki neon lambalar ve ekranlar kenar ışığı (rim) sağlar; subjekti karanlık arka plandan ayırır ve derinlik oluşturur.
- **Practical Motivation:** Masa üstü monitörler, LED şeritler, pencere dışındaki şehir ışıkları ve yağmur ışığı yansımaları.
- **Volumetrics & Atmosphere:** Yoğun toz/sis etkisi, yağmur damlası ışık hüzmesi ve lens flare ile hacimsel his.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#101030` `#103030` `#505050`
- **Shadow Tint:** Derin koyu mavi-siyah (#101030) | **Highlight Tint:** Neon pembe ve mavi (#FF00FF, #00FFFF)
- **Harmony:** Complementary Teal-Orange / Magenta-Cyan
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler koyu tutulmuş, parlak alanlarda hafif halation/bloom, doygunluk orta seviyede kısıtlanmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açıklandı (+2.0 luma), ama genel olarak koyu tutuldu.
  - *Gamma (Midtones):* Orta tonlar önemli ölçüde koyulaştı (-44.0 luma), dramatik ortam oluşturdu.
  - *Gain (Highlights):* Parlak alanlar koyulaştı (-48.0 luma), neonlar daha yoğun ve sınırlı hale geldi.
  - *Contrast / S-Curve:* Kontrast aralığı %46 azaldı, S-curve sertleşti, gölgeler ve beyazlar daha ayrı tutuldu.
  - *Saturation:* Doygunluk %15.6 azaltıldı, renkler daha filmic ve matlaştı.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) artırıldı, neon ışıkların çevresinde hafif bir parıltı oluştu.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Size 1.2m, Spread 45°, Blackbody 5600K (mavi-pembe gel filtresi ile)
- **World & Volume:** World: Nishita Sky (gece modu), Principled Volume Density 0.02, Anisotropy 0.3, Toz/sis yoğunluğu orta
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (shadows: teal, highlights: amber), Film Grain

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `1.8` lux | Source Angle `3.5°` | Temp `7200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.028`
- **Post Process Volume:** EV100 `[-1.8, 1.2]` | Bloom `1.15` | Vignette `0.62`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.84) brightness(0.88) sepia(0.06) hue-rotate(-2deg)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.30 0 0 0.25 0.45 0.30 0 0 0.20 0.30 0.50 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FF00FF66 0%, #00FFFF44 40%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(8,10,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FF00FF40 0%, #00FFFF30 30%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.84) brightness(0.88) sepia(0.06) hue-rotate(-2deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FF00FF66 0%, #00FFFF44 40%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FF00FF40 0%, #00FFFF30 30%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(8,10,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Sert yönlü neon ana ışık + negatif dolgu = derin gölgeler ve yüksek kontrast**
  - *Effect:* İzleyiciyi saran izolasyon ve gizem hissiyatı
  - *Parameter:* `Area Light Power 150W, Size 1.2m, Negative Fill plane`
- **Arka plandaki praktik neonlar rim ışığı olarak kullanılır**
  - *Effect:* Subjektin arka plandan ayrılması ve neo-noir derinlik
  - *Parameter:* `Emission shader (monitör/LED), Strength 2.0`
- **Yağmur/toz hacmi + bloom = ışık hüzmesi ve film grain**
  - *Effect:* Gece şehri elektrikli ve sıcak atmosfer
  - *Parameter:* `Principled Volume Density 0.02, Glare node Fog Glow`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak, düz ortam ışığı (flat lighting) neon etkisini bozar
- ⚠️ Gölgelerin çok fazla açılması (lift aşımı) koyu cyberpunk hissiyatını yok eder
- ⚠️ Doygunluk aşımı (saturate > 1.3) renkleri çizgi film gibi kültürsüz hale getirir
- ⚠️ Rim ışığının eksik olması subjektin arka plana karışmasına neden olur

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
