---
title: "DaVinci Resolve Exposure Toolkit – Chiaroscuro Portrait Before/After Grade"
description: "Portrait Key / Fill / Rim study: DaVinci Resolve Exposure Toolkit – Chiaroscuro Portrait Before/After Grade — key/fill 8:1 yüksek dramatik kontrast oranı., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Build_Your_Resolve_Toolkit_for_Proper_Exposure_BrsyIBw974c"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# DaVinci Resolve Exposure Toolkit – Chiaroscuro Portrait Before/After Grade

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast oranı.`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelere batmış, düşük parlaklıkta bir foto stüdyosu ortamında izleyiciyi sıcak ama gizemli bir kafa içi huzura sürükler; gölgeler gizliliği, orta tonlar ise doğruluğu temsil eder.
- **Emotional Keywords:** `gizem`, `sıcaklık`, `doğruluk`, `derinlik`, `sakinlik`
- **Tension & Warmth:** Yüksek kontrastlı gölge/ışık dengesi, izleyiciyi sahnede odaklanmaya zorlar; kırmızı-kahveremeli gölgeler sıcak bir duygusal bağ kurarken, karanlık alanlar psikolojik gerilim ve merak yaratır.
- **Atmospheric Reference:** Noir sinema ve modern portre fotoğrafçılığına atıfta bulunan, film grain ve AgX rolloff hissiyatı taşıyan bir görsel dil.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-sol-aşağı 45 derece açıda, yumuşak ve geniş bir softbox/lantern ana ışığı; 3200K tungsten sıcaklığı, sert gölge kenarları azaltmak için diffüzer ile desteklenmiş.
- **Fill & Negative Fill:** Sol tarafta minimum dolgu ışığı veya negatif dolgu (bayrak) kullanılarak gölgeler koyu tutulmuştur; orta tonlarda ayrıntı korunurken kontrast yüksek tutulmuştur.
- **Rim & Separation:** Arka plandan gelen hafif kenar ışığı (rim/kicker), konuların omuz ve saç hatlarını ayırarak arka plana karşı derinlik sağlar.
- **Practical Motivation:** Sağ üstteki duvar lambası ve arka plandaki ışık kaynağı, sahnenin ışık motivasyonunu destekler; pratik ışıklar görünür ve doğal bir ışık kaynağı hissi verir.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis veya toz parçacıkları yok; temiz, kırpık bir stüdyo ortamı.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#301010` `#101030` `#F0F0F0`
- **Shadow Tint:** Koyu kırmızı-kahveremeli ve derin mavi karışık gölge tonu. | **Highlight Tint:** Sıcak beyaz-altın parlaklıklar, hafif amber eğilimi.
- **Harmony:** Complementary Teal-Orange / Analogous Warm (karanlık mavi ve kırmızı-kahveremeli gölgelerle desteklenen sıcak orta tonlar).
- **Grading Notes:** S-curve kontrast eğrisi, gölgeleri daha derinleştirirken parlakları kırpmadan korur; filmic rolloff ile highlight'larda yumuşak geçiş, doygunluk %40 azaltılarak doğal ve mat bir film görünümü elde edilir.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %8 daha koyulaştırıldı; siyah noktalar daha yoğunlaştı.
  - *Gamma (Midtones):* Orta tonlar %25 koyulaştırıldı; yüz detayları ve gölge ayrıntıları daha baskın hale geldi.
  - *Gain (Highlights):* Parlak alanlar %2 daha koyulaştırıldı; highlight'larda ince bir kırpma korundu.
  - *Contrast / S-Curve:* Kontrast aralığı %32 arttırıldı; S-curve sertliği yüksek, gölge-parlak ayrımı keskinleşti.
  - *Saturation:* Doygunluk %39.9 azaltıldı; renkler daha mat ve film benzeri bir görünüm kazandı.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafifçe arttırıldı; ışık kaynaklarının etrafında ince bir parlama var.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Softbox Area Light, Power 220W, Size 1.4m, Spread 55°, Blackbody 5200K + Negative Fill Plane
- **World & Volume:** World: Nishita Sky, Strength 0.3; Volume: Principled Volume Density 0.02, Anisotropy 0.1
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Lift: #101010, Gamma: #303030, Gain: #F0F0F0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `5400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.64`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.32) saturate(0.60) brightness(0.75) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.35 0.0 0.0 0.0 0.0 0.0 0.35 0.0 0.0 0.0 0.0 0.0 0.45 0.0 0.0 0.0 0.0 0.0 1.0 0.0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.32) saturate(0.60) brightness(0.75) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölge/ışık dengesi (8:1+) kullanıldığında, gölgeleri koyu tutmak ve orta tonları kısmen koyulaştırmak izleyiciyi sahnede odaklandırır.**
  - *Effect:* Gizem, derinlik ve duygusal bağ hissi yaratır; izleyici sahnede daha uzun süre kalır.
  - *Parameter:* `Key Light Power ve Size; World Strength; Volume Density`
- **Doygunluğu %40 civarında azaltmak ve S-curve kontrastı arttırmak, film benzeri mat bir görünüm sağlar.**
  - *Effect:* Sinematik ve zamanlı bir his; modern ve profesyonel bir portre atmosferi.
  - *Parameter:* `Color Balance Saturation; Filmic Rolloff / AgX Contrast`
- **Kenar ışığı (rim/kicker) kullanımı konuları arka plandan ayırır ve 3 boyutlu derinlik hissiyatı verir.**
  - *Effect:* Derinlik ve ayrım hissi; izleyici konuyu arka plandan kolayca ayırt eder.
  - *Parameter:* `Rim Light Position ve Power; Separation Light`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift yapmak) chiaroscuro hissiyatını bozar ve sahnede derinlik kaybına yol açar.
- ⚠️ Doygunluğu artırmak renkleri plastik ve unrealistik kılar; film görünümü kaybolur.
- ⚠️ Parlak alanları aşırı kırpmak (clip) highlight detaylarını siler ve görüntüde çirkin beyaz lekeler oluşur.
- ⚠️ Sıcaklığı aşırı arıtmak (çok fazla amber) sahnede sıcaklık dengesini bozar ve soğuk gölgelerle uyumsuzluk yaratır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
