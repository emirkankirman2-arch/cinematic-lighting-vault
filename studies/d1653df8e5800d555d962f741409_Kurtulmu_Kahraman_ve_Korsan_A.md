---
title: "Kurtulmuş Kahraman ve Korsan – Altın Saat Kuyusundaki Yüzleşme"
description: "Cinematic Mood study: Kurtulmuş Kahraman ve Korsan – Altın Saat Kuyusundaki Yüzleşme — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "d1653df8e5800d555d962f7414094f42"
category: "cinematic_mood"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Kurtulmuş Kahraman ve Korsan – Altın Saat Kuyusundaki Yüzleşme

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, kahramanın kurtuluşunu ve korkunç bir varlıkla yüzleşme anını, sıcak ama tehlikeli bir altın ışığında sarmalar; izleyici hem umut hem de ciddi bir tehlike hissiyatını aynı anda yaşar.
- **Emotional Keywords:** `umut`, `tehlike`, `kurtuluş`, `sıcaklık`, `dramatik`, `misteryöz`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler ve altın-tonlu ışık, izleyicide sıcak bir güven duygusu ile aynı anda gölgelerde saklı tehlike için sürekli uyarı durumunu oluşturur.
- **Atmospheric Reference:** Fantastik bir macera filminin kırılma noktası sahnesini anımsatan, anime ve oyun konsept sanatının ortak dilinde anlatılan bir an.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, yüksek açıda, sert ama geniş bir ana ışık; altın-amber sıcaklığıyla kahramanı ve kuyunun duvarlarını vurgular.
- **Fill & Negative Fill:** Sol tarafta hafif bir dolgu ışığı var; sağdaki büyük kaya ve ağaç kökü negatif dolgu olarak gölgeyi derinleştirir.
- **Rim & Separation:** Kahramanın omuz ve kılıcının kenarlarında ince bir kenar ışığı (rim) var; bu, figürü koyu arka plandan ayırır ve derinlik katar.
- **Practical Motivation:** Kuyunun üstündeki açık gökyüzü ve ışığın kırılması; sahne içi görünür bir ışık kaynağı yok ama doğal gün ışığı motivasyonu net.
- **Volumetrics & Atmosphere:** Measured atmospheric separation keeping focal silhouette crisp

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#F0F0D0` `#F0D0B0` `#705050` `#B09070` `#907070`
- **Shadow Tint:** Koyu kahverengi-kırmızı gölgeler (#705050) | **Highlight Tint:** Altın-sarı parlaklıklar (#F0F0D0)
- **Harmony:** Analogous Warm (sarı-kahverengi-kırmızı)
- **Grading Notes:** Yumuşak S-curve kontrast, filmic rolloff ile parlak alanlarda ince bir halation var; doygunluk orta seviyede, sıcaklık baskın.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha koyu ve yoğunlaştı, kuyunun derinliği hissi arttı.
  - *Gamma (Midtones):* Orta tonlar sıcaklaştı, kaya ve kum dokuları daha belirginleşti.
  - *Gain (Highlights):* Parlak alanlar altın-tonlu hale getirildi, kırılma anı vurgulandı.
  - *Contrast / S-Curve:* Yüksek kontrastlı S-curve uygulandı, gölgeler ve parlaklar arasındaki fark netleşti.
  - *Saturation:* Sıcak tonlarda hafif doygunluk artışı, soğuk tonlarda azalma.
  - *Halation / Bloom:* Parlak kenarlarda ince bir halation/bloom eklendi, ışığın kırılma hissi arttı.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 120W, Size: 2.5m, Spread: 45°, Blackbody: 3200K
- **World & Volume:** World: Nishita Sky, Sun Elevation: 45°, Sun Rotation: 120°; Principled Volume Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (sıcaklık artışı), Vignette

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.22) saturate(1.12) brightness(0.94) sepia(0.10)`
- **SVG `feColorMatrix`:** `0.95 0.05 0.02 0 0 0.05 0.90 0.05 0 0 0.02 0.05 0.85 0 0 0 0 0 1.05 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.22) saturate(1.12) brightness(0.94) sepia(0.10)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek açıdan gelen sert ana ışık + negatif dolgu = derin gölgeler ve dramatik kontrast**
  - *Effect:* İzleyicide tehlike ve gerilim hissiyatını artırır, kahramanın izolasyonunu vurgular.
  - *Parameter:* `Area Light Power / Size / Spread`
- **Altın-tonlu sıcak renk + halation = umut ve macera hissi**
  - *Effect:* Sıcaklık izleyiciyi sarmalar, kuyunun karanlığına rağmen umutlu bir atmosfer yaratır.
  - *Parameter:* `Blackbody 3200K / Glare Fog Glow`
- **Kenar ışığı (rim) figürü arka plandan ayırır**
  - *Effect:* Kahramanın varlığı netleşir, derinlik ve odak noktası oluşturur.
  - *Parameter:* `Rim Light / Back Light Strength`

### Anti-Patterns to Avoid
- ⚠️ Tüm sahneye eşit ışık dağıtımı (flat lighting) – dramatiği ve gölge derinliğini yok eder.
- ⚠️ Soğuk mavi-tonlu grading – sahnenin sıcak altın atmosferini bozar.
- ⚠️ Aşırı parlaklık kırpılması (clipping) – highlightlerde detay kaybı olur.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
