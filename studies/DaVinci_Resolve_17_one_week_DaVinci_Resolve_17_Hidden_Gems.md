---
title: "DaVinci Resolve 17 Hidden Gems – One Week Later: Chiaroscuro Grading Breakdown"
description: "Color Grading & Look-Dev study: DaVinci Resolve 17 Hidden Gems – One Week Later: Chiaroscuro Grading Breakdown — key/fill 8:1+ yüksek dramatik kontrast oranı., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "DaVinci_Resolve_17_one_week_later_Hidden_Gems_pzYKok_e7vY"
category: "color_grading_lookdev"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [color_grading_lookdev, lighting, color-grading, blender, unreal-engine, remotion]
---

# DaVinci Resolve 17 Hidden Gems – One Week Later: Chiaroscuro Grading Breakdown

> **Category:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast oranı.`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, koyu gölgelerle sarmalanmış, düşük parlaklıkta bir gizem ve içe dönük huzur hissiyatı yaratıyor; izleyici, ışığın sadece belirli noktalara sızdığı bir sinema odasında olduğu gibi kendini hissediyor.
- **Emotional Keywords:** `gizem`, `içe dönüklük`, `dramatik`, `sakin`, `sinematik`
- **Tension & Warmth:** Yüksek kontrastlı gölge/ışık dengesi, izleyicide hafif bir gerilim ve odaklanma duygusu oluştururken, sıcaklık kayması (warmth +7) bu geriliği yumuşatarak yakınlık ve organic bir ısı hissiyatı ekliyor.
- **Atmospheric Reference:** Noir ve modern sinema gradingine benzeyen, gölge baskın bir atmosfer; karelerin büyük kısmının karanlık kalması, izleyicinin dikkatini ışığın vurduğu küçük alanlara zorla çekiyor.

## 2. Physical Lighting Setup
- **Key Light:** Sağ-üstten gelen, yumuşak ama yönlü bir ana ışık; konu üzerindeki parlakları tanımlarken gölgeleri derin tutuyor. Sertlik orta seviyede, renk sıcaklığı nötrden hafif sıcak.
- **Fill & Negative Fill:** Dolgu ışığı çok sınırlı; negatif dolgu (shadow blocker) kullanımı gölgeleri daha da koyu tutuyor, kontrastı artırıyor.
- **Rim & Separation:** Arka kenar ışığı (rim/kicker) konuyu arka plandan ayırıyor, özellikle saç ve omuz hatlarında ince bir parlaklık çizgisi oluşturuyor.
- **Practical Motivation:** Pencere veya stüdyo softbox gibi görünür bir ışık kaynağı motivasyonu var; ışığın doğal bir kaynaktan geldiği izlenimi veriliyor.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yoğunluğu düşük; atmosférik derinlik daha çok gölge tonlarıyla sağlanıyor.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#101010` `#505050` `#707070` `#909090`
- **Shadow Tint:** Koyu gri / nötr siyah, hafif mavi-zeminli gölge eğilimi | **Highlight Tint:** Hafif beyaz-gri, çok sınırlı parlak alan
- **Harmony:** Monochromatic Gri / Nötr (Neutral Monochrome)
- **Grading Notes:** S-curve kontrastı güçlendirilmiş, filmic rolloff uygulanmış; doygunluk %14.1 azaltılmış, tonlar daha mat ve sinematik bir görünüm kazanıyor.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %7 daha koyulaştı (lift aşağı çekildi)
  - *Gamma (Midtones):* Orta tonlar %39 daha koyulaştı (gamma büyük ölçüde aşağı çekildi)
  - *Gain (Highlights):* Parlak alanlar %75 daha koyulaştı (gain ciddi şekilde kısıldı)
  - *Contrast / S-Curve:* Kontrast aralığı %88 azaldı, S-curve daha sertleşti, gölgeler ve beyazlar daha ayrı tutuldu
  - *Saturation:* Doygunluk %14.1 azaltıldı, renkler daha susturuldu
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) azaltıldı, parlak alanlar daha temiz ve koyu tutuldu

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Boyut 1.2m, Spread 60°, Blackbody 5600K (hafif sıcaklık için 6500K'e yakın)
- **World & Volume:** World: Nishita Sky, Strength 0.3; Volume: Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion hafif, Color Balance (Shadows: #101010, Highlights: #909090)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `14.0` lux | Source Angle `1.2°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.86) brightness(0.84) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1.05 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.86) brightness(0.84) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Gölgeleri koyu tutmak ve orta tonları aşağı çekmek, izleyiciyi ışığın vurduğu küçük alana odaklar.**
  - *Effect:* Gizem ve içe dönüklük hissiyatı artar, sahnede bir sinema odası atmosferi oluşur.
  - *Parameter:* `Area Light Power düşük tutulur, World Strength azaltılır, Volume Density eklenir.`
- **Rim ışığı konuyu arka plandan ayırır ve derinlik sağlar.**
  - *Effect:* Konu daha üç boyutlu ve canlı görünür, gölge baskın sahnede ayrım netleşir.
  - *Parameter:* `Arka tarafta konuya doğru yönlü ikinci bir Area Light (Rim/Kicker) eklenir.`
- **S-curve kontrastını güçlendirmek, gölgeleri ve beyazları daha ayrı tutar.**
  - *Effect:* Dramatik kontrast ve sinematik görünüm kazanılır, izleyici dikkati yönlendirilir.
  - *Parameter:* `Compositor'de RGB Curves ile S-eğri uygulanır, AgX Punchy kullanılır.`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift'i yukarı çıkarmak), chiaroscuro hissiyatını ve dramatiği bozar.
- ⚠️ Parlak alanları aşırı canlandırmak (gain'i yükseltmek), highlight detail kaybına ve plastik görünüme yol açar.
- ⚠️ Doygunluğu yüksek tutmak, mat ve sinematik tonu bozar, görüntüyü video gibi kasıtlı görünür hale getirir.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
