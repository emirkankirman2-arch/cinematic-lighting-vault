---
title: "Ghostbusters Courtroom Ghost & Wire Drag – Practical VFX Lighting & Color Analysis"
description: "Cinematic Mood study: Ghostbusters Courtroom Ghost & Wire Drag – Practical VFX Lighting & Color Analysis — key/fill 8:1 veya daha yüksek; yüksek dramatik kontrast, gölgelerin baskın olduğu bir chiaroscuro yapısı oluşturu"
source_id: "VFX_Artists_React_to_Bad_Great_CGi_46_QzT3SoBfEaQ"
category: "cinematic_mood"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Ghostbusters Courtroom Ghost & Wire Drag – Practical VFX Lighting & Color Analysis

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; yüksek dramatik kontrast, gölgelerin baskın olduğu bir chiaroscuro yapısı oluşturur.`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelikli bir mahkeme salonunda gölge ve parlak ışık kirişleri arasında sarsıcı bir gerilim ve gizem hissiyatı yaratıyor; izleyici hem nostaljik merak hem de korku dolu bekleme içinde kalıyor.
- **Emotional Keywords:** `gizem`, `gerilim`, `nostalji`, `sürrealizm`, `korku`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (chiaroscuro) izleyicide uyarı ve rahatsızlık duygusu oluştururken, ısıtılmış orta tonlar ve sarmal ışık kirişleri sahneye bir cinayet sahnesi benzeri sıcaklık ve dramatik yoğunluk katar.
- **Atmospheric Reference:** Klasik 80'lerin başı film estetiği; pratik efektlerin fiziksel kırılma ve yansıma özellikleri, modern CGI'nin eksik olduğu bir organic, tattılabilir gerçeklik hissiyatı verir.

## 2. Physical Lighting Setup
- **Key Light:** Sahnenin sol üstünden gelen, yüksek açıda ve oldukça sert bir ana ışık; mahkeme salonunun mimari detaylarını vurgularken gölgeleri derinleştirir, renk sıcaklığı yaklaşık 3200K (tungsten) civarında.
- **Fill & Negative Fill:** Dolgu ışığı çok sınırlıdır; negatif dolgu (shadow blocker) kullanılarak gölgeler kasıtlı olarak koyu tutulur, bu da sahneye tiyatrocu bir kirlilik ve gizem katır.
- **Rim & Separation:** Fantazma karakterlerinin kenarlarında hafif bir kenar ışığı (rim/kicker) mevcut; bu, gölgeli arka planlardan ayırarak sürreal bir ayrım sağlar ve karakterlerin üç boyutluluğunu vurgular.
- **Practical Motivation:** Sahne içindeki duvar lambaları (sconces) ve tavan armatürleri ışık kaynağı motivasyonu sağlar; bu pratik ışıklar, sahnedeki gölgelerin doğal bir ışık kaynağından geldiği izlenimini oluşturur.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis veya toz partikülleri ışık kirişlerini görünür kılar; bu, mahkeme salonunun havasını daha yoğun ve sinematik kılar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#F0F0F0` `#303030` `#505050` `#909090`
- **Shadow Tint:** Koyu charcoal / siyah, hafif mavi-gri eğilimli | **Highlight Tint:** Beyaz / hafif krem, ışık kirişlerinde parlak beyaz
- **Harmony:** Monochromatik gri-tonlama (achromatic) ile hafif tungsten sıcaklığı
- **Grading Notes:** S-curve kontrast eğrisi yüksek; gölgeler kırpılmış, parlak alanlar daraltılmış; doygunluk düşük, filmic rolloff ile klasik film görünümü hedeflenmiştir.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler (Lift) neredeyse değişmemiş (0.0 delta), koyu tonlar korundu
  - *Gamma (Midtones):* Orta tonlar (Gamma) ciddi şekilde koyulaştı (-79.5% luma delta), sahne daha koyu ve dramatik hale getirildi
  - *Gain (Highlights):* Parlak alanlar (Gain) büyük oranda koyulaştı (-92.0% luma delta), highlight detayı azaltıldı
  - *Contrast / S-Curve:* Kontrast aralığı %42 azaltıldı, S-curve daha sertleşti, gölge-parlak ayrımı güçlendirildi
  - *Saturation:* Doygunluk %6.7 arttı, hafif renk canlılığı eklendi
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) artırıldı, ışık kirişlerinin etrafında hafif bir parlama efekti mevcut

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 150W, Size: 1.2m, Spread: 45°, Color Temperature: 3200K (Blackbody), Position: Sol üst, Yüksek açı
- **World & Volume:** World: Nishita Sky (düşük güneş açısı), Principled Volume Density: 0.02, Anisotropy: 0.3, Toz/sis hacmi için
- **Compositor:** Glare (Fog Glow), Lens Distortion (hafif), Color Balance (shadows: #101010, highlights: #F0F0F0), Vignette node

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.5`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.42) saturate(1.067) brightness(0.802) sepia(0.08)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1.18 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 25% 15%, #F0F0F044 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.72) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 30% 20%, #F0F0F033 0%, transparent 35%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.42) saturate(1.067) brightness(0.802) sepia(0.08)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 25% 15%, #F0F0F044 0%, transparent 60%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 30% 20%, #F0F0F033 0%, transparent 35%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.72) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek açıda sert ana ışık + sınırlı dolgu → Derin gölgeler ve dramatik kontrast**
  - *Effect:* İzleyicide gerilim, gizem ve uyarı duygusu oluşturur
  - *Parameter:* `Area Light Power 150W, Size 1.2m, Spread 45°, Fill Light düşük veya yok`
- **Negatif dolgu (shadow blocker) ile gölgeleri kasıtlı koyutlama**
  - *Effect:* Sahneye tiyatrocu kirlilik ve sürreal bir atmosfer katar
  - *Parameter:* `Light Path / Light Blocker objeleri, veya ışığın sadece belirli alanlara çarpması için Mask kullanımı`
- **Kenar ışığı (rim) ile fantazma karakterlerini arka planlardan ayırma**
  - *Effect:* Sürreal ayrım ve üç boyutluluk hissiyatı, izleyicinin odaklanmasını sağlar
  - *Parameter:* `Rim Light (Area veya Spot), Power 60W, Color: #F0F0F0, Position: Karakterin arkasından`
- **Pratik duvar lambaları (sconces) ışık motivasyonu sağlar**
  - *Effect:* Doğal ışık kaynağı izlenimi, sahneye gerçeklik ve organic his katar
  - *Parameter:* `Practical Light objeleri (Emissionshader), Sahne içi görünür armatürlerle eşleşmeli`
- **Hafif hacimsel sis/toz ile ışık kirişlerini görünür kılma**
  - *Effect:* Hava yoğunluğu ve sinematik derinlik, izleyiciyi sahnede tutar
  - *Parameter:* `Principled Volume Density 0.02, Anisotropy 0.3`

### Anti-Patterns to Avoid
- ⚠️ Tüm sahneye eşit dağıtılmış yumuşak ışık kullanmak (chiaroscuro etkisini yok eder)
- ⚠️ Gölgeleri aşırı açmak / lift değerini yükseltmek (dramatik gerilimi bozar)
- ⚠️ Parlak alanları aşırı açmak (highlight detayı kaybolur, filmic rolloff bozulur)
- ⚠️ Pratik ışık kaynaklarını (sconces) görmezden gelmek (ışık motivasyonu zayıflar)
- ⚠️ Aşırı doygunluk eklemek (klasik film estetiği bozulur, modern CGI görünümü çıkar)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
