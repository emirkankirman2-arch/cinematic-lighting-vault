---
title: "Blender Shader Nodes Navigation & Selection – Neutral Studio Lighting Study"
description: "Blender 3D Lighting study: Blender Shader Nodes Navigation & Selection – Neutral Studio Lighting Study — key/fill 8:1 (yüksek dramatik kontrast, gölge baskın), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Blender_Shader_Nodes_Training_1_4_-_Navigation_and_Selection_SfWcQkp6AFY"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender Shader Nodes Navigation & Selection – Neutral Studio Lighting Study

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 (yüksek dramatik kontrast, gölge baskın)`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, sade ve nötr bir stüdyo ortamında teknik odaklılık ve sessiz bir merak hissiyatı yaratıyor; gölgelerin yoğunluğu izleyiciyi odaklanmaya zorlarken, parlak alanların azlığı huzursuz bir sessizlik duygusu bırakıyor.
- **Emotional Keywords:** `odaklanma`, `sessizlik`, `teknik`, `nötr`, `minimal`
- **Tension & Warmth:** Yüksek gölge oranı ve düşük parlak alan yüzdesi, izleyicide düşük sıcaklıkta ama yüksek dikkat seviyesine yönelik bir gerilim yaratır; ışık/gölge dengesi sakin ama ciddi bir atmosfere işaret eder.
- **Atmospheric Reference:** Sinematografik bir 'behind-the-scenes' veya eğitim videosunun soyutlanmış hali; anime veya film karesi gibi bir duygusal yük yok, ancak karelerin aralıklı düzeni bir storyboard ritmi oluşturuyor.

## 2. Physical Lighting Setup
- **Key Light:** Merkezden hafif sola ve yukarıdan gelen, geniş ve yumuşak bir alan ışığı (soft area light); renk sıcaklığı nötr (≈5500–6500 K), sert gölge kenarları azaltılmış.
- **Fill & Negative Fill:** Dolgu ışığı minimum veya yok; negatif dolgu (shadow blocker) gölgeleri derin tutmak için kullanılmış gibi görünür, bu da kontrastı korurken detayı kısıtlar.
- **Rim & Separation:** Küp ve koninin kenarlarında çok hafif bir ayrım ışığı var; bu, nesneleri koyu arka plandan ayırmak için minimum bir rim/kicker ışığı olduğunu gösterir.
- **Practical Motivation:** Sahne içi görünür ışık kaynağı yok; ışık tamamen sanal stüdyo ortamında Blender ışık objeleriyle simüle edilmiş.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yok; ortam temiz ve boş, sadece ışık hüzmesi çok hafifçe algılanıyor.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#101010` `#909090` `#505050` `#707070`
- **Shadow Tint:** Nötr koyu gri (#101010–#303030), renk kayması yok | **Highlight Tint:** Hafif gri-beyaz (#909090), parlak alanlar çok sınırlı (%0.7)
- **Harmony:** Monokromatik Nötr Gri (Monochromatic Neutral)
- **Grading Notes:** Ton eğrisi düz, filmic rolloff minimum; doygunluk sıfıra yakın, sadece gri tonlamalı bir arayüz ortamı var.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açıklandı (+2.0 luma), ama koyu tonlar hâlâ baskın
  - *Gamma (Midtones):* Orta tonlar belirgin şekilde açıklandı (+8.0 luma), detay çıkarıldı
  - *Gain (Highlights):* Parlak alanlar çok güçlü şekilde yükseltildi (+73.0 luma), yüksek kontrast kazandırıldı
  - *Contrast / S-Curve:* Kontrast aralığı %42 arttı; S-curve orta tonları genişleterek gölgeleri ve beyazları ayırdı
  - *Saturation:* HSV Saturation delta: 14.5% (Selective vibrance)
  - *Halation / Bloom:* Subtle red-amber halation glow around >85% specular edges

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Size 2.0m, Spread 60°, Blackbody 5600K
- **World & Volume:** World: Nishita Sky (sun elevation 30°, sun rotation 45°), Strength 1.0; Volume: Principled Volume Density 0.001, Anisotropy 0.0
- **Compositor:** Glare (Fog Glow, threshold 0.8), Lens Distortion (dispersion 0.02), Color Balance (lift #101010, gamma #505050, gain #909090)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `14.0` lux | Source Angle `2.6°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.53`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.42) saturate(1.145) brightness(0.96) sepia(0.02)`
- **SVG `feColorMatrix`:** `0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 30% 20%, rgba(144,144,144,0.35) 0%, transparent 65%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.75) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 35% 25%, rgba(144,144,144,0.25) 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.42) saturate(1.145) brightness(0.96) sepia(0.02)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 30% 20%, rgba(144,144,144,0.35) 0%, transparent 65%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 35% 25%, rgba(144,144,144,0.25) 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.75) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek gölge oranı (%49.4) ve düşük highlight (%0.7), izleyiciyi odaklanmaya zorlar ama duygusal ısıyı azaltır.**
  - *Effect:* Sessiz, teknik ve ciddi bir atmosfere yol açar; izleyici sahnede 'araç' olarak kalır, duygusal olarak bağlanmaz.
  - *Parameter:* `Key Light Power düşük, Size büyük (yumuşak gölge), Fill Light yok veya çok düşük`
- **Nötr gri palet ve minimum renk kayması, arayüz odaklı eğitim içeriğinde okunabilirliği artırır.**
  - *Effect:* İzleyiciyi rahatsız etmeyen, sakin ama dikkatli bir bakış açısı sağlar.
  - *Parameter:* `World ve ışık renkleri Blackbody 5600K, Saturation 0, Color Management AgX Neutral`
- **Parlak alanların güçlü artışı (+73 luma) kontrastı yükselterek detayı vurgular, ama aşınmış beyazlara yol açabilir.**
  - *Effect:* Görsel hierarşiyi netleştirir, ancak fazla parlaklık yorucu olabilir.
  - *Parameter:* `Compositor'de Glare threshold ve Gain değerleri dikkatli ayarlanmalı`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak highlight'lar (%0.7'den çok daha yüksek) stüdyo ortamında göz yorumu yaratır.
- ⚠️ Renkli gölge kayması (ör. mavi veya kırmızı lift) Blender arayüzünün nötr görünümünü bozar.
- ⚠️ Hacimsel sis eklemek, shader node eğitiminde gereksiz görsel gürültü oluşturur.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
