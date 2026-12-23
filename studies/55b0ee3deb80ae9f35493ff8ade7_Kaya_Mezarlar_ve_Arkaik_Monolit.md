---
title: "Kaya Mezarları ve Arkaik Monolitler – Altın Saat Chiaroscuro"
description: "Chiaroscuro & Noir study: Kaya Mezarları ve Arkaik Monolitler – Altın Saat Chiaroscuro — key/fill 8:1+ yüksek dramatik kontrast (chiaroscuro), Blender 4.x, UE5 Lumen & Remotion CSS/SVG lighting recipe."
source_id: "55b0ee3deb80ae9f35493ff8ade72fd5"
category: "chiaroscuro_noir"
media_type: "image"
analysis_mode: "STATIC_IMAGE"
tags: [chiaroscuro_noir, lighting, color-grading, blender, unreal-engine, remotion]
---

# Kaya Mezarları ve Arkaik Monolitler – Altın Saat Chiaroscuro

> **Category:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]] | **Media:** `image` | **Mode:** `STATIC_IMAGE` | **Key/Fill:** `8:1+ yüksek dramatik kontrast (chiaroscuro)`  
> **Related Categories:** [[04_Cinematic_Mood|Cinematic Mood]], [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]], [[06_Volumetric_Atmosphere_Fog|Volumetric Atmosphere & Fog]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, zamanın ağırlığını ve unutulmuş bir medeniyetin sessiz gizliliğini izleyicide canlandırır; gölgeler ve altın ışık arasında bir melankolik şahsiyet hissiyatı yaratır.
- **Emotional Keywords:** `melankoli`, `gizem`, `zamanın ağırlığı`, `sessiz şahsiyet`, `antiklik`
- **Tension & Warmth:** Derin gölgeler izleyiciyi sahnede tutar ve gerilim yaratırken, altın-amber ışık sıcak bir duygusal bağ kurar; bu ikili durum hem korku hem de hayranlık duygusu uyandırır.
- **Atmospheric Reference:** Sinematik bir macera filmi veya dark fantasy ortamında, kahramanın ilk kez keşfettiği gizli bir tapınak sahnesinin hissiyatına benzer.

## 2. Physical Lighting Setup
- **Key Light:** Sağ üstten gelen, yüksek açıda ve nispeten sert bir güneş ışığı; monolitlerin sağ kenarlarını vurgulayan, sol taraflarda keskin gölgeler yaratan bir ana ışık.
- **Fill & Negative Fill:** Gölgelerde çok az dolgu ışığı mevcut; negatif dolgu (shadow blocker) etkisiyle kaya parçaları arasındaki karanlık alanlar korumalı olarak koyu tutulmuştur.
- **Rim & Separation:** Monolitlerin sağ kenarlarında hafif bir kenar ışığı (rim) var; bu, kaya yüzeylerini arka plandan ayırarak derinlik hissi verir.
- **Practical Motivation:** Güneş ışığı bulutlar arasından sızan doğal bir motivasyon; gökteki ışınlar ve hafif bir gökyüzü parlaması bu ışığın kaynağını destekler.
- **Volumetrics & Atmosphere:** Gökteki bulut aralarından sızan ışınlar (crepuscular rays) ve hafif bir atmosferik sis; uzak dağların hafif dumanla kaplanması.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#B0B0D0` `#301010` `#503030` `#B07050` `#D09070`
- **Shadow Tint:** Koyu kırmızı-kahverengi (#301010) ve soğuk gri-mavi (#503030) karışımı | **Highlight Tint:** Altın-amber (#B07050, #D09070) ve hafif mavi-gri (#B0B0D0)
- **Harmony:** Analogous Warm (sıcak analog) – kahverengi, amber, koyu kırmızı tonları bir arada
- **Grading Notes:** S-curve kontrastı yüksek; gölgeler koyu ve yoğun, parlak alanlar altın tonunda yumuşak bir filmic rolloff ile sınırlandırılmış.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölgeler daha koyu ve yoğunlaştırılmış; negatif dolgu ile karanlık alanlar korumalı.
  - *Gamma (Midtones):* Orta tonlar sıcak amber-kahverengi tonuna kaydırılmış; detaylar korumalı ama gölgelerde derinlik artırılmış.
  - *Gain (Highlights):* Parlak alanlar altın-amber tonunda hafifçe artırılmış; monolitlerin kenarları vurgulanmış.
  - *Contrast / S-Curve:* Yüksek kontrastlı S-curve; gölgeler ve parlak alanlar arasında keskin geçişler.
  - *Saturation:* Sıcak tonlarda orta seviyede doygunluk artışı; soğuk tonlar (gölgeler) daha desaturated tutulmuş.
  - *Halation / Bloom:* Gökteki ışınlar ve monolit kenarlarında hafif bir bloom/halation efekti mevcut; ışık hüzmesi yumuşak.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Sun ışık kaynağı; Strength: 3.5, Size: 0.15, Spread: 15°, Blackbody: 4500K (sıcak güneş ışığı)
- **World & Volume:** World: Nishita Sky (gökyüzü), Principled Volume Density: 0.012, Anisotropy: 0.3 (hafif sis ve ışın etkisi)
- **Compositor:** Glare (Fog Glow), Lens Distortion (hafif), Color Balance (sıcak tonlara kaydırma), Vignette

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `9.0` lux | Source Angle `1.5°` | Temp `4500 K`
- **Exponential Height Fog:** Volumetric `True` | Density `0.015`
- **Post Process Volume:** EV100 `[-1.0, 2.0]` | Bloom `0.55` | Vignette `0.45`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(1.25) saturate(1.12) brightness(0.94) sepia(0.10)`
- **SVG `feColorMatrix`:** `0.95 0.05 0.02 0 0 0.05 0.90 0.05 0 0 0.02 0.05 0.85 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)`
- **Vignette:** `radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.62) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 48%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(1.25) saturate(1.12) brightness(0.94) sepia(0.10)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 20%, #FFAE4266 0%, transparent 70%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #FFAE4240 0%, transparent 48%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 55%, rgba(8,10,16,0.62) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Yüksek açıdan gelen sert ana ışık + negatif dolgu = derin gölgeler ve dramatik kontrast**
  - *Effect:* İzleyiciyi sahnede tutar, gizem ve zamanın ağırlığını hissettirir
  - *Parameter:* `Sun Strength 3.5, Size 0.15, Spread 15°`
- **Altın-amber vurgular + koyu kırmızı-kahverengi gölgeler = sıcak ama melankolik atmosfer**
  - *Effect:* Sıcaklık ve duygusal bağ; melankolik şahsiyet hissiyatı
  - *Parameter:* `Blackbody 4500K, Color Balance sıcak kaydırma`
- **Gökteki ışınlar + hafif volumetrik sis = derinlik ve kutsal/antik his**
  - *Effect:* Hayranlık ve gizem duygusu; sahnede bir kutsal mekan hissi
  - *Parameter:* `Principled Volume Density 0.012, Anisotropy 0.3`

### Anti-Patterns to Avoid
- ⚠️ Gölgeleri aşırı açıklaştırmak (fill ışığı fazla kullanmak) – bu chiaroscuro etkisini ve dramatiği bozar.
- ⚠️ Soğuk mavi tonların baskın olması – sıcak amber-kahverengi paleti bozulur ve melankolik his kaybolur.
- ⚠️ Monolit kenarlarında aşırı keskin parlaklıklar – ışık hüzmesi (bloom/halation) yumuşak olmalı, aşırtılamamalı.

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
