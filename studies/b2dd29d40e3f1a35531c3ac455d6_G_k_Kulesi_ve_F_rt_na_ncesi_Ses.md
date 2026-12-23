---
title: "Gök Kulesi ve Fırtına Öncesi Sessizlik"
description: "Volumetric Atmosphere & Fog study: Gök Kulesi ve Fırtına Öncesi Sessizlik — key/fill 8:1 veya daha yüksek; yüksek kontrastlı chiaroscuro yapısı., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "b2dd29d40e3f1a35531c3ac455d64550"
category: "volumetric_atmosphere_fog"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [volumetric_atmosphere_fog, lighting, color-grading, blender, unreal-engine, remotion]
---

# Gök Kulesi ve Fırtına Öncesi Sessizlik

> **Category:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 veya daha yüksek; yüksek kontrastlı chiaroscuro yapısı.`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]], [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Yüksek bir kuleye çıkmakla birlikte aşağıdaki karanlık fırtına bulutlarıyla izleyiciye hem merak hem de ciddi bir tehlike hissi veren, sessiz bir beklenti atmosferi.
- **Emotional Keywords:** `beklenti`, `tehlike`, `izolasyon`, `merak`, `dramatik`
- **Tension & Warmth:** Altın-sarı ışıkla ısıtulan alt kısım ve kule, karanlık gri-mavi gölgelerle dolu gökyüzü arasında güçlü bir gerilim yaratır; ısı ve soğuk arasındaki bu kavgada izleyici, güvenli bir noktadan dışarıdaki fırtınayı izler gibi hissetmektedir.
- **Atmospheric Reference:** Hayao Miyazaki veya Makoto Shinkai tarzındaki anime sahne kompozyksiyonunun duygusal ağırlığı; geniş karede tek bir karakterin doğa olaylarına karşı görünürlüğü.

## 2. Physical Lighting Setup
- **Key Light:** Sağ-altdan gelen, düşük açıda ve sert bir güneş ışığı; kule yapısını ve karakteri kenardan vurgulayan, altın-amber renkte bir ana ışık.
- **Fill & Negative Fill:** Gölgelerde çok az dolgu ışığı; büyük karanlık bulutlar negatif dolgu olarak çalışarak kule ve karakterin alt kısmını derin gölgelere sürükler.
- **Rim & Separation:** Karakterin saçı, kıyafet kenarları ve kule üst kenarlarında arka/kenar ışığı (rim light) var; bu, figürü karanlık gökyüzünden ayırarak derinlik sağlar.
- **Practical Motivation:** Gökyüzündeki fırtına bulutlarının aralıklı açıldığı yerlerden sızan güneş ışığı; kule ve karakterin üzerindeki ışığın motivasyonu bu doğal ışık kaynağıdır.
- **Volumetrics & Atmosphere:** Gökyüzündeki yoğun bulutlar ve uzak mesafedeki hafif bir sis/hüzme; ışığın gökyüzünde parladığı ve kule üzerindeki ışık hüzmesi hissi.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#505050` `#705030` `#303050` `#707070`
- **Shadow Tint:** Karanlık gri-mavi ve koyu charcoal gölgeler (#303030, #303050) | **Highlight Tint:** Altın-sarı ve amber parlaklıklar (#705030, #707070)
- **Harmony:** Complementary-ish: Karanlık mavi-gri gölgeler ile altın-amber parlaklıklar arasındaki sıcak-soğuk kontrastı.
- **Grading Notes:** Gölgelerde koyu, doygun olmayan tonlar; parlak alanlarda yumuşak bir S-curve kontrastı ve filmic rolloff; doygunluk orta seviyede, altın tonları öne çıkar.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha derinleştirilmiş, koyu gri-mavi tonlara kaymış; detay kaybı minimumda tutulmuş.
  - *Gamma (Midtones):* Orta tonlar kule ve kırsal manzara üzerinde biraz açıklaştırılmış, tekstur vurgulanmış.
  - *Gain (Highlights):* Parlak alanlar (güneş ışığı, kule kenarları) hafifçe güçlendirilmiş, altın-sarı parlamalar artırılmış.
  - *Contrast / S-Curve:* Güçlü bir S-curve uygulanmış; gölgeler daha koyu, beyazlar daha parlak, orta tonlar korumalı.
  - *Saturation:* Altın ve amber tonlarında hafif doygunluk artışı; gökyüzündeki mavi-gri tonlar doygunlukta azalma göstermiş.
  - *Halation / Bloom:* Güneş ışığının kule kenarlarında ve karakterin kıyafetlerinde hafif bir bloom/halation efekti eklenmiş.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık kaynağı, Strength: 3.5, Size: 0.15, Spread: 15°, Color Temperature: 3200K (Blackbody), Position: sağ-alt-arka açıdan
- **World & Volume:** World: Nishita Sky, Sun Direction: 45° elevation, Volume: Principled Volume Density 0.02, Anisotropy 0.3, sis hüzmesi için
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1: 0.02, Color Balance: gölgelere #303050, parlaklara #FFAE42

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.1) brightness(0.94) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.3 0.4 0.3 0 0 0.2 0.2 0.5 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 25%, #FFAE4266 0%, transparent 70%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(8,10,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 22%, #FFAE4240 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.1) brightness(0.94) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 25%, #FFAE4266 0%, transparent 70%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 22%, #FFAE4240 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(8,10,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Düşük açıdaki sert ana ışık + büyük negatif dolgu (bulutlar) = yüksek kontrastlı gölgeler ve derinlik**
  - *Effect:* İzleyiciye ciddiyet ve beklenti hissini verir; karakterin izolasyonunu vurgular.
  - *Parameter:* `Sun Strength 3.5, World Volume Density 0.02`
- **Kenar ışığı (rim light) ile figürü arkaplanından ayırma**
  - *Effect:* Karakterin görünürlüğünü artırır, dramatik ayrım yaratır.
  - *Parameter:* `Rim Light: Area Light, Strength 2.0, arka-kenar pozisyonu`
- **Altın-sarı parlaklıklar + koyu gri-mavi gölgeler = sıcak-soğuk duygusal kavgası**
  - *Effect:* Güvenlik ve tehlike arasındaki gerilimi hissettirir.
  - *Parameter:* `Color Balance: Lift #303050, Gain #FFAE42`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açıklaştırmak (fill light ile gölgeleri silmek) - bu chiaroscuro gerilimini yok eder.
- ⚠️ Tüm sahneyi eşit olarak aydınlatmak - kule ve karakterin ayrımını kaybeder.
- ⚠️ Gökyüzündeki bulut detaylarını aşırı doygunlaştırmak - doğal fırtına atmosferini bozar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
