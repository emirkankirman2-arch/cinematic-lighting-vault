---
title: "Stüdyo Konuşma ve Concept Art Karanlık Geçişi"
description: "Neon & Cyberpunk Practical study: Stüdyo Konuşma ve Concept Art Karanlık Geçişi — key/fill 8:1 veya daha yüksek; çok yüksek dramatik kontrast., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Revealing_The_Stuff_That_No_One_Shows_eRP2Njd6dlU"
category: "neon_cyberpunk_practical"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [neon_cyberpunk_practical, lighting, color-grading, blender, unreal-engine, remotion]
---

# Stüdyo Konuşma ve Concept Art Karanlık Geçişi

> **Category:** [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; çok yüksek dramatik kontrast.`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Karanlık stüdyo ortamında konuşan kişinin yüzü koyu gölgelerle kaplanmış, izleyiciye gizlilik, merak ve düşük enerjili bir huzursuzluk hissi verir.
- **Emotional Keywords:** `gizem`, `karanlık`, `yakınlık`, `dramatik`, `sessizlik`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler ve altın-amber ışık, izleyiciyi kareye çekerken aynı zamanda mesafe ve gizlilik duygusu yaratır.
- **Atmospheric Reference:** Noir sinema ve koyu concept-art moodboard atmosferi; kontrastlı gölgeler hikaye anlatımında gizli bir gerilim üretir.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan hafif öne doğru gelen, küçük ve sert bir ana ışık; yüzün yarısını vurgular, diğer yarısı derin gölgede kalır.
- **Fill & Negative Fill:** Dolgu ışığı yoktur; negatif dolgu ile gölgeler koyu tutulur, yüz detayları kısıtlanır.
- **Rim & Separation:** Arkaplanda mavi-pembe neonyan ışıklar, konu ile arka plan arasında hafif bir ayrım sağlar ama yeterli değil.
- **Practical Motivation:** Stüdyo içi pratik ışık kaynakları (neon, arka plan lambaları) motivasyon olarak görünür, ama ana ışık dışarıdan eklenmiştir.
- **Volumetrics & Atmosphere:** Hacimsel sis yok; stüdyo havası kuru ve koyu, sadece arka plan ışık hüzmesi var.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#301010` `#909090` `#503030`
- **Shadow Tint:** Koyu kırmızı-kahverengi gölge eğilimi | **Highlight Tint:** Altın-amber parlaklık
- **Harmony:** Complementary mavi-amber (arka plan neonyan ile yüz ışığı)
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler koyulaştırılmış, orta tonlar kısmi olarak koyulaştırılmış, parlak alanlar canlandırılmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler -3.0 luma ile daha koyulaştırılmış
  - *Gamma (Midtones):* Orta tonlar -9.0 luma ile koyulaştırılmış
  - *Gain (Highlights):* Parlak alanlar +76.0 luma ile güçlendirilmiş
  - *Contrast / S-Curve:* Kontrast aralığı %85 artmış, S-curve sertleştirilmiş
  - *Saturation:* Doygunluk %45.9 azaltılmış, renkler susturulmuş
  - *Halation / Bloom:* Parlak kenarlarda hafif halation/bloom artışı

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Size 0.6m, Spread 45°, Blackbody 3200K
- **World & Volume:** World Nishita, Sun Elevation -30°, Sun Rotation 45°, Principled Volume Density 0.001, Anisotropy 0.2
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Shadows #301010, Highlights #FFAE42)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `1.8` lux | Source Angle `3.5°` | Temp `7200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.028`
- **Post Process Volume:** EV100 `[-1.8, 1.2]` | Bloom `1.15` | Vignette `0.61`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.85) saturate(0.54) brightness(0.92) sepia(0.10)`
- **SVG `feColorMatrix`:** `0.35 0.15 0.05 0 0 0.15 0.30 0.05 0 0 0.05 0.10 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.85) saturate(0.54) brightness(0.92) sepia(0.10)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığı konu açısından 45° açıyla, yüksek kontrastta kullanın; gölgeleri koyu tutarak gizlilik hissiyatı yaratın.**
  - *Effect:* İzleyiciye gizem ve duygusal mesafe hissi verir.
  - *Parameter:* `Area Light Power 150W, Size 0.6m, Spread 45°`
- **Dolgu ışığını sıfırlayın veya negatif dolgu ekleyin; gölge detaylarını kısıtlayarak dramatiği artırın.**
  - *Effect:* Yüksek gerilim ve karanlık atmosfer oluşturur.
  - *Parameter:* `Fill Light Strength 0.0, Negative Fill kullanın`
- **Arka planda mavi-amber neonyan ışıklar kullanarak konu ile arka plan arasında ayrım sağlayın.**
  - *Effect:* Modern stüdyo hissiyatı ve derinlik katkısı sağlar.
  - *Parameter:* `Emission Shader, Strength 5.0, Color #0000FF`

### Anti-Patterns to Avoid
- ⚠️ Yumuşak, geniş dolgu ışığı kullanmak gölgeleri kaldırır ve noir hissiyatını yok eder.
- ⚠️ Parlak alanları aşırı canlandırmak highlight kırpmasına ve doğallık kaybına yol açar.
- ⚠️ Doygunluğu artırmak stüdyo ortamının karanlık ve susturulmuş karakterini bozar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
