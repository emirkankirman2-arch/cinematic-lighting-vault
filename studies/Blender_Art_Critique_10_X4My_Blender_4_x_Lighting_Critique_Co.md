---
title: "Blender 4.x Lighting Critique Compilation — Chiaroscuro & Warm Golden-Hour Study"
description: "Blender 3D Lighting study: Blender 4.x Lighting Critique Compilation — Chiaroscuro & Warm Golden-Hour Study — key/fill 8:1+ yüksek dramatik kontrast oranı; gölgeler derin, parlak alanlar sınırlı ve odaklıdır., Blender 4."
source_id: "Blender_Art_Critique_10_X4MyPj2rPYk"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender 4.x Lighting Critique Compilation — Chiaroscuro & Warm Golden-Hour Study

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast oranı; gölgeler derin, parlak alanlar sınırlı ve odaklıdır.`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölge ve ışığın kırılışlarıyla izleyiciyi sakin ama merak uyandıran bir filmik gecenin içine çeker; gölgeler gizlilik, ışık ise umut ve sıcaklık hissi verir.
- **Emotional Keywords:** `gizem`, `sıcaklık`, `derinlik`, `nostalji`, `dramatik`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (chiaroscuro) izleyicide hafif bir gerilim yaratırken, altın-sarı ışık tonları bu gerilimi yumuşatarak sıcak ve samimi bir atmosfer oluşturur.
- **Atmospheric Reference:** Anime ve sinematik 3D sahne ışıklandırmalarının ortak dilini yansıtır; gölge/ışık dengesi, kare içindeki odak noktasını belirleyerek hikaye anlatımına destek olur.

## 2. Physical Lighting Setup
- **Key Light:** Sağ-üstten gelen, yumuşak ama yönlü bir ana ışık; sert gölgeler oluştururken nesnelerin hacmini vurgular, renk sıcaklığı 3200K–3500K arasında altın-sarı tonunda.
- **Fill & Negative Fill:** Dolgu ışığı minimum tutulur; negatif dolgu (shadow blocker) ile gölgelerin derinliği artırılır, özellikle kare kenarlarında karanlık alanlar korumalı olarak kullanılır.
- **Rim & Separation:** Arka kenardan gelen hafif kenar ışığı (rim/kicker), nesneleri arka planlardan ayırır ve 3 boyutlu hissi artırır; özellikle karakter ve mobilya kenarlarında belirgindir.
- **Practical Motivation:** Pencere ışığı, mum, lamba veya ekran ışığı gibi sahne içi görünür ışık kaynakları ışığın motivasyonunu sağlar; bu kaynaklar ışığın yönünü ve rengini doğrultur.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis veya toz partikülleri ışık hüzmesini görünür kılar; ışınlar (god rays) pencereden veya kapıdan girerek sahneye derinlik katar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#505050` `#101010` `#303030` `#909090` `#D0D0D0`
- **Shadow Tint:** Koyu mavi-siyah ve charcoal tonlu gölgeler, hafif soğuk eğilimli. | **Highlight Tint:** Altın-sarı ve krem tonlu parlak alanlar, sıcak ışık kaynağının yansıması.
- **Harmony:** Complementary Teal-Orange / Analogous Warm; gölgelerin soğukluğu ile parlakların sıcaklığı arasında denge kurulmuştur.
- **Grading Notes:** S-curve kontrast eğrisi ile gölgeler koyulaştırılır, orta tonlar zenginleştirilir; filmic rolloff ile parlak alanlar yumuşak kırılış gösterir, doygunluk %20 üzerinde artırılmıştır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %31 daha koyulaştırılmış; derin siyahlar ve gölge detaylarının korunduğu bir düşüş.
  - *Gamma (Midtones):* Orta tonlar %58 daha koyulaştırılmış; sahne genel olarak daha koyu ve dramatik bir görünüm kazanmıştır.
  - *Gain (Highlights):* Parlak alanlar %32 daha koyulaştırılmış; aşırı parlaklık engellenmiş, highlight'lar kontrollü bir şekilde sarmalanmıştır.
  - *Contrast / S-Curve:* Kontrast aralığı %18 daralmış; S-curve sertliği artırılmış, gölge-parlak ayrımı daha belirgin hale getirilmiştir.
  - *Saturation:* Doygunluk %21.3 artırılmış; renkler daha canlı ve yoğun bir görünüm kazanmıştır.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafifçe artırılmış; ışık kaynaklarının etrafında yumuşak bir parlama efekti mevcut.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Size 2.0m, Spread 60°, Color Temperature 3400K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Elevation 25°, Sun Rotation 45°; Volume: Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Lift: -0.02, Gamma: 0.98, Gain: 1.05), Vignette node

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `4400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.39`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(1.21) brightness(0.86) sepia(0.11)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.30 0.30 0.30 0 0 0.25 0.25 0.25 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(1.21) brightness(0.86) sepia(0.11)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrast (8:1+) gölge/ışık dengesi, izleyiciye dramatik gerilim ve gizem hissi verir.**
  - *Effect:* İzleyici sahnede odaklanır, gölgelerdeki gizem merakı uyandırır.
  - *Parameter:* `Key Light Power / Size / Shadow Bias`
- **Sıcak altın-tonlu ışık (3200K–3500K), samimiyet ve nostalji duygusu yaratır.**
  - *Effect:* Izleyiciye sıcaklık ve rahatlama hissi verir, gölgelerin sertliği yumuşatılır.
  - *Parameter:* `Light Color Temperature / Blackbody node`
- **Kenar ışığı (rim/kicker) nesneleri arka planlardan ayırır ve 3 boyutlu derinlik katar.**
  - *Effect:* Sahne daha canlı ve hacimli görünür, izleyiciye uzamsal derinlik hissi verir.
  - *Parameter:* `Rim Light Position / Energy / Radius`
- **Hacimsel sis (volumetric volume) ışık hüzmesini görünür kılar ve atmosferik derinlik sağlar.**
  - *Effect:* Sahne daha sinematik ve atmosferik olur, izleyici sahnede 'var' hissi duyar.
  - *Parameter:* `Principled Volume Density / Anisotropy`

### Anti-Patterns to Avoid
- ⚠️ Aşırı dolgu ışığı kullanımı gölgelerin derinliğini bozar ve dramatiği azaltır.
- ⚠️ Parlak alanların kırpılması (clipping) highlight detaylarının kaybolmasına neden olur.
- ⚠️ Soğuk ve sıcak ışık kaynaklarının karışık kullanımı renk armonisini bozar.
- ⚠️ Vignette'nin aşırı uygulanması kare kenarlarında doğal olmayan karanlık alanlar oluşturur.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
