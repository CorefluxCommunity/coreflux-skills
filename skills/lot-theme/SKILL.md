---
name: lot-theme
description: "Writing a LoTV DEFINE THEME - design tokens for colours, type and spacing, EXTENDS inheritance, WHEN MODE light / dark, DEFINE THEME_VARIANT, and deploying with add_theme."
---

# Writing a DEFINE THEME

A theme sets the design tokens LoTV panels use.

```
DEFINE THEME "PlantDark"
    SET PRIMARY WITH "#f97316"
    SET SECONDARY WITH "#fb923c"
    SET SUCCESS WITH "#22c55e"
    SET WARNING WITH "#f59e0b"
    SET CRITICAL WITH "#ef4444"
    SET BACKGROUND WITH "#0a0a0f"
    SET SURFACE WITH "#111118"
    SET FOREGROUND WITH "#fafafa"
    SET FONT_FAMILY WITH "'Inter', sans-serif"
```

- The theme name is quoted. Each token is `SET <TOKEN> WITH "<value>"`, indented 4 spaces.
- Always quote the value. An unquoted value stops at the first space.
- A token becomes a CSS variable: `PRIMARY` → `--primary`, `FONT_SIZE_SM` → `--font-size-sm`.

## Tokens

- Colours: `PRIMARY`, `SECONDARY`, `ACCENT`, `SUCCESS`, `WARNING`, `CRITICAL`, `INFO`,
  `RUNNING`, `STOPPED`, `FAULT`, `MAINTENANCE`, `STANDBY`, `DISABLED`.
- Surfaces: `BACKGROUND`, `SURFACE`, `SURFACE_ELEVATED`, `CARD`, `BORDER`, `DIVIDER`,
  `FOREGROUND`, `FOREGROUND_MUTED`, `FOREGROUND_SUBTLE`.
- Type: `FONT_FAMILY`, `FONT_FAMILY_DISPLAY`, `FONT_FAMILY_MONO`, `FONT_SIZE_XS` … `FONT_SIZE_5XL`,
  `FONT_WEIGHT_LIGHT` … `FONT_WEIGHT_BOLD`.
- Spacing and shape: `SPACING_0` … `SPACING_16`, `RADIUS_SM` … `RADIUS_FULL`.
- Effects: `SHADOW_SM` … `SHADOW_2XL`, `GLOW_PRIMARY`, `TRANSITION_FAST`.

## EXTENDS

```
DEFINE THEME "PlantBase"
    SET PRIMARY WITH "#f97316"
    SET BACKGROUND WITH "#0a0a0f"

DEFINE THEME "PlantBlue" EXTENDS "PlantBase"
    SET PRIMARY WITH "#3b82f6"
```

The child keeps every parent token it does not set. Deploy the parent first, or put it before
the child in the same call.

## Light and dark: WHEN MODE

```
DEFINE THEME "Adaptive"
    SET MODE "auto"
    SET SYSTEM_PREFERENCE true
    SET PRIMARY WITH "#f97316"

    WHEN MODE "light"
        SET BACKGROUND WITH "#ffffff"
        SET FOREGROUND WITH "#18181b"

    WHEN MODE "dark"
        SET BACKGROUND WITH "#0a0a0f"
        SET FOREGROUND WITH "#fafafa"
```

`MODE` is `"auto"`, `"light"` or `"dark"`. Tokens outside `WHEN MODE` apply to both.

## Component variants

```
DEFINE THEME_VARIANT "gauge:industrial"
    SET TRACK_COLOR WITH "var(--surface)"
    SET GLOW_ON_THRESHOLD WITH true
```

The name is `"<component>:<variant>"`.

## Deploy

`add_theme` (command `-addTheme`) deploys one or more `DEFINE THEME` / `DEFINE THEME_VARIANT`
blocks; `deploy_lot` does not take themes. It is a write, so it is refused in Insight mode, and a
DEFINE AGENT cannot deploy a theme. A panel's `WITH THEME` takes only `"light"` or `"dark"`.

## Common mistakes

| WRONG | RIGHT |
| --- | --- |
| `SET FONT_FAMILY WITH 'Inter', sans-serif` | `SET FONT_FAMILY WITH "'Inter', sans-serif"` |
| `SET PRIMARY #f97316` | `SET PRIMARY WITH "#f97316"` |
| child theme deployed before its parent | parent first, or earlier in the same call |
| `WITH THEME "PlantDark"` on a panel | `WITH THEME "dark"` |

Next: `lot-core`, `lot-panel` · Full reference: `lot-themes-reference`
