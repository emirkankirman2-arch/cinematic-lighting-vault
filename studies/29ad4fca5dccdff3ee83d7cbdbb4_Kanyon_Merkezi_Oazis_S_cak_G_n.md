---
title: "Kanyon Merkezi Oazis – Sıcak Gün Işığı ve Volumetrik Bulutlu Atmosfer"
description: "Natural Daylight & Golden Hour study: Kanyon Merkezi Oazis – Sıcak Gün Işığı ve Volumetrik Bulutlu Atmosfer — key/fill 8:1 yüksek dramatik kontrast (Chiaroscuro), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe"
source_id: "29ad4fca5dccdff3ee83d7cbdbb46804"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Kanyon Merkezi Oazis – Sıcak Gün Işığı ve Volumetrik Bulutlu Atmosfer

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 yüksek dramatik kontrast (Chiaroscuro)`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, geniş kanyon duvarları arasında gizli bir oazisın ışıldayan sıcaklığıyla izleyiciye merak ve huzur duygusu verirken, gölgeli kenarlarda gizemli bir bekleme hissiyatı da yaratır.
- **Emotional Keywords:** `merak`, `huzur`, `gizem`, `epik`, `sıcaklık`
- **Tension & Warmth:** Orta tonların sıcak amber-yeşil dengesi izleyiciyi rahatlatırken, kenarlardaki derin gölgeler ve kanyon duvarlarının koyu kırmızı-kahverengi tonları altta yatan bir gerilim ve keşif isteği üretir.
- **Atmospheric Reference:** Anime ortam sanatı (Makoto Shinkai / Studio Ghibli tarzı) ve epik fantasy dünya kuramı atmosferini hatırlatır; ışığın kanyon duvarlarına yansımasıyla duygusal genişlik hissi yaratılır.

## 2. Physical Lighting Setup
- **Key Light:** Üstten ve sağdan gelen, yüksek açıda (yaklaşık 45-55 derece), yumuşak ama yönlü güneş ışığı; kanyon duvarlarının sağ yüzeylerini sıcak amber (#F0F0D0) ile vurgular, sol yüzeyleri gölgeye bırakır.
- **Fill & Negative Fill:** Gökyüzünden gelen difüz mavi-gri dolgu ışığı gölgeleri hafifçe açar; kanyon duvarları ve dağlık bölümler negatif dolgu olarak çalışarak gölgeleri derinleştirir ve kontrastı artırır.
- **Rim & Separation:** Güneş ışığının kanyon kenarlarından sızdığı kenar ışığı (rim), oazis alanını koyu gölgeli çevreden ayırır ve derinlik hissi oluşturur.
- **Practical Motivation:** Doğal güneş ışığı ve gökyüzü ışığı; kanyon duvarları ve bulutlar ışığı filtreleyerek yumuşatır.
- **Volumetrics & Atmosphere:** Ön plan ve kanyon üstlerinde yoğun volumetrik bulutlar ve hafif sis; ışığın ışınlarını görünür kılar, atmosferik derinlik ve büyüleyici hissiyat ekler.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#505050` `#9090B0` `#303050` `#F0F0D0`
- **Shadow Tint:** Koyu mavi-kahverengi (#303050 / #303030) | **Highlight Tint:** Sıcak sarı-amber (#F0F0D0)
- **Harmony:** Complementary Amber-Blue (sıcak kanyon duvarları ile soğuk gökyüzü/gölgeler)
- **Grading Notes:** Yumuşak S-curve kontrast, filmic rolloff; orta tonlarda doygunluk korumalı, gölgelerde mavi-kahverengi tint, parlak alanlarda amber ışınlanması.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler (#303030/#505050) hafifçe açılmış, detay korumalı derinlik sağlanmış
  - *Gamma (Midtones):* Orta tonlar (#9090B0/#303050) sıcak amber-yeşil dengeli olarak canlandırılmış
  - *Gain (Highlights):* Parlak alanlar (#F0F0D0) bulut ve su yüzeylerinde hafif parlatılmış, kırpılmamış
  - *Contrast / S-Curve:* Yüksek kontrastlı S-curve (8:1+), gölgeler ve parlaklar arasında net ayrım
  - *Saturation:* Yeşil ve amber tonlarda orta seviyede doygunluk artışı, mavi gölgelerde hafif desaturate
  - *Halation / Bloom:* Güneşin kanyon kenarlarından sızdığı noktalarda hafif halation/bloom, ışınlanma efekti

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışığı, Strength: 3.5, Size: 0.15, Spread: 1.2°, Blackbody: 5600K, Position: sağ-üst 45°
- **World & Volume:** World: Nishita Sky, Sun direction eşleşmeli; Principled Volume Density: 0.012, Anisotropy: 0.35, bulutlar için Volume Scatter
- **Compositor:** Glare (Fog Glow) threshold 0.85, Lens Distortion kırpık, Color Balance gölgelere mavi-kahverengi, parlaklara amber

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `11.0` lux | Source Angle `1.2°` | Temp `5600 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.022`
- **Post Process Volume:** EV100 `[-0.5, 2.5]` | Bloom `0.6` | Vignette `0.45`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.22) saturate(1.12) brightness(0.98) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.30 0.40 0.30 0 0 0.25 0.25 0.50 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #F0F0D066 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(12,14,24,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 70% 22%, #F0F0D040 0%, transparent 42%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.22) saturate(1.12) brightness(0.98) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #F0F0D066 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 70% 22%, #F0F0D040 0%, transparent 42%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(12,14,24,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek açıdaki güneş ışığı kanyon duvarlarını tek yönlü vurgular, gölgeli yüzeyler negatif dolgu olarak derinleşir.**
  - *Effect:* İzleyiciye epik genişlik ve gizemli keşif hissiyatı verir.
  - *Parameter:* `Sun Strength 3.5, Size 0.15, Spread 1.2°`
- **Volumetrik bulut ve sis ışığın ışınlarını görünür kılar, atmosferik derinlik artar.**
  - *Effect:* Büyüleyici, rüya gibi bir ortam hissi yaratır.
  - *Parameter:* `Principled Volume Density 0.012, Anisotropy 0.35`
- **Amber-mavi tamamlayıcı renk armonisi, sıcak kanyon duvarları ile soğuk gölgeler arasında gerilim ve denge oluşturur.**
  - *Effect:* Duygusal sıcaklık ve altta yatan gerilim birlikte hissedilir.
  - *Parameter:* `Color Balance gölgelere #303050, parlaklara #F0F0D0`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift aşırı) kanyonun derinlik ve gizem hissinin kaybolmasına neden olur.
- ⚠️ Parlak alanları kırpmak (clip) bulut ve su yüzeylerindeki detayı yok eder.
- ⚠️ Sıcaklık kaymasını aşırı artırmak sahnenin doğal gün ışığı hissiyatını bozar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
