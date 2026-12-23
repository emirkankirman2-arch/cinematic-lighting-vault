---
title: "Food Creator Cinematic Lighting: Shadow-Side Key, Separate Background, Negative Fill"
description: "Cinematic Mood study: Food Creator Cinematic Lighting: Shadow-Side Key, Separate Background, Negative Fill — key/fill 8:1 yüksek dramatik kontrast (chiaroscuro), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "The_Cinematic_Lighting_Setup_Every_Food_Creator_Needs_PKkULOeYUrM"
category: "cinematic_mood"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Food Creator Cinematic Lighting: Shadow-Side Key, Separate Background, Negative Fill

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 yüksek dramatik kontrast (chiaroscuro)`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, gölgelik ve kontrollü kontrastla yutulmuş, intim ve profesyonel bir yemek filmleri atmosferi yaratarak izleyiciyi odaklı ve meraklı tutar.
- **Emotional Keywords:** `gizem`, `sıcaklık`, `odak`, `profesyonellik`, `intimlik`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (chiaroscuro) izleyicide dramatik bir gerilim yaratırken, yumuşak ana ışık ve arka plan ışığı sıcak bir duygusal bağ kurar.
- **Atmospheric Reference:** Yemek reklamları ve lifestyle içeriklerinde kullanılan 'shadow side' sinematografi yaklaşımı, kareyi daha filmik ve premium kılar.

## 2. Physical Lighting Setup
- **Key Light:** Yemeğin gölgeli tarafından (shadow side) gelen, yumuşak ve geniş bir ana ışık; başdan gelen ışık yerine kenardan veya arka kenardan gelerek doku ve derinlik vurgulanır.
- **Fill & Negative Fill:** Gölgeleri açmak için karşı tarafta beyaz kart veya polyboard bounce kullanılır; istenmeyen ortam ışığını engellemek için büyük siyah flağ (negative fill) ile ışık sızıtı engellenir.
- **Rim & Separation:** Arka kenar ışığı (rim/kicker) yemeği arka planından ayırır ve üç boyutlu hissi verir; özellikle sıvı ve kristal dokularında specular highlight oluşturur.
- **Practical Motivation:** Mutfak tavan ışıkları kapatılır; sahne içi sıcak bir ampul (ör. B7C %20) veya gobo'lu spotlight arka plan için pratik ışık kaynağı olarak kullanılır.
- **Volumetrics & Atmosphere:** Düşük hacimsel sis; toz veya duman yok, ancak arka plan spotlight gobo ile şekillendirilmiş ışık hüzmesi vardır.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#B09070` `#707070` `#B09090` `#101030`
- **Shadow Tint:** Derin siyah-karınca (#101010) ve koyu mor-mavi (#101030) gölge eğilimi | **Highlight Tint:** Sıcak beyaz-altın (#B09070) ve hafif pembe-mauve (#B09090) parlak eğilimi
- **Harmony:** Analogous Warm (sıcak beyaz, siyah, gri tonları)
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler derinleştirilmiş, doygunluk hafifçe kısılmış (-10%), filmic rolloff ile parlak alanlarda ince halation var.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler -23% daha koyulaştırılmış (lift düşürülmüş)
  - *Gamma (Midtones):* Orta tonlar -68% daha koyulaştırılmış (gamma düşürülmüş)
  - *Gain (Highlights):* Parlak alanlar -49% daha koyulaştırılmış (gain düşürülmüş)
  - *Contrast / S-Curve:* Kontrast aralığı -35% daralmış ama S-curve sertliği artmış, yüksek kontrast korumış
  - *Saturation:* Doygunluk -10.3% azalmış, daha mat ve filmik görünüm
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafifçe artmış, parlak alanlarda ince ışık hüzmesi

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150W, Boyut 1.2m x 0.8m, Spread 60°, Renk Sıcaklığı 3200K (Blackbody), Yemeğin gölgeli tarafına 45° açıyla
- **World & Volume:** World: Nishita Sky (gece/kapalı mekân), Strength 0.15; Principled Volume Density 0.001, Anisotropy 0.3 (hafif toz/hüzme)
- **Compositor:** Glare (Fog Glow, threshold 0.8), Lens Distortion (kırpma 0.02), Color Balance (gölgelere #101030, parlaklara #B09070), Vignette node

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `2.6°` | Temp `5500 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.016`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.5`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.35) saturate(0.90) brightness(0.75) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.95 0.02 0.01 0 0 0.02 0.92 0.03 0 0 0.01 0.03 0.88 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 80% 25%, #B0907044 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 75% 20%, #B0907033 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.35) saturate(0.90) brightness(0.75) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 80% 25%, #B0907044 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #B0907033 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Tavan ışığı kapat ve yemeği gölgeli tarafından ışıkla; başdan gelen ışık dokuyu yıkar.**
  - *Effect:* Daha intim, dramatik ve odaklanmış bir yemek sunumu hissiyatı.
  - *Parameter:* `Area Light pozisyonu: kamera eksenine 45-90° yan/arka, Power 150W`
- **Siyah flağ ile istenmeyen ortam ışığını engelle (negative fill).**
  - *Effect:* Gölgelerin derinliği artar, sahne daha kontrollü ve sinematik görünür.
  - *Parameter:* `Light Path / Shadow Catcher veya siyah emisyonlu plane ile ışık sızıtı engelleme`
- **Arka planı ayrı bir ışık kaynağıyla şekillendir (gobo veya düşük güçte sıcak ampul).**
  - *Effect:* Derinlik ayrımı ve ortam hissiyatı; yemek arka planından ayrı durur.
  - *Parameter:* `Spot Light + Gobo texture, Power 40W, Renk 2700K, Background'a doğru`
- **Karşı tarafta beyaz kart/polyboard bounce ile gölgeleri hafif aç.**
  - *Effect:* Gölge detayı korunur, yemek koyu ama okunabilir kalır.
  - *Parameter:* `Emissive plane (beyaz, Power 30W) karşı tarafta, Fill ratio 1:8`

### Anti-Patterns to Avoid
- ⚠️ Yemeğin tam başından düz, sert tavan ışığı kullanmak (doku ve gölge kaybı)
- ⚠️ Ortam ışığını (sarı mutfak lambası) sahneye sızmak için bırakmak (renk bozukluğu ve detail kaybı)
- ⚠️ Arka planı tamamen siyah bırakmak veya aşırı parlatmak (derinlik kaybı)
- ⚠️ Doygunluğu aşırı artırmak (yemeğin doğal renklerini bozmak, reklamcı görünüm)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
