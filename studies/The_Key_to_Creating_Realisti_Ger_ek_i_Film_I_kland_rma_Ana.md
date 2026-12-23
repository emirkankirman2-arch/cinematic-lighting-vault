---
title: "Gerçekçi Film Işıklandırma: Ana Işık, Dolgu ve Kenar Ayrımı"
description: "Cinematic Mood study: Gerçekçi Film Işıklandırma: Ana Işık, Dolgu ve Kenar Ayrımı — key/fill 8:1+ yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "The_Key_to_Creating_Realistic_Lighting_in_Film_RPQvE_CuKSw"
category: "cinematic_mood"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Gerçekçi Film Işıklandırma: Ana Işık, Dolgu ve Kenar Ayrımı

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelerin derinliğini ve ışığın seçici vuruşunu birleştirerek izleyiciyi içe dönük, merak uyandıran ve biraz gizemli bir duygusal uzaklığa sürükler.
- **Emotional Keywords:** `gizem`, `içe dönüklük`, `dramatik`, `yakınlık`, `sessizlik`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler gerilim yaratırken, altın-sarı ışık sıcak bir koruyucu hissi katar; bu ikili denge izleyiciyi hem uyarar hem de rahatlatır.
- **Atmospheric Reference:** Sinematik chiaroscuro tarzı; gölge ve ışık arasındaki sınırın keskinliği, klasik film noir ve modern dramatik portrelerin duygusal ağırlığını yansıtır.

## 2. Physical Lighting Setup
- **Key Light:** Sahne içi pencere veya dışarıdan gelen doğal ışık, kamera eksenine göre yaklaşık 45° açıdan, orta sertlikte; parlak alanlarda altın-amber bir sıcaklık var.
- **Fill & Negative Fill:** Dolgu ışığı minimum; gölgeleri daha da koyulaştıran negatif dolgu (shadow blocker) kullanımıyla kontrast korumaya çalışılmış.
- **Rim & Separation:** Arka kenardan gelen hafif kenar ışığı (rim/kicker), subjekti arka plandan ayırır ve siluet çizgisini vurgular.
- **Practical Motivation:** Pencere ışığı ve oda içi pratik ışık kaynakları (lamba, masa ışığı) ışığın motivasyonunu sağlar.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis veya toz parçacıkları, ışık ışınlarını görünür kılar ve atmosfere derinlik katar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303010` `#301010` `#F0F0F0` `#503030`
- **Shadow Tint:** Koyu kahverengi-kırmızı gölge eğilimi | **Highlight Tint:** Altın-sarı beyaz parlaklık
- **Harmony:** Analogous Warm (kırmızı-kahverengi-altın)
- **Grading Notes:** S-curve kontrast artırılmış, filmic rolloff uygulanmış, doygunluk hafifçe kısılmış (saturation delta -37%), parlak alanlarda 95% luma artışı var.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler korundu, lift değişimi yok (shadow_luma_delta: 0.0)
  - *Gamma (Midtones):* Orta tonlar hafifçe koyulaştı (-3.0 luma delta)
  - *Gain (Highlights):* Parlak alanlar büyük ölçüde açıldı (+95.0 luma delta)
  - *Contrast / S-Curve:* Kontrast aralığı %74 arttı, S-curve sertleşti
  - *Saturation:* Doygunluk %37 azaltıldı, daha mat ve filmik görünüm
  - *Halation / Bloom:* Parlak kenarlarda hafif halation/bloom var

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, güç 150W, boyut 1.2m, Spread 60°, Blackbody 3200K (altın-amber)
- **World & Volume:** World: Nishita Sky, Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (shadows #301010, highlights #F0F0F0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.2°` | Temp `4400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.58`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.74) saturate(0.63) brightness(0.97) sepia(0.08)`
- **SVG `feColorMatrix`:** `0.39 0.349 0.189 0 0 0.769 0.686 0.349 0 0 0.189 0.168 0.089 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #F0F0F066 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(16,16,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #F0F0F040 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.74) saturate(0.63) brightness(0.97) sepia(0.08)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #F0F0F066 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #F0F0F040 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(16,16,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığı 45° açıdan ve sert tutarak gölge derinliği oluştur.**
  - *Effect:* Gizem ve dramatik gerilim artar.
  - *Parameter:* `Area Light position ve size`
- **Dolgu ışığını minimumda tut, negatif dolgu ile gölgeleri koyulaştır.**
  - *Effect:* Yüksek kontrast, izleyiciyi odaklandırır.
  - *Parameter:* `Fill light strength düşük, negative fill plane`
- **Kenar ışığı ekleyerek subjekti arka planından ayır.**
  - *Effect:* Derinlik ve ayrım hissi yaratır.
  - *Parameter:* `Rim light position behind subject`
- **Sıcak amber tonlu ışık kullanarak duygusal sıcaklık katar.**
  - *Effect:* Koruyucu ve yakınlık hissi.
  - *Parameter:* `Blackbody 3200K`

### Anti-Patterns to Avoid
- ⚠️ Tüm sahnede eşit ışık dağılımı (flat lighting) kullanmak, chiaroscuro etkisini yok eder.
- ⚠️ Gölgeleri aşırı açmak (lift artırmak), dramatik gerilimi ve derinliği ortadan kaldırır.
- ⚠️ Soğuk mavi tonlu ışık kullanmak, altın-amber sıcaklık hissiyatını bozar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
