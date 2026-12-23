---
title: "Ancient Snow-Covered Ruins – Chiaroscuro Landscape"
description: "Chiaroscuro & Noir study: Ancient Snow-Covered Ruins – Chiaroscuro Landscape — key/fill 8:1 veya daha yüksek; yüksek kontrastlı chiaroscuro yapısı., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "ab1f0c114867e13898ed0eddb1006a4e"
category: "chiaroscuro_noir"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [chiaroscuro_noir, lighting, color-grading, blender, unreal-engine, remotion]
---

# Ancient Snow-Covered Ruins – Chiaroscuro Landscape

> **Category:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 veya daha yüksek; yüksek kontrastlı chiaroscuro yapısı.`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, sessiz ve soğuk bir anımsanma hissiyatı verir; izleyici, zamanın izlerini taşıyan yıkıntıların içinde yalnız ve küçük hissetmekle, aynı zamanda ışığın kuyularına doğru uzanmasıyla umut ve merak duyar.
- **Emotional Keywords:** `yalnızlık`, `merak`, `sessizlik`, `zamanın izi`, `umut`
- **Tension & Warmth:** Derin mavi gölgeler ve parlak beyaz-sarı ışık arasındaki yüksek kontrast, izleyicide hem soğukluk hissiyatını hem de ışığın ısıtma potansiyelini tetikler; gölgeler gizlilik ve gizem yaratırken, ışık alanları güvenlik ve keşif duygusu verir.
- **Atmospheric Reference:** Işık yönü, kontrast oranı ve renk sıcaklığıyla sahnenin ruh hali desteklenir.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, yüksek açıda (yaklaşık 45-55 derece) ve hafifçe sağdan gelen, sert ama kenarlarında yumuşak bir ışık; renk sıcaklığı yaklaşık 5600-6000K (gün ışığı beyazı) ve sarımsı bir tonla.
- **Fill & Negative Fill:** Dolgu ışığı minimum; gölgeler koyu mavi tonlarda kalır, negatif dolgu (shadow blocker) etkisiyle gölgelerin derinliği korunur ve sahnede karanlık alanlar belirginleşir.
- **Rim & Separation:** Yıkıntıların kenarları ve karakterlerin omuzları üzerinde ince bir kenar ışığı (rim light) mevcut; bu, nesneleri arka plandan ayırır ve üç boyutlu hissi verir.
- **Practical Motivation:** Güneş ışığı, dağların arkasından veya yüksek bir açıdan sızan doğal ışık kaynağı olarak motivasyon sağlar; sahnede görünür bir ışık kaynağı yok ama ışığın yönü ve karakteri güneş ışığını taklit eder.
- **Volumetrics & Atmosphere:** Hafif bir sis veya ortam hüzmesi mevcut; dağların arka planında hafif bir toz/sis etkisiyle derinlik ve mesafe hissi artırılır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#F0F0F0` `#B0D0D0` `#90B0D0` `#90B0B0` `#305070`
- **Shadow Tint:** Derin mavi-gri (#305070 ve daha koyu tonlar) | **Highlight Tint:** Sarımsı beyaz (#F0F0F0 ve #B0D0D0)
- **Harmony:** Analogous Cool (Mavi-Turkuaz-Beyaz) ile Complementary akcent (Kırmızı-Turkuaz karakter giysisi)
- **Grading Notes:** S-curve kontrastı orta-seviyede; gölgeler koyu tutulurken parlak alanlarda ince bir filmic rolloff mevcut; doygunluk orta düzeyde, karakterin kırmızı giysi dışında genel palet susturulmuş.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler (Lift) daha koyu ve mavi tonlara kaydırılmış; derinlik ve gizem artırılmış.
  - *Gamma (Midtones):* Orta tonlar (Gamma) hafifçe koyulaştırılmış; sahnede daha fazla derinlik ve katman hissi yaratılmış.
  - *Gain (Highlights):* Parlak alanlar (Gain) beyaz-sarı tonlarda artırılmış; ışığın etkisi vurgulanmış.
  - *Contrast / S-Curve:* Yüksek kontrastlı S-curve uygulanmış; gölgeler ve parlak alanlar arasındaki ayrım netleştirilmiş.
  - *Saturation:* Genel doygunluk düşük tutulmuş; sadece karakterin kırmızı giysi ve bazı ışık noktaları vurgulanmış.
  - *Halation / Bloom:* Parlak alanların kenarlarında ince bir halation/bloom etkisi mevcut; ışığın sızma hissi yaratılmış.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Sun ışık kaynağı; Strength: 3.5, Size: 0.1, Spread: 15 derece, Color Temperature: 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky (Sun Direction: 45 derece, Sun Size: 0.1), Volume: Principled Volume (Density: 0.005, Anisotropy: 0.3)
- **Compositor:** Glare (Fog Glow, Threshold: 0.8), Lens Distortion (Dispersion: 0.02), Color Balance (Shadows: mavi, Highlights: sarımsı beyaz)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `5600 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.015`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.45` | Vignette `0.5`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(0.95) brightness(0.98) sepia(0.05)`
- **SVG `feColorMatrix`:** `1.0 0.0 0.0 0.0 0.0 0.0 1.0 0.0 0.0 0.0 0.0 0.0 1.0 0.0 0.0 0.0 0.0 0.0 1.0 0.0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)`
- **Vignette:** `radial-gradient(circle at center, transparent 55%, rgba(8,12,20,0.65) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 70% 25%, #FFAE4240 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(0.95) brightness(0.98) sepia(0.05)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 70% 25%, #FFAE4240 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 55%, rgba(8,12,20,0.65) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek açıdan gelen sert ana ışık + koyu gölgeler = Chiaroscuro etkisi ve derinlik**
  - *Effect:* İzleyicide gizem, yalnızlık ve keşif duygusu yaratır
  - *Parameter:* `Sun Strength 3.5, Size 0.1, Spread 15°`
- **Mavi gölgeler + sarımsı beyaz parlaklar = Soğuk-sıcak kontrast**
  - *Effect:* Sahne hem soğuk hem de sıcak hissettirir; duygusal denge sağlar
  - *Parameter:* `Color Balance: Shadows mavi, Highlights sarımsı beyaz`
- **Kenar ışığı (rim light) = Nesne ve arka plan ayrımı**
  - *Effect:* Karakter ve yapılar üç boyutlu görünür, sahnede ayrım netleşir
  - *Parameter:* `Rim Light: Area Light, Strength 1.5, Position: kenar yönünde`

### Anti-Patterns to Avoid
- ⚠️ Gölgelerin çok fazla açık olması (chiaroscuro etkisinin kaybolması)
- ⚠️ Tüm alanlarda eşit ışık dağılımı (düz ve cansız görünüm)
- ⚠️ Aşırı doygunluk (doğal ve sakin atmosferin bozulması)
- ⚠️ Işık kaynağının yönünün belirsiz olması (sahnede motivasyon eksikliği)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
