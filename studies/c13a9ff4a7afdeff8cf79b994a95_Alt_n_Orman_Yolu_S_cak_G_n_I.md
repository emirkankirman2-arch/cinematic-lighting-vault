---
title: "Altın Orman Yolu - Sıcak Gün Işığı ve Volumetrik Sis"
description: "Natural Daylight & Golden Hour study: Altın Orman Yolu - Sıcak Gün Işığı ve Volumetrik Sis — key/fill 4:1 dengeli sinematik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "c13a9ff4a7afdeff8cf79b994a9538a0"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Altın Orman Yolu - Sıcak Gün Işığı ve Volumetrik Sis

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `4:1 dengeli sinematik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sıcak, huzur verici ve büyüleyici bir doğa sessizliği; ışığın yaprakların arkasından sızması izleyiciyi huzura kavuşturan, hatta biraz nostaljik bir duygularla doldurur.
- **Emotional Keywords:** `huzur`, `sıcaklık`, `merak`, `nostalji`, `merhamet`
- **Tension & Warmth:** Gölgeler yumuşak ve geniş, parlak alanlar ise altın sarısıyla dolu; bu denge izleyiciyi rahatlatırken, ormanın derinliklerine doğru ilerleme arzusunu da uyandırır.
- **Atmospheric Reference:** Hayao Miyazaki tarzı animasyon sahnesinin huzur verici ve büyüleyici atmosferine benzer; ışık ve gölge oyunu, hikaye anlatımında bir 'başlangıç' veya 'keşif' anı hissi yaratır.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten, yaprakların arkasından filtrelenen doğal güneş ışığı; yumuşak, geniş kaynak, 4500-5500 Kelvin sıcaklıkta, altın-amber tonunda.
- **Fill & Negative Fill:** Ortamdan yansıyan difüz dolgu ışığı; negatif dolgu kullanılmamış, gölgeler doğal olarak koyu kalmış ancak detay kaybetmemiştir.
- **Rim & Separation:** Ağaç gövdeleri ve yaprak kenarlarında ince bir kenar ışığı (rim light) mevcut; nesneleri arka plandan ayırır ve derinlik hissini artırır.
- **Practical Motivation:** Güneş ışığının orman örtüsü üzerinden sızması; doğal bir motivasyonla ışık kaynağı görünür değil ama etkisi hissedilir.
- **Volumetrics & Atmosphere:** Yoğun hacimsel sis ve toz parçacıkları; ışık ışınlarının (god rays) görünür olmasını sağlar, sahneye büyüleyici bir derinlik katar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#503030` `#503050` `#705050` `#705030`
- **Shadow Tint:** Koyu kahverengi ve moraltı gölgeler, soğuk bir kontrast sağlar. | **Highlight Tint:** Altın sarı ve amber parlaklıklar, ışığın sıcaklığını vurgular.
- **Harmony:** Analogous Warm (sıcak analog renk uyumu) - sarı, kahverengi, amber tonları bir arada.
- **Grading Notes:** Yumuşak S-curve kontrast, filmic rolloff ile parlak alanların yumuşak geçişi; doygunluk orta seviyede, doğal görünüm korunmuştur.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler biraz açılmış, detay koruması artmış, koyu tonlarda moraltı kayması azaltılmış.
  - *Gamma (Midtones):* Orta tonlar sıcaklaştırılmış, altın sarı vurguları güçlendirilmiş.
  - *Gain (Highlights):* Parlak alanlarda hafif bir parlaklık artışı, ışığın ışınları daha belirgin hale getirilmiş.
  - *Contrast / S-Curve:* Orta seviyede S-curve, kontrast dengeli, gölge ve parlak alanlar arasında yumuşak geçiş.
  - *Saturation:* Sarı ve kahverengi tonlarda hafif doygunluk artışı, doğal görünüm bozulmadan canlılık eklenmiş.
  - *Halation / Bloom:* Parlak alan kenarlarında hafif halation/bloom efekti, ışığın sızma hissi artırılmış.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık kaynağı, Strength: 3.5, Size: 0.15, Spread: 15°, Blackbody: 4800K
- **World & Volume:** World: Nishita Sky, Sun Direction: 45° elevation, 135° rotation; Principled Volume Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (sıcaklık artışı), Vignette

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.12) saturate(1.18) brightness(0.98) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.95 0.05 0.02 0 0 0.05 0.90 0.05 0 0 0.02 0.05 0.85 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)`
- **Vignette:** `radial-gradient(circle at center, transparent 55%, rgba(12,14,20,0.45) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 70% 25%, #FFAE4238 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.12) saturate(1.18) brightness(0.98) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 70% 25%, #FFAE4238 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 55%, rgba(12,14,20,0.45) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Güneş ışığının yaprak örtüsü üzerinden filtrelenmesi, hacimsel sis ile birleştiğinde god rays (ışık ışınları) oluşur.**
  - *Effect:* İzleyiciye büyüleyici, huzur verici ve keşif duygusu yaratan bir atmosfer oluşturur.
  - *Parameter:* `Principled Volume Density ve Anisotropy ayarları`
- **Yumuşak gölgeler ve geniş parlak alanlar, 4:1 kontrast oranında dengeli bir sinematik görünüm sağlar.**
  - *Effect:* Görsel rahatlama ve doğal bir ışık-gölge denge hissi verir.
  - *Parameter:* `Sun ışık boyutu (Size) ve Strength ayarları`
- **Kenar ışığı (rim light) kullanımı, nesneleri arka planından ayırır ve derinlik hissini artırır.**
  - *Effect:* Sahne üç boyutluluğunu vurgular, izleyicinin odaklanmasını sağlar.
  - *Parameter:* `Rim Light (Area Light) konumu ve gücü`

### Anti-Patterns to Avoid
- ⚠️ Aşırı sert gölgeler ve yüksek kontrast, huzur verici atmosféri bozar.
- ⚠️ Soğuk mavi tonların baskın olması, altın gün ışığının sıcaklığını ortadan kaldırır.
- ⚠️ Fazla doygunluk, doğal görünümü bozar ve sahneyi yapay kılar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
