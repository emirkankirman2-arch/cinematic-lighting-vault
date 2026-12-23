---
title: "Blender Klonlama Efekti Tutorial Sahnesi - Karanlık Odada Işıklandırma ve Renk Analizi"
description: "Blender 3D Lighting study: Blender Klonlama Efekti Tutorial Sahnesi - Karanlık Odada Işıklandırma ve Renk Analizi — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Create_An_Advanced_Cloning_Effect_Fast_Blender_Tutorial_xCpCP6t3SyY"
category: "blender_3d_lighting"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [blender_3d_lighting, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blender Klonlama Efekti Tutorial Sahnesi - Karanlık Odada Işıklandırma ve Renk Analizi

> **Category:** [[03_Blender_3D_Lighting|Blender 3D Lighting]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, karanlık bir çalışma odasında Blender arayüzüyle yoğun odaklanma ve teknik merak hissiyatı yaratıyor; gölgelerin baskınlığı izleyiciyi ekranın içine çekerken, parlak arayüz elemanları ise merkezi odak noktası oluşturuyor.
- **Emotional Keywords:** `odaklanma`, `merak`, `teknik`, `karanlık`, `sıcak`
- **Tension & Warmth:** Yüksek gölge oranı (%44) ve düşük parlak alan (%2.9) izleyicide gizem ve yoğun odaklanma yaratırken, altın-amber sıcaklık biası rahatlatıcı bir ısı hissiyeti ekliyor.
- **Atmospheric Reference:** Sinematik bir 'behind-the-scenes' hissiyatı; karanlık stüdyo ortamında ekran parlamasıyla aydınlatılan yüz ve el hareketleri, film anlatısında 'araştırma' veya 'keşif' sahnelerine benziyor.

## 2. Physical Lighting Setup
- **Key Light:** Ekran parlaması (monitor key light), kamera yönünden hafif soldan gelen, yumuşak ve geniş kaynak; ışık rengi sıcak amber-tonlu, sertlik orta seviyede.
- **Fill & Negative Fill:** Ortamda dolgu ışığı yoktur; negatif dolgu (shadow blocker) olarak odanın karanlık duvarları ve mobilyaları gölgeleri koruyor, kontrastı artırıyor.
- **Rim & Separation:** Ekranın kenarlarından gelen hafif kenar ışığı, subjektif nesneleri (kamera, masa, Blender arayüzü) arka planından ayırıyor; derinlik ayrımı düşük ama mevcut.
- **Practical Motivation:** Bilgisayar monitörü ve muhtemelen masa lambası; sahne içindeki tek görünür ışık kaynağı monitör parlamasıdır.
- **Volumetrics & Atmosphere:** Hacimsel sis yok; toz parçacıkları veya ortam hüzmesi yok, temiz ve net bir stüdyo ortamı.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#101010` `#505050` `#707070` `#F01010`
- **Shadow Tint:** Koyu gri-charcoal (#101010 - #303030), hafif mavi-gri eğilimli | **Highlight Tint:** Sıcak amber-altın (#F01010 uyarı metni ve ekran parlakları)
- **Harmony:** Monochromatic gri tonlarıyla Complementary kırmızı-gri akcent
- **Grading Notes:** Orta tonlar koyulaştırılmış (-59% luma delta), parlak alanlar çok koyulaştırılmış (-85% luma delta), doygunluk azaltılmış (-24.7%), sıcaklık kısmen azaltılmış (-43.6 warmth delta). S-curve kontrastı yumuşatılmış, filmic rolloff hafif.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açıklandı (+2% shadow luma delta), gölge detayı korundu
  - *Gamma (Midtones):* Orta tonlar önemli ölçüde koyulaştırıldı (-59% midtone luma delta), sahne daha koyu ve dramatik hale getirildi
  - *Gain (Highlights):* Parlak alanlar çok koyulaştırıldı (-85% highlight luma delta), highlight'lar bastırıldı
  - *Contrast / S-Curve:* Kontrast aralığı daraltıldı (-149 contrast range delta), S-curve yumuşatılmış, yüksek kontrastlı parlaklar engellendi
  - *Saturation:* Doygunluk %24.7 azaltıldı, renkler daha mat ve sinematik hale getirildi
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) azaltıldı, ekran parlakları daha kontrollü

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 150W, Size: 2.5m, Spread: 60°, Color Temperature: 3200K (Blackbody), Location: (-2, 1, 2) relative to subject
- **World & Volume:** World: Nishita Sky, Sun Elevation: -10° (gece/odaklı ortam), Principled Volume Density: 0.001 (hafif toz), Anisotropy: 0.0
- **Compositor:** Glare (Fog Glow, Threshold: 0.8, Size: 8), Lens Distortion (Dispersion: 0.02), Color Balance (Lift: #101010, Gamma: #303030, Gain: #707070)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `14.0` lux | Source Angle `2.6°` | Temp `4400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.5`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(0.85) saturate(0.75) brightness(0.82) sepia(0.12)`
- **SVG `feColorMatrix`:** `0.85 0 0 0 0 0 0.85 0 0 0 0 0 0.85 0 0 0 0 0 1 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 30% 40%, #F0101033 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.75) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 35% 45%, #F0101022 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(0.85) saturate(0.75) brightness(0.82) sepia(0.12)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 30% 40%, #F0101033 0%, transparent 60%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 35% 45%, #F0101022 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.75) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ekran parlaması ana ışık kaynağı olarak kullanıldığında, ortam gölgelerini koruyarak kontrastı artırır ve odaklanma hissiyatı yaratır.**
  - *Effect:* İzleyici ekranın içine çekilir, teknik odaklanma ve gizem hissi olur.
  - *Parameter:* `Area Light Power: 150W, Size: 2.5m, World Strength: 0.1`
- **Orta tonları koyulaştırarak ve parlakları bastırarak sinematik bir 'karanlık stüdyo' görünümü elde edilir.**
  - *Effect:* Dramatik tonlama, gizem ve yoğun çalışma atmosferi yaratır.
  - *Parameter:* `Color Balance Gamma: #303030, Gain: #707070, Filmic Log conversion`
- **Kırmızı akcent rengi (uyarı metni) gri tonlamalı arka plana karşı pop-out etki yaratır ve dikkati çeker.**
  - *Effect:* Uyarı ve önem hissi, görsel hiyerarşi oluşturur.
  - *Parameter:* `Emission Shader Strength: 5.0, Color: #F01010`

### Anti-Patterns to Avoid
- ⚠️ Ortamda fazla dolgu ışığı kullanmak gölge derinliğini ve sinematik kontrastı bozar.
- ⚠️ Parlak alanları aşırı açmak highlight'ları yıkar ve 'flat' görünüm yaratır.
- ⚠️ Sıcaklık biasını aşırı artırmak sahneyi yanlış bir 'güneşli' hissi vererek karanlık odanın atmosferini bozar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
