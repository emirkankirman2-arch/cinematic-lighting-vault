---
title: "Blade Runner 2049 Amber Noir Lightroom Look"
description: "Neon & Cyberpunk Practical study: Blade Runner 2049 Amber Noir Lightroom Look — key/fill 8:1 veya daha yüksek, yüksek dramatik kontrast (chiaroscuro)., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "How_to_make_your_photos_look_likeBLADE_RUNNER_2049_in_ADOBE_LIGHTROOM_MzmkOGAez4k"
category: "neon_cyberpunk_practical"
media_type: "video"
analysis_mode: "SILENT_VISUAL_ONLY"
tags: [neon_cyberpunk_practical, lighting, color-grading, blender, unreal-engine, remotion]
---

# Blade Runner 2049 Amber Noir Lightroom Look

> **Category:** [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]] | **Media:** `video` | **Mode:** `SILENT_VISUAL_ONLY` | **Key/Fill:** `8:1 veya daha yüksek, yüksek dramatik kontrast (chiaroscuro).`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, sarmalayan altın-amber gölgeler ve koyu siyahlar arasında izleyiciyi yalnızca ve yalnızca bir neo-noir hayal kavgası içinde bırakır; sıcak ama soğuk, umutlu ama opresif bir duygusal gerilim yaratır.
- **Emotional Keywords:** `nostalji`, `tekel`, `gizem`, `sıcaklık`, `dystopik`, `film noir`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler izleyiciyi kafa yormadan sahnede kilitler, amber sıcaklık ise duygusal bir sıcaklık katarken karanlık tonlar sürekli bir tehlike hissiyle dolu bir atmosfer üretir.
- **Atmospheric Reference:** Blade Runner 2049'ın karakteristik neo-noir estetiği; koyu siyahlar, parlak amber vurgular ve teal-amber renk uyumuyla sinematik bir distopya hissiyatı.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-solalta 45 derece açıda, yumuşak ama yönlü bir ana ışık; 3200K-3500K sıcak tungsten/amber tonunda, gölgeleri derinleştirmek için sert kenarlara sahip.
- **Fill & Negative Fill:** Dolgu ışığı minimum veya yok; negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutulur, kontrast oranı yüksek tutulur.
- **Rim & Separation:** Arka kenardan gelen hafif amber/altın kenar ışığı (rim/kicker), nesneleri arka planından ayırır ve hacimsel derinlik sağlar.
- **Practical Motivation:** Sahne içindeki neon lambalar, farolar ve ekran ışıkları ışık kaynağı olarak motivasyon sağlar; pratik ışıklar sahnedeki renk paletini belirler.
- **Volumetrics & Atmosphere:** Hafif hacimsel sis veya toz parçacıkları, ışık hüzmesini (light scatter) artırır ve sahnede bir hava yoğunluğu yaratır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#701010` `#F0B010` `#101030`
- **Shadow Tint:** Derin siyah-kahverengi, hafif kırmızımsı tonlama | **Highlight Tint:** Altın-amber, parlak sarı-kırmızı
- **Harmony:** Complementary Teal-Orange / Analogous Warm (amber-siyah-koyu mavi)
- **Grading Notes:** S-curve kontrast eğrisi, filmic rolloff, orta tonlarda hafif doygunluk artışı, gölgelerde siyah nokta koruma, highlight'larda amber parılma.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %4 daha koyu, derin siyah tonlama artırıldı
  - *Gamma (Midtones):* Orta tonlar %51 daha koyu, dramatik karartma
  - *Gain (Highlights):* Parlak alanlar %43 daha koyu, highlight'lar sıkıştırıldı
  - *Contrast / S-Curve:* Kontrast %37 artırıldı, S-curve sertleşti, gölgeler ve parlak alanlar ayrılaştı
  - *Saturation:* Doygunluk %3.5 azaltıldı, hafif desatürasyon ile filmik görünüm
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) artırıldı, amber parılma eklendi

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Dual Area + Mesh Emissive Practicals (Power 180W, Size 0.4m, Spread 45°, Cyan/Magenta Color Mix)
- **World & Volume:** World: Nishita Sky (sun elevation: -10°), Volume: Principled Volume Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow, Size: 12, Threshold: 0.8), Lens Distortion (Dispersion: 0.02), Color Balance (Lift: #101010, Gamma: #303030, Gain: #F0B010)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `1.8` lux | Source Angle `3.5°` | Temp `7200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.028`
- **Post Process Volume:** EV100 `[-1.8, 1.2]` | Bloom `1.15` | Vignette `0.49`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.37) saturate(0.965) brightness(0.885) sepia(0.12) hue-rotate(-2deg)`
- **SVG `feColorMatrix`:** `0.95 0.05 0.02 0 0 0.05 0.90 0.05 0 0 0.02 0.05 0.85 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #F0B01066 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #F0B01040 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.37) saturate(0.965) brightness(0.885) sepia(0.12) hue-rotate(-2deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #F0B01066 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #F0B01040 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığı 45° açıda ve sıcak amber tonunda kullanarak gölgeleri derinleştir**
  - *Effect:* İzleyiciye gizem ve opresif bir distopik atmosfer hissi verir
  - *Parameter:* `Area Light Power 150W, Color Temp 3400K`
- **Negatif dolgu ile gölgeleri koyu tutun, dolgu ışığını minimumda tutun**
  - *Effect:* Yüksek kontrast (8:1) ile dramatik gerilim ve sınema noir hissiyatı yaratır
  - *Parameter:* `Fill Light Strength: 0.1, Negative Fill: Shadow Catcher`
- **Arka kenardan amber kenar ışığı ekleyerek nesneleri arka planından ayırın**
  - *Effect:* Derinlik hissi ve sahnedeki nesnelerin 3 boyutluluğunu vurgular
  - *Parameter:* `Rim Light: Area Light, Size: 0.8m, Color: #F0B010`
- **Hafif hacimsel sis ekleyerek ışık hüzmesini artırın**
  - *Effect:* Sahne içindeki hava yoğunluğu ve neo-noir atmosferini güçlendirir
  - *Parameter:* `Principled Volume Density: 0.02, Anisotropy: 0.3`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (fill light ile) - bu sahnedeki dramatik kontrastı ve noir hissiyatını yok eder
- ⚠️ Soğuk mavi tonlamayı baskın yapmak - Blade Runner 2049 estetiği amber-siyah dengesine dayanır
- ⚠️ Highlight'ları aşırı parlatmak - filmic rolloff kaybolur, sahnede 'digital' görünüm ortaya çıkar
- ⚠️ Doygunluğu aşırı artırmak - neo-noir estetiğinde hafif desatürasyon daha gerçekçi görünür

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
