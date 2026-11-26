<div align="center">

# MorphHomeX

**Soft shadows, rounded surfaces and a tactile 3D feel for your Home Assistant dashboards.**

[![Release](https://img.shields.io/github/v/release/robex2005/MorphHomeX?style=for-the-badge&color=6c7ae0)](https://github.com/robex2005/MorphHomeX/releases)
[![Marketplace](https://img.shields.io/badge/Marketplace-default-41BDF5?style=for-the-badge)](https://my.home-assistant.io/redirect/hacs_repository/?owner=robex2005&repository=MorphHomeX&category=theme)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2023.9%2B-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)
[![License](https://img.shields.io/github/license/robex2005/MorphHomeX?style=for-the-badge&color=4ad295)](LICENSE)
[![Stars](https://img.shields.io/github/stars/robex2005/MorphHomeX?style=for-the-badge&color=ffce5c)](https://github.com/robex2005/MorphHomeX/stargazers)

<br>

<img src="screenshots/MorphHomeX%20Light.png" alt="MorphHomeX Light" width="49%"> <img src="screenshots/MorphHomeX%20Dark.png" alt="MorphHomeX Dark" width="49%">

<sub>12 variants · raised &amp; inset styles · light and five dark palettes</sub>

</div>

---

## ✨ Highlights

- 🫧 **Neumorphic design** – cards, buttons and toggles look gently extruded from the background
- 🔁 **Two styles** – *Raised* (classic soft UI) or *Inset* (elements pressed into the surface)
- 🎨 **Six palettes per style** – one light and five dark themes, each with its own accent colour
- 🧩 **Works across the UI** – dashboards, sidebar, header, dialogs, inputs and sliders
- ⚡ **Drop-in** – install from the Marketplace, pick a theme, done

## 🖼️ Screenshots

<table>
  <tr>
    <th width="50%">Raised</th>
    <th width="50%">Inset</th>
  </tr>
  <tr>
    <td><img src="screenshots/MorphHomeX%20Light.png" alt="Light raised"></td>
    <td><img src="screenshots/MorphHomeX%20Light%20Inset.png" alt="Light inset"></td>
  </tr>
  <tr>
    <td><img src="screenshots/MorphHomeX%20Dark.png" alt="Dark raised"></td>
    <td><img src="screenshots/MorphHomeX%20Dark%20Inset.png" alt="Dark inset"></td>
  </tr>
</table>

## 🎨 Variants

Every palette comes in both styles. Add `-inset` to the theme name for the inset version.

| Palette | Raised | Inset | Background | Accent |
|---|---|---|---|---|
| **Light** | `morphhomex-light` | `morphhomex-light-inset` | ![](https://img.shields.io/badge/-%23f0f0f0-f0f0f0?style=flat-square) | ![](https://img.shields.io/badge/-indigo-6c7ae0?style=flat-square) |
| **Dark** | `morphhomex-dark` | `morphhomex-dark-inset` | ![](https://img.shields.io/badge/-%231e2128-1e2128?style=flat-square) | ![](https://img.shields.io/badge/-teal-5de0d8?style=flat-square) |
| **Dark Taupe** | `morphhomex-dark-taupe` | `morphhomex-dark-taupe-inset` | ![](https://img.shields.io/badge/-%2326211e-26211e?style=flat-square) | ![](https://img.shields.io/badge/-copper-c8885a?style=flat-square) |
| **Dark Graphite** | `morphhomex-dark-graphite` | `morphhomex-dark-graphite-inset` | ![](https://img.shields.io/badge/-%23121212-121212?style=flat-square) | ![](https://img.shields.io/badge/-blue-5b9cf6?style=flat-square) |
| **Dark Ash** | `morphhomex-dark-ash` | `morphhomex-dark-ash-inset` | ![](https://img.shields.io/badge/-%231e1e1e-1e1e1e?style=flat-square) | ![](https://img.shields.io/badge/-blue-5b9cf6?style=flat-square) |
| **Dark Onyx** | `morphhomex-dark-onyx` | `morphhomex-dark-onyx-inset` | ![](https://img.shields.io/badge/-%230d0d0d-0d0d0d?style=flat-square) | ![](https://img.shields.io/badge/-orange-da7756?style=flat-square) |

## 📋 Requirements

| | |
|---|---|
| **Home Assistant** | 2023.9.0 or newer |
| **[card-mod](https://github.com/thomasloven/lovelace-card-mod)** | required – install it from the Marketplace first |

## 📦 Installation

### Marketplace (recommended)

MorphHomeX is in the default Marketplace catalog – no custom repository needed.

[![Open MorphHomeX in your Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=robex2005&repository=MorphHomeX&category=theme)

1. Click the button above, or open the **Marketplace** in Home Assistant and search for **MorphHomeX**.
2. Click **Download**.
3. Restart Home Assistant.

<details>
<summary><b>Manual installation</b></summary>

1. Download `themes/morphhomex.yaml` and `themes/morphhomex-inset.yaml` from this repository.
2. Copy both files into your Home Assistant `config/themes/` folder.
3. Restart Home Assistant.

</details>

## ⚙️ Configuration

Make sure themes are loaded and card-mod is registered in `configuration.yaml`:

```yaml
frontend:
  themes: !include_dir_merge_named themes
  extra_module_url:
    - /hacsfiles/lovelace-card-mod/card-mod.js
```

Then pick a theme:

- **For your user:** click your profile (bottom-left) → **Theme** → choose a MorphHomeX variant.
- **For one dashboard:** use the `frontend.set_theme` action, or set the theme in the dashboard/view settings.

> [!TIP]
> Not sure which one to choose? Start with `morphhomex-light` or `morphhomex-dark`, then try the `-inset` version of the same palette.

> [!NOTE]
> **Inset themes and the main Settings page**
>
> Inset variants don't apply to the main **Settings** page. It is part of Home Assistant's core UI and is rendered differently from dashboards, so card-mod can't reach it. Every other page – all dashboards and all Settings sub-pages – is themed correctly.

## ❓ Troubleshooting

<details>
<summary><b>The theme doesn't show up in the list</b></summary>

Check that `themes: !include_dir_merge_named themes` is under `frontend:` and that you restarted Home Assistant (or ran the `frontend.reload_themes` action).

</details>

<details>
<summary><b>Colours change but there are no soft shadows</b></summary>

card-mod is missing or not loaded. Install it from the Marketplace, make sure it is listed in `extra_module_url`, restart, and clear your browser cache.

</details>

<details>
<summary><b>The phone app still looks old</b></summary>

Pull down to refresh, or clear the app's frontend cache (**Settings → Companion app → Debugging → Reset frontend cache**).

</details>

## 🤝 Contributing

Found a card that doesn't look right, or have an idea for a new palette? [Open an issue](https://github.com/robex2005/MorphHomeX/issues) with a screenshot – pull requests are welcome too.

## 📄 License

[MIT](LICENSE) © robex2005
