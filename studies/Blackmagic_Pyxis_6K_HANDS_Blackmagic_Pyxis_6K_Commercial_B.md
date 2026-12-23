---
title: "Blackmagic Pyxis 6K Commercial Breakdown – Chiaroscuro Interior Lighting & Grade"
description: "Chiaroscuro & Noir study: Blackmagic Pyxis 6K Commercial Breakdown – Chiaroscuro Interior Lighting & Grade — key/fill 8:1 veya daha yüksek (yüksek dramatik kontrast), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting re"
source_id: "Blackmagic_Pyxis_6K_-_HANDS_On_-_Commercial_Breakdown_2_W_dsd-DDus4"
category: "chiaroscuro_noir"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [chiaroscuro_noir, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blackmagic Pyxis 6K Commercial Breakdown – Chiaroscuro Interior Lighting & Grade

> **Category:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek (yüksek dramatik kontrast)`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, koyu gölgeler ve sınırlı ışık kaynağıyla izleyiciyi yakın, gizli ve duygusal bir intimiteye çeker; gölgelerdeki gizlilik, merak ve hafif bir mélankoli hissiyatı oluşturur.
- **Emotional Keywords:** `gizlilik`, `merak`, `intimite`, `dramatik`, `sessizlik`
- **Tension & Warmth:** Yüksek kontrastlı gölge/ışık dengesi, izleyicide gerilimi artırırken, koyu kızılımsı ve neutral tonlar sıcak ama kısıtlanmış bir atmosfer yaratır.
- **Atmospheric Reference:** Noir sinema ve modern indie dramaların gölge odaklı ışık anlayışını hatırlatır; kare içinde gizli ve açıklanan alanlar arasında bir duygusal gerilim vardır.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-solaya hafif bir açıyla gelen, yumuşak ama yönlü bir ana ışık; yüzün bir yarısını aydınlatır, diğer yarısı gölgede kalır. Sıcaklık yaklaşık 3200-3600K (tungsten/pratik ışık motivasyonu).
- **Fill & Negative Fill:** Dolgu ışığı çok az veya yoktur; negatif dolgu (bayrak/koruma) kullanılarak gölgeler koyu tutulur, kontrast yüksek tutulur.
- **Rim & Separation:** Arka kenarda hafif bir kenar ışığı (rim/kicker) mevcut; başın üst kenarı ve omuz hatı arka plandan ayrılarak derinlik hissi katılır.
- **Practical Motivation:** Sahne içinde görünür masa lambası veya pencere ışığı gibi pratik bir ışık kaynağı motivasyonu var; ışığın yönü bu kaynaktan türetilmiş gibi düzenlenmiştir.
- **Volumetrics & Atmosphere:** Hacimsel sis yoğun değil; toz parçacıkları veya hava hüzmesi minimum seviyede, ışık kırılmaları sınırlıdır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#505050` `#301010` `#303010`
- **Shadow Tint:** Koyu kızılımsı-mor (deep crimson/plum) gölge eğilimi | **Highlight Tint:** Hafif amber-sarı (warm amber) parlak alan eğilimi
- **Harmony:** Analogous Warm (kızılımsı-kahverengi-sarı) ve Complementary gölge-ışık karşıtlığı
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler koyu tutulmuş, orta tonlar hafifçe açılmış, filmic rolloff uygulanmış, doygunluk hafifçe kısılmış (-10.5%).
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler (Lift) %11.2 daha koyu tutulmuş, siyah tonlarda detay kısıtlanmış
  - *Gamma (Midtones):* Orta tonlar (Gamma) %22.0 daha parlak/açık hale getirilmiş, yüz detayları öne çıkarılmış
  - *Gain (Highlights):* Parlak alanlar (Gain) %87.0 daha güçlü, highlight'larda parlama artmış
  - *Contrast / S-Curve:* Kontrast aralığı %71.0 artmış, S-curve sertleşmiş, gölge-parlak ayrımı keskinleştirilmiş
  - *Saturation:* Doygunluk %10.5 azalmış, renkler daha mat/doğal görünüyor
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafifçe artmış, ışık kenarlarında yumuşak parlama var

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Tight Directional Area/Spot Key, Power 260W, Size 0.45m, Spread 28°, Blackbody 5200K (8:1+ Ratio)
- **World & Volume:** World: Nishita Sky (sun elevation -10°), Volume: Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow, threshold 0.8), Lens Distortion (dispersion 0.02), Color Balance (lift -0.02, gamma 0.05, gain 1.1)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `6.2` lux | Source Angle `0.65°` | Temp `4200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.015`
- **Post Process Volume:** EV100 `[-2.0, 1.5]` | Bloom `0.45` | Vignette `0.62`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.71) saturate(0.895) brightness(0.96) sepia(0.04) hue-rotate(-2deg)`
- **SVG `feColorMatrix`:** `0.45 0.25 0.10 0 0 0.20 0.55 0.15 0 0 0.10 0.20 0.60 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.71) saturate(0.895) brightness(0.96) sepia(0.04) hue-rotate(-2deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrast (8:1+) gölge/ışık dengesi, yüzün sadece bir yarısını aydınlatarak gizlilik ve merak yaratır.**
  - *Effect:* İzleyiciye duygusal gerilim ve intimite hissiyatı verir; gizli alanlar merakı tetikler.
  - *Parameter:* `Key Light Power/Size ve Negative Fill (bayrak) kullanımı`
- **Gölgeleri koyu tutmak (lift azaltmak) siyah tonlarda detayı kısıtlar ve dramatik kontrastı artırır.**
  - *Effect:* Karanlık atmosfer, sessiz ve ciddi bir ton oluşturur; izleyici odaklanmaya zorlanır.
  - *Parameter:* `Color Balance Lift değeri düşürülür, Filmic/AgX shadow rolloff`
- **Orta tonları hafifçe açmak (gamma artırma) yüz detaylarını korurken gölge yoğunluğunu bozmaz.**
  - *Effect:* Yüz ifadeleri okunabilir olur, duygusal bağlantı kurulur ama karanlık his devam eder.
  - *Parameter:* `Color Balance Gamma değeri artırılır`
- **Highlight'ları güçlendirmek (gain artırma) ışık kenarlarında parlama ve halation efekti yaratır.**
  - *Effect:* Işık kaynakları canlı görünür, sahnede bir ışık hüzmesi ve derinlik hissı oluşur.
  - *Parameter:* `Compositor Glare/Fog Glow threshold ve gain`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift çok yüksek) chiaroscuro etkisini yok eder, sahnede düz ve cansız bir görünüm ortaya çıkar.
- ⚠️ Doygunluğu aşırı artırmak renkleri plastik ve unrealistik kılar, filmik doku kaybolur.
- ⚠️ Tüm yönlerden eşit ışıklandırmak (flat lighting) gölge derinliğini ortadan kaldırır, noir hissiyatı bozulur.
- ⚠️ Highlight'ları aşırı parlatmak (clipping) detay kaybına yol açar, parlak alanlarda beyaz çamaşır efekti oluşur.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
