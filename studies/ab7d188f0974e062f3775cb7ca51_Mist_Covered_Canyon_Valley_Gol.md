---
title: "Mist-Covered Canyon Valley – Golden Hour Environmental Lighting"
description: "Natural Daylight & Golden Hour study: Mist-Covered Canyon Valley – Golden Hour Environmental Lighting — key/fill 8:1 yüksek dramatik kontrast; gölgeler koyu ama detay koruyor, parlak alanlar aşırı çıkmıyor., Blender 4.x,"
source_id: "ab7d188f0974e062f3775cb7ca510c59"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Mist-Covered Canyon Valley – Golden Hour Environmental Lighting

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 yüksek dramatik kontrast; gölgeler koyu ama detay koruyor, parlak alanlar aşırı çıkmıyor.`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, izleyiciyi sessiz bir merak ve uyutucu huzur içinde tutar; geniş kanyonun derinliği ve gölgeli kenarları, gizli bir dünyanın eşiğinde durduğunuzu hissettirir.
- **Emotional Keywords:** `merak`, `huzur`, `gizem`, `uygarlık öncesi`, `doğal şahane`
- **Tension & Warmth:** Altın sarımsı ışık sıcaklık verirken, kenarlardaki koyu gölgeler hafif bir kısıtlama ve gizem hissiyatı ekler; izleyici hem rahat hem de keşfetmeye meyilli olur.
- **Atmospheric Reference:** Hayao Miyazaki tarzı animasyon ortamlarının geniş manzaralı huzurunu ve sinematik bir adventure filminin açılış karesinin merak uyandıran atmosferini birleştirir.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, yumuşak ve geniş bir güneş ışığı; kanyon duvarlarının sağ yüzeylerini vurgulayan, altın-amber tonlu, orta sertlikte bir ana ışık.
- **Fill & Negative Fill:** Gölgeli sol kenar ve alt kısımda negatif dolgu (shadow blocker) etkisi var; gölgeler tamamen siyahlaşmıyor ama koyu mavi-gri tonlarda kalıyor, bu da derinliği koruyor.
- **Rim & Separation:** Sağ kenardaki kaya ve ağaçların üst kenarlarında ince bir kenar ışığı (rim) var; bu, ön plan bitkilerini arka plan kanyonlardan ayırarak üç boyutluluk katıyor.
- **Practical Motivation:** Güneş ışığının sisli ortamda kırılması ve kanyon duvarlarından yansıması; görünür bir ışık kaynağı yok ama ışığın yönü ve sıcaklığı güneşe motivasyon veriyor.
- **Volumetrics & Atmosphere:** Kanyon ortasında yoğun sis/bulut hüzmesi; ışık ışınları (god rays) sis içinde görünür, bu da hacimsel atmosfer ve derinlik hissi oluşturuyor.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#D0D0D0` `#707070` `#505050` `#303010` `#101010`
- **Shadow Tint:** Koyu mavi-gri ve yeşil-siyah karışımı (#101010, #303010) | **Highlight Tint:** Altın sarımsı ve krem (#D0D0D0, #707070)
- **Harmony:** Analogous Warm (altın, krem, koyu yeşil-gri) ile hafif Complementary (gölgedeki mavi-gri ile parlakta altın)
- **Grading Notes:** S-curve kontrastı orta-yüksek; gölgeler koyu tutulmuş, parlak alanlarda filmic rolloff var, doygunluk orta seviyede, doğal ve sarmalı bir görünüm.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açılmış, koyu tonlarda detay korundu (#101010 → #303010)
  - *Gamma (Midtones):* Orta tonlar altın-sarıya kaydırılmış, ısıtılmış (#505050 → #707070)
  - *Gain (Highlights):* Parlak alanlarda hafif krem/altın parlaklığı eklendi (#D0D0D0)
  - *Contrast / S-Curve:* Yüksek kontrast S-curve uygulanmış, gölgeler koyu, parlaklar ayrıcalıklı
  - *Saturation:* Doygunluk orta seviyede artırılmış, doğal tonlar korundu
  - *Halation / Bloom:* Parlak kenarlarda hafif halation/bloom var, ışığın sis içinde yayılışını destekliyor

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun Light, Strength: 3.5, Size: 0.15, Spread: 1.2°, Blackbody: 4200K (warm golden)
- **World & Volume:** World: Nishita Sky, Sun Elevation: 25°, Sun Rotation: 45°; Volume: Principled Volume Density: 0.025, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (shadows: cool blue, highlights: warm amber), Vignette

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4200 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.025`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.55` | Vignette `0.45`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.22) saturate(1.12) brightness(0.94) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.30 0.30 0.30 0 0 0.25 0.25 0.25 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)`
- **Vignette:** `radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.55) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.22) saturate(1.12) brightness(0.94) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.55) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Güneş ışığı sisli ortamda kırıldığında hacimsel ışık hüzmesi (god rays) oluşur ve derinlik hissi artar.**
  - *Effect:* İzleyiciye gizemli ve sarmalı bir atmosfer hissi verir, meracı artırır.
  - *Parameter:* `Principled Volume Density ve Anisotropy`
- **Kenar ışığı (rim light) ön plan bitkilerini arka plan kanyonlardan ayırır ve üç boyutluluğu vurgular.**
  - *Effect:* Sahne daha canlı ve katmanlı görünür, izleyici ortamın içinde hissetmeye başlar.
  - *Parameter:* `Rim Light (Area Light, Strength: 1.2, Color: warm white)`
- **Yüksek kontrast S-curve gölgeleri koyu tutarken parlak alanları ayrıcalıklı kılar, dramatik ton aralığı oluşturur.**
  - *Effect:* Duygusal yoğunluk artar, sahne sinematik bir ağırlık kazanır.
  - *Parameter:* `AgX Color Management - Medium High Contrast`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift aşırı) kanyonun gizemini ve derinliğini yok eder.
- ⚠️ Parlak alanlarda kırpma (clipping) yapmak altın ışığın doğal yumuşaklığını bozar.
- ⚠️ Sis yoğunluğunu aşırı artırmak mesafeyi ve detayı gizler, sahne kirliliğe dönüşür.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
