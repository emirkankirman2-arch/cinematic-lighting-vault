---
title: "CG Matter Super Cool Text – Blender Neon Text Lighting & Grade"
description: "Blender 3D Lighting study: CG Matter Super Cool Text – Blender Neon Text Lighting & Grade — key/fill 8:1+ yüksek dramatik kontrast (chiaroscuro), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "super_cool_text_1lq3yLxoPiA"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# CG Matter Super Cool Text – Blender Neon Text Lighting & Grade

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast (chiaroscuro)`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, parlak neon metnin karanlık arka plana karşı çıkmasıyla izleyiciye enerjik, merak uyandıran ve biraz gizemli bir ışıklandırma hissiyatı verir.
- **Emotional Keywords:** `merak`, `enerji`, `gizem`, `neon`, `karşıtlık`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler izleyiciyi odaklandırır; altın-amber sıcaklık ise sıcak ve samimi bir ton katar.
- **Atmospheric Reference:** Neon cyberpunk ve modern motion graphics estetiği; Blender render ile elde edilen kırpık, yüksek kontrastlı bir sinematik görünüm.

## 2. Physical Lighting Setup
- **Key Light:** Metnin önünden, hafif yukarıdan gelen sert ve odaklanmış bir ana ışık; parlak beyaz-amber tonunda, gölgeleri derinleştirir.
- **Fill & Negative Fill:** Dolgu ışığı minimumdur; negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutulur ve kontrast artırılır.
- **Rim & Separation:** Metnin kenarlarında ince bir kenar ışığı (rim/kicker) kullanılarak arka plandan ayrım sağlanır ve 3D derinlik hissi oluşturulur.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı olarak metnin kendi emissive (parlak) yüzeyi ve bloom etkisi kullanılır.
- **Volumetrics & Atmosphere:** Az miktarda hacimsel sis veya toz ile ışık hüzmesi (light scatter) hafifçe desteklenir.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#F0F0F0` `#101010` `#D0D0D0` `#B09090` `#907070`
- **Shadow Tint:** Derin siyah-kahverenli gölge tonu | **Highlight Tint:** Altın-amber ve parlak beyaz parlaklık
- **Harmony:** Complementary Amber-Black / Warm Monochromatic
- **Grading Notes:** S-curve kontrast eğrisi ile gölgeler koyulaştırılır, parlak alanlarda filmic rolloff uygulanır; doygunluk %20.7 oranında artırılır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %201 oranında koyulaştırıldı (daha derin siyahlar)
  - *Gamma (Midtones):* Orta tonlar %140 koyulaştırıldı, orta ton detayı azaltıldı
  - *Gain (Highlights):* Parlak alanlar %88 koyulaştırıldı, highlight ler sıkıştırıldı
  - *Contrast / S-Curve:* Kontrast aralığı %2 azaldı ancak genel kontrast yüksek tutuldu; S-curve sertleştirildi
  - *Saturation:* Doygunluk %20.7 artırıldı, renkler daha canlılaştı
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) artırıldı, neon ışık hüzmesi güçlendirildi

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Size 0.4m, Spread 45°, Blackbody 3200K (warm amber)
- **World & Volume:** World: Nishita Sky (sun elevation -10°), Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1 0.02, Color Balance offset toward amber

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `4400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.44`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(1.21) brightness(0.94) sepia(0.10)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.30 0.30 0.30 0 0 0.25 0.25 0.25 0 0 0 0 0 1.0 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(1.21) brightness(0.94) sepia(0.10)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrast (8:1+) gölge ve parlaklık arasındaki keskin geçiş, izleyici odaklanmasını artırır.**
  - *Effect:* Merak ve gizem duygusu oluşturur; dikkat metne yönlendirilir.
  - *Parameter:* `Key Light Power / Size / Spread`
- **Negatif dolgu kullanılarak gölgeler koyu tutulur ve sahnede derinlik hissi yaratılır.**
  - *Effect:* Sahne daha dramatik ve sinematik hissettirilir.
  - *Parameter:* `Negative Fill / Shadow Catcher`
- **Kenar ışığı (rim) nesneyi arka plandan ayırır ve 3D boyut katkısı sağlar.**
  - *Effect:* Derinlik ve ayrım hissiyatı artar.
  - *Parameter:* `Rim Light Position / Strength`
- **Emissive metin ve bloom etkisi, ışığın kaynağını sahnede görünür kılar.**
  - *Effect:* Neon, modern ve enerjik bir atmosfer yaratır.
  - *Parameter:* `Emission Strength / Bloom Threshold`
- **Amber sıcaklık kayması, izleyiciye sıcak ve samimi bir duygusal ton katar.**
  - *Effect:* Sıcaklık ve yakınlık hissi.
  - *Parameter:* `Blackbody Temperature / Color Balance`

### Anti-Patterns to Avoid
- ⚠️ Aşırı dolgu ışığı kullanımı gölgeleri yıkar ve kontrastı azaltır.
- ⚠️ Sıcak-tonlu amber baskınlığı aşırılaştırıldığında renk doğruluğu kaybolur.
- ⚠️ Bloom eşiği çok düşük ayarlandığında parlak alanlar aşırı parlar ve detay kaybolur.
- ⚠️ AgX rolloff devre dışı bırakıldığında highlight ler kırpık görünür.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
