---
title: "Altın Saat Kaya Sahili - Sıcak Chiaroscuro Manzarası"
description: "Natural Daylight & Golden Hour study: Altın Saat Kaya Sahili - Sıcak Chiaroscuro Manzarası — key/fill 8:1+ yüksek dramatik kontrast (chiaroscuro), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "cf05dc1f9fe540773fe48436202cf2a2"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Altın Saat Kaya Sahili - Sıcak Chiaroscuro Manzarası

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1+ yüksek dramatik kontrast (chiaroscuro)`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, altın saatin yumuşak ama geniş ışığında izleyiciye huzur verici bir genişlik ve nostaljik sıcaklık hissi verir; kaya duvarlarının gölgeleri ise gizem ve zamanın geçişini anımsatır.
- **Emotional Keywords:** `huzur`, `nostalji`, `gizem`, `genişlik`, `sıcaklık`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (chiaroscuro) izleyiciyi sahnede derinlikle bağlar, sıcak amber-tonlu ışık ise güven ve rahatlama duygusu oluşturur.
- **Atmospheric Reference:** Hayao Miyazaki tarzı animasyon manzaralarının huzur verici ve hayalperest atmosferini anımsatan, filmik bir golden-hour hissiyatı.

## 2. Physical Lighting Setup
- **Key Light:** Sağ-üstten gelen, geniş ve yumuşak güneş ışığı; kaya duvarlarının sağ yüzeylerini vurgulayan, yaklaşık 45-60 derece açıda, 3200-3500K sıcaklıkta altın-amber tonlu ana ışık.
- **Fill & Negative Fill:** Gölgelerde minimum dolgu ışığı; kaya deliklerinin iç kısmı ve denizin gölgeli kısımlarında negatif dolgu (shadow blocker) etkisiyle derin karanlık korunmuştur.
- **Rim & Separation:** Kaya kenarları ve bulutların alt kenarlarında hafif kenar ışığı (rim) mevcut; bu, kaya duvarlarını arka plan gökyüzünden ayırarak üç boyutluluk sağlar.
- **Practical Motivation:** Doğal güneş ışığı (altın saat), deniz yüzeyinden yansıyan ışık ve kaya yüzeylerinin kendi renkleriyle ışığın motivasyonu desteklenmiştir.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis ve atmosferik duman; uzakta bulunan kaya adalarının hafifçe soluklaşması, derinlik ve mesafe hissi yaratır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#90B0D0` `#F07050` `#F0F0F0` `#D0D0F0` `#F07070`
- **Shadow Tint:** Soğuk mavi-gri gölgeler (#405060 tonlarında) | **Highlight Tint:** Sıcak altın-amber ve pembe-tonlu parlaklar (#F07050, #F0F0F0)
- **Harmony:** Complementary Mavi-Turuncu (Teal-Orange) ve Analogous Warm (sıcak analog)
- **Grading Notes:** Yumuşak S-curve kontrast, filmic rolloff ile parlak alanlarda ince bir amber halation; orta tonlarda doygunluk koruma, gölgelerde hafif mavi tint.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açılmış, kaya deliklerinin iç kısmı daha okunabilir hale getirilmiş
  - *Gamma (Midtones):* Orta tonlar sıcaklaştırılmış, kaya kırmızı-pembe tonları vurgulanmış
  - *Gain (Highlights):* Parlak alanlarda ince bir amber halation eklenmiş, deniz yüzeyindeki yansımalar güçlendirilmiş
  - *Contrast / S-Curve:* Yumuşak ama belirgin S-curve; gölgeler derin, parlaklar kırpılmamış
  - *Saturation:* Kaya ve kum alanlarında doygunluk artırılmış, gökyüzünde hafif doygunluk azaltma
  - *Halation / Bloom:* Güneş ışığının kaya kenarlarında ince bir pembe-amber halation parlaması eklenmiş

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık kaynağı, Strength: 3.5, Size: 0.15 (difüz), Spread: 15°, Blackbody: 3400K, Position: sağ-üst 45°
- **World & Volume:** World: Nishita Sky, Sun direction eşleşmeli; Principled Volume Density: 0.012, Anisotropy: 0.3, Height: 2000m
- **Compositor:** Glare (Fog Glow, threshold 0.85), Lens Distortion (dispersion 0.02), Color Balance (gölgelere mavi, parlaklara amber)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `3400 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.015`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.45` | Vignette `0.35`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.22) saturate(1.18) brightness(0.98) sepia(0.06) hue-rotate(-2deg)`
- **SVG `feColorMatrix`:** `1.15 0 0 0 0.02 0 1.05 0 0 -0.01 0 0 0.92 0 0.03 0 0 0 1.05 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 55%, rgba(10,12,20,0.52) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 70% 25%, #FFAE4240 0%, transparent 42%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.22) saturate(1.18) brightness(0.98) sepia(0.06) hue-rotate(-2deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 70% 25%, #FFAE4240 0%, transparent 42%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 55%, rgba(10,12,20,0.52) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Altın saatte 45-60° açıda gelen geniş ana ışık, yüzey dokularını vurgularken uzun gölgeler oluşturur.**
  - *Effect:* İzleyiciye zamanın geçişi ve huzur verici genişlik hissi verir.
  - *Parameter:* `Sun Size 0.15, Strength 3.5, Blackbody 3400K`
- **Gölgelerde negatif dolgu kullanımı, kaya duvarlarının derinliğini ve hacmini korur.**
  - *Effect:* Gizem ve dramatik kontrast izleyiciyi sahnede tutar.
  - *Parameter:* `Shadow Ray Depth, Light Paths ayarları`
- **Kenar ışığı (rim) kaya sınırlarını gökyüzünden ayırır ve üç boyutluluk sağlar.**
  - *Effect:* Derinlik algısı artar, saha daha canlı ve immersive hissedilir.
  - *Parameter:* `Rim Light Area, Strength 1.2, Cool temperature`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift aşırı) kaya duvarlarının hacmini ve dramatik kontrastını bozar.
- ⚠️ Parlak alanlarda kırpma (clipping) yapmak deniz yansımalarının detayını kaybeder.
- ⚠️ Sıcaklık aşırı artırıldığında saha doğallığını yitirir, plastik görünür.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
