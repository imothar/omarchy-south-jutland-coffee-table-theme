# South Jutland Coffee Table — Theme Status

## Compatibility baseline

- Reviewed and updated: **2026-12-11**.
- Latest stable Omarchy: **4.6.1**. Installed audit host: **4.6.1-1** (stable).
- eza on the audit host: **0.23.5-2** (upstream **0.23.5**).
- Publication repository: `imothar/omarchy-south-jutland-coffee-table-theme`.
- Install name: `south-jutland-coffee-table`.

The audit used temporary homes for theme activation, with the 4.6.1 and 4.0.1
tagged scripts. See [the compatibility audit](COMPATIBILITY-AUDIT.md) for the
checks, their limits, and the remaining live desktop checklist.

## 4.6.1 maintenance

- Removed the unused `border` value from `shell.lock.toml`. The lock view uses
  `border-active` and `border-error`; its active styling is unchanged.
- Updated installation instructions for the current marketplace GitHub URL,
  wallpaper-preserving `theme refresh`, and the separately configured bar mode.
- Documented the registry's proposed sparse install contents. The current
  marketplace URL keeps the full repository. The catalog's sparse file list
  omits all shell overrides, the eza file, and the historical archive.

The compatibility audit covered the original ten wallpapers. The collection
now includes three additional Christmas wallpapers at their original sizes.
At about 35.4 MiB, the collection still receives only the registry's non-blocking
`BACKGROUNDS_LARGE` advisory.

## 2026-12-05 reconciliation and 4.6.0 checks

- Reviewed and updated: **2026-12-05**.
- Installed Omarchy: **4.6.0-1**.
- Installed eza: **0.23.5**.
- Local source of visual refinements:
  `~/.config/omarchy/themes/south-jutland-coffee-table-polished/`.
- Desktop active during validation: **South Jutland Coffee Table Polished**.

That update reconciled the portable theme with the local Polished palette and
supported shell settings, using isolated generation checks.

### Changes from the September release

| Area | Current behavior |
|---|---|
| Palette | Muted `#A18B7C`, dark foreground `#AA9585`, red `#C66B63`, bright red `#E28B80`; original backgrounds and caramel accent retained |
| Bar | Background alpha 0.88, horizontal/vertical size 28, font scaling enabled |
| Menus and popups | Background alpha 0.96; fine 1px panel borders |
| Notifications, polkit, tooltips | Explicit 1px borders. Polkit and lock errors use the revised `red` role (`#C66B63`). |
| eza | Muted and secondary text updated to the same palette values |
| Image picker | Retains text and border settings; unused `scrim` keys removed |
| Launcher | Obsolete standalone override archived; application search uses menu styling |
| Icons | Old Yaru selection archived; current Omarchy uses Adwaita for GTK/Qt and separately selected launcher/dock icon sets |
| Unlock artwork | Published Plymouth emblem and preview archived; current boot/login colors derive from the palette |
| Installation | Git install applies once; existing clean Git installs can pull and reapply while preserving the wallpaper |

### Validation performed on 4.6.0-1

The installed `/usr/share/omarchy/bin/omarchy-theme-set-templates` renderer was
copied to a temporary directory. Its output and user-template paths were
redirected and the packaged templates were used with the original rendering
logic.

- Parsed the palette and nine shell overrides, checked all 25 hex colors and
  parsed 18 input and generated TOML/JSON files.
- Generated 23 application and shell files and 182 Papercraft SVGs, including
  the nine authored shell sections and all icon colors.
- Compared palette and shell values with the installed Polished variant.
  Image-picker scrim keys were deliberately dropped.
- Checked eza 0.23.5, color membership in the palette, and default fallback
  with a dangling activation link.
- Inspected the wallpapers, main preview and archived unlock images. Compared
  the archived settings, unlock images and status document with their Git
  predecessors and checked Git diff whitespace.

These checks covered generation and source review. Fresh remote installation,
live application inspection, login/reboot and a registry validator run were
outside that December 5 test scope. The September 19 registry result is
preserved with the [4.0.1 validation record][pre46].

## Current portable components

- `colors.toml`: 26 explicit keys, including `mode = "dark"`.
- Nine `shell.*.toml` overrides: bar, controls, image-picker, lock, menu,
  notifications, polkit, popups, tooltip.
- `eza/theme.yml`: optional listing colors and named folder glyphs.
- Thirteen PNG wallpapers under `backgrounds/`, 1671×941 or 1672×941.
- `preview.png`: 1800×1012 preview of the flagship winter artwork.
- README, palette documentation, MIT license, and CC0 artwork dedication.

Omarchy generates terminal, editor, Qt, browser, shell, and other supported
application colors from the palette. The repository fits the Git-theme staging
rules for generated files and symlinks.

A Git URL install clones the entire repository, including `reconciliation-history`.
The historical material is kept below that directory, outside the active
theme's root settings.

## Wallpaper behavior

The bundled flagship is `0-south-jutland-coffee-table-main-winter.png`. Without
a saved selection or personal backgrounds, it sorts first on initial application.
Omarchy 4.6 remembers wallpaper selection when switching themes. Reapplying the
already active theme advances its wallpaper. Use `omarchy theme refresh` to
reapply its settings and keep the wallpaper. Under the hood, refresh sets
`OMARCHY_THEME_SKIP_BACKGROUND=1`. Cycling uses lexical order, so `10-...`
through `13-...` follow `1-...` before `2-...`.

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

On the audit host the original theme and active Polished edition are separate
installed copies. The original theme's `eza/` symlink points here. Polished uses
its own eza copy.

Historical settings and artwork are documented in
[the pre-4.6 archive](reconciliation-history/2026-12-05/README.md).
The earlier September reconciliation archive remains intact. Git history is the
authoritative record of earlier palettes and releases.

[pre46]: reconciliation-history/2026-12-05/THEME-STATUS.pre-4.6.md
