---
title: "Profesyonel Cilt Tonu Düzleştirme ve Sinematik Portre Grading"
description: "Portrait Key / Fill / Rim study: Profesyonel Cilt Tonu Düzleştirme ve Sinematik Portre Grading — key/fill 8:1+ yüksek dramatik kontrast oranı; gölgeler koyu, orta tonlar cilt detayını vurgular., Blender 4.x, UE5 Lumen & "
source_id: "How_To_Grade_Skin_Smooth_-_Pro_Colourist_shows_step_by_step_g4K1NPIA4vY"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# Profesyonel Cilt Tonu Düzleştirme ve Sinematik Portre Grading

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast oranı; gölgeler koyu, orta tonlar cilt detayını vurgular.`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sessiz, kontrollü ve intim bir cilt detayı incelemesi; izleyiciye profesyonel bir renk yöneticisinin gözünden cilt tonunun yumuşatılmasını izleme hissiyatı verir.
- **Emotional Keywords:** `güven`, `sakinlik`, `detay odaklılık`, `profesyonellik`, `yumuşaklık`
- **Tension & Warmth:** Gölgelerin yoğunluğu (65.6% gölge piksel oranı) yüksek kontrastı korurken, orta tonlardaki cilt yumuşatma izleyiciyi rahatlatır; sıcaklık kayması minimum olduğu için soğuk ve klinik bir bakış açısı öne çıkar.
- **Atmospheric Reference:** Sinematik portre grading akışının bir parçası; cilt tonlarının doğal görünümünü koruyarak, yüksek kontrastlı gölgelerle derinlik ve estetik ayrım sağlanır.

## 2. Physical Lighting Setup
- **Key Light:** Ön taraftan hafif soldan gelen, geniş ve yumuşak ana ışık; yüzün sağ tarafında hafif gölge bırakarak yüz hacmini vurgular, renk sıcaklığı nötr (yaklaşık 5600K).
- **Fill & Negative Fill:** Dolgu ışığı minimum; gölgelerin koyu kalması için negatif dolgu (shadow blocker) kullanılmış, bu da yüzün sol tarafında derin gölgeler oluşturur.
- **Rim & Separation:** Sağ omuz ve saç kenarında ince bir kenar ışığı (rim/kicker) mevcut; arka plandan ayırma sağlar ve cilt yüzeyine hafif bir parlaklık ekler.
- **Practical Motivation:** Stüdyo ortamında görünür bir ışık kaynağı yok; ışık tamamen kontrol edilmiş bir stüdyo kurulumundan kaynaklanıyor.
- **Volumetrics & Atmosphere:** Hacimsel sis veya atmosferik toz yok; temiz ve net bir stüdyo ortamı.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#505050` `#705050` `#503030`
- **Shadow Tint:** Koyu gri-mavi tonlu gölgeler, hafif soğuk eğilim. | **Highlight Tint:** Nötr beyaz-gri parlak alanlar, cilt tonlarında hafif pembe-beyaz.
- **Harmony:** Monochromatic gri tonlamalı palet, cilt tonlarıyla hafif analogous sıcaklık.
- **Grading Notes:** S-curve kontrastı orta seviyede; filmic rolloff uygulanmış, cilt doygunluğu hafif azaltılmış (-10.7%), parlak alanlarda ince bir halation/bloom etkisi.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açılmış (+2.0 luma delta), koyu tonlarda detay korundu.
  - *Gamma (Midtones):* Orta tonlar belirgin şekilde açılmış (+17.0 luma delta), cilt yüzeyi daha parlak ve yumuşak görünüyor.
  - *Gain (Highlights):* Parlak alanlar koyulaştırılmış (-8.0 luma delta), aşırı parlaklık önlendi.
  - *Contrast / S-Curve:* Kontrast aralığı hafif daraltılmış (-5.0), S-curve daha yumuşak bir geçiş sağlıyor.
  - *Saturation:* Doygunluk %10.7 azaltılmış, cilt tonları daha doğal ve mat görünüyor.
  - *Halation / Bloom:* Parlak kenarlarda hafif bir bloom/halation etkisi eklenmiş, cilt yüzeyine ışık hüzmesi katkısı var.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area Light, güç 150W, boyut 1.2m, spread 60 derece, Blackbody 5600K
- **World & Volume:** World Nishita, yoğunluk düşük, Principled Volume Density 0.01, Anisotropy 0.0
- **Compositor:** Glare (Fog Glow), Lens Distortion hafif, Color Balance gölgelerde hafif mavi, orta tonlarda nötr

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `5400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.61`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.05) saturate(0.89) brightness(1.02) sepia(0.02)`
- **SVG `feColorMatrix`:** `0.98 0 0 0 0 0 0.98 0 0 0 0 0 0.95 0 0 0 0 0 1.0 0`
- **Directional Light Overlay (`soft-light`):** `radial-gradient(circle at 30% 30%, rgba(255,240,230,0.15) 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.45) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 50% 40%, #FFFFFF30 0%, transparent 35%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.05) saturate(0.89) brightness(1.02) sepia(0.02)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 30% 30%, rgba(255,240,230,0.15) 0%, transparent 60%)", mixBlendMode: "soft-light", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 40%, #FFFFFF30 0%, transparent 35%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.45) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yumuşak ana ışık + negatif dolgu kombinasyonu cilt detaylarını korurken yüz hacmini vurgular.**
  - *Effect:* İzleyiciye intim ve profesyonel bir bakış açısı sunar, gölgeler derinlik katar.
  - *Parameter:* `Area Light boyutu ve güç, negatif dolgu için Light Path veya Light Group ayarları`
- **Kenar ışığı (rim) arka plandan ayırma sağlar ve cilt yüzeyine hafif parlaklık ekler.**
  - *Effect:* Portreye sinematik bir ayrım ve üç boyutluluk hissiyatı verir.
  - *Parameter:* `Rim Light konumu ve güç, arka plan mesafesi`
- **Orta tonlardaki cilt yumuşatma, parlak alanların koyulaştırılmasıyla dengeleyici bir kontrast oluşturur.**
  - *Effect:* Cilt tonları doğal ve yumuşak görünür, aşırı parlaklık engellenir.
  - *Parameter:* `Compositor'de Color Balance ve Curves node'larıyla orta ton/parlak alan ayarı`

### Anti-Patterns to Avoid
- ⚠️ Cilt tonlarında aşırı doygunluk veya kırmızı kayma, ciltin doğal görünümünü bozar.
- ⚠️ Parlak alanların aşırı kesilmesi (clipping), cilt detaylarını kaybeder.
- ⚠️ Gölgelerin çok fazla açılması, kontrastı ve sinematik hissi yıkar.
- ⚠️ Sıcaklıkta aşırı amber veya teal kayması, cilt tonlarını doğalsızlaştırır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
