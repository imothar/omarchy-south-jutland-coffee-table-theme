# Sønderjysk Kagebord

A warm dark Omarchy theme inspired by the traditional Sønderjysk kaffebord — dark coffee, homemade cakes, baked pastry, white linen, whipped cream, berry preserves, wood, porcelain and the contrast between a cold Danish day outside and a warm coffee table indoors.

![Sønderjysk Kagebord preview](preview.png)

## Preview

The preview is derived from the flagship winter kaffebord wallpaper and represents the theme's intended warm interior/cold outdoor contrast.

## Concept

Deep espresso and chocolate surfaces frame warm linen text. Pastry caramel is the principal accent; berry red is deliberately restrained for alerts and emphasis. The result is traditional, warm and slightly nostalgic Southern Jutland—not a generic red-and-white Danish motif. See [PALETTE.md](PALETTE.md) for the complete semantic palette.

## Visual direction

Sønderjysk Kagebord is inspired by the Sønderjysk kaffebord: warm coffee and cocoa surfaces, caramel accents, linen foregrounds, and pixel-art seasonal wallpapers. Shell surfaces are deliberately restrained and lightly glass-like, so the wallpaper provides the decorative character without compromising readability.

## Palette

The core palette pairs espresso and chocolate backgrounds with linen foregrounds, caramel/pastry gold accents, restrained berry red, and muted sage, porcelain and warm-brown supporting tones.

## Wallpapers

The theme contains ten coordinated, numbered wallpapers in the same detailed retro pixel-art visual universe. The flagship remains first in sort order and is the default when the theme is applied.

| # | Wallpaper | Description |
|---:|---|---|
| 0 | `0-sonderjysk-kagebord-main-winter.png` | Flagship Danish home with a large Sønderjysk kaffebord, fireplace, and snowy winter view. |
| 1 | `1-sonderjysk-kagebord-winter-social.png` | Broader winter gathering with guests interacting around the kaffebord. |
| 2 | `2-sonderjysk-kagebord-winter-evening.png` | Darker winter evening scene with stronger candlelight and firelight. |
| 3 | `3-sonderjysk-kagebord-winter-fireplace.png` | Smaller, intimate winter gathering focused on the fireplace. |
| 4 | `4-sonderjysk-kagebord-summer-garden.png` | Bright summer kaffebord with an open garden and terrace atmosphere. |
| 5 | `5-sonderjysk-kagebord-autumn.png` | Autumn gathering with orange foliage and harvest-season cakes. |
| 6 | `6-sonderjysk-kagebord-late-night-candlelight.png` | Moonlit late-night indoor gathering illuminated by candles and firelight. |
| 8 | `8-sonderjysk-kagebord-spring.png` | Spring kaffebord with blossoms, garden flowers, and bright daytime light. |
| 9 | `9-sonderjysk-kagebord-rainy-day-indoor.png` | Cozy indoor gathering with rain visible beyond the windows. |
| 10 | `10-sonderjysk-kagebord-christmas.png` | Christmas kaffebord with a lit tree, presents, and seasonal pastries. |

All included wallpapers are locally supplied AI-generated originals created specifically for this theme. They are intended for inclusion with the theme and are not presented as historical artworks or photographs.

## Icons

The icon theme is `Yaru-wartybrown`.

## Included Omarchy theme components

- `colors.toml` — canonical dark coffee/cocoa palette.
- `icons.theme` — `Yaru-wartybrown` icon selection.
- `backgrounds/` — ten numbered pixel-art seasonal wallpapers.
- `preview.png` and `preview-unlock.png` — existing theme previews.
- `unlock.png` — matching transparent unlock emblem.
- `shell.bar.toml`, `shell.controls.toml`, `shell.image-picker.toml`, `shell.launcher.toml`, `shell.lock.toml`, `shell.menu.toml`, `shell.notifications.toml`, `shell.polkit.toml`, `shell.popups.toml`, and `shell.tooltip.toml` — Quattro shell overrides.

There are currently no manually maintained application-specific theme overrides. Omarchy generates supported application themes primarily from `colors.toml`.

## Unlock screen

The theme includes a matching custom pixel-art unlock emblem: a blue-and-white porcelain coffee cup beside a layered Sønderjysk-style cake in candlelight, using the same warm pixel-art visual language as the wallpaper set.

`unlock.png` is the transparent Plymouth emblem, and `preview-unlock.png` is its generated Omarchy preview. Select it with the verified current Omarchy command:

```bash
omarchy plymouth set by theme sonderjysk-kagebord
```

## Installation

### Local installation

Copy this directory to `~/.config/omarchy/themes/sonderjysk-kagebord`, then apply it:

```bash
omarchy theme set sonderjysk-kagebord
```

To reapply the theme without changing the currently selected wallpaper, use the supported Omarchy environment flag:

```bash
OMARCHY_THEME_SKIP_BACKGROUND=1 omarchy theme set sonderjysk-kagebord
```

### After GitHub publication

Replace `YOUR-USERNAME` with the account that publishes this repository, then install it with:

```bash
omarchy theme install https://github.com/YOUR-USERNAME/omarchy-sonderjysk-kagebord-theme
omarchy theme set sonderjysk-kagebord
```

The GitHub repository does not exist yet; this command is a future installation example only.

## Usage

Apply the theme:

```bash
omarchy theme set sonderjysk-kagebord
```

Restore Everforest:

```bash
omarchy theme set everforest
```

## Background switching

Open Omarchy's standard wallpaper selector, check the active wallpaper, or cycle bundled wallpapers manually:

```bash
omarchy background
omarchy theme bg current
omarchy theme bg next
```

The selector and `omarchy theme bg next` discover all supported images in `backgrounds/`. Use `omarchy theme bg next` only to cycle manually through the ten bundled wallpapers; the theme does not enable automatic wallpaper rotation.

Personal, non-repository wallpapers can be placed in `~/.config/omarchy/backgrounds/sonderjysk-kagebord/`.

## Optional companion configuration

This portable Omarchy theme does not install the complete desktop customization by itself. The finished desktop on the validating system also uses separate companion configuration for Hyprland look-and-feel, top-bar layout, Alacritty, Oh My Posh, the preferred terminal, and the system-level Plymouth theme. These are intentionally kept outside this theme so they can be reviewed and restored independently on another machine.

Plymouth is system-level configuration and is not included in this portable Omarchy theme package.

## Repository structure

```text
colors.toml                         Omarchy palette
icons.theme                         Icon theme selection
backgrounds/                        Bundled wallpaper assets
preview.png                         Theme preview derived from the bundled wallpaper
unlock.png                          Transparent Plymouth unlock emblem
preview-unlock.png                  Generated Plymouth unlock-screen preview
PALETTE.md                          Palette roles and inspiration
LICENSE                             MIT license for theme configuration
ARTWORK-LICENSE.md                  CC0 1.0 Universal dedication for original artwork
```

## License

Theme configuration, code-like files, and documentation are available under the MIT License in [LICENSE](LICENSE). The original AI-generated image artwork—including wallpapers, preview images, unlock artwork, and preserved original image variants—is available under the [CC0 1.0 Universal Public Domain Dedication](ARTWORK-LICENSE.md).

`Yaru-wartybrown` is referenced by name as the selected icon theme; its assets are not bundled in this repository.

## Development status

This is a complete, locally validated Omarchy 4.0.1-1 theme prepared for publication as `omarchy-sonderjysk-kagebord-theme`. It has not been published or uploaded.
