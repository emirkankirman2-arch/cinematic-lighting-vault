---
title: "Blender 4.x Chiaroscuro 3D Workshop: Dark Fantasy Monument Lighting & Grade"
description: "Blender 3D Lighting study: Blender 4.x Chiaroscuro 3D Workshop: Dark Fantasy Monument Lighting & Grade — key/fill 8:1 veya daha yüksek; yüksek dramatik kontrast, gölgelerin baskın olduğu bir aydınlatma yapısı., Blender 4"
source_id: "2D_Artists_-_you_have_a_3D_SECRET_WEAPON_in_Blender_qvwUP5yjejs"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender 4.x Chiaroscuro 3D Workshop: Dark Fantasy Monument Lighting & Grade

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; yüksek dramatik kontrast, gölgelerin baskın olduğu bir aydınlatma yapısı.`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, karanlık bir anıtsal yapının gölgelerinde izleyiciyi sessiz bir merak ve gizemli ağırlıkla bekletir; ışık ve karanlık arasındaki sert ayrım, izleyiciyi sahnenin içine çekerken bir cinayet sahnesi veya kader anı gibi bir gerilim yaratarak duygusal bir gerilim ve soğukluk hissiyatı oluşturur.
- **Emotional Keywords:** `gizem`, `ağırlık`, `gerilim`, `sessizlik`, `karanlık`, `merak`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler ve koyu orta tonlar izleyicide bir uyarı ve bekleme duygusu oluşturur; sıcaklık neredeyse nötr kalır, bu da sahnede bir duygusal ısı yerine soğuk, klinik ve dramatik bir atmosfer bırakır.
- **Atmospheric Reference:** Noir sinema ve dark fantasy görsel dili; gölge odaklı kompozyizyon, anıtsal mimari ve düşük parlaklık oranı, izleyiciyi bir hikaye anlatımının kırılma noktasında bırakır.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, sert ve yönlü bir ana ışık; anıtsal yapının kenarlarını vurgulayan, gölgeleri derinleştiren, yaklaşık 45-60 derece açıda, sert gölge yaratan bir Area veya Sun ışığı.
- **Fill & Negative Fill:** Dolgu ışığı çok az veya yoktur; negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutulur, kontrast oranı yüksek tutulur.
- **Rim & Separation:** Arka plandan gelen hafif bir kenar ışığı (rim/kicker), anıtı arka planından ayırır ve derinlik hissiyatı verir; özellikle yapının üst kenarlarında ince bir ışık çizgisi görülür.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı yoktur; ışık tamamen sanal bir studio ortamında, kamera yönüne göre motive edilmiş bir ışıklandırma mantığıyla oluşturulmuştur.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yoğunluğu düşük; sahnede net bir atmosfer yoğunluğu yok, ışık hüzmesi minimal, odak tamamen gölge ve forma üzerine.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#101010` `#505050` `#D0D0D0` `#909090`
- **Shadow Tint:** Koyu gri / neredeyse siyah, hafif mavi-gri eğilimi | **Highlight Tint:** Açık gri / beyaz, çok hafif sıcaklık
- **Harmony:** Monochromatic Grayscale / Achromatic
- **Grading Notes:** Düşük doygunluk, S-curve kontrast artırımı, filmic rolloff ile gölgelerin derinleştirilmesi, parlakların kısıtlanması; renk sıcaklığı neredeyse nötr, hafif soğuk bir ton baskın.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler (%25.7) daha koyulaştırılmış, lift değeri düşürülmüş, gölge detayı kısmen kaybolmuş
  - *Gamma (Midtones):* Orta tonlar (%63.0) %92 oranında aydınlatılmış, gamma eğrisi yukarı kaydırılmış
  - *Gain (Highlights):* Parlak alanlar (%11.3) %25 oranında koyulaştırılmış, gain değeri düşürülmüş, highlight kırpılması önlenmiş
  - *Contrast / S-Curve:* S-curve sertliği artırılmış, kontrast aralığı %10 genişlemiş, gölge-parlak ayrımı daha belirgin
  - *Saturation:* HSV Saturation delta: -6.7% (Selective vibrance)
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) minimal, parlak alanlarda hafif bir yumuşaklık eklenmiş

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Size 2.0m, Spread 60°, Color Temperature 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Elevation -10°, Sun Rotation 45°, Principled Volume Density 0.001, Anisotropy 0.0
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Lift/Gamma/Gain), Vignette, Filmic S-Curve

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.41`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.93) brightness(0.96) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0 0 0 1 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 75% 22%, #FFFFFF33 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFFFFF20 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.93) brightness(0.96) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFFFFF33 0%, transparent 72%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFFFFF20 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrast (8:1+) gölge odaklı ışıklandırma, forma ve derinlik vurgular.**
  - *Effect:* İzleyicide gizem, gerilim ve ağırlık hissiyatı yaratır.
  - *Parameter:* `Key Light Power / Size / Spread`
- **Negatif dolgu kullanımı gölgeleri koyu tutar ve dramatiği artırır.**
  - *Effect:* Sessiz bir bekleme ve koyu atmosfer hissi verir.
  - *Parameter:* `Shadow Catcher / Light Path / Bounces`
- **Kenar ışığı (rim) nesneyi arka plandan ayırır ve 3B hissi verir.**
  - *Effect:* Derinlik ve ayrım hissiyatı artar, izleyici sahnenin içine çekilir.
  - *Parameter:* `Rim Light Position / Energy / Color`

### Anti-Patterns to Avoid
- ⚠️ Aşırı dolgu ışığı kullanımı gölgeleri yıkar ve kontrastı azaltır.
- ⚠️ Yüksek doygunluklu renkler sinematik koyu bozukluğu bozar.
- ⚠️ Hacimsel sis yoğunluğu artırıldığında forma kaybolur ve saha kirliliği oluşur.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
