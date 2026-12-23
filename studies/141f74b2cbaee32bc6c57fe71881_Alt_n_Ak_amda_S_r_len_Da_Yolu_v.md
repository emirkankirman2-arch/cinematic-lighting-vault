---
title: "Altın Akşamda Sürülen Dağ Yolu ve Efsanevi Kök Ağacı"
description: "Natural Daylight & Golden Hour study: Altın Akşamda Sürülen Dağ Yolu ve Efsanevi Kök Ağacı — key/fill 4:1 dengeli sinematik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "141f74b2cbaee32bc6c57fe7188144ca"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Altın Akşamda Sürülen Dağ Yolu ve Efsanevi Kök Ağacı

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `4:1 dengeli sinematik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sıcak, hayalperest ve huzur verici bir nostalji; izleyiciyi bir efsanenin ortasında, sessiz bir yolculuğun sonuna getiren duygusal bir ışık dilini izler.
- **Emotional Keywords:** `huzur`, `merak`, `nostalji`, `macera`, `sıcaklık`
- **Tension & Warmth:** Gölgeler çok dar ve koyu değil, bu yüzden izleyiciye korku veya gerilim vermez; sıcak altın-tonlu ışık ise güven ve merak duygusu uyandırır.
- **Atmospheric Reference:** Anime ve fantastik ortam tasarımında kullanılan 'altın saat' atmosferi; Hayao Miyazaki tarzı bir doğa ile insanın barış içinde olduğu sahneden ilham alır.

## 2. Physical Lighting Setup
- **Key Light:** Sağ-altdan gelen, düşük açıda, yumuşak ve geniş bir ana ışık; altın-amber renk sıcaklığıyla sahnenin ön planını ve kök ağacının alt kısmını vurgular.
- **Fill & Negative Fill:** Gökyüzünden gelen yayılmış ortam ışığı dolgu olarak çalışır; negatif dolgu yoktur, gölgeler açık ve detaylı tutulmuştur.
- **Rim & Separation:** Kök ağacının sağ kenarları ve sağdaki yüksek ağaçların gövdeleri üzerinde ince bir kenar ışığı (rim) var; bu, nesneleri arka plandan ayırır ve hacim hissi verir.
- **Practical Motivation:** Batışta olan güneşin doğa üzerindeki doğal etkisi; gökyüzündeki pembe ve turuncu bulutlar ışığı yansıtarak ikinci bir pratik ışık kaynağı gibi davranır.
- **Volumetrics & Atmosphere:** Hafif bir hava dumanı (atmospheric haze) var; uzak dağlar ve bulutlar bu sisle birleşerek derinlik ve uzaklık hissi yaratır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#F09090` `#F0B0D0` `#F0D0D0` `#B0B0B0` `#D0D0D0`
- **Shadow Tint:** Koyu pembe-mor ve koyu kırmızı tonlu gölgeler | **Highlight Tint:** Altın-sarı ve pembe tonlu parlak alanlar
- **Harmony:** Analogous Warm ( Pembe-Turuncu-Altın )
- **Grading Notes:** Yumuşak bir S-curve kontrast uygulanmış; parlak alanlarda hafif filmic rolloff var, doygunluk orta seviyede tutulmuş ve pembe-amber geçişleri dominates etmektedir.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açılmış, koyu pembe-mor tonlardan daha açık kırmızı-pembe tonlara geçiş yapmış
  - *Gamma (Midtones):* Orta tonlar sıcaklaşmış, pembe ve altın tonları daha belirginleşmiş
  - *Gain (Highlights):* Parlak alanlar daha parlak ve genişlemiş, gökyüzündeki beyaz-pembe bulutlar daha netleşmiş
  - *Contrast / S-Curve:* Orta seviyede S-curve, gölgeler ve parlaklar arasında yumuşak bir geçiş sağlanmış
  - *Saturation:* Doygunluk hafifçe artırılmış, özellikle pembe ve kırmızı tonlar daha canlılaşmış
  - *Halation / Bloom:* Parlak alanların kenarlarında hafif bir pembe-amber halation/bloom etkisi eklenmiş

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 120W, Size: 4.0m, Spread: 60°, Color Temperature: 3200K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Elevation: 15°, Sun Rotation: 45°, Volume: Principled Volume Density 0.012, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Shadows: #2A1A2A, Highlights: #FFD8B0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.12) saturate(1.18) brightness(1.02) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.95 0.05 0.02 0 0 0.05 0.92 0.03 0 0 0.02 0.04 0.94 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 25%, #FFAE4266 0%, transparent 70%)`
- **Vignette:** `radial-gradient(circle at center, transparent 55%, rgba(12,14,20,0.45) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 70% 20%, #FFAE4240 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.12) saturate(1.18) brightness(1.02) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 25%, #FFAE4266 0%, transparent 70%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 70% 20%, #FFAE4240 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 55%, rgba(12,14,20,0.45) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Düşük açıda gelen sıcak ana ışık + yayılmış gökyüzü dolgusu = huzurlu ve merak uyandıran atmosfer**
  - *Effect:* İzleyiciye güven ve nostalji hissi verir, gerilimi azaltır
  - *Parameter:* `Area Light Position (low angle) + World Nishita Sky`
- **Kenar ışığı (rim) + hacimsel sis = nesne ve arka plan arasındaki derinlik ayrımı**
  - *Effect:* Sahne daha üç boyutlu ve sahnede 'var' olma hissi yaratır
  - *Parameter:* `Rim Light + Principled Volume Density`
- **Pembe-amber analog renk paleti + yumuşak S-curve = hayalperest ve romantik his**
  - *Effect:* Duygusal bağ kurar, izleyiciyi fantastik bir dünyaya çeker
  - *Parameter:* `Color Balance (Shadows/Highlights) + Filmic S-Curve`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri çok koyu ve siyahlaştırmak (sahnenin huzurlu ve hayalperest hissiyatını bozar)
- ⚠️ Soğuk mavi-tonlu dolgu ışığı eklemek (altın saat sıcaklığını bozar)
- ⚠️ Aşırı kontrastlı S-curve uygulamak (detay kaybı ve sert gölgeler oluşur)
- ⚠️ Gökyüzünde aşırı parlak beyaz alanlar bırakmak (pembe-amber tonlu doygunluğu azaltır)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
