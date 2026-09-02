# Sønderjysk Kagebord

A warm dark Omarchy theme inspired by the traditional Sønderjysk kaffebord — dark coffee, homemade cakes, baked pastry, white linen, whipped cream, berry preserves, wood, porcelain and the contrast between a cold Danish day outside and a warm coffee table indoors.

## Concept and palette

Deep espresso and chocolate surfaces frame warm linen text. Pastry caramel is the principal accent; berry red is deliberately restrained for alerts and emphasis. The result is traditional, warm and slightly nostalgic Southern Jutland—not a generic red-and-white Danish motif. See [PALETTE.md](PALETTE.md) for the complete semantic palette.

## Wallpaper and icons

The bundled primary wallpaper is `backgrounds/0-sonderjysk-kagebord-winter.png`: an AI-generated original created specifically for this theme, depicting a winter kaffebord indoors. It is intended for inclusion with this theme and is not presented as a historical artwork or photograph.

The icon theme is `Yaru-wartybrown`.

## Installation

### Local installation

Copy this directory to `~/.config/omarchy/themes/sonderjysk-kagebord`, then apply it:

```bash
omarchy theme set sonderjysk-kagebord
```

### From GitHub

After this repository is published, install it with its repository URL:

```bash
omarchy theme install <repository-url>
omarchy theme set sonderjysk-kagebord
```

## Wallpapers and restoration

Check the active wallpaper or cycle bundled wallpapers:

```bash
omarchy theme bg current
omarchy theme bg next
```

Personal, non-repository wallpapers can be placed in `~/.config/omarchy/backgrounds/sonderjysk-kagebord/`.

Restore the previously used Everforest theme with:

```bash
omarchy theme set everforest
```

## Repository structure

```text
colors.toml                         Omarchy palette
icons.theme                         Icon theme selection
backgrounds/                        Bundled wallpaper assets
preview.png                         Theme preview derived from the bundled wallpaper
PALETTE.md                          Palette roles and inspiration
LICENSE                             MIT license for theme configuration
```

## Licensing

The theme configuration and documentation are available under the MIT License. The included wallpaper is a locally supplied AI-generated original intended for this theme; it is included with the repository but is distinct artwork rather than configuration code.

## Status

This is a complete, locally tested Omarchy 4.0.1-1 theme, prepared for publication as `omarchy-sonderjysk-kagebord-theme`.
