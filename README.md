# Kalaread Consulting — website

Static, dependency-free homepage for Kalaread Consulting, the new cybersecurity company. Plain HTML, CSS and JavaScript: no build step.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server, for example:

```sh
npx serve .
```

## Deploy

Works as-is on GitHub Pages (Settings → Pages → deploy from `main`, root), Netlify, Cloudflare Pages or any static host.

## Structure

| Path | What it is |
|---|---|
| `index.html` | The homepage: hero, approach, capabilities, method, work & research, contact |
| `assets/css/style.css` | All styles. Colours and fonts are tokens at the top (`:root`) |
| `assets/js/main.js` | Scroll reveals, typing effects, navigation state, active method step |
| `assets/img/mark.svg` | Favicon / mark |

## Design system

- **Palette:** `#090A0A` background, `#141515` / `#1C1D1D` surfaces, `#F2F2EF` text, `#929592` secondary text, `#EDEDE8` light sections, `#D6E34A` accent (signals only).
- **Type:** Geist for text, Geist Mono for labels, metadata and section numbers (Google Fonts).
- **Motion:** reveals on scroll, slow hero drift, one parallax band. Everything is disabled under `prefers-reduced-motion`.

## Before going live

- [ ] **Name.** "Kalaread Consulting" is the chosen name (changed from Durendal Labs on 01/12/2026). Before announcing it or filing the trademark, check prior rights in the EU and Italy (EUIPO, WIPO Global Brand Database, Italian business register) and confirm the domains.
- [x] **Contact.** The closing link (`data-contact` in `index.html`) opens the booking page at cal.com/kalaread-consulting in a new tab.
- [ ] **Case studies.** The work section shows only public research and environment profiles. Client cases can be added only with the client's written consent, anonymised, without prices, contract values or architecture details.
- [ ] **Imagery.** Photos are hot-linked from Unsplash (Unsplash License, free for commercial use). Replace them with self-hosted or commissioned photography before launch; see the list below.
- [ ] **Facts.** The 48-hour External Perimeter Test and CVE-2025-49618 are the only specific claims on the page. No prices are shown on the site. Keep any new figure verifiable.

## Image credits (Unsplash)

| Section | Photo ID |
|---|---|
| Hero, rack cabling | `photo-1683322499436-f4383dd59f5a` |
| Approach, network switch | `photo-1680691257251-5fead813b73e` |
| Watch tile, server rack | `photo-1762163516269-3c143e04175c` |
| Work, research: cloud router | `photo-1691435828932-911a7801adfb` |
| Work, code-review engine: silicon wafer | `photo-1587845323226-bad89242c735` |
| Work, software houses: code on a laptop | `photo-1489875347897-49f64b51c1f8` |
| Work, large organisations: switch ports | `photo-1682559736721-c2e77ff4c650` |
| Contact, Earth at night from orbit | `photo-1451187580459-43490279c0fa` |

All images are shown in greyscale through CSS filters; the originals are untouched.

## Logo

Mark: **Cut K**, a solid geometric K split by one diagonal cut (48-unit grid, the gap is a real mask so it works on any background).

| File | Use |
|---|---|
| `assets/img/logo/kalaread-mark-light.svg` | Mark on dark backgrounds |
| `assets/img/logo/kalaread-mark-dark.svg` | Mark on light backgrounds |
| `assets/img/logo/kalaread-lockup-light.svg` | Mark + name, dark backgrounds |
| `assets/img/logo/kalaread-lockup-dark.svg` | Mark + name, light backgrounds |
| `assets/img/mark.svg` | Favicon |
| `assets/img/logo/png/kalaread-avatar-dark.png` / `-light.png` | Profile pictures (1024 px, safe for round crops) |
| `assets/img/logo/png/kalaread-mark-dark.png` / `-light.png` | Mark, transparent, with margins (1024 px) |
| `assets/img/logo/png/kalaread-lockup-dark.png` / `-light.png` | Mark + name, transparent (2560×560) |
| `assets/img/logo/png/kalaread-lockup-on-dark.png` / `-on-light.png` | Mark + name on a solid background (2560×560) |

The SVG marks are drawn edge to edge; use the PNGs, which carry margins, wherever an app crops or rounds the image.

The lockups set the name in Geist as live text; convert it to outlines in a vector editor before sending to print. The mark has not been checked against existing trademarks.
