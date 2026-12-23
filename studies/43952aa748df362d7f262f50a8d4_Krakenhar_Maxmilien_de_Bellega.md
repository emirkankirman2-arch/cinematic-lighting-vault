---
title: "Krakenhar – Maxmilien de Bellegarde: Koyu Metalik Rönesans Rüstü Karakter"
description: "Volumetric Atmosphere & Fog study: Krakenhar – Maxmilien de Bellegarde: Koyu Metalik Rönesans Rüstü Karakter — key/fill 8:1 veya üzeri yüksek dramatik kontrast (chiaroscuro)., Blender 4.x, UE5 Lumen & Remotion CSS/SVG li"
source_id: "43952aa748df362d7f262f50a8d4f46f"
category: "volumetric_atmosphere_fog"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [volumetric_atmosphere_fog, lighting, color-grading, blender, unreal-engine, remotion]
---

# Krakenhar – Maxmilien de Bellegarde: Koyu Metalik Rönesans Rüstü Karakter

> **Category:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 veya üzeri yüksek dramatik kontrast (chiaroscuro).`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]], [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, ağır metalik bir varlık varlığıyla izleyiciye gizli bir tehdit ve kutsal saygı duygusu uyandırır; gölgeler ve ışık kirişleri karakteri bir anıtsal heykel gibi durur.
- **Emotional Keywords:** `korkunç`, `kutsal`, `dramatik`, `gizemli`, `ağır`, `anıtsal`
- **Tension & Warmth:** Derin gölgeler ve yüksek kontrast izleyicide sürekli bir gerilim yaratır; sınırlı ısıcı vurgu (kırmızı kalp) bu soğuk metalik ortamda tek duygusal bağ noktasıdır.
- **Atmospheric Reference:** Karanlık fantasy anime ve gotik sinema atmosferinin hissiyat karşılığıdır; koyu rönesans portreleriyle anımsatıcı bir kompozyisyonda karakter, izleyiciye bakarken gizli bir hikâye öngörüsü bırakır.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten, yaklaşık 45 derece açıyla gelen sert ve yönlü ana ışık; metal kırpımları ve kumaş katları üzerinde keskin gölgeler oluşturur, renk sıcaklığı nötr beyaz (≈5600 K).
- **Fill & Negative Fill:** Dolgu ışığı minimumdur; negatif dolgu (shadow blocker) sol taraf ve alt kısımlarda gölgeleri koyu tutarak kontrastı artırır.
- **Rim & Separation:** Karakterin sağ omuz ve kalp bölgesinde hafif bir kenar ışığı (rim/kicker) var; bu, beyaz arka plandan karakteri ayırarak derinlik sağlar.
- **Practical Motivation:** Sahne içi görünür bir ışık kaynağı yoktur; ışık tamamen sahnedışı bir studio ana ışığı olarak motivasyonlandırılmıştır.
- **Volumetrics & Atmosphere:** Hacimsel sis yok; ışık hüzmesi sadece metal yüzeylerde specüler yansıma olarak görünür.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#F0F0F0` `#101010` `#707070` `#303030` `#505050`
- **Shadow Tint:** Soğuk koyu gri / siyah (#101010 – #303030) | **Highlight Tint:** Açık gri / beyaz (#F0F0F0)
- **Harmony:** Monokromatik gri tonlama (achromatic) ile tek vurgu rengi kırmızı (#FF0000 kalp)
- **Grading Notes:** Ton eğrisi yüksek kontrastlı S-curve şeklindedir; gölgeler derin, parlak alanlar kırpılmamış ama sert; doygunluk düşük, sadece kalp bölgesinde tam doygun kırmızı kullanılmıştır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha koyulaştırılmış (#101010 bölgesinde %15-20 koyulma)
  - *Gamma (Midtones):* Orta tonlar hafifçe koyulaştırılmış, detay korundu ama ağırlık artırılmış
  - *Gain (Highlights):* Parlak alanlar (#F0F0F0) korundu, specüler vurgu artırılmış
  - *Contrast / S-Curve:* S-curve sertleştirilmiş, kontrast %20-25 oranında artırılmış
  - *Saturation:* Genel doygunluk düşük; sadece kırmızı kalp %100 doygunlukta korundu
  - *Halation / Bloom:* Metal kenarlarda hafif halation/bloom eklenmiş, specüler parlaklıklar genişletilmiş

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 1200 W, Boyut 1.2 m, Spread 45°, Color Temperature 5600 K (Blackbody)
- **World & Volume:** World: Nishita Sky, Strength 0.8; Volume: Principled Volume Density 0.002, Anisotropy 0.1 (hafif toz)
- **Compositor:** Glare (Fog Glow) Threshold 0.85, Lens Distortion k1 0.02, Color Balance (Lift #101010, Gamma #707070, Gain #F0F0F0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `5600 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.012`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.45` | Vignette `0.45`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.22) saturate(0.85) brightness(0.94) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #FFFFFF33 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 18%, #FF000022 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.22) saturate(0.85) brightness(0.94) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #FFFFFF33 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 18%, #FF000022 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrast (8:1+) ana ışık + negatif dolgu, metal yüzeylerde keskin specüler gölgeler oluşturur.**
  - *Effect:* İzleyiciye ağır, gizemli ve tehdit duygusu verir; karakter anıtsal bir varlık gibi görünür.
  - *Parameter:* `Area Light Power 1200 W, Spread 45°, Negative Fill (shadow blocker)`
- **Tek vurgu rengi (kırmızı kalp) monokrom gri palet üzerinde odak noktası oluşturur.**
  - *Effect:* Duygusal bağ noktası yaratır; canlılık ve tehlike hissi ekler.
  - *Parameter:* `Emission Shader Strength 5.0, Red (#FF0000)`
- **Kenar ışığı (rim) karakteri beyaz arka plandan ayırır ve 3 boyutluluğu vurgular.**
  - *Effect:* Derinlik ve ayrım sağlar; karakter sahnede çözünmez, belirgin durur.
  - *Parameter:* `Rim Light (Area Light, 300 W, 150° açı, arka-kenar)`

### Anti-Patterns to Avoid
- ⚠️ Tüm metal yüzeylerde eşit parlaklık (flat lighting) kullanmak; bu koyu gotik hissiyeti bozar.
- ⚠️ Gölgeleri aşırı açmak (lift artırmak); chiaroscuro etkisi kaybolur ve karakter ağırlığı zayıflar.
- ⚠️ Kırmızı kalp dışında başka doygun renkler eklemek; monokromatik kimlik bozulur.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
