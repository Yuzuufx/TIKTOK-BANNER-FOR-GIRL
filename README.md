[README.md](https://github.com/user-attachments/files/36811753/README.md)
# Ajiningg 1470×672 Banner Studio

A single-file HTML banner studio for creating animated, Japanese-inspired pink and purple banners. It includes five romantic visual scenes, customizable text and ribbons, visual effects, and an OBS-ready HTML export.

## Features

- **1470 × 672 canvas** designed for a wide banner layout.
- **Two color themes:** Pink and Purple.
- **Three backdrop modes:** Vibrant Light, Velvet Dark, and Transparent BG.
- **Five animated scenes:** Sakura, Flowery, Rainy, Love, and Dream.
- **Custom text fields:** name, Japanese text, top stamp, top subtitle, bottom badge prefix, and top/bottom ribbon text.
- **Three ribbon styles:** Satin Lace, Pearl Trim, and Double Wave.
- **Visual effects:** Japanese text layers, full-bleed scene artwork, canvas particles, diagonal sparkle slash, polka shimmer texture, camera pop shake, and soft bloom flash.
- **Animation controls:** automatic scene loop, scene locking, cut-speed adjustment, impact effect, and loop restart.
- **OBS support:** export a standalone HTML banner and copy URL query parameters for configuration overrides.

## Getting Started

1. Download or clone this repository.
2. Open `ajiningg-1470x672-banner-studio.html` in a modern desktop browser.
3. Customize the theme, backdrop, text, scene, ribbon, and effects using the studio controls.
4. Use the preview to check the result.
5. Select **Download Ready 1470×672 OBS HTML** to export a standalone banner for OBS.

No build step, package installation, or development server is required for normal local use.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `1`–`5` | Lock the corresponding scene |
| `0` or `Space` | Return to automatic scene rotation |
| `T` | Toggle Pink and Purple themes |
| `R` | Cycle through ribbon styles |

Keyboard shortcuts are ignored while typing in an input, select, or textarea field.

## OBS Browser Source

1. Open OBS Studio.
2. Add a **Browser** source to your scene.
3. Use the exported standalone HTML file as the local file.
4. Set the source dimensions to **1470 × 672**.
5. Adjust the source position and scale to fit your stream layout.

The exported file is intended to run independently of the editor interface. If you use externally hosted fonts, an internet connection may be needed for those fonts to load; fallback fonts are defined in the page.

## URL Configuration Overrides

The studio can copy a query string for use as an OBS override. The HTML recognizes these parameters:

| Parameter | Purpose |
| --- | --- |
| `name` | Main name text |
| `jpText` | Japanese text |
| `topStamp` | Top stamp text |
| `topSub` | Top subtitle |
| `botPrefix` | Bottom badge prefix |
| `ribbonTop` | Top ribbon text |
| `ribbonBot` | Bottom ribbon text |
| `theme` | Color theme |
| `backdrop` | Backdrop mode |
| `ribbonStyle` or `ribbon` | Ribbon style |
| `cutMs` | Scene cut interval in milliseconds (500–6000) |
| `style` | Scene selection (0–5; 0 uses automatic rotation) |
| `intensity` | Background intensity (0.3–1.6) |

Example:

```text
?name=Ajiningg&theme=purple&backdrop=dark&style=1
```

Use **Copy URL Query String (OBS Override)** in the studio to copy the current settings rather than building the query manually.

## Project Structure

This project is intentionally distributed as one HTML file:

- HTML provides the studio interface and banner markup.
- CSS defines the themes, layout, typography, ribbons, scene styling, and animations.
- JavaScript controls the scene engine, configuration, animation loop, effects, keyboard shortcuts, and OBS export.

## Requirements

- A modern browser with JavaScript enabled.
- OBS Studio with Browser Source support (for streaming use).
- Internet access only if you want the externally hosted Google Fonts to load; local fallback fonts are included.

## Notes

- The banner's design canvas is fixed at **1470 × 672 pixels**. The studio preview may scale to fit the available screen space.
- Transparent backdrop mode is available in the editor and export.
- The automatic scene loop can be paused on a specific scene using keys `1`–`5` or the scene controls.
