---
title: "Roger Deakins Motivated Lighting – 1917 Oil Lamps & Practical Set Lighting"
description: "Cinematic Mood study: Roger Deakins Motivated Lighting – 1917 Oil Lamps & Practical Set Lighting — key/fill 8:1 veya daha yüksek; yüksek kontrastlı chiaroscuro yapısı., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting "
source_id: "Motivated_Lighting_Examples_by_Roger_Deakins_Cinematography_Techniques_Ep__4_X3906cbElbQ"
category: "cinematic_mood"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Roger Deakins Motivated Lighting – 1917 Oil Lamps & Practical Set Lighting

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek; yüksek kontrastlı chiaroscuro yapısı.`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, sokağın ve mekanın içinden doğan, sessiz ama korkunç bir ışıkla izleyiciyi zamanın ağırlığı altında bırakır; ışık sadece görmek için değil, hikayenin soluklanması için kullanılır.
- **Emotional Keywords:** `gizem`, `tarihi ağırlık`, `sıcak ama tehlikeli`, `doğallık`, `dramatik gölge`
- **Tension & Warmth:** Altın-amber sıcaklıkla donatılmış derin gölgeler, izleyiciyi hem sıcak bir ışığın içine çeker hem de görünmeyen bir tehdidin varlığını hissettirir; yüksek kontrast, sessiz bir gerilim üretir.
- **Atmospheric Reference:** 1917'in sokağındaki yağmur ve yağmur sonrası ışığı, Sicario'nun merdiven ışıkları ve motel odasının düşük ışıklı kareleri, Deakins'in 'motivated lighting' anlayışını temsil eder; ışık her zaman bir nedenle orada olur.

## 2. Physical Lighting Setup
- **Key Light:** Mekan içinde bulunan pratik ışık kaynağı (yağ lambası, pencere ışığı, tavan armatürü) ana ışık olarak kullanılır; genellikle yüksek açıdan, sert ve yönlüdır, gölgeleri keskin kılar.
- **Fill & Negative Fill:** Dolgu ışığı genellikle kullanılmaz veya çok azdır; negatif dolgu (shadow blocker) ile gölgeler koyulaştırılır, kontrast artırılır.
- **Rim & Separation:** Karakterleri arka planından ayırmak için arka/kenar ışığı (rim/kicker) nadiren ama etkili şekilde kullanılır; özellikle koyu ortamlarda ayrım sağlar.
- **Practical Motivation:** Her ışık kaynağı sahne içinde görülebilir bir nesneyle motive edilir: yağ lambası, pencere, tavan lambası, masa lambası; ışığın kaynağı her zaman mantıklı ve görünürdür.
- **Volumetrics & Atmosphere:** Sis, toz veya hava içi partiküllerle ışık hüzmesi (volumetric light) desteklenir; özellikle 1917 sokağı karelerinde yağmur sonrası nemli hava ışığı parçalar halinde görünür.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303010` `#301010` `#503010` `#505030`
- **Shadow Tint:** Derin siyah-kahverengi, hafif yeşil-siyah eğilimli gölgeler | **Highlight Tint:** Altın-amber, sıcak beyaz-parlak tonlar
- **Harmony:** Analogous Warm (sıcak analog renk uyumu), altın-tonlu tek renk skalası
- **Grading Notes:** S-curve kontrast artırılmış, filmic rolloff ile parlak alanlar yumuşatılmış, doygunluk düşük tutulmuş, sıcaklık (warmth) vurgulanmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler (Lift) neredeyse değişmemiş, derin siyahlar korunmuştur (shadow_luma_delta: 0.0).
  - *Gamma (Midtones):* Orta tonlar (Gamma) belirgin şekilde koyulaştırılmış (-30.0 luma delta).
  - *Gain (Highlights):* Parlak alanlar (Gain) çok daha koyulaştırılmış (-125.0 luma delta), highlight'lar bastırılmıştır.
  - *Contrast / S-Curve:* Kontrast aralığı büyük ölçüde daraltılmış (-101.0 contrast range delta), S-curve sertleştirilmiş.
  - *Saturation:* Doygunluk hafifçe azaltılmış (-2.6%), renkler daha mat ve doğal tutulmuştur.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) kısıtlanmış, ışık sızıntısı minimumda tutulmuştur.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 150W, Size: 0.6m, Spread: 45°, Color Temperature: 2800K (Blackbody), pratik lambaya konumlandırılmış
- **World & Volume:** World: Nishita Sky (gece/geceye yakın), Principled Volume Density: 0.02, Anisotropy: 0.3, sis/toz partikülleriyle ışık hüzmesi
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (sıcaklık artırımı), Vignette, Slight Film Grain

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.2°` | Temp `4400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.35) saturate(0.97) brightness(0.85) sepia(0.12)`
- **SVG `feColorMatrix`:** `0.45 0.35 0.15 0 0 0.25 0.45 0.10 0 0 0.10 0.20 0.55 0 0 0 0 0 1 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 60% 30%, #50301066 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(6,8,12,0.65) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 55% 25%, #50301033 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.35) saturate(0.97) brightness(0.85) sepia(0.12)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 60% 30%, #50301066 0%, transparent 68%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 55% 25%, #50301033 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(6,8,12,0.65) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Işık kaynağı her zaman sahne içinde görülebilir bir nesneyle motive edilmelidir (pencere, lamba, tavan armatürü).**
  - *Effect:* İzleyici ışığın doğallığını kabul eder, sahnede bir 'gerçeklik' hissiyatı oluşur.
  - *Parameter:* `Area/Sun Light'in sahne içindeki bir mesh'e (lamba, pencere) parentlenmesi veya konumlandırılması`
- **Dolgu ışığı minimumda tutulur, negatif dolgu ile gölgeler koyulaştırılır.**
  - *Effect:* Yüksek kontrast, dramatik gölgeler ve gizem yaratır; izleyici odaklanmaya zorlanır.
  - *Parameter:* `Fill Light Strength: 0.1-0.3, Negative Fill (shadow blocker) plane kullanımı`
- **Pratik ışıklar için ampul gücü ve diffüzyon sahne ihtiyacına göre ayarlanır (ör. 40W ampul, 2k blonde).**
  - *Effect:* Işıkın sertliği ve büyüklüğü sahnedeki duygusal tonu belirler (sert = gerilim, yumuşak = intimite).
  - *Parameter:* `Light Power ve Size parametreleri, Softbox/ Diffuser mesh eklenmesi`
- **Volumetrik sis/toz ile ışık hüzmesi desteklenir, özellikle nemli veya tozlu ortamlarda.**
  - *Effect:* Atmosferik derinlik ve zaman hissi artar; ışık sadece yüzey değil, hacimde yaşar.
  - *Parameter:* `Principled Volume Density: 0.01-0.05, Anisotropy: 0.2-0.5`

### Anti-Patterns to Avoid
- ⚠️ Sahne dışından gelen, motive edilmemiş bir ana ışık kullanımı (ör. görünmeyen softbox).
- ⚠️ Aşırı dolgu ışığı ile gölgelerin silinmesi ve kontrastın kaybolması.
- ⚠️ Renk skalasında soğuk mavi/teal baskısıyla sıcak amber tonun bozulması.
- ⚠️ Highlight'ların aşırı parlatılması (blown-out highlights) ve filmic rolloff'un yok sayılması.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
