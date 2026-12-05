# South Jutland Coffee Table — Theme Status

## Compatibility baseline

- Reviewed and updated: **2026-12-05**.
- Installed Omarchy: **4.6.0-1**.
- Installed eza: **0.23.5**.
- Publication repository: `imothar/omarchy-south-jutland-coffee-table-theme`.
- Install name: `south-jutland-coffee-table`.
- Local source of visual refinements:
  `~/.config/omarchy/themes/south-jutland-coffee-table-polished/`.
- Desktop active during validation: **South Jutland Coffee Table Polished**.

This update reconciles the portable theme with the local Polished palette and
supported shell settings. It does not switch the active desktop, replace either
installed theme directory, or change system boot/login settings.

## Changes from the September release

| Area | Current behavior |
|---|---|
| Palette | Muted `#A18B7C`, dark foreground `#AA9585`, red `#C66B63`, bright red `#E28B80`; original backgrounds and caramel accent retained |
| Bar | Background alpha 0.88, horizontal/vertical size 28, font scaling enabled |
| Menus and popups | Background alpha 0.96; fine 1px panel borders |
| Notifications, polkit, tooltips | Explicit 1px borders; polkit and lock errors use the brighter red |
| eza | Muted and secondary text updated to the same palette values |
| Image picker | Retains text and border settings; unused `scrim` keys removed |
| Launcher | Obsolete standalone override archived; application search uses menu styling |
| Icons | Old Yaru selection archived; current Omarchy uses Adwaita for GTK/Qt and separately selected launcher/dock icon sets |
| Unlock artwork | Published Plymouth emblem and preview archived; current boot/login colors derive from the palette |
| Installation | Git install applies once; existing clean Git installs can pull and reapply while preserving the wallpaper |

## Current portable components

- `colors.toml`: 26 explicit keys, including `mode = "dark"`.
- Nine `shell.*.toml` overrides: bar, controls, image-picker, lock, menu,
  notifications, polkit, popups, tooltip.
- `eza/theme.yml`: optional listing colors and named folder glyphs.
- Ten PNG wallpapers under `backgrounds/`, each 1672×941.
- `preview.png`: 1800×1012 wallpaper preview, not a desktop screenshot.
- README, palette documentation, MIT license, and CC0 artwork dedication.

Omarchy generates terminal, editor, Qt, browser, shell, and other supported
application colors from the palette. No terminal configs, Lua files, or
`vscode.json` are shipped at the theme root. This fits the installed Git-theme
staging rules, which regenerate those restricted files and discard symlinks.

A Git URL install clones the entire repository, including `reconciliation-history`.
Files nested in that archive are historical material, not active theme settings.
Registry sparse installs may omit optional components such as `eza/`.

## Validation performed

The installed `/usr/share/omarchy/bin/omarchy-theme-set-templates` renderer was
copied to a temporary directory. Only its output directory and user-template
directory assignments were redirected; its rendering logic was unchanged.
Packaged Omarchy templates were used without user template overrides.

- Parsed the palette and all nine shell overrides as TOML.
- Confirmed all 25 palette colors are six-digit hex values.
- Generated **23 application/shell outputs** with no unresolved template tokens
  or renderer errors.
- Parsed **18 TOML/JSON files** across inputs and generated outputs.
- Verified all nine shell override sections were preserved in generated
  `shell.toml`, including bar sizing, opacity, panel borders, and error colors.
- Compared palette and shell values with the installed Polished variant; they
  match except for intentionally removed, unused image-picker scrim keys.
- Rendered **182 Papercraft SVG icons**, parsed each as XML, and checked for
  unresolved placeholders.
- Ran eza 0.23.5 with the repository's theme and confirmed no parsing errors.
- Confirmed every explicit eza hex color belongs to `colors.toml`.
- Checked eza's default fallback with a dangling theme activation link.
- Inspected all ten wallpaper files, the main preview, and archived unlock
  images with ImageMagick; no identification warnings were reported.
- Compared the archived icon setting, launcher override, unlock images, and
  previous status document byte-for-byte with the pre-update Git versions.
- Checked the Git diff for whitespace errors.

These are isolated generation and source checks. They do not establish that
every application has been launched and visually inspected. A fresh remote
installation, a reboot/login check, and the community registry's full validator
were not run for this update. The previous registry validation on 2026-09-19
remains a historical result, not a new certification of this revision.

The wallpapers total about 26.5 MiB. The previous registry validation reported a
non-blocking size advisory; the original images remain unchanged.

## Wallpaper behavior

The bundled flagship is `0-south-jutland-coffee-table-main-winter.png`. Without
a saved selection or personal backgrounds, it sorts first on initial application.
Omarchy 4.6 remembers wallpaper selection when switching themes. Reapplying the
already active theme advances its wallpaper; use `OMARCHY_THEME_SKIP_BACKGROUND=1`
to preserve it. Cycling uses lexical order, so `10-...` follows `1-...`.

The theme enables no timed rotation. Personal backgrounds can live in
`~/.config/omarchy/backgrounds/south-jutland-coffee-table/`.

## Maintenance

Edit `colors.toml`, then update explicit matching colors in the shell overrides
and `eza/theme.yml`. Check the installed renderer and shell consumers when
Omarchy changes: a generated section can be syntactically valid yet unused.
Section overrides replace entire generated sections; omitted settings use the
shell's own fallbacks rather than inheriting the template's section values.

Keep font choice, bar widget layout, window layout, default terminal, and shell
prompt configuration outside the portable theme. Treat files under
`~/.local/state/omarchy/current/theme/` as generated output.

The original local theme and active Polished installation remain separate from
this repository. Updating the repository does not update those copies automatically.
The original local theme's `eza/` symlink points here, but the active Polished eza
file is a separate copy and receives these revised colors only after an update.

Historical settings and artwork are documented in
[the pre-4.6 archive](reconciliation-history/2026-12-05/README.md).
The earlier September reconciliation archive remains intact. Git history is the
authoritative record of earlier palettes and releases.
