---
title: "DaVinci Resolve 20 Color Grading Tutorial – Chiaroscuro Office Portrait"
description: "Portrait Key / Fill / Rim study: DaVinci Resolve 20 Color Grading Tutorial – Chiaroscuro Office Portrait — key/fill 8:1 veya daha yüksek (yüksek dramatik kontrast), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting reci"
source_id: "Can_I_grade_better_with_Resolve_20_DaVinci_Resolve_tutorial_zrllDEOC8yE"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# DaVinci Resolve 20 Color Grading Tutorial – Chiaroscuro Office Portrait

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek (yüksek dramatik kontrast)`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelere sığınmış, yalnız ve içe dönük bir huzur hissiyatı verir; izleyici, karakterin düşüncelerinin derinliklerine giren bir soğukluk ve gizlilik duygusu yaşar.
- **Emotional Keywords:** `gizlilik`, `derinlik`, `tekelileşme`, `soğukluk`, `içe dönüklük`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler izleyicide bir gerilim yaratırken, kırmızı eşarp ve masa lambası ışığı sınırlı bir ısı kaynağı olarak duygusal bağ kurar.
- **Atmospheric Reference:** Noir sinema ve modern psikolojik gerilim filmlerinin karakter odaklı aydınlatma dilini anımsatır.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan hafif önden gelen, yumuşak ama yönlü bir ana ışık; yüzün sağ yarısını açıklar, sol tarafı gölgeye bırakır. Renk sıcaklığı yaklaşık 3200K (tungsten/ambers).
- **Fill & Negative Fill:** Dolgu ışığı çok az veya yoktur; negatif dolgu (shadow blocker) ile gölgeler koyu tutulur, yüzün sol tarafı neredeyse siyah kalır.
- **Rim & Separation:** Arka plandaki duvardan hafif bir kenar ışığı (rim) algılanır; başın sağ kenarı ve omuz hattı ayrım sağlar, arka plandan ayrım netleştirilir.
- **Practical Motivation:** Masa üzerindeki lambalar ve arka plandaki noellük ışıklar pratik ışık kaynağı olarak motivasyon sağlar; monitörlerin yeşil/mavi parlaması da ortam ışığına katkıda bulunur.
- **Volumetrics & Atmosphere:** Hacimsel sis yoğun değil; toz parçacıkları hafifçe görünür, ışık hüzmesi sınırlıdır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#101030` `#301010` `#103030`
- **Shadow Tint:** Derin siyah-koyu mavi (#101030) ve koyu kırmızı (#301010) karışımı | **Highlight Tint:** Sıcak amber/portakal (#FFAE42 tonlarında) ve hafif beyaz
- **Harmony:** Complementary Teal-Orange (koyu mavi-gölgeler ile sıcak ışıklar)
- **Grading Notes:** S-curve kontrastı güçlendirilmiş, gölgeler aşağı basılmış, parlak alanlar hafifçe yükseltilmiş; doygunluk orta seviyede, filmic rolloff uygulanmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %5 daha koyulaştırılmış (shadow_luma_delta -5.0)
  - *Gamma (Midtones):* Orta tonlar neredeyse değişmemiş, hafif koyulaşma (-1.0)
  - *Gain (Highlights):* Parlak alanlar %3 daha açık (highlight_luma_delta +3.0)
  - *Contrast / S-Curve:* Kontrast aralığı %3 daralmış ama S-curve sertliği artmış, gölge-parlak ayrımı netleşmiş
  - *Saturation:* Doygunluk %16.3 artırılmış, kırmızı ve yeşil tonlar daha belirgin
  - *Halation / Bloom:* Masa lambası etrafında hafif bloom/halation eklenmiş, highlight kenarları yumuşatılmış

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Softbox Area Light, Power 220W, Size 1.4m, Spread 55°, Blackbody 5200K + Negative Fill Plane
- **World & Volume:** World: Nishita Sky (düşük güneş açısı), Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (shadows: #101030, highlights: #FFAE42), Vignette

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `5400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(1.16) brightness(0.96) sepia(0.08) hue-rotate(2deg)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(1.16) brightness(0.96) sepia(0.08) hue-rotate(2deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığı yüzün sadece bir yarısına yönlendir, diğer yarını gölgeye bırak (chiaroscuro).**
  - *Effect:* İzleyicide gizlilik ve içe dönüklük hissiyatı yaratır, karakterin duygusal derinliği vurgulanır.
  - *Parameter:* `Area Light yönü ve Size parametresi; Light Path > Max Bounces`
- **Dolgu ışığını minimumda tut, negatif dolgu ile gölgeleri koyu tut.**
  - *Effect:* Yüksek kontrast, dramatik gerilim ve noir atmosferi sağlar.
  - *Parameter:* `Fill Light Power düşük veya kapalı; Shadow Blocker objesi`
- **Pratik ışık kaynakları (lamba, monitör) sahne içinde görünür olsun, motivasyon sağlasın.**
  - *Effect:* Sahnenin gerçekçiliğini artırır, izleyici ışığın kaynağını görüp güven duyar.
  - *Parameter:* `Emissive Shader, Power ve Color ayarları`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açıklaştırmak (fill light ile gölgeleri doldurmak noir hissi yok eder)
- ⚠️ Tüm sahneyi eşit olarak aydınlatmak (flat lighting, derinlik kaybı)
- ⚠️ Sıcaklık kaymasını aşırı artırmak (sahne sıvı gibi görünür, doğallık kaybolur)
- ⚠️ Bloom/halation'ı aşırı kullanmak (parlak alanlar erişkin olur, detay kaybolur)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
