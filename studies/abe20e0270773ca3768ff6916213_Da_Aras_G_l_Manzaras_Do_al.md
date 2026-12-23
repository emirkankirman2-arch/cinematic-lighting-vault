---
title: "Dağ Arası Göl Manzarası – Doğal Gün Işığı ve Derin Gölge Kontrastı"
description: "Natural Daylight & Golden Hour study: Dağ Arası Göl Manzarası – Doğal Gün Işığı ve Derin Gölge Kontrastı — key/fill 4:1 dengeli sinematik kontrast (telemetri ile uyumlu)., Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighti"
source_id: "abe20e0270773ca3768ff691621398c5"
category: "natural_daylight_golden_hour"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [natural_daylight_golden_hour, lighting, color-grading, blender, unreal-engine, remotion]
---

# Dağ Arası Göl Manzarası – Doğal Gün Işığı ve Derin Gölge Kontrastı

> **Category:** [[05_Natural_Daylight_Golden_Hour|Natural Daylight & Golden Hour]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `4:1 dengeli sinematik kontrast (telemetri ile uyumlu).`  
> **Related Categories:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]], [[04_Cinematic_Mood|Cinematic Mood]], [[03_Blender_3D_Lighting|Blender 3D Lighting]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sessiz ve geniş bir dağ arası göl manzarası, izleyiciyi hem huzur verici yeşil/mavi tonlarla hem de koyu kaya gölgeleriyle içine çeker; merak ve sakinlik bir arada hissedilir.
- **Emotional Keywords:** `sakinlik`, `merak`, `doğal genişlik`, `gölge ve ışık dengesi`, `huzur`
- **Tension & Warmth:** Koyu kaya gölgeleri (sol ve sağ kenarlarda) izleyiciyi kareye sıkıştırırken, orta plandaki açık göl ve yeşil alanlar geniş bir nefes alışı sağlar; serin teal-moonlight baskınlığı soğuk ama huzurlu bir ısı verir.
- **Atmospheric Reference:** Hayao Miyazaki tarzı animasyon manzaralarının genişliği ve doğal ışık hassasiyetiyle, sinematik bir doğa sahnesi hissiyatı yaratır.

## 2. Physical Lighting Setup
- **Key Light:** Üstten ve sağdan gelen, nispeten yumuşak doğal gün ışığı; dağların sağ eğimlerinde ve gölün yüzeyinde belirgin, ışık rengi serin beyaz-gri (yaklaşık 5600K).
- **Fill & Negative Fill:** Sol ve sağ kenarlardaki koyu kaya duvarları negatif dolgu olarak çalışır, gölgeleri derinleştirir ve kareyi çerçeve içine alır; orta planda hafif ortam dolgusu mevcut.
- **Rim & Separation:** Dağ tepelerinin sağ kenarlarında ince bir kenar ışığı (rim) var; bu, kaya yüzeylerini arka plandan ayırır ve derinlik hissiyatını artırır.
- **Practical Motivation:** Gökyüzündeki güneş ve bulutlu ortam ışığı; görünür bir ışık kaynağı yok ama ışık yönü dağların sağ eğimlerinden açıkça anlaşılıyor.
- **Volumetrics & Atmosphere:** Uzak dağlarda hafif atmosferik sis ve ışık hüzmesi; gölün kenarlarında ince bir nemli hava hissi.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#303030` `#303050` `#103030` `#101010` `#305050`
- **Shadow Tint:** Serin koyu gri-mavi (#101010, #303050) | **Highlight Tint:** Açık yeşil-mavi ve göl mavisi (#305050, gölün açık mavi tonları)
- **Harmony:** Analogous Cool (serin yeşil-mavi-gri) ile Complementary vurgular (göl mavisi ile koyu kaya gri)
- **Grading Notes:** Hafif S-curve kontrast, gölgelerde serin teal kayması, orta tonlarda yeşil canlılığı korunmuş; filmic rolloff ile parlak alanlarda aşırı patlama yok.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler koyu gri-mavi tonlara çekilmiş, detay koruma amaçlı hafif açılma.
  - *Gamma (Midtones):* Orta tonlarda yeşil ve mavi canlılığı artırılmış, göl ve bitki örtüsü daha belirgin.
  - *Gain (Highlights):* Parlak alanlarda (göl yüzeyi, dağ tepeleri) hafif parlaklık artışı, aşırı beyazlaşma önlenmiş.
  - *Contrast / S-Curve:* Orta seviye S-curve, gölge-parlak ayrımı netleştirilmiş ama doğal görünüm korunmuş.
  - *Saturation:* Yeşil ve mavi tonlarda orta seviye doygunluk artışı, koyu tonlarda doygunluk düşük tutulmuş.
  - *Halation / Bloom:* Gölün kenarlarında ve dağ tepelerinde çok hafif bir bloom/halation var, doğal ışık hüzmesi hissi veriyor.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışığı, Strength 2.5, Size 0.15, Spread 0.5°, Blackbody 5600K, yön: sağ-üstten (X: 0.6, Y: -0.4, Z: 0.7)
- **World & Volume:** World: Nishita Sky, Sun direction eşdeğer, Volume: Principled Volume Density 0.004, Anisotropy 0.3, Height 1200m
- **Compositor:** Glare (Fog Glow) threshold 0.85, Lens Distortion k1 -0.05, Color Balance lift #101010 / gamma #303050 / gain #305050

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `5600 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.012`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.45` | Vignette `0.45`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.12) saturate(1.10) brightness(0.98) sepia(0.04) hue-rotate(-2deg)`
- **SVG `feColorMatrix`:** `0.95 0.02 0.01 0 0 0.02 0.96 0.02 0 0 0.01 0.03 0.94 0 0 0 0 0 1 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 75% 20%, #FFFFFF33 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,24,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 60% 30%, #B0D8FF30 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.12) saturate(1.10) brightness(0.98) sepia(0.04) hue-rotate(-2deg)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #FFFFFF33 0%, transparent 68%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 60% 30%, #B0D8FF30 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,24,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Kenar kaya gölgeleri negatif dolgu olarak kullanıldığında, kare merkezi daha geniş ve huzurlu hissedilir.**
  - *Effect:* İzleyiciye sığınak ve genişlik duygusu aynı anda verilir.
  - *Parameter:* `Shadow blocker / negative fill plane, Light Path node shadow tint`
- **Serin teal-moonlight bias, doğal gün ışığında bile geceye yakın bir huzur yaratır.**
  - *Effect:* Soğuk ama güvenli bir atmosfere yönlendirir, geceye doğru geçiş hissiyatı.
  - *Parameter:* `World Color Balance tint #303050, Sun Blackbody 5600K`
- **Uzak dağlarda hafif volumetrik sis, derinlik ve atmosferik mesafe hissi artırır.**
  - *Effect:* Uzaklık ve genişlik algısı güçlenir, izleyici manzaraya daha çok dalar.
  - *Parameter:* `Principled Volume Density 0.004, Anisotropy 0.3`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açmak (lift çok yüksek) → manzaradan dramatik derinlik kaybolur.
- ⚠️ Yeşil tonları aşırı doygunlaştırmak → doğal görünüm bozulur, çizgi film gibi olur.
- ⚠️ Parlak alanlarda beyaz patlama (clip) → gölün yüzeyindeki detaylar silinir.
- ⚠️ Sıcak amber/portakal vurgusu eklemek → serin dağ gölü atmosferi bozulur.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
