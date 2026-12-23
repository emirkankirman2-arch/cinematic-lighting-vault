---
title: "Yıkık Kuleler ve İki Yolcu – Sessiz Bir Zamanın Işığı"
description: "Cinematic Mood study: Yıkık Kuleler ve İki Yolcu – Sessiz Bir Zamanın Işığı — key/fill 8:1 yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "a724af1c69b6140aa8246546dfed4606"
category: "cinematic_mood"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [cinematic_mood, lighting, color-grading, blender, unreal-engine, remotion]
---

# Yıkık Kuleler ve İki Yolcu – Sessiz Bir Zamanın Işığı

> **Category:** [[04_Cinematic_Mood|Cinematic Mood]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1 yüksek dramatik kontrast`  
> **Related Categories:** [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]], [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sessiz bir melankoli ve umut dolu birikim; yıkıntıların arasında iki insan figürünün varlığı, izleyiciyi geçmişin izleriyle yüzleşmeye çağırırken aynı zamanda geniş manzarada bir huzur hissiyatı yarar.
- **Emotional Keywords:** `melankoli`, `huzur`, `gecikme`, `umut`, `sessizlik`
- **Tension & Warmth:** Gölgeler kulelerin altlarında yoğunlaşırken, orta tonların sıcak yeşil ve kum rengi izleyiciyi rahatlatır; yüksek kontrast, dramatik bir gerilim katar ancak ışığın yumuşaklığı bu gerilimi yumuşatır.
- **Atmospheric Reference:** Anime ve fantastik filmlerdeki 'yolculuk sahnesi' atmosferini anımsatır; geniş karede karakterlerin küçüklüğü, doğanın ve mimarinın büyüklüğüne karşı insanın geçiciliğini vurgular.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, hafifçe sağdan sola doğru eğik bir güneş ışığı; orta sertlikte, kulelerin kenarlarını vurgulayan ve gölgeleri uzun bir şekilde düşüren bir ana ışık.
- **Fill & Negative Fill:** Gökyüzünden gelen difüz ortam ışığı dolgu olarak çalışır; kulelerin gölgeli yüzeylerinde negatif dolgu etkisiyle derinlik korunur, gölgeler tamamen siyahlaşmaz.
- **Rim & Separation:** Kulelerin sağ kenarlarında ve karakterlerin omuzlarında ince bir kenar ışığı (rim) mevcut; bu, figürleri arka plandan ayırır ve hacim hissi katar.
- **Practical Motivation:** Gökyüzündeki güneş ve bulutların filtrelediği ışık; kulelerin pencereleri ve açıkları ışığın geçtiği noktalar olarak işlev görür.
- **Volumetrics & Atmosphere:** Uzak dağlarda hafif bir atmosferik sis ve ışık hüzmesi; ön plan ve orta plan arasındaki mesafe hissi için düşük yoğunlukta hacimsel sis etkisi.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#505050` `#7090B0` `#707050` `#B0D0D0` `#303030`
- **Shadow Tint:** Soğuk gri-mavi gölge eğilimi | **Highlight Tint:** Sıcak kum-beyaz ve hafif sarımsı parlaklık
- **Harmony:** Analogous Warm-Cool (yeşil-gri-mavi ile kum-tonları)
- **Grading Notes:** Yumuşak bir S-curve kontrast, filmic rolloff ile gölgelerde detay korunur; doygunluk orta seviyede, yeşil ve mavi tonlar hafifçe vurgulanır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler hafifçe açılır, koyu gri tonlarda detay artar
  - *Gamma (Midtones):* Orta tonlar yeşil-gri tonlarında zenginleşir, kule yüzeyleri daha okunabilir hale gelir
  - *Gain (Highlights):* Parlak alanlarda kum-beyaz ve hafif mavi tonlar belirginleşir, kulelerin üst kısımları daha parlaklaşır
  - *Contrast / S-Curve:* Yumuşak S-curve ile kontrast artırılır, gölgeler ve parlaklar arasında dengeli bir geçiş sağlanır
  - *Saturation:* Yeşil ve mavi tonlarda hafif doygunluk artışı, kum tonlarında doğal görünüm korunur
  - *Halation / Bloom:* Güneş ışığının kule kenarlarında hafif bir halation/bloom etkisi, ışığın hafifçe sızması hissi

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık kaynağı, Strength: 3.5, Size: 0.15, Spread: 15°, Color Temperature: 5500K (Blackbody)
- **World & Volume:** World: Nishita Sky, Sun Direction: 45° elevation, 135° rotation; Principled Volume Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (Shadows: #303030, Highlights: #B0D0D0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `5500 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.18) saturate(1.12) brightness(0.97) sepia(0.06)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.30 0 0 0.30 0.40 0.30 0 0 0.25 0.30 0.45 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.18) saturate(1.12) brightness(0.97) sepia(0.06)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek kontrastlı gölgeler, kulelerin hacmini ve derinliği vurgular**
  - *Effect:* Dramatik ama huzurlu bir atmosfer yaratır, izleyiciyi sahnede durdurur
  - *Parameter:* `Sun Strength 3.5, Size 0.15, Spread 15°`
- **Kenar ışığı (rim), karakterleri ve kuleleri arka plandan ayırır**
  - *Effect:* Derinlik hissi ve figürlerin öne çıkması sağlanır
  - *Parameter:* `Rim Light: Area Light, Strength 1.2, Position: sağ-üst kenar`
- **Atmosferik sis, uzak mesafeyi ve huzuru destekler**
  - *Effect:* Sessiz ve melankolik bir zaman hissi yaratır
  - *Parameter:* `Principled Volume Density: 0.02, Anisotropy: 0.3`

### Anti-Patterns to Avoid
- ⚠️ Gölgelerin tamamen siyahlaşması (crushed blacks), detay kaybına neden olur
- ⚠️ Aşırı doygunluk, fantastik atmosferi bozar ve doğallığı azaltır
- ⚠️ Düz, yönsüz ışıklandırma, kulelerin hacmini ve tekstürünü gizler
- ⚠️ Sıcak-soğuk renk dengesinin bozulması, sahnenin duygusal tonunu bozar

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
