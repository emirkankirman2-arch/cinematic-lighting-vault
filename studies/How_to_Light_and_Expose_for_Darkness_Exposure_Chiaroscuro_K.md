---
title: "Darkness Exposure: Chiaroscuro Key-Light Study"
description: "Chiaroscuro & Noir study: Darkness Exposure: Chiaroscuro Key-Light Study — key/fill 8:1+ yüksek dramatik kontrast, Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "How_to_Light_and_Expose_for_Darkness_AVGx-LCvSFE"
category: "chiaroscuro_noir"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [chiaroscuro_noir, lighting, color-grading, blender, unreal-engine, remotion]
---

# Darkness Exposure: Chiaroscuro Key-Light Study

> **Category:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1+ yüksek dramatik kontrast`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, izleyiciyi koyu gölgelerle sarmalayarak yalnızca ana ışığın düşündüğü noktaya odaklanarak gizem, içe dönük gerilim ve dramatik bekleme hissiyatı yaratar.
- **Emotional Keywords:** `gizem`, `dramatik`, `içe dönük`, `gergin`, `sessiz`
- **Tension & Warmth:** Yüksek kontrastlı gölge ve dar parlak alan, izleyicide uyarı ve bekleme duygusu oluşturur; sıcaklık dengeli/notr olduğu için duygusal ısı yerine soğuk, net bir gölge hâkimiyeti vardır.
- **Atmospheric Reference:** Film noir ve modern koyu portre sinematografisine uygun; gölge odaklı kompozyizyon, karakterin yüzünün sadece bir kısmını göstererek psikolojik derinlik katar.

## 2. Physical Lighting Setup
- **Key Light:** Sağdan-üstten, kamera eksenine yaklaşık 45° açıyla gelen, küçük ve sert bir ana ışık; yüzün sağ yarısını açıkça vurgularken sol tarafı tam gölgeye bırakır.
- **Fill & Negative Fill:** Dolgu ışığı yoktur; negatif dolgu (shadow blocker) ile gölgeler koyu tutulur, kontrast 8:1+ seviyesinde tutulur.
- **Rim & Separation:** Arka kenarda hafif bir kenar ışığı (rim/kicker) algılanabilir; bu, subjekti arka plandan ayırır ve koyu ortamda siluet çizgisini korur.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı belirgin değil; ana ışık sahnedeki bir pencere veya lambadan gelen ışık gibi motive edilmiştir.
- **Volumetrics & Atmosphere:** Hacimsel sis yoğun değil; koyu ortamda toz veya duman etkisi minimumdur, ışık hüzmesi sadece ana ışığın kenarında hafifçe görünür.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#503030` `#505050` `#303010`
- **Shadow Tint:** Koyu notr / hafif siyah-kahverenli | **Highlight Tint:** Hafif sıcak notr ton
- **Harmony:** Monokromatik koyu tonlar, notr-balanslı
- **Grading Notes:** S-curve kontrast artırılmış, gölgeler derinleştirilmiş, parlak alanlar kısıtlanmış; doygunluk hafifçe düşürülmüş, filmic rolloff uygulanmış görünür.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler (Lift) değişimsiz kalmış, %0 luma delta; koyu tonlar korumaya alınmış.
  - *Gamma (Midtones):* Orta tonlar (Gamma) değişimsiz kalmış, %0 luma delta; orta ton detayı sabit tutulmuş.
  - *Gain (Highlights):* Parlak alanlar (Gain) %51 artmış; highlight detayı canlandırılmış ancak hala sınırlı kalmış.
  - *Contrast / S-Curve:* Kontrast aralığı %69 artmış; S-curve sertleştirilmiş, gölge-parlak ayrımı güçlendirilmiş.
  - *Saturation:* Doygunluk %7.6 azalmış; renkler daha mat ve sinematik bir görünüm kazanmış.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) minimum; parlak alanlarda geniş bir bloom yoktur.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast`
- **Key Light Nodes:** Area Light, Power 150W, Boyut 0.6m, Spread 45°, Renk Sıcaklığı 5600K (Blackbody)
- **World & Volume:** World: Nishita Sky (gece/kararan), Strength 0.15; Principled Volume Density 0.002, Anisotropy 0.3
- **Compositor:** Glare (Fog Glow) threshold 0.8, Lens Distortion k1 -0.05, Color Balance (Lift #101010, Gamma #303030, Gain #505050)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `6.2` lux | Source Angle `0.65°` | Temp `4200 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.015`
- **Post Process Volume:** EV100 `[-2.0, 1.5]` | Bloom `0.45` | Vignette `0.65`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.69) saturate(0.924) brightness(0.92) sepia(0.04)`
- **SVG `feColorMatrix`:** `0.98 0 0 0 0 0 0.98 0 0 0 0 0 0.98 0 0 0 0 0 1 0`
- **Directional Light Overlay (`overlay`):** `radial-gradient(circle at 75% 20%, #50303044 0%, transparent 68%)`
- **Vignette:** `radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.72) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 22%, #50303033 0%, transparent 40%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.69) saturate(0.924) brightness(0.92) sepia(0.04)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #50303044 0%, transparent 68%)", mixBlendMode: "overlay", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 22%, #50303033 0%, transparent 40%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 48%, rgba(16,16,16,0.72) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığı kamera eksenine 45° açıyla, küçük ve sert bir kaynakla yerleştir → yüzün sadece bir yarısı aydınlanır, diğer taraf tam gölgeye düşer.**
  - *Effect:* İzleyici gizem ve psikolojik gerilim hissetir; subjeyin iç dünyası sorgulanır.
  - *Parameter:* `Area Light position (X: 2.5, Y: -2.5, Z: 2.0), Size 0.6m, Power 150W`
- **Dolgu ışığı kullanma; negatif dolgu ile gölgeleri koyu tut → kontrast 8:1+ seviyesine çıkar.**
  - *Effect:* Yüksek kontrast, dramatik ve koyu bir atmosfer yaratır; izleyici odaklanmaya zorlanır.
  - *Parameter:* `Fill Light: Disable; Shadow Blocker/Flag objesi ışığın karşısına konur`
- **Arka kenarda hafif rim ışık ekle → subje arka plandan ayrılır, siluet çizgisi korunur.**
  - *Effect:* Derinlik hissi artar; koyu ortamda subje kaybolmaz, izleyiciye net bir odak noktası sunulur.
  - *Parameter:* `Rim Light: Area Light, Power 60W, arka-üstten 150° açı, Renk #505050`
- **Sıcaklığı notr-balanslı tut, hafif soğuk kayma uygula → koyu gölgelerde duygusal ısı yerine soğuk bir gölge hâkimiyeti olur.**
  - *Effect:* İzleyici sessiz, içe dönük ve biraz soğuk bir duygusal ortam algılar.
  - *Parameter:* `Color Balance node: Lift #101010, Gamma #303030, Gain #505050, Offset -0.02 Blue`

### Anti-Patterns to Avoid
- ⚠️ Gölgelere fazla dolgu ışığı eklemek (kontrastı bozar, koyu atmosferi yıkar)
- ⚠️ Parlak alanları aşırı canlandırmak (highlight clipping, filmic rolloff kaybolur)
- ⚠️ Doygunluğu artırmak (sinematik mat görünüm bozulur, video gibi görünür)
- ⚠️ Hacimsel sis yoğunluğunu artırmak (karanlık sahnede ışık hüzmesi gölge detayını ezebilir)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
