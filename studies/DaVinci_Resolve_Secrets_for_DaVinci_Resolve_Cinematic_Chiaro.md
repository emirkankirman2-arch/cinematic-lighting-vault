---
title: "DaVinci Resolve Cinematic Chiaroscuro Look – Dark Interior Portrait Grade"
description: "Portrait Key / Fill / Rim study: DaVinci Resolve Cinematic Chiaroscuro Look – Dark Interior Portrait Grade — key/fill 8:1 veya daha yüksek; gölge ve parlak alan arasındaki büyük luminans farkı yüksek dramatik kontrastı t"
source_id: "DaVinci_Resolve_Secrets_for_a_Cinematic_Look_A_Step-by-Step_Color_Grading_Work_FnBSg6YOFNY"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# DaVinci Resolve Cinematic Chiaroscuro Look – Dark Interior Portrait Grade

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; gölge ve parlak alan arasındaki büyük luminans farkı yüksek dramatik kontrastı tanımlar.`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelerle kaplı bir iç mekanda sessiz bir introspeksiyon ve gizli gerilim hissiyatı yaratıyor; izleyici karakterin duygusal duvarlarının arkasında kalıyor.
- **Emotional Keywords:** `gizlilik`, `melankoli`, `gerginlik`, `sessizlik`, `derinlik`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler izleyicide bir uyarı ve mesafe duygusu oluştururken, neutral sıcaklık duygusal aşırıyı engeller ve sahneyi soğuk, objektif bir gözlem noktasında tutar.
- **Atmospheric Reference:** Noir sinema ve modern psikolojik drama karelerinin gölge odaklı, düşük parlaklıklı estetiğine uygun.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-solalta hafif bir açıyla gelen, yumuşak ama yönlü bir ana ışık; yüzün sadece yarısını aydınlatır, diğer yarısı derin gölgede kalır. Renk sıcaklığı nötr, yaklaşık 5600K.
- **Fill & Negative Fill:** Dolgu ışığı minimum veya yoktur; negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutulur ve kontrast korumaya alınır.
- **Rim & Separation:** Karakterin sağ omuz ve saç kenarında ince bir kenar ışığı (rim/kicker) mevcut; arka plandan ayırma sağlar ve siluet derinliği katkıda bulunur.
- **Practical Motivation:** Pencere ışığı veya oda içi yumuşak bir lamba kaynağı öngörülür; görünür bir praktik ışık kaynağı karede belirgin değil, ışık motivasyonu sahnenin iç mekan mantığıyla desteklenir.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yoğunluğu düşük; ortam temiz ve kireçsiz, gölgelerin keskin kalmasına izin verir.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#101010` `#505050` `#101030` `#301030`
- **Shadow Tint:** Koyu mavi-pembe karışımı, gölgelerde hafif soğuk ve koyu ton | **Highlight Tint:** Nötr gri-beyaz, parlak alanlarda aşırı sıcaklık veya soğukluk yok
- **Harmony:** Monochromatic Dark / Analogous Cool-Neutral
- **Grading Notes:** S-curve kontrastı güçlendirilmiş, gölgeler aşağı çekilmiş, parlaklıklar kısmen basılmış; filmic rolloff ile highlight roll-off yumuşatılmış, doygunluk neredeyse korumalı (% -0.5 değişim).
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %38 daha koyulaştırıldı; siyah tonlar derinleştirildi.
  - *Gamma (Midtones):* Orta tonlar %43 daha koyu; sahnede genel karanlık baskı artırıldı.
  - *Gain (Highlights):* Parlak alanlar %25 daha koyu; highlight kırpılması önlendi, detay korundu.
  - *Contrast / S-Curve:* Kontrast aralığı %8 genişledi; S-curve daha sert, gölge-parlak ayrımı keskinleştirildi.
  - *Saturation:* Doygunluk neredeyse değişmedi (% -0.5), renkler doğal ve kısıtlı tutuldu.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) minimum; parlak alanlarda yumuşak bir parlama yok, keskinlik korundu.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Boyut 1.2m, Spread 60°, Color Temperature 5600K (Blackbody), Shadow Softness 0.3
- **World & Volume:** World: Nishita Sky, Sun elevation 15°, Strength 0.6; Volume: Principled Volume Density 0.02, Anisotropy 0.1
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1 -0.05, Color Balance lift gamma gain ile gölgeleri soğuklatma

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `5400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.995) brightness(0.86) sepia(0.02)`
- **SVG `feColorMatrix`:** `0.45 0.25 0.10 0 0 0.15 0.55 0.20 0 0 0.10 0.20 0.60 0 0 0 0 0 1 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 75% 22%, #50505066 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #50505020 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.995) brightness(0.86) sepia(0.02)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #50505066 0%, transparent 72%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #50505020 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığı yüzün sadece yarısına yönlendir, diğer yarısı gölgede kalsın.**
  - *Effect:* İzleyiciye gizlilik ve duygusal mesafe hissi verir; karakterin iç dünyası sorgulanır.
  - *Parameter:* `Area Light yönü ve boyutu; Shadow Softness düşük tutulur.`
- **Dolgu ışığını minimumda tut, negatif dolgu ile gölgeleri koyulaştır.**
  - *Effect:* Yüksek kontrast, gerginlik ve noir atmosferini artırır.
  - *Parameter:* `Fill Light Strength 0.05 veya kapalı; Negative Fill plane kullanımı.`
- **Kenar ışığı ile karakteri arka planından ayır.**
  - *Effect:* Derinlik algısı ve siluet ayrışı artar; sahnede 3 boyutluluk hissi oluşur.
  - *Parameter:* `Rim Light (Spot) Power 80W, konum arka-kenar, Spread 30°.`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift yükseği) – bu noir kontrastını ve gizlilik hissiyatını bozar.
- ⚠️ Parlak alanlarda aşırı bloom/halation eklemek – keskin gölge estetiğini yumuşatır.
- ⚠️ Doygunluğu artırmak – neutral, kısıtlı renk dilini bozar ve sinematik duygusu azalır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
