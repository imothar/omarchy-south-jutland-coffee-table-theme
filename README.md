# Sønderjysk Kagebord

A warm dark Omarchy theme inspired by the traditional Sønderjysk kaffebord — dark coffee, homemade cakes, baked pastry, white linen, whipped cream, berry preserves, wood, porcelain and the contrast between a cold Danish day outside and a warm coffee table indoors.

![Sønderjysk Kagebord preview](preview.png)

## Preview

The preview is derived from the bundled winter kaffebord wallpaper and represents the theme's intended warm interior/cold outdoor contrast.

## Concept

Deep espresso and chocolate surfaces frame warm linen text. Pastry caramel is the principal accent; berry red is deliberately restrained for alerts and emphasis. The result is traditional, warm and slightly nostalgic Southern Jutland—not a generic red-and-white Danish motif. See [PALETTE.md](PALETTE.md) for the complete semantic palette.

## Palette

The core palette pairs espresso and chocolate backgrounds with linen foregrounds, caramel/pastry gold accents, restrained berry red, and muted sage, porcelain and warm-brown supporting tones.

## Wallpaper

The bundled primary wallpaper is `backgrounds/0-sonderjysk-kagebord-winter.png`: an AI-generated original created specifically for this theme, depicting a winter kaffebord indoors. It is intended for inclusion with this theme and is not presented as a historical artwork or photograph.

## Icons

The icon theme is `Yaru-wartybrown`.

## Installation

### Local installation

Copy this directory to `~/.config/omarchy/themes/sonderjysk-kagebord`, then apply it:

```bash
omarchy theme set sonderjysk-kagebord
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

Check the active wallpaper or cycle bundled wallpapers:

```bash
omarchy theme bg current
omarchy theme bg next
```

Personal, non-repository wallpapers can be placed in `~/.config/omarchy/backgrounds/sonderjysk-kagebord/`.

## Repository structure

```text
colors.toml                         Omarchy palette
icons.theme                         Icon theme selection
backgrounds/                        Bundled wallpaper assets
preview.png                         Theme preview derived from the bundled wallpaper
PALETTE.md                          Palette roles and inspiration
LICENSE                             MIT license for theme configuration
```

## License

The theme configuration and documentation are available under the MIT License. The included wallpaper is a locally supplied AI-generated original intended for this theme; it is included with the repository but is distinct artwork rather than configuration code.

## Development status

This is a complete, locally tested Omarchy 4.0.1-1 theme prepared for publication as `omarchy-sonderjysk-kagebord-theme`. It has not been published or uploaded.
