---
title: "Dev Kafatası ve Yeşil Orman Sahnesi - Koyu Dramatik Işıklandırma"
description: "Volumetric Atmosphere & Fog study: Dev Kafatası ve Yeşil Orman Sahnesi - Koyu Dramatik Işıklandırma — key/fill 8:1 veya daha yüksek; yüksek kontrastlı chiaroscuro tarzı., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lightin"
source_id: "618316c33cb7b909fc3a0e61b732a85d"
category: "volumetric_atmosphere_fog"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [volumetric_atmosphere_fog, lighting, color-grading, blender, unreal-engine, remotion]
---

# Dev Kafatası ve Yeşil Orman Sahnesi - Koyu Dramatik Işıklandırma

> **Category:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 veya daha yüksek; yüksek kontrastlı chiaroscuro tarzı.`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]], [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, izleyiciyi hem büyüleyici hem de korkunç bir merakla dolduran, dev bir varlığın izinin altında küçük insanların sessiz bir yolculuğu hissi yaratır.
- **Emotional Keywords:** `merak`, `korku`, `sessizlik`, `büyüleyicilik`, `devlet`
- **Tension & Warmth:** Gölgelerin baskınlığı ve yeşil ışığın soğukluğu, izleyicide bir tür gizemli gerilim ve uyanıklık duygusu oluşturur; ısıcı tonların azlığı ise sahnede bir soğukluk ve uzaklık hissiyatı bırakır.
- **Atmospheric Reference:** Fantastik bir anime veya dark fantasy film sahnesine benzeyen bu görsel, devlerin izinin altında insanlık kadar küçük hissettiren bir atmosfer yaratır.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, yumuşak ama yönlü bir ışık; dev kafatasının sağ yüzeyini ve yeşil bitkinlikleri vurgulayan, yaklaşık 45 derece açıda yer alan bir ana ışık kaynağı.
- **Fill & Negative Fill:** Sol tarafta yoğun negatif dolgu (shadow blocker) kullanımı; gölgelerin derinliğini artırarak kafatasının sol tarafını ve alt kısmını koyu tutar.
- **Rim & Separation:** Dev kafatasının sağ kenarında ince bir kenar ışığı (rim light) mevcut; bu ışık, kafatasını arka plandan ayırarak derinlik ve üç boyutluluk hissiyatı sağlar.
- **Practical Motivation:** Orman üstündeki doğal gün ışığı veya dev yapının içinde gizli bir ışık kaynağı; yeşil tonlu ışığın bitkinliklerden yansıması gibi bir motivasyon.
- **Volumetrics & Atmosphere:** Ortamda hafif bir sis veya toz yoğunluğu; ışığın yeşil tonlu bir hüzme oluşturduğu, atmosferik bir derinlik sağlar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#507050` `#103010` `#303030` `#505050`
- **Shadow Tint:** Koyu yeşil-siyah (#103010) | **Highlight Tint:** Yeşil-sarı (#507050)
- **Harmony:** Monochromatic Yeşil / Analogous Warm
- **Grading Notes:** Yüksek kontrastlı S-curve, gölgelerin derinleştirilmesi ve orta tonların yeşil-sarı tonlamalı olarak vurgulanması; filmic rolloff ile parlak alanların yumuşak bir şekilde kırpılması.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha derinleştirilmiş, koyu yeşil-siyah tonlara kaymış
  - *Gamma (Midtones):* Orta tonlar yeşil-sarı (#507050) yönünde artırılmış, canlılığa kavuşturulmuş
  - *Gain (Highlights):* Parlak alanlar sınırlı (2.5%), dev kafatasının kenarlarında ince bir parlaklık vurgusu
  - *Contrast / S-Curve:* Yüksek sertlikte S-curve, gölgeler ve parlak alanlar arasında keskin geçiş
  - *Saturation:* Yeşil tonların doygunluğu artırılmış, diğer renkler kısmen bastırılmış
  - *Halation / Bloom:* Dev kafatasının kenarlarında hafif bir yeşil halation/bloom etkisi

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Güç: 150W, Boyut: 2.0m, Spread: 60 derece, Renk Sıcaklığı: 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky, Volume: Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Shadows: #103010, Highlights: #507050)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.2) brightness(0.92) sepia(0.05)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.45 0.35 0 0 0.25 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.2) brightness(0.92) sepia(0.05)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölgeler, dev varlığın baskı hissiyatını artırır**
  - *Effect:* İzleyiciye küçük ve gizemli bir hissi bırakır
  - *Parameter:* `Key Light Strength 150W, Shadow Bias 0.005`
- **Yeşil-sarı orta tonlar, fantastik bir ortam hissiyatı yaratır**
  - *Effect:* Büyüleyici ve diğer dünyadan gelen bir atmosfer
  - *Parameter:* `Color Balance Gamma: #507050`
- **Kenar ışığı (rim light), nesneyi arka plandan ayırır**
  - *Effect:* Derinlik ve üç boyutluluk hissiyatı
  - *Parameter:* `Rim Light: Area Light, 100W, 45 derece açı`

### Anti-Patterns to Avoid
- ⚠️ Gölgelerin çok fazla açılması (lift artırılması), dramatic kontrastı ve gizemi bozar
- ⚠️ Yeşil tonların aşırı doygunluğu, sahnede doğallığı kaybetmeye neden olur
- ⚠️ Parlak alanların aşırı genleşmesi, dev kafatasının detaylarını gizler

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
