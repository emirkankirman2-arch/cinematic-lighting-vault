---
title: "Floating Archipelago Under Moonlit Teal Skies"
description: "Natural Daylight & Golden Hour study: Floating Archipelago Under Moonlit Teal Skies — key/fill 4:1 orta seviyede kontrast, gölgeler derin ama detay kaybı yok, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "9f288043f2994d71f33f6c178c3cd062"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Floating Archipelago Under Moonlit Teal Skies

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `4:1 orta seviyede kontrast, gölgeler derin ama detay kaybı yok`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, geniş ve sessiz bir hayranlık ile karışık bir merak hissi yaratıyor; floating adaların ağırsızlığı izleyiciyi gerçekten yerinden koparırken, soğuk mavi-yeşil tonları huzur verici bir gizlilik duygusu ekliyor.
- **Emotional Keywords:** `hayranlık`, `merak`, `huzur`, `gizem`, `ağırsızlık`
- **Tension & Warmth:** Gölgelerin derinliği ve parlak bulutların kontrastı, izleyiciyi hem rahatlatıcı bir sıcaklıkta tutarken aynı zamanda bilinmeyen bir coşkuyla gerilmeye hazırlar.
- **Atmospheric Reference:** Anime tarzındaki geniş manzaraların yarattığı hayalî atmosfer, Studio Ghibli ve Makoto Shinkai yapımlarındaki duygusal derinliği anımsatıyor.

## 2. Physical Lighting Setup
- **Key Light:** Yukarıdan gelen, hafifçe soldan gelen geniş ve yumuşak bir ana ışık; bulutların üzerinden filtrelenmiş ışık, sahneye eşit bir ışılama sağlıyor, 6500K sıcaklıkta serin bir gündüz ışığı hissi veriyor.
- **Fill & Negative Fill:** Adaların gölgeli yüzeylerinde hafif bir dolgu ışığı var; negatif dolgu (shadow blocker) kullanımı minimum, gölgeler doğal olarak adaların kendi geometrisi tarafından oluşturuluyor.
- **Rim & Separation:** Adaların kenarlarında ince bir kenar ışığı (rim) var; bu, floating adaları arka planlardan ayırıp derinlik hissi katıyor, özellikle sağdaki büyük kaya formationsunda belirgin.
- **Practical Motivation:** Gökyüzündeki bulutlar ve ışık kaynağı olarak gökyüzü; adaların üzerindeki gölgeler, ışığın gökyüzünden geldiğini ve bulutların ışığı filtrelediğini gösteriyor.
- **Volumetrics & Atmosphere:** Hafif bir hacimsel sis ve atmosferik perspektif var; uzak adalar daha serin ve soluk görünüyor, bu da mesafe hissi oluşturuyor.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#F0F0F0` `#D0F0F0` `#90B0D0` `#B0D0F0` `#103050`
- **Shadow Tint:** Derin teal-mavi gölgeler (#103050) | **Highlight Tint:** Sıcak beyaz-şeftali parlaklıklar (#F0F0F0)
- **Harmony:** Analogous Cool (Mavi-Teal-Yeşil) ile Complementary akcentler
- **Grading Notes:** Yumuşak bir S-curve kontrast, filmic rolloff ile parlak alanlarda ince bir halation var; doygunluk orta seviyede, renkler canlı ama aşırı değil.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha derinleştirildi, #103050 tonlarında koyulaştı
  - *Gamma (Midtones):* Orta tonlar hafifçe açıklandı, #90B0D0 tonlarında parlaklık arttı
  - *Gain (Highlights):* Parlak alanlar daha beyazlaştı, #F0F0F0 tonlarında üst sınıra yaklaşıldı
  - *Contrast / S-Curve:* S-curve sertliği arttı, kontrast yüksek seviyeye çıkarıldı
  - *Saturation:* Doygunluk %15 arttırıldı, özellikle yeşil ve mavi tonlarında
  - *Halation / Bloom:* Highlight kenar parlaması (halation) eklendi, bulutların kenarlarında ince bir parlama var

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 150W, Size: 5.0m, Spread: 60°, Color Temperature: 6500K
- **World & Volume:** World: Nishita Sky, Sun Elevation: 45°, Sun Rotation: 30°, Volume: Principled Volume Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion (k1: 0.05), Color Balance (Gain: #B0D0F0, Offset: #103050)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `12.0` lux | Source Angle `2.0°` | Temp `6500 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.015`
- **Post Process Volume:** EV100 `[-2.0, 3.0]` | Bloom `0.6` | Vignette `0.35`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.15) brightness(1.05) sepia(0.05)`
- **SVG `feColorMatrix`:** `1.1 0 0 0 0 0 1.1 0 0 0 0 0 1.1 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 30% 20%, #FFFFFF80 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,48,80,0.4) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 35% 25%, #FFFFFF40 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.15) brightness(1.05) sepia(0.05)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 30% 20%, #FFFFFF80 0%, transparent 60%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 35% 25%, #FFFFFF40 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,48,80,0.4) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Gökyüzünden gelen geniş ve yumuşak ana ışık, floating adaların gölgelerini doğal ve yumuşak oluşturur**
  - *Effect:* İzleyiciye huzur ve hayranlık hissi verir, sahnede ağırsızlık duygusu artar
  - *Parameter:* `Area Light Size ve Spread parametreleri`
- **Kenar ışığı (rim) adaları arka planlardan ayırır ve derinlik hissi katır**
  - *Effect:* İzleyici sahnede 3 boyutlu bir uzay hissi eder, floating adalar daha gerçekçi görünür
  - *Parameter:* `Rim Light Position ve Energy`
- **Atmosferik sis ve hacimsel ışık hüzmesi, uzak adaların soluk görünmesini sağlar**
  - *Effect:* Mesafe ve genişlik hissi oluşturur, izleyici sahnede kaybolma duygusu yaşar
  - *Parameter:* `Principled Volume Density ve Anisotropy`

### Anti-Patterns to Avoid
- ⚠️ Aşırı keskin gölgeler, floating adaların ağırsızlığını bozar ve sahnede sert bir görünüm yaratır
- ⚠️ Çok fazla sıcak renk tonu, teal-moonlight atmosferini bozar ve sahnede sıcaklık dengesizliği yaratır
- ⚠️ Aşırı doygunluk, anime tarzındaki yumuşak ve huzur verici hissi bozar

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
