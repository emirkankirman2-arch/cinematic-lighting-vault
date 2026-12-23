---
title: "Blender Mario Brick Block Tutorial - Stylized Game Asset Lighting & Material Look-Dev"
description: "Blender 3D Lighting study: Blender Mario Brick Block Tutorial - Stylized Game Asset Lighting & Material Look-Dev — key/fill 8:1 yüksek dramatik kontrast (telemetride High Contrast / Chiaroscuro olarak işaretlenmiştir), B"
source_id: "Blender_2_8_Mario_brick_block_tutorial_GEioWKA80jM"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender Mario Brick Block Tutorial - Stylized Game Asset Lighting & Material Look-Dev

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast (telemetride High Contrast / Chiaroscuro olarak işaretlenmiştir)`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, nostaljik oyun varlıklarının modern 3D üretim sürecini sergileyerek izleyicide merak ve yaratıcı heyecan uyutur; koyu gölgeler ve parlıklı malzemeler arasında dengeli bir ışıklandırma, hem profesyonel akıcılığı hem de oyun dünyasının samimiyetini hissettirir.
- **Emotional Keywords:** `nostalgia`, `curiosity`, `craftsmanship`, `playful`, `technical`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (8:1+) sahnede dramatik bir derinlik yaratırken, neutral renk sıcaklığı ve orta tonların parlatılması izleyiciyi rahat tutar; gölge ve ışık dengesi, oyun varlığının fiziksel varlığını hissettiren bir sıcaklık ve güven duyarı oluşturur.
- **Atmospheric Reference:** Stylized 3D oyun varlığı üretiminin 'behind-the-scenes' hissiyatı; anime veya film sahnesi değil, ancak kare kare ilerleyen iş akışı, izleyiciyi yapım sürecine dahil eden bir sinematik anlatı akışı sunar.

## 2. Physical Lighting Setup
- **Key Light:** Sahne içindeki 3D viewport'ta genellikle üst-sol yönünden gelen, nispeten geniş bir Area ışık kaynağı; sert gölgeler yerine yumuşak kenarlı gölgeler üretir, renk sıcaklığı neutral (yaklaşık 5500-6500K) olarak ayarlanmıştır.
- **Fill & Negative Fill:** Viewport ortam ışığı (World/HDRI) genel dolgu ışığı olarak görev alır; negatif dolgu (shadow blocker) açıkça kullanılmamış olabilir, ancak koyu arka plan gölgelerin kontrastını korumaya yardımcı olur.
- **Rim & Separation:** Masonry tuğla yüzeylerinin kenarlarında hafif bir kenar ışığı (rim/kicker) algılanabilir; bu, tuğla blokunun arka plandan ayrılmasını ve hacimsel görünümünü sağlar.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı yoktur; ışıklandırma tamamen Blender viewport/render ortamında sanal olarak kurulmuştur.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz efekti kullanılmamış; temiz viewport ortamı, malzeme detaylarının net görünmesini odak noktası edinmiştir.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#F0F0F0` `#505050` `#B0B0B0` `#101010`
- **Shadow Tint:** Koyu gri / neredeyse siyah (#101010 - #303030), neutral gölge eğilimi | **Highlight Tint:** Açık gri / beyaz (#F0F0F0), parlak alanlarda hafif gri tonlama
- **Harmony:** Monochromatic Grayscale with Neutral Accent (tuğla kırmızısı sadece bazı karelerde görünür, genel palet gri tonlamalıdır)
- **Grading Notes:** Ton eğrisi orta tonların 14% artırılması ve gölgelerin 24% koyulaştırılmasıyla S-curve kontrastı güçlendirilmiştir; doygunluk sadece %2.6 artırılmış, filmic rolloff hafif bir parlaklık korumasını sağlar.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %24 daha koyulaştırılmış (lift düşürülmüş), gölge detayları daha baskın hale getirilmiştir
  - *Gamma (Midtones):* Orta tonlar %14 daha parlatılmış (gamma yükseltilmiş), malzeme detayları daha net görünmüştür
  - *Gain (Highlights):* Parlak alanlarda değişim yok (%0), highlight kırpılmasını önlemek için gain sabit tutulmuştur
  - *Contrast / S-Curve:* Kontrast aralığı neredeyse sabit (-1.0 delta), ancak S-curve eğrisi gölgeleri aşağı, orta tonları yukarı iterek daha derin bir kontrast hissi yaratmıştır
  - *Saturation:* Doygunluk %2.6 hafifçe artırılmış, renkler çok şişkin olmadan canlı kalmıştır
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) belirgin bir şekilde artırılmamış, temiz malzeme görünümü korunmuştur

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 150-250 W, Size: 1.2-2.0 m, Spread: 90°, Color Temperature: 5500K (Blackbody)
- **World & Volume:** World: Nishita Sky veya HDRI Environment Strength 0.8-1.2; Principled Volume Density: 0 (volumetrik kullanılmıyor)
- **Compositor:** Glare (Fog Glow)Threshold 0.8, Lens Distortion hafif, Color Balance (Lift: #101010, Gamma: #B0B0B0, Gain: #F0F0F0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.12) saturate(1.03) brightness(0.98) sepia(0.02)`
- **SVG `feColorMatrix`:** `0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0 0 0 1 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 25% 20%, rgba(240,240,240,0.35) 0%, transparent 65%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 20% 15%, rgba(240,240,240,0.18) 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.12) saturate(1.03) brightness(0.98) sepia(0.02)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 25% 20%, rgba(240,240,240,0.35) 0%, transparent 65%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 20% 15%, rgba(240,240,240,0.18) 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrast (8:1+) gölgeler, stylized oyun varlığının hacimsel görünümünü ve malzeme detaylarını vurgular**
  - *Effect:* İzleyiciye profesyonel bir 3D üretim akışı ve oyun varlığının fiziksel varlığı hissiyatı verir
  - *Parameter:* `Area Light boyutu ve gücü; Render Engine Cycles, Light Path ayarları`
- **Orta tonların %14 artırılması, tuğla malzemesinin doku detaylarını görünür kılar**
  - *Effect:* Malzeme kalitesi ve el işi duygusu artar; izleyici varlığın dokusunu hissedebilir
  - *Parameter:* `Gamma / Color Balance Midtones; Principled BSDF Roughness ve Normal Map yoğunluğu`
- **Neutral renk sıcaklığı (yaklaşık 5500K), stylized malzemelerin gerçekçi görünmesini sağlar**
  - *Effect:* Renk bozulması olmadan teknik bir bakış açısı sunar; oyun varlığının orijinal renkleri korunur
  - *Parameter:* `Light Color Temperature (Blackbody 5500K); World Environment Strength`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak highlight'lar (gain artışı) tuğla malzemesinin doku detaylarını kırpar ve plastik görünüm yaratır
- ⚠️ Gölgelerin çok fazla açılması (lift yükseltilmesi) yüksek kontrastlı dramatik hissi yıkar, sahnede düzlük oluşur
- ⚠️ Yüksek doygunluk artışı stylized oyun varlığının estetiğini bozar, renkler şişkin ve gerçekçi olmayan görünür
- ⚠️ Hacimsel sis/toz eklemesi viewport temizliğini bozar, malzeme ve modelleme detaylarının görünürlüğünü azaltır

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
