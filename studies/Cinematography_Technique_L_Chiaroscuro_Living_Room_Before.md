---
title: "Chiaroscuro Living Room – Before/After Grade & Lighting Breakdown"
description: "Chiaroscuro & Noir study: Chiaroscuro Living Room – Before/After Grade & Lighting Breakdown — key/fill 8:1+ yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Cinematography_Technique_-_Looking_for_Easy_Wins_Part_3_-Q9zUTlH7O8"
category: "chiaroscuro_noir"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [chiaroscuro_noir, lighting, color-grading, blender, unreal-engine, remotion]
---

# Chiaroscuro Living Room – Before/After Grade & Lighting Breakdown

> **Category:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelere kaplı bir oturma odasında sessiz bir gerilim ve içe dönük huzur hissiyatı yaratıyor; izleyici, ışığın sadece belirli noktaları vurduğu bir sinema karesinin içindeyken, dış dünyadan kopuk bir güvenlik ve gizlilik duygusu yaşar.
- **Emotional Keywords:** `gizlilik`, `gerginlik`, `içe dönüklük`, `sinematik`, `gölgeli huzur`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (74.2% gölge piksel oranı) izleyicide bir uyarı ve gizlilik duygusu oluştururken, neutral sıcaklık ve hafif amber vurgu ışığı, bu gerilimi aşındırmadan sıcak bir karede tutar.
- **Atmospheric Reference:** Noir ve modern sinematik 드라마 sahnesinin gölge odaklı hissi; 'Before' karesi daha açık ve düzken, 'After' grade ile derinlik ve gölge karakteri kazanır.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-solaya hafif açıyla gelen, büyük pencereden doğal gün ışığı; yumuşak ama yönlü, orta sertlikte, neutral sıcaklıkta (~5600K).
- **Fill & Negative Fill:** Dolgu ışığı minimum; negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutulur, kontrast 8:1+ seviyesinde korumak için odanın sol tarafı koyu bırakılır.
- **Rim & Separation:** Sahne içi masa lambası veya arka plan ışığıyla hafif kenar ışığı (rim) eklenmiş, nesnelerin arka plandan ayrılması sağlanmıştır.
- **Practical Motivation:** Pencere ışığı ve odadaki dekoratif masa lambası (practical light) ışığın motivasyonunu sağlar; kamera dışı bir ana ışık da pencere ışığını desteklemektedir.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis veya toz parçacığı yok; temiz ama gölgeli ortam, ışığın sadece belirli alanları vurduğu bir atmosfer.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#505050` `#301010` `#303010`
- **Shadow Tint:** Koyu kırmızımsı-siyah (#301010) gölge eğilimi | **Highlight Tint:** Hafif amber/beyaz (#505050) parlak alan eğilimi
- **Harmony:** Monochromatic warm-neutral with subtle amber accents
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler daha koyu (lift düşük), parlak alanlar kısık (gain düşük), filmic rolloff ile doygunluk hafifçe artırılmış (%4.4).
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %9.0 daha koyu (shadow luma delta -9.0)
  - *Gamma (Midtones):* Orta tonlar %9.0 daha koyu (midtone luma delta -9.0)
  - *Gain (Highlights):* Parlak alanlar %13.0 daha koyu (highlight luma delta -13.0)
  - *Contrast / S-Curve:* Kontrast aralığı %26.0 daraldı, S-curve daha sert, gölge-parlak ayrımı güçlendirildi
  - *Saturation:* Doygunluk %4.4 artırıldı, renkler daha canlı ama doğal
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafifçe azaltılmış, daha temiz kare

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Size 2.5m, Spread 60°, Blackbody 5600K, Position: sağ-ön 45°
- **World & Volume:** World: Nishita Sky, Sun elevation 30°, Strength 1.0; Volume: Principled Volume Density 0.001, Anisotropy 0.0
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1 0.02, Color Balance lift #101010 gamma #303030 gain #505050

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `6.2` lux | Source Angle `0.65°` | Temp `4200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.015`
- **Post Process Volume:** EV100 `[-2.0, 1.5]` | Bloom `0.45` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.26) saturate(1.044) brightness(0.948) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.98 0 0 0 0 0 0.98 0 0 0 0 0 0.96 0 0 0 0 0 1.0 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 75% 25%, #FFAE4244 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4233 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.26) saturate(1.044) brightness(0.948) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 25%, #FFAE4244 0%, transparent 68%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4233 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Gölge piksel oranını %70+ tutarak kontrastı artırırsanız, izleyici gizlilik ve gerginlik hisseder.**
  - *Effect:* Yüksek kontrast, içe dönük ve sinematik bir atmosfer yaratır.
  - *Parameter:* `Shadow pixel pct > 70%, Key-to-fill ratio 8:1+`
- **Parlak alanları %13 koyulaştırırken gölgeleri %9 koyulaştırırsanız, dinamik aralık daralır ama derinlik korunur.**
  - *Effect:* İzleyici odak noktasına yönlendirilir, arka plan gölgede kalır.
  - *Parameter:* `Gain luma delta -13%, Shadow luma delta -9%`
- **Neutral sıcaklıkta hafif amber vurgu ışığı ekleyerek, soğuk gölgeleri aşındırmadan sıcaklık ekleyebilirsiniz.**
  - *Effect:* Güvenlik ve huzur hissiyatı artar, gerginlik aşılmaz.
  - *Parameter:* `Practical lamp color temp ~2700K, slight amber tint`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift artırmak) chiaroscuro etkisini bozar ve dramatiği azaltır.
- ⚠️ Parlak alanları aşırı parlatmak (gain artırmak) highlight detail kaybına ve düz görünüme yol açar.
- ⚠️ Sıcaklığı aşırı artırmak neutral tonu bozar, sinematik gölge hissiyatını zayıflatır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
