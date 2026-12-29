# Big Dipper

A quiet night-sky theme for [Obsidian](https://obsidian.md), in dark and light.

Nothing glows and nothing moves. The sky stays at the edges, drawn in thin lines, so your notes keep the middle.

![Big Dipper in dark and light](screenshot.png)

## What it changes

- **File list**: the Big Dipper, placed from real star coordinates, sits below your last file. It never covers a file name.
- **Note corner**: small orbits that shrink in narrow panes.
- **Headings**: a soft band for H2 and a sparkle before H3.
- **Tables**: one calm fill with clear grid lines.
- **Callouts**: a faint drawing that changes with the kind of callout.
- **Bullets, dividers, end of note**: stars and a ringed planet.

| Dark | Light |
| --- | --- |
| ![Dark](dark.png) | ![Light](light.png) |

## Install

In Obsidian, open **Settings → Appearance → Themes → Manage**, search for "Big Dipper", then select **Install and use**.

To install by hand, put `theme.css` and `manifest.json` in `.obsidian/themes/Big Dipper/`, then choose the theme in **Settings → Appearance**.

## Make it yours

Every color and drawing is a variable that starts with `--bd-`. For example, this snippet turns off the corner orbits:

```css
.theme-dark, .theme-light { --bd-i-corner: none; }
```

## Good to know

- No remote fonts, images or scripts. Everything is inside `theme.css`.
- The end-of-note mark and the quote pattern appear in Reading view only.

## Credits

Most small icons come from [Lucide](https://lucide.dev) (ISC License; some derived from Feather, MIT License). See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## License

[MIT](LICENSE)
