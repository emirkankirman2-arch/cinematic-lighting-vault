---
title: "Perfect Skin Tones – DaVinci Resolve & Premiere Pro Color Grading Tutorial"
description: "Color Grading & Look-Dev study: Perfect Skin Tones – DaVinci Resolve & Premiere Pro Color Grading Tutorial — key/fill 4:1 – orta seviyede dramatik kontrast, cilt tonlarının ayrıntılarını koruyacak kadar yumuşak., Blender"
source_id: "The_Simplest_Way_to_Perfect_Skin_Tones_A-PP68XgQng"
category: "color_grading_lookdev"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [color_grading_lookdev, lighting, color-grading, blender, unreal-engine, remotion]
---

# Perfect Skin Tones – DaVinci Resolve & Premiere Pro Color Grading Tutorial

> **Category:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `4:1 – orta seviyede dramatik kontrast, cilt tonlarının ayrıntılarını koruyacak kadar yumuşak.`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, izleyiciyi profesyonel bir renk iş akışına davet eden, güven verici ve eğitici bir sakinlik hissiyatı yaratıyor; koyu arayüz ve odaklı ışıklandırma ise sinematik bir odaklanma duygusu oluşturuyor.
- **Emotional Keywords:** `güven`, `netlik`, `doğallık`, `sinematik odak`, `eğitici sakinlik`
- **Tension & Warmth:** Gölgelerin baskın olduğu koyu ortam, izleyicinin ekrandaki cilt tonlarına odaklanmasını sağlar; sıcaklık dengesi nötr kalarak ciltlerin doğal ve kremi görünmesini destekler.
- **Atmospheric Reference:** Renk sınıflandırma eğitimi olarak, film animesi veya sinematik bir klipten ziyade teknik bir bakış açısıyla hazırlanmış, ancak cilt tonlarının 'güzel ve kremi' görünmesi hedefi ile sinematik hassasiyet taşıyor.

## 2. Physical Lighting Setup
- **Key Light:** Öğretmenin yüzüne hafif bir ana ışık, kamera ekseninden hafif sağdan, yumuşak bir softbox veya büyük pencere motivasyonu, ışık sertliği orta seviyede, renk sıcaklığı yaklaşık 5600K (gün ışığı dengeli).
- **Fill & Negative Fill:** Gölgeleri açmak için hafif bir dolgu ışığı veya reflector kullanımı, negatif dolgu (shadow blocker) belirgin değil; gölgeler koyu tutulup derinlik korundu.
- **Rim & Separation:** Öğretmenin omuz ve saç kenarlarında ince bir kenar ışığı (rim/kicker) var, arka plandan ayrım sağlıyor.
- **Practical Motivation:** Stüdyo ortamında görünür bir ışık kaynağı yok; ışık tamamen kamera dışı stüdyo aydınlatmasıyla sağlanmış.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yok; stüdyo ortamı temiz ve kontrollü.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#707070` `#103030` `#303030` `#101030`
- **Shadow Tint:** Koyu gri / hafif mavi-siyah eğilimi | **Highlight Tint:** Nötr gri / hafif beyaz-sarı
- **Harmony:** Monochromatic Dark UI with Neutral Skin Tones
- **Grading Notes:** S-curve kontrast orta seviyede, gölgeler (-20% luma delta) ve orta tonlar (-27% luma delta) koyulaştırılmış, parlak alanlar (-57% luma delta) daha da koyulaştırılmış; doygunluk %13,5 azaltılmış, sıcaklık neredeyse nötr (-1.9 warmth delta).
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %20 daha koyulaştırıldı (daha derin siyahlar)
  - *Gamma (Midtones):* Orta tonlar %27 daha koyulaştırıldı (cilt tonları daha yoğun)
  - *Gain (Highlights):* Parlak alanlar %57 daha koyulaştırıldı (highlight roll-off)
  - *Contrast / S-Curve:* Kontrast aralığı %25 genişledi, S-curve daha sertleşti
  - *Saturation:* Doygunluk %13,5 azaltıldı (cilt tonları daha doğal)
  - *Halation / Bloom:* Belirgin bir halation/bloom değişimi ölçülmedi

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Look-Dev Area Key, Power 185W, Size 1.8m, Spread 68°, Blackbody 5200K + AgX Punchy S-Curve
- **World & Volume:** World: Nishita Sky, Sun Elevation 35°, Sun Rotation 140°, Strength 1.0; Volume: Principled Volume Density 0.0 (temiz stüdyo)
- **Compositor:** Glare (Fog Glow) threshold 0.8, Color Balance (Lift -0.05, Gamma 0.97, Gain 1.02), Lens Distortion k1 0.01

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `5600 K`
- **Exponential Height Fog:** Volumetric `False` | Density `0.0`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.2` | Vignette `0.45`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(0.865) brightness(0.905) sepia(0.02)`
- **SVG `feColorMatrix`:** `0.95 0 0 0 0 0 0.95 0 0 0 0 0 0.95 0 0 0 0 0 1 0`
- **Directional Light Overlay (`soft-light`):** `radial-gradient(circle at 50% 30%, rgba(255,240,230,0.12) 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(8,10,16,0.65) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 50% 30%, rgba(255,220,180,0.08) 0%, transparent 35%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(0.865) brightness(0.905) sepia(0.02)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 30%, rgba(255,240,230,0.12) 0%, transparent 60%)", mixBlendMode: "soft-light", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 30%, rgba(255,220,180,0.08) 0%, transparent 35%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(8,10,16,0.65) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Cilt tonlarını izole etmek için shape mask / power window kullanıp sadece cilt değerlerini scope üzerinde izlemek, guesswork'i kaldırır.**
  - *Effect:* İzleyiciye teknik kontrol ve güven duygusu verir; cilt doğal ve kremi görünür.
  - *Parameter:* `Compositor'da Mask node ile cilt bölgesini izole etme, sonra Color Balance veya Hue/Saturation Value node ile düzeltme`
- **Luma (exposure) cilt tonları için 40-70 IRE aralığında hedeflenmelidir; gölgeli sahne dışında bu aralık dışına çıkılmamalı.**
  - *Effect:* Cilt çok koyu veya çok parlak görünmez, izleyici rahat bir bakış açısıyla cilt detaylarını görebilir.
  - *Parameter:* `Render Engine: Cycles, Exposure ayarı veya Compositor'da Gamma node ile 40-70 IRE eşdeğer luminance hedefleme`
- **Vectorscope üzerinde flesh line (eye bar) referans alınarak hue vs hue eğrisiyle cilt rengi kırmızı veya sarı kaymasını düzeltmek.**
  - *Effect:* Cilt tonu doğal ve dengeli görünür, kırmızılık veya sarılaşma ortadan kalkar.
  - *Parameter:* `Compositor'da Hue/Saturation Value node ile Hue seçimi ve Offset ayarı`
- **Doygunluk (saturation) cilt tipi için 20-50% aralığında tutulur; aşırı doygunluk citi yapay kılar.**
  - *Effect:* Cilt daha gerçekçi ve estetik görünür, 'makyajlı' ama doğal bir his verilir.
  - *Parameter:* `Compositor'da Hue/Saturation Value node'da Saturation değeri 0.8-0.95 arasında`

### Anti-Patterns to Avoid
- ⚠️ Cilt tonlarına mavi veya yeşil bir cast eklemek (doğal cilt rengini bozar)
- ⚠️ Gölgeleri aşırı açmak (cilt tonlarının derinliği ve boyutu kaybolur)
- ⚠️ Highlight'ları clip etmek (cilt üzerinde beyaz lekeler oluşur, detay kaybolur)
- ⚠️ Vektorscope flesh line referansını görmezden gelmek (cilt rengi kırmızı veya sarıya sapar)
- ⚠️ Aşırı doygunluk artırmak (cilt plastik veya yanmış görünür)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
