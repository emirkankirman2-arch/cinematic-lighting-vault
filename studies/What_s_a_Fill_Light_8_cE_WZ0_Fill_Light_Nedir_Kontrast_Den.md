---
title: "Fill Light Nedir? – Kontrast Dengesi ve Yüz Işıklandırma"
description: "Portrait Key / Fill / Rim study: Fill Light Nedir? – Kontrast Dengesi ve Yüz Işıklandırma — key/fill 8:1'den düşük, yaklaşık 2:1 veya 3:1 oranında dengeli bir yüz ışıklandırma oranı hedeflenir., Blender 4.x, UE5 Lumen & "
source_id: "What_s_a_Fill_Light_8_cE_WZ0-g8"
category: "portrait_key_fill_rim"
media_type: "video"
analysis_mode: "SPOKEN_PLUS_VISUAL"
tags: [portrait_key_fill_rim, lighting, color-grading, blender, unreal-engine, remotion]
---

# Fill Light Nedir? – Kontrast Dengesi ve Yüz Işıklandırma

> **Category:** [[07_Portrait_Key_Fill_Rim|Portrait Key / Fill / Rim]] | **Media:** `video` | **Mode:** `SPOKEN_PLUS_VISUAL` | **Key/Fill:** `8:1'den düşük, yaklaşık 2:1 veya 3:1 oranında dengeli bir yüz ışıklandırma oranı hedeflenir.`  
> **Related Categories:** [[02_Chiaroscuro_Noir|Chiaroscuro & Noir]], [[04_Cinematic_Mood|Cinematic Mood]], [[01_Color_Grading_Lookdev|Color Grading & Look-Dev]]

## 1. Mood & Visual Psychology
- **Primary Feel:** Sahne, ana ışığın gölgelerini yumuşatarak izleyiciye güven ve netlik hissi verir; aşırı dramatik gölgelerin önüne geçerek samimi ve erişilebilir bir ton oluşturur.
- **Emotional Keywords:** `netlik`, `güven`, `samimiyet`, `dengelilik`, `yumuşaklık`
- **Tension & Warmth:** Gölgeler tamamen silinmez, ancak yumuşatıldığı için izleyici yüksek gerilim yerine rahatlama ve odaklanma hissine kapılır; altın-sarı sıcaklık ise ısı ve dostça bir atmosfer katar.
- **Atmospheric Reference:** Klasik Hollywood üç-nokta ışıklandırma mantığıyla ilişkilidir; yüzlerdeki gölge/ışık dengesi, karakterin duygusal durumunu gizlemek yerine açıkça sunmayı hedefler.

## 2. Physical Lighting Setup
- **Key Light:** Sahne sağdan-üstten gelen, nispeten sert bir ana ışıkla başlar; yüzün bir tarafını vurgularken diğer tarafı derin gölgeye bırakır.
- **Fill & Negative Fill:** Ana ışığın karşısından, daha düşük güclü ve geniş bir kaynakla dolgu ışığı eklenir; gölgelerin detaylarını korurken kontrast oranını düşürür. Negatif dolgu (shadow blocker) burada öne çıkmayan bir rol oynar.
- **Rim & Separation:** Konu ile arka plan arasındaki ayrımı artırmak için hafif bir kenar/arka ışığı kullanılabilir; bu, özellikle sarı arka plan üzerindeki nesnelerin kenarlarını ayırır.
- **Practical Motivation:** Sahne içindeki görünür ışık kaynağı olarak büyük pencereli veya stüdyo ışığı seti görünür; fill light ise genellikle bu motivasyonu destekleyen, ama daha geniş ve yumuşak bir ikincil kaynaktır.
- **Volumetrics & Atmosphere:** Yoğun hacimsel sis veya toz yoktur; temiz, kontrollü stüdyo ortamında ışık hüzmesi minimumda tutulur.

## 3. Color Profile & Before → After Grade
- **Dominant Palette:** `#D0D010` `#101010` `#F0D050` `#303030` `#909090`
- **Shadow Tint:** Koyu altın-sarı / krem tonlu gölge eğilimi | **Highlight Tint:** Sarımsı beyaz / parlak altın parlaklığı
- **Harmony:** Monochromatic Warm (altın-sarı tonlar üzerinden tek renk uyumu)
- **Grading Notes:** Orta tonlar 12% yükseltilmiş, parlaklar -34% kısılmış; S-curve kontrast yumuşatılmış, doygunluk %22.9 artırılmış ve sıcaklık +54.5 RB delta ile altın-amber kayması uygulanmıştır.
- **Before → After Active:** `True`
  - *Lift (Shadows):* Gölge parlaklığı değişimsiz (0% delta), gölge detayı korunmuştur.
  - *Gamma (Midtones):* Orta tonlar %12 açıkça yükseltilmiş, yüz detayları daha görünür hale getirilmiştir.
  - *Gain (Highlights):* Parlak alanlar %34 kısılmış, aşırı parlaklıklar kontrol altına alınmıştır.
  - *Contrast / S-Curve:* Kontrast aralığı %32 daralmıştır; S-curve daha yumuşak, filmic rolloff uygulanmıştır.
  - *Saturation:* Doygunluk %22.9 artırılmış, renkler daha canlı ancak doğal görünmektedir.
  - *Halation / Bloom:* Highlight kenar parlaması (halation/bloom) hafifçe azaltılmış, temiz bir görünüm elde edilmiştir.

## 4. Engine Implementation Recipes

### Blender 4.x (`Blender 4.x Cycles (AgX)`)
- **Color Management:** `AgX - Medium High Contrast / Punchy`
- **Key Light Nodes:** Softbox Area Light, Power 220W, Size 2.4m, Spread 55°, Blackbody 3400K + Negative Fill Plane
- **World & Volume:** World: Nishita Sky, Sun Elevation 35°, Sun Rotation 140°; Volume: Principled Volume Density 0.001, Anisotropy 0.0
- **Compositor:** Glare (Fog Glow, Size 8, Threshold 0.8), Lens Distortion (Dispersion 0.01), Color Balance (Gain: #F0D050, Offset: #101010)

### Unreal Engine 5 (Lumen)
- **Directional Light:** Intensity `7.5` lux | Source Angle `4.0°` | Temp `4300 K`
- **Sky Light:** Intensity `-` | Real-Time Capture `True`
- **Exponential Height Fog:** Volumetric `True` | Density `0.008`
- **Post Process Volume:** EV100 `[-0.8, 1.6]` | Bloom `0.38` | Vignette `0.46`
- **Lumen CVars:** `r.Lumen.DiffuseIndirect.Allow 1` | `r.Lumen.Reflections.Allow 1` | `r.VolumetricFog.GridPixelSize 8`

### Remotion / Web CSS Look-Dev Recipe
- **CSS Filter:** `contrast(0.92) saturate(1.23) brightness(1.06) sepia(0.10)`
- **SVG `feColorMatrix`:** `0.95 0.02 0.01 0 0 0.02 0.96 0.01 0 0 0.01 0.02 0.94 0 0 0 0 0 1 0`
- **Directional Light Overlay (`screen`):** `radial-gradient(circle at 75% 22%, #F0D05066 0%, transparent 72%)`
- **Vignette:** `radial-gradient(circle at center, transparent 52%, rgba(16,16,16,0.45) 100%)`
- **Bloom / Halation:** `radial-gradient(circle at 72% 24%, #F0D05040 0%, transparent 45%)`

```tsx
<AbsoluteFill style={{ filter: "contrast(0.92) saturate(1.23) brightness(1.06) sepia(0.10)" }}>
  <Img src={src} style={{ width: "100%", height: "100%", objectFit: "cover" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 75% 22%, #F0D05066 0%, transparent 72%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at 72% 24%, #F0D05040 0%, transparent 45%)", mixBlendMode: "screen", pointerEvents: "none" }} />
  <AbsoluteFill style={{ background: "radial-gradient(circle at center, transparent 52%, rgba(16,16,16,0.45) 100%)", pointerEvents: "none" }} />
</AbsoluteFill>
```

## 5. Lighting Rules & Anti-Patterns
- **Ana ışığın karşısından düşük güçte, geniş bir dolgu ışığı eklendiğinde yüz gölgeleri yumuşar ve kontrast oranı düşer.**
  - *Effect:* İzleyici aşırı dramatiklik yerine netlik ve samimiyet hisseder.
  - *Parameter:* `Fill Light Power / Size / Radius (Area Light)`
- **Gölge parlaklığını sabit tutup orta tonları yükseltmek, gölge detayını korurken okunabilirliği artırır.**
  - *Effect:* Sahne daha erişilebilir ve rahat bir atmosfer kazanır.
  - *Parameter:* `Gamma / Lift (Color Balance node)`
- **Parlak alanları kısarak S-curve'yi yumuşatmak, highlight kırpmasını önler ve filmic rolloff sağlar.**
  - *Effect:* Görüntü daha sinematik ve doğal bir ton elde eder.
  - *Parameter:* `Gain / Contrast (Film RGB veya AgX curve)`

### Anti-Patterns to Avoid
- ⚠️ Dolgu ışığını ana ışığın aynı yönünden koymak (gölge yönü çakışması ve düz görünüm)
- ⚠️ Fill light gücünü key light'e eşitlemek (tüm gölgelerin silinmesi, derinlik kaybı)
- ⚠️ Sıcaklık bias'ını aşırı arttırmak (cilt tonlarının doğallığını yitirmesi, sarımsı maske etkisi)

---
> **Get all 2,354 verified lighting & grading studies (`CSV`, `Blender 4.x / UE5 / Remotion presets`, `8 AI Bundles`, `Zero-Key MCP`):** [https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)
