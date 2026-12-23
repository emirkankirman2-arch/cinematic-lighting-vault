---
title: "Day-for-Night Color Grading: Moonlight Simulation in Post"
description: "Color Grading & Look-Dev study: Day-for-Night Color Grading: Moonlight Simulation in Post — key/fill 8:1+ yüksek dramatik kontrast; gölge/parlak oranı çok geniş., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe"
source_id: "This_Was_Filmed_During_the_Day_Turned_into_Night_in_Post_qkZdJGvurM8"
category: "color_grading_lookdev"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [color_grading_lookdev, lighting, color-grading, blender, unreal-engine, remotion]
---

# Day-for-Night Color Grading: Moonlight Simulation in Post

> **Category:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast; gölge/parlak oranı çok geniş.`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Gündüzün geceye dönüştürülmesiyle yaratılan sakin ama gizemli bir gece huzuru; gölgelerin derinleşmesi izleyiciyi yalıtılmış, içe dönük bir duygusal uzaklığa sürükler.
- **Emotional Keywords:** `gizem`, `sessizlik`, `izolasyon`, `gece huzuru`, `sinematik gerilim`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler ve soğuk mavi tonlar izleyicide hafif bir gerilim ve soğukluk hissesi yaratırken, sokak lambalarının sıcak parlaklığı sınırlı bir ısı ve güven duygusu ekler.
- **Atmospheric Reference:** Işık yönü, kontrast oranı ve renk sıcaklığıyla sahnenin ruh hali desteklenir.

## 2. Physical Lighting Setup
- **Key Light:** Orijinal gündüz ışığı post-produksyonda Luma Curve ile koyulaştırılmış; efektif ana ışık yönü sahne dışı, yüksek açıdan gelen ve sert gölgeler oluşturan bir ayışığı simülasyonu.
- **Fill & Negative Fill:** Dolgu ışığı yok; negatif dolgu (shadow blocker) mantığıyla gölgeler koyulaştırılmış, en karanlık tonlar çok koyu tutulmuştur.
- **Rim & Separation:** Sokak lambaları ve mevcut pratik ışık kaynakları kenar ışığı (rim) görevi görür; subjekti arkaplanından ayırır ve derinlik hissesi katarsın.
- **Practical Motivation:** Sokak lambaları, ev ışıkları ve mevcut pratik ışık kaynakları gece ışığı motivasyonu sağlar; bu kaynakların parlaklığı korurken çevre koyulaştırılır.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yok; atmosfik hissi tamamen renk tonlaması ve kontrastla oluşturulmuştur.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#101030` `#503030` `#301010`
- **Shadow Tint:** Derin siyah-koyu mavi (#101030) | **Highlight Tint:** Sıcak amber/sarı (#503030 ve sokak lambası parlaklıkları)
- **Harmony:** Complementary Mavi-Amber (soğuk gölgeler / sıcak pratik ışıklar)
- **Grading Notes:** S-Curve kontrastı güçlendirilmiş, filmic rolloff uygulanmış; doygunluk %29.9 oranında düşürülmüş, kırmızı elbade selektif doygunluk koruması yapılmıştır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* -15.0 luma delta; gölgeler daha koyulaştırılmış, detay kaybı kabul edilmiştir.
  - *Gamma (Midtones):* -27.0 luma delta; orta tonlar önemli ölçüde koyulaştırılmış.
  - *Gain (Highlights):* -72.0 luma delta; parlak alanlar drastik olarak koyulaştırılmış, sadece pratik ışıklar korumaya alınmıştır.
  - *Contrast / S-Curve:* -75.0 contrast range delta; S-curve sertleştirilmiş, dinamik aralık daraltılmış.
  - *Saturation:* -29.9% doygunluk düşüşü; kırmızı elbade ve sarı/tonlu lambalarda selektif doygunluk artışı.
  - *Halation / Bloom:* Sokak lambalarında hafif bloom/halation etkisi korunmuştur; parlak kenarlar yumuşatılmıştır.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışığı, Strength: 1.5, Size: 0.1, Spread: 0°, Blackbody: 4200K (gündüz), post-produksyonda 4000K'ye düşürülmüş; Area ışık sokak lambası için Strength: 100, Size: 0.5, Blackbody: 2700K.
- **World & Volume:** World: Nishita Sky, Sun Elevation: -10° (gece simülasyonu), Principled Volume Density: 0.001, Anisotropy: 0.0 (sis yok, sadece atmosfik koyuluk).
- **Compositor:** Glare (Fog Glow) sokak lambaları için, Lens Distortion hafif, Color Balance: gölgelere mavi (#101030), parlaklara amber (#503030), S-curve kontrast artışı.

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `14.0` lux | Source Angle `1.2°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.75) saturate(0.70) brightness(0.85) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.45 0.15 0.05 0 0 0.10 0.55 0.20 0 0 0.05 0.10 0.75 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.75) saturate(0.70) brightness(0.85) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Gündüz karelerini Luma Curve ile bütün tönlerde koyulaştırarak geceye dönüştür; en karanlık gölgeleri çok koyu tut, pratik ışık kaynaklarının parlaklığını koru.**
  - *Effect:* İzleyiciye gece huzuru ve gizem verir; sınırlı ışıkla yalıtılmış hissi oluşturur.
  - *Parameter:* `Sun Strength düşürülür, World Nishita elevation negatif yapılır, Color Balance lift mavi yapılır.`
- **Mavi tonlamayı sadece vurgular ve orta tonlara uygula; gölgelere mavi ekleme, çünkü bu grade'ı hiper-stilize ve doğalsızlaştırır.**
  - *Effect:* Doğal ayışığı hissiyatı korunur; soğukluk kontrol altında kalır.
  - *Parameter:* `Color Balance Gamma ve Gain'a mavi eklenir, Lift'ta mavi tutulmaz.`
- **Karanlıkta renk bilgisi az olduğu için doygunluğu düşür; kırmızı elbade ve sarı lambalarda selektif doygunluk koru veya artır.**
  - *Effect:* Fiziksel olarak doğru gece görünümü; odak noktaları (elbise, ışıklar) öne çıkar.
  - *Parameter:* `Hue/Saturation düğümüyle global doygunluk düşürülür, selektif renk maskeleriyle koruma.`
- **Gökyüzünü maskeleyip orta ton ve vurguları koyulaştır; ışık kaynağı olan alanları maske dışı bırak.**
  - *Effect:* Gece gökyüzü illusion'ı oluşturulur; ışık kaynağı motivasyonu güçlenir.
  - *Parameter:* `Compositor'da Mask düğümüyle gökyüzü izole edilir, Curve düğümüyle koyulaştırılır.`

### Anti-Patterns to Avoid
- ⚠️ Gölgelere aşırı mavi eklemek (hiper-stilize, doğalsız görünüm)
- ⚠️ Tüm parlak alanları eşit oranda koyulaştırmak (pratik ışık kaybı, ışık motivasyonunun bozulması)
- ⚠️ Doygunluğu korumak (gündüzün canlılığının kalması, gece hissiyatının zayıflaması)
- ⚠️ Gökyüzünü koyulaştırmamak (gündüz algısının devam etmesi, day-for-night efektinin bozulması)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
