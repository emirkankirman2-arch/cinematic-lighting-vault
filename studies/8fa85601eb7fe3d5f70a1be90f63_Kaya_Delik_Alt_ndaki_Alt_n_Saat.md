---
title: "Kaya Delik Altındaki Altın Saat: Chiaroscuro Doğa Manzarası"
description: "Chiaroscuro & Noir study: Kaya Delik Altındaki Altın Saat: Chiaroscuro Doğa Manzarası — key/fill 8:1+ yüksek dramatik kontrast (chiaroscuro), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "8fa85601eb7fe3d5f70a1be90f63ecf9"
category: "chiaroscuro_noir"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [chiaroscuro_noir, lighting, color-grading, blender, unreal-engine, remotion]
---

# Kaya Delik Altındaki Altın Saat: Chiaroscuro Doğa Manzarası

> **Category:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1+ yüksek dramatik kontrast (chiaroscuro)`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sessiz bir kaya deliği altında duran izleyici, hem koruma hem de gizli bir keşif heyecanı hisseder; sıcak altın ışık, umut ve gizem karışık bir duygusal titreşim yaratır.
- **Emotional Keywords:** `gizem`, `umut`, `sessizlik`, `keşif`, `sıcaklık`
- **Tension & Warmth:** Derin koyu gölgeler (chiaroscuro) izleyiciyi sarmalarken, delikten sızan altın ışık sıcak bir ışılama ile gölgeleri kırmızı-turuncu tonlara boğar; bu kontrast, izleyicide rahatlatıcı ama aynı zamanda merak uyandıran bir gerilim yaratır.
- **Atmospheric Reference:** Hayao Miyazaki'nın doğa odaklı sahnelerinin ve 'Princess Mononoke' gibi animelerin yarattığı huzurlu ama gizemli atmosferin canlı boyama versiyonudur.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten, kaya deliğinin kenarından sızan, sert ama geniş bir doğal gün ışığı; ışık kaynağı sahne dışında (motivasyon: güneş), ışınlar kaya yüzeyini kırmızı-turuncu olarak vurgular.
- **Fill & Negative Fill:** Sol taraftaki kaya duvarı ve delik içi kısımlarda negatif dolgu (shadow blocker) etkisiyle gölgeler derinleştirilir; dolgu ışığı minimumdur, sadece ortadaki su yüzeyinden yansıyan hafif mavi-turkuaz ışık gölgeleri yumuşatır.
- **Rim & Separation:** Kaya kenarlarında güçlü kenar ışığı (rim light) var; kırmızı-turuncu ışık, kaya yüzeyini arka plandan ayırarak 3 boyutlu derinlik sağlar.
- **Practical Motivation:** Kaya deliğinin açığı ve su yüzeyinden yansıyan ışık; görünür bir ışık kaynağı yok ama güneşin delikten sızması motivasyonudur.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis ve toz partikülleri, ışınların kaya içindeki yolculuğunu görünür kılar; su buğusu ve hava titreşimi atmosferik derinlik ekler.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#703030` `#709090` `#F0F0D0` `#703010` `#F0D0B0`
- **Shadow Tint:** Koyu kırmızı-kahverengi (#703030, #703010) | **Highlight Tint:** Altın-sarı-beyaz (#F0F0D0, #F0D0B0)
- **Harmony:** Complementary Teal-Orange (mavi-turkuaz gölgeler ile kırmızı-turuncu ışık)
- **Grading Notes:** S-curve kontrast eğrisi gölgeleri derinleştirirken parlak alanları altın sarıya döker; filmic rolloff ile highlight'larda yumuşak bir kırılma var; doygunluk orta seviyede, kırmızı ve turuncu tonlar öne çıkar.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha derinleştirilmiş, koyu kırmızı-kahverengi tonlara kaymış
  - *Gamma (Midtones):* Orta tonlar sıcaklaştı, kaya ve kum yüzeyleri daha canlı kırmızı-turuncuya dönüştü
  - *Gain (Highlights):* Parlak alanlar altın-sarıya dönüştü, highlight'larda hafif bir parılma (bloom) eklendi
  - *Contrast / S-Curve:* Yüksek kontrast S-curve uygulanmış, gölgeler ve parlak alanlar arasındaki ayrım güçlendirilmiş
  - *Saturation:* Kırmızı, turuncu ve sarı tonlarda doygunluk artırılmış, mavi-turkuaz gölgeler yumuşatılmış
  - *Halation / Bloom:* Işık kenarlarında hafif halation/bloom efekti, ışığın kaya yüzeyine sıçraması hissediliyor

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık kaynağı, Strength: 3.5, Size: 0.15, Spread: 15°, Color Temperature: 5200K (Blackbody), Position: sağ üst, 45° açı
- **World & Volume:** World: Nishita Sky, Sun Direction: sağ üst, Volume: Principled Volume Density: 0.02, Anisotropy: 0.3, Color: #F0D0B0
- **Compositor:** Glare (Fog Glow) Mix: 0.35, Lens Distortion: 0.05, Color Balance: Gain #F0D0B0, Lift #703030, Gamma 1.1

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `5200 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.022`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.55` | Vignette `0.45`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.18) brightness(0.94) sepia(0.12)`
- **SVG `feColorMatrix`:** `0.85 0.10 0.05 0 0 0.10 0.80 0.10 0 0 0.05 0.10 0.75 0 0 0 0 0 1.05 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #F0D0B066 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(12,14,20,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #F0D0B040 0%, transparent 42%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.18) brightness(0.94) sepia(0.12)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #F0D0B066 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #F0D0B040 0%, transparent 42%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(12,14,20,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Derin gölgeler + sınırlı ana ışık = gizem ve koruma hissiyatı**
  - *Effect:* İzleyiciyi sarmalayan güvenlik ve merak duygusu
  - *Parameter:* `Key Light Strength düşük, Volume Density yüksek`
- **Sıcak altın ışık + soğuk mavi gölge = duygusal kontrast**
  - *Effect:* Umut ve gizem karışık titreşim
  - *Parameter:* `Color Balance Gain sıcak, Lift soğuk`
- **Kenar ışığı (rim) = nesne-arkaplan ayrımı**
  - *Effect:* 3 boyutlu derinlik ve fiziki varlık hissi
  - *Parameter:* `Sun ışığı kenardan, Spread dar`

### Anti-Patterns to Avoid
- ⚠️ Tüm sahneye eşit ışık dağılımı (flat lighting) chiaroscuro etkisini yok eder
- ⚠️ Gölgeleri aşırı açmak (lift artırmak) gizem hissinin kaybolmasına neden olur
- ⚠️ Sıcak ışık tonunu neutralizing yapmak (beyaz dengeleme) altın atmosferi bozar
- ⚠️ Volumetric sis eksikliği ışığın yolculuğunu görünmez kılar

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
