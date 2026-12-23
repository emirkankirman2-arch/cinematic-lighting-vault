---
title: "Blender Shader Nodes Values & Math Tutorial – Chiaroscuro Shader UI Lighting Study"
description: "Blender 3D Lighting study: Blender Shader Nodes Values & Math Tutorial – Chiaroscuro Shader UI Lighting Study — key/fill 8:1+ yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Blender_Shader_Nodes_For_Beginners_-_Values_and_Math_Tutorial_IlR27ymEUgw"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender Shader Nodes Values & Math Tutorial – Chiaroscuro Shader UI Lighting Study

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, karanlık arayüz ve yüksek kontrastlı geometrik cisimlerle teknik odaklılık, gizlilik ve merak uyandırır; izleyici bir laboratuvar ortamında ışık ve gölgeyi inceleyen bir araştırmacı gibi hissetmeye başlar.
- **Emotional Keywords:** `merak`, `odaklılık`, `teknik`, `gizem`, `minimalizm`
- **Tension & Warmth:** Gölge baskın olduğu ortamda orta tonların hafifçe yükselmesi, izleyiciyi rahat tutarken yüksek kontrast bir gerilim korur; sıcaklık nötr kalır, bu da duygusal bir yön yerine bilişsel odaklama yaratır.
- **Atmospheric Reference:** Noir sinematosinin şeffaf arayüz versiyonu; Blender karanlık temasıyla birleştirildiğinde modern bir teknik döküman hissiyatı oluşur.

## 2. Physical Lighting Setup
- **Key Light:** Sahne içi ışık kaynağı Blender viewport’unda görünen küçük beyaz küre; yüksek kontrastlı, yönlü ve sert bir gölge üretir, ana ışık yönü sağ-üstten sola-alta doğru eğiktir.
- **Fill & Negative Fill:** Dolgu ışığı yoktur; negatif dolgu (shadow blocker) etkisi viewport arka planının koyu gri tonu ile sağlanır, gölgeler derinleştirilir.
- **Rim & Separation:** Kenar ışığı yoktur; nesnelerin arka planlardan ayrılması yalnızca değer farkı (value contrast) ile sağlanır.
- **Practical Motivation:** Görünür ışık kaynağı yoktur; ışık tamamen sanal ve shader node ağacı üzerinden hesaplanır.
- **Volumetrics & Atmosphere:** Hacimsel sis yok; ortam tamamen temiz ve net, sadece shader önizleme pencereleri içinde koyu gölgeler mevcuttur.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#909090` `#505050` `#101010` `#F0F0F0`
- **Shadow Tint:** Koyu gri (#101010 - #303030) | **Highlight Tint:** Açık gri / beyaz (#F0F0F0)
- **Harmony:** Monokromatik gri tonlama (achromatic)
- **Grading Notes:** Ton eğrisi yüksek kontrastlı; gölgeler derin, orta tonlar geniş, parlak alanlar sınırlı. Doygunluk sıfır, AgX benzeri filmic rolloff yok, ham shader önizleme görünümü korunur.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler sabit kalır (0.0% delta)
  - *Gamma (Midtones):* Orta tonlar hafifçe açılır (+3.0% luma)
  - *Gain (Highlights):* Parlak alanlar belirgin şekilde açılır (+6.0% luma)
  - *Contrast / S-Curve:* Kontrast aralığı %138 artar; S-curve sertleşir, gölgeler ve beyazlar arasındaki mesafe genişler.
  - *Saturation:* Doygunluk değişimi yok (%0.7, görsel olarak sessiz)
  - *Halation / Bloom:* Highlight kenar parlaması veya halation yok; parlak alanlar keskin ve net kalır.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area Light, Power 100W, Size 0.5m, Spread 90°, Color Temperature 6500K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Elevation -10°, Sun Rotation 45°, Strength 1.0; Volume: Density 0.0 (yok)
- **Compositor:** Glare (Fog Glow, threshold 0.8), Lens Distortion (dispersion 0.01), Color Balance (Lift #101010, Gamma #909090, Gain #F0F0F0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.49`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(2.38) saturate(1.007) brightness(0.96) sepia(0)`
- **SVG `feColorMatrix`:** `0.299 0.587 0.114 0 0 0.299 0.587 0.114 0 0 0.299 0.587 0.114 0 0 0 0 0 1 0`
- **Directional Light Overlay (`overlay`):** `linear-gradient(135deg, #F0F0F0 0%, #303030 100%)`
- **Vignette:** `radial-gradient(circle at center, transparent 40%, rgba(16,16,16,0.85) 100%)`
- **Bloom / Halation:** `none`

```tsx
<AbsoluteFill style={{ filter: "contrast(2.38) saturate(1.007) brightness(0.96) sepia(0)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "linear-gradient(135deg, #F0F0F0 0%, #303030 100%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "none", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 40%, rgba(16,16,16,0.85) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölge, nesnenin formunu ve shader değerlerini netleştirir.**
  - *Effect:* İzleyiciye teknik odaklılık ve gizem hissiyatı verir.
  - *Parameter:* `Area Light Power ve Size parametreleri; Shadow Bias`
- **Orta tonların hafifçe açılması, koyu arayüzde okunabilirliği artırır.**
  - *Effect:* Görsel yorgunluk azalır, bilgiye erişim kolaylaşır.
  - *Parameter:* `Gamma düğümü (Gamma 1.1) veya Color Balance Gamma kanalı`
- **Parlak alanların sınırlı olması, odak noktasını merkeze çeker.**
  - *Effect:* İzleyicinin dikkati shader node bağlantılarına yönelir.
  - *Parameter:* `Emission Strength sınırlama veya Clamp değerleri`

### Anti-Patterns to Avoid
- ⚠️ Sahne içinde renkli ışık eklemek (monokromatik gri tonlamayı bozar)
- ⚠️ Yumuşak gölge kullanımı (shader değerlerinin net görünümünü bozar)
- ⚠️ Aşırı parlak highlight (viewport karelerinde detay kaybına yol açar)
- ⚠️ Bloom/halation eklemek (teknik döküman hissiyatını bozar)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
