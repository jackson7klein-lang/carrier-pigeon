# Carrier Pigeon — Design System

The look of the Carrier Pigeon brand, in one place. Use this when making anything new
(pages, posts, emails, slides) so it all matches the website.

## Logo

![Carrier Pigeon logo](carrier-pigeon-logo.png)

| File | What it is | Use it for |
|---|---|---|
| `carrier-pigeon-logo.png` | Full logo: envelope + name (original, with white space around it) | The master file to keep |
| `carrier-pigeon-logo-transparent.png` | Full logo, trimmed, see-through background | The website header and footer; anywhere on a white or light background |
| `carrier-pigeon-icon.png` | Envelope only, see-through background | Small spaces: browser tab icon, social profile picture, app icon |

**How the logo is built** (so it can be rebuilt as live text, like on the website):

- Envelope icon on the left, the words **CARRIER PIGEON** on the right.
- Words: Montserrat, Bold (700), all capitals, letter spacing 0.02em, color `#0F5C54`.
- The envelope is about 2.2× as tall as the text size (2.9× the height of the capital letters).
- Space between envelope and words: about half the text size (0.45em).
- Website sizes: 20px text in the header (15px on phones), 15px in the footer.

**Please don't:** stretch or squish it, change its colors, add shadows, or put it on a busy photo.
Keep some empty space around it, at least the height of the capital letters.

## Colors

| Name | Hex | Used for |
|---|---|---|
| Logo teal | `#0F5C54` | Logo words |
| Deep teal | `#0C5D56` | Dark backgrounds, icons, text on mint |
| Teal (main accent) | `#0D9488` | Buttons, links, checkmarks, small labels |
| Mint | `#CCFBF1` | Soft highlights, text on dark teal |
| Indigo | `#6D5BE0` | Gradients only |
| Purple | `#A855F7` | Gradients only |
| Ink | `#09090B` | Main text |
| Grey text | `#3F3F46` | Body text, menu links |
| Line grey | `#E4E4E7` | Borders and dividers |
| White | `#FFFFFF` | Page background |

**Gradients**

- Top strip: left to right — `#0C5D56` → `#0D9488` (35%) → `#6D5BE0` (72%) → `#A855F7`.
- "Get started" block: teal base (`#0C5D56` → `#0D9488`, diagonal) with a soft purple glow
  coming in from the right side.

## Fonts

| Font | Used for |
|---|---|
| **Montserrat** Bold, all caps | Logo only |
| **Plus Jakarta Sans** | Headings |
| **Geist** | Body text, buttons |
| **Geist Mono** | Small technical labels |

All four are free from Google Fonts.

## Icons

`how-it-works-icons.webp` holds the four "How it works" icons: envelope, checkbox,
speech bubble and clipboard. Style: thick deep-teal outlines, slightly tilted,
with small mint "motion" lines. New icons should follow the same style.
