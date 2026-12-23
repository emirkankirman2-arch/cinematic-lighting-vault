---
title: "Ormanla Birleşmiş Katedral Harabeleri – Doğal Gün Işığı ve Sürgün Yeşil"
description: "Natural Daylight & Golden Hour study: Ormanla Birleşmiş Katedral Harabeleri – Doğal Gün Işığı ve Sürgün Yeşil — key/fill 4:1 dengeli sinematik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "186878f697ac2b090f8c5c65140cf117"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Ormanla Birleşmiş Katedral Harabeleri – Doğal Gün Işığı ve Sürgün Yeşil

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `4:1 dengeli sinematik kontrast`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sessiz bir melanşolide sarmalanmış, zamanın izlerini yıkanan ve doğanın yeniden ele geçirdiği bir harabe sahnesinin huzur verici ama hafifçe ürkütücü hali.
- **Emotional Keywords:** `huzur`, `melanşoli`, `yeniden doğum`, `zamanın izi`, `sessizlik`
- **Tension & Warmth:** Gölgelerin derinliği ve yeşilin baskınlığı izleyiciyi içe doğru çeker; gölge ve ışık dengesi, güvenli ama gizemli bir atmosfer yaratarak düşük seviyede merak ve huzur hissiyatı oluşturur.
- **Atmospheric Reference:** Hayao Miyazaki tarzındaki animasyon filmlerinde görülen, doğanın insanın yapılarını yavaş yavaş ele geçirdiği ve huzur verici bir sükûnet yaratan atmosfer.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, ağaç yaprakları tarafından süzülmüş yumuşak doğal gün ışığı; ışık ışınları yaprakların aralıklardan sızarak zemine keskin gölgeler döküyor.
- **Fill & Negative Fill:** Ağaç gölgeleri ve harabe duvarları negatif dolgu olarak çalışıyor; gölgeler derinleştiriliyor, kontrast artırılıyor ancak tam siyah gölgelerden kaçınılıyor.
- **Rim & Separation:** Yaprakların kenarlarından geçen ışık, bitki yapılarına hafif bir kenar ışığı (rim) vererek onları arka plandan ayırıyor ve derinlik katkısı sağlıyor.
- **Practical Motivation:** Gökyüzü ve ağaç yaprakları arasındaki boşluklardan sızan gün ışığı; harabe duvarlarının arkasından gelen ışık da arka planı aydınlatıyor.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis ve toz parçacıkları, ışınların görünürlüğünü artırıyor; ortamda nemli ve serin bir hava hissi var.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#303010` `#505050` `#305030` `#707050`
- **Shadow Tint:** Soğuk gri-yeşil gölgeler | **Highlight Tint:** Sıcak yeşil-amber parlaklıklar
- **Harmony:** Analogous Warm (yeşil-amber-gri tonları)
- **Grading Notes:** Yumuşak S-curve kontrast, filmic rolloff ile parlak alanlarda ince bir yeşil-amber kayması; doygunluk orta seviyede, gölgelerde hafif teal eğilimi yok.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açıldı, detay korundu ama derinlik kaybolmadı
  - *Gamma (Midtones):* Orta tonlarda yeşil baskınlığı artırıldı, huzur hissi güçlendirildi
  - *Gain (Highlights):* Parlak alanlarda ince amber-yeşil parlama eklendi, aşırı parlaklık önlendi
  - *Contrast / S-Curve:* Yumuşak S-curve, kontrast 4:1 seviyesinde dengelendi
  - *Saturation:* Yeşil tonları orta seviyede doygunlaştırıldı, doğal görünüm korundu
  - *Halation / Bloom:* Parlak alan kenarlarında ince bir yeşil-amber halation eklendi

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık kaynağı, Strength: 2.5, Size: 0.15, Spread: 15°, Kelvin: 5500K (Blackbody), Position: sağ üst 45°
- **World & Volume:** World: Nishita Sky, Sun Direction: 45° azimuth, 30° elevation; Principled Volume Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion (düzeltme), Color Balance (shadows: #303030, highlights: #707050)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `5500 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.12) saturate(1.18) brightness(0.94) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.95 0.02 0.01 0 0 0.02 0.98 0.02 0 0 0.01 0.02 0.92 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.12) saturate(1.18) brightness(0.94) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ağaç yaprakları tarafından süzülmüş gün ışığı, zemine keskin gölgeler dökerek derinlik ve ritim yaratır.**
  - *Effect:* İzleyiciye sessiz bir merak ve huzur hissiyatı verir; gölgelerin desenli yapısı görsel ilgi artırır.
  - *Parameter:* `Sun ışık kaynağı ile Area Light kombinasyonu, yaprak alfa maskelemesi`
- **Harabe duvarları ve bitki örtüsü negatif dolgu olarak çalışarak gölgeleri derinleştirir.**
  - *Effect:* Gölge baskınlığı, melanşolik ve gizemli bir atmosfer oluşturur.
  - *Parameter:* `Shadow Catcher objeleri, Negative Fill plane'leri`
- **Yeşil baskın palet ve sıcak amber parlaklıkların kombinasyonu, doğal ve huzur verici bir ton sağlar.**
  - *Effect:* İzleyiciyi doğayla bağlar, sükûnet hissiyatı güçlendirir.
  - *Parameter:* `Color Balance node'u, gölgelerde #303030, parlaklarda #707050`

### Anti-Patterns to Avoid
- ⚠️ Aşırı parlak highlight'lar, doygunlukta aşırı artış ve gölgelerin tamamen siyahlaşması sahnedeki huzuru bozar.
- ⚠️ Soğuk mavi/teal gölge eğilimi, doğal gün ışığı hissinin kaybolmasına neden olur.
- ⚠️ Hacimsel sisin aşırı yoğunluğu, detayları gizleyip sahnede kirlilik yaratır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
