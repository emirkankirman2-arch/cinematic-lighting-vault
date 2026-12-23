---
title: "Renk Sıcaklığının Derinliği ve Karanlıkta Zenginlik"
description: "Neon & Cyberpunk Practical study: Renk Sıcaklığının Derinliği ve Karanlıkta Zenginlik — key/fill 8:1 veya daha yüksek; yüksek dramatik kontrast, gölgelerin baskın olduğu bir kompoziyon., Blender 4.x, UE5 Lumen & Remotion"
source_id: "Seeing_Color_In_A_New_Way_That_Adds_Richness_To_Your_Art_And_Removes_Muddiness_bGbTd4_V9ts"
category: "neon_cyberpunk_practical"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [neon_cyberpunk_practical, lighting, color-grading, blender, unreal-engine, remotion]
---

# Renk Sıcaklığının Derinliği ve Karanlıkta Zenginlik

> **Category:** [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; yüksek dramatik kontrast, gölgelerin baskın olduğu bir kompoziyon.`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Karanlık gölgeler içinde ısıtılmış, intimate ve gizemli bir huzur; izleyici ışığın varlığını gölgenin ağırlığıyla birlikte hissetmekle kalmaz, aynı zamanda renk sıcaklığının duygusal ağırlığını da yüreğinde taşır.
- **Emotional Keywords:** `gizem`, `sıcaklık`, `derinlik`, `intimacy`, `nostalji`
- **Tension & Warmth:** Yüksek kontrastlı karanlık alanlar izleyicide hafif bir gerilim ve bekleme duygusu oluştururken, altın-sarı ışık hüzmesi bu gerilimi yumuşatarak güvenlik ve sıcaklık hissiyatı katar.
- **Atmospheric Reference:** Noir sinemanın karanlık estetiğiyle golden hour ışığının duygusal sıcaklığı birleşmiş bir atmosfer; karelerin gölgeleri boş değil, renkle dolu.

## 2. Physical Lighting Setup
- **Key Light:** Sağ-önden gelen, yumuşak ama yönlü bir ana ışık; geniş bir softbox veya pencereden gelen ışık, 3200-3500K tungsten sıcaklığı, gölgelerin kenarlarını yumuşatırken yüzün sağ tarafını vurgular.
- **Fill & Negative Fill:** Sol tarafta negatif dolgu (bayrak/koruma) kullanılarak gölgeler kasıtlı olarak derinleştirilir; minimum dolgu ışığı ile karanlık alanların detayı korunur ama kontrast bozulmaz.
- **Rim & Separation:** Arka sağdan hafif bir kenar ışığı (rim/kicker), subjekti arka plandan ayırır; saç ve omuz hatlarında ince bir parlaklık çizgisi oluşturur, derinlik hissi katmerler.
- **Practical Motivation:** Sahne içi görünür ışık kaynağı olarak arka planda yumuşak mavi-neon ışık ve ışık ampulü motivasyonu; bu pratik ışıklar renk kontrastını destekler.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis veya toz parçacıkları; ışık ışınlarının görünürlüğünü artırır, atmosferik derinlik ve sinematik hüzme sağlar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#301010` `#D0D0B0` `#303030` `#303050`
- **Shadow Tint:** Derin kirmizi-kahverengi ve koyu mavi karışımı; gölgeler sıfır siyah değil, ısıtılmış karanlık tonlarda. | **Highlight Tint:** Altın-sarı ve krem beyaz; parlak alanlarda ısıtılmış beyaz tonlar, tungsten ışığının doğal yansıması.
- **Harmony:** Complementary-ish Warm-Cool: koyu mavi-gri gölgeler ile altın-sarı parlaklıklar arasında sıcak-soğuk gerilim.
- **Grading Notes:** S-curve kontrastı güçlendirilmiş, gölgeler kıpırdatılmış (lift düşürülmüş), highlight'larda hafif rolloff; doygunluk orta seviyede, renkler kirlilikten arındırılmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %43 daha koyulaştırılmış; derin siyah tonlar daha yoğun, gölge detayı kasıtlı olarak bastırılmış.
  - *Gamma (Midtones):* Orta tonlar %119 daha koyulaştırılmış; sahnede orta tonların ağırlığı artmış, karanlık baskı güçlendirilmiş.
  - *Gain (Highlights):* Parlak alanlar %146 daha koyulaştırılmış; highlight'ların üst sınırı indirilmiş, ışık hüzmesi daha kontrollü.
  - *Contrast / S-Curve:* Kontrast aralığı %76 daralmış; S-curve daha sert, gölgeler ve parlaklıklar arasında keskin geçişler.
  - *Saturation:* Doygunluk %14.4 artmış; renkler daha canlı ama kirlilikten arındırılmış, muddiness kaldırılmış.
  - *Halation / Bloom:* Highlight kenarlarında hafif halation/bloom artışı; ışığın kenarlarında ince bir parlama, film grain hissi.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Dual Area + Mesh Emissive Practicals (Power 180W, Size 0.4m, Spread 45°, Cyan/Magenta Color Mix)
- **World & Volume:** World: Nishita Sky (sun elevation: -10°), Principled Volume Density: 0.02, Anisotropy: 0.3, Strength: 0.8
- **Compositor:** Glare (Fog Glow, threshold 0.8), Lens Distortion (dispersion 0.02), Color Balance (lift: #101010, gamma: #303030, gain: #D0D0B0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `1.8` lux | Source Angle `3.5°` | Temp `7200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.028`
- **Post Process Volume:** EV100 `[-1.8, 1.2]` | Bloom `1.15` | Vignette `0.59`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.76) saturate(1.144) brightness(0.617) sepia(0.08)`
- **SVG `feColorMatrix`:** `0.35 0.15 0.05 0 0 0.1 0.4 0.1 0 0 0.05 0.1 0.6 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.76) saturate(1.144) brightness(0.617) sepia(0.08)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Gölgeleri sıfır siyaha indirmek yerine ısıtılmış karanlık tonlarla boyamak, muddiness'i kaldırır ve derinlik katar.**
  - *Effect:* İzleyici gölgeleri boş değil, dolu ve sıcak hissetir; intimate atmosfer oluşur.
  - *Parameter:* `Color Balance Lift rengini #301010 olarak ayarlama`
- **Yüksek kontrast (8:1+) ile orta tonları kasıtlı olarak koyulaştırmak, ışığın varlığını daha güçlü hissettirir.**
  - *Effect:* Gerilim ve merak duygusu artar, odak noktası netleşir.
  - *Parameter:* `Contrast node factor: 1.76, Gamma correction: 0.85`
- **Kenar ışığı (rim) ile subjekti arka planından ayırmak, 2D kareye 3D derinlik katmerler.**
  - *Effect:* Subjekt canlanır, sahne içinde varlık hissi güçlenir.
  - *Parameter:* `Rim Light: Area Light, Power: 80W, arka sağ 45°, renk: #303050`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri düz siyah (#000000) ile doldurmak; bu muddiness oluşturur ve derinliği öldürür.
- ⚠️ Highlight'ları aşırı beyazlatmak (#FFFFFF); filmic rolloff kaybolur, ışık plastik görünür.
- ⚠️ Doygunluğu aşırı artırmak; renkler kirlilik kazanır, sinematik doğallık kaybolur.
- ⚠️ Tek renk sıcaklığı kullanmak; gölgeler ve parlaklıklar arasında sıcak-soğuk gerilim yoksa sahnede dinamiklik yoktur.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
