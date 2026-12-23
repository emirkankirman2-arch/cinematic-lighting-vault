---
title: "Bar Sahnesi Kamera Konumlandırma ve Işıklandırma Analizi"
description: "Neon & Cyberpunk Practical study: Bar Sahnesi Kamera Konumlandırma ve Işıklandırma Analizi — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Where_the_Camera_Goes_in_a_Bar_Scene_VhO4STWJy-Q"
category: "neon_cyberpunk_practical"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [neon_cyberpunk_practical, lighting, color-grading, blender, unreal-engine, remotion]
---

# Bar Sahnesi Kamera Konumlandırma ve Işıklandırma Analizi

> **Category:** [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelikli bar ortamında izleyiciyi gizlilik, merak ve içe dönük bir duygusal gerilim içinde tutar.
- **Emotional Keywords:** `gizlilik`, `gerginlik`, `merak`, `içe dönüklük`, `dramatik`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler ve orta seviyeli ısıtma, izleyiciyi sahnede gizli bir gözlemci konumuna getirir.
- **Atmospheric Reference:** Noir sinema ve modern bar dramalarının gölge odaklı atmosferini yansıtır.

## 2. Physical Lighting Setup
- **Key Light:** Sahne içi pratik ışık kaynaklarından gelen, hafiften yumuşak ama yönlü ana ışık; yüz ve nesneleri belirginleştirirken gölgeleri korur.
- **Fill & Negative Fill:** Az miktarda dolgu ışığı veya negatif dolgu kullanılarak gölgelerin derinliği korunur, sahnede karanlık alanlar vurgulanır.
- **Rim & Separation:** Arka kenar ışığı (rim/kicker) kullanılarak nesneler ve karakterler arka planlardan ayrılır, derinlik hissi katılır.
- **Practical Motivation:** Bar lambaları, neon işaretler ve masa ışıkları gibi sahne içi görünür ışık kaynakları ışığın motivasyonunu sağlar.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis veya toz parçacıkları ile ışık hüzmesi eklenir, bar ortamının havası pekiştirilir.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#D0D0D0` `#F0F0F0` `#505050` `#D0D0B0`
- **Shadow Tint:** Koyu siyah-gri tonlama | **Highlight Tint:** Hafif beyaz-krem parlaklık
- **Harmony:** Monokromatik gri-siyah tonlama
- **Grading Notes:** Yumuşak S-curve kontrast, filmic rolloff ve düşük doygunluk ile klasik noir görünüm elde edilir.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %22 daha koyulaştırılmış, derinlik artırılmış
  - *Gamma (Midtones):* Orta tonlar %8 hafifçe koyulaştırılmış
  - *Gain (Highlights):* Parlak alanlar %130 daha belirginleştirilmiş
  - *Contrast / S-Curve:* Kontrast aralığı %134 artırılmış, sert S-curve uygulanmış
  - *Saturation:* Doygunluk %7 hafifçe artırılmış
  - *Halation / Bloom:* Parlak kenarlarda hafif halation/bloom eklenmiş

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area Light, güç 150W, boyut 1.2m, spread 45°, Kelvin 3200K (sıcak beyaz)
- **World & Volume:** Principled Volume Density 0.02, Anisotropy 0.3, World Nishita veya HDRI bar ortamı
- **Compositor:** Glare, Fog Glow, Lens Distortion, Color Balance ile filmic finishing

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `1.8` lux | Source Angle `3.5°` | Temp `7200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.028`
- **Post Process Volume:** EV100 `[-1.8, 1.2]` | Bloom `1.15` | Vignette `0.49`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.34) saturate(1.07) brightness(0.96) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.98 0 0 0 0 0 0.98 0 0 0 0 0 0.98 0 0 0 0 0 1.0 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #F0F0F044 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #F0F0F040 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.34) saturate(1.07) brightness(0.96) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #F0F0F044 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #F0F0F040 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölgeler, izleyiciyi sahnede gizli bir gözlemci konumuna getirir.**
  - *Effect:* Gizlilik ve merak duygusu artar.
  - *Parameter:* `Key Light gücü ve gölge yoğunluğu`
- **Rim ışığı, nesneleri arka planlardan ayırarak derinlik hissi yaratır.**
  - *Effect:* Sahne daha üç boyutlu ve canlı hissedilir.
  - *Parameter:* `Rim Light pozisyonu ve gücü`
- **Pratik ışık kaynakları, ışığın motivasyonunu sağlar ve gerçekçiliği artırır.**
  - *Effect:* İzleyici sahnede daha çok hissetmeye başlar.
  - *Parameter:* `Practical Light objeleri ve emissive shaderları`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak dolgu ışığı gölgeleri siler ve noir atmosferi bozar.
- ⚠️ Yüksek doygunluklu renkler, sahnenin karanlık ve gizemli hissiyatını zayıflatır.
- ⚠️ Düz ve gölgesiz ışıklandırma, derinlik kaybına neden olur.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
