---
title: "Jupiter Ascending - RAFAEL 2011: Altın Saatli Katedral Koridoru"
description: "Cinematic Mood study: Jupiter Ascending - RAFAEL 2011: Altın Saatli Katedral Koridoru — key/fill 8:1+ yüksek dramatik kontrast (Chiaroscuro), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "9dd32b8f30ab6f9b0879c5ed88095a21"
category: "cinematic_mood"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Jupiter Ascending - RAFAEL 2011: Altın Saatli Katedral Koridoru

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1+ yüksek dramatik kontrast (Chiaroscuro)`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, devasa ve kutsal bir mekanın içinde izleyiciyi küçük hissettirerek hayranlık, gizem ve ruhsal merak duygusu yaratarak derin bir sükûnet ve şefkatli şaşkınlık hissiyatı oluşturur.
- **Emotional Keywords:** `hayranlık`, `gizem`, `sükûnet`, `kutsal`, `devasa ölçek`, `ruhsal merak`
- **Tension & Warmth:** Gölgelerin yoğunluğu ve altın-amber ışığın sıcaklığı, izleyiciyi hem koruyucu bir kucağa sarar hem de bilinmeyen bir varlıkla karşı karşıya bırakarak sessiz bir gerilim ve sıcaklık dengesi yaratır.
- **Atmospheric Reference:** Anime ve epik fantastik filmlerdeki kutsal mekân anlayışına uygun, ışığın materyalle birleştiği, zamanın durduğu bir atmosfer.

## 2. Physical Lighting Setup
- **Key Light:** Merkezden yüksek açıdan gelen, yumuşak ama güçlü bir ana ışık; altın-amber tonunda, cam ve kristal yapılar üzerinden filtrelenmiş, derin gölgeler yaratan yüksek kontrastlı ışık.
- **Fill & Negative Fill:** Kenarlardaki koyu gölgeler negatif dolgu olarak çalışır; orta bölgedeki ışık, gölgeleri tamamen kırmadan hafifçe açar, bu da derinliği korur.
- **Rim & Separation:** Dev sütunların kenarlarında ince bir kenar ışığı (rim) var; bu ışık, sütunları arka plandan ayırarak üç boyutluluk ve devasa ölçek hissi verir.
- **Practical Motivation:** Sahne içindeki dev kristal/cam sütunları ve merkezi yüksek pencere/ışık kaynağı, ışığın doğal bir motivasyonu sağlar; ışık bu yapılar üzerinden filtrelenerek yayılır.
- **Volumetrics & Atmosphere:** Yoğun hacimsel sis ve ışık hüzmesi; ışınlar (god rays) cam sütunlar arasında dolaşarak sahneye mistik bir derinlik katar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#707050` `#505050` `#909070`
- **Shadow Tint:** Koyu kahverengi-siyah, hafif yeşil-gri eğilimli | **Highlight Tint:** Altın-amber, krem beyaz
- **Harmony:** Analogous Warm (altın, krem, koyu kahverengi) ve hafif Complementary (gölgedeki soğuk gri ile parlakta sıcak amber)
- **Grading Notes:** S-curve kontrastı yüksek; gölgeler derin tutulmuş, parlak alanlarda filmic rolloff var; doygunluk orta seviyede, altın tonları vurgulanmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler (#101010) korundu, hafifçe açıldı; detay kaybı olmadan derinlik sağlandı.
  - *Gamma (Midtones):* Orta tonlar (#303030 - #707050) sıcaklaştı, altın-amber bias artırıldı.
  - *Gain (Highlights):* Parlak alanlar (#909070 ve üzeri) hafifçe kırpıldı, highlight rolloff uygulandı.
  - *Contrast / S-Curve:* Yüksek kontrastlı S-curve; gölgeler daha koyu, parlaklar daha parlaklaştı.
  - *Saturation:* Doygunluk hafifçe artırıldı, özellikle altın ve krem tonlarında.
  - *Halation / Bloom:* Highlight kenarlarında hafif bloom/halation eklendi, ışığın cam üzerinden sızma hissi güçlendirildi.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 1500W, Size: 4.0m, Spread: 60°, Color Temperature: 3200K (Blackbody), Position: Merkez-Yukarı 45°
- **World & Volume:** World: Nishita Sky (Sun Elevation: 30°), Principled Volume Density: 0.025, Anisotropy: 0.7, Volume Color: #FFAE4222
- **Compositor:** Glare (Fog Glow, Threshold: 0.8), Lens Distortion (Dispersion: 0.02), Color Balance (Gain: #FFAE42, Lift: #101010)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.12) brightness(0.94) sepia(0.10)`
- **SVG `feColorMatrix`:** `0.35 0.30 0.15 0 0 0.25 0.35 0.20 0 0 0.15 0.20 0.30 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 50% 15%, #FFAE4266 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(8,10,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 50% 20%, #FFAE4245 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.12) brightness(0.94) sepia(0.10)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 15%, #FFAE4266 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 20%, #FFAE4245 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(8,10,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek açıdan gelen ana ışık + cam/kristal filtresi = Derin gölgeler ve ışınlı (god rays) atmosfer**
  - *Effect:* İzleyiciyi kutsal ve gizemli bir mekâna çeker, hayranlık duyar.
  - *Parameter:* `Area Light Size + Principled Volume Density`
- **Kenar ışığı (rim) + negatif dolgu = Devasa ölçek ve üç boyutluluk ayrımı**
  - *Effect:* Sahnenin büyüklüğü ve izleyicinin küçükluğu hissedilir.
  - *Parameter:* `Rim Light Strength + Negative Fill (Shadow Catcher)`
- **Altın-amber sıcaklık bias + yüksek kontrast = Sıcak ama dramatik duygusal ton**
  - *Effect:* Koruyucu sıcaklık ve sessiz gerilim dengesi.
  - *Parameter:* `Blackbody 3200K + AgX High Contrast`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (fill ışığıyla) - bu da mistik derinliği ve chiaroscuro etkisini yok eder.
- ⚠️ Soğuk mavi/teal gölgeler eklemek - sahnenin altın-amber sıcaklığını bozar.
- ⚠️ Parlak alanları aşırı doygunlaştırmak - filmic rolloff kaybolur, ışık plastik görünür.
- ⚠️ Volumetric sis yoğunluğunu düşürmek - ışınlar ve cam sütun üzerinden ışığın sızma hissi zayıflar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
