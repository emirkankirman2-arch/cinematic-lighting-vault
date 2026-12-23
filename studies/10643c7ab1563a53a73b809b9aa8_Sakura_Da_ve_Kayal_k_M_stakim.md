---
title: "Sakura Dağı ve Kayalık Müstakim Köy - Sinematik Doğa Işıklandırma"
description: "Cinematic Mood study: Sakura Dağı ve Kayalık Müstakim Köy - Sinematik Doğa Işıklandırma — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "10643c7ab1563a53a73b809b9aa824d3"
category: "cinematic_mood"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Sakura Dağı ve Kayalık Müstakim Köy - Sinematik Doğa Işıklandırma

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gizemli ve kutsal bir huzur hissiyatı yaratarak izleyiciyi bir hayalet hikayesine dalışa çağırıyor; gölgeler içinde saklı bir dünyanın keşfedilmesini bekleyen bir sessizlik var.
- **Emotional Keywords:** `gizem`, `huzur`, `kutsal`, `hayalperest`, `melankoli`
- **Tension & Warmth:** Derin gölgeler ve parlak gökyüzü arasındaki yüksek kontrast, izleyiciyi aynı anda merak ve huzur arasında sarsıyor; sıcak pembe sakura ve soğuk mavi gölgeler duygusal dengeyi koruyor.
- **Atmospheric Reference:** Hayao Miyazaki ve Makoto Shinkai tarzındaki anime atmosferinin sinematik karşılığı; doğanın kutsallığı ve insan yapısının doğayla birleştiği bir fantasy manzarası.

## 2. Physical Lighting Setup
- **Key Light:** Gökyüzünden gelen yüksek açıda, yumuşak ve geniş bir ana ışık; merkezi kayalık ve köyü vurgulayan, hafif sarımsı beyaz renkte, sert gölgeler oluşturan ama difüze bir ışık.
- **Fill & Negative Fill:** Sol taraftaki koyu kayalıklar negatif dolgu olarak çalışıyor; gölgeleri daha da koyulaştırarak derinlik ve gizem katıyor, dolgu ışığı minimumda tutuluyor.
- **Rim & Separation:** Sağ taraftaki sakura ağaçları ve kayalık kenarlarında hafif bir kenar ışığı (rim light) var; bu ışık nesneleri arka planından ayırıyor ve üç boyutluluk katıyor.
- **Practical Motivation:** Gökyüzündeki ışık kaynağı (güneş/ay) ve sakura ağaçlarının pembe parlaklığı; su yüzeyindeki yansımalar da ışığın doğal bir parçası olarak görülebiliyor.
- **Volumetrics & Atmosphere:** Dağların arkasındaki sisli ve bulutlu atmosfer; hacimsel sis ışığın ışınlarını görünür kılıyor, özellikle merkezi kayalık ve köy etrafında ışık hüzmesi var.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#101010` `#303050` `#505050` `#301010`
- **Shadow Tint:** Derin mavi-siyah ve koyu yeşil gölgeler | **Highlight Tint:** Sarımsı beyaz ve pembe parlak alanlar
- **Harmony:** Complementary Pembe-Mavi / Analogous Warm-Cool
- **Grading Notes:** S-curve kontrast eğrisi, gölgelerde derinlik, parlak alanlarda hafif rolloff; doygunluk orta seviyede, pembe sakura tonları vurgulanmış, filmic rolloff uygulanmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha derinleştirilmiş, koyu mavi-siyah tonlar artmış
  - *Gamma (Midtones):* Orta tonlar hafifçe koyulaştırılmış, detay koruma artmış
  - *Gain (Highlights):* Parlak alanlar (gökyüzü, su yansımaları) daha parlak ve netleştirilmiş
  - *Contrast / S-Curve:* Yüksek kontrast S-curve, gölge-parlak ayrımı güçlendirilmiş
  - *Saturation:* Pembe sakura ve yeşil bitki tonları artırılmış, mavi gölgeler korumaya alınmış
  - *Halation / Bloom:* Gökyüzü ve su yüzeyinde hafif bloom/halation eklenmiş, ışık hüzmesi artmış

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Güç: 1500W, Boyut: 4.0m, Spread: 60°, Renk: 5600K (Daylight)
- **World & Volume:** World: Nishita Sky, Volume: Principled Volume Density 0.015, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Shadows: #101010, Highlights: #FFF5E6)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `5600 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.022`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.55` | Vignette `0.45`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.18) brightness(0.94) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.95 0.05 0.02 0 0 0.03 0.92 0.05 0 0 0.01 0.04 0.98 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 50% 15%, #FFF5E666 0%, transparent 65%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,24,0.65) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 50% 20%, #FFD1DC40 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.18) brightness(0.94) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 15%, #FFF5E666 0%, transparent 65%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 20%, #FFD1DC40 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,24,0.65) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek açıda gelen ana ışık + derin gölgeler = gizem ve huzur**
  - *Effect:* İzleyiciyi kutsal bir mekana dalışa çağırıyor
  - *Parameter:* `Area Light Position + Shadow Softness`
- **Kenar ışığı (rim light) = nesne ayırımı ve derinlik**
  - *Effect:* Sahneye üç boyutluluk ve sinematik kalite katıyor
  - *Parameter:* `Rim Light Strength + Radius`
- **Hacimsel sis = ışığın görünürlüğü ve atmosfer**
  - *Effect:* Hayalperest ve gizemli ortam yaratılıyor
  - *Parameter:* `Principled Volume Density`

### Anti-Patterns to Avoid
- ⚠️ Gölgelerin aşırı açık olması gizemi ortadan kaldırır
- ⚠️ Pembe sakura tonlarının aşırı doygunluğu doğallığı bozar
- ⚠️ Tüm sahne eşit şekilde aydınlatıldığında kontrast ve derinlik kaybolur

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
