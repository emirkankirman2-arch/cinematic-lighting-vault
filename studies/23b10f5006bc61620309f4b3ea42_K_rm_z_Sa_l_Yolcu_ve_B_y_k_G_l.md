---
title: "Kırmızı Saçlı Yolcu ve Büyük Gölge - Dağ Arası Alan"
description: "Cinematic Mood study: Kırmızı Saçlı Yolcu ve Büyük Gölge - Dağ Arası Alan — key/fill 4:1 dengeli sinematik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "23b10f5006bc61620309f4b3ea42f77e"
category: "cinematic_mood"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Kırmızı Saçlı Yolcu ve Büyük Gölge - Dağ Arası Alan

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `4:1 dengeli sinematik kontrast`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, izleyiciyi büyük bir gizem ve sessiz merak içinde bırakır; kırmızı saçlı karakterin sıcaklığı, soğuk gölgelerle karşılaştığında izole edilmiş ama umutlu bir duygular yaratır.
- **Emotional Keywords:** `merak`, `izolasyon`, `umut`, `büyüklik`, `sessizlik`
- **Tension & Warmth:** Gölge ve ışık dengesi, karakteri sahnede tek başına bırakarak izleyicide hafif bir gerilim ve merak uyandırır; kırmızı saç ve sarı ot ise sıcak bir nokta oluşturur.
- **Atmospheric Reference:** Anime ve fantastik filmlerdeki 'yolculuğun başlangıcı' sahnesine benzer; geniş manzara ve tek karakter kompozisyonu, izleyiciyi hikayenin içine çeker.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, yumuşak ve geniş bir ana ışık; karakterin kırmızı saçını ve omuzlarını vurgular, ışık rengi sıcak beyaz/altın tonunda.
- **Fill & Negative Fill:** Sol tarafta negatif dolgu (shadow blocker) kullanılmış, gölgeler derinleştirilmiş; karakterin sağ tarafı daha açık, sol tarafı gölgede kalmıştır.
- **Rim & Separation:** Karakterin sağ omuz ve saç kenarında ince bir kenar ışığı (rim light) var; bu, karakteri arka planın gölgelerinden ayırır ve derinlik sağlar.
- **Practical Motivation:** Dağ arası açık bir alanda güneş ışığı; bulutların arkasından filtrelenmiş ışık, doğal bir motivasyon sağlar.
- **Volumetrics & Atmosphere:** Hafif bir atmosferik sis var; uzak dağlar ve bulutlar hafifçe duman gibi görünür, ışığın hüzmesi yumuşaktır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#307050` `#909090` `#309050` `#F0F070` `#F0F0F0`
- **Shadow Tint:** Soğuk gri-mavi gölgeler | **Highlight Tint:** Sarı-altın parlak alanlar
- **Harmony:** Complementary (Kırmızı-Yeşil) ve Analogous (Yeşil-Sarı)
- **Grading Notes:** S-curve kontrast orta seviyede, filmic rolloff var; doygunluk orta-yüksek, kırmızı saç ve sarı ot öne çıkar.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha derinleştirilmiş, sol tarafın gölgeleri koyulaştırılmış
  - *Gamma (Midtones):* Orta tonlar biraz açıklaştırılmış, karakter ve ot detayları daha belirgin
  - *Gain (Highlights):* Parlak alanlar (bulutlar, sarı ot) daha parlak ve canlı hale getirilmiş
  - *Contrast / S-Curve:* Orta seviyede S-curve, gölgeler ve parlak alanlar arasında dengeli geçiş
  - *Saturation:* Yeşil ve sarı tonların doygunluğu artırılmış, kırmızı saç daha belirgin
  - *Halation / Bloom:* Hafif bir bloom/halation efekti var, özellikle sarı ot ve bulut kenarlarında

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Strength: 150W, Size: 4.0m, Spread: 60°, Kelvin: 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Elevation: 35°, Sun Rotation: 45°; Volume: Principled Volume Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion (kırpık: 0.02), Color Balance (Shadows: #307050, Highlights: #F0F070)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `5600 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.15) saturate(1.2) brightness(0.98) sepia(0.05)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 25%, #F0F07066 0%, transparent 70%)`
- **Vignette:** `radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.45) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #F0F07040 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.15) saturate(1.2) brightness(0.98) sepia(0.05)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 25%, #F0F07066 0%, transparent 70%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #F0F07040 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.45) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yumuşak ana ışık + negatif dolgu = karakter izolasyonu ve derinlik**
  - *Effect:* İzleyici karakterin yalnızlığını ve merakını hissetür
  - *Parameter:* `Area Light Size + Negative Fill (Shadow Catcher)`
- **Kenar ışığı (rim light) = karakterin arka plandan ayrılması**
  - *Effect:* Karakter sahnede öne çıkar, odak noktası olur
  - *Parameter:* `Rim Light (Area Light, Strength: 50W)`
- **Sıcak parlak alanlar + soğuk gölgeler = duygusal kontrast**
  - *Effect:* Umut ve gizem duygusu bir arada yaşanır
  - *Parameter:* `Color Balance (Shadows: Cool, Highlights: Warm)`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak gölgeler (sahnenin gizemini ve derinliğini bozar)
- ⚠️ Karakterin tamamen ortalanmış olması (kompozisyonun dinamikliğini azaltır)
- ⚠️ Aşırı doygunluk (doğal hissi kaybolur, çizgi film görünümü olur)
- ⚠️ Kenar ışığının eksik olması (karakter arka plana karışır)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
