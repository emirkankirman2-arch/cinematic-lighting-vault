---
title: "Orman Kenarında Tek Başına Bekleyen Yolcu – Altın Saat Işıklandırma"
description: "Natural Daylight & Golden Hour study: Orman Kenarında Tek Başına Bekleyen Yolcu – Altın Saat Işıklandırma — key/fill Yaklaşık 4:1 - 6:1; yüksek ama aşırı koyu olmayan kontrast., Blender 4.x, UE5 Lumen & Remotion CSS/SVG "
source_id: "3934ba729ba9083cbfd5bb5371460c17"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Orman Kenarında Tek Başına Bekleyen Yolcu – Altın Saat Işıklandırma

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `Yaklaşık 4:1 - 6:1; yüksek ama aşırı koyu olmayan kontrast.`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sakin, umutlu ve biraz melankolik bir bekleme hissiyatı; ışığın sıcaklığı izleyiciyi güvenli bir doğa anına çekerken, tek başına duruş da içsel bir sükûnet yaratır.
- **Emotional Keywords:** `sükûnet`, `umut`, `beklenti`, `doğal sıcaklık`, `tek başına`
- **Tension & Warmth:** Gölgeler derin ama koyu siyaha düşmez; altın sarımsı ışık orta tonları sıcaklaştırarak izleyiciyi rahatlatır, yüksek kontrast ise sahneye dramatik bir derinlik katar.
- **Atmospheric Reference:** Stylize bir anime/film sahnesinin huzur dolu açılış karesi gibi; Ghibli tarzı doğa sevgisi ve sinematik geniş kare kompozisyonu hissi.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, yumuşak ama yönlü güneş ışığı; ağaç yapraklarının arkasından filtrelenmiş, altın-amber tonlu, yaklaşık 45-55 derece açıda.
- **Fill & Negative Fill:** Ortam ışığı (ambient fill) açık alanları hafifçe aydınlatır; sol taraftaki ağaç gölgeleri negatif dolgu olarak kontrastı artırır.
- **Rim & Separation:** Karakterin başı ve omuzları üzerinde ince bir kenar ışığı (rim) var; bu, arka plan yeşil-mavi tonlarından ayırarak derinlik sağlar.
- **Practical Motivation:** Güneş ışığının ağaç yapraklarının arkasından sızması; doğal bir ışık kaynağı motivasyonu mevcut.
- **Volumetrics & Atmosphere:** Uzak dağlar ve orman arkasındaki hafif sis/nebulozluk, ışığın hüzmesini ve mesafeyi hissettirir.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#F4D35E` `#2E7D32` `#4A90E2` `#8B4513` `#303030`
- **Shadow Tint:** Soğuk yeşil-siyah ve koyu kahverengi gölgeler. | **Highlight Tint:** Altın sarımsı ve hafif amber parlaklıklar.
- **Harmony:** Complementary-ish: Altın sarı (parlaklık) ile koyu yeşil/mavi (gölge/arka plan) arasında sıcak-soğuk zıtlık.
- **Grading Notes:** Yumuşak S-curve kontrast, filmic rolloff ile parlak alanlarda ince bir amber halation; doygunluk orta seviyede, stylize bir çizgi roman/anime görünümü.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açılmış, detay kaybı önlenmiş ama koyu tonlar korunmuştur.
  - *Gamma (Midtones):* Orta tonlar altın-amber bias ile sıcaklaştırılmış, yeşil tonlar canlandırılmıştır.
  - *Gain (Highlights):* Parlak alanlarda ince bir bloom/halation eklenmiş, güneş ışığı daha belirginleştirilmiştir.
  - *Contrast / S-Curve:* Orta seviyede S-curve; gölgeler ve beyaz tonlar arasında yumuşak ama belirgin ayrım.
  - *Saturation:* Yeşil ve sarı tonlarda hafif doygunluk artışı; mavi arka plan daha canlı.
  - *Halation / Bloom:* Parlak kenarlarda ince bir amber bloom/halation eklenmiş, ışığın sızma hissi artırılmıştır.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık kaynağı, Strength: 3.5, Size: 0.15, Spread: 12°, Blackbody: 5200K (hafif amber için 4800K-5000K arası ayarlanabilir)
- **World & Volume:** World: Nishita Sky, Sun direction: 45° elevation, 135° rotation; Principled Volume Density: 0.015, Anisotropy: 0.3 (hafif sis)
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1: 0.005, Color Balance: Gain hafif amber, Offset soğuk yeşil-siyah

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `120000.0` lux | Source Angle `0.8°` | Temp `5200 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.02`
- **Post Process Volume:** EV100 `[2.0, 11.0]` | Bloom `0.45` | Vignette `0.35`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.12) saturate(1.18) brightness(1.02) sepia(0.06) hue-rotate(2deg)`
- **SVG `feColorMatrix`:** `1.05 0 0 0 0.02 0 1.08 0 0 0.01 0 0 0.92 0 -0.02 0 0 0 1.0 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #F4D35E44 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 55%, rgba(12,16,10,0.45) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 70% 25%, #F4D35E33 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.12) saturate(1.18) brightness(1.02) sepia(0.06) hue-rotate(2deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #F4D35E44 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 70% 25%, #F4D35E33 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 55%, rgba(12,16,10,0.45) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yönlü güneş ışığı yaprakların arkasından filtrelendikçe gölgeler yumuşar ve derinlik artar.**
  - *Effect:* İzleyiciye güvenli, sıcak bir doğa ortamı hissi verir.
  - *Parameter:* `Sun Size ve Spread değerleri; Volumetric Density`
- **Karakterin başında ince bir rim ışığı, arka plandan ayırma sağlar.**
  - *Effect:* Odak noktası karaktere çekilir, duygusal bağ kurulur.
  - *Parameter:* `Rim Light (Area veya Spot) Strength: 2.0, Color: #F4D35E`
- **Yüksek kontrast (8:1+) gölgeleri koyu tutarken parlak alanları vurgular.**
  - *Effect:* Sinematik bir dramatiklik ve sükûnet dengesi yaratır.
  - *Parameter:* `AgX Medium High Contrast, Color Balance Offset`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı siyaha düşürmek (crushed blacks), dokanın detaylarını kaybeder.
- ⚠️ Parlak alanlarda aşırı beyazlaşma (clipping), altın ışığın tekstürünü yok eder.
- ⚠️ Sıcaklık bias'ını aşırı artırmak, doğal yeşil tonları bozar ve sahneyi unrealistik kılar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
