---
title: "Blender 4.x 3D Model Işıklandırma ve Render Kalitesi Dönüşümü"
description: "Blender 3D Lighting study: Blender 4.x 3D Model Işıklandırma ve Render Kalitesi Dönüşümü — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "give_me_27_minutes_and_i_ll_make_your_3D_models_look_10x_better_9S9usgCUxZc"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender 4.x 3D Model Işıklandırma ve Render Kalitesi Dönüşümü

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, karanlık gölgelerle vurgulanmış, net ve profesyonel bir 3D ürün sergileme hissiyatı yaratarak izleyiciye güven ve teknik beceri duygusu verir.
- **Emotional Keywords:** `netlik`, `profesyonellik`, `derinlik`, `güven`, `teknik hassasiyet`
- **Tension & Warmth:** Yüksek kontrastlı gölge/ışık dengesi, sahnede ciddiyet ve odaklanma yaratır; neutral sıcaklık ise görseli soğuk ve teknik bir atmosferde tutar.
- **Atmospheric Reference:** Chiaroscuro etkisiyle sinematik bir ürün vizyonu; ışık ve gölge arasındaki keskin geçiş, 3D modelin yüzey detaylarını tiyatro sahnesi gibi öne çıkarır.

## 2. Physical Lighting Setup
- **Key Light:** Ön-üstten gelen, orta sertlikte bir ana ışık; modelin kenarlarını ve yüzey detaylarını vurgulamak için 45 derece açıda konumlandırılmış, beyaz/neutral renk sıcaklığı.
- **Fill & Negative Fill:** Gölgeleri tamamen kaldırmayan, hafif bir dolgu ışığı kullanılmış; negatif dolgu ile gölge alanları koyu tutulup modelin hacimsel görünümü korumaya çalışılmış.
- **Rim & Separation:** Arka kenardan gelen hafif bir kenar ışığı (rim), modeli arka plandan ayırarak derinlik hissi katmıştır.
- **Practical Motivation:** Stüdyo ortamında sanal bir softbox veya area light motivasyonu; görünür bir ışık kaynağı yok ama ışık davranışı fiziksel bir stüdyo kurulumunu taklit eder.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yok; temiz, net bir ortamda ışık hüzmesi minimumda tutulmuş.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#F0F0F0` `#101010` `#303030` `#505050` `#707070`
- **Shadow Tint:** Koyu gri / neredeyse siyah, hafif mavi eğilimli gölgeler | **Highlight Tint:** Açık gri / beyaz, neutral parlaklık
- **Harmony:** Monokromatik gri tonlamalı palet, yüksek kontrast
- **Grading Notes:** S-curve kontrastı güçlendirilmiş, gölgeler koyulaştırılmış, orta tonlar kısarı koyulaştırılmış, parlaklıklar hafifçe kısarı koyulaştırılmış; doygunluk %33.8 oranında artırılmış, sıcaklık -26.5 ile hafif soğuklaştırılmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %21 daha koyulaştırılmış, derinlik ve kirlilik giderilmiş
  - *Gamma (Midtones):* Orta tonlar %153 kısarı koyulaştırılmış, modelin hacimsel yapısı daha belirgin hale getirilmiş
  - *Gain (Highlights):* Parlaklıklar %163 kısarı koyulaştırılmış, aşırı parlamalar kontrol altına alınmış
  - *Contrast / S-Curve:* Kontrast aralığı %141 artırılmış, sert S-curve uygulanmış, gölge-parlak ayrımı keskinleştirilmiş
  - *Saturation:* HSV Saturation delta: 33.8% (Selective vibrance)
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) azaltılmış, netlik artırılmış

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, güç 150W, boyut 1.2m, Spread 60 derece, Blackbody 5500K
- **World & Volume:** World: Nishita Sky, güç 0.8; Principled Volume Density 0.001, Anisotropy 0 (temiz ortam)
- **Compositor:** Glare (Fog Glow)Threshold 0.8, Lens Distortion k=0.05, Color Balance (Lift: #101010, Gamma: #505050, Gain: #F0F0F0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.47`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.41) saturate(1.34) brightness(0.55) sepia(0.02)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1.0 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 60% 30%, rgba(240,240,240,0.35) 0%, transparent 65%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.65) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 65% 35%, rgba(240,240,240,0.15) 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.41) saturate(1.34) brightness(0.55) sepia(0.02)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 60% 30%, rgba(240,240,240,0.35) 0%, transparent 65%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 65% 35%, rgba(240,240,240,0.15) 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.65) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı ışıklandırma, modelin yüzey detaylarını ve hacimsel formunu öne çıkarır.**
  - *Effect:* İzleyiciye profesyonellik ve teknik hassasiyet hissi verir.
  - *Parameter:* `Key Light Strength 150W, Spread 60°, Area Light boyutu 1.2m`
- **Gölgeleri koyulaştırarak ve orta tonları kısarı koyulaştırarak derinlik yaratılır.**
  - *Effect:* Sahne daha dramatik ve odaklanılabilir hale gelir.
  - *Parameter:* `Color Balance Lift #101010, Gamma #505050`
- **Kenar ışığı (rim) modeli arka planından ayırır ve 3D hissi katar.**
  - *Effect:* İzleyici modelin boyutlarını daha net algılar.
  - *Parameter:* `Rim Light Strength 80W, konum arka-üst 45°`
- **Neutral renk sıcaklığı teknik görsellikleri korur, renk sapmasını önler.**
  - *Effect:* Görsel güvenilirlik ve ürün odaklılığı artar.
  - *Parameter:* `Blackbody 5500K, World Nishita Sky güç 0.8`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak highlight'lar modelin detaylarını ezer, Glare yoğunluğu düşük tutulmalı.
- ⚠️ Gölgelerin çok fazla açılması (lift artırılması) hacimsel hissi ve derinliği ortadan kaldırır.
- ⚠️ Sıcak renk tonları (sepia/amber) teknik 3D model sergilemesinde yanlış mood yaratabilir.
- ⚠️ Volumetric sis yoğunluğu yüksek tutulursa netlik kaybolur ve model kararmış görünür.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
