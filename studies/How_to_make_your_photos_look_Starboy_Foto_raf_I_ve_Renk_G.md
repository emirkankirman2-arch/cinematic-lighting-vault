---
title: "Starboy Fotoğraf Işığı ve Renk Grading Reçetesi"
description: "Neon & Cyberpunk Practical study: Starboy Fotoğraf Işığı ve Renk Grading Reçetesi — key/fill 8:1 veya daha yüksek; yüksek dramatik kontrast., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "How_to_make_your_photos_look_like_STARBOY_Edited_with_How_to_edit_pho_iz4-cm1WwjM"
category: "neon_cyberpunk_practical"
media_type: "video"
analysis_mode: "SILENT_VISUAL_ONLY"
tags: [neon_cyberpunk_practical, lighting, color-grading, blender, unreal-engine, remotion]
---

# Starboy Fotoğraf Işığı ve Renk Grading Reçetesi

> **Category:** [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]] | **Media:** `video` | **Mode:** `SILENT_VISUAL_ONLY` | **Key/Fill:** `8:1 veya daha yüksek; yüksek dramatik kontrast.`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Geceye kapalı, gizli ve cinematik bir gizem; gölgelerle sarmalanmış ama kırmızı ve mavi ışıklarla canlandırılmış bir sessiz gerilim.
- **Emotional Keywords:** `gizem`, `gece`, `dramatik`, `sıcak-soğuk çelişkisi`, `izolasyon`
- **Tension & Warmth:** Derin gölgeler izleyiciyi sarmalarken, kırmızı/mavi pratik ışıklar sıcak-soğuk bir gerilim yaratarak dikkati çeker.
- **Atmospheric Reference:** Neon-noir sinema ve modern pop müzik klibi estetiği; gölge odaklı, yüksek kontrastlı bir atmosfer.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-önden gelen, yumuşak ama yönlü bir ana ışık; yüzü hafifçe aydınlatır, gölge kenarlarını keskin tutar.
- **Fill & Negative Fill:** Dolgu ışığı çok az veya yoktur; negatif dolgu ile gölgeler koyu tutulur, detay gölgenin içine çekilir.
- **Rim & Separation:** Arka plandan gelen kırmızı ve mavi kenar ışıkları (rim/kicker) nesneyi arka plandan ayırır ve derinlik yaratır.
- **Practical Motivation:** Sahne içindeki kırmızı/mavi neon ışık kaynakları ve arka plandaki LED paneller ışığın nedenini sağlar.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis veya toz etkisi; ışık hüzmesi sınırlı ama kenar ışıklarında belirgin.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#101030` `#303030` `#F0F0F0` `#1010B0`
- **Shadow Tint:** Derin siyah-mavi (#101030) | **Highlight Tint:** Beyaz-gri (#F0F0F0) ve kırmızı/mavi parlaklıklar
- **Harmony:** Complementary Kırmızı-Mavi (Red-Blue) üzerine kurulu soğuk-sıcak zıtlık
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler koyu tutulmuş, orta tonlar koyulaştırılmış, parlaklıklar kısmen kırpılmış; doygunluk hafifçe artırılmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %17 daha koyulaştırılmış, detay gölgenin içine çekilmiş.
  - *Gamma (Midtones):* Orta tonlar %39 daha koyulaştırılmış, sahne daha koyu hissettirilmiş.
  - *Gain (Highlights):* Parlaklıklar %77 daha koyulaştırılmış/kırpılmış, yüksek kontrast sağlanmış.
  - *Contrast / S-Curve:* Kontrast aralığı %33 artırılmış, sert S-curve uygulanmış.
  - *Saturation:* HSV Saturation delta: 10.8% (Selective vibrance)
  - *Halation / Bloom:* Kenar parlaması (bloom/halation) kırmızı/mavi ışık kaynaklarında hafifçe artırılmış.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, güç 150W, boyut 1.2m, spread 45°, renk sıcaklığı 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky (gece modu), Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (gölgelere mavi, parlaklıklara kırmızı ekleme)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.33) saturate(1.11) brightness(0.85) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.95 0 0 0 0 0 0.92 0 0 0 0 0 0.88 0 0 0 0 0 1.05 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FF2A2A66 0%, transparent 72%), radial-gradient(circle at 25% 78%, #1010B066 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(8,10,16,0.72) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FF2A2A40 0%, transparent 45%), radial-gradient(circle at 28% 76%, #1010B040 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.33) saturate(1.11) brightness(0.85) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FF2A2A66 0%, transparent 72%), radial-gradient(circle at 25% 78%, #1010B066 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FF2A2A40 0%, transparent 45%), radial-gradient(circle at 28% 76%, #1010B040 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(8,10,16,0.72) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölgeler + kırmızı/mavi kenar ışığı = gizem ve dramatik gerilim**
  - *Effect:* İzleyiciyi sarmalayan koyu atmosfer, odak noktası üzerinde yoğunlaşma
  - *Parameter:* `Key Light Strength 150W, Rim Light Color #FF2A2A / #1010B0`
- **Orta tonları koyulaştırarak gölge derinliği artırılır**
  - *Effect:* Sahne daha koyu ve izole hissettirilir
  - *Parameter:* `Gamma 0.85, Color Balance Lift #101030`

### Anti-Patterns to Avoid
- ⚠️ Aşırı dolgu ışığı kullanımı gölge derinliğini ve gizemi bozar.
- ⚠️ Sıcak-tonlu genel ışıklandırma kırmızı-mavi zıtlığını yutur.
- ⚠️ Parlaklıkların aşırı açılması kontrastı ve sinematik hissi azaltır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
