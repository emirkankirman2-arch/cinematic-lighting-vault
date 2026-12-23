---
title: "The Simple Portrait - Cinematography in a Single Shot"
description: "Portrait Key / Fill / Rim study: The Simple Portrait - Cinematography in a Single Shot — key/fill 8:1 veya daha yüksek dramatik kontrast oranı, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "The_Simple_Portrait_-_Cinematography_in_a_Single_Shot_d05VzB6k_10"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# The Simple Portrait - Cinematography in a Single Shot

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek dramatik kontrast oranı`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, koyu gölgelerle sarmalanmış, sessiz bir merak ve gizem hissiyatı yaratıyor; izleyici, aydınlık alanların koyu ortamla kesiştiği bu denge içinde hem intimite hem de dramatik gerilim duyar.
- **Emotional Keywords:** `gizem`, `dramatik`, `intimitet`, `merak`, `sessizlik`
- **Tension & Warmth:** Yüksek kontrastlı gölge/ışık dengesi, izleyiciyi odak noktasına çekerken koyu tonlar bir sıcaklık kısıtlaması yaratarak duygusal gerilimi artırır.
- **Atmospheric Reference:** Film noir ve modern sinematik portre atmosferinin hissiyat karşılığı; Rob Hardy'nin kontrol edilmiş ışık yoğunluğu ve gölge yoğunluğunun birleşimiyle oluşturulan 'hiçbir şeyin aydınlatılmış gibi görünmediği, ama her şeyin güzel olduğu' estetiği.

## 2. Physical Lighting Setup
- **Key Light:** Pencere yönünden gelen, büyük difüzör (ör. 6x6 veya 12x12) üzerinden filtrelenmiş, yumuşak ve yönlü ana ışık; yüzün bir tarafını hafifçe vurarak diğer tarafı gölgede bırakıyor.
- **Fill & Negative Fill:** Dolgu ışığı minimum; negatif dolgu (shadow blocker/flag) kullanılarak gölgelerin derinliği korunuyor, sadece gerekli yerlerde hafif bir geri dönüş (return) sağlanıyor.
- **Rim & Separation:** Arka/kenar ışığı (rim/kicker) kullanılarak konu arka planından ayrılıyor; yüz kenarlarında ince bir ışık çizgisi (edge light) derinlik katıyor.
- **Practical Motivation:** Sahne içindeki pencere, ışığın doğal bir kaynağı gibi motivasyon sağlıyor; aslında bu pencere 'bahane' olarak kullanılıp, gerçek ışık kaynağı yanlardan getiriliyor.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yoğunluğu düşük; ışık hüzmesi (bloom/halation) sadece belirli parlak noktalarda (ör. masanın parlak yüzeyi) hafifçe görünüyor.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#505050` `#101030` `#301050`
- **Shadow Tint:** Derin siyah ve koyu gri tonları, hafif mavi-pembe gölge eğilimi | **Highlight Tint:** Nötr beyaz-gri, hafif sıcak tonlama
- **Harmony:** Monochromatic / Analogous Cool (koyu gri-siyah-mavi tonları)
- **Grading Notes:** S-curve kontrast eğrisi yüksek; filmic rolloff ile parlak alanlarda kırpma (clip) önleniyor, doygunluk orta seviyede korundu.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %11 daha koyulaştı, derinlik arttı
  - *Gamma (Midtones):* Orta tonlar %27 daha açıklaştı, yüz detayları ortaya çıktı
  - *Gain (Highlights):* Parlak alanlar %46 daha belirginleşti, hafif parılma eklendi
  - *Contrast / S-Curve:* Kontrast aralığı %123 arttı, S-curve sertliği yüksek
  - *Saturation:* Doygunluk %31.7 arttı, renkler daha canlılaştı
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafifçe arttı, özellikle parlak yüzeylerde

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power: 150W, Size: 2.0m, Spread: 60°, Color Temperature: 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky (düşük güneş açısı), Principled Volume Density: 0.02, Anisotropy: 0.3
- **Compositor:** Glare (Fog Glow), Lens Distortion, Color Balance (slight teal in shadows), Vignette

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4800 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.018`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.52` | Vignette `0.4`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.23) saturate(1.32) brightness(0.94) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.23) saturate(1.32) brightness(0.94) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #FFAE4266 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(8,10,16,0.58) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Pencere ışığı 'bahane' olarak kullanılır, gerçek ana ışık yanlardan büyük difüzörle getirilir -> Sahne doğal görünür ama kontrol edilir**
  - *Effect:* İzleyiciye 'hiçbir şeyin aydınlatılmış gibi görünmediği, ama her şeyin güzel olduğu' hissi verilir
  - *Parameter:* `Area Light Size ve Power ayarı, Window Light Portal kullanımı`
- **Negatif dolgu (flag) ile gölgelerin derinliği korunur, sadece gerekli yerlerde geri dönüş sağlanır -> Yüksek kontrast (8:1+)**
  - *Effect:* Dramatik gerilim ve gizem hissiyeti artar, odak noktası netleşir
  - *Parameter:* `Light Path / Shadow Blocker objeleri, Fill Light Strength: 0.1-0.2`
- **Rim/kicker ışığı konuyu arka planından ayırır -> Derinlik ve ayrım**
  - *Effect:* Sahne üç boyutlu hissi kazanır, konu arka plandan kopar
  - *Parameter:* `Rim Light (Spot, Strength: 50-100W, konu arkasında 45°)`

### Anti-Patterns to Avoid
- ⚠️ Tüm sahneyi eşit olarak aydınlatmak (flat lighting) - bu dramatiği ve gizemi yok eder
- ⚠️ Gölgeleri aşırı açmak (lift too high) - chiaroscuro hissi kaybolur
- ⚠️ Parlak alanlarda kırpma (clip) yapmak - detay kaybı ve filmik hissin azalması
- ⚠️ Işık kaynağının sahne içi mantığıyla uyumsuz olması (pencere yönüyle çelişen ışık)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
