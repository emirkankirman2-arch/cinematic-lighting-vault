---
title: "Close-Up Işığı Taşıma ve Chiaroscuro Portre Işıklandırma"
description: "Portrait Key / Fill / Rim study: Close-Up Işığı Taşıma ve Chiaroscuro Portre Işıklandırma — key/fill 8:1 veya daha yüksek; yüksek dramatik kontrast, gölgelerin ağır basmasını sağlar., Blender 4.x, UE5 Lumen & Remotion CS"
source_id: "How_Far_Can_You_Move_the_Lights_for_a_Close-Up_0UhrSM9YLo4"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# Close-Up Işığı Taşıma ve Chiaroscuro Portre Işıklandırma

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; yüksek dramatik kontrast, gölgelerin ağır basmasını sağlar.`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelerin ağır basmasıyla izleyiciyi içe dönük, soğuk ve düşündürücü bir haliyle sarmalar; yüzün ışığa açılan kısımları ise samimiyet ve şeffaflık hissiyatı yaratır.
- **Emotional Keywords:** `gizem`, `samimiyet`, `dramatik`, `soğukluk`, `derinlik`
- **Tension & Warmth:** Yüksek kontrastlı gölge/ışık dengesi, izleyicide hafif bir gerilim ve merak oluşturur; neutral sıcaklık ise duygusal aşırıya kaçmadan objektif bir bakış açısı sunar.
- **Atmospheric Reference:** Noir sineması ve modern minimal portre fotoğrafının hissiyatı; gölgelerin karakteri tanımladığı, anlatıya ağırlık katan bir atmosfer.

## 2. Physical Lighting Setup
- **Key Light:** Kamera ekseninden yaklaşık 45° sağdan, hafif yukarıdan gelen yumuşak büyük kaynak; yüzün bir tarafını tanımlayan, diğer tarafı gölgeye bırakarak hacim yaratan ana ışık.
- **Fill & Negative Fill:** Dolgu ışığı çok düşük veya yoktur; negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutulur ve kontrast korunur.
- **Rim & Separation:** Arka kenardan gelen hafif kenar ışığı (rim/kicker), başın ve omuzun arka plandan ayrılmasını sağlar; derinlik ve üç boyutluluk hissiyatı artırır.
- **Practical Motivation:** Pencere ışığı veya büyük softbox gibi doğal bir ışık kaynağı motivasyonu; sahnede görünür bir lambalar yoktur ama ışık yönü mantıksaldır.
- **Volumetrics & Atmosphere:** Hacimsel sis yok; temiz, kontrollü stüdyo ortamında toz veya ışık hüzmesi minimum düzeyde tutulur.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#505050` `#707070` `#303030` `#507050`
- **Shadow Tint:** Koyu charcoal / hafif yeşil-gri tonlama | **Highlight Tint:** Neutral gri-beyaz, çok hafif sıcaklık
- **Harmony:** Monochromatik gri tonlamalı palet; düşük renk çelişkisi, ton üzerinden hikaye anlatımı
- **Grading Notes:** S-Curve kontrast artırılmış; gölgeler koyu tutulurken orta tonlar hafif açılmış, doygunluk neredeyse korumalı (delta -0.6%), filmic rolloff uygulanmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %12 daha koyulaştırılmış (shadow_luma_delta -12.0)
  - *Gamma (Midtones):* Orta tonlar %18 daha açık (midtone_luma_delta 18.0)
  - *Gain (Highlights):* Parlak alanlar %20 daha parlak (highlight_luma_delta 20.0)
  - *Contrast / S-Curve:* Kontrast aralığı %14 genişlemiş; S-curve sertliği artırılmış, gölge-parlak ayrımı netleşmiş
  - *Saturation:* Doygunluk neredeyse değişmemiş (-0.6%), renk korumalı bir görünüm
  - *Halation / Bloom:* Highlight kenar parlaması minimum; temiz, keskin bir görünüm korunmuştur

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, güç 150W, boyut 1.2m x 1.2m, Spread 60°, Blackbody 5600K, konum: kamera ekseninden 45° sağ, 30° yukarı
- **World & Volume:** World: Nishita Sky, güç 0.15; Volume: Principled Volume, Density 0.001, Anisotropy 0.0 (minimum sis)
- **Compositor:** Glare (Fog Glow) düşük yoğunlukta, Lens Distortion çok hafif, Color Balance ile gölgelere hafif charcoal tonu, parlaklara neutral beyaz

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `5400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.58`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.99) brightness(0.94) sepia(0.03)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.99) brightness(0.94) sepia(0.03)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığı kamera ekseninden 45° taşımak, yüzün bir tarafını gölgeye bırakır ve hacimsel derinlik yaratır.**
  - *Effect:* İzleyiciye gizem ve duygusal ağırlık hissiyatı verir; yüz ifadesi daha dramatic okunur.
  - *Parameter:* `Area Light konumu X/Y ekseninde 45° açılıyor, boyut 1.2m olarak ayarlanıyor`
- **Negatif dolgu kullanarak gölgeleri koyu tutmak, kontrastı %8:1 seviyesine çıkarmak.**
  - *Effect:* Yüksek kontrast, izleyicide tense ve odaklanmış bir duygusal durum yaratır.
  - *Parameter:* `Fill light gücü 0 veya çok düşük; negative fill plane ekleniyor`
- **Arka kenardan hafif rim ışığı eklemek, konuyu arka planından ayırır ve üç boyutluluğu vurgular.**
  - *Effect:* Derinlik hissiyatı artar; portre daha canlı ve profesyonel görünür.
  - *Parameter:* `Rim Light: Area Light, güç 60W, konum arka kenar, Spread 30°`

### Anti-Patterns to Avoid
- ⚠️ Aşırı dolgu ışığı kullanmak gölgeleri siler ve chiaroscuro etkisini yok eder.
- ⚠️ Doğrudan önden gelen sert flash ışığı yüzdeki hacmi ve gölge detaylarını kayboltırır.
- ⚠️ Yüksek doygunluklu renk filtreleri neutral portre tonunu bozar ve samimiyeti azaltır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
