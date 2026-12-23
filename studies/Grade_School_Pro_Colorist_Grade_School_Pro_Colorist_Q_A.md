---
title: "Grade School Pro Colorist Q&A – DaVinci Resolve Fusion Look-Dev Işıklandırma ve Renk Analizi"
description: "Color Grading & Look-Dev study: Grade School Pro Colorist Q&A – DaVinci Resolve Fusion Look-Dev Işıklandırma ve Renk Analizi — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting rec"
source_id: "Grade_School_-_Pro_Colorist_Q_A_JxWiT5lv6Fw"
category: "color_grading_lookdev"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [color_grading_lookdev, lighting, color-grading, blender, unreal-engine, remotion]
---

# Grade School Pro Colorist Q&A – DaVinci Resolve Fusion Look-Dev Işıklandırma ve Renk Analizi

> **Category:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, soğuk ve koyu bir ofis ortamında ısıtılmış, samimi ve eğitici bir sohbet ortamı yaratır; izleyici hem profesyonel bir colorist stüdyosunun sessik odaklanmasını hem de canlı yayının samimiyetini hissetmektedir.
- **Emotional Keywords:** `samimiyet`, `eğitim`, `odaklanma`, `soğuk-ofis`, `sıcak-ışık`
- **Tension & Warmth:** Gölgelerin baskınlığı ve orta tonların koyu kalması izleyicide derin odaklanma ve ciddiyet yaratırken, yüzlerdeki hafif amber sıcaklığı ve arka planın parlak alanları samimiyet ve güven duygusu ekler.
- **Atmospheric Reference:** Sinematik bir 'behind-the-scenes' hissi; koyu arayüz panelleri ve parlak izleyici penceresi arasındaki kontrast, post-produksiyon atölyesinin gizemli ve yoğun atmosferini yansıtır.

## 2. Physical Lighting Setup
- **Key Light:** Ön taraftan, hafif soldan gelen büyük ve yumuşak bir ana ışık (softbox/LED panel), yüzü eşit olarak aydınlatır; renk sıcaklığı yaklaşık 5600K, gölgeler yumuşak ve geniş.
- **Fill & Negative Fill:** Dolgu ışığı minimum; gölgelerin koyu kalması için negatif dolgu (shadow blocker) veya ofis duvarlarının koyu tonu kullanılmış, kontrast yüksek tutulmuştur.
- **Rim & Separation:** Arka plandaki pencere veya arka ışık kaynağı, konuşmacıların omuz ve baş kenarlarında ince bir kenar ışığı (rim) oluşturur, arka plandan ayrım sağlar.
- **Practical Motivation:** Sahne içindeki bilgisayar monitörleri ve arka plandaki ofis ışıkları pratik ışık kaynağı olarak görülebilir, ancak ana aydınlatma dışarıdan getirilen profesyonel softbox'tur.
- **Volumetrics & Atmosphere:** Hacimsel sis yok; ofis ortamında temiz hava, ışık hüzmesi minimum, sadece monitör parlaklığından hafif bloom etkisi.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#503030` `#101010` `#505030` `#303010`
- **Shadow Tint:** Koyu gri-kahverbeni, hafif siyah-mavi eğilimli | **Highlight Tint:** Sarımsı-amber, ısıtılmış beyaz
- **Harmony:** Analogous Warm (koyu gri, kahverbeni, amber)
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler derinleştirilmiş, orta tonlar hafifçe koyu tutulmuş, parlak alanlarda ince bir amber rolloff mevcut, doygunluk düşük ve doğal.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %9 daha koyu ve derinleştirilmiş
  - *Gamma (Midtones):* Orta tonlar %14 daha koyu, odaklanma artırılmış
  - *Gain (Highlights):* Parlak alanlar %50 daha parlak, monitör ve pencere vurgulanmış
  - *Contrast / S-Curve:* Kontrast aralığı %120 artırılmış, sert S-curve uygulanmış
  - *Saturation:* Doygunluk %3.8 hafif artış, doğal görünüm korunmuş
  - *Halation / Bloom:* Highlight kenar parlaması minimum, monitörlerde hafif bloom

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Look-Dev Area Key, Power 185W, Size 1.8m, Spread 68°, Blackbody 3400K + AgX Punchy S-Curve
- **World & Volume:** World: Nishita Sky, Sun Elevation 30°, Volume: Principled Volume Density 0.001, Anisotropy 0.0
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Shadows: #101010, Highlights: #FFAE42)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.20) saturate(1.04) brightness(0.94) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.98 0.02 0.00 0.00 0.00 0.02 0.96 0.02 0.00 0.00 0.00 0.02 0.94 0.00 0.00 0.00 0.00 0.00 1.00 0.00`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.20) saturate(1.04) brightness(0.94) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yumuşak ana ışık + minimum dolgu = yüksek kontrast ve odaklanma**
  - *Effect:* İzleyiciye profesyonel ve ciddi bir post-produksiyon ortamı hissi verir
  - *Parameter:* `Area Light Size 1.2m, Power 150W, Fill minimum`
- **Arka plandaki pencere/monitor = kenar ışığı ve ayrım**
  - *Effect:* Konuşmacıyı arka plandan ayırır, derinlik katar
  - *Parameter:* `Rim Light, Strength 0.6, Position behind subject`
- **Amber sıcaklık eklemek = samimiyet ve canlılık**
  - *Effect:* Soğuk ofis ortamına ısıtılmış, dostça bir ton katar
  - *Parameter:* `Color Balance Highlights: #FFAE42, Temperature shift +12%`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift aşırı) → kontrast kaybı ve sığ görünüm
- ⚠️ Parlak alanları aşırı eritmek → monitör detaylarının kaybolması
- ⚠️ Doygunluğu aşırı artırmak → doğal colorist estetiğinin bozulması
- ⚠️ Koyu arayüz panellerini (#101010, #303030, #505030) chiaroscuro_noir olarak etiketlemek → program arayüzü karışıklığı

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
