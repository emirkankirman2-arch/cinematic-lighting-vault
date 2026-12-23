---
title: "The Clonger: Lord of Floating Peaks – Epic Fantasy Landscape Lighting"
description: "Cinematic Mood study: The Clonger: Lord of Floating Peaks – Epic Fantasy Landscape Lighting — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "42edb19b8f53e4f95fd0f803b4a315fa"
category: "cinematic_mood"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# The Clonger: Lord of Floating Peaks – Epic Fantasy Landscape Lighting

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, izleyiciyi büyüleyici bir merak ve küçükçe hissettiren epik bir şaşırtma duygusuna kaplar; yüksek dağlar ve geniş boşluk, izole edilmiş karakterlerin doğa karşısındaki sessiz cesaretini vurgular.
- **Emotional Keywords:** `merak`, `şefkat`, `epik`, `izolasyon`, `büyüleyicilik`
- **Tension & Warmth:** Soğuk gölgeler ve parlak gökyüzü arasındaki kontrast, izleyicide hem huzur hem de ufaklık duygusu yarar; gölgeler gizlilik, ışık ise umut ve keşif hissi verir.
- **Atmospheric Reference:** Hayao Miyazaki ve fantasy sinematosu atmosferini anımsatan, hayal gücünü besleyen bir görsel hikaye dili.

## 2. Physical Lighting Setup
- **Key Light:** Yukarıdan ve sağdan gelen, yumuşak ama belirgin bir güneş ışığı; yüksek kaya parçalarının kenarlarını vurgulayan, hafif serin bir ışık kaynağı.
- **Fill & Negative Fill:** Derin kanyon gölgeleri ve negatif dolgu ile gölgeler koyu tutulur; orta tonlar hafifçe aydınlatılır, gölge detayları korunur.
- **Rim & Separation:** Karakterler ve kaya kenarları için arka kenar ışığı (rim light) kullanılır; bu, figürleri arka plandan ayırır ve üç boyutluluk katar.
- **Practical Motivation:** Gökyüzündeki güneş ve bulutların filtrelediği ışık; kanyon içindeki difüz ışık yansımaları da secondary motivation olarak görülebilir.
- **Volumetrics & Atmosphere:** Kanyon içinde hafif sis ve toz parçacıkları; ışık hüzmesi (volumetric lighting) derinlik ve büyüleyici hissi katar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303050` `#507090` `#101010` `#90B0D0` `#7090B0`
- **Shadow Tint:** Serin mavi-gri gölge eğilimi | **Highlight Tint:** Hafif sarımsı beyaz, parlak gökyüzü tonu
- **Harmony:** Analogous Cool (serin mavi-gri tonlar) ve hafif Complementary (gölgelerle parlak alanlar arasındaki kontrast)
- **Grading Notes:** S-curve kontrast ile gölgeler derinleştirilir, parlak alanlar hafifçe kırpılır; filmic rolloff ile doğal bir ton geçişi sağlanır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha derinleştirilmiş, koyu mavi-gri tonlara kaymış
  - *Gamma (Midtones):* Orta tonlar hafifçe koyulaştırılmış, detay koruma odaklı
  - *Gain (Highlights):* Parlak alanlar (gökyüzü, kaya kenarları) hafifçe güçlendirilmiş, parlaklık artmış
  - *Contrast / S-Curve:* Yüksek kontrastlı S-curve uygulanmış, gölge-parlak ayrımı netleştirilmiş
  - *Saturation:* Doygunluk orta seviyede, serin tonlar öne çıkarılmış
  - *Halation / Bloom:* Parlak kenarlarda hafif bloom/halation efekti, ışığın hafif parlaması

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Sun ışık gücü: 5.0, boyut: 0.15, Spread: 1.0°, Kelvin: 5500K (hafif serin)
- **World & Volume:** World: Nishita Sky, Volume: Principled Volume Density 0.012, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (serin gölgeler, hafif sıcak parlaklar)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.1) brightness(0.94) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.45 0.35 0 0 0.35 0.35 0.55 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)`
- **Vignette:** `radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.6) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 70% 25%, #FFAE4240 0%, transparent 50%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.1) brightness(0.94) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 70% 25%, #FFAE4240 0%, transparent 50%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.6) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kaya kenarlarına kenar ışığı (rim light) uygulanırsa figürler arka plandan ayrılır ve derinlik hissi artar.**
  - *Effect:* İzleyiciye epik büyüklük ve izolasyon duygusu verir.
  - *Parameter:* `Rim Light / Back Light Strength ve Angle`
- **Kanyon içinde hacimsel sis (volumetric fog) kullanıldığında ışık hüzmesi oluşur ve atmosferik derinlik katınır.**
  - *Effect:* Büyüleyici, hayal gücünü besleyen bir ortam yaratır.
  - *Parameter:* `Principled Volume Density ve Anisotropy`
- **Serin gölge tonları ve parlak gökyüzü arasındaki kontrast artırıldığında dramatik epik hissim güçlenir.**
  - *Effect:* Ufaklık ve şaşırtma duygusu artar.
  - *Parameter:* `Color Balance (Lift/Gamma/Gain) ve AgX Contrast`

### Anti-Patterns to Avoid
- ⚠️ Gölgelerin aşırı açık olması epik kontrastı ve dramatiği bozar.
- ⚠️ Sıcak renk baskısı serin fantasy atmosferini bozar.
- ⚠️ Aşırı doygunluk doğal görünümü kaybeder ve çizgi film gibi bir hissi verir.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
