# South Jutland Coffee Table

A warm dark Omarchy theme inspired by the traditional Sønderjysk kaffebord of
Southern Jutland, Denmark: dark coffee, homemade cakes, linen, porcelain, berry
preserves, and the contrast between a cold Danish day and a warm table indoors.

![South Jutland Coffee Table wallpaper preview](preview.png)

The preview shows the flagship winter artwork, not a screenshot of the current
desktop. The theme pairs espresso surfaces with linen text, caramel accents,
and restrained berry alerts. The Polished refinements improve secondary-text
contrast, give the bar a more opaque background, and use fine panel borders.
See [PALETTE.md](PALETTE.md) for all palette values.

Validated with **Omarchy 4.6.0-1** and **eza 0.23.5** on 2026-12-05. See
[THEME-STATUS.md](THEME-STATUS.md) for the checks and their limits.

## Installation

For a new installation from GitHub:

```bash
omarchy theme install https://github.com/imothar/omarchy-south-jutland-coffee-table-theme
```

This clones and applies the theme. A second `theme set` is unnecessary and can
advance its wallpaper. On Omarchy 4.6, `theme install` replaces an existing
installation of the same name; keep local edits before using it again.

For an existing clean Git installation, update it without replacing the folder:

```bash
git -C ~/.config/omarchy/themes/south-jutland-coffee-table pull --ff-only
OMARCHY_THEME_SKIP_BACKGROUND=1 omarchy theme set south-jutland-coffee-table
```

For a local installation, copy this repository to
`~/.config/omarchy/themes/south-jutland-coffee-table`, then apply it:

```bash
omarchy theme set south-jutland-coffee-table
```

The published install name remains `south-jutland-coffee-table`; the Polished
refinements are now part of that theme, rather than a separate published variant.

## Wallpapers

Ten pixel-art seasonal wallpapers are bundled. On first application, without a
remembered or personal wallpaper, the winter flagship sorts first. Switching
back to the theme restores its remembered wallpaper. Applying the already active
theme again advances to the next wallpaper unless `OMARCHY_THEME_SKIP_BACKGROUND=1`
is set. Ordering is lexical, so `10-...` follows `1-...` during cycling.

| # | Wallpaper | Description |
|---:|---|---|
| 0 | `0-south-jutland-coffee-table-main-winter.png` | Flagship Danish home with a large Sønderjysk kaffebord, fireplace, and snowy winter view. |
| 1 | `1-south-jutland-coffee-table-winter-social.png` | Broader winter gathering with guests interacting around the kaffebord. |
| 2 | `2-south-jutland-coffee-table-winter-evening.png` | Darker winter evening scene with stronger candlelight and firelight. |
| 3 | `3-south-jutland-coffee-table-winter-fireplace.png` | Smaller, intimate winter gathering focused on the fireplace. |
| 4 | `4-south-jutland-coffee-table-summer-garden.png` | Bright summer kaffebord with an open garden and terrace atmosphere. |
| 5 | `5-south-jutland-coffee-table-autumn.png` | Autumn gathering with orange foliage and harvest-season cakes. |
| 6 | `6-south-jutland-coffee-table-late-night-candlelight.png` | Moonlit late-night indoor gathering illuminated by candles and firelight. |
| 8 | `8-south-jutland-coffee-table-spring.png` | Spring kaffebord with blossoms, garden flowers, and bright daytime light. |
| 9 | `9-south-jutland-coffee-table-rainy-day-indoor.png` | Cozy indoor gathering with rain visible beyond the windows. |
| 10 | `10-south-jutland-coffee-table-christmas.png` | Christmas kaffebord with a lit tree, presents, and seasonal pastries. |

All included wallpapers are locally supplied AI-generated originals created specifically for this theme. They are intended for inclusion with the theme and are not presented as historical artworks or photographs.

Open the wallpaper selector, inspect the current wallpaper, or cycle manually:

```bash
omarchy background
omarchy theme bg current
omarchy theme bg next
```

The theme enables no timed wallpaper rotation. Personal wallpapers can go in
`~/.config/omarchy/backgrounds/south-jutland-coffee-table/`.

## Optional eza customization

`eza/theme.yml` uses the theme palette for listing colors and named home-folder
icons. Git URL and local installs include it. Registry sparse installs may omit
this optional directory; the core theme does not depend on it.

After applying the theme, activate eza with:

```bash
mkdir -p ~/.config/eza
ln -s ~/.local/state/omarchy/current/theme/eza/theme.yml ~/.config/eza/theme.yml
```

If `theme.yml` already exists, inspect it and preserve any custom configuration
before replacing it. An existing link to the same current-theme path needs no
change. The link follows the active theme's eza file; themes without one use
eza's defaults. The glyphs require a Nerd Font or a suitable font fallback.

Test the customization:

```bash
eza -lha --group-directories-first --icons=always --color=always ~
```

To remove this activation link:

```bash
unlink ~/.config/eza/theme.yml
```

The eza file is maintained explicitly; when changing `colors.toml`, update its
matching values too. Ordinary directories retain eza's built-in folder glyphs.

## Icons and boot/login screens

Omarchy 4.6 uses Adwaita icons for GTK/Qt apps. Launcher and dock icon sets are
selected independently of the theme; generated sets take their colors from the
palette. To inspect or optionally select Papercraft:

```bash
omarchy icons current
omarchy icons set papercraft
```

The old `icons.theme` Yaru selection is archived and is not part of this theme's
current behavior. See [Omarchy's icon documentation](https://github.com/omacom/omarchy/blob/quattro/docs/theming.md#app-icons).

Boot splash and login colors follow the theme palette through Omarchy. The old
`omarchy plymouth` commands and custom `unlock.png` mechanism are no longer
available in 4.6. The coffee-cup emblem and its preview are preserved in
[the pre-4.6 archive](reconciliation-history/2026-12-05/README.md).
The desktop lock input is still styled by `shell.lock.toml`.

## Theme contents

| Path | Purpose |
|---|---|
| `colors.toml` | Canonical 26-key dark palette; Omarchy generates supported app themes from it |
| `shell.*.toml` | Nine overrides: bar, controls, image picker, lock, menu, notifications, polkit, popups, tooltip |
| `eza/theme.yml` | Optional listing colors and folder icons |
| `backgrounds/` | Ten seasonal wallpapers |
| `preview.png` | Wallpaper preview for the theme picker and README |
| `PALETTE.md` | Palette roles and values |
| `THEME-STATUS.md` | Compatibility checks and maintenance notes |
| `reconciliation-history/` | Historical documentation, settings, and artwork |

The menu override also styles application search. The image picker uses text
and border tokens; it no longer reads a backdrop scrim. No terminal configs,
Lua overrides, or editor-extension descriptors are supplied at the theme root.

Bar layout, window layout, terminal selection, fonts, and shell prompts remain
separate desktop preferences. A Git URL install clones the entire repository,
including the historical archive, but the nested archive files are not active
theme components.

## License

Theme configuration and documentation use the MIT License in [LICENSE](LICENSE).
The original AI-generated artwork, including archived unlock assets, is dedicated
under [CC0 1.0 Universal](ARTWORK-LICENSE.md). The artwork files are stored directly
in Git; Git LFS is not required.

Source: <https://github.com/imothar/omarchy-south-jutland-coffee-table-theme>
