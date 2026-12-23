---
title: "Kutsal Koruyucuların Arka Kapısı – Antik Mermer ve Yeşil Patina"
description: "Volumetric Atmosphere & Fog study: Kutsal Koruyucuların Arka Kapısı – Antik Mermer ve Yeşil Patina — key/fill 8:1+ yüksek dramatik kontrast; gölgeler çok koyu, ışık alanları sınırlı ama net., Blender 4.x, UE5 Lumen & Rem"
source_id: "9cdbd92ccf0022aa77c58ee0c415089b"
category: "volumetric_atmosphere_fog"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [volumetric_atmosphere_fog, lighting, color-grading, blender, unreal-engine, remotion]
---

# Kutsal Koruyucuların Arka Kapısı – Antik Mermer ve Yeşil Patina

> **Category:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1+ yüksek dramatik kontrast; gölgeler çok koyu, ışık alanları sınırlı ama net.`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]], [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, dev büstaların gölgeli izinden geçen bir yolculuğun sessiz ve ağır bir gizemini çağırır; izleyici hem saygı duyar hem de bir tür kırılganlık hisseder.
- **Emotional Keywords:** `gizem`, `saygı`, `ağırlık`, `sessizlik`, `antiquité`
- **Tension & Warmth:** Derin gölgeler ve dar ışık hüzmesi, izleyiciyi korumalı bir sınırın içine çeker; sıcaklık düşük ama ışık hüzmesi umut ve keşfe dair bir ipucu verir.
- **Atmospheric Reference:** Işık yönü, kontrast oranı ve renk sıcaklığıyla sahnenin ruh hali desteklenir.

## 2. Physical Lighting Setup
- **Key Light:** Merkezdeki kavisli girişten gelen doğal, yumuşak ve hafif serin ışık; yüksek kontrastlı gölgeleri kırar ve heykellerin yüzlerini hafifçe vurgular.
- **Fill & Negative Fill:** Sağ ve sol kenarlardaki dev heykeller negatif dolgu olarak çalışır; gölgeleri kasıtlı olarak derinleştirir ve sahneyi kare içinde tutar.
- **Rim & Separation:** Heykellerin omuz ve kenarlarında ince bir kenar ışığı (rim) var; bu, mermer yüzeyini arka plandan ayırır ve hacimsel hissi artırır.
- **Practical Motivation:** Giriş kapısının arkasında gelen gün ışığı ve kenarlardaki bitkisel ışık yansımaları; sahnede görünür bir ışık kaynağı yok ama motivasyon doğal.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis ve toz parçacıkları; ışık hüzmesi merkezi kavuştaki havayı doldurur, sahnede bir tür kutsal hüzün var.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#505050` `#101010` `#707070` `#909070`
- **Shadow Tint:** Serin gri-yeşil, koyu mermer tonu | **Highlight Tint:** Hafif serin beyaz, mavi-gri ışık hüzmesi
- **Harmony:** Monochromatic Cool-Gray with subtle warm stone accents
- **Grading Notes:** S-curve kontrast yüksek; gölgeler koyu tutulmuş, orta tonlar zengin, parlak alanlar sınırlı. Filmic rolloff var, doygunluk düşük ama yeşil patina notu belirgin.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha koyu ve yoğunlaştırılmış; derinlik hissi artırılmış.
  - *Gamma (Midtones):* Orta tonlar hafifçe koyulaştırılmış, mermer detayları daha belirgin.
  - *Gain (Highlights):* Parlak alanlar kısıtlanmış, sadece girişteki ışık hüzmesi korumış.
  - *Contrast / S-Curve:* Yüksek kontrastlı S-curve; gölge-parlak ayrımı netleştirilmiş.
  - *Saturation:* Doygunluk düşük; sadece yeşil patina ve sarı bitkilerde hafif artış.
  - *Halation / Bloom:* Highlight kenar parlaması minimum; sade ve temiz bir görünüm.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Sun ışığı, güç 3.5 W/m², boyut 0.15, spread 15°, Kelvin 5600 (serin gün ışığı)
- **World & Volume:** World: Nishita Sky, sun elevation 25°, volume: Principled Volume density 0.012, anisotropy 0.3
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1 0.02, Color Balance lift #101010 gamma #505050 gain #909070

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `5600 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.015`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.45` | Vignette `0.5`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(0.92) brightness(0.94) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.30 0.30 0.30 0 0 0 0 0 1 0`
- **Directional Light Overlay (`soft-light`):** `radial-gradient(circle at 50% 35%, #FFFFFF33 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.65) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 50% 30%, #FFFFFF22 0%, transparent 35%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(0.92) brightness(0.94) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 35%, #FFFFFF33 0%, transparent 60%)", mixBlendMode: "soft-light", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 30%, #FFFFFF22 0%, transparent 35%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.65) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölgeler, sahnede gizem ve ağırlık hissiyatı yaratır.**
  - *Effect:* İzleyici, dev heykellerin izlediği bir mekanda kendini küçük hissetir.
  - *Parameter:* `Key light strength ve shadow softness`
- **Kenar ışığı (rim), mermer yüzeyini arka plandan ayırır ve hacim verir.**
  - *Effect:* Derinlik ve üç boyutluluk hissi artar, saha canlılaşır.
  - *Parameter:* `Rim light position ve energy`
- **Hacimsel sis, ışık hüzmesini görür kılar ve kutsal atmosfere destek olur.**
  - *Effect:* Sahne daha atmosferik ve sinematik hissettirilir.
  - *Parameter:* `Principled Volume density`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak fill ışığı kullanımı, gölgeleri kırıp dramatiği bozar.
- ⚠️ Yüksek doygunlukta renk filtresi, antik mermer hissiyatını yok eder.
- ⚠️ Merkezden gelen ışığın çok geniş olması, kavisli girişin kırılmasını engeller.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
