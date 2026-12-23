---
title: "UK Broadcast Ad Masterclass – Chiaroscuro Color Grade & Lighting Deconstruction"
description: "Color Grading & Look-Dev study: UK Broadcast Ad Masterclass – Chiaroscuro Color Grade & Lighting Deconstruction — key/fill 8:1+ yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "How_I_Grade_this_Ad_-_MASTERCLASS_UK_Broadcast_PRO_Colorist_dxL7tclBlnY"
category: "color_grading_lookdev"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [color_grading_lookdev, lighting, color-grading, blender, unreal-engine, remotion]
---

# UK Broadcast Ad Masterclass – Chiaroscuro Color Grade & Lighting Deconstruction

> **Category:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelere batmış, sadece ana nesneye odaklanan koyu bir sıcaklıkla izleyiciyi içe doğru çeker; gizlilik, odak ve dramatik bekinti hissiyatı yaratır.
- **Emotional Keywords:** `gizem`, `dramatik odak`, `sıcak gölge`, `sessik yoğunluk`, `sinematik gizlilik`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler izleyicide bir gerilim yaratırken, odaklanan ışığın kırmızı-amber sıcaklığı duygusal bir sıcaklık ve güven duygusu ekler; karanlık ortam izleyiciyi sahnede tek bir noktaya zorlar.
- **Atmospheric Reference:** Noir film ve modern broadcast reklam gradingi arasında kalır; AgX filmic rolloff ile gölgeler derinleşir, parlak alanlar inceltilir ve sahnede bir 'film grain' hissiyatı oluşur.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-üstten, kamera eksenine yaklaşık 45° açıyla gelen, yumuşak ama yönlü bir ana ışık; 3200K tungsten sıcaklığı, nesnenin yüzünü ve elini vurgular, gölgeler keskin kalır.
- **Fill & Negative Fill:** Dolgu ışığı minimum veya yoktur; negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutulur, kontrast 8:1 veya üzeri seviyede tutulur.
- **Rim & Separation:** Arka kenardan hafif bir kenar ışığı (rim/kicker) uygulanır; subjektonun omuz ve saç hatası arka plandan ayrılarak derinlik hissi yaratılır.
- **Practical Motivation:** Masa üzerindeki masa lambası ve arka plandaki noş ışıklar (practical lights) ışığın motivasyonunu sağlar; bu kaynaklar sahnedeki sıcak tonları doğrular.
- **Volumetrics & Atmosphere:** Az miktarda hacimsel sis veya toz partikülü; ışık hüzmesi sadece ana ışığın etki ettiği alanda görünür, gölgeler temiz kalır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#101030` `#301010` `#303050`
- **Shadow Tint:** Derin siyah-mavi ve koyu kırmızı eğilimi (#101030, #301010) | **Highlight Tint:** Sıcak amber-turuncu (#FFAE42 tonlarında)
- **Harmony:** Complementary Teal-Orange (gölgelerde soğuk mavi-siyah, parlaklarda sıcak amber)
- **Grading Notes:** S-curve kontrast artırılmış; filmic rolloff ile beyazlar inceltilmiş, gölgeler koyu tutulmuş; doygunluk %16.5 azaltılmış, sıcaklık (R-B) %18 artırılmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler (Lift) neredeyse değişmemiş (shadow_luma_delta: 0.0), derin siyahlar korunmuştur.
  - *Gamma (Midtones):* Orta tonlar (Gamma) hafif açıklaşmış (midtone_luma_delta: +2.0), subjekte daha fazla detay kazandırılmıştır.
  - *Gain (Highlights):* Parlak alanlar (Gain) koyulaştırılmış (highlight_luma_delta: -14.0), highlight kırpılması önlenmiş, filmic hissi kazandırılmıştır.
  - *Contrast / S-Curve:* Kontrast aralığı hafif daralmış (contrast_range_delta: -3.0), S-curve orta tonlarda yumuşatılmış, gölgeler ve beyazlar daha keskin ayrılmıştır.
  - *Saturation:* Doygunluk %16.5 azaltılmış (saturation_delta_pct: -16.5), renkler daha doğal ve mat bir görünüm kazanmıştır.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) inceltilmiş, parlak alanlarda hafif bir parlama kalmıştır.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Look-Dev Area Key, Power 185W, Size 1.8m, Spread 68°, Blackbody 5200K + AgX Punchy S-Curve
- **World & Volume:** World: Nishita Sky (sun elevation: -10°), Volume: Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow, threshold 0.8), Lens Distortion (dispersion 0.02), Color Balance (lift: #0A0A12, gamma: #1A1A1A, gain: #2A1A0A)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `14.0` lux | Source Angle `1.2°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.835) brightness(0.96) sepia(0.08)`
- **SVG `feColorMatrix`:** `0.95 0.02 0.01 0 0 0.02 0.92 0.03 0 0 0.01 0.03 0.88 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.835) brightness(0.96) sepia(0.08)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığı sağdan-üstten 45° açıyla yönlendir ve dolguyu minimum tut.**
  - *Effect:* Yüksek kontrast ve derin gölgeler izleyicide gizem ve odak hissiyatı yaratır.
  - *Parameter:* `Area Light Location: X: 2.5, Y: -2.5, Z: 2.5; Rotation: 45°`
- **Negatif dolgu kullanarak gölgeleri koyu tut, kontrastı 8:1 seviyesinde koru.**
  - *Effect:* Gölgelerin derinliği izleyiciyi sahnede tek bir noktaya zorlar, duygusal yoğunluk artar.
  - *Parameter:* `Shadow Blocker / Negative Fill Plane placed opposite key light`
- **Arka kenardan hafif rim ışığı ekle, subjekte arka plandan ayrım sağla.**
  - *Effect:* Derinlik hissi ve sinematik ayrım, izleyicinin subjekte odaklanmasını kolaylaştırır.
  - *Parameter:* `Rim Light: Power 60W, Size 0.8m, Color: #FFAE42, Position behind subject`
- **Sıcak amber tonlu practical ışık kaynağı ekle, renk sıcaklığını 3200K'ye sabitle.**
  - *Effect:* Sıcaklık izleyicide güven ve duygusal bağ hissi yaratır, karanlık ortamı yumuşatır.
  - *Parameter:* `Point Light (Practical): Power 100W, Color Temperature 3200K`
- **AgX filmic rolloff uygula, beyazları incelt, gölgeleri koru.**
  - *Effect:* Film benzeri ton geçişi, sahnede sinematik bir kalite ve doku hissiyatı yaratır.
  - *Parameter:* `Color Management: View Transform: AgX, Look: Medium High Contrast`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açıklaştırmak (lift artırmak), kontrastı ve gizemi bozar.
- ⚠️ Parlak alanları kırpmak (clip), highlight detayını kaybetmek ve video görünümü yaratmak.
- ⚠️ Doygunluğu aşırı artırmak, renkleri plastik ve doğalsız kılar.
- ⚠️ Soğuk mavi tonları gölgelerde dominan yapmak, sıcaklık hissiyatını ortadan kaldırır.
- ⚠️ Çok fazla dolgu ışığı kullanmak, chiaroscuro etkisini ve dramatik gölgeleri yok eder.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
