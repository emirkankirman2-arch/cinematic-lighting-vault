---
title: "Nine Portrait Lighting Patterns – Clock-Face Lighting Theory"
description: "Portrait Key / Fill / Rim study: Nine Portrait Lighting Patterns – Clock-Face Lighting Theory — key/fill 8:1+ yüksek dramatik kontrast (Split, Rim); Clamshell ve Loop için daha yumuşak 3:1–4:1., Blender 4.x, UE5 Lumen & "
source_id: "The_9_types_of_portrait_lighting_photographers_need_to_know-whether_they_re_on_l_c7gpFQwtF68"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# Nine Portrait Lighting Patterns – Clock-Face Lighting Theory

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast (Split, Rim); Clamshell ve Loop için daha yumuşak 3:1–4:1.`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, ışık desenlerinin sistematik bir sergisiyle izleyiciye teknik merak ve kontrollü dramatiklik hissi verir; gölge ve ışık dengesi portreye psikolojik derinlik katar.
- **Emotional Keywords:** `dramatik`, `kontrollü`, `sinematik`, `profesyonel`, `derin`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (chiaroscuro) izleyicide ciddiyet ve merak yaratır; neutral renk sıcaklığı ise sahnede duygusal aşırıya kaçmadan teknik odaklılığı korur.
- **Atmospheric Reference:** Klasik stüdyo portre ışıklandırma dili; film noir ve klasik Hollywood portrelerinin ışık mantığıyla aynı kuramsal alanda hareket eder.

## 2. Physical Lighting Setup
- **Key Light:** Saat yüzü modeli ile kamera referansı alınarak 3, 4/8, 5/7, 6 ve 12 saat konumlarında tek ana ışık; Split (9/3) sert yan ışık, Rembrandt (4/8) orta mesafeli 45° açı, Butterfly (6) yüksek ön üst ışık.
- **Fill & Negative Fill:** Clamshell için alt tarafta reflektör veya ikinci ışık (dolgu); Split ve Rembrandt örneklerinde gölgeyi korumak için negatif dolgu (shadow blocker) tercih edilir.
- **Rim & Separation:** Backlight/Rim (12 saat) arka plandan gelen kenar ışığıyla başın üst kenarını ayırır; siyah foam kart ile kontrast artırılır ve gözlerde catch light sağlanmaya çalışılır.
- **Practical Motivation:** Sahne içi görünür ışık kaynağı yok; tüm ışıklar stüdyo modifier (softbox, octa, beauty dish) ile simüle edilmiş tek kaynaklı portre ışıklarıdır.
- **Volumetrics & Atmosphere:** Hacimsel sis veya toz yok; temiz stüdyo ortamında ışık hüzmesi sadece modifier kenarlarında minimum seviyede görünür.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#F0F0F0` `#101010` `#101030` `#301010` `#303030`
- **Shadow Tint:** Derin siyah ve koyu mavi-siyah tonlama (#101010, #101030) | **Highlight Tint:** Neutral beyaz-gri (#F0F0F0), belirgin sıcak veya soğuk kayma yok
- **Harmony:** Monokromatik gri-siyah tonlama ile aralıklı komplementer kırmızı-mavi vurgu (#301010, #101030)
- **Grading Notes:** Yüksek kontrastlı S-curve, gölgelerde kırpma (crushed blacks), parlaklarda ince rolloff; doygunluk %13.6 oranında hafifçe artırılmış, sıcaklık -2.3 ile neredeyse nötr kalmıştır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler %13.0 daha koyulaştırılmış (crushed shadow)
  - *Gamma (Midtones):* Orta tonlar ciddi bir düşüşle (%130.0 negatif delta) daha koyu ve yoğunlaştırılmış
  - *Gain (Highlights):* Parlak alanlar %21.0 daha koyulaştırılmış, highlight detail koruma odaklı
  - *Contrast / S-Curve:* Kontrast aralığı %18.0 daralmış görünüyor ancak genel kontrast tier High Contrast / Chiaroscuro (8:1+) olarak kalmıştır
  - *Saturation:* Doygunluk %13.6 oranında artırılmış, renkler daha canlı ancak doğal sınır içinde
  - *Halation / Bloom:* Belirgin bir halation veya bloom artışı yok; temiz stüdyo görünümü korunmuştur

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Area Light, Power 150–300 W, boyut 0.6–1.2 m, Spread 45°, Kelvin 5600 (gün ışığı denge) veya 3200K (tungsten mood)
- **World & Volume:** World Strength 0.1–0.3, Principled Volume Density 0.00 (sis yok), Anisotropy 0.0
- **Compositor:** Glare (Fog Glow) düşük eşik, Lens Distortion minimum, Color Balance ile gölgelere #101010, parlaklara #F0F0F0 tonlama

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `5400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.47`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.22) saturate(1.14) brightness(0.94) sepia(0.03)`
- **SVG `feColorMatrix`:** `0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0.35 0.35 0.35 0 0 0 0 0 1.05 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 50% 25%, #F0F0F044 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 50% 20%, #F0F0F022 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.22) saturate(1.14) brightness(0.94) sepia(0.03)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 25%, #F0F0F044 0%, transparent 68%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 20%, #F0F0F022 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışık yüzden 45° açıyla ve hafif üstten konumlandığında (Rembrandt/Loop), burnun gölgesi omurga kemiği gölgesiyle birleşir ve göz altında üçgensel ışık yaması oluşur.**
  - *Effect:* Klasik, sanatsal ve ciddi portre hissiyatı; izleyiciye zamanın ötesinde kalıcı bir estetik sunar.
  - *Parameter:* `Area Light X/Y rotasyonu 45°, Z yüksekliği +30°, Power 200 W`
- **Tek kaynaklı Split Lighting (9/3 saat) yüzün yarısını tam gölgeye bırakır; yüksek kontrastla zayıf veya kıvrımlı ciltlerde kusurları vurgular.**
  - *Effect:* Korku, gizem veya psikolojik gerilim yaratır; flatteri odaklı portrelerde tercih edilmemelidir.
  - *Parameter:* `Area Light X rotasyonu 90°, Power 300 W, Fill Light yok (negatif dolgu ile gölge koruma)`
- **Backlight/Rim (12 saat) arka plandan gelen ışık başın üst kenarını ayırır ve arka plana karşı ayrım sağlar; siyah kart ile kontrast artırılır.**
  - *Effect:* Ayrıcalıklı, ayırt edici ve sinematik bir ayrım hissiyatı; konu arka plandan koparılmış gibi görünür.
  - *Parameter:* `Rim Light arka planda, Power 400 W, boyut büyük softbox, Negative Fill kartı konu arkasında`
- **Clamshell (üst ana ışık + alt dolgu/reflektör) gölgeleri doldurarak kıvrımları gizler ve cildi daha yumuşak gösterir.**
  - *Effect:* Samimi, dost canlı ve flatteri odaklı bir portre hissiyatı; güzellik ve ticari fotoğrafçılık için idealdir.
  - *Parameter:* `Key Light üstten 30° açı, Fill Light altından 30° açı, Power oranı 2:1`

### Anti-Patterns to Avoid
- ⚠️ Split Lighting'de dolgu ışığı eklemek gölge karakterini bozar ve dramatiği söndürür.
- ⚠️ Butterfly Lighting'de ışığı çok yüksek bırakmak derin göz kuşları altında gözleri karartır ve catch light kaybına yol açar.
- ⚠️ Tüm ışık desenlerinde arka plan ışığı eksikliği konuyu arka plana çökertebilir; ayrım için en az bir rim/kicker ışığı gerekir.
- ⚠️ AgX rolloff olmadan yüksek kontrastlı gölgelerde highlight kırpması ve gölge detayı kaybı olur.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
