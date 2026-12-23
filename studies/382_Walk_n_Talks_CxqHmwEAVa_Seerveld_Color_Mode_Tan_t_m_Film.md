---
title: "Seerveld Color Mode Tanıtım Filmi – Editör Odaklı Renk İş Akışı"
description: "Color Grading & Look-Dev study: Seerveld Color Mode Tanıtım Filmi – Editör Odaklı Renk İş Akışı — key/fill 8:1 yüksek dramatik kontrast; gölgeler (%56.5) orta tonlardan (%30.6) ve parlaklardan (%12.8) çok daha baskındır."
source_id: "382__Walk_n_Talks_CxqHmwEAVaY"
category: "color_grading_lookdev"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [color_grading_lookdev, lighting, color-grading, blender, unreal-engine, remotion]
---

# Seerveld Color Mode Tanıtım Filmi – Editör Odaklı Renk İş Akışı

> **Category:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast; gölgeler (%56.5) orta tonlardan (%30.6) ve parlaklardan (%12.8) çok daha baskındır.`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, editörün renk işine karşı duygusal engellerini kırmayı ve yaratıcı gücünü geri kazanmayı anlatır; karanlık arayüz ve parlak arayüz geçişleri, karmaşadan sadelik ve kısıtlılıktan özgürlüğe geçiş hissiyatı yaratarak izleyiciyi motive eder.
- **Emotional Keywords:** `güçlendirme`, `sadelik`, `yaratıcılık`, `özgürlük`, `güven`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (chiaroscuro) ciddiyet ve odak verirken, parlak arayüz ve sıcak tonlar sıcaklık ve erişilebilirlik hissini katar; gölge/parlak denge, karmaşadan sadelik geçişini duygusal olarak destekler.
- **Atmospheric Reference:** Modern editör odaklı yazılım tanıtımı; sinematik BTS (arkakamera) kareleriyle donatılmış, profesyonel ama erişilebilir bir vizyon sunar.

## 2. Physical Lighting Setup
- **Key Light:** BTS karelerinde cam duvarlardan gelen geniş, yumuşak doğal ışık; ana ışık genellikle sahne içinden gelen ışık kaynağıdır, sert gölgeler oluşturur ama geniş pencere yüzünden yumuşak kalır.
- **Fill & Negative Fill:** Dolgu ışığı sınırlıdır; gölgeler koyu tutulur, negatif dolgu (shadow blocker) kullanımı BTS karelerinde ışık kontrolünü güçlendirir ve derinlik katar.
- **Rim & Separation:** Kenar ışığı (rim) konu ile arka plan arasında ayrım yaratır; özellikle cam duvarlı ortamlarda ışık hüzmesi konuyu arka plandan ayırır.
- **Practical Motivation:** Sahne içi cam duvarlar, ofis ışıkları ve kamera ekipmanları ışık kaynağı olarak görünür; BTS karelerinde ekipmanlar ve ışık ayarları açıkça gösterilir.
- **Volumetrics & Atmosphere:** Hacimsel sis yoğun değil; ofis ortamında temiz, net ışık hüzmesi mevcut, toz parçacıkları minimal.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#F0F0F0` `#303030` `#505050` `#301010`
- **Shadow Tint:** Koyu gri / siyah (#101010, #301010) | **Highlight Tint:** Beyaz / açık gri (#F0F0F0)
- **Harmony:** Monokromatik gri tonlamalı, yüksek kontrastlı
- **Grading Notes:** Orta tonlar %30 düşürülmüş, parlaklar %13 düşürülmüş, gölgeler sabit; doygunluk neredeyse değişmemiş (-1.2%), sıcaklık hafif soğuklaşmış (-4.9 warmth_rb_delta). S-curve kontrastı artırılmış, gölgeler daha koyu, orta tonlar daha koyu, parlaklar hafifçe koyu.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölge parlaklığı değişmemiş (0.0%), gölgeler koyu tutulmuş
  - *Gamma (Midtones):* Orta tonlar %30 düşürülmüş, daha koyu ve yoğun görünüm
  - *Gain (Highlights):* Parlak alanlar %13 düşürülmüş, aşırı parlaklık engellenmiş
  - *Contrast / S-Curve:* Kontrast aralığı %21 azalmış ama gölge-orta ton ayrılığı artmış, S-curve sertliği yüksek
  - *Saturation:* Doygunluk neredeyse değişmemiş (-1.2%), doğal renk koruması
  - *Halation / Bloom:* Highlight kenar parlaması minimal, bloom etkisi yok

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area Light, Power 150W, Size 2.0m, Spread 60°, Color Temperature 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Elevation 35°, Sun Rotation 180°; Volume: Principled Volume Density 0.002, Anisotropy 0.0
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1 0.02, Color Balance lift #101010 gamma #303030 gain #F0F0F0

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.21) saturate(0.99) brightness(0.96) sepia(0.02)`
- **SVG `feColorMatrix`:** `0.98 0 0 0 0 0 0.98 0 0 0 0 0 0.98 0 0 0 0 0 1.0 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #F0F0F044 0%, transparent 70%)`
- **Vignette:** `radial-gradient(circle at center, transparent 50%, rgba(16,16,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #F0F0F030 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.21) saturate(0.99) brightness(0.96) sepia(0.02)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #F0F0F044 0%, transparent 70%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #F0F0F030 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 50%, rgba(16,16,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölgeler (8:1+) odak ve ciddiyet yaratır, orta tonları koyu tutmak izleyiciyi içeri çeker.**
  - *Effect:* İzleyiciye profesyonel, ciddi ve odaklı bir hissi verir; karmaşadan sadelik geçişini destekler.
  - *Parameter:* `Area Light Power 150W, Size 2.0m, Spread 60°`
- **Cam duvarlarından gelen geniş ışık, yumuşak gölgeler ve kenar ışığı ile konu-arka plan ayrımı sağlanır.**
  - *Effect:* Derinlik ve ayrım hissiyatı katar, konu öne çıkar ve izleyici dikkati merkezi odak noktaya yönelir.
  - *Parameter:* `Area Light Size 2.0m, Spread 60°, World Nishita Sky Sun Elevation 35°`
- **Orta tonları %30 düşürmek, parlakları %13 düşürmek ve gölgeleri sabit tutmak, koyu ama net bir görünüm sağlar.**
  - *Effect:* Karanlık arayüz estetiğiyle uyumlu, erişilebilir ama profesyonel bir ton sunar.
  - *Parameter:* `Color Balance Lift #101010 Gamma #303030 Gain #F0F0F0`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift artırmak) yüksek kontrastlı chiaroscuro hissinin bozulmasına neden olur.
- ⚠️ Orta tonları çok fazla koyulaştırmak detay kaybına ve kirliliğe yol açar.
- ⚠️ Doygunluğu aşırı artırmak modern editör odaklı estetiği bozar, doğal görünümü zayıflatır.
- ⚠️ Sıcaklığı aşırı artırmak neutral bias'ı bozar ve soğuk/profesyonel hissi zayıflatır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
