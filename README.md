# Crisp

A variant of the [Minimal](https://minimal.guide) theme for Obsidian,
with a Velocity-style command palette and quick switcher, Codex-style
light/dark layout palettes, and Finder-style task bullets.

Crisp keeps Minimal's structure, settings, and color schemes, and layers
its own styling on top. It supports both light and dark mode and requires
Obsidian 1.13.0 or later (`minAppVersion` in `manifest.json`).

## Install

1. Copy `manifest.json` and `theme.css` into your vault at
   `.obsidian/themes/Crisp/`:

   ```text
   <vault>/.obsidian/themes/Crisp/theme.css
   <vault>/.obsidian/themes/Crisp/manifest.json
   ```

2. In Obsidian, open **Settings → Appearance** and select **Crisp** as
   your theme.

Installing the Style Settings plugin is recommended: Crisp ships
Minimal's `@settings` blocks, so its
options appear in the Style Settings panel.

## Customizations on top of Minimal

### Command palette & quick switcher

Panel design and animations adapted from the
[Velocity theme](https://github.com/Gonzalo-D-Sales/obsidian-velocity)
by Floodlight, restyled to use Minimal's own semantic color variables so
every Minimal color scheme keeps working:

- Scale-and-fade entrance animation (140ms) for the palette, the result
  list, and small popup modals (new file, rename, confirmations).
- 18px panel radius, 8px result-row radius, hairline divider under the
  input, and a result list capped at 10 visible rows.
- Quiet hover-style selection highlight on the active result.
- The circular clear (×) button is hidden on desktop.
- Desktop only (`body:not(.is-phone)`); respects Minimal's
  "Disable animations" setting.

Tune it via the `--vl-*` custom properties at the top of the section
(`--vl-palette-duration`, `--vl-palette-radius`, `--vl-suggestion-radius`,
`--vl-palette-divider`, …).

### Codex-style layout palettes

Fixed light/dark surface palettes applied after the Minimal color
schemes, giving a flat, neutral workspace:

|                | Dark       | Light      |
| -------------- | ---------- | ---------- |
| Main workspace | `#141414`  | `#fafafa`  |
| Sidebars       | `#1e1e1e`  | `#eff0f2`  |
| Borders        | `#343434`  | `#e0e0e0`  |
| Text (normal)  | `#e6e6e6`  | `#1a1a1a`  |

Sidebars, the editor, the tab strip, and the titlebar are matched to
these surfaces in both modes, and command palette / popup modals get
matching elevated surfaces (`#181818` dark, `#f5f5f6` light). To tweak,
edit the `--codex-bg-main` / `--codex-bg-sidebar` variables and the
hardcoded hex values in the `.theme-dark` / `.theme-light` blocks near
the end of `theme.css`.

### Finder-style task bullets

Obsidian's square checkboxes are replaced with small colored bullets
in reading view and live preview:

- **Red** (`#ff7b70`) — unchecked (`- [ ] task`)
- **Orange** (`#ffba29`) — in progress (`- [/] task`)
- **Green** (`#56fb6f`) — done (`- [x] task`)

## Inherited from Minimal

Everything else is Minimal, including:

- Style Settings integration (Minimal, Minimal Cards, and Minimal
  Advanced Settings panels) for colors, fonts, headings, tables,
  sidebars, ribbon, tabs, and more.
- Built-in color schemes: Atom, ayu, Catppuccin, Dracula, Eink,
  Everforest, Flexoki, Gruvbox, macOS, Nord, Notion, Rosé Pine,
  Solarized, and Things, each with light/dark variants.
- Cards and list-cards snippets, image grid, labeled navigation,
  colorful window frame / headings / active states, focus mode,
  table helper classes, custom checklist icons, and progress bar
  coloring.

Compatibility declared in the theme's `@plugins` block includes the
core plugins (backlink, command palette, daily notes, file explorer,
global search, graph, outline, page preview, publish, random note,
search, switcher, sync, tag pane, word count) and the community
plugins Dataview, Calendar, Charts, Git, Hider, Kanban, Metatable,
Minimal Theme Settings, Style Settings, and QuickAdd.

## Credits

- Based on **Minimal** by Steph Ango (@kepano),
  MIT License, Copyright 2020–2026 Steph Ango. See the header comments
  in `theme.css`.
- Command palette design adapted from the [Velocity](https://github.com/Gonzalo-D-Sales/obsidian-velocity) theme by Floodlight (GPL-3.0).
- Bundled color scheme definitions remain under their respective
  authors' MIT licenses, as noted in `theme.css` (ayu, Catppuccin,
  Dracula, Everforest, Flexoki, Gruvbox, Nord, Rosé Pine, Solarized).
- Crisp: Nils Lindner.

## License

This repository is licensed under the [GNU General Public License v3.0](LICENSE)
because it incorporates CSS adapted from Velocity (GPL-3.0). The underlying
Minimal theme and bundled color schemes retain their original MIT license
notices in `theme.css`.
