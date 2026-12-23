---
title: "Netflix Show DaVinci Resolve AI Magic Mask Tutorial – Chiaroscuro Interview Lighting Look"
description: "Portrait Key / Fill / Rim study: Netflix Show DaVinci Resolve AI Magic Mask Tutorial – Chiaroscuro Interview Lighting Look — key/fill 8:1 yüksek dramatik kontrast oranı, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting"
source_id: "NEW_AI_Magic_Mask_TUTORIAL_in_DaVinci_Resolve_20_-_Using_a_Real_NETFLIX_Show_DmQKedj3r2E"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# Netflix Show DaVinci Resolve AI Magic Mask Tutorial – Chiaroscuro Interview Lighting Look

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast oranı`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, koyu gölgeler ve sınırlı parlak alanlarla izleyiciyi içe dönük, gizemli ve dramatik bir gerilim içinde tutar; aydınlık alanlar sadece anlatıcı ve konuğu vurgularken geriye kalan kare sessiz bir koyulukla doludur.
- **Emotional Keywords:** `gizem`, `dramatik`, `içe dönük`, `sessiz gerilim`, `sinematik`
- **Tension & Warmth:** Yüksek kontrastlı gölge/ışık dengesi, izleyicide uyarı ve odaklanma hissi yaratır; neutral sıcaklık ise duygusalı aşırı yönlendirmeden kaçınarak sahneye objektif, film noir niteliği katar.
- **Atmospheric Reference:** Netflix dizi görüntüsünün noir/gerçekçi sinema hissiyatı, koyu orta tonlar ve sınırlı highlight'larla modern bir dizi atmosferini yansıtır.

## 2. Physical Lighting Setup
- **Key Light:** Konuğun yüzünün sağ tarafından (kamera sağı) gelen, yumuşak ama yönlü bir ana ışık; yaklaşık 30-45 derece açıda, sert gölgeler oluşturacak kadar güçlü ancak kenarlarında hafif yumuşaklık barındırır.
- **Fill & Negative Fill:** Dolgu ışığı çok sınırlı veya yoktur; negatif dolgu (shadow blocker) kullanılarak gölgeler koyu tutulur ve yüzün koyu tarafı daha da koyulaştırılır.
- **Rim & Separation:** Arka kenardan hafif bir kenar ışığı (rim/kicker) konuğu arkaplanından ayırır; bu ışık, saç ve omuz hatlarında ince bir parlaklık çizgisi oluşturur.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı olarak pencere veya oda lambası motivasyonu öne sürülür; tutorial arayüzünde görülen monitorlar ve aydınlık pencere bu motivasyonu destekler.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yoğunluğu düşük; kare genelinde temiz, koyu bir ortam baskındır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#101010` `#505050` `#301030` `#101030`
- **Shadow Tint:** Koyu mor-kırmızı eğilimli gölgeler (#301030, #101030) | **Highlight Tint:** Nötral gri-beyaz parlaklıklar (#505050)
- **Harmony:** Monochromatic Dark / Analogous Warm-Cool Neutral
- **Grading Notes:** Gölgeler koyulaştırılmış, orta tonlar baskın, highlight'lar sınırlı; S-curve kontrast artırılmış, doygunluk hafifçe azaltılmış, filmic rolloff uygulanmış görünür.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %33 daha koyulaştırılmış (lift düşürülmüş)
  - *Gamma (Midtones):* Orta tonlar %70 daha koyulaştırılmış (gamma düşürülmüş)
  - *Gain (Highlights):* Parlak alanlar %109 daha koyulaştırılmış (gain düşürülmüş)
  - *Contrast / S-Curve:* Kontrast aralığı %108 artmış, sert S-curve eğrisi uygulanmış
  - *Saturation:* Doygunluk %13.8 azaltılmış, renkler daha susturulmuş
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) azaltılmış veya korumalı, parlak kenarlarda hafif parlama mevcut

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Softbox Area Light, Power 220W, Size 1.4m, Spread 55°, Blackbody 5200K + Negative Fill Plane
- **World & Volume:** World: Nishita Sky, Sun elevation 15°, Volume: Principled Volume Density 0.02, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Lift: #101010, Gamma: #303030, Gain: #505050)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `5400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(0.86) brightness(0.75) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.30 0.30 0.30 0 0 0.25 0.25 0.25 0 0 0 0 0 1.0 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(0.86) brightness(0.75) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığı konuğun yüzüne 30-45 derece açıyla yönlendir ve dolgu ışığını minimumda tut.**
  - *Effect:* Yüksek kontrastla dramatik, gizemli ve içe dönük hissi yaratır.
  - *Parameter:* `Area Light Power 150W, Size 1.2m, Spread 60°`
- **Negatif dolgu kullanarak gölgeleri koyu tut ve kontrastı artır.**
  - *Effect:* İzleyicide sessiz gerilim ve film noir atmosferi hissi.
  - *Parameter:* `Light Path / Shadow Blocker, World Strength düşük`
- **Arka kenardan ince bir rim ışığı ekleyerek konuğu arkaplanından ayır.**
  - *Effect:* Derinlik ve ayrım hissi, sinematik ayrıcalık.
  - *Parameter:* `Rim Light, Power 80W, Size 0.6m, konuğun arkasından 150° açı`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift artırmak) bu tarzın dramatik koyuluğunu bozar.
- ⚠️ Doygunluğu artırmak noir/susturulmuş estetiği yıkar.
- ⚠️ Highlight'ları aşırı parlaklaştırmak chiaroscuro denemesini bozar.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
