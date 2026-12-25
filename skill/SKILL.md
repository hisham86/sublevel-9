---
name: sublevel-9
description: Style pages, dashboards, slides, posters and animations with Sublevel 9, a NERV-inspired retro sci-fi command-centre design system. Use when the user says Sublevel 9, NERV style, Evangelion style, command centre or control room.
---

# Sublevel 9

A 1995 command-centre look: true black, amber signage, terminal green, wireframe cyan, alarm red.

## Steps

1. Read `references/brand.md` for the rules on colour, voice and themes.
2. For a web page, copy `assets/starter.html` and replace its content. Keep the CSS inline so the page is one file. For an existing page, inline `assets/sublevel-9.css` and add the Google Fonts link from the starter.
3. Read `references/components.md` for the markup of each part you need. Use those classes before writing new CSS.
4. For slides, images or video, take colours, fonts and spacing from the top of `assets/sublevel-9.css`, and draw the hex field as outlined honeycomb cells.

## Rules

- Default theme is `command`. Use `blueprint` for maps and technical views, and `red-alert` only for a real emergency.
- `nominal`, `caution` and `alert` show status only. One alert per screen.
- English leads, with short, correct Japanese captions. Leave a caption out if unsure of the translation.
- No text below 14px. Status always has a word as well as a colour.
- Use real data, or label it as sample data.
- Respect reduced motion. Never flash large areas.
- NERV style means the palette, type and mood. Leave out the NERV name and logo, and any character or exact screen from the series.

## Check before finishing

Works at 400px wide with no sideways scroll; one decorative hex field; one primary action per panel; no hard-coded colours.
