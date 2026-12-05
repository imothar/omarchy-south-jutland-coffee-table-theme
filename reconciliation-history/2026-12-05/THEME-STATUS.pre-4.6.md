# South Jutland Coffee Table — Theme Status

## Environment

- **Omarchy:** 4.0.1-1
- **Live theme:** `~/.config/omarchy/themes/south-jutland-coffee-table`
- **Publication repository:** `~/Projects/omarchy-south-jutland-coffee-table-theme`
- **Public GitHub repository:** <https://github.com/imothar/omarchy-south-jutland-coffee-table-theme>
- **Active theme:** South Jutland Coffee Table (`south-jutland-coffee-table`)
- **Default wallpaper:** `backgrounds/0-south-jutland-coffee-table-main-winter.png`
- **Git branch:** `master`
- **Portable-theme authority:** this repository. The validating system links the eza component back to this working copy so its managed source cannot drift.

The default wallpaper is bundled with the theme. Applying the theme without preserving an existing selection chooses the numbered flagship first, and `omarchy theme bg next` can manually cycle the remaining nine.

## Current theme structure

Actual tracked publication tree:

```text
.
├── .gitattributes
├── .gitignore
├── LICENSE
├── PALETTE.md
├── README.md
├── backgrounds/
│   ├── 0-south-jutland-coffee-table-main-winter.png
│   ├── 1-south-jutland-coffee-table-winter-social.png
│   ├── 2-south-jutland-coffee-table-winter-evening.png
│   ├── 3-south-jutland-coffee-table-winter-fireplace.png
│   ├── 4-south-jutland-coffee-table-summer-garden.png
│   ├── 5-south-jutland-coffee-table-autumn.png
│   ├── 6-south-jutland-coffee-table-late-night-candlelight.png
│   ├── 8-south-jutland-coffee-table-spring.png
│   ├── 9-south-jutland-coffee-table-rainy-day-indoor.png
│   └── 10-south-jutland-coffee-table-christmas.png
├── colors.toml
├── eza/
│   └── theme.yml                       Warm eza palette and folder icons
├── icons.theme
├── preview.png
├── preview-unlock.png
├── reconciliation-history/             Source-only pre-reconciliation variants
├── shell.*.toml                        Ten portable Quattro shell section overrides
└── unlock.png
```

| File | Purpose | Currently customized? | Safe to modify? |
|---|---|---:|---|
| `.gitattributes` | Normalizes text line endings and marks image artwork as binary. | Yes | Yes; keep binary asset rules aligned with supported artwork formats. |
| `.gitignore` | Ignores local/editor artifacts in the publication repository. | Yes | Yes; keep it limited to non-theme artifacts. |
| `LICENSE` | MIT license for the configuration and documentation. | Yes | Yes, only if the intended licensing changes. |
| `PALETTE.md` | Human description of palette roles and inspiration. | Yes | Yes; update with palette changes. |
| `README.md` | Installation, usage, wallpaper, and publishing guidance. | Yes | Yes; update when user-facing behavior changes. |
| `backgrounds/` | Ten coordinated bundled wallpapers. Prefix `0-` gives the flagship first sort order. | Yes | Yes; preserve matching preview/documentation. |
| `colors.toml` | The 26-key semantic palette. Omarchy derives app/theme configuration from it when the theme is applied. | Yes | Yes; this is the main editing surface. |
| `eza/theme.yml` | eza long-listing colors and exact-name home-folder glyphs, derived from `colors.toml`. | Yes | Yes; validate against the installed eza schema and Nerd Font fallback. |
| `icons.theme` | GNOME icon-theme name: `Yaru-wartybrown`. | Yes | Yes, provided that icon theme is installed. |
| `preview.png` | Theme-picker/readme preview image. | Yes | Yes; replace when the visual identity or default wallpaper changes. |
| `unlock.png` | Transparent custom Plymouth unlock emblem. | Yes | Yes; retain transparency and a layout-compatible size. |
| `preview-unlock.png` | Omarchy-generated Plymouth unlock-screen preview. | Yes | Yes; regenerate with the official command after changing `unlock.png` or the palette. |
| `shell.*.toml` | Focused Quattro shell section overrides. | Yes | Yes; keep visual values coordinated with `colors.toml`. |
| `reconciliation-history/` | Source-only preservation of pre-live portable variants. | Yes | Preserve; it is not part of the installable theme. |

## What is currently customized

This is a complete, deliberately minimal theme. It currently changes:

- dark semantic palette, with espresso/chocolate surfaces and linen text;
- caramel accent (`#C98A52`), with berry/Danish red reserved for error/destructive emphasis;
- background, foreground, selection, muted, semantic, and bright semantic colors;
- derived terminal ANSI palette: `color0..15` resolves from the semantic colors;
- generated application colors (including terminal, shell, Hyprland, Btop, browser, editor, and other installed Omarchy template targets) when the theme is applied;
- an explicit eza theme with warm filename/metadata hierarchy and semantic icons for `Documents`, `Downloads`, `go`, `Music`, `Pictures`, `Projects`, `Videos`, `Wallpapers`, and `Work`;
- GNOME icon theme to `Yaru-wartybrown`;
- ten bundled, numbered Sønderjysk kaffebord wallpapers;
- a custom transparent Plymouth unlock emblem and generated unlock preview;
- `preview.png`, README, palette documentation, license, and repository hygiene.

There are no theme-specific terminal configs, keyboard-RGB settings, editor-extension descriptors, or Lua overrides in this project. `eza/theme.yml` is the sole application-specific override, and the ten `shell.*.toml` files are intentional portable Quattro shell overrides. Omarchy generates its other normal application configuration from `colors.toml`.

### Core colors

| Key | Value |
|---|---|
| `mode` | `dark` |
| `accent` | `#C98A52` |
| `selection` | `#513326` |
| `muted` | `#78645A` |

### Background hierarchy

| Key | Value |
|---|---|
| `background` | `#1A1210` |
| `dark_background` | `#140D0C` |
| `darker_background` | `#0E0908` |
| `lighter_background` | `#2C1D18` |

### Foreground hierarchy

| Key | Value |
|---|---|
| `foreground` | `#F2E7D5` |
| `dark_foreground` | `#8D7B6F` |
| `light_foreground` | `#D6C5B2` |
| `bright_foreground` | `#FFF7EA` |

### Semantic colors

| Key | Value |
|---|---|
| `red` | `#A53D3D` |
| `yellow` | `#D2A45F` |
| `orange` | `#C98A52` |
| `green` | `#7F8C6B` |
| `cyan` | `#8FA7A3` |
| `blue` | `#7F9298` |
| `magenta` | `#A96E73` |
| `brown` | `#6A3E2A` |

### Bright semantic colors

| Key | Value |
|---|---|
| `bright_red` | `#C6534D` |
| `bright_yellow` | `#E1B46D` |
| `bright_green` | `#9AAA7A` |
| `bright_cyan` | `#B0C2BD` |
| `bright_blue` | `#9FB1B5` |
| `bright_magenta` | `#C98B8E` |

## Current wallpapers

Current wallpaper count: **10**.

| Filename | Dimensions | File size | Format | Likely role/order | Selection behavior |
|---|---:|---:|---|---|---|
| `0-south-jutland-coffee-table-main-winter.png` | 1672 × 941 | 2,843,045 bytes (2.84 MB) | PNG, RGB | Flagship/default; `0-` sorts first | Default when the theme is applied without preserving an existing selection |
| `1-south-jutland-coffee-table-winter-social.png` | 1672 × 941 | 2,900,372 bytes (2.90 MB) | PNG, RGB | Broader winter social gathering | Available through manual cycling |
| `2-south-jutland-coffee-table-winter-evening.png` | 1672 × 941 | 2,668,660 bytes (2.67 MB) | PNG, RGB | Dark candlelit winter evening | Available through manual cycling |
| `3-south-jutland-coffee-table-winter-fireplace.png` | 1672 × 941 | 2,758,904 bytes (2.76 MB) | PNG, RGB | Intimate fireplace-focused winter gathering | Available through manual cycling |
| `4-south-jutland-coffee-table-summer-garden.png` | 1672 × 941 | 2,948,862 bytes (2.95 MB) | PNG, RGB | Bright summer garden/terrace variation | Available through manual cycling |
| `5-south-jutland-coffee-table-autumn.png` | 1672 × 941 | 2,757,607 bytes (2.76 MB) | PNG, RGB | Autumn gathering with harvest foliage and cakes | Available through manual cycling |
| `6-south-jutland-coffee-table-late-night-candlelight.png` | 1672 × 941 | 2,435,597 bytes (2.44 MB) | PNG, RGB | Moonlit late-night candlelit gathering | Available through manual cycling |
| `8-south-jutland-coffee-table-spring.png` | 1672 × 941 | 3,101,101 bytes (3.10 MB) | PNG, RGB | Spring garden gathering with blossoms | Available through manual cycling |
| `9-south-jutland-coffee-table-rainy-day-indoor.png` | 1672 × 941 | 2,684,451 bytes (2.68 MB) | PNG, RGB | Cozy indoor gathering with rain outside | Available through manual cycling |
| `10-south-jutland-coffee-table-christmas.png` | 1672 × 941 | 2,658,806 bytes (2.66 MB) | PNG, RGB | Christmas scene with lit tree, presents, and seasonal pastries | Available through manual cycling |

Omarchy 4.0.1-1 dynamically discovers supported numbered backgrounds: `omarchy background` opens the normal selector and `omarchy theme bg next` sorts supported image files and cycles them, wrapping at the end. The ten bundled PNGs use the supported image format and are deliberately manual-only; no timed rotation is configured. Personal, non-repository backgrounds may instead go in `~/.config/omarchy/backgrounds/south-jutland-coffee-table/`.

## Custom unlock screen

| Item | Value |
|---|---|
| Final artwork | `unlock.png` — 420×420 PNG, RGBA with transparency, SHA-256 `6901107db4f57cbaac823817d82418f2f9dbd34c0b13ba23ec51f90149ab2945` |
| Selected source preserved in asset workspace | `../omarchy-emblem/plymouth-theme/frames/frame-00.png` — 1254×1254 RGBA animation frame with steam, flame, and cup-logo glint |
| Transformation | Nearest-neighbor proportional resize of animation frame 0 to 420×420 only. Omarchy’s fixed 1920×1080 preview composites logos at native size; the source would be vertically clipped and push the password field off-canvas. |
| Generated preview | `preview-unlock.png` — 1920×1080 RGB PNG, SHA-256 `685bcb680c129b69a9ac2b3d937d85a3281b8c800a633c9f74d5f17509089a16` |
| Detection | Confirmed: `omarchy plymouth list` includes `South Jutland Coffee Table` when `preview-unlock.png` is present. |
| Selection | `omarchy plymouth set by theme south-jutland-coffee-table` uses `background` and `foreground` from `colors.toml` and this theme’s `unlock.png`. |
| Validation | A local reproduction of Omarchy’s preview composition completed successfully; the valid preview contains both the emblem and password field. |

The unlock asset and preview are supported regular theme assets; neither is in Omarchy’s remote-install strip list.

## What differs from stock Omarchy

Inspected built-in themes: `everforest`, `catppuccin`, and `tokyo-night`.

| Area | South Jutland Coffee Table | Inspected stock conventions | Meaning |
|---|---|---|---|
| Palette and icons | `colors.toml` and `icons.theme` present | Present in all three | Matches the modern standard theme surface. |
| Wallpapers | Ten numbered bundled PNGs | Everforest: 2 files; Catppuccin: 4; Tokyo Night: 7 | A cohesive wallpaper collection with predictable manual-cycle order. |
| Preview | `preview.png` present | Present in all three | Matches stock preview convention. |
| Unlock assets | `unlock.png` and `preview-unlock.png` present | Present in all three | Supported custom Plymouth artwork and generated preview. |
| Keyboard RGB | Absent | Present only in inspected Tokyo Night | Optional hardware-specific setting is not supplied. |
| Shell section overrides | Ten `shell.*.toml` files present | Optional in inspected stock themes | Deliberate portable Quattro shell treatment. |
| Neovim / VS Code descriptors | Absent | `neovim.lua` and/or `vscode.json` in inspected themes | Omarchy can generate its own color-based output; the project avoids app-specific preferences. |
| `backgrounds/omarchy.png` | Absent | Present in all three inspected themes | Stock decorative/branding asset; not needed for this theme's wallpaper rotation. |
| Documentation/license | README, palette guide, and MIT license present | Not consistently part of stock theme directories | Useful publication additions. |

### Element classification

- **Core modern theme elements:** `colors.toml` is the important portable palette source; `backgrounds/` is needed for this theme to supply a wallpaper. `icons.theme` is strongly expected by stock themes but Omarchy falls back to `Yaru-blue` if it is absent. `preview.png` is a stock-picker convention, not a runtime palette requirement.
- **Optional supported theme elements:** `keyboard.rgb`, `shell.toml`, section overrides such as `shell.lock.toml`, `unlock.png`, `preview-unlock.png`, `btop.theme`, `chromium.theme`, `helix.toml`, and documentation/assets.
- **Not built-in-only:** `neovim.lua`, `vscode.json`, terminal config files, and Lua files can exist in a locally authored theme, but they are not needed here and are poor publication choices.
- **Remote-install restriction:** a theme cloned by `omarchy theme install` has all `*.lua`, `alacritty.toml`, `foot.ini`, `ghostty.conf`, `kitty.conf`, and `vscode.json` stripped before application. Omarchy regenerates terminal/editor color configuration from `colors.toml`; relying on those restricted files would make a published theme behave differently from a local copy.

## What I can still customize

### Recommended

- Completed: expand to a coherent ten-wallpaper set with visually descriptive numbered filenames while retaining the flagship as `0-`.
- Keep README and this status document in step with any future wallpaper or licensing changes.

### Optional

- Change `icons.theme` only to an icon theme known to be installed; it controls the GNOME icon-theme preference when applied.
- Add `keyboard.rgb` if a supported ASUS ROG or Framework Laptop 16 keyboard is in use. It is a single hex color and Omarchy applies it only when the corresponding tool is available.
- Completed: add `unlock.png` and `preview-unlock.png`; the local Plymouth command uses `unlock.png` with the palette.
- Keep the existing focused `shell.*.toml` overrides synchronized with the intended visual system. They are supported and retained for remote-installed themes.
- Change `mode` to `light` only as part of a genuinely light variant. In 4.0.1-1 it controls the generated theme type and GNOME light/dark preference; it is not a switch that makes this dark palette light automatically.
- Put personal, non-public wallpapers in `~/.config/omarchy/backgrounds/south-jutland-coffee-table/` rather than adding them to the repository.

### Advanced

- Override Omarchy templates under `~/.config/omarchy/themed/*.tpl` to change how every theme generates a particular application's configuration. This is system-wide, not a property of this public theme, and creates an update-maintenance obligation.
- Add further retained app-specific color-only assets such as `btop.theme`, `chromium.theme`, or `helix.toml` only where generated configuration demonstrably needs improvement. `eza/theme.yml` is the current justified exception. These assets increase the maintenance surface and can make behavior less consistent across Omarchy releases.
- Add a precise shell override for a single shell section. It can improve a specific interaction, but explicit values no longer automatically follow later palette refinements.

### Not recommended

- Do not add application-specific terminal configs (`alacritty.toml`, `foot.ini`, `ghostty.conf`, or `kitty.conf`), `vscode.json`, or Lua files. Remote installation strips them, so they reduce publication portability.
- Do not add unnecessary `hyprland.lua` or `neovim.lua` overrides merely to customize colors; generated configuration already receives this palette. Such files create a version-sensitive maintenance burden.
- Do not add arbitrary VS Code extension selection or application-specific overrides to a public, palette-first theme unless that dependency is intentional and documented.
- Do not edit generated files under `~/.local/state/omarchy/current/theme/`, stock files under `/usr/share/omarchy/`, or generated application configs directly. Reapplying or refreshing a theme replaces them.

## Color customization map

The current file has 26 explicit keys. Omarchy resolves compatible aliases and terminal ANSI colors from them; the effects below are confirmed from the installed templates, while individual applications may use a subset.

| Key | Current value | What it affects | Visual role |
|---|---|---|---|
| `mode` | `dark` | Generated theme type and GNOME dark preference | Declares this as a dark theme. |
| `accent` | `#C98A52` | Buttons, highlights, active borders, selected controls, progress accents | Main caramel emphasis. |
| `selection` | `#513326` | Selection fills; generated Btop selected/meter backgrounds | Dark warm selection surface. |
| `muted` | `#78645A` | Disabled/comment/inactive text and subtle dividers | Quiet wood-brown secondary text. |
| `background` | `#1A1210` | Main app/shell/editor/terminal surface; browser theme color | Coffee/chocolate base surface. |
| `dark_background` | `#140D0C` | Apps/templates needing a deeper surface | Deep coffee layer. |
| `darker_background` | `#0E0908` | Apps/templates needing the deepest surface | Espresso layer. |
| `lighter_background` | `#2C1D18` | Raised/contrast background roles and generated gradients | Warm wood raised surface. |
| `foreground` | `#F2E7D5` | Main text and normal UI foreground | Linen text. |
| `dark_foreground` | `#8D7B6F` | Dim text and lower-emphasis foregrounds | Subdued linen. |
| `light_foreground` | `#D6C5B2` | Secondary bright text and generated graph text | Soft cream. |
| `bright_foreground` | `#FFF7EA` | Bright text/cursor and ANSI bright white | Whipped-cream highlight. |
| `red` | `#A53D3D` | Errors, destructive emphasis, alert states; ANSI red | Restrained berry/Danish red. |
| `yellow` | `#D2A45F` | Warnings, warm graph midpoint; ANSI yellow | Pastry gold. |
| `orange` | `#C98A52` | Warm semantic/code emphasis; ANSI-derived consumers | Caramel, intentionally equal to accent. |
| `green` | `#7F8C6B` | Success states and ANSI green | Muted sage. |
| `cyan` | `#8FA7A3` | Informational/code/graph colors and ANSI cyan | Porcelain teal. |
| `blue` | `#7F9298` | Informational/link/code/graph colors and ANSI blue | Muted blue-grey. |
| `magenta` | `#A96E73` | Syntax/graph accents and ANSI magenta | Dusty berry rose. |
| `brown` | `#6A3E2A` | Palette-aware consumers that expose a brown role | Dark baked-caramel support. |
| `bright_red` | `#C6534D` | ANSI bright red and brighter alert/syntax use | Lifted berry red. |
| `bright_yellow` | `#E1B46D` | ANSI bright yellow and bright warm syntax use | Lifted pastry gold. |
| `bright_green` | `#9AAA7A` | ANSI bright green | Lifted sage. |
| `bright_cyan` | `#B0C2BD` | ANSI bright cyan | Lifted porcelain teal. |
| `bright_blue` | `#9FB1B5` | ANSI bright blue and brighter link/operator use | Lifted blue-grey. |
| `bright_magenta` | `#C98B8E` | ANSI bright magenta and brighter keyword/syntax use | Lifted berry rose. |

The confirmed ANSI mapping is: `color0` background, `color1` red, `color2` green, `color3` yellow, `color4` blue, `color5` magenta, `color6` cyan, `color7` foreground, `color8` muted, `color9` bright_red, `color10` bright_green, `color11` bright_yellow, `color12` bright_blue, `color13` bright_magenta, `color14` bright_cyan, and `color15` bright_foreground.

## Files I should normally edit

1. `colors.toml` — change palette values only when there is a visible contrast, hierarchy, or identity issue; retain caramel as the principal accent and berry red as secondary unless the design direction changes.
2. `backgrounds/` — add or replace bundled, numbered wallpapers that fit the South Jutland Coffee Table identity.
3. `preview.png` — refresh after a meaningful change to the showcased/default visual.
4. `icons.theme` — change only for a verified installed icon theme.
5. `eza/theme.yml` — keep listing roles and verified glyphs aligned with `colors.toml` and the installed eza schema.
6. `README.md` — maintain install/use instructions and wallpaper provenance.
7. `PALETTE.md` — maintain the human explanation of each palette decision.

## Files I should normally leave alone

- `~/.local/state/omarchy/current/theme/` is Omarchy's generated/staged active-theme copy. It is rebuilt when a theme is set or refreshed.
- Generated terminal, Btop, browser, Helix, Neovim, VS Code, shell, and related app configuration is produced from `colors.toml` and Omarchy templates. Edit this repository's palette, not generated outputs.
- `/usr/share/omarchy/themes/`, `/usr/share/omarchy/default/themed/`, and `/usr/share/omarchy/bin/` belong to Omarchy and can change on updates. Read them for reference only.
- Do not add remote-stripped runtime/code files to this publication repository; see the remote-install restriction above.

## Suggested next improvements

### Priority 1

The numbered wallpaper-set recommendation is complete. Keep `0-south-jutland-coffee-table-main-winter.png` as the flagship unless a deliberately stronger replacement is created; then regenerate `preview.png` from it and revalidate manual cycling.

### Priority 2

Keep the current palette unchanged unless actual use reveals a contrast or hierarchy issue. The ten-wallpaper collection covers winter social, winter evening, fireplace, summer, autumn, late-night, spring, rainy-day, and Christmas moods.

### Priority 3

Optionally test a compatible installed icon theme or keyboard RGB color only if it improves the user's actual desktop hardware/software. Retain caramel as the main accent, berry/Danish red as secondary, and the warm South Jutland Coffee Table identity.

## Git history summary

The preserved local history contains nine commits from 2026-09-02 through 2026-09-18. It records the theme's initial implementation, completed wallpaper collection, unlock artwork, live-theme reconciliation, filename normalization, publication preparation, artwork licensing, and final rename from Sønderjysk Kagebord to South Jutland Coffee Table. The existing `v1.0.0` tag remains attached to the rename commit.

The commit containing this status adds the managed eza component and repository hygiene without rewriting that history. Use `git log --oneline --decorate` for the authoritative commit list.

## Live vs publication copy

**Reconciled on 2026-09-17**

The pre-eza portable files were reconciled byte-for-byte on 2026-09-17. The validating system intentionally links its live `eza/` component to this repository and activates the staged file through `~/.config/eza/theme.yml`; `THEME-STATUS.md` and `reconciliation-history/` remain source-only.

## Publication readiness

- [x] Valid, resolvable 26-key `colors.toml` (confirmed with Omarchy's installed color resolver)
- [x] Ten bundled wallpapers present, valid, and manually selectable/cycleable
- [x] Preview present
- [x] Custom unlock screen present, preview generated, and detected by Omarchy
- [x] Icon theme file present (`Yaru-wartybrown`)
- [x] README and palette documentation present
- [x] License present
- [x] No remote-install-prohibited files are tracked
- [x] eza 0.23.5 schema and Nerd Font glyph support validated
- [x] Pre-eza portable root reconciled; the eza source is linked into the validating live theme
- [x] Git remote configured — `origin` uses the public GitHub repository
- [x] Public GitHub repository created
- [x] Official `omacom/omarchy-theme-registry` validator passed on 2026-09-19 with no errors
- [x] GitHub discovery topic and descriptive catalog topics configured
- [x] Optional `eza/theme.yml` retained and documented even though sparse marketplace installs omit it
- [ ] Real GitHub install tested — no evidence of a remote install test

The validator reports one non-blocking advisory: the ten original PNG backgrounds total 26.5 MB, slightly above its 25 MB recommendation. They remain far below the 50 MB per-image and 400 MB repository hard limits and are intentionally retained without lossy re-encoding.

## Quick commands

```bash
# View active theme
omarchy theme current

# Apply this theme
omarchy theme set south-jutland-coffee-table

# View active wallpaper
omarchy theme bg current

# Cycle available wallpaper(s) for the active theme
omarchy theme bg next

# Inspect the live theme files
find ~/.config/omarchy/themes/south-jutland-coffee-table -maxdepth 2 -type f | sort

# Compare the live theme with the publication repository
diff -qr ~/.config/omarchy/themes/south-jutland-coffee-table ~/Projects/omarchy-south-jutland-coffee-table-theme

# Show publication-repository Git status
git -C ~/Projects/omarchy-south-jutland-coffee-table-theme status --short --branch

# Show Git history
git -C ~/Projects/omarchy-south-jutland-coffee-table-theme log --oneline --decorate

# Show current changes
git -C ~/Projects/omarchy-south-jutland-coffee-table-theme diff
git -C ~/Projects/omarchy-south-jutland-coffee-table-theme status --short
```
