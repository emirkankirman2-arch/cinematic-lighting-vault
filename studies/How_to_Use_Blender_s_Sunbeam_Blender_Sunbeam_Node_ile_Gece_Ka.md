---
title: "Blender Sunbeam Node ile Gece Kamp Sahnesi Işıklandırma ve Renk Çözümlemesi"
description: "Volumetric Atmosphere & Fog study: Blender Sunbeam Node ile Gece Kamp Sahnesi Işıklandırma ve Renk Çözümlemesi — key/fill 8:1+ yüksek dramatik kontrast; gölgeler çok koyu, sadece ateş ve ay tarafından belirli noktalar vu"
source_id: "How_to_Use_Blender_s_Sunbeam_Node_Tutorial_rDkvpEm7gj0"
category: "volumetric_atmosphere_fog"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [volumetric_atmosphere_fog, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender Sunbeam Node ile Gece Kamp Sahnesi Işıklandırma ve Renk Çözümlemesi

> **Category:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast; gölgeler çok koyu, sadece ateş ve ay tarafından belirli noktalar vurgulanır.`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]], [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Gece kamp ateşi ve ayışığıyla sarmalanan, sessiz ve içe dönük bir huzur hissiyatı; yüksek kontrastlı gölgeler izleyiciyi güvenli bir kışkırtma içinde tutarken, ışık hüzmesiyle hayal gücünü uyarar.
- **Emotional Keywords:** `sessizlik`, `gizem`, `sıcaklık`, `derinlik`, `volumetrik hüzme`
- **Tension & Warmth:** Karanlık gölgeler (shadow pixel %59.8) izleyiciyi biraz kısıtlayıcı ve gizemli bir ortamda hissettirirken, kamp ateşi ve ayın parlaklığı (highlight %7.0) sıcak bir odun noktası oluşturur; bu denge, rahatlama ve merak arasında titreşim yaratarak izleyiciyi sahne içine çeker.
- **Atmospheric Reference:** Klasik gece dışı sinema sahnesine benzer; ayışığı ve ateş ışığının hacimsel sisle etkileşimi, anime veya modern dış mekan dramalarında görülen duygusal derinliği ve atmosferik hali yansıtır.

## 2. Physical Lighting Setup
- **Key Light:** Yukarıdan ve sağdan gelen, nispeten sert bir ay ışığı; camgözlü bir Area veya Sun ışığı olarak düşünülebilir, renk sıcaklığı serin mavi-gri tonunda (~5600K-6500K), gölgeleri keskin kılar.
- **Fill & Negative Fill:** Kamp ateşi tarafından sağlanan çok düşük seviyeli, sıcak dolgu ışığı; negatif dolgu (shadow blocker) olarak karanlık dağ ve zemin yüzeyleri kullanılarak gölgeler daha da koyu tutulur.
- **Rim & Separation:** Ay ışığının çadır kenarları, dağ siluetleri ve duman üzerindeki kenar parlaması (rim/kicker), nesneleri arka planından ayırarak derinlik hissi verir.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynakları: ay (ana ışık), kamp ateşi (pratik sıcak ışık), yıldızlar (düşük seviyeli ortam ışığı).
- **Volumetrics & Atmosphere:** Yüksek hacimsel sis/toz yoğunluğu; ışık ışınlarının (sunbeam) duman içinde görünmesi, Blender Principled Volume ile sağlanır, anisotropy değeri ışın yönünü kontrol eder.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#101010` `#505050` `#F0F0F0` `#707070`
- **Shadow Tint:** Serin mavi-gri (#101010 - #303030) | **Highlight Tint:** Sıcak beyaz-amber (#F0F0F0, ateş ve ay parlaklığı)
- **Harmony:** Monochromatic Cool-Warm (serin gölgeler / sıcak ateş vurgusu)
- **Grading Notes:** Düşük doygunluk (-18.1%), hafif serin kayma (-2.1 warmth_rb_delta), S-curve kontrast artışı ile filmic rolloff; gölgeler koyu tutulurken parlak alanlarda ince bir halation/bloom var.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %25 daha koyulaştırılmış (shadow_luma_delta 25.0), derinlik ve gizem artırılmış.
  - *Gamma (Midtones):* Orta tonlar %16 daha koyu/yoğunlaştırılmış (midtone_luma_delta 16.0), sahne daha koyu bir ortam algısı verir.
  - *Gain (Highlights):* Parlak alanlar %19 daha açık (highlight_luma_delta 19.0), ateş ve ay vurgulanmış.
  - *Contrast / S-Curve:* Kontrast aralığı %7 genişlemiş (contrast_range_delta 7.0), sert S-curve uygulanmış, gölgeler ve beyazlar daha ayrık.
  - *Saturation:* Doygunluk %18.1 azalmış, renkler daha mat ve sinematik bir görünüm kazanmış.
  - *Halation / Bloom:* Ateş ve ay etrafında ince bir parlama/halation artışı var, volumetric sunbeam etkisiyle desteklenmiş.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışığı: Strength 3.5-5.0, boyut 0.1-0.3 (sert gölge için), Kelvin 5600-6500, Spread 0 (doğrudan ışın)
- **World & Volume:** World: Nishita Sky (gece ayası için) veya HDRI; Principled Volume Density 0.02-0.05, Anisotropy 0.3-0.6 (ışın yönlü hüzme), Albedo serin mavi-gri
- **Compositor:** Glare (Fog Glow) ateş ve ay için, Lens Distortion hafif, Color Balance gölgelere mavi, parlaklara sıcak ton ekleme

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `8.5` lux | Source Angle `2.2°` | Temp `4600 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.045`
- **Post Process Volume:** EV100 `[-1.2, 1.8]` | Bloom `0.85` | Vignette `0.58`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.82) brightness(0.94) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0  0.35 0.35 0.35 0 0  0.35 0.35 0.35 0 0  0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, rgba(240,240,240,0.35) 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 22%, rgba(255,180,120,0.25) 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.82) brightness(0.94) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, rgba(240,240,240,0.35) 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 22%, rgba(255,180,120,0.25) 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gece sahnesinde ana ışığı (ay) sert tutarak gölgeleri derinleştirmek, izleyiciyi odak noktasına yönlendirir.**
  - *Effect:* Gizem ve içe dönük huzur; izleyici sahne içinde güvenli bir kışkırtma hissi eder.
  - *Parameter:* `Sun Strength 3.5-5.0, Size 0.1-0.3, Volumetric Density 0.02-0.05`
- **Pratik ışık kaynağı (kamp ateşi) ile gölgelere sıcak dolgu eklemek, monochromatic serin paleti arasında duygusal kontrast yaratır.**
  - *Effect:* Sıcaklık ve güvenlik hissi; serin gece gölgeleriyle denge sağlanır.
  - *Parameter:* `Point/Emissive ateş ışığı, Strength 2-4, Kelvin 2000-2700, Radius küçük`
- **Hacimsel sis (volume) ile ışık ışınlarını görünür kılmak, sahneye sinematik derinlik ve boyut katar.**
  - *Effect:* Atmosferik derinlik ve hayal gücünü uyarayan bir ortam algısı.
  - *Parameter:* `Principled Volume Density, Anisotropy 0.3-0.6, World Nishita veya HDRI`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift artırmak), gece atmosferini bozar ve koyu gölge duygusunu ortadan kaldırır.
- ⚠️ Ateş ve ay ışıklarını aynı renk sıcaklığında kullanmak, pratik ışık motivasyonunu zayıflatır ve sahnede sıcak-serin kontrastı kaybolur.
- ⚠️ Volumetric density değerini aşırı yüklemek, sahne içinde kirlilik gibi bir görünüm oluşturur ve detayları gizler.
- ⚠️ Doygunluğu yüksek tutmak, sinematik mat görünümü bozar ve sahneyi amatör bir video görüntüsü gibi kılar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
