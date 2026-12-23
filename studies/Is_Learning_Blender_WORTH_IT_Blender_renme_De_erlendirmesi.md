---
title: "Blender Öğrenme Değerlendirmesi - Chiaroscuro Stüdyo Işıklandırma ve Renk Geçişi"
description: "Blender 3D Lighting study: Blender Öğrenme Değerlendirmesi - Chiaroscuro Stüdyo Işıklandırma ve Renk Geçişi — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Is_Learning_Blender_WORTH_IT_9dERxbCka98"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender Öğrenme Değerlendirmesi - Chiaroscuro Stüdyo Işıklandırma ve Renk Geçişi

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelere batmış, sıcak altın-tonlu bir stüdyo ortamında izleyiciyi merak ve ciddiyet içinde tutar; koyu gölgeler gizlilik ve odaklanma hissini, parlak vurgular ise bilgi ve netlik duygusu yaratır.
- **Emotional Keywords:** `merak`, `ciddiyet`, `odaklanma`, `gizlilik`, `netlik`
- **Tension & Warmth:** Yüksek kontrastlı gölge/ışık dengesi, izleyicide bir tür gerilim ve sıcaklık duygusu oluşturur; koyu gölgeler merak ve gizliliği, sıcak parlak alanlar ise güven ve netliği temsil eder.
- **Atmospheric Reference:** Film noir ve modern YouTube stüdyo estetiğinin birleşimi; koyu gölgeler ve sıcak ışık, dramatik ve profesyonel bir atmosfer yaratır.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-sol, hafif aşağıdan yukarıya doğru gelen, orta sertlikteki ana ışık; 3200K-3500K sıcak tungsten tonunda, konu yüzünü ve elleri vurgular.
- **Fill & Negative Fill:** Sol tarafta zayıf dolgu ışığı veya negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutulur, yüz detayları kısmen gizlenir.
- **Rim & Separation:** Arka tarafta hafif kenar ışığı (rim/kicker) kullanılarak konu arka planından ayrılır, baş ve omuz çizgileri netleşir.
- **Practical Motivation:** Sahne içindeki monitörler, mikrofon ve stüdyo aydınlatması ışık kaynağı motivasyonu sağlar; pratik ışıklar sahnenin gerçekçiliğini artırır.
- **Volumetrics & Atmosphere:** Düşük yoğunlukta hacimsel sis veya toz parçacıkları, ışık hüzmesini hafifçe görünür kılar, stüdyo ortamına derinlik katar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#101030` `#705030` `#F0F0F0` `#501010`
- **Shadow Tint:** Koyu siyah-mavi ve kırmızımsı mor tonlu gölge eğilimi | **Highlight Tint:** Altın-amber ve beyaz parlak alan eğilimi
- **Harmony:** Complementary Teal-Orange / Analogous Warm
- **Grading Notes:** S-curve kontrast eğrisi, filmic rolloff ile parlak alanlar yumuşatılır, gölgeler derinleştirilir; doygunluk orta seviyede tutulur, sıcaklık artırılır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %5 daha koyulaştırıldı, derinlik ve gizlilik hissi artırıldı
  - *Gamma (Midtones):* Orta tonlar %42 daha koyulaştırıldı, konu odaklanma merkezi güçlendirildi
  - *Gain (Highlights):* Parlak alanlar %135 daha parlatıldı, vurgular ve detaylar ortaya çıkarıldı
  - *Contrast / S-Curve:* Kontrast aralığı %74 artırıldı, S-curve sertliği yüksek, dramatik gölge-parlak geçişi oluşturuldu
  - *Saturation:* Doygunluk %4.7 hafifçe artırıldı, renkler canlı tutuldu
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafifçe artırıldı, ışık hüzmesi görünür kılındı

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** 3D Rim + Key Area Rig, Power 165W, Size 1.35m, Spread 52°, Blackbody 3400K (Z-Depth Layered)
- **World & Volume:** World: Nishita Sky, Sun Elevation: 15°, Sun Rotation: 45°, Volume: Principled Volume Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Lift: -0.05, Gamma: 0.95, Gain: 1.15), Vignette

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `4400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.51`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.74) saturate(1.047) brightness(0.86) sepia(0.08)`
- **SVG `feColorMatrix`:** `0.95 0.02 0.01 0 0 0.02 0.92 0.03 0 0 0.01 0.03 0.88 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #F0F0F066 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #F0F0F040 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.74) saturate(1.047) brightness(0.86) sepia(0.08)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #F0F0F066 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #F0F0F040 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrast (8:1+) gölge/ışık dengesi, izleyici odaklanmayı konu üzerine merkezileştirir**
  - *Effect:* Merak, ciddiyet ve gizlilik duygusu yaratır
  - *Parameter:* `Key Light Power ve Size ayarı, Shadow Blocking`
- **Sıcak tungsten ışık (3200-3500K) stüdyo ortamında güven ve netlik hissini artırır**
  - *Effect:* Sıcaklık ve profesyonellik hissi
  - *Parameter:* `Light Color Temperature (Blackbody node)`
- **Kenar ışığı (rim/kicker) konuyu arka planından ayırır, derinlik oluşturur**
  - *Effect:* 3B derinlik ve ayrım algısı
  - *Parameter:* `Rim Light Position ve Strength`
- **Gölgeleri koyu tutmak (lift düşürmek) gizlilik ve dramatiği artırır**
  - *Effect:* Gizlilik, merak ve film noir atmosferi
  - *Parameter:* `Fill Light Strength ve Negative Fill`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak dolgu ışığı gölgeleri kaldırır, dramatiği ve gizliliği yok eder
- ⚠️ Soğuk mavi tonlu ışık sıcak stüdyo atmosferini bozar, duygusal bağ koparır
- ⚠️ Eksik kenar ışığı konuyu arka plana bağlar, derinlik kaybolur
- ⚠️ Aşırı doygunluk renkleri unrealistik kılar, profesyonel görünüm bozulur

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
