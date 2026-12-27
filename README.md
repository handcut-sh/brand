# Handcut Brand Assets

Canonical brand marks, color tokens, and media guidelines for [**Handcut**](https://handcut-sh.github.io/) and its open-source desktop tools.

## The Handcut Mark

A single circle sliced cleanly along one 60° cut, with the two halves shifted along the kerf.

<table>
  <tr>
    <th align="center">Original</th>
    <th align="center">Monochrome Ink</th>
    <th align="center">Dark Avatar</th>
    <th align="center">Light Avatar</th>
  </tr>
  <tr>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="handcut/svg/handcut-original-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="handcut/svg/handcut-original-light.svg">
        <img src="handcut/svg/handcut-original-light.svg" width="96" alt="Handcut Original">
      </picture>
    </td>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="handcut/svg/handcut-mono-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="handcut/svg/handcut-mono-light.svg">
        <img src="handcut/svg/handcut-mono-light.svg" width="96" alt="Handcut Monochrome Ink">
      </picture>
    </td>
    <td align="center">
      <img src="handcut/png/handcut-avatar-dark-512.png" width="96" alt="Handcut Dark Avatar">
    </td>
    <td align="center">
      <img src="handcut/png/handcut-avatar-light-512.png" width="96" alt="Handcut Light Avatar">
    </td>
  </tr>
</table>

### Variants

| Variant | SVG | 512×512 PNG (Transparent) | 512×512 PNG (Avatar / Solid BG) |
|---|---|---|---|
| **Original (Dark BG)** | [`handcut-original-dark.svg`](handcut/svg/handcut-original-dark.svg) | [`handcut-original-dark-512.png`](handcut/png/handcut-original-dark-512.png) | [`handcut-avatar-dark-512.png`](handcut/png/handcut-avatar-dark-512.png) |
| **Original (Light BG)** | [`handcut-original-light.svg`](handcut/svg/handcut-original-light.svg) | [`handcut-original-light-512.png`](handcut/png/handcut-original-light-512.png) | [`handcut-avatar-light-512.png`](handcut/png/handcut-avatar-light-512.png) |
| **Original (Adaptive Favicon)** | [`handcut-original-adaptive.svg`](handcut/svg/handcut-original-adaptive.svg) | — | — |
| **Monochrome Ink (Dark BG)** | [`handcut-mono-dark.svg`](handcut/svg/handcut-mono-dark.svg) | [`handcut-mono-dark-512.png`](handcut/png/handcut-mono-dark-512.png) | [`handcut-avatar-mono-dark-512.png`](handcut/png/handcut-avatar-mono-dark-512.png) |
| **Monochrome Ink (Light BG)** | [`handcut-mono-light.svg`](handcut/svg/handcut-mono-light.svg) | [`handcut-mono-light-512.png`](handcut/png/handcut-mono-light-512.png) | [`handcut-avatar-mono-light-512.png`](handcut/png/handcut-avatar-mono-light-512.png) |
| **Monochrome (`currentColor`)** | [`handcut-mono-currentcolor.svg`](handcut/svg/handcut-mono-currentcolor.svg) | — | — |

> Avatar PNGs place the mark at 75% of the frame with a solid `#111214` / `#fbfbfa` ground so circular avatar crops (GitHub, X, Discord) never clip the edges.

## Design System & Color Tokens

Machine-readable tokens live in [`tokens.json`](tokens.json) and are implemented as reusable Astro + Tailwind v4 components in [`handcut-sh/site-kit`](https://github.com/handcut-sh/site-kit).

| Surface / Product | Light | Dark |
|---|---|---|
| **Handcut Background** | `#fbfbfa` | `#111214` |
| **Handcut Primary Ink** | `#111214` | `#f3f3ef` |
| **Handcut Secondary Half** | `#85857e` | `#8f9097` |
| **Shinku 真紅 Accent** | `#b81128` | `#d91c36` / `#ff6456` |
| **Tenon Accent** | `#0f7a6f` | `#14877a` / `#3cc2b0` |

## Typography & Texture

- **Display & UI:** Geist Variable
- **Labels & Code:** Geist Mono Variable (uppercase micro-labels, `0.14em` tracking)
- **Layout:** Ruled hairline grid with `+` registration crosshairs and ordered Bayer 8×8 dither textures.

## Products

### Shinku 真紅

<table>
  <tr>
    <th align="center">Original</th>
    <th align="center">Monochrome Ink</th>
    <th align="center">App Tile</th>
  </tr>
  <tr>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="products/shinku/svg/shinku-original-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="products/shinku/svg/shinku-original-light.svg">
        <img src="products/shinku/svg/shinku-original-light.svg" width="80" alt="Shinku Original">
      </picture>
    </td>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="products/shinku/svg/shinku-mono-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="products/shinku/svg/shinku-mono-light.svg">
        <img src="products/shinku/svg/shinku-mono-light.svg" width="80" alt="Shinku Monochrome Ink">
      </picture>
    </td>
    <td align="center">
      <img src="products/shinku/png/shinku-tile-512.png" width="80" alt="Shinku App Tile">
    </td>
  </tr>
</table>

- [**Shinku 真紅**](https://handcut-sh.github.io/shinku/) — Native disk usage analyzer & cleaner (`handcut-sh/shinku`) · [`svg/`](products/shinku/svg) · [`png/`](products/shinku/png)
### Tenon

<table>
  <tr>
    <th align="center">Original</th>
    <th align="center">Monochrome Ink</th>
    <th align="center">App Tile</th>
  </tr>
  <tr>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="products/tenon/svg/tenon-original-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="products/tenon/svg/tenon-original-light.svg">
        <img src="products/tenon/svg/tenon-original-light.svg" width="80" alt="Tenon Original">
      </picture>
    </td>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="products/tenon/svg/tenon-mono-dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="products/tenon/svg/tenon-mono-light.svg">
        <img src="products/tenon/svg/tenon-mono-light.svg" width="80" alt="Tenon Monochrome Ink">
      </picture>
    </td>
    <td align="center">
      <img src="products/tenon/png/tenon-tile-512.png" width="80" alt="Tenon App Tile">
    </td>
  </tr>
</table>

- [**Tenon**](https://handcut-sh.github.io/tenon/) — GPU-accelerated Git client (`handcut-sh/tenon`) · [`svg/`](products/tenon/svg) · [`png/`](products/tenon/png)
