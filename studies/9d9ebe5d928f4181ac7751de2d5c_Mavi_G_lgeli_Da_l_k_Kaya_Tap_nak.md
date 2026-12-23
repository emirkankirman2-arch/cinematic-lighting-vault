---
title: "Mavi Gölgeli Dağlık Kaya Tapınak Sahnesi"
description: "Volumetric Atmosphere & Fog study: Mavi Gölgeli Dağlık Kaya Tapınak Sahnesi — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "9d9ebe5d928f4181ac7751de2d5c8b63"
category: "volumetric_atmosphere_fog"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [volumetric_atmosphere_fog, lighting, color-grading, blender, unreal-engine, remotion]
---

# Mavi Gölgeli Dağlık Kaya Tapınak Sahnesi

> **Category:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]], [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sessiz, gizemli ve huzur verici bir uyuşukluk; izleyici, kaya duvarlarının gölgelerine sığınıp, uzakta ışığa doğru yürüyen tek figürle birlikte bir keşif duygusu yaşar.
- **Emotional Keywords:** `gizem`, `sessizlik`, `keşif`, `uyuşukluk`, `izolasyon`
- **Tension & Warmth:** Derin mavi-gri gölgeler ve soğuk ışık, izleyicide hafif bir gerilim ve soğukluk hissiyatı yaratırken, orta noktadaki ince ışık şeridi umut ve merak duygusu ekler.
- **Atmospheric Reference:** Fantastik bir anime veya sinematik oyun sahnesinin atmosferini yansıtır; kaya yapıları ve dar köprü, izleyiciyi bir başka dünyaya taşıyan bir hikaye anlatımı hissiyatı verir.

## 2. Physical Lighting Setup
- **Key Light:** Sahnenin sağ üstünden gelen, yumuşak ve geniş bir ana ışık; kaya yüzeylerini hafifçe vurgularken, sol taraftaki duvarları derin gölgelere bırakır. Renk sıcaklığı soğuk mavi-gri tonunda.
- **Fill & Negative Fill:** Sol taraftaki kaya duvarları negatif dolgu olarak çalışır; gölgeleri daha da koyulaştırarak kontrastı artırır. Dolgu ışığı minimumdur, sadece hafif bir ortam ışığı mevcut.
- **Rim & Separation:** Kaya kenarlarında ince bir kenar ışığı (rim light) mevcut; bu, kaya yapılarını arka plandan ayırır ve derinlik hissi oluşturur.
- **Practical Motivation:** Sahne içindeki görünür bir ışık kaynağı yoktur; ışık, dışarıdan gelen doğal bir gün ışığı veya ayışığı motivasyonuyla simüle edilmiştir.
- **Volumetrics & Atmosphere:** Hafif bir sis veya toz hüzmesi mevcut; ışık ışınları kaya yapıları arasında hafifçe görünür, atmosferik derinlik ekler.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#103030` `#305050` `#90D0D0` `#70B0D0` `#509090`
- **Shadow Tint:** Derin mavi-gri (#103030) | **Highlight Tint:** Açık mavi-turkuaz (#90D0D0)
- **Harmony:** Analogous Cool (Mavi-Gri-Turkuaz)
- **Grading Notes:** Ton eğrisi (S-curve) orta kontrastta; gölgeler derin, orta tonlar yumuşak, parlak alanlar sınırlı. Doygunluk düşük, filmic rolloff ile doğal bir görünüm sağlanır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha derinleştirilmiş, lift değeri düşürülmüş
  - *Gamma (Midtones):* Orta tonlar hafifçe koyulaştırılmış, gamma değeri azaltılmış
  - *Gain (Highlights):* Parlak alanlar kısıtlanmış, gain değeri düşürülmüş
  - *Contrast / S-Curve:* S-curve sertliği artırılmış, kontrast yüksek seviyede
  - *Saturation:* Doygunluk düşürülmüş, renkler daha mat ve doğal
  - *Halation / Bloom:* Highlight kenar parlaması (halation) minimum, bloom etkisi yok

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area Light, Power: 150W, Size: 4.0m, Spread: 60°, Color Temperature: 6500K (Cool Daylight)
- **World & Volume:** World: Nishita Sky, Sun Elevation: 15°, Sun Rotation: 45°, Volume: Principled Volume, Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion (küçük), Color Balance (Shadows: #103030, Highlights: #90D0D0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `8.5` lux | Source Angle `2.0°` | Temp `6500 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.025`
- **Post Process Volume:** EV100 `[-0.5, 1.5]` | Bloom `0.3` | Vignette `0.5`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(0.85) brightness(0.92) sepia(0.05)`
- **SVG `feColorMatrix`:** `0.4 0.1 0.1 0 0 0.1 0.5 0.1 0 0 0.1 0.1 0.6 0 0 0 0 0 1 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 75% 25%, #70B0D040 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,48,48,0.65) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 70% 30%, #90D0D030 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(0.85) brightness(0.92) sepia(0.05)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 25%, #70B0D040 0%, transparent 60%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 70% 30%, #90D0D030 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,48,48,0.65) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Derin gölgeler ve sınırlı parlak alanlar, izleyiciyi odak noktasına yönlendirir**
  - *Effect:* Gizem ve izolasyon hissiyatı artar
  - *Parameter:* `Key Light Power ve Size ayarları`
- **Soğuk renk sıcaklığı, sahnenin atmosferik derinliğini artırır**
  - *Effect:* Soğukluk ve sessizlik hissiyatı yaratır
  - *Parameter:* `World Color Temperature (6500K)`
- **Kenar ışığı (rim light), kaya yapılarını arka plandan ayırır**
  - *Effect:* Derinlik ve boyut hissiyatı sağlar
  - *Parameter:* `Rim Light Position ve Strength`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak alanlar, gölgelerin derinliğini bozar ve gizem hissiyatını azaltır
- ⚠️ Sıcak renk tonları, soğuk atmosferi bozar ve sahnenin duygusal tonunu değiştirir
- ⚠️ Yüksek doygunluk, doğal görünümü bozar ve çizgi film gibi bir hisse verir

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
