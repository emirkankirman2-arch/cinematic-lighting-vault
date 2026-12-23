---
title: "DaVinci Resolve Fairlight Kurs Tanıtım Sahnesi – Stüdyo Chiaroscuro Işıklandırma"
description: "Color Grading & Look-Dev study: DaVinci Resolve Fairlight Kurs Tanıtım Sahnesi – Stüdyo Chiaroscuro Işıklandırma — key/fill 8:1 veya daha yüksek, yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighti"
source_id: "Beginners_Guide_to_Resolve_FAIRLIGHT_Audio_-_introducing_a_course_by_Jason_Yadl__58KtrJwtbs"
category: "color_grading_lookdev"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [color_grading_lookdev, lighting, color-grading, blender, unreal-engine, remotion]
---

# DaVinci Resolve Fairlight Kurs Tanıtım Sahnesi – Stüdyo Chiaroscuro Işıklandırma

> **Category:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek, yüksek dramatik kontrast`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, koyu gölgeler ve kontrollü parlak alanlarla izleyiciyi odaklanmış, profesyonel ve biraz gizemli bir stüdyo ortamına çeker; karanlık arka plan, konu üzerinde merceğe alınmış ışıkla yetkinlik ve güven hissini uyandırır.
- **Emotional Keywords:** `yetkinlik`, `odaklanma`, `gizem`, `profesyonellik`, `sıcaklık`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (8:1+) izleyicide hafif bir gerilim yaratırken, orta tonlardaki sıcak tonlama ve yüz ışığı bu gerilimi yumuşatarak güven ve yakınlık hissi oluşturur.
- **Atmospheric Reference:** Sinema noir stilisasyonunun modern bir stüdyo versiyonudur; koyu arka plan ve kenar ışığıyla konu ayrılır, bu da film anlatısında 'araştırma' veya 'uzman' karakterine ait atmosferi çağırıştırır.

## 2. Physical Lighting Setup
- **Key Light:** Konunun yüzünün sağ tarafından (kamera sağı) yaklaşık 45 derece açıyla gelen, yumuşak ama yönlü bir ana ışık; renk sıcaklığı yaklaşık 3200-3500K, hafif amber/inceli tonlama.
- **Fill & Negative Fill:** Sol tarafta çok zayıf bir dolgu ışığı veya negatif dolgu (shadow blocker) kullanılarak gölgeler tamamen sıfırlanmaz, derinlik korunur; dolgu oranı düşük, gölge detayı kısmen gizlenir.
- **Rim & Separation:** Arka kenardan gelen hafif bir kenar ışığı (rim/kicker), konunun baş ve omuz çizgisini arka plandan ayırır; bu ışık daha serin (5600K-ish) bir mavi-gri tonunda olabilir, ayrımı güçlendirir.
- **Practical Motivation:** Arka planda monitörlerin ekran parlaması ve stüdyo ışığı kaynağı olarak görünen küçük LED paneller, ışığın sahne içinde motive edilmiş gibi görünmesini sağlar.
- **Volumetrics & Atmosphere:** Hacimsel sis yok, ancak stüdyo ortamında hafif bir toz/nem hissi olabilir; ışık hüzmesi minimum, gölgeler keskin tutulur.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#909090` `#F0F0F0` `#101030`
- **Shadow Tint:** Koyu mavi-siyah (#101030 eğilimi), serin gölge tadı | **Highlight Tint:** Hafif amber-beyaz (#F0F0F0), sıcak parlaklar
- **Harmony:** Complementary-ish: Serin gölgeler (#101030) ile sıcak orta tonlar (#909090/#F0F0F0) arasında zengin kontrast
- **Grading Notes:** S-curve kontrastı güçlendirilmiş, gölgeler derinleştirilmiş, orta tonlar hafifçe açılmış, filmic rolloff ile parlak alanlarda ince bir kırılma var; doygunluk kısmen kısılmış (-37%), renk paleti kısıtlanmış ve sinematik.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler (%63 piksellik gölge yoğunluğu) önceki hali kıyasla daha derinleştirilmiş, lift değeri düşürülmüş, gölge detayı kısmen gizlenmiş.
  - *Gamma (Midtones):* Orta tonlar (%26.8) önceki hali kıyasla %104 oranında önemli ölçüde açılmış, yüz detayı ve arayüz öğeleri daha görünür hale getirilmiş.
  - *Gain (Highlights):* Parlak alanlar (%10.2) %36 oranında hafifçe kısılmış, aşırı parlaklık engellenmiş, highlight rolloff yumuşatılmış.
  - *Contrast / S-Curve:* Kontrast aralığı %40 azalmış olsa da genel S-curve sertliği yüksek; gölgeler ve beyazlar arasındaki mesafe genişletilmiş, koyu-dolu his.
  - *Saturation:* HSV Saturation delta: -37.0% (Selective vibrance)
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) minimum, stüdyo temizliği korundu, parlak alanlarda ince bir parlama var ancak aşırı değil.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, güç 150W, boyut 1.2m x 0.8m, Spread 60 derece, Blackbody 3400K, konum: konu sağ-ön, 45 derece
- **World & Volume:** World: Nishita Sky, güneş yüksekliği -10 derece (gece/stüdyo), Principled Volume Density 0.001, Anisotropy 0.0 (sis yok, temiz ortam)
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k=0.02, Color Balance (Lift: #0A0A1A, Gamma: #5A5A5A, Gain: #F0F0F0), Vignette node ile kenar karartma

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.2°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.59`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.63) brightness(0.96) sepia(0.08)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.63) brightness(0.96) sepia(0.08)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrast (8:1+) gölge derinliği, izleyiciyi konuya odaklar ve arka planı gizler.**
  - *Effect:* Gizem ve yetkinlik hissini artırır, dikkat dağıtıcı unsurları azaltır.
  - *Parameter:* `Key Light Strength 150W, Fill Strength 20W, Negative Fill kullanımı`
- **Kenar ışığı (rim) konuyu arka planından ayırır ve 3 boyutluluk verir.**
  - *Effect:* Derinlik algısını artırır, sahnede 'çıkma' hissi yaratır.
  - *Parameter:* `Rim Light: Area Light, arka-kenar, 5600K, güç 80W`
- **Orta tonları açmak yüz detayını ve arayüz okunabilirliğini korur.**
  - *Effect:* Güven ve yakınlık hissi, profesyonel görünüm.
  - *Parameter:* `Fill Light yumuşak, büyük difüzör, konu sol-ön`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift yükseltmek) chiaroscuro duygusunu ve stüdyo gizemini yok eder.
- ⚠️ Parlak alanları kırpmadan yüksek gain kullanmak highlightlarda detay kaybına yol açar.
- ⚠️ Doygunluğu artırmak sahneden sinematik mat görünümü kaldırır, 'video' gibi bir his verir.
- ⚠️ Sıcaklığı aşırı serinlemek yüz tonlarını cansızlaştırır, izleyici bağını zayıflatır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
