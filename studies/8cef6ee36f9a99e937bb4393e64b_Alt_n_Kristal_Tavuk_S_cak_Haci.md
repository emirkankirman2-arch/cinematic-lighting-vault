---
title: "Altın Kristal Tavuk - Sıcak Hacimsel Işıklandırma ve Yüksek Kontrast"
description: "Volumetric Atmosphere & Fog study: Altın Kristal Tavuk - Sıcak Hacimsel Işıklandırma ve Yüksek Kontrast — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "8cef6ee36f9a99e937bb4393e64b3041"
category: "volumetric_atmosphere_fog"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [volumetric_atmosphere_fog, lighting, color-grading, blender, unreal-engine, remotion]
---

# Altın Kristal Tavuk - Sıcak Hacimsel Işıklandırma ve Yüksek Kontrast

> **Category:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]], [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, altın ve kızıl tonlarda parlayan bir yaratığın gizemli ve kutsal bir varoluşunu anlatır; izleyici hem merak hem de sıcak bir huzur hisseder.
- **Emotional Keywords:** `gizem`, `sıcaklık`, `kutsal`, `parlaklık`, `fantastik`
- **Tension & Warmth:** Derin koyu kırmızı gölgelerle parlak altın orta tonların karşıtlığı, izleyicide yüksek duygusal gerilim ve aynı zamanda sıcak bir kafa hali yaratır.
- **Atmospheric Reference:** Anime ve dark fantasy görsellerinde sıklıkla kullanılan, parlayan bir yaratığın kutsal veya tehlikeli varlığını vurgulayan atmosfer.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, sert ve odaklanmış bir ana ışık; kristal yüzeylerde keskin parlaklıklar oluşturur, sıcak altın-amber renk tonunda.
- **Fill & Negative Fill:** Sol tarafta minimum dolgu ışığı, negatif dolgu ile gölgeler koyu tutulur; derin kırmızı ve kahverengi tonlar baskın olur.
- **Rim & Separation:** Arka kenarlarda ince bir kenar ışığı (rim light) var; yaratığın kristal gövdesini arka plandan ayırır ve hacimsel derinlik verir.
- **Practical Motivation:** Yaratığın kendi gövdesi içinden parlayan bir ışık kaynağı gibi davranır; dış ışık kaynağı bu iç parlamayı destekler.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis ve ışık hüzmesi; yıldız şeklinde parıltılar (sparkles) sahneye sihirli bir katman ekler.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#D0D0D0` `#701010` `#F0D0D0` `#501010` `#901010`
- **Shadow Tint:** Derin kırmızı-kahverengi (#501010, #701010) | **Highlight Tint:** Altın-sarı ve pembe (#F0D0D0, #D0D0D0)
- **Harmony:** Complementary Kırmızı-Altın / Analogous Warm
- **Grading Notes:** S-curve kontrast eğrisi, gölgelerde derin kırmızı kayması, parlak alanlarda altın sarı rolloff; doygunluk orta-yüksek.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha koyu ve kırmızımsı hale getirilmiş, detay koruma düşük.
  - *Gamma (Midtones):* Orta tonlar altın-sarıya doğru kaydırılmış, parlaklık artırılmış.
  - *Gain (Highlights):* Parlak alanlar daha beyaz-altın, kenarlarda hafif halation/bloom eklenmiş.
  - *Contrast / S-Curve:* Yüksek kontrastlı S-curve, gölgeler ve beyazlar arasında keskin geçiş.
  - *Saturation:* Kırmızı ve sarı tonlarda doygunluk artırılmış, gri arka plan korumalı.
  - *Halation / Bloom:* Parlak kenarlarda hafif yeşil-sarı halation ve bloom efekti.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 150W, Size: 1.2m, Spread: 45°, Color Temperature: 3200K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Elevation: 30°, Sun Rotation: 45°; Volume: Principled Volume, Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Shadows: #501010, Highlights: #F0D0D0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.2) brightness(0.95) sepia(0.12)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.2) brightness(0.95) sepia(0.12)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Sert ana ışık + negatif dolgu = derin gölgeler ve yüksek kontrast**
  - *Effect:* İzleyicide gizem ve dramatik gerilim yaratır.
  - *Parameter:* `Area Light Power ve Size, Fill Light Strength: 0.1`
- **Kenar ışığı (rim light) = nesne arka planından ayrım**
  - *Effect:* Yaratığın hacimsel varlığı ve kristal yapısı öne çıkar.
  - *Parameter:* `Rim Light: Area Light, Position: Behind, Strength: 80W`
- **Sıcak renk tonu (amber/kırmızı) = duygusal sıcaklık ve kutsallık**
  - *Effect:* İzleyiciye huzur ve hayranlık duygusu verir.
  - *Parameter:* `Light Color Temperature: 3200K, World Strength: 1.0`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (fill light artırmak) koyu kırmızı gölge hissiyatını bozar.
- ⚠️ Parlak alanlarda aşırı beyazlama (clipping) kristal detaylarını kaybeder.
- ⚠️ Soğuk mavi/gri tonlar eklemek sıcak altın atmosferi bozar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
