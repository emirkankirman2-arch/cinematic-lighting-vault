---
title: "Blender 4.x Penrose Üçgeni – Karanlık Stüdyo Işıklandırma ve Chiaroscuro Look-Dev"
description: "Color Grading & Look-Dev study: Blender 4.x Penrose Üçgeni – Karanlık Stüdyo Işıklandırma ve Chiaroscuro Look-Dev — key/fill 8:1 veya daha yüksek; gölgeler çok koyu, parlak alanlar sınırlıdır., Blender 4.x, UE5 Lumen & R"
source_id: "Blender_2_8_Impossible_triangle_illusion_tutorial__uZZzrhC5bc"
category: "color_grading_lookdev"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [color_grading_lookdev, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender 4.x Penrose Üçgeni – Karanlık Stüdyo Işıklandırma ve Chiaroscuro Look-Dev

> **Category:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; gölgeler çok koyu, parlak alanlar sınırlıdır.`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, karanlık bir stüdyoda tek bir yumuşak ana ışıkla ışınlanan, geometrik bir nesnenin sessiz ve gizemli varlığını hissettirir; izleyici, Penrose üçgeninin imkansız geometrisiyle karşı karşıya kalırken merak ve hafif bir psikolojik gerilim duyar.
- **Emotional Keywords:** `merak`, `gizem`, `minimalizm`, `geometrik`, `sessizlik`
- **Tension & Warmth:** Yüksek kontrastlı karanlık gölgeler ve sınırlı parlak alanlar izleyiciyi odaklanmaya zorlar; sıcaklık neredeyse nötr kalır, bu da sahnede duygusal ısınma yerine zeki ve soğuk bir estetik hissi bırakır.
- **Atmospheric Reference:** Sinematik bir noir stüdyo portresi gibidir; Penrose üçgeni, bir karakter gibi tek ışık altında durur ve gölgeler onun imkansız formunu vurgular.

## 2. Physical Lighting Setup
- **Key Light:** Sahne sol-üstten gelen, geniş ve yumuşak bir Area ışığıdır; ışık, Penrose üçgeninin üst yüzeylerini hafifçe vurarak formunu tanımlarken, alt ve sağ yüzeyleri derin gölgeye bırakır.
- **Fill & Negative Fill:** Dolgu ışığı yoktur; negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutulur ve kontrast artırılır.
- **Rim & Separation:** Arka plandan hafif bir kenar ışığı (rim/kicker) eklenebilir; bu, beyaz geometriyi siyah arka planından ayırır ve üç boyutlu derinlik hissiyatını sağlar.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı yoktur; ışık tamamen sanal stüdyo ortamında motive edilmiştir.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yoktur; temiz, boş bir stüdyo ortamı kullanılır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#101010` `#505050` `#707050` `#B0B0B0`
- **Shadow Tint:** Koyu gri / neredeyse siyah (#101010) | **Highlight Tint:** Hafif gri-beyaz (#B0B0B0)
- **Harmony:** Monokromatik gri tonlamalı (achromatic)
- **Grading Notes:** Ton eğrisi yüksek kontrastlı bir S-curve şeklindedir; gölgeler koyulaştırılırken parlak alanlar hafifçe açılır, doygunluk neredeyse sıfırdır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %31 daha koyulaştırılmış; derin siyah tonlar baskın.
  - *Gamma (Midtones):* Orta tonlar %41.5 daha koyulaştırılmış; görüntü genel olarak daha karanlık hissedilir.
  - *Gain (Highlights):* Parlak alanlar %15.1 daha açık; beyaz yüzeyler vurgulanır.
  - *Contrast / S-Curve:* Kontrast aralığı %84 artmış; sert bir S-curve uygulanmış, gölge-parlak ayrımı keskinleştirilmiştir.
  - *Saturation:* HSV Saturation delta: 1.2% (Selective vibrance)
  - *Halation / Bloom:* Belirgin bir halation veya bloom etkisi yoktur; parlak kenarlar net kalır.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area ışık, güç 150W, boyut 2.0m, spread 60 derece, renk sıcaklığı 5600K (Blackbody), gölge etkin
- **World & Volume:** World: Nishita güneş ışığı düşük güç, Principled Volume density 0 (sis yok), arka plan siyah (#000000)
- **Compositor:** Glare (Fog Glow) düşük eşik, Lens Distortion hafif, Color Balance gölgelerde hafif mavi, parlaklarda beyaz

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.49`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.84) saturate(1.01) brightness(0.76) sepia(0.00)`
- **SVG `feColorMatrix`:** `0.299 0.587 0.114 0 0 0.299 0.587 0.114 0 0 0.299 0.587 0.114 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 25% 20%, rgba(176,176,176,0.35) 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.85) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 30% 25%, rgba(176,176,176,0.15) 0%, transparent 35%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.84) saturate(1.01) brightness(0.76) sepia(0.00)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 25% 20%, rgba(176,176,176,0.35) 0%, transparent 60%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 30% 25%, rgba(176,176,176,0.15) 0%, transparent 35%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.85) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Tek yumuşak ana ışık + negatif dolgu = yüksek kontrast ve gölge baskınlığı**
  - *Effect:* İzleyici odaklanır, gizem ve merak duyar
  - *Parameter:* `Area Light Size 2.0m, Strength 150W, Shadow enabled, Fill Light off`
- **Monokrom gri palet + sert S-curve = sinematik noir hissi**
  - *Effect:* Soğuk, zeki ve minimal bir atmosfer yaratır
  - *Parameter:* `AgX Medium High Contrast, Saturation ~0, Color Balance shadow tint`
- **Kenar ışığı (rim) = geometri-arka plan ayrımı**
  - *Effect:* Üç boyutlu derinlik ve nesnenin çıkarıldığı hissi
  - *Parameter:* `Rim Light Strength 40W, Position behind object, slight blue tint`

### Anti-Patterns to Avoid
- ⚠️ Çoklu dolgu ışığı kullanımı gölgeleri yumuşatır ve noir hissi bozar
- ⚠️ Yüksek doygunluk veya renkli ışıklar minimal geometri estetiğini bozar
- ⚠️ Aşırı hacimsel sis, Penrose üçgeninin net kenarlarını gizler
- ⚠️ Parlak arka plan, gölge-parlak kontrastını ve odak noktasını yok eder

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
