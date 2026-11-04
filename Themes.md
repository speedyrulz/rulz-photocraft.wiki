# Themes

The app comes with 16 themes. New installs start on **RulZ Dark**, built from the colors of the RulZ AI Tools Suite. If you already had a theme saved, it stays as it was.

## Change the theme

Use **Window › Theme** to pick one, or to follow your system's light or dark setting.

**Edit › Preferences › Interface** has the same choices, plus a separate pick for your light theme and your dark theme.

## The themes

| Dark | Light |
|---|---|
| RulZ Dark | RulZ Light |
| Pro (Dark) | Pro (Light) |
| Pro (Medium Gray) | Pro (Light Gray) |
| Studio (Dark) | Studio (Light) |
| Adwaita (Dark) | Adwaita (Light) |
| Breeze Dark | Breeze Light |
| Soft Dark | Soft Light |
| Solarized Dark | Classic |

## For developers

Theme colors live in `theme::Tokens` in [`crates/ui-egui/src/theme.rs`](https://github.com/speedyrulz/rulz-photocraft/blob/main/crates/ui-egui/src/theme.rs), and [`docs/ui-design.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/ui-design.md) covers the design system.

In debug builds you can try colors without recompiling. Save overrides to a JSON file, then start the app with `PHOTOCRAFT_THEME_FILE=tokens.json`:

```json
{ "card": "#323232", "tab_strip": "#262626", "accent": "#378ef0", "radius": 4 }
```

The app picks up changes each time you save the file.

The RulZ name and logo aren't covered by the code license. See the [logo notice](https://github.com/speedyrulz/rulz-photocraft/blob/main/assets/rulz/LOGO-NOTICE.md).
