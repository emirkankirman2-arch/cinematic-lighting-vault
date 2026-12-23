---
title: "Blender Hard Surface Ürün Renderi – Chiaroscuro Studio Işıklandırma"
description: "Blender 3D Lighting study: Blender Hard Surface Ürün Renderi – Chiaroscuro Studio Işıklandırma — key/fill 8:1 veya daha yüksek; gölgeler çok derin, parlak alanlar sınırlıdır., Blender 4.x, UE5 Lumen & Remotion CSS/SVG li"
source_id: "Blender_Hard_Surface_TUTORIAL_-_Easy_Modeling_Design_ICqvizv3mbc"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender Hard Surface Ürün Renderi – Chiaroscuro Studio Işıklandırma

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; gölgeler çok derin, parlak alanlar sınırlıdır.`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, sessiz ve kontrollü bir stüdyo ortamında hard-surface nesnenin geometrisini vurgulayan, soğuk ve profesyonel bir teknik estetik yaratarak izleyicide odaklanma ve minimalist bir merak duygusu oluşturur.
- **Emotional Keywords:** `minimalist`, `professional`, `technical`, `calm`, `focused`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler ve neutral tonlama, izleyiciyi sakin tutarken nesnenin formuna yoğunlaşmasını sağlar; sıcaklık eksikliği ise soğuk, endüstriyel bir hassasiyet hissiyeti verir.
- **Atmospheric Reference:** Sinematik bir ürün reklamı veya teknik vizüelleştirme tarzında; anime veya film kareleri gibi duygusal bir hikaye örgüsü yok, ancak chiaroscuro gölge diliyle nesnenin varlığı güçlendirilmiştir.

## 2. Physical Lighting Setup
- **Key Light:** Nesnenin sol-üstten gelen, geniş ve yumuşak bir alan ışığı (Area Light); gölge kenarları yumuşak, form geçişleri net ama sert değil.
- **Fill & Negative Fill:** Dolgu ışığı minimum veya yoktur; negatif dolgu (shadow blocker) gölgeleri derinleştirmek için kullanılmış, kontrastı artırmak için kenarlar karartılmıştır.
- **Rim & Separation:** Arka plandan hafif bir kenar ışığı (rim/kicker) var; nesnenin soluk gri arka planından ayrılmasını sağlar, özellikle sağ kenarda ince bir parlaklık izlenir.
- **Practical Motivation:** Sahne içi görünür bir ışık kaynağı yok; tamamen sanal stüdyo ışıklandırma motivasyonu ile çalışılmıştır.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yok; temiz, boş bir ortamda ışık hüzmesi sadece nesne yüzeylerinde yansıma olarak görünür.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#101010` `#505050` `#909090` `#707070`
- **Shadow Tint:** Soğuk gri / koyu anthracite (#101010) | **Highlight Tint:** Hafif parlak gri (#909090)
- **Harmony:** Monokromatik Gri / Neutral
- **Grading Notes:** Doygunluk neredeyse sıfır; S-curve kontrastı yüksek, gölgeler koyu tutulmuş, parlak alanlar sınırlı ve kontrollü.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %47 daha koyulaştırılmış; derin siyah tonlar baskın.
  - *Gamma (Midtones):* Orta tonlar %56.5 daha koyu; görüntü genel olarak daha karanlık ve yoğun hissettiriyor.
  - *Gain (Highlights):* Parlak alanlar %82 daha açık; sınırlı ama net vurgular oluşturulmuş.
  - *Contrast / S-Curve:* Kontrast aralığı %153 artmış; sert S-curve uygulanmış, gölge-parlak ayrımı keskinleştirilmiş.
  - *Saturation:* Doygunluk değişimi %0.5; renkler neredeyse gri tonlamada kalmış.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) minimum; sadece yüzey yansımaları net.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Boyut 2.0m, Spread 60°, Renk Sıcaklığı 5500K (Blackbody)
- **World & Volume:** World: Nishita Sky (gökyüzü kapalı/siyah), Strength 0.1; Principled Volume Density 0.001 (neredeyse yok), Anisotropy 0.0
- **Compositor:** Glare (Fog Glow) düşük yoğunlukta, Lens Distortion minimum, Color Balance gölgelerde hafif mavi, parlaklarda gri

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.49`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.53) saturate(1.005) brightness(0.969) sepia(0.00)`
- **SVG `feColorMatrix`:** `0.299 0.587 0.114 0 0 0.299 0.587 0.114 0 0 0.299 0.587 0.114 0 0 0 0 0 1.0 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 25% 20%, rgba(144,144,144,0.35) 0%, transparent 65%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.65) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 75% 30%, rgba(144,144,144,0.15) 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.53) saturate(1.005) brightness(0.969) sepia(0.00)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 25% 20%, rgba(144,144,144,0.35) 0%, transparent 65%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 30%, rgba(144,144,144,0.15) 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.65) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yumuşak alan ışığı + negatif dolgu → form vurgusu ve derin gölge**
  - *Effect:* Nesnenin geometrisi öne çıkar, izleyici odaklanır ve teknik hassasiyet hissesi yaratılır.
  - *Parameter:* `Area Light Size ve Power; Shadow Blocking / Negative Fill`
- **Yüksek kontrast S-curve + minimum doygunluk → stüdyo ürün estetiği**
  - *Effect:* Soyut, profesyonel ve soğuk bir görsel dil; duygusal gürültü azaltılır.
  - *Parameter:* `AgX Color Management Contrast; Saturation düğümü`
- **Hafif rim ışığı → arka plan ayrımı**
  - *Effect:* Nesne arka plandan kopar, üç boyutluluk hissi artar.
  - *Parameter:* `Rim Light Strength ve Position (Back/Side)`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak highlight'lar (blown-out highlights) materyal detaylarını kaybeder.
- ⚠️ Sıcak renk tonları (amber/orange) endüstriyel hard-surface hissi bozar.
- ⚠️ Hacimsel sis yoğunluğu arka planı karıştırır ve nesne odaklılığını azaltır.
- ⚠️ Çok fazla dolgu ışığı gölgeleri yumuşatarak kontrastı ve dramatiği ortadan kaldırır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
