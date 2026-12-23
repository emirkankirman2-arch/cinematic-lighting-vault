---
title: "Altın Saat Dağ Manzarası – Sıcak Chiaroscuro"
description: "Natural Daylight & Golden Hour study: Altın Saat Dağ Manzarası – Sıcak Chiaroscuro — key/fill 4:1 – 6:1 (yüksek kontrast ama yumuşak gölge geçişleri), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "69e491e7a70140e9461dabde70987e53"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Altın Saat Dağ Manzarası – Sıcak Chiaroscuro

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `4:1 – 6:1 (yüksek kontrast ama yumuşak gölge geçişleri)`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sıcak, geniş ve huzur verici bir doğa manzarası; altın ışığın dağ ve çayır üzerindeki dokusunu vurgulayarak izleyiciye huzur ve hayranlık duygusu yaşatır.
- **Emotional Keywords:** `huzur`, `hayranlık`, `sıcaklık`, `genişlik`, `nostalji`
- **Tension & Warmth:** Gölgeler derin ama koyu siyaha doğru kaymıyor; parlak alanlar altın sarısı ve amber tonlarında. Bu denge, izleyiciyi rahatlatan ama aynı zamanda dramatik bir ışık-gölge kontrastıyla meşgul eden bir sıcaklık hissiyatı yaratır.
- **Atmospheric Reference:** Hayao Miyazaki tarzı anime manzaralarının ve klasik geniş ekran western filmlerinin altın saat atmosferini anımsatan, romantik ve sahnelendirilmiş bir doğa hissiyatı.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten, yaklaşık 45 derece açıyla gelen, yumuşak ama yönlü bir güneş ışığı. Dağın sağ yüzünü ve çayırın sağ tarafını vurgulayan, altın-amber renk sıcaklığında (yaklaşık 3200-3500K) bir ana ışık.
- **Fill & Negative Fill:** Sol tarafta hafif bir dolgu ışığı var; dağın sol yüzü ve gölgeli kırlangıçlar tamamen siyah kalmıyor, mavi-gri bir ortam ışığıyla doldurulmuş. Negatif dolgu (shadow blocker) kullanımı minimal; gölgeler doğal olarak koyu ama detaylı.
- **Rim & Separation:** Dağın üst kenarları ve bulutların alt kenarlarında hafif bir kenar ışığı (rim) var. Bu, dağın gökyüzünden ayrılmasını ve üç boyutlu derinlik hissi kazandırır.
- **Practical Motivation:** Güneşin doğudan veya batıdan düşük açıda ışınlaması (golden hour). Bulutlar ışığı süzerek yumuşatıyor, bu da sahne için doğal bir difüzör görevi görüyor.
- **Volumetrics & Atmosphere:** Uzak dağlarda hafif bir atmosferik perspektif var; mesafe arttıkça renkler mavi-gri tonlara kayarak derinlik oluşturuyor. Sis veya toz yoğunluğu düşük, ama hava temiz ve hafif bir ışık hüzmesi mevcut.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#503030` `#303030` `#B07050` `#505070` `#7090B0`
- **Shadow Tint:** Koyu mavi-gri ve koyu kahverengi (#303030, #503030) | **Highlight Tint:** Altın sarı ve amber (#B07050, #F0C080)
- **Harmony:** Analogous Warm (sıcak analog) – mavi gökyüzü ile amber/altın tonları arasında hafif bir komplementer gerilim var.
- **Grading Notes:** Orta tonlarda yumuşak bir S-curve kontrast; gölgeler koyu ama detaylı, parlak alanlar kırpılmamış. Doygunluk orta seviyede, filmic rolloff ile doğal bir renk geçişi var.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açılmış, koyu mavi-gri tonlardan koyu kahverengi-yeşil bir tonlama geçişi yapılmış.
  - *Gamma (Midtones):* Orta tonlar amber-altın yönünde sıcaklaştırılmış, çayır ve dağ yüzeyleri daha canlı görünüyor.
  - *Gain (Highlights):* Parlak alanlar (bulutlar, dağın üstü) hafifçe kırpılmamış şekilde parlaklaştırılmış, altın parlaklığı vurgulanmış.
  - *Contrast / S-Curve:* Yumuşak bir S-curve uygulanmış; gölgeler ve beyazlar arasında geniş bir dinamik aralık korumış.
  - *Saturation:* Sıcak tonlarda (sarı, turuncu, kırmızı) hafif doygunluk artışı; mavi gökyüzü doygunluğu korumalı olarak azaltılmış.
  - *Halation / Bloom:* Bulut kenarlarında ve dağın ışınlanan yüzeylerinde hafif bir bloom/halation efekti var; ışığın hafifçe sızması hissediliyor.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık kaynağı, Strength: 3.5, Size: 0.15, Spread: 15°, Color Temperature: 3400K (Blackbody), Position: sağ üst 45°
- **World & Volume:** World: Nishita Sky, Sun Elevation: 20°, Sun Rotation: 135°, Volume: Principled Volume Density 0.002, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1: 0.005, Color Balance (Lift: #2A2A3A, Gamma: #B07050, Gain: #F0E0C0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `3400 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.012`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.45` | Vignette `0.35`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.15) saturate(1.12) brightness(0.98) sepia(0.06) hue-rotate(-2deg)`
- **SVG `feColorMatrix`:** `0.35 0.30 0.15 0 0 0.25 0.45 0.20 0 0 0.10 0.20 0.55 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)`
- **Vignette:** `radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.45) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 70% 25%, #FFAE4240 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.15) saturate(1.12) brightness(0.98) sepia(0.06) hue-rotate(-2deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 70% 25%, #FFAE4240 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.45) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Düşük açıdaki güneş ışığı, yüzey dokularını vurgular ve uzun gölgeler oluşturur.**
  - *Effect:* İzleyiciye zamanın geçişini ve doğanın büyüklüğünü hissettirir; huzur ve hayranlık duygusu yaratır.
  - *Parameter:* `Sun ışık kaynağının Rotation X/Y değerleri (düşük elevation)`
- **Sıcak amber tonlu ana ışık + soğuk mavi gölgeler, doğal bir renk kontrastı yaratır.**
  - *Effect:* Sıcaklık ve huzur hissiyatını artırır; gölgelerin soğukluğu sahnede derinlik ve gerçeklik sağlar.
  - *Parameter:* `World Nishita Sky + Volume Density ile atmosferik perspektif`
- **Bulutlar ışığı süzerek yumuşatır; sert gölgeleri önler.**
  - *Effect:* Sahneye romantik ve rêve gibi bir atmosfer katar; sert kontrastı yumuşatarak izleyiciyi rahatlatır.
  - *Parameter:* `Sun Size ve Spread parametreleri (difüzör etki)`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri tamamen siyaha kırpmak (crushed blacks) – bu da doku detayını ve huzur hissiyatını yok eder.
- ⚠️ Parlak alanları aşırı doygunlaştırmak veya kırpmak – altın ışığın doğal parlaklığı kaybolur.
- ⚠️ Sıcaklık biasını aşırı arttırmak – sahne unrealistik bir turuncu filtresi gibi görünür.
- ⚠️ Vignette'i aşırı güçlü uygulamak – çerçeve kenarları koyulaşarak geniş manzara hissi azalır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
