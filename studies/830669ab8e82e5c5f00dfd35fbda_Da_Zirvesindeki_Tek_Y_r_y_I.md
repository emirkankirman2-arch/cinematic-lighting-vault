---
title: "Dağ Zirvesindeki Tek Yürüyüş – Işık ve Gölge Hissiyatı"
description: "Cinematic Mood study: Dağ Zirvesindeki Tek Yürüyüş – Işık ve Gölge Hissiyatı — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "830669ab8e82e5c5f00dfd35fbdad03b"
category: "cinematic_mood"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Dağ Zirvesindeki Tek Yürüyüş – Işık ve Gölge Hissiyatı

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, izleyiciyi büyük doğanın önünde tek başına kalmış bir varlık olarak hissettirir; sessiz bir şefkat, mezarlık haliyle huzur ve aynı zamanda küçük bir meşruiyet kaygısı bir arada.
- **Emotional Keywords:** `tek başına`, `sessizlik`, `büyük doğa`, `umut`, `melankoli`, `derinlik`
- **Tension & Warmth:** Gölgeler koyu ve genişken, ışınlar ışığın parçaları olarak dağların üzerinden sızarken izleyicide hem huzur hem de küçük bir gerilim yaratır; sıcak ışık, soğuk gölgelerle dengelenir.
- **Atmospheric Reference:** Sinematik bir epik anın sessiz karesi; anime veya fantasy filmlerdeki 'kahramanın yolculuğunun başlangıcı' atmosferini çağırıştırır.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, bulut aralıklı güneş ışığı; orta sertlikte, 45° açıdan vurur, dağların sağ yüzeylerini ve zirvedeki figürü vurgular.
- **Fill & Negative Fill:** Sol tarafta negatif dolgu (shadow blocker) etkisiyle gölgeler koyu tutulur; ortadaki vadi ve nehir alanı hafifçe dolgu ışığıyla aydınlatılır.
- **Rim & Separation:** Zirvedeki tek figürün kenarında ince bir kenar ışığı (rim) var; bu, figürü karanlık kaya arkasından ayırır ve derinlik hissini artırır.
- **Practical Motivation:** Güneşin bulut aralıklı ışınları (crepuscular rays) doğal motivasyon olarak kullanılır; ışık, gökyüzünden doğrudan sahneye düşer.
- **Volumetrics & Atmosphere:** Gökyüzündeki hacimsel sis ve bulut aralıklı ışınlar, ışığın hacimsel bir kalınlık kazanmasını sağlar; toz ve nemli hava ışık hüzmesi oluşturur.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#B0B0B0` `#707070` `#303030` `#909090` `#505050`
- **Shadow Tint:** Soğuk gri-mavi gölge eğilimi | **Highlight Tint:** Sarımsı-altın parlak alan eğilimi
- **Harmony:** Analogous Warm-Cool (sıcak-altın ve soğuk-gri tonlar)
- **Grading Notes:** Yumuşak S-curve kontrast, filmic rolloff ile parlak alanlarda ince bir halation var; doygunluk orta seviyede, renkler doğal ama süslenmiş.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açılmış, detay koruması artmış
  - *Gamma (Midtones):* Orta tonlar sıcaklaştırılmış, vadi ve nehir alanı daha belirgin
  - *Gain (Highlights):* Parlak alanlarda ince bir altın tonu eklenmiş, ışınlar daha belirgin
  - *Contrast / S-Curve:* S-curve sertliği artmış, gölgeler ve parlaklar arasındaki mesafe genişlemiş
  - *Saturation:* Doygunluk hafifçe artırılmış, özellikle kış ve bahar tonlarında
  - *Halation / Bloom:* Highlight kenar parlaması (halation) hafifçe artmış, ışınların kenarlarında ince bir parlama var

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık kaynağı, Strength: 3.5, Size: 0.15, Spread: 15°, Kelvin: 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky, Volume: Principled Volume Density 0.012, Anisotropy 0.6
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (sıcaklık +0.05)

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
- **Bulut aralıklı güneş ışığı, koyu gölgelerle birlikte yüksek kontrast oluşturur.**
  - *Effect:* İzleyiciye büyük doğanın önünde tek başına kalma hissi verir.
  - *Parameter:* `Sun Strength 3.5, Size 0.15, Spread 15°`
- **Kenar ışığı (rim) figürü arka plandan ayırır.**
  - *Effect:* Derinlik ve ayrım hissini artırır, figür öne çıkar.
  - *Parameter:* `Rim Light: Area Light, Strength 1.2, Position: Behind subject`
- **Hacimsel sis ve ışınlar ışığa kalınlık verir.**
  - *Effect:* Atmosferik derinlik ve epik hissi yaratır.
  - *Parameter:* `Principled Volume Density 0.012, Anisotropy 0.6`

### Anti-Patterns to Avoid
- ⚠️ Tüm sahneye eşit ışık dağıtımı (flat lighting) kullanmak, dramatiği ortadan kaldırır.
- ⚠️ Gölgeleri aşırı açmak, koyu-gri tonların duygusal etkisini zayıflatır.
- ⚠️ Sıcak ışık tonlarını aşırı artırmak, doğal görünümü bozar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
