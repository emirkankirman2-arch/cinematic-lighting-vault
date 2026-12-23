---
title: "Hair Light / Edge Light Ayrımı ve Derinlik Ayrımı"
description: "Portrait Key / Fill / Rim study: Hair Light / Edge Light Ayrımı ve Derinlik Ayrımı — key/fill 8:1 veya daha yüksek; çok yüksek dramatik kontrast., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "Why_Bother_with_a_Hair_Light_b50BUgXwWEc"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# Hair Light / Edge Light Ayrımı ve Derinlik Ayrımı

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; çok yüksek dramatik kontrast.`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Karamsar, içe dönük ve gizemli bir sessizlik; izleyici karakterin duygularını gölgelerle peş peşe takip ederken, hafif bir ışık çizgisiyle umut veya varlık hissi yaratır.
- **Emotional Keywords:** `gizem`, `melankoli`, `izolasyon`, `derinlik`, `sessizlik`
- **Tension & Warmth:** Çok düşük ortalama parlaklık ve ağır gölgeler izleyicide yüksek gerilim yaratır; sıcaklık dengeli/notr kalırken, kenar ışığının hafif serin beyazı duygusal mesafeyi artırır.
- **Atmospheric Reference:** Noir ve modern psikolojik drama sahnesinin sessiz anına benzeyen, karakterin iç dünyasını gölge ile anlatan sinematik bir his.

## 2. Physical Lighting Setup
- **Key Light:** Karakterin yüzünün sol tarafına (kamera sağdan) gelen, düşük açıda, yumuşak ama yönlü bir ana ışık; serin-notr renk sıcaklığı, yüzün sadece yarısını aydınlatır.
- **Fill & Negative Fill:** Dolgu ışığı yok veya çok minimum; negatif dolgu (shadow blocker) ile gölgeler koyu tutulur, yüzün sağ tarafı neredeyse tam karanlıkta kalır.
- **Rim & Separation:** Karakterin başının üst kenarından ve omuz çizgisinden gelen ince bir hair light/edge light; arka plandan ayırır, siluet çizgisini vurgular ve 3 boyutlu hissi katar.
- **Practical Motivation:** Pencere ışığı veya oda içi yumuşak bir lamba; hair light ise arka planda gizli bir pratik ışık kaynağıyla motive edilir.
- **Volumetrics & Atmosphere:** Minimal hacimsel sis; toz parçacıkları veya hava yoğunluğu düşük, ışık hüzmesi sadece kenar ışığında belirgin.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#301010` `#503010` `#909090` `#303030`
- **Shadow Tint:** Koyu kırmızımsı-siyah / derin kahverengi gölge | **Highlight Tint:** Serin gri-beyaz / hafif notr parlaklık
- **Harmony:** Monochromatic dark / Analogous warm shadows with neutral highlights
- **Grading Notes:** S-Curve kontrast artırılmış, gölgeler koyu tutulurken parlak alanlar hafifçe kısılır; doygunluk düşük, filmic rolloff ile doğal ton geçişi.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler koyu kalır, lift değişikliği minimum (0.0 luma delta)
  - *Gamma (Midtones):* Orta tonlar değişmez (0.0 luma delta), kontrast kısıtlaması korunur
  - *Gain (Highlights):* Parlak alanlar hafifçe kısılır (-1.0 luma delta), highlight rolloff uygulanır
  - *Contrast / S-Curve:* Kontrast aralığı %32 azalır, S-curve daha yumuşatılır ama genel yüksek kontrast korundu
  - *Saturation:* Doygunluk %26.4 azalır, renkler daha mat ve sinematik olur
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafifçe azalır, kenar ışığı daha net ve ince kalır

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area Light, güç 150-250 W, boyut 1.2-2.0 m, Spread 60°, renk sıcaklığı 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky düşük güneş açısı veya HDRI; Principled Volume Density 0.001-0.003, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow) düşük eşik, Lens Distortion hafif, Color Balance gölgelere kırmızımsı-siyah, parlaklara serin gri

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `5400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.12) saturate(0.74) brightness(0.94) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.95 0 0 0 0 0 0.95 0 0 0 0 0 0.95 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 80% 15%, rgba(144,144,144,0.35) 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(8,10,16,0.72) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 78% 18%, rgba(144,144,144,0.25) 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.12) saturate(0.74) brightness(0.94) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 80% 15%, rgba(144,144,144,0.35) 0%, transparent 60%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 78% 18%, rgba(144,144,144,0.25) 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(8,10,16,0.72) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışık yüzün sadece bir yarısını aydınlatsın, diğer yarısı gölgede kalsın.**
  - *Effect:* Karakterin iç dünyasında gizem ve duygusal karmaşa yaratır.
  - *Parameter:* `Area Light yönü ve açısı; negatif dolgu ile gölge kontrolü`
- **Hair light/edge light arka plandan ince bir çizgi olarak gelsin, yüzü aydınlatmasın.**
  - *Effect:* Karakteri arka plandan ayırır, derinlik ve varlık hissini artırır.
  - *Parameter:* `Rim Light (Spot veya Area), düşük güç, yüksek Spread, arka taraftan konumlandırma`
- **Dolgu ışığı yok veya çok minimum tutulur, negatif dolgu ile gölgeler koyu tutulur.**
  - *Effect:* Yüksek kontrastla dramatik gerilim ve izolasyon hissi yaratır.
  - *Parameter:* `Fill Light gücü sıfır veya çok düşük; Shadow Blocker/Flag kullanımı`

### Anti-Patterns to Avoid
- ⚠️ Yüzün tamamını eşit şekilde aydınlatmak (flat lighting), gölge derinliğini ve gizemi ortadan kaldırır.
- ⚠️ Hair light'in yüzüne sıçraması, ayrım etkisini bozar ve ışığı kaba kılar.
- ⚠️ Aşırı dolgu ışığı kullanımı, chiaroscuro atmosferini ve duygusal gerilimi yıkar.
- ⚠️ Yüksek doygunluklu renkler, karamsar ve sinematik hissi bozar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
