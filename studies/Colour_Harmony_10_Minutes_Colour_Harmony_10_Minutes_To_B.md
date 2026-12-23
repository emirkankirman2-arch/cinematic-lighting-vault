---
title: "Colour Harmony - 10 Minutes To Better Painting - Episode 5"
description: "Color Grading & Look-Dev study: Colour Harmony - 10 Minutes To Better Painting - Episode 5 — key/fill 8:1+ yüksek dramatik kontrast (chiaroscuro), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Colour_Harmony_-_10_Minutes_To_Better_Painting_-_Episode_5_4LhcNbFMkTw"
category: "color_grading_lookdev"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [color_grading_lookdev, lighting, color-grading, blender, unreal-engine, remotion]
---

# Colour Harmony - 10 Minutes To Better Painting - Episode 5

> **Category:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast (chiaroscuro)`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, koyu gölgelerle sınırlandırılmış, kısıtlı parlak alanlar ve nötr bir renk sıcaklığıyla izleyiciyi sakin ama ciddi bir odaklama durumuna getirir; renk uyumu (harmony) kavramıyla estetik bir denge hissiyatı yaratır.
- **Emotional Keywords:** `sakin`, `odaklanmış`, `estetik`, `denge`, `ciddi`
- **Tension & Warmth:** Yüksek kontrastlı gölge/parlak alan dengesi, gölgelerin baskınlığıyla hafif bir gerilim yaratırken nötr sıcaklık, izleyiciyi aşırı sıcak veya soğuk duygulara sürüklemeden merkezi odak noktasına yönlendirir.
- **Atmospheric Reference:** Anime ve sanatsal görsel hikaye anlatımında kullanılan, renk teorisine dayalı bir 'look-dev' atmosferi; sahnelerin duygusal tonunu renk uyumu üzerinden kontrol etmeyi hedefler.

## 2. Physical Lighting Setup
- **Key Light:** Sahne genelinde koyu bir temel ton; belirli karelerde (ör. kanyon ve karakter kareleri) sol üstten gelen, yumuşak ama yönlü bir ana ışık var; sert gölgeler ve sınırlı highlight'lar mevcut.
- **Fill & Negative Fill:** Gölgeler yoğun, negatif dolgu (shadow blocker) etkisiyle karanlık alanlar korumakta; orta tonlar kısıtlı, dolgu ışığı minimumda tutulmuş.
- **Rim & Separation:** Karakter ve kanyon karelerinde kenarlarda hafif bir ayrım ışığı var; bu, nesneleri arka planlardan ayırarak derinlik katmaktadır.
- **Practical Motivation:** Görselde belirgin bir pratik ışık kaynağı yok; ışıklandırma tamamen sanatsal kompoziyon ve renk uyumu amaçlı yapay bir ışık modeli üzerinden yönetiliyor.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz etkisi belirgin değil; atmosferik derinlik renk geçişleri ve gölge/parlak alan kontrastıyla sağlanıyor.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#707070` `#907070` `#909090`
- **Shadow Tint:** Koyu gri / nötr siyah (#101010 - #303030) | **Highlight Tint:** Hafif gri / parlak gri (#909090)
- **Harmony:** Monochromatic / Analogous Neutral (gri tonlarıyla desteklenen nötr uyum)
- **Grading Notes:** S-curve kontrastı yüksek; gölgeler koyu tutulmuş, orta tonlar ve highlight'lar belirginleştirilmiş; doygunluk düşük, nötr bir ton eğrisi kullanılmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %20 daha koyu tutulmuş / kısıtlanmış
  - *Gamma (Midtones):* Orta tonlar %61 daha parlaklaştırılmış / açılmış
  - *Gain (Highlights):* Parlak alanlar %136 daha belirginleştirilmiş / yüksek
  - *Contrast / S-Curve:* Kontrast aralığı %161 artmış, sert S-curve uygulanmış
  - *Saturation:* Doygunluk %11.7 hafifçe artırılmış
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafifçe artırılmış, özellikle parlak alanlarda

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area Light, Power 150W, Size 2.0m, Spread 60°, Color Temperature 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Elevation 25°, Sun Rotation 140°, Strength 1.2; Volume: Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow, Size 8, Threshold 0.8), Lens Distortion (Dispersion 0.02), Color Balance (Lift: #101010, Gamma: #707070, Gain: #909090)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.2°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.54`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.61) saturate(1.12) brightness(0.94) sepia(0.03)`
- **SVG `feColorMatrix`:** `0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0 0 0 1 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 25% 20%, rgba(144,112,112,0.35) 0%, transparent 65%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.75) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 75% 25%, rgba(144,144,144,0.25) 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.61) saturate(1.12) brightness(0.94) sepia(0.03)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 25% 20%, rgba(144,112,112,0.35) 0%, transparent 65%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 25%, rgba(144,144,144,0.25) 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.75) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Gölgeleri koyu tutarak ve highlight'ları sınırlı tutarak yüksek kontrast (chiaroscuro) oluşturmak, izleyicinin odaklanmasını merkeze zorlar.**
  - *Effect:* Sakin ama ciddi bir duygusal ton; estetik denge ve odaklanma hissiyatı.
  - *Parameter:* `Area Light Power düşük, Size orta; World Strength düşük; Volume Density düşük.`
- **Nötr renk paleti ve monochromatic uyum, renklerin birbirini maskeleyememesini sağlar; her bir tonun kendi alanında net durmasını sağlar.**
  - *Effect:* Görsel sade ve profesyonel bir look; izleyiciyi yormayan, odaklı bir deneyim.
  - *Parameter:* `Color Management AgX Medium High Contrast; Saturation düşük; Color Balance nötr.`
- **Orta tonları hafifçe açarak ve gölgeleri koruyarak derinlik hissi yaratılır; highlight'lar vurgulanarak nesnelerin yüzey detayları ortaya çıkar.**
  - *Effect:* Derinlik ve hacim algısı; sahnede 3 boyutluluk hissiyatı.
  - *Parameter:* `Gamma midtone artırımı; Glare bloom threshold düşük; Lens Distortion hafif.`

### Anti-Patterns to Avoid
- ⚠️ Aşırı doygunluk eklemek, nötr renk uyumunu bozar ve sahnenin estetik denge hissiyatını yıkar.
- ⚠️ Gölgeleri çok açmak (lift aşırı), kontrastı düşürür ve chiaroscuro etkisini ortadan kaldırır.
- ⚠️ Belirgin bir pratik ışık kaynağı olmadan rastgele yönlü ışık eklemek, sanatsal kompozyonu bozar.
- ⚠️ Highlight'ları aşırı parlaklaştırmak, detay kaybına ve halation aşırılaşmasına yol açar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
