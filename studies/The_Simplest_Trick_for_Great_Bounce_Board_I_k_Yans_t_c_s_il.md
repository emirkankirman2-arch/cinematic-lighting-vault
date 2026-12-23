---
title: "Bounce Board Işık Yansıtıcısı ile Düşük Bütçeli Sinematik Aydınlatma"
description: "Blender 3D Lighting study: Bounce Board Işık Yansıtıcısı ile Düşük Bütçeli Sinematik Aydınlatma — key/fill 8:1 yüksek dramatik kontrast; bounce ile dolgu eklendiğinde oran 4:1 veya 2:1'e düşürülebilir., Blender 4.x, UE5 "
source_id: "The_Simplest_Trick_for_Great_Lighting_Bounce_Boards_Explained_6sDnXbuLuXc"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Bounce Board Işık Yansıtıcısı ile Düşük Bütçeli Sinematik Aydınlatma

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast; bounce ile dolgu eklendiğinde oran 4:1 veya 2:1'e düşürülebilir.`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, doğal ve sade bir ışık anlayışıyla izleyiciye güven, sıcaklık ve sakinlik hissiyatı verir; gölgelerin yumuşakça doldurulmasıyla duygusal mesafe kısalır ve intimite artar.
- **Emotional Keywords:** `sakinlik`, `doğallık`, `sıcaklık`, `intimite`, `güven`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (8:1+) dramatik gerilim katarken, bounce board ile doldurulan gölgeler bu gerilimi yumuşatır; altın-sarı sıcaklık izleyiciyi rahatlatır ve sahneye sıcak bir duygusal ton katar.
- **Atmospheric Reference:** Ingmar Bergman'ın 'Winter Light' ve Brokeback Mountain'ın doğalistik ışık anlayışına uygun, 'hiçbir şeyin aydınlatıldığını hissetmeyecek' ama detayın korunduğu sinematik bir his.

## 2. Physical Lighting Setup
- **Key Light:** Güneş veya büyük bir alan ışığı (Area Light), 45° açıdan, orta sertlikte, 5600K gün ışığı sıcaklığı; bounce board tarafından yumuşatılmış gölgeleri doldurur.
- **Fill & Negative Fill:** Beyaz bounce board dolgu ışığı olarak kullanılır; siyah bounce board negatif dolgu (shadow blocker) olarak gölgeleri derinleştirip kontrastı artırır.
- **Rim & Separation:** Arka kenar ışığı (rim/kicker) konu ile arkaplan arasında ayrım sağlar; özellikle dış mekanlarda güneşin arkasından gelen ışık bu ayrımı güçlendirir.
- **Practical Motivation:** Sahne içindeki mevcut ışık kaynağı (güneş, pencere, masa ışığı) bounce board üzerinden yansıtılır; konu doğrudan ışığa maruz kalmaz, yansıma ile aydınlatılır.
- **Volumetrics & Atmosphere:** Düşük yoğunlukta hacimsel sis veya toz, ışık hüzmesini (light shafts) görünür kılar; dış mekanlarda hafif bir atmosphere derinlik katar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#D01070` `#303030` `#305030` `#505030`
- **Shadow Tint:** Koyu charcoal / siyah-altın gölge eğilimi | **Highlight Tint:** Altın-amber parlaklık
- **Harmony:** Analogous Warm (sarı-kırmızı-kahverenli tonlar)
- **Grading Notes:** S-curve kontrast eğrisi, filmic rolloff ile parlak alanlarda yumuşak kesme; doygunluk %43.2 artırılmış, sıcaklık (R-B delta) %38.5 yükseltilmiş.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %50 daha açık (lift), negatif dolgu ile bazı gölgeler daha da koyulaştırılmış
  - *Gamma (Midtones):* Orta tonlar %39 daha net ve detaylı
  - *Gain (Highlights):* Parlak alanlar %66 daha koyulaştırılmış (gain düşürülmüş), highlight kırpılması önlenmiş
  - *Contrast / S-Curve:* Kontrast aralığı %87 daralmış, S-curve daha yumuşak bir rolloff ile filmik görünüm kazanmış
  - *Saturation:* Doygunluk %43.2 artırılmış, özellikle altın-sarı tonlarda canlılık
  - *Halation / Bloom:* Highlight kenarlarında hafif halation/bloom eklenmiş, ışık hüzmesi daha organic görünüyor

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, güç 150W, boyut 2.0m x 2.0m, Spread 60°, Blackbody 5600K
- **World & Volume:** World: Nishita Sky, Strength 1.0; Volume: Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Lift: #101010, Gain: #FFAE42), Vignette

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `4400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.5`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.12) saturate(1.43) brightness(0.94) sepia(0.10) hue-rotate(2deg)`
- **SVG `feColorMatrix`:** `0.95 0.02 0.01 0 0 0.02 0.96 0.01 0 0 0.01 0.02 0.94 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.12) saturate(1.43) brightness(0.94) sepia(0.10) hue-rotate(2deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Bounce board büyüklüğü ve mesafe arttıkça ışık daha yumuşak olur**
  - *Effect:* Yumuşak gölgeler izleyiciyi rahatlatır, sert gölgeler gerilim yaratır
  - *Parameter:* `Area Light boyutu ve mesafe (Softbox etkisi)`
- **Beyaz bounce renk sıcaklığını bozmadan dolgu sağlar; altın bounce sıcaklık ekler**
  - *Effect:* Doğal görünüm için beyaz, romantik/altın saat hissi için altın tercih edilir
  - *Parameter:* `Emission Shader rengi ve Strength`
- **Siyah bounce negatif dolgu olarak gölgeleri derinleştirir**
  - *Effect:* Daha stark kontrast, dramatik ve gizemli atmosfer
  - *Parameter:* `Light Path / Shadow Blocker veya siyah plane`
- **Bounce board açısı konuya doğru doğru yansıtılmalı**
  - *Effect:* Doğru açılandırma ışığı doğal hissettirir, yanlış açılandırma sahte görünür
  - *Parameter:* `Light yönü ve rotation`

### Anti-Patterns to Avoid
- ⚠️ Konuya doğrudan yüksek güçlü ışık düşmesi (bounce kullanılmadan)
- ⚠️ Bounce boardun çok küçük olması veya konudan çok uzakta durması
- ⚠️ Siyah bounce ile gölgeleri aşırı koyulaştırıp detay kaybı yapmak
- ⚠️ Altın bounce ile tüm sahneyi aşırı sıcaklaştırmak (doğallık kaybı)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
