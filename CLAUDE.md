# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static single-page website for **Linlithgow Strength Coach — Jason Haggart**. No framework, no build step, no dependencies. Open `index.html` directly in a browser to preview.

## File structure

| File | Purpose |
|---|---|
| `index.html` | Entire site — all sections in one file |
| `styles.css` | All styles — CSS variables, layout, responsive |
| `images/logo.jpg` | Hero logo (uses `mix-blend-mode: screen` to dissolve dark background) |
| `images/jason.jpg` | About section portrait |

## Design system

Defined in `:root` in `styles.css`:
- `--bg` `#0d0d0d` / `--grey` `#1a1a1a` / `--grey-mid` `#2a2a2a` — dark backgrounds
- `--red` `#C0392B` / `--red-dark` `#922b21` — accent colour
- `--cream` `#F0EAD6` — primary text
- `--border` `#333` — borders and dividers
- Fonts: **Metal Mania** (hero title only), **Oswald** (headings/nav), **Roboto** (body) — loaded from Google Fonts

Sections alternate between `var(--bg)` and `var(--grey)` backgrounds: `#hero` (radial gradient), `#about` grey, `#services` bg, `#gallery` grey, `#contact` grey. Dividers between sections use `.divider` with a `⚡` icon and red horizontal rules.

## Page sections (in order)

`#hero` → `#about` → `#services` → `#gallery` → `#contact`

Nav links use `onclick="closeMenu()"` for the mobile hamburger. Three inline JS functions at the bottom of `index.html`: `toggleMenu()`, `closeMenu()`, and a `document` click listener that closes the menu on outside click.

## Dead CSS (don't rely on these)

These selectors exist in `styles.css` but have no matching HTML elements:
- `#instagram` — CSS targets this ID but the section uses `id="gallery"`
- `.nav-brand` — defined but no element uses this class
- `.instagram-embed-placeholder` — placeholder styling for a removed dev state

## Pending: Instagram feed (Gallery section)

The `#gallery` section currently shows a fallback Instagram follow button. To activate the live feed:
1. Set up a widget at [behold.so](https://behold.so) connected to `@linlithgowstrengthcoach`
2. Paste the Behold `<div>` + `<script>` embed code into `index.html` where the comment reads `<!-- INSTAGRAM FEED EMBED: paste Behold code here -->`

## CSS notes

- `.gallery-grid` styles in `styles.css` are currently unused (the static photo grid was replaced by the Instagram embed) — safe to remove if tidying up
- Responsive breakpoints: 900px (two-column services/contact), 768px (mobile nav), 480px (single-column)
- `clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%)` is used on CTA buttons for a parallelogram bevel effect
