---
title: "Norman Bonney Meet the Gaffer – Interview Key Light & Mixed Practical Walkthrough"
description: "Cinematic Mood study: Norman Bonney Meet the Gaffer – Interview Key Light & Mixed Practical Walkthrough — key/fill 8:1+ yüksek dramatik kontrast, gölgeler koyu ama detay kaybetmez., Blender 4.x, UE5 Lumen & Remotion CSS/"
source_id: "373__Lighting_Walkthrough_with_DP_Norman_Bonney_fzsPXE7wiw8"
category: "cinematic_mood"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Norman Bonney Meet the Gaffer – Interview Key Light & Mixed Practical Walkthrough

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast, gölgeler koyu ama detay kaybetmez.`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, soğuk gün ışığıyla sıcak tungsten pratik ışıklarını karıştıran, sezgisel ve intim bir mülakat atmosferi yaratıyor; gölgeler derin ama agresif değil, izleyici konuştuğun kişiyle doğrudan bağlantı kurma hissiyle kalıyor.
- **Emotional Keywords:** `intim`, `profesyonel`, `sıcak`, `gizemli`, `ağırlıklı`, `doğal`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (8:1+) dramatik ağırlık katarken, 4400K denge ve tungsten pratikleri yüz tonunda sıcaklık sağlar; bu, izleyiciyi hem meraklı hem de rahat tutar.
- **Atmospheric Reference:** Modern belgesel mülakat sinematografisi; shallow depth of field arka planı yumuşatarak odak noktasını konuştuğun kişiye sabitler, Interotron ile kamera gözlüğü doğrultusu kişisel bağ kurar.

## 2. Physical Lighting Setup
- **Key Light:** Godox F800R, 6x6 difüzör üzerinden, konunun solundan (kamera sağından) hafif açıyla, geniş ve yumuşak ana kaynak; 4400K denge, geniş kaynak sayesinde gölge kenarları yumuşak.
- **Fill & Negative Fill:** Dolgu ışığı minimum; arka plan ve kenarlarda blackout bayraklarıyla negatif dolgu kullanılarak gölgeler koyu tutulur, masa siluet olarak bırakılır.
- **Rim & Separation:** Nanlite 240CL Pavoslam + Manfrotto Megaboom arka kenar ışığı (hair/rim light), konunun baş omuzlarını arka plandan ayırır; her iki kişilik kurulumda da aynı mantık uygulanır.
- **Practical Motivation:** Arka planda tungsten lambalar (2900K) ve dışarıdan gelen gün ışığı; 4400K denge sayesinde gün ışığı biraz daha mavi, tungsten ise daha yumuşak görünür, iki kaynak birbirini baskılamaz.
- **Volumetrics & Atmosphere:** Yoğun hacimsel sis yok; oda ortamında hafif toz/nem hüzmesi olabilir, ama ana odak net ve temiz kalır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#505050` `#909090` `#707070`
- **Shadow Tint:** Koyu gri / neutral gölge, hafif mavi tepe | **Highlight Tint:** Hafif amber/tungsten ışınlanma, parlak alanlarda ışınlanma sınırlı
- **Harmony:** Analogous Warm-Cool (tungsten 2900K + gün ışığı 5600K karışımı, 4400K denge)
- **Grading Notes:** Orta tonlar koyulaştırılmış (-55% luma delta), gölgeler daha da koyu (-11%), parlaklar hafif açı (+12%), doygunluk biraz düşürülmüş (-10.7%), sıcaklık hafif artmış (+5.4 warmth), S-curve kontrast yumuşak ama belirgin.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler -11% daha koyu, lift düşürülmüş, siyah tonlar derinleşmiş
  - *Gamma (Midtones):* Orta tonlar -55% daha koyu, gamma eğrisi altına çekilmiş, sahnede ağırlık hissi
  - *Gain (Highlights):* Parlak alanlar +12% daha açık, gain hafif artmış, highlight ayrıcalığı sınırlı
  - *Contrast / S-Curve:* Kontrast aralığı -27% daralmış ama genel tier High Contrast / Chiaroscuro (8:1+), S-curve orta tonlarda sert, gölgelerde yumuşak
  - *Saturation:* Doygunluk -10.7% düşürülmüş, renkler daha mat ve filmic
  - *Halation / Bloom:* Highlight kenar parlaması/halation minimum, pratik tungsten kaynaklarında hafif bloom olabilir

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 800W, Size 1.8m x 1.8m (6x6 difüzör simülasyonu), Spread 60°, Color Temperature 4400K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun elevation 30°, Strength 1.0; Volume: Principled Volume Density 0.002, Anisotropy 0.3 (hafif ortam hüzmesi)
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1 0.02, Color Balance lift gamma gain hafif soğutma, Vignette radius 0.75

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.89) brightness(0.94) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.95 0 0 0 0 0 0.95 0 0 0 0 0 0.95 0 0 0 0 0 1.05 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.89) brightness(0.94) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Shallow depth of field arka plan detaylarını yumuşatarak odak noktasını konuya sabitler ve ışık hatalarını maskeleyebilir.**
  - *Effect:* İzleyicinin dikkati konuştuğun kişiye yoğunlaşır, intim ve profesyonel his yaratır.
  - *Parameter:* `Camera Depth of Field, f-stop 1.2-2.8, Focus Distance konu mesafesi`
- **4400K denge, tungsten (2900K) ve gün ışığı (5600K) karışımında iki kaynağı da yumuşatır, hiçbirinin ötekini baskılamamasını sağlar.**
  - *Effect:* Doğal ve dengeli bir ışık ortamı, izleyiciyi rahatsız etmez, sıcak-soğuk denge hissi verir.
  - *Parameter:* `World Color Temperature 4400K, Light Temperature Mix 2900K/5600K`
- **Arka kenar ışığı (rim/hair light) konuyu arka plandan ayırır, derinlik ve ayrım sağlar.**
  - *Effect:* Konu arka plandan kopar, 3 boyutlu his ve profesyonel görünüm kazanır.
  - *Parameter:* `Rim Light Area/Spot, Power 240W, Position arka üst, Angle 150°`
- **Negatif dolgu (blackout/bayrak) gölgeleri koyu tutar, kontrastı artırır ve masa gibi öğeleri siluete dönüştürür.**
  - *Effect:* Dramatik ağırlık ve gizem, odak noktası netleşir, gereksiz detaylar gölgeye çekilir.
  - *Parameter:* `Light Path Blocker / Flag objesi, Light Falloff koyu gölge`

### Anti-Patterns to Avoid
- ⚠️ Ana ışığı çok yakın ve sert kullanmak (gölge kenarları keskin olur, cilt detayları kötü görünür).
- ⚠️ Arka planı çok açık bırakmak (konu ile arka plan karışır, odak kaybolur).
- ⚠️ Tungsten ve gün ışığı dengeyi ayarlamamak (renk kayması, cilt tonları doğal görünmez).
- ⚠️ Rim ışığı eksik bırakmak (konu arka plana çöker, derinlik kaybolur).
- ⚠️ Doygunluğu aşırı artırmak (video belgesel estetiğini bozar, plastik görünüm olur).

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
