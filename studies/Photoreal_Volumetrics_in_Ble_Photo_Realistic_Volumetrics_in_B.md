---
title: "Photo-Realistic Volumetrics in Blender: Mountain Fog & Atmosphere"
description: "Volumetric Atmosphere & Fog study: Photo-Realistic Volumetrics in Blender: Mountain Fog & Atmosphere — key/fill 8:1 veya daha yüksek (yüksek dramatik kontrast, chiaroscuro tarzı)., Blender 4.x, UE5 Lumen & Remotion CSS/S"
source_id: "Photoreal_Volumetrics_in_Blender_0xZby2ObL6o"
category: "volumetric_atmosphere_fog"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [volumetric_atmosphere_fog, lighting, color-grading, blender, unreal-engine, remotion]
---

# Photo-Realistic Volumetrics in Blender: Mountain Fog & Atmosphere

> **Category:** [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1 veya daha yüksek (yüksek dramatik kontrast, chiaroscuro tarzı).`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[03_Blender_3D_Lighting|Blender 3D Lighting]], [[08_Neon_Cyberpunk_Practical|Neon & Cyberpunk Practical]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, geniş dağ manzarasında tek bir insan siluetiyle izleyiciyi yalnızlık, merak ve doğanın büyüklüğü karşısında küçük hissettiren bir sessiz şaşkınlık yaratır.
- **Emotional Keywords:** `yalnızlık`, `merak`, `doğanın büyüklüğü`, `sessizlik`, `gizem`
- **Tension & Warmth:** Yüksek kontrastlı gölgeler ve neutral sıcaklık, izleyiciyi rahatlatmak yerine biraz gerilimli ve gözlemci pozisyonunda tutar; ışığın azlığı ise içe dönük bir huzur hissiyatı verir.
- **Atmospheric Reference:** Sinematik bir dağ macerası veya doğa belgeseli atmosferi; minimalist kompozyksiyon ve volümetrik sis, izleyiciyi sahnenin içine çeker.

## 2. Physical Lighting Setup
- **Key Light:** Güneş ışığı, dağların üstünden gelen yumuşak ve geniş bir kaynak; sert gölgeler yerine hafif bir kenar ışığı (rim) oluşturur, renk sıcaklığı yaklaşık 5600K (gün ışığı).
- **Fill & Negative Fill:** Dolgu ışığı yoktur; negatif dolgu (shadow blocker) etkisi, dağların kendi gölgeleriyle sağlanır, bu da gölgeleri derinleştirir ve dramatiği artırır.
- **Rim & Separation:** Dağ tepeleri ve insan silueti etrafında ince bir kenar ışığı (rim/kicker) mevcuttur; bu, nesneleri karanlık arka planlardan ayırır ve üç boyutlu derinlik hissiyatı verir.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı yoktur; ışık tamamen HDRI ve volümetrik sis etkisiyle simüle edilmiştir.
- **Volumetrics & Atmosphere:** Atmosferik haze, ground fog ve VDB bulutları kullanılarak yoğun bir sis ortamı oluşturulmuştur; ışık hüzmesi (scatter) dağların aralıklı görünmesini sağlar.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#101010` `#303030` `#505050` `#707070` `#909090`
- **Shadow Tint:** Neutral siyah-koyu gri (#101010 - #303030), hafif mavi-gri eğilim. | **Highlight Tint:** Hafif gri-beyaz (#707070 - #909090), aşırı parlak olmayan, sisle yumuşatılmış beyaz.
- **Harmony:** Monokromatik gri tonlamalı (neutral), renk armonisi çok düşük, tonlar arasında geçişler yumuşaktır.
- **Grading Notes:** Ton eğrisi (S-curve) orta kontrastta, filmic rolloff uygulanmış; doygunluk düşük (-27.1%), renkler doğal ve susturulmuştur.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler (Lift) değişmiyor (shadow_luma_delta: 0.0), karanlık alanlar korundu.
  - *Gamma (Midtones):* Orta tonlar (Gamma) önemli ölçüde koyulaştı (-81.0%), sahne daha karanlık ve dramatik hale geldi.
  - *Gain (Highlights):* Parlak alanlar (Gain) büyük ölçüde koyulaştı (-106.0%), highlight'lar bastırıldı.
  - *Contrast / S-Curve:* Kontrast aralığı %56 azaldı, S-curve daha yumuşak ve sıkıştırılmış bir görünüm kazandı.
  - *Saturation:* Doygunluk %27.1 azaldı, renkler daha susturulmuş ve doğal görünüyor.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) azaltıldı, sis etkisiyle ışık hüzmesi kontrol altında tutuldu.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık kaynağı, Strength: 2.5, Size: 0.1 (serbest ışık), Color Temperature: 5600K (Blackbody), Spread: 0°
- **World & Volume:** World: Nishita Sky (basit HDRI), Principled Volume Density: 0.001, Emission: 0.001, Anisotropy: 0.0, Volume Step Rate: 0.5
- **Compositor:** Glare (Fog Glow), Lens Distortion (hafif), Color Balance (soğuk yönlü), Mix (Screen modunda hafif bloom)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `8.5` lux | Source Angle `2.2°` | Temp `4600 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.045`
- **Post Process Volume:** EV100 `[-1.2, 1.8]` | Bloom `0.85` | Vignette `0.63`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(0.92) saturate(0.73) brightness(0.78) sepia(0.02)`
- **SVG `feColorMatrix`:** `0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0.33 0.33 0.33 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 50% 30%, rgba(144,144,144,0.15) 0%, transparent 60%)`
- **Vignette:** `radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.65) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 50% 30%, rgba(144,144,144,0.08) 0%, transparent 35%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(0.92) saturate(0.73) brightness(0.78) sepia(0.02)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 30%, rgba(144,144,144,0.15) 0%, transparent 60%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 50% 30%, rgba(144,144,144,0.08) 0%, transparent 35%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 45%, rgba(16,16,16,0.65) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Volumetrik sis yoğunluğu çok yüksek olursa sahne kirlidir ve detay kaybolur; 0.001 gibi küçük density değerleriyle başlanmalı ve tek slider üzerinden kontrol edilmelidir.**
  - *Effect:* İzleyiciye hafif bir sisli, gizemli ve huzurlu his verir; aşırı yoğunluk ise klaustrofobi ve karışıklık yaratır.
  - *Parameter:* `Principled Volume Shader Density / Emission`
- **Ground fog için gradient node ile mapping ve color ramp kullanarak sisin yukarı doğru azalması sağlanmalıdır; basit kopyalama yerine yumuşak geçiş gerekir.**
  - *Effect:* Dağların tepelerinin sisin üstünde görünmesi, derinlik ve ölçek hissiyatını artırır; izleyiciyi sahnenin büyüklüğüne adapte eder.
  - *Parameter:* `Gradient Texture + Mapping + Color Ramp`
- **VDB bulutları için attribute node emission color'a bağlanmalıdır; aksi takdirde tüm bulut eşit şekilde aydınlanır ve gerçekçilik kaybolur.**
  - *Effect:* Doğal bulut gölgeleri ve ışık değişimleri, sahneyi canlı ve dinamik hissettirir; düz bir ışıklandırma ise sahneyi sıtma ve sahte kılar.
  - *Parameter:* `Attribute Node -> Emission Color (Principled Volume)`
- **EB (Eevee) kullanıyorsanız Render Settings'de 'Custom Range' işaretini kaldırın; aksi halde uzakdaki volumetrik nesneler render'da görünmez.**
  - *Effect:* Uzak nesnelerin görünür olması, sahnenin genişliği ve mesafe hissiyatını korur; görünmezlik ise izleyiciyi kısıtlı bir uzaya mahkûm eder.
  - *Parameter:* `Render Settings > Volume > Custom Range (unchecked)`

### Anti-Patterns to Avoid
- ⚠️ Procedural texturelerle peyzajı aşırı detaylandırmak; foto referans projection daha photorealist sonuç verir.
- ⚠️ Aşırı kamera hareketleri; statik veya yavaş kamera photorealizmi destekler.
- ⚠️ Volumetrik sis ile kötü bir sahneyi kurtarmaya çalışmak; volumetrikler iyi bir tabanı iyileştirir, kötüyü düzeltmez.
- ⚠️ Tüm bulutu eşit şekilde aydınlatmak (attribute node eksikliği); bu, bulutu plastik ve sahte görünür.
- ⚠️ Highlight'ları aşırı parlatmak; sisli ortamda parlak alanlar yumuşak ve kontrollü olmalıdır.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
