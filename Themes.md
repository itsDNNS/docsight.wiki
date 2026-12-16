# Themes

DOCSight's look is defined by theme modules: sets of CSS design tokens for a dark and a light mode. Pick a theme in **Settings > Appearance and language**; changes apply instantly with a live preview and no restart.

## Built-in themes

| Theme | Description |
|---|---|
| **Graphite** | Calm graphite surfaces with a steel blue accent. Default since `v2026-10-08.1`. |
| **Classic** | The original DOCSight charcoal and purple design. Default up to `v2026-09-16.1`. |
| Amber Terminal | Warm amber on black, classic CRT monitor style |
| Catppuccin Mocha | Creamy mauves and blue-greens inspired by the Catppuccin palette |
| Doom | Dark reds, lava orange and brimstone |
| Dracula | Electric purples and candy accents inspired by Dracula |
| GameBoy | The four green shades of the original Game Boy LCD |
| Gruvbox | Warm retro earth tones inspired by Gruvbox |
| Matrix | Phosphor green on black |
| Nord | Cool arctic blue palette |
| Ocean | Deep navy with teal and cyan accents |
| One Dark | Balanced charcoal blues inspired by the One Dark and One Light pair |
| SynthWave | Neon pink and cyan on deep violet |
| Tokyo Night | Cool midnight blues with neon highlights |
| Tribu | Glass-morphism design with a void-dark palette and amethyst accents |

Graphite is used whenever no theme has been chosen yet. Installations that already saved a theme keep it.

Graphite sets DM Sans as its interface font. DM Sans and Bricolage Grotesque ship self-hosted with DOCSight; like every other DOCSight asset, the fonts are served from your instance and work offline, and their SIL Open Font License texts ship next to the font files in `app/static/fonts/`.

## Light, dark, and system mode

Every theme has a dark and a light variant. Switch with the **Dark Mode** toggle in the **More** menu or in **Settings > Appearance**.

DOCSight resolves the mode before the first paint in this order:

1. the choice saved in this browser (the toggle stores it per browser),
2. a `theme` value that was explicitly saved in `config.json`,
3. the operating system preference (`prefers-color-scheme`).

Without a saved choice, DOCSight follows the system theme. The setup page, login page, Home, and Settings share the same preference.

## Readability and contrast

- Text colors in all built-in themes meet WCAG 2.2 AA (4.5:1) against their own surfaces in both modes.
- Native controls (date pickers, option lists, autofill) and scrollbars follow the active light or dark mode. The scrollbar thumb is derived from `--muted`, so a theme that sets `--muted` also sets a visible scrollbar.
- UI text stays at a 12 px minimum, and navigation badges and chart axis labels use readable sizes and colors.
- The theme gallery flags themes with **Low text contrast**. A theme is flagged when `--text`, `--text-secondary`, `--muted`, or a status color (`--good`, `--tolerated`, `--warn`, `--crit`) falls below 4.5:1 against any of its opaque `--bg`, `--surface`, `--card`, `--void`, `--elevated`, or `--void-deep` colors in its dark or light mode, or when button text (`--text-on-accent`, white if the theme does not set it) falls below 4.5:1 on `--accent`. Status colors count because callouts, verdicts, and badges use them as text; `--tolerated` is checked as derived when the theme does not set it. Translucent colors are not judged, because their contrast depends on what is underneath.
- Status colors meet 4.5:1 on their surfaces in every built-in theme.
- Button text on the accent color meets 4.5:1 in every built-in theme, on both ends of the button gradient.

**Use system font** in the same Appearance section replaces the theme font with your operating system's default font. This can improve readability, for example over remote desktop (RDP) connections.

## Community themes

**Settings > Appearance** can also browse and install themes from the [DOCSight theme registry](https://github.com/itsDNNS/docsight-themes). Installed community themes appear in the same gallery with a live preview. Activating a theme does not require a restart.

If the theme registry cannot be loaded, the gallery shows *Failed to load registry.* instead of the available themes; **Refresh** tries again. *All available themes are installed* only appears after a successful fetch.

### Theme package format

A theme is a [module](Modules) of type `theme` with a `manifest.json` and a `theme.json`:

```
my-theme/
├── manifest.json
└── theme.json
```

```json
{
  "id": "community.mytheme",
  "name": "My Theme",
  "description": "A custom color scheme for DOCSight",
  "version": "1.0.0",
  "author": "your-github-username",
  "minAppVersion": "2026.3",
  "type": "theme",
  "contributes": {
    "theme": "theme.json"
  }
}
```

`theme.json` must contain non-empty `dark` and `light` objects. Each entry maps a CSS custom property to a string value; an optional `meta` object can describe the theme:

```json
{
  "meta": {"family": "dark-first"},
  "dark": {
    "--bg": "#101316",
    "--surface": "#1c1e22",
    "--elevated": "#26292d",
    "--text": "#ebecee",
    "--text-secondary": "#cdcfd2",
    "--muted": "#aaadb0",
    "--accent": "#8cb4e8",
    "--text-on-accent": "#0f1215",
    "--good": "#8ec495",
    "--warn": "#e2a579",
    "--crit": "#f8958d",
    "--font-sans": "'DM Sans', system-ui, -apple-system, sans-serif"
  },
  "light": {
    "--bg": "#f1f4f7",
    "--surface": "#fbfcfd",
    "--elevated": "#e7eaee",
    "--text": "#1f2225",
    "--text-secondary": "#3d4044",
    "--muted": "#595c61",
    "--accent": "#34629b",
    "--text-on-accent": "#fbfcfc",
    "--good": "#32703e",
    "--warn": "#8e4e12",
    "--crit": "#a13735",
    "--font-sans": "'DM Sans', system-ui, -apple-system, sans-serif"
  }
}
```

These are the core tokens. Set `--text-on-accent` whenever white text is hard to read on your accent color; DOCSight uses white otherwise, and the gallery warns when it falls below 4.5:1. Choose `--good`, `--warn`, and `--crit` so they stay readable as text on your surfaces, because the gallery checks them as well.

Tokens you do not set keep DOCSight's defaults. The built-in themes in [`app/catalogs/builtin_themes.json`](https://github.com/itsDNNS/docsight/blob/main/app/catalogs/builtin_themes.json) list the complete token set, including glass, border, and gradient tokens.

The remaining tokens derive from the core tokens when a theme does not set them, so a theme that only sets the core tokens colors the whole interface:

| Token | Derived from |
|---|---|
| `--void` (page background), `--void-deep` | `--bg`, `--surface` |
| `--card`, `--glass-bg` | `--surface` |
| `--hover`, `--hover-bg` | `--elevated`, `--text` |
| `--accent-hover`, `--accent-muted`, `--amethyst`, `--amethyst-light`, `--amethyst-muted` | `--accent` |
| `--grad-primary` (primary buttons) | `--accent` to `--sapphire` (`--info` unless set) |
| `--glass-border`, `--card-border`, `--input-border` | `--text` |
| `--good-muted`, `--warn-muted`, `--crit-muted`, `--info-muted` | the matching status color |
| `--tolerated` | a mix of `--good` and `--warn` |

Setup and login use the active theme as well.

**Deprecated tokens:** `--text-primary`, `--text-muted`, `--card-bg`, `--success`, `--warning`, `--danger`, `--primary`, and `--border` are aliases of `--text`, `--muted`, `--card`, `--good`, `--warn`, `--crit`, `--accent`, and `--glass-border`. DOCSight's own styles no longer use them. A theme that still sets one keeps working: DOCSight applies the value to the canonical token unless the theme sets that one too. Use the canonical names in new themes.

Theme rules:

- Theme modules may not contribute collectors, routes, publishers, or drivers.
- Values must be strings. Only well-formed custom property names (`--name`) are rendered, and values containing `<`, `>`, `{`, `}`, `;`, `\`, line breaks, or comment markers are dropped, because community themes are rendered into the page's `<style>` element. Quoted font names such as `'DM Sans'` stay valid.
- Only one theme is active at a time. Activating a theme deactivates the previous one.

To build a theme, copy a built-in theme's tokens as a starting point, change the `id`, `name`, and `author`, and install it as a [community module](Modules#installing-community-modules).

## Related

- [Module System](Modules)
- [Configuration](Configuration)
- [PWA and Offline Mode](PWA-and-Offline)
