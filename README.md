# Cinematic Lighting, Color Grading & Mood Vault — AI-Ready Visual Library

> **Verified Cinematography, Color Grading & 3D Lighting Studies for Blender 4.x, Unreal Engine 5 Lumen & Remotion/Web CSS**  
> **Verified Scale:** **`2,354` verified studies** (`2,082` videos + `272` static references; `58` non-lighting noise filtered out)  
> **Before → After Grades:** `1,986` • **Engine Coverage:** `2,354` Blender 4.x + `2,354` UE5 Lumen + `2,354` Remotion CSS/SVG

[![Built with Quartz 4](https://img.shields.io/badge/Built%20with-Quartz%204-7c3aed)](https://quartz.jzhao.xyz/)
[![Blender 4.x AgX](https://img.shields.io/badge/Blender%204.x-Cycles%20%2F%20AgX-f59e0b)](https://emirkankirman2-arch.github.io/cinematic-lighting-vault/)
[![Unreal Engine 5](https://img.shields.io/badge/Unreal%20Engine%205-Lumen%20%2F%20Fog-0ea5e9)](https://emirkankirman2-arch.github.io/cinematic-lighting-vault/)
[![Support on Itch.io](https://img.shields.io/badge/Support-Itch.io%20Supporter%20Pack-fa5c5c)](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)

---

## Purpose & Pipeline Overview

**Cinematic Lighting & Mood Vault** converts cinematography breakdowns, color-grading transformations, Blender 4.x lighting setups, and visual references into deterministic parameters across **8 lighting categories** — pairing **mood psychology** with **physical key/fill ratios**, **Lift/Gamma/Gain deltas**, **HEX palettes**, and ready-to-apply **Blender 4.x**, **Unreal Engine 5 Lumen**, and **Remotion CSS/SVG/JSX** recipes.

```mermaid
flowchart LR
    S["Lighting Video / Image (1 of 2,354)"] --> P["Mood Psychology & Key/Fill Analysis"]
    P --> G["Before → After Lift / Gamma / Gain Delta"]
    G --> B["Blender 4.x Cycles / AgX Recipe"]
    G --> U["Unreal Engine 5 Lumen & Fog Recipe"]
    G --> R["Remotion CSS Filter / SVG Matrix / JSX Overlay"]
    B & U & R --> K["8-Category Lighting Graph (2,354 total / 120 public showcase)"]
```

### Real Study Output Example (`cinematic_mood` / `STATIC_IMAGE`)
- **Primary Feel:** High-tension crimson-gold sunlight vs cool blue river bounce — mystery & solitude.
- **Physical Setup:** `8:1` dramatic key/fill ratio, negative fill rocks left, warm rim right.
- **Blender 4.x:** `Cycles (AgX - Medium High Contrast)`, `Sun 5.0 / 3200K`, `Principled Volume Density 0.02`.
- **UE5 Lumen:** `DirectionalLight 9.0 lux / 4800K`, `VolumetricFog 0.018`, `Bloom 0.52`, `Vignette 0.4`.
- **Remotion CSS:** `contrast(1.25) saturate(1.2) brightness(0.92) sepia(0.12)` + radial glow overlay.

---

## AI & LLM Discoverability (`llms.txt` + `discover.json` + MCP)

- **GitHub Pages Web Vault:** `https://emirkankirman2-arch.github.io/cinematic-lighting-vault/`
- **AI Entry Index (`llms.txt`):** `https://emirkankirman2-arch.github.io/cinematic-lighting-vault/llms.txt` ([Raw GitHub Fallback](https://raw.githubusercontent.com/emirkankirman2-arch/cinematic-lighting-vault/main/llms.txt))
- **Full Plain-Text Showcase (`llms-full.txt`):** `https://emirkankirman2-arch.github.io/cinematic-lighting-vault/llms-full.txt` ([Raw Fallback](https://raw.githubusercontent.com/emirkankirman2-arch/cinematic-lighting-vault/main/llms-full.txt))
- **Machine-Readable JSON Index (`discover.json`):** `https://emirkankirman2-arch.github.io/cinematic-lighting-vault/discover.json` ([Raw Fallback](https://raw.githubusercontent.com/emirkankirman2-arch/cinematic-lighting-vault/main/discover.json))

### MCP Integration (`lighting_vault_mcp.py` in Supporter Pack)
Run the zero-API-key MCP server with Cursor or Claude Desktop:
- `search_lighting(query, limit)` — find studies by mood, color, film feel, or technique
- `get_category_studies(category_name, limit)` — list studies in any of the 8 lighting categories
- `get_engine_recipe(query, engine)` — fetch Blender 4.x, UE5 Lumen, or Remotion CSS recipes
- `get_color_palette(query)` — retrieve measured dominant HEX palettes & grading notes

---

## 💎 Supporter Pack (All `2,354` Studies + Engine Presets + MCP)

- **[Download & Support on Itch.io ($0 or Donate)](https://emirkankirman2353.itch.io/cinematic-lighting-mood-vault)**
- **[GitHub Repository](https://github.com/emirkankirman2-arch/cinematic-lighting-vault)**
- **[Interactive Web Vault (GitHub Pages)](https://emirkankirman2-arch.github.io/cinematic-lighting-vault/)**
- **Sister Vaults:** [Game Mechanics & Systems Vault V3](https://emirkankirman2-arch.github.io/gamedev-mechanics-vault/) (`91,531` KUs) • [ARGON Web & App Design Vault](https://emirkankirman2-arch.github.io/web-app-design-vault/) (`1,740` UI components)

---

## 🇹🇷 Türkçe Özet (`2,354` Doğrulanmış Işık & Hissiyat Çalışması)
**`2,082` video + `272` görsel** analizinden elde edilen **`2,354` doğrulanmış ışıklandırma ve renk çalışması** (`1,986` öncesi→sonrası color-grading dönüşümü). Her kayıt; duygusal hissiyat, fiziksel ışık kurulumu, HEX renk paleti ve doğrudan uygulanabilir **Blender 4.x (Cycles/AgX)**, **Unreal Engine 5 (Lumen/Fog)** ve **Remotion (CSS/SVG/JSX)** reçetesi içerir. Supporter Pack içinde tüm CSV katalog, Remotion CSS presetleri, 8 yapay zeka sürükle-bırak paketi, Obsidian Vault ve API anahtarsız MCP sunucusu bulunur.
