---
title: "DaVinci Resolve Contrast Curve Foundation – Black Point, Knee, Shoulder, White Point Look-Dev"
description: "Color Grading & Look-Dev study: DaVinci Resolve Contrast Curve Foundation – Black Point, Knee, Shoulder, White Point Look-Dev — key/fill 8:1+ yüksek dramatik kontrast (telemetride High Contrast / Chiaroscuro olarak belir"
source_id: "Building_Looks_Part_1_RnSQq3OCNjY"
category: "color_grading_lookdev"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [color_grading_lookdev, lighting, color-grading, blender, unreal-engine, remotion]
---

# DaVinci Resolve Contrast Curve Foundation – Black Point, Knee, Shoulder, White Point Look-Dev

> **Category:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast (telemetride High Contrast / Chiaroscuro olarak belirtilmiştir)`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, koyu arayüz ve derin gölgelerle izleyiciyi odaklı, ciddi ve teknik bir post-production ortamına çeker; kontrast eğrisi üzerindeki ince ayarlar görsel disiplin ve estetik kontrol hissiyatı yaratır.
- **Emotional Keywords:** `discipline`, `control`, `cinematic`, `technical`, `focused`
- **Tension & Warmth:** Yüksek kontrastlı koyu gölgeler ve nötr renk dengesi, izleyicide sakin ama yoğun bir odaklanma yarar; sıcaklık çok düşük olduğu için duygusal ısı yerine görsel keskinlik öne çıkar.
- **Atmospheric Reference:** DaVinci Resolve arayüzü içinde sunulan bu look-dev süreci, sinematik bir görsel imzanın (look) nasıl kurulduğunu gösterir; koyu tonlar ve kontrast eğrisi üzerindeki hassas ayarlar, film sahnesinin duygusal tonunu belirleyen altyapıyı oluşturur.

## 2. Physical Lighting Setup
- **Key Light:** Arayüz ekranı içindeki örnek karelerde (timeline viewer) mevcut olan sahne ışığı, kareye bağlı olarak değişir; genel olarak koyu gölgeli, yüksek kontrastlı bir ışıklandırma dili kullanılır.
- **Fill & Negative Fill:** Transkriptte 'print black' kavramıyla gölgelerin sıfırın üzerinde tutulması, negatif dolgu mantığıyla gölge detayının korunmasını amaçlar; dolgu ışığı yerine gölge kısıtlaması öne çıkar.
- **Rim & Separation:** Örnek karelerde kenar ışığı (rim) belirgin bir ayrım sağlayabilir, ancak ana odak kontrast eğrisi üzerinden gölge-parlak ayrımıdır.
- **Practical Motivation:** DaVinci Resolve timeline viewer'ındaki örnek kareler, kamera renk uzayından display renk uzayına yapılan teknik mapleme sonrası görsel karakter kazanmayı hedefler.
- **Volumetrics & Atmosphere:** Arayüz ekranında hacimsel sis veya atmosferik hüzme yok; sadece 2D görsel kareler ve histogramlar mevcut.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#101030` `#303030` `#503030` `#301010`
- **Shadow Tint:** Derin siyah-koyu gri tonlama, gölgelerde hafif kırmızı-kahverengi eğilim (#301010, #503030) | **Highlight Tint:** Nötr-beyaz, parlak alanlar çok sınırlı (%0.4 highlight)
- **Harmony:** Monochromatic Dark / Neutral Warm-Shadow
- **Grading Notes:** Kontrast eğrisi (S-curve) üzerinden black point, knee, shoulder ve white point ayarları yapılır; doygunluk %31.3 azaltılır, kontrast aralığı %38 daralır, parlaklık genel olarak koyulaştırılır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %9.0 daha koyulaştırılır (shadow_luma_delta: -9.0)
  - *Gamma (Midtones):* Orta tonlar %18.0 daha koyulaştırılır (midtone_luma_delta: -18.0)
  - *Gain (Highlights):* Parlak alanlar %10.0 daha koyulaştırılır (highlight_luma_delta: -10.0)
  - *Contrast / S-Curve:* Kontrast aralığı %38 daralır; black point sıfırın üzerinde tutularak clipping önlenir, S-curve yumuşak bir container oluşturur
  - *Saturation:* Doygunluk %31.3 azalır (daha mat, filmik görünüm)
  - *Halation / Bloom:* Belirtilmemiş / arayüz ekranında highlight kenar parlaması yok

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Look-Dev Area Key, Power 185W, Size 1.8m, Spread 68°, Blackbody 5200K + AgX Punchy S-Curve
- **World & Volume:** World: Nishita Sky, Density: 0.0, Volume: Principled Volume Density 0.0 (sahne içi sis yok)
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Lift/Gamma/Gain), S-Curve over Contrast

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.69) brightness(0.90) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.30 0.30 0.30 0 0 0.25 0.25 0.25 0 0 0 0 0 1.0 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 20% 20%, #50303033 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.75) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 15% 15%, #30303022 0%, transparent 35%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.69) brightness(0.90) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 20% 20%, #50303033 0%, transparent 60%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 15% 15%, #30303022 0%, transparent 35%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.75) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Black point sıfırın üzerinde tutulursa gölge clippingi önlenir ve görsel derinlik korunur.**
  - *Effect:* İzleyiciye koyu ama detaylı bir gölge texture'ı sunar, sarmal bir atmosfer yaratır.
  - *Parameter:* `Color Balance > Offset (Lift) değeri 0.02-0.05 arası`
- **Knee ve shoulder noktaları kontrast eğrisinin alt ve üst ucunda ayarlanarak ton aralığı sıkıştırılır.**
  - *Effect:* Görsel imza (look) bütün karelerde tutarlı olur, sinematik bütünlük sağlanır.
  - *Parameter:* `RGB Curves > S-curve control points`
- **Doygunluk %30 civarında azaltıldığında mat, filmik görünüm kazanılır.**
  - *Effect:* Aşırı canlılık ortadan kalkar, ciddi ve estetik bir ton oluşur.
  - *Parameter:* `Hue/Saturation > Saturation: 0.69`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri tam sıfıra (zero black) indirmek clipping ve izleyiciyi kareden koparmaya neden olur.
- ⚠️ Tek clip üzerinden look yapmak yerine timeline seviyesinde bütün kareleri etkileyen bir contrast curve oluşturulmalıdır.
- ⚠️ Arayüz panelinin koyu gri renklerini (#101010, #303030) sahne ışığı olarak yorumlamak yanlıştır; sadece orta izleme penceresindeki gerçek kareler analiz edilmelidir.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
