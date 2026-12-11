# South Jutland Coffee Table

A warm dark Omarchy theme inspired by the traditional Sønderjysk kaffebord of
Southern Jutland, Denmark: dark coffee, homemade cakes, linen, porcelain, berry
preserves, and the contrast between a cold Danish day and a warm table indoors.

![South Jutland Coffee Table wallpaper preview](preview.png)

The preview shows the flagship winter artwork. The theme pairs espresso
surfaces with linen text, caramel accents, and restrained berry alerts. The
Polished refinements improve secondary-text contrast and give panels fine
borders. See the [palette reference][palette] for all color values.

Validated in isolated runs with **Omarchy 4.6.1** (`4.6.1-1` on the audit host)
and **eza 0.23.5**. See the [theme status][status] for the checks and their
limits.

## Installation

For a new installation on Omarchy 4.6.1, use the GitHub URL shown in the
[Omarchy Theme Marketplace][marketplace].

```bash
omarchy theme install https://github.com/imothar/omarchy-south-jutland-coffee-table-theme
```

This clones and applies the theme. It includes the shell overrides and optional
eza file. Running the installer again replaces the existing folder of the same
name, so preserve any local edits first.

For an existing clean Git installation, update it without replacing the folder:

```bash
git -C ~/.config/omarchy/themes/south-jutland-coffee-table pull --ff-only
```

If South Jutland Coffee Table is active, run `omarchy theme refresh` to apply
the update and keep its current wallpaper. For an inactive theme, use the
activation command below when you're ready to switch.

For a local installation, copy this repository to
`~/.config/omarchy/themes/south-jutland-coffee-table`, then apply it:

```bash
omarchy theme set south-jutland-coffee-table
```

The install name is `south-jutland-coffee-table`. This version includes the
Polished refinements under that name.

The registry lists a smaller payload for a future install-by-name command.
That payload includes the palette, wallpapers, preview, README and license.
It uses Omarchy's generated shell defaults and omits the nine shell overrides
and `eza/`. On 4.6.1, use the GitHub URL above for the full theme.

## Bar appearance

Omarchy's default Clear mode shows the wallpaper directly behind the bar.
Choose **Opaque Bar** under Appearance to use the theme's espresso background
at 88% opacity. The CLI command is `omarchy bar background opaque`.

The separate Glassy mode caps opacity at 35% and adds blur. The bar mode is
a desktop preference shared across themes.

## Wallpapers

Thirteen pixel-art seasonal wallpapers are bundled. On first application,
without a remembered or personal wallpaper, the winter flagship sorts first.
Switching back to the theme restores its remembered wallpaper. Running `omarchy theme set`
for the already active theme advances to the next wallpaper. Run
`omarchy theme refresh` to reapply it and keep the wallpaper. Ordering is
lexical, so `10-...` through `13-...` follow `1-...` before `2-...` during cycling.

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
| 11 | `11-south-jutland-coffee-table-cozy-nordic-family-holiday-gathering.png` | A family gathers by a stone fireplace in a lakeside cabin at snowy sunset. |
| 12 | `12-south-jutland-coffee-table-family-christmas-hygge-by-the-fire.png` | A fireside Christmas coffee table with knitted stockings and a snowy village outside. |
| 13 | `13-south-jutland-coffee-table-christmas-kaffebord.png` | A South Jutland Christmas kaffebord with layer cakes, patterned porcelain, and a candlelit tree. |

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
icons. Git URL and local installs include it. Preview the customization with
`eza -lha --group-directories-first --icons=always --color=always ~`.

After applying the theme, activate eza with:

```bash
mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/eza"
ln -s "$HOME/.local/state/omarchy/current/theme/eza/theme.yml" \
  "${XDG_CONFIG_HOME:-$HOME/.config}/eza/theme.yml"
```

If `theme.yml` already exists, inspect it and preserve any custom configuration
before replacing it. An existing link to the same current-theme path needs no
change. The link follows the active theme's eza file. If the target is absent,
eza tries `theme.yaml` in the same config directory, then uses built-in styles.

If `EZA_CONFIG_DIR` is set, eza reads `theme.yml` or `theme.yaml` from that
directory instead. `EZA_COLORS` and `LS_COLORS` can override colors from the
YAML file. The glyphs require a Nerd Font or a suitable font fallback.

To remove the activation link you created:

```bash
unlink "${XDG_CONFIG_HOME:-$HOME/.config}/eza/theme.yml"
```

The eza file is maintained explicitly; when changing `colors.toml`, update its
matching values too. Ordinary directories retain eza's built-in folder glyphs.

## Icons and boot/login screens

Omarchy 4.6.1 uses Adwaita icons for GTK/Qt apps. Launcher and dock icon sets are
selected independently of the theme; generated sets take their colors from the
palette. To inspect or optionally select Papercraft:

```bash
omarchy icons current
omarchy icons set papercraft
```

The former `icons.theme` Yaru selection is preserved in the archive. See
[the Omarchy 4.6.1 icon documentation][icons].

Omarchy 4.6.1 takes boot, login and shutdown colors from the palette. The
coffee-cup emblem, preview and original Plymouth instructions are preserved in
the [pre-4.6 archive][archive] for historical installations. The desktop lock
input is styled by `shell.lock.toml`.

## Theme contents

| Path | Purpose |
|---|---|
| `colors.toml` | Canonical 26-key dark palette; Omarchy generates supported app themes from it |
| `shell.*.toml` | Nine overrides: bar, controls, image picker, lock, menu, notifications, polkit, popups, tooltip |
| `eza/theme.yml` | Optional listing colors and folder icons |
| `backgrounds/` | Thirteen seasonal wallpapers |
| `preview.png` | Wallpaper preview for the theme picker and README |
| `PALETTE.md` | Palette roles and values |
| `THEME-STATUS.md` | Compatibility checks and maintenance notes |
| `reconciliation-history/` | Historical documentation, settings, and artwork |

The menu override also styles application search. The image picker uses text
and border tokens. Omarchy generates the supported terminal and editor colors.
The Git URL install also includes the historical archive.

## License

Theme configuration and documentation use the MIT License in [LICENSE](LICENSE).
The original AI-generated artwork, including archived unlock assets, is dedicated
under [CC0 1.0 Universal][cc0]. The [artwork dedication][artwork] covers the
included images, which are stored directly in Git.

[Theme source repository](https://github.com/imothar/omarchy-south-jutland-coffee-table-theme)

[palette]: https://github.com/imothar/omarchy-south-jutland-coffee-table-theme/blob/master/PALETTE.md
[status]: https://github.com/imothar/omarchy-south-jutland-coffee-table-theme/blob/master/THEME-STATUS.md
[marketplace]: https://themes.omarchy.org/themes/south-jutland-coffee-table
[icons]: https://github.com/omacom/omarchy/blob/v4.6.1/docs/theming.md#app-icons
[archive]: https://github.com/imothar/omarchy-south-jutland-coffee-table-theme/blob/master/reconciliation-history/2026-12-05/README.md
[cc0]: https://creativecommons.org/publicdomain/zero/1.0/
[artwork]: https://github.com/imothar/omarchy-south-jutland-coffee-table-theme/blob/master/ARTWORK-LICENSE.md
