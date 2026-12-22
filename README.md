# Crisp

![Crisp theme preview](screenshot.png)

Crisp gives Obsidian a quiet, flat workspace designed to stay out of your way. Dark mode pairs a deep graphite editor with charcoal sidebars; light mode mirrors it with an off-white editor and cool-grey sidebars.

Everyday overlays feel tighter and calmer: the command palette, quick switcher, and small popup dialogs share rounded corners, a subtle outline, smooth motion, a capped 10-row list, and no distracting clear button on desktop. Standard checkboxes are replaced with small Finder-style dots—red for open, orange for in progress, green for done.

Built on top of [Minimal](https://minimal.guide), you still get its layout features, Style Settings controls, and support for popular plugins like Dataview, Kanban, Calendar, and Obsidian Git. (Crisp sets its own neutral workspace colors, so those stay consistent unless you tweak them.)

## What you get

### Balanced light & dark surfaces

Flat, neutral palettes across the editor, sidebars, tab strip, titlebar, and elevated popups:

| Surface | Dark | Light |
| --- | --- | --- |
| Main workspace | `#141414` | `#fafafa` |
| Sidebars | `#1e1e1e` | `#eff0f2` |
| Palettes & dialogs | `#181818` | `#f5f5f6` |
| Borders | `#343434` | `#e0e0e0` |
| Text | `#e6e6e6` | `#1a1a1a` |

### Calmer command palette, quick switcher & dialogs

* Rounded panels (`18px`) and rows (`8px`) with a subtle outline and hairline divider.
* Smooth `140ms` entrance animation (automatically disabled when Minimal's **Disable animations** option is on).
* Result list capped at 10 visible rows so tall lists stay tidy.
* Quiet neutral highlight on the selected row instead of a bright accent bar.
* Clear (`×`) button hidden on desktop.

Desktop only (`body:not(.is-phone)`), leaving mobile dialogs untouched.

### Finder-style task dots

Standard square checkboxes are replaced in both Reading View and Live Preview:

* **Red** (`#ff7b70`) — unchecked (`- [ ] task`)
* **Orange** (`#ffba29`) — in progress (`- [/] task`)
* **Green** (`#56fb6f`) — done (`- [x] task`)

### Everything from Minimal

Crisp keeps Minimal's layout helpers, Style Settings panels (Minimal, Minimal Cards, and Minimal Advanced Settings), cards/image grids/labeled nav, and compatibility styling for core and community plugins including Dataview, Calendar, Charts, Git, Hider, Kanban, Metatable, Minimal Theme Settings, Style Settings, and QuickAdd.

## Install

### From Obsidian

1. Open **Settings → Appearance → Themes → Manage**.
2. Search for **Crisp**.
3. Click **Install and use**.

### Manual

1. Download `manifest.json` and `theme.css` from the latest release into `<vault>/.obsidian/themes/Crisp/`.
2. Open **Settings → Appearance** and select **Crisp**.

Requires Obsidian **1.13.0** or later.

## Customization

* Install the **Style Settings** plugin to adjust Minimal's typography, spacing, layout, and card options.
* To tweak Crisp's palette colors or overlay styling directly, adjust the `--codex-bg-main` / `--codex-bg-sidebar` and `--vl-*` variables near the end of `theme.css`.

## Credits

* **[Minimal](https://github.com/kepano/obsidian-minimal)** by Steph Ango (@kepano) — MIT License.
* **[Velocity](https://github.com/Gonzalo-D-Sales/obsidian-velocity)** by Floodlight — GPL-3.0 (command palette and quick switcher design and animations).
* Bundled color scheme definitions remain under their respective MIT licenses (see [NOTICE](NOTICE)).
* **Crisp** by Nils Lindner.

## License

This repository is licensed under the [GNU General Public License v3.0](LICENSE) because it incorporates CSS adapted from Velocity (GPL-3.0). Full third-party notices and the MIT License text for Minimal and bundled color schemes are included in [NOTICE](NOTICE).
