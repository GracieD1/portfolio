# Design Document

## Concept

A Win95 desktop interface serving as an interactive portfolio. The metaphor allows playful engagement — icons, draggable windows, floating elements — while delivering real content about Gracie's experience in creative content strategy and marketing.

## Key Design Decisions

### Win95 Aesthetic

- **Color palette:** `#000DCC` (accent blue), `#000066` (active blue), `#C0C0C0` (titlebar), `#F4F1EB` (beige background)
- **Window chrome:** 3D outset/inset borders, titlebar with system buttons, drag-to-move behavior
- **Rough-edge filter:** SVG `feTurbulence` + `feDisplacementMap` for hand-drawn, imperfect edges
- **Grid background:** Subtle dotted grid matching the grid-size variable, mimicking CRT/LCD pixel feel

### Layout

- **Desktop icons:** Positioned freely with pixel-accurate positioning (`left`, `top`)
- **Windows:** Absolutely positioned, draggable, z-index stacking on click
- **IG Gallery:** 3-column scrollable grid, tilted cards with hover animations
- **Campaigns:** Horizontal scrollable cards with detail popup modals
- **Tools/Poster:** Single-click toggles floating on the right side

### Boot Screen

- Light beige background matching the desktop theme
- 3D inset progress bar with animated blue stripes
- "Please wait..." text in theme blue
- Ease-out animation ~1s → fade out → desktop reveals

### Profile Window (About Me)

- Full-screen overlay with Win95 window chrome
- Typewriter effect on the greeting title
- Bio + photo layout (left text, right framed photo)
- Experience section with year-filtered card carousel
- Campaign detail modals with tabbed content

### Interactions

- **Window dragging:** Click titlebar to drag, z-index promotion on focus
- **Hover transforms:** Windows tilt on hover (`rotate(-8deg)`) with smooth transitions
- **Icon tooltips:** Desktop icons reveal labels on hover
- **Close buttons:** Each window/modal has a close button, profile has "Back to Desktop"

## Content Structure

### Desktop Icons
| Icon | Action |
|------|--------|
| Hi.exe | Opens profile window (About Me) |
| IG Gallery | Opens Instagram content gallery |
| Campaigns | Opens campaign showcase |
| Tools | Opens tools & skills panel |
| Poster | Opens creative poster |

### Profile Sections
1. Greeting + Typewriter intro
2. Bio (experience summary in Chinese)
3. Photo frame
4. Experience timeline (2022–2026, year-filtered cards)
5. Campaign detail popups (京东生鲜嘉年华)

### Hidden / Legacy
- 神仙杯 campaign — hidden (commented out, preserves restore capability)

## Photo

- Framed at 234×312 (3:4 aspect ratio matching source)
- `object-fit: cover` to fill frame without distortion
- Compressed JPEG (~200KB, quality 92)

## Hosting

- **Server:** Nginx on Ubuntu VPS
- **Domain:** gracie.wjrzm.com (port 8999)
- **GitHub:** https://github.com/GracieD1/portfolio
