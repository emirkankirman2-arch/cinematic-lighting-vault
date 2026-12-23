---
title: "Portrait Key Light, Fill Light, Hair Light & Rim/Kicker Lighting Setup"
description: "Portrait Key / Fill / Rim study: Portrait Key Light, Fill Light, Hair Light & Rim/Kicker Lighting Setup — key/fill 2:1 (dolgu ışığı ana ışığın yarısı kadar yoğunlukta), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting "
source_id: "The_KEY_LIGHT_FILL_LIGHT_and_HAIR_LIGHT_and_Rim_Kicker_for_Portrait_Photogra_xdMVtnkMW74"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# Portrait Key Light, Fill Light, Hair Light & Rim/Kicker Lighting Setup

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `2:1 (dolgu ışığı ana ışığın yarısı kadar yoğunlukta)`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, ana ışığın gölge ve orta ton dengeyi kontrol ettiği, izleyiciye konu hakkında somut bir form ve derinlik bilgisi veren, profesyonel portre fotoğrafçılığı ortamını hissettirir.
- **Emotional Keywords:** `güven`, `derinlik`, `dramatik`, `profesyonellik`, `kontrol`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler (chiaroscuro) izleyicide ciddiyet ve odaklanma yaratır; nötr renk sıcaklığı ise sahnede duygusal aşırıya gitmeden netlik sağlar.
- **Atmospheric Reference:** Sinematik portre ışıklandırma diliyle ilişkilidir; ana ışığın gölge yapısıyla konunun yüz yapısını ve konturlarını izleyiciye aktarması, klasik Hollywood portre atmosferini çağrıştırır.

## 2. Physical Lighting Setup
- **Key Light:** Kamera-konu eksenine yaklaşık %45 açıda, konuya doğru %45 açıyla aşağıya doğru konumlandırılan, geniş ve yumuşak bir alan ışığı (softbox veya shoot-through umbrella). Ana ışık, konunun formu hakkında en fazla görsel bilgi sağlar.
- **Fill & Negative Fill:** Ana ışığın karşısındaki, konudan biraz aşağıda yer alan, ana ışığın yaklaşık yarısı kadar yoğunluğunda bir dolgu ışığı (fill light) veya reflektör. Gölgeleri tamamen kaldırmak yerine yumuşatmak için kullanılır; key-to-fill oranı genellikle 2:1 civarındadır.
- **Rim & Separation:** Konunun arkasından gelen kenar/arka ışığı (rim/kicker/hair light), konuyu arka planından ayırarak üç boyutlu derinlik hissi yaratır. Saç ve omuz konturlarında ince bir ışık çizgisi oluşturur.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı olarak softbox/umbrella ve arka plan ışığı standları; hair light ve rim light ise genellikle konunun arkasında gizli tutulan ışık kaynaklarıdır.
- **Volumetrics & Atmosphere:** Stüdyo ortamında hacimsel sis veya toz yoğunluğu düşüktür; ışık hüzmesi minimal olup, odak konunun yüz ve omuz konturlarına yöneliktir.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#505050` `#303030` `#301010` `#303050`
- **Shadow Tint:** Koyu charcoal / siyah tonlu gölgeler, hafif mavi-kırmızı karışım | **Highlight Tint:** Nötr beyaz-gri parlak alanlar, hafif sıcak tonlama
- **Harmony:** Monochromatic neutral / Complementary warm-cool (hafif)
- **Grading Notes:** Orta tonlarda %40, parlak alanlarda %52 koyulma; doygunluk %31.3 azaltılmış, sıcaklık %38.2 azaltılmış (soğuk/neytral kayma). S-curve kontrastı yüksek, filmic rolloff uygulanmış görünmektedir.
- **Before → After Active:** `True`
  - *Lift (Shadows):* -2.0 (gölgeler hafifçe koyulaştı)
  - *Gamma (Midtones):* -40.0 (orta tonlar belirgin şekilde koyulaştı)
  - *Gain (Highlights):* -52.0 (parlak alanlar önemli ölçüde koyulaştı)
  - *Contrast / S-Curve:* Yüksek kontrast, S-curve sertliği artırılmış, gölgeler ve beyaz tonlar daraltılmış
  - *Saturation:* -31.3 (doygunluk azaltılmış, daha mat/sinema görünümü)
  - *Halation / Bloom:* Belirgin bir halation/bloom artışı yok; parlak kenarlar kısıtlanmış

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area Light, Power 250W, Size 1.2m, Spread 45°, Color Temperature 5600K (Blackbody), Position 45° sağ/üst, 45° aşağı
- **World & Volume:** World: Nishita Sky (düşük güç), Principled Volume Density 0.001, Anisotropy 0.0 (minimal sis)
- **Compositor:** Glare (Fog Glow)Threshold 0.8, Lens Distortion kırpma, Color Balance (Lift: #101010, Gamma: #505050, Gain: #e0e0e0)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `5400 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.59`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.45) saturate(0.69) brightness(0.81) sepia(0.02)`
- **SVG `feColorMatrix`:** `0.75 0 0 0 0 0 0.75 0 0 0 0 0 0.75 0 0 0 0 0 1 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 45% 30%, rgba(255,240,220,0.12) 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 50% 25%, rgba(255,240,220,0.06) 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.45) saturate(0.69) brightness(0.81) sepia(0.02)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 45% 30%, rgba(255,240,220,0.12) 0%, transparent 68%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 25%, rgba(255,240,220,0.06) 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışık (key light) konu ile kamera eksenine %45 açıda ve %45 aşağı konumlandırıldığında, yüz konturları ve form en net şekilde ortaya çıkar.**
  - *Effect:* İzleyiciye konunun üç boyutlu yapısı ve dokusu hakkında somut bilgi verir; ciddiyet ve odaklanma hissi yaratır.
  - *Parameter:* `Area Light konumu ve Rotation (X: 45°, Z: 45°)`
- **Dolgu ışığı (fill light), ana ışığın karşısından ve biraz aşağıdan, ana ışığın yaklaşık %50 yoğunluğunda konumlandırılmalıdır.**
  - *Effect:* Gölgeler yumuşatılır, kontrast azalır ve portre daha flattering (hoş) görünür.
  - *Parameter:* `Fill Light Power: Key Light Power * 0.5, Position: karşı taraf, aşağı`
- **Kenar/arka ışığı (rim/kicker/hair light) konunun arkasından, yüksek açıyla konumlandırılarak arka plandan ayrım sağlanmalıdır.**
  - *Effect:* Derinlik hissi ve ayrım artar; konu arka plandan kopar, sinematik görünüm kazanır.
  - *Parameter:* `Rim Light: konunun arkasında, yüksek açılı Spot veya Area Light, Power: Key * 0.7`
- **Büyük ışık kaynağı (softbox/umbrella) konuya yakınlaştırıldığında ışık daha yumuşak ve gölge geçişleri daha yumuşak olur.**
  - *Effect:* Yumuşak gölge geçişleri, konu için daha flattering ve rahat bir portre görünümü yaratır.
  - *Parameter:* `Area Light Size: 1.0m - 2.0m arası, Distance: 1.5m - 2.5m`

### Anti-Patterns to Avoid
- ⚠️ Ana ışığın konuya çok yakın ve düz (frontal) konumlandırılması, gölgeyi ortadan kaldırıp portreyi düz ve cansız kılar.
- ⚠️ Dolgu ışığının ana ışığın yoğunluğuna eşit veya daha yüksek ayarlanması, tüm gölgeleri kaldırarak chiaroscuro derinliğini yok eder.
- ⚠️ Kenar ışığının eksik olması, konunun arka planla birleşmesine ve iki boyutlu görünmesine neden olur.
- ⚠️ Bare flash (düzsüz ışık) kullanımı, sert gölgeler ve flattering olmayan yüz konturları yaratır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
