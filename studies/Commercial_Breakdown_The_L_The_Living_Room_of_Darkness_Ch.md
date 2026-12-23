---
title: "The Living Room of Darkness - Chiaroscuro Breakdown"
description: "Chiaroscuro & Noir study: The Living Room of Darkness - Chiaroscuro Breakdown — key/fill 8:1 veya daha yüksek; yüksek dramatik kontrast., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Commercial_Breakdown_-_The_Living_Room_of_Darkness_WUgYNlqmWLU"
category: "chiaroscuro_noir"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [chiaroscuro_noir, lighting, color-grading, blender, unreal-engine, remotion]
---

# The Living Room of Darkness - Chiaroscuro Breakdown

> **Category:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; yüksek dramatik kontrast.`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelerle kaplı bir oturma odasında gizli bir gerilim ve içe dönük melanşoli hissettirir; izleyici, ışığın sadece gerekli yerleri parlatıp geri kalanı karanlığa bırakmasıyla bir gizem ve duygusal ağırlık içinde kalır.
- **Emotional Keywords:** `gizem`, `içe dönüklük`, `dramatik gerilim`, `melanşoli`, `sıcaklık kısıtlama`
- **Tension & Warmth:** Yüksek kontrastlı gölge/ışık dengesi, izleyicide uyarı ve bekleme duygusu oluştururken, sınırlı sıcak tonlu ışık, intimate ama kısıtlı bir ısı hissi verir.
- **Atmospheric Reference:** Işık yönü, kontrast oranı ve renk sıcaklığıyla sahnenin ruh hali desteklenir.

## 2. Physical Lighting Setup
- **Key Light:** Pencere veya sağ-sol önde bulunan büyük, yumuşak bir kaynak; 45° açıyla gelen, orta sertlikte doğal gün ışığı motivasyonlu ana ışık.
- **Fill & Negative Fill:** Dolgu ışığı çok az veya yoktur; negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutulur, kontrast korumaya alınır.
- **Rim & Separation:** Arka plandan hafif bir kenar ışığı (rim/kicker) mevcut; kişilerin omuz ve saç hatlarını arka plandan ayırır, derinlik katar.
- **Practical Motivation:** Pencere ışığı ve oda içi lambalar (practical) ışığın nedenini destekler; kamera dışı büyük difüzörle desteklenmiş gün ışığı.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis veya toz parçacıkları; ışık ışınlarının ortamda görünürleştirilmesi, atmosferik derinlik sağlar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#505050` `#303010` `#301010`
- **Shadow Tint:** Koyu siyah-gri, hafif yeşil-kahverengi eğilimli | **Highlight Tint:** Nötral beyaz-gri, çok hafif sıcak tonlama
- **Harmony:** Monokromatik koyu tonlar, sınırlı sıcak-karışık akord
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler koyu tutulmuş, parlak alanlarda ince bir filmic rolloff mevcut, doygunluk düşük.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %4 daha koyulaştırılmış (lift aşağı)
  - *Gamma (Midtones):* Orta tonlarda neredeyse değişim yok (%0)
  - *Gain (Highlights):* Parlak alanlar %3 daha açıklaştırılmış (gain yukarı)
  - *Contrast / S-Curve:* Kontrast aralığı %23 artmış, S-curve daha sertleşmiş
  - *Saturation:* Doygunluk %0.8 oranında çok hafif artış
  - *Halation / Bloom:* Highlight kenar parlaması/halation çok sınırlı, minimum bloom

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Size 2.0m, Spread 60°, Kelvin 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Elevation 30°, Sun Rotation 45°; Volume: Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Lift koyulaştırma, Gain hafif artırma)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `6.2` lux | Source Angle `0.65°` | Temp `4200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.015`
- **Post Process Volume:** EV100 `[-2.0, 1.5]` | Bloom `0.45` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.23) saturate(1.008) brightness(0.96) sepia(0.02)`
- **SVG `feColorMatrix`:** `0.98 0 0 0 0 0 0.98 0 0 0 0 0 0.98 0 0 0 0 0 1.0 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.23) saturate(1.008) brightness(0.96) sepia(0.02)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Gölgeleri koyu tutmak ve dolgu ışığını kısıtlamak, sahneye dramatik ağırlık verir.**
  - *Effect:* İzleyicide gizem ve içe dönüklük hissi oluşturur.
  - *Parameter:* `Fill Light Strength 0.1-0.2, Negative Fill kullanımı`
- **Kenar ışığı (rim) ile nesneyi arka plandan ayırmak derinlik katar.**
  - *Effect:* Sahne daha üç boyutlu ve sinematik görünür.
  - *Parameter:* `Rim Light Power 80W, Size 1.5m, arka tarafta 150° açı`
- **Hacimsel sis (volume) ışık ışınlarını görünür kılar ve atmosfeti zenginleştirir.**
  - *Effect:* Ortam daha fiziksel ve huzur verici ama koyu hissettirir.
  - *Parameter:* `Principled Volume Density 0.01-0.03`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açıklaştırmak (fill light çok güçlü olmak) kontrastı ve dramatiği bozar.
- ⚠️ Parlak alanlarda aşırı bloom/halation eklemek noir hissinin zararına gider.
- ⚠️ Sıcaklık kaymasını artırmak (sepia/amber aşırı) nötral ton bozukluğuna yol açar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
