---
title: "Golden Hour Balcony Overlooking Ancient Ruins"
description: "Natural Daylight & Golden Hour study: Golden Hour Balcony Overlooking Ancient Ruins — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "b0863bb8e1ccecfa570d7aedbbc18a9e"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Golden Hour Balcony Overlooking Ancient Ruins

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Geceye doğru giden bir günün son sessizliğinde, tarihi bir terasın üzerinden ötesine bakarken izleyiciye huzur ve hafif bir melankoli hissi veren, sıcak ve koyulaşan bir atmosfer.
- **Emotional Keywords:** `nostalgia`, `serenity`, `warmth`, `melancholy`, `timelessness`
- **Tension & Warmth:** Gölgelerin derinleşmesiyle izleyiciye güvenli bir sığınak hissi verilirken, sıcak altın ışığı duygusal sıcaklık ve huzur yaratır.
- **Atmospheric Reference:** Klasik bir anime sahnesinin (örneğin Makoto Shinkai tarzı) veya tarihi bir dramın golden-hour karesinde görülebilecek, zamanın durduğu hissi.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, düşük açıda, yumuşak ama belirgin bir güneş ışığı; altın-amber tonunda, serbest ve serin gölgeler yaratan.
- **Fill & Negative Fill:** Sol taraftaki koyu bitki örtüsü ve teras kenarları negatif dolgu olarak çalışır; gölgeleri daha da derinleştirir, kontrastı artırır.
- **Rim & Separation:** Sağ üstteki yaprakların üzerinden geçen ışık, teras kenarlarını ve balustrade detaylarını ince bir kenar ışığıyla ayırır, derinlik hissini güçlendirir.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı olarak doğal güneş ışığı; ağaç yapraklarının filtrelediği ışık, sahnedeki motivasyonu sağlar.
- **Volumetrics & Atmosphere:** Uzakta hafif bir sis veya atmosferik hüzme var; mesafeye giden yapılar daha serin ve soluk görünür, derinlik hissi artırır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#505030` `#505050` `#707070` `#D0D0D0`
- **Shadow Tint:** Soğuk gri-mavi ve koyu yeşil-gri gölgeler | **Highlight Tint:** Altın-amber ve sarımsı beyaz parlaklıklar
- **Harmony:** Analogous Warm (altın, sarı, koyu yeşil, gri)
- **Grading Notes:** Yumuşak bir S-curve kontrast, filmic rolloff ile gölgelerde detay korunur; parlak alanlarda hafif bir halation/bloom var, doygunluk orta seviyede.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe koyulaştırılmış, detay koruma amaçlı lift azaltılmış
  - *Gamma (Midtones):* Orta tonlar sıcaklaştırılmış, altın tonları vurgulanmış
  - *Gain (Highlights):* Parlak alanlarda hafif bir gain artışı, altın ışık daha belirgin
  - *Contrast / S-Curve:* Orta seviyede S-curve, gölgeler ve beyaz tonlar arasında yumuşak geçiş
  - *Saturation:* Sarı ve altın tonlarında hafif doygunluk artışı, diğer renklerde doğal koruma
  - *Halation / Bloom:* Parlak kenarlarda ince bir halation/bloom efekti, ışığın hafif parlaması

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık gücü: 3.5, boyut: 0.15, Spread: 1.5°, Kelvin: 3200K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun elevation: 15°, Sun rotation: 45°; Principled Volume Density: 0.012, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow) boyutu: 8, Lens Distortion k=0.02, Color Balance lift: #2a2a2a, gain: #f0e0c0

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(1.15) brightness(0.96) sepia(0.08)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.30 0.40 0.30 0 0 0.20 0.25 0.55 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(1.15) brightness(0.96) sepia(0.08)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Düşük açıdaki güneş ışığı, teras kenarlarını ve balustrade detaylarını kenar ışığıyla ayırır**
  - *Effect:* Derinlik ve üç boyutluluk hissini artırır, izleyiciye sahnedeki mekanik varlık hissi verir
  - *Parameter:* `Sun ışık açısı (elevation 15°, rotation 45°)`
- **Koyu bitki örtüsü ve teras kenarları negatif dolgu olarak gölgeleri derinleştirir**
  - *Effect:* Yüksek kontrastla dramatik bir gölge-ışık dengesi yaratır, izleyiciye gizlilik ve sığınak hissi verir
  - *Parameter:* `Shadow blocker objeleri, Light Path ayarları`
- **Uzak yapılar serin ve soluk görünür, atmosferik hüzme mesafe hissi oluşturur**
  - *Effect:* Uzaklık ve zaman hissi verir, izleyiciye huzur ve melankoli duygusu yaşatır
  - *Parameter:* `Principled Volume Density: 0.012, Anisotropy: 0.3`

### Anti-Patterns to Avoid
- ⚠️ Gölgelerin aşırı açık olması, golden-hour sıcaklığının kaybolması
- ⚠️ Parlak alanlarda keskin kırpma (clipping), detay kaybı
- ⚠️ Sahne içi ışık kaynağının görünür olmaması, motivasyonun zayıf olması
- ⚠️ Aşırı doygunluk, doğal film hissinin bozulması

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
