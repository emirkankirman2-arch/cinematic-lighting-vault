---
title: "GTA 6 Vice City Retro Neon Işıklandırma ve Renk Grading Reçetesi"
description: "Neon & Cyberpunk Practical study: GTA 6 Vice City Retro Neon Işıklandırma ve Renk Grading Reçetesi — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "How_to_make_images_look_like_GTA_6_VICE_CITY_gtaphotography_gtapc_mBUuF6I9mO0"
category: "neon_cyberpunk_practical"
media_type: "video"
analysis_mode: "SILENT_VISUAL_ONLY"
tags: [neon_cyberpunk_practical, lighting, color-grading, blender, unreal-engine, remotion]
---

# GTA 6 Vice City Retro Neon Işıklandırma ve Renk Grading Reçetesi

> **Category:** [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]] | **Media:** `video` | **Mode:** `SILENT_VISUAL_ONLY` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Geceye doğru kayan Vice City nostaljisi, ışığın gölgeye erimesiyle izleyiciyi hem heyecanlı hem biraz hüzünlü bir gerilim içinde tutar.
- **Emotional Keywords:** `nostalji`, `gece`, `neon`, `gerginlik`, `sıcaklık`
- **Tension & Warmth:** Karanlık gölgelerle sınırlı, parlak neon ışıkların kenarlarda parlaması izleyiciyi aynı anda meraklı ve biraz rahatsız edici bir atmosferde bırakır.
- **Atmospheric Reference:** 80'li yılların Miami estetiği, film noir gölgeleri ve VHS tarzı parlaklık kaymasıyla sinematik bir Vice City hissiyatı yaratır.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-üstten gelen, orta sertlikte, 3200K-3600K sıcak beyaz-tonlu ana ışık; yüz ve nesne kenarlarını net vurgular.
- **Fill & Negative Fill:** Sol tarafta hafif dolgu ışığı veya beyaz reflektör; negatif dolgu ile gölgelerin derinliği korunur, siyahlar kırpılmaz.
- **Rim & Separation:** Arka kenardan gelen mavi-pembe kenar ışığı (rim/kicker), nesneleri arka plandan ayırır ve üç boyutluluk hissiyatı verir.
- **Practical Motivation:** Neon reklam ışıkları, karaoke lambaları ve gece lambaları gibi sahne içi görünür ışık kaynakları ışığın nedenini destekler.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis veya toz, ışık hüzmesini (god rays) görünür kılar ve gece atmosferini yoğunlaştırır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#F0F0F0` `#101010` `#305050` `#505050`
- **Shadow Tint:** Koyu teal-karışık siyah (#101010 ile #305050 arasında) | **Highlight Tint:** Sıcak pembe-turuncu parlaklık (#F0F0F0 tabanında hafif amber)
- **Harmony:** Complementary Teal-Orange / Analogous Warm
- **Grading Notes:** Yumuşak S-curve kontrast, filmic rolloff ile parlakların erimesi, orta tonlarda hafif doygunluk artışı.
- **Before → After Active:** `False`
  - *Lift (Shadows):* Gölgeler hafifçe açıklandı (+7 luma), siyahlar tamamen kırpılmadı.
  - *Gamma (Midtones):* Orta tonlar koyulaştı (-3 luma), derinlik hissi arttı.
  - *Gain (Highlights):* Parlak alanlar kısmen kısıldı (-8 luma), highlight kayması kontrol altında tutuldu.
  - *Contrast / S-Curve:* Kontrast aralığı %13 azaltıldı, yumuşak S-curve ile filmik görünüm sağlandı.
  - *Saturation:* Doygunluk %2.6 artırıldı, renkler canlı ama aşırı değil.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafifçe arttı, neon ışığın erişmesi hissi verildi.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, güç 150W, boyut 1.2m, Spread 60 derece, Blackbody 3400K
- **World & Volume:** World Nishita veya HDRI, Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance ile teal-amber split toning

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `1.8` lux | Source Angle `3.5°` | Temp `7200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.028`
- **Post Process Volume:** EV100 `[-1.8, 1.2]` | Bloom `1.15` | Vignette `0.4`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(1.15) brightness(0.96) sepia(0.08)`
- **SVG `feColorMatrix`:** `0.95 0.02 0.01 0 0 0.02 0.92 0.03 0 0 0.01 0.04 0.90 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(1.15) brightness(0.96) sepia(0.08)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölgeler + kenar ışığı = derinlik ve gizem**
  - *Effect:* İzleyiciyi sahnenin içine çeker, karakterin siluetini vurgular.
  - *Parameter:* `Key Light Strength 150W, Rim Light Strength 80W`
- **Neon pratik ışıklar + hacimsel sis = gece atmosferi**
  - *Effect:* Vice City gece hayatı hissiyatı, ışığın havada erimesi.
  - *Parameter:* `Principled Volume Density 0.02, Emission Shader neon renkleri`
- **S-curve kontrast + hafif doygunluk = filmik grading**
  - *Effect:* Siyahların derinliği ve parlakların erimesi sinematik görünüm sağlar.
  - *Parameter:* `AgX Medium High Contrast, Color Balance S-curve`

### Anti-Patterns to Avoid
- ⚠️ Tüm sahnede eşit ışık dağılımı (flat lighting) gölge derinliğini ve Vice City gizemini yok eder.
- ⚠️ Aşırı parlak highlightlar ve kırpılmış siyahlar detay kaybına yol açar.
- ⚠️ Neon renklerin aşırı doygunluğu görsel koku ve cansız bir görünüm yaratır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
