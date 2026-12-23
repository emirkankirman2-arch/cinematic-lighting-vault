---
title: "Kırmızı Saçlı Genç Kadının Koyu Portresi ve Keman"
description: "Portrait Key / Fill / Rim study: Kırmızı Saçlı Genç Kadının Koyu Portresi ve Keman — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "e90b47b0e1b60876ac7660a64967369f"
category: "portrait_key_fill_rim"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# Kırmızı Saçlı Genç Kadının Koyu Portresi ve Keman

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sessiz bir melankoli ve içe dönük hüzün, ışığın yüzü parmaklıkla sarmasıyla izleyiciyi yakın ve duygusal bir bağa çağırır.
- **Emotional Keywords:** `hüzün`, `içe dönüklük`, `gizem`, `yakınlık`, `duygusal yoğunluk`
- **Tension & Warmth:** Gölgelerin ağırlığı izleyicide hafif bir gerilim yaratırken, kırmızı saçın ışığa yakalanması sıcak bir duygusal nokta oluşturur.
- **Atmospheric Reference:** Klasik sinema portresinin duygusal derinliğiyle, anime tarzı karakter tasarımının estetiği birleşmiş bir atmosfer.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten, kamera eksenine yaklaşık 45 derece açıyla gelen yumuşak ve geniş bir ana ışık; yüzün sağ yarısını hafifçe vurgular, kırmızı saçın uçlarını aydınlatır.
- **Fill & Negative Fill:** Sol tarafta negatif dolgu (shadow blocker) ile gölgeler koyu tutulur, yüzün sol tarafı gölgede kalır ve dramatik kontrast artırılır.
- **Rim & Separation:** Arka üstten hafif bir kenar ışığı (rim/kicker) saçın kırmızı tonlarını ayırır ve arka plandan karakteri ayırır.
- **Practical Motivation:** Pencere ışığı gibi doğal bir motivasyon; saçın ışığa geçirgenliği ve parlak uçları bu ışık kaynağını destekler.
- **Volumetrics & Atmosphere:** Hafif hacimsel toz/sis etkisi, ışığın ortamda yayılmasını yumuşatır ve sinematik hissi artırır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#707070` `#503030` `#FFAE42`
- **Shadow Tint:** Koyu gri-mavi ve hafif yeşil-mor gölgeler | **Highlight Tint:** Sıcak amber ve kırmızı tonlu parlaklıklar
- **Harmony:** Complementary Teal-Orange (koyu mavi-gri gölgeler ile kırmızı-amber saç)
- **Grading Notes:** Yumuşak S-curve kontrast, filmic rolloff, orta tonlarda hafif doygunluk, gölgelerde derin siyah, parlaklarda kırmızı saçın parlaklığı öne çıkar.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha derinleştirilmiş, siyah tonlar koyulaştırılmış
  - *Gamma (Midtones):* Orta tonlar yüz ve kıyafet üzerinde hafifçe açıklaştırılmış, detay koruması artırılmış
  - *Gain (Highlights):* Parlak alanlarda kırmızı saçın uçları ve yüzün sağ yarısı vurgulanmış
  - *Contrast / S-Curve:* S-curve sertliği artırılmış, gölge-parlak ayrımı daha belirgin
  - *Saturation:* Kırmızı saçın doygunluğu artırılmış, diğer tonlar doğal tutulmuş
  - *Halation / Bloom:* Saçın ışığa geçirgen uçlarında hafif halation/bloom etkisi eklenmiş

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, güç 150W, boyut 1.2m, Spread 60 derece, Blackbody 5600K
- **World & Volume:** World Nishita, Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (sıcaklık artışı gölgelerde)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(1.15) brightness(0.96) sepia(0.08)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(1.15) brightness(0.96) sepia(0.08)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığın 45 derece açıyla gelmesi yüzün bir yarısını vurgular, diğer yarısı gölgede kalır**
  - *Effect:* Dramatik ve içe dönük bir duygusal bağ kurar
  - *Parameter:* `Area Light position ve rotation`
- **Negatif dolgu ile gölgelerin koyu tutulması kontrastı artırır**
  - *Effect:* Gizem ve hüzün hissiyatını güçlendirir
  - *Parameter:* `Light Path / Shadow blocker veya düşük Fill Light gücü`
- **Saçın ışığa geçirgen uçlarına kenar ışığı eklenmesi karakteri arka plandan ayırır**
  - *Effect:* Derinlik ve sinematik ayrım sağlar
  - *Parameter:* `Rim Light (Spot Light, arka üstten)`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak dolgu ışığı kullanımı gölgeleri siler ve dramatiği bozar
- ⚠️ Sıcaklık aşırı artırıldığında kırmızı saç doğallığını kaybeder
- ⚠️ Vignette aşırı yoğunlaştığında kenarlar koyulaşır ve odak noktası bozulur

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
