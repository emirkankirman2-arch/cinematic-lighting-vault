---
title: "Andrea Chlebak Görüşme Sahnesi – Sıcak Odaklı Sessiz Reels Işıklandırma"
description: "Portrait Key / Fill / Rim study: Andrea Chlebak Görüşme Sahnesi – Sıcak Odaklı Sessiz Reels Işıklandırma — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "An_Interview_with_Andrea_Chlebak_COaaxmNgnbw"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# Andrea Chlebak Görüşme Sahnesi – Sıcak Odaklı Sessiz Reels Işıklandırma

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sıcak, yakın ve düşük kontrastlı bir sohbet ortamı; izleyiciye samimi bir odak odası hissiyatı verir.
- **Emotional Keywords:** `samimiyet`, `sıcaklık`, `sakin`, `yakın`, `gizli`
- **Tension & Warmth:** Gölgelerin baskın olması ve parlak alanların kısıtlanması, izleyiciyi sahnede bir izleyici konumuna alır; sıcak amber tonu ise güven ve rahatlama duygusu oluşturur.
- **Atmospheric Reference:** Sessiz bir Reels klibinde, konuşma olmadan da ışık ve renk geçişiyle anlatı kurulan, indie film portresi tarzı bir atmosfer.

## 2. Physical Lighting Setup
- **Key Light:** Sahne sol-önünden gelen, yumuşak ve geniş bir ana ışık; yüzü hafifçe aydınlatır, gölgeler derin kalır.
- **Fill & Negative Fill:** Dolgu ışığı çok az veya yoktur; negatif dolgu (shadow blocker) ile gölgeler koyu tutulur, yüzdeki detaylar kısıtlanır.
- **Rim & Separation:** Arka plandan hafif bir kenar ışığı (rim) algılanır; baş ve omuz çizgileri arka plandan ayrılır, derinlik hissiyatı artırılır.
- **Practical Motivation:** Arka planda görünen yumuşak lamba ve duvar ışığı, ışığın sahne içi bir kaynaktan geldiği izlenimi verir.
- **Volumetrics & Atmosphere:** Düşük hacimsel sis, toz parçacıkları yok; sade ve temiz bir portre ortamı.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#505050` `#303030` `#301010` `#503030`
- **Shadow Tint:** Koyu kırmızı-kahverengi gölge eğilimi | **Highlight Tint:** Altın-amber parlaklık eğilimi
- **Harmony:** Analogous Warm (karanlık kırmızı, kahverengi, amber)
- **Grading Notes:** S-curve kontrast orta seviyede, filmic rolloff hafif, doygunluk %9.3 azaltılmış, sıcaklık artırılmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %14 daha koyulaştırılmış, derinlik artırılmış
  - *Gamma (Midtones):* Orta tonlar %13 daha koyu, sahnede gölge baskısı artmış
  - *Gain (Highlights):* Parlak alanlar %42 daha koyu, highlight kırpılması önlenmiş
  - *Contrast / S-Curve:* Kontrast aralığı %48 daraltılmış, yumuşak S-curve uygulanmış
  - *Saturation:* Doygunluk %9.3 azaltılmış, doğal ve mat görünüm
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafif artırılmış, ışık hüzmesi yumuşak

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 120W, Size 1.2m, Spread 60°, Kelvin 3200K (Blackbody)
- **World & Volume:** World Nishita, Sun Elevation 15°, Sun Rotation 45°, Principled Volume Density 0.002, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1 0.02, Color Balance offset #301010 / gain #FFAE42

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `4300 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.55`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.91) brightness(0.94) sepia(0.10)`
- **SVG `feColorMatrix`:** `0.95 0.02 0.01 0 0 0.02 0.92 0.01 0 0 0.01 0.02 0.88 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 25% 20%, #FFAE4266 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 50%, rgba(16,16,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 75% 25%, #FFAE4240 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.91) brightness(0.94) sepia(0.10)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 25% 20%, #FFAE4266 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 25%, #FFAE4240 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 50%, rgba(16,16,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığı yüzün sol-önünden geniş ve yumuşak tutmak, gölgeleri derin bırakmak**
  - *Effect:* Samimiyet ve gizlilik hissiyatı artar, izleyici sahnede bir gözlemci konumuna düşer
  - *Parameter:* `Area Light Size 1.2m, Power 120W, Spread 60°`
- **Negatif dolgu ile gölgeleri koyu tutmak, orta tonları %13 koyulaştırmak**
  - *Effect:* Düşük parlaklık, sakin ve içe dönük bir duygusal ton oluşturur
  - *Parameter:* `Shadow blocker / Negative Fill, Gamma 0.87`
- **Arka plandan hafif rim ışığı eklemek, baş ve omuz çizgilerini ayırmak**
  - *Effect:* Derinlik hissiyatı artar, portre arka plandan kopar, izleyici odaklanır
  - *Parameter:* `Rim Light, Power 40W, Size 0.6m, Position 160°`
- **Sıcak amber tonlu highlight ve kırmızı-kahverengi gölge tonu kullanmak**
  - *Effect:* Sıcaklık ve güven duygusu, indie film portresi atmosferi
  - *Parameter:* `Color Balance Gain #FFAE42, Offset #301010`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak dolgu ışığı kullanmak (gölgeleri kaldırır, samimiyeti bozar)
- ⚠️ Soğuk mavi/teal tonlama uygulamak (sıcak amber hissiyatını yok eder)
- ⚠️ Yüksek kontrastlı hard clip highlight (parlak alanları kırpar, detay kaybı)
- ⚠️ Aşırı doygunluk (doğal ve mat görünümü bozar)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
