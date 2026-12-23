---
title: "Tiny Planets Blender Tutorial – Chiaroscuro Intro Montage"
description: "Blender 3D Lighting study: Tiny Planets Blender Tutorial – Chiaroscuro Intro Montage — key/fill 8:1+ yüksek dramatik kontrast oranı., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Create_Tiny_Planets_Fast_Blender_Tutorial_zMnhYIxq0xM"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Tiny Planets Blender Tutorial – Chiaroscuro Intro Montage

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast oranı.`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, karanlık gölgelerle sarmalanmış, dar ve gizemli bir ışıklandırma diliyle izleyiciyi merakla bekletiyor; yüksek kontrastlı gölge/parlak alan dengesi, sinematik bir gizem ve gizli bilgi paylaşımı hissiyatı yaratıyor.
- **Emotional Keywords:** `gizem`, `dramatik`, `sıcak`, `karanlık`, `merak`
- **Tension & Warmth:** Gölgenin karede %49 oranında baskın olması izleyicide bir tansiyon yaratırken, altın-amber sıcaklığı bu koyuluğu yumuşatıp sıcak, yakın ve kişisel bir atmosfer oluşturuyor.
- **Atmospheric Reference:** Noir film ve modern sinematik tutorial girişleri için tipik olan, yüksek kontrastlı chiaroscuro ışık dili; gölge ve ışık arasındaki keskin geçiş, gizemli bir hikaye anlatımına hazırlayan bir hissiyat sunuyor.

## 2. Physical Lighting Setup
- **Key Light:** Sağ-üstten gelen, sert ve yönlü bir ana ışık; nesnelerin kenarlarını keskin şekilde vurguluyor, renk sıcaklığı altın-amber tonunda.
- **Fill & Negative Fill:** Dolgu ışığı çok az veya yok; negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutuluyor, kontrast yüksek tutuluyor.
- **Rim & Separation:** Arka kenar ışığı (rim/kicker) nesneleri arka planlardan ayırıyor, özellikle kamera ve para karelerinde kenar parlaması görünür.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı olarak masa lambası veya ekran ışığı varsayılıyor; Blender arayüzü ve bilgisayar ekranı pratik ışık kaynağı olarak işlev görüyor.
- **Volumetrics & Atmosphere:** Düşük hacimsel sis veya toz yoğunluğu; ışık hüzmesi minimal, odak net ve keskin tutuluyor.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#F0F0F0` `#303030` `#909090` `#707070`
- **Shadow Tint:** Koyu charcoal / siyah-altın gölge eğilimi | **Highlight Tint:** Altın-amber parlaklık
- **Harmony:** Monochromatic warm grayscale with amber accent
- **Grading Notes:** S-curve kontrast artırılmış, filmic rolloff uygulanmış, doygunluk düşük ama sıcaklık (warmth) vurgulanmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler koyu tutulmuş, lift değeri sıfır veya çok düşük; shadow luma delta 0.0.
  - *Gamma (Midtones):* Orta tonlar %24 oranında açıklaştırılmış, gamma yükseltilmiş.
  - *Gain (Highlights):* Parlak alanlar %105 oranında koyulaştırılmış, gain düşürülmüş; highlight recovery uygulanmış.
  - *Contrast / S-Curve:* Kontrast aralığı %83 daralmış, S-curve daha sert ve dramatik hale getirilmiş.
  - *Saturation:* Doygunluk %1.8 oranında hafif artış, neredeyse korumalı.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafif artırılmış, parlak alanlarda yumuşak bir parlama var.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Strength 150W, Size 1.2m, Spread 45°, Color Temperature 3200K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Elevation -10°, Volume: Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Lift/Gamma/Gain), Vignette

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `4400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.53`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(1.02) brightness(0.94) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(1.02) brightness(0.94) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrast (8:1+) ve koyu gölgeler, gizem ve dramatik tansiyon yaratır.**
  - *Effect:* İzleyiciyi merakla bekletir, sinematik bir atmosfer oluşturur.
  - *Parameter:* `Key Light Strength ve Size ayarı; Shadow Bias ve Contact Shadow`
- **Altın-amber sıcaklık, koyuluğu yumuşatarak yakınlık hissiyatı ekler.**
  - *Effect:* Sıcak ve kişisel bir ortam hissi verir, koyu gölgeleri ağırlaştırmamak için gerekli.
  - *Parameter:* `Blackbody 3200K, World Environment Temperature`
- **Rim/kenar ışığı nesneleri arka planlardan ayırır ve derinlik katmerler.**
  - *Effect:* Sahne üç boyutlu görünür, nesneler arka plandan kopar.
  - *Parameter:* `Rim Light Position ve Strength; Separation için Back Light`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açıklaştırmak (lift artırmak) chiaroscuro hissiyatını bozar.
- ⚠️ Sıcaklığı aşırı artırmak (sepia/amber overload) görseli kitsch yapar.
- ⚠️ Parlak alanları aşırı koyulaştırmak (highlight clipping) detay kaybına yol açar.
- ⚠️ Dolgu ışığı kullanmak gölge derinliğini ve dramatiği azaltır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
