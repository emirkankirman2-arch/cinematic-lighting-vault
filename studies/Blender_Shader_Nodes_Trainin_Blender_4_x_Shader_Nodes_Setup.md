---
title: "Blender 4.x Shader Nodes Setup & UI - Neutral Studio Lighting Look-Dev"
description: "Blender 3D Lighting study: Blender 4.x Shader Nodes Setup & UI - Neutral Studio Lighting Look-Dev — key/fill 4:1 (Balanced Cinematic Contrast), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Blender_Shader_Nodes_Training_1_2_-_Setup_and_UI_xERVM6Q94Ng"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender 4.x Shader Nodes Setup & UI - Neutral Studio Lighting Look-Dev

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `4:1 (Balanced Cinematic Contrast)`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, sade ve nötr bir stüdyo ortamında teknik odaklılık ve sessiz bir merak hissiyatı yaratıyor; gölgelerin yoğunluğu izleyiciyi odaklanmaya zorlarken, parlak alanların azlığı huzursuz bir sessizlik duygusu bırakıyor.
- **Emotional Keywords:** `odaklanma`, `sessizlik`, `teknik`, `nötr`, `minimalist`
- **Tension & Warmth:** Yüksek gölge oranı ve düşük parlak alan yüzdesi, izleyicide düşük sıcaklıkta ama yüksek dikkat seviyesi yaratan bir gerilim oluşturur; ışığın kısıtlanmış kullanımı, içeriğin teknik ve eğitici niteliğini vurgular.
- **Atmospheric Reference:** Sinematik bir animesi veya Reels içeriği gibi değil, Blender arayüzünün kendi içinde barındırdığı 'siyah kutu' estetiğiyle ilişkilidir; gölgelerin dominansı, ışığın gizli kalmasını ve keşfedilmesini simgeler.

## 2. Physical Lighting Setup
- **Key Light:** Arayüzün kendi parlak alanlarından kaynaklanan, çok yumuşak ve geniş bir ana ışık; Blender viewportunun gri tonlamalı arka planı, ışığı eşit dağıtarak sert gölgeleri önler.
- **Fill & Negative Fill:** Negatif dolgu (shadow blocker) etkisi, viewport kenarlarının koyu gri tonlarında hissedilir; bu, merkezi nesnenin (küp) ayırılmasını sağlar.
- **Rim & Separation:** Küpün sağ üst köşesinde hafif bir kenar ışığı (rim) mevcut; bu, nesneyi arka planından ayırarak minimum derinlik hissi oluşturur.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı yoktur; ışık tamamen Blender viewportunun arayüz parlaklığı ve monitor ışığından kaynaklanan sanal bir ortamdır.
- **Volumetrics & Atmosphere:** Hacimsel sis veya atmosferik hüzme yok; tamamen düz, sade bir stüdyo ortamı.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#909090` `#505050` `#103030`
- **Shadow Tint:** Koyu gri / siyah (#101010) | **Highlight Tint:** Açık gri / beyaz (#909090)
- **Harmony:** Monochromatic Neutral Grayscale
- **Grading Notes:** Doygunluk neredeyse sıfır (-0.7% delta); S-curve kontrastı orta seviyede, filmic rolloff yok, AgX ton haritası varsayılan Blender ayarlarında.
- **Before → After Active:** `True`
  - *Lift (Shadows):* +2.0% gölge parlaklığı (hafif açılma)
  - *Gamma (Midtones):* +6.0% orta ton parlaklığı (orta tonların belirginleşmesi)
  - *Gain (Highlights):* +73.0% parlak alan parlaklığı (aşırı parlaklanma)
  - *Contrast / S-Curve:* +43.0 kontrast aralığı artışı (S-curve sertliği artmış)
  - *Saturation:* -0.7% (neredeyse değişimsiz, gri tonlama korundu)
  - *Halation / Bloom:* Belirgin bir halation veya bloom yok; parlak alanlar keskin ve net.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 100W, Size: 2.0m, Spread: 180°, Color Temperature: 6500K (Blackbody)
- **World & Volume:** World: Nishita Sky (sun elevation: -10°), Volume: Principled Volume Density: 0.0, Anisotropy: 0.0
- **Compositor:** Glare (Fog Glow, threshold: 0.8), Lens Distortion (dispersion: 0.02), Color Balance (offset: #101010, gain: #909090)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.52`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.43) saturate(0.993) brightness(0.96) sepia(0)`
- **SVG `feColorMatrix`:** `0.299 0.587 0.114 0 0 0.299 0.587 0.114 0 0 0.299 0.587 0.114 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #90909033 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(16,16,16,0.65) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #90909020 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.43) saturate(0.993) brightness(0.96) sepia(0)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #90909033 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #90909020 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(16,16,16,0.65) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek gölge oranı (%48.7) ve düşük highlight oranı (%0.8), izleyiciyi merkezi nesneye odaklar.**
  - *Effect:* Teknik odaklılık ve sessiz merak
  - *Parameter:* `Shadow Pixel % > Highlight Pixel %`
- **Parlak alanlarda %73'lik artış, S-curve kontrastını sertleştirir ama doygunluğu korur.**
  - *Effect:* Netlik ve teknik keskinlik
  - *Parameter:* `Contrast Range Delta: 43.0`
- **Nötr renk sıcaklığı (0.0 warmth delta), renk sapması olmaksızın materyal değerlerini doğru gösterir.**
  - *Effect:* Objektiflik ve eğitici netlik
  - *Parameter:* `Color Temperature: 6500K`

### Anti-Patterns to Avoid
- ⚠️ Sahne içinde renkli praktik ışık eklemek (nötrelik bozulur)
- ⚠️ Aşırı bloom/halation eklemek (Blender arayüzünün sade estetiği bozulur)
- ⚠️ Gölgeleri aşırı açmak (kontrast kaybı, derinlik hissi azalır)
- ⚠️ Saturasyonu artırmak (gri tonlama arayüzünün doğal görünümü bozulur)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
