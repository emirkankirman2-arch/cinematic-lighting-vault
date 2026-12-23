---
title: "Godox FV150 Hibrit LED Işıkla Chiaroscuro Portre ve Stüdyo Kurulumu"
description: "Portrait Key / Fill / Rim study: Godox FV150 Hibrit LED Işıkla Chiaroscuro Portre ve Stüdyo Kurulumu — key/fill 8:1 veya daha yüksek; yüksek dramatik kontrast (chiaroscuro)., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lig"
source_id: "How_Can_A_Hybrid_LED_Light_Help_Your_Craft_-_Godox_FV150_0YMwyuEgfos"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# Godox FV150 Hibrit LED Işıkla Chiaroscuro Portre ve Stüdyo Kurulumu

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; yüksek dramatik kontrast (chiaroscuro).`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelik ve tek bir güçlü ana ışıkla izleyiciyi gizli bir odaya çeker; gizlilik, merak ve sakin yoğunluk hissiyatı yaratır.
- **Emotional Keywords:** `gizem`, `sıcaklık`, `derinlik`, `yakınlık`, `dramatik`
- **Tension & Warmth:** Gölgelerin ağır basması ve orta tonların koyu tutulması izleyiciyi sahnenin içine sürükler; ışığın yüzü hafifçe vurduğu bölümlerde sıcak bir bağ kurulduğu hissi oluşur.
- **Atmospheric Reference:** Işık yönü, kontrast oranı ve renk sıcaklığıyla sahnenin ruh hali desteklenir.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-üstten, kamera eksenine yaklaşık 45° açıyla gelen, nispeten geniş ve yumuşak bir hibrit LED ana ışığı; yüzün sağ yarısını açıklar, sol tarafı gölgeye bırakır.
- **Fill & Negative Fill:** Dolgu ışığı çok az veya yoktur; negatif dolgu (siyah bayrak/panel) kullanılarak gölgeler koyu tutulur ve kontrast yüksek tutulur.
- **Rim & Separation:** Arka kenardan hafif bir kenar ışığı (rim/kicker) modelin saç ve omuz hatlarını ayırır; arka planla ayrım sağlanır.
- **Practical Motivation:** Sahne içi mumlar ve stüdyo dışı bir pencere/ışık kaynağı motivasyonu öne sürülür; Godox FV150 bu pratik ışığı taklit eder.
- **Volumetrics & Atmosphere:** Hafif toz/sis hüzmesi var; ışık ışınları görünür olur ve hacimsel derinlik katkısı sağlar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#F0F0F0` `#D0F0F0` `#B0B0B0` `#D0D0D0`
- **Shadow Tint:** Koyu siyah- gri, hafif mavi-gri eğilimli gölgeler | **Highlight Tint:** Sıcak beyaz- pembe tonlu parlaklıklar, cilt tonlarında hafif amber
- **Harmony:** Monochromatik warm-neutral; gölgelerde soğuk gri, parlaklarda sıcak beyaz
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler koyu tutulmuş, orta tonlar kısık, parlaklar hafifçe kırpılmış; filmic rolloff ile doygunluk orta seviyede.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler koyu tutulmuş, lift değeri düşük veya sıfır; shadow luma delta %0.
  - *Gamma (Midtones):* Orta tonlar önemli ölçüde koyulaştırılmış; midtone luma delta -43.5%.
  - *Gain (Highlights):* Parlak alanlar kısıklaştırılmış, highlight luma delta -84.0%.
  - *Contrast / S-Curve:* Kontrast aralığı %78 azaltılmış görünüyor ancak görsel olarak yüksek kontrastlı chiaroscuro hissi korunmuş; S-curve sert.
  - *Saturation:* Doygunluk %10.2 artırılmış; cilt tonları ve ışık kaynakları daha canlı.
  - *Halation / Bloom:* Highlight kenarlarında hafif bloom/halation var; ışık kaynağı etrafında yumuşak parılma.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, güç 150W eşdeğer, boyut 60x60 cm, Spread 60°, Blackbody 5600K (gün ışığı denge) veya 3200K (tungsten sıcaklık), exposure 0.0
- **World & Volume:** World: Nishita güneş ışığı düşük güç; Principled Volume Density 0.02, Anisotropy 0.3, tohumlu sis/toz hüzmesi
- **Compositor:** Glare (Fog Glow) ışık kaynağı etrafında, Lens Distortion hafif, Color Balance gölgelere mavi-gri, parlaklara amber ekleme

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `5400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.5`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.10) brightness(0.88) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #F0F0F055 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 18%, #F0F0F033 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.10) brightness(0.88) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #F0F0F055 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 18%, #F0F0F033 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığı model yüzünden 45° açıyla ve yüksekten yerleştir → yüzün bir yarısı açık, diğer yarısı gölgede kalır.**
  - *Effect:* Gizem ve duygusal derinlik yaratır; izleyici sahnede gizli bir anı görüyor gibi hissetür.
  - *Parameter:* `Area Light Location X/Y/Z, Rotation, Size, Power`
- **Negatif dolgu (siyah panel) gölge tarafına konur → gölgeler daha koyu ve netleşir.**
  - *Effect:* Yüksek kontrastlı chiaroscuro hissi; dramatik gerilim artar.
  - *Parameter:* `Light Path / Shadow Blocker objesi, veya Light Falloff`
- **Arka kenardan hafif rim ışığı eklenir → saç ve omuz hatları arka plandan ayrılır.**
  - *Effect:* Derinlik ve üç boyutluluk algısı; model sahnede çözünmez, öne çıkar.
  - *Parameter:* `Rim Light (Spot/Area) konumu ve Strength`
- **Hacimsel toz/sis eklenir → ışık ışınları görünür olur.**
  - *Effect:* Atmosferik sıcaklık ve sinematik ortam hissiyatı.
  - *Parameter:* `Principled Volume Density, Anisotropy`

### Anti-Patterns to Avoid
- ⚠️ Çoklu eşit güçte dolgu ışığı kullanmak gölgeleri yıkar ve chiaroscuro hissi ortadan kalkar.
- ⚠️ Parlak alanları aşırı açmak highlight detayını kaybeder ve sahnenin koyu atmosferini bozar.
- ⚠️ Sıcaklık denge hatası (mavi gölgelerle amber parlakların karışması) cilt tonlarını doğalsızlaştırır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
