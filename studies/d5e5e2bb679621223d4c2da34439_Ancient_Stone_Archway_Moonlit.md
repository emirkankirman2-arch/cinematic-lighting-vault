---
title: "Ancient Stone Archway – Moonlit Chiaroscuro Passage"
description: "Chiaroscuro & Noir study: Ancient Stone Archway – Moonlit Chiaroscuro Passage — key/fill 8:1+ yüksek dramatik kontrast (Chiaroscuro), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "d5e5e2bb679621223d4c2da34439fefa"
category: "chiaroscuro_noir"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [chiaroscuro_noir, lighting, color-grading, blender, unreal-engine, remotion]
---

# Ancient Stone Archway – Moonlit Chiaroscuro Passage

> **Category:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1+ yüksek dramatik kontrast (Chiaroscuro)`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sessiz bir mistik merak ve yutucu izolasyon; gölgeler izleyiciyi kuyudan bir kare gibi sarmalarken, merkeze doğru açılan ışık umut ve keşif duygusu uyandırır.
- **Emotional Keywords:** `mistik`, `izolasyon`, `merak`, `umut`, `sessizlik`
- **Tension & Warmth:** Derin gölgeler (Lift) izleyiciyi sahnenin dışında tutarken, merkezi ışık yolu sıcak bir çekim merkezi oluşturur; gölge/ışık oranı yüksek olduğu için izleyici hem meraklı hem de biraz kırgın hissetmeye meyillidir.
- **Atmospheric Reference:** Anime/film sahnesinde 'geçiş portalı' niteliğinde; gölgeler gizli bir dünyanın eşiğini, orta tonlar ise hikayenin başlangıcını simgeler.

## 2. Physical Lighting Setup
- **Key Light:** Merkezdeki kuyu girişinden gelen yüksek açıda, serin bir gün ışığı; orta sertlik, gölgeleri keskin kırparken orta tonları hafifçe yumuşatır.
- **Fill & Negative Fill:** Sağ ve sol kaya duvarlarından yansıyan serin dolgu ışığı; negatif dolgu (shadow blocker) olarak kenarlardaki koyu kaya parçaları gölgeyi korur ve kontrastı artırır.
- **Rim & Separation:** Sağ duvarın üst kısmından gelen hafif kenar ışığı (rim), taş dokusunu ve bitki örtüsünü ayırarak derinlik katar.
- **Practical Motivation:** Kuyu girişindeki doğal gün ışığı ve sağ duvardaki güneş ışığının kaya üzerindeki yansıması.
- **Volumetrics & Atmosphere:** Kuyu girişinde hafif toz/sis hüzmesi; ışınlar (god rays) gölgeler arasında ışık şeritleri oluşturur.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303050` `#305050` `#305070` `#505070` `#303030`
- **Shadow Tint:** Serin teal-moonlight (#303050) | **Highlight Tint:** Hafif sarımsı beyaz (#F5F5F0)
- **Harmony:** Analogous Cool (Teal-Blue-Grey) with warm highlight accent
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler derinleştirilmiş, orta tonlarda hafif doygunluk artışı, filmic rolloff ile parlak alanlarda ince bir halation var.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %15 daha koyulaştırılmış, derin siyah tonlar (#303030) korumaya alınmış
  - *Gamma (Midtones):* Orta tonlar %10 daha serinleştirilmiş, teal-moonlight bias artırılmış
  - *Gain (Highlights):* Parlak alanlar %8 daha açık, kuyu girişindeki ışık şeridi vurgulanmış
  - *Contrast / S-Curve:* S-curve sertliği artırılmış, gölge-parlak ayrımı keskinleştirilmiş
  - *Saturation:* Yeşil bitki örtüsü %12 daha doygun, genel palet serin tutulmuş
  - *Halation / Bloom:* Kuyu girişinde ince bir halation/bloom eklenmiş, ışık kenarları yumuşatılmış

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Sun ışığı, Strength 3.5, Size 0.15, Spread 1.2°, Blackbody 6500K, Position: (0, -10, 15) merkezi kuyu girişine doğru
- **World & Volume:** World: Nishita Sky, Sun direction matching key light; Volume: Principled Volume Density 0.012, Anisotropy 0.3, Color #E0E0F0
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1 0.02, Color Balance lift #303050 / gamma #305050 / gain #F5F5F0

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `6500 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.012`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.45` | Vignette `0.45`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.22) saturate(1.12) brightness(0.94) sepia(0.04) hue-rotate(-2deg)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.30 0 0  0.30 0.40 0.30 0 0  0.25 0.35 0.45 0 0  0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 50% 35%, #FFFFFF33 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(8,10,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 50% 35%, #FFFFFF40 0%, transparent 35%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.22) saturate(1.12) brightness(0.94) sepia(0.04) hue-rotate(-2deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 35%, #FFFFFF33 0%, transparent 60%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 35%, #FFFFFF40 0%, transparent 35%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(8,10,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölge/ışık dengesi (8:1+) izleyiciyi sahnenin dışında tutar ve merkezi ışık yoluna odaklar.**
  - *Effect:* Mistik merak ve izolasyon hissi
  - *Parameter:* `Sun Strength 3.5 + Volume Density 0.012`
- **Serin teal-moonlight gölge tinti, gece veya erken sabah atmosferini oluşturur.**
  - *Effect:* Sessizlik ve biraz kırgınlık
  - *Parameter:* `Color Balance Lift #303050`
- **Kuyu girişindeki volumetric fog, ışık şeritleriyle derinlik ve boyut katar.**
  - *Effect:* Keşif ve umut duygusu
  - *Parameter:* `Principled Volume Anisotropy 0.3`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift artırmak) chiaroscuro etkisini bozar ve mistikliği azaltır.
- ⚠️ Sıcak amber/tonaj eklemek serin moonlight bias'ı bozar ve sahnenin duygusal tonunu değiştirir.
- ⚠️ Parlak alanlarda aşırı bloom/halation kullanmak kuyu girişinin keskinliğini ve odak noktasını kaybeder.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
