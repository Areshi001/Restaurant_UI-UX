# Komorebi Kitchen

A premium restaurant landing page for a fictional Japanese-fusion dining experience in Dhaka. Built as a UI/UX showcase with cinematic video backgrounds, smooth animations, and a warm, earthy design language.

**Live Demo:** [restaurant-ui-ux-beta.vercel.app](https://restaurant-ui-ux-beta.vercel.app)

---

## Features

- **Cinematic Hero Section** — Full-screen video background with parallax overlay and elegant typography
- **Animated Navigation** — Frosted-glass navbar with smooth scroll behavior
- **Menu Showcase** — Video-strip menu section with hover effects and ambient food visuals
- **Reservation CTA** — Prominent call-to-action with pill-style button
- **Responsive Design** — Fully responsive layout optimized for mobile and desktop
- **Custom Typography** — Cormorant Garamond (display), Noto Serif (serif), DM Sans (body)
- **Warm Color Palette** — Cream, amber, brown, and muted earth tones inspired by Japanese aesthetics
- **Video Backgrounds** — Embedded MP4 loops for ramen, steak, dumplings, tea pour, and more

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Structure and semantic markup |
| CSS3 | Custom properties, flexbox, grid, animations |
| Google Fonts | Typography (Cormorant Garamond, DM Sans, Noto Serif) |
| MP4 Video | Cinematic background loops |

## Project Structure

```
Restaurant_UI-UX/
├── index.html              # Main landing page
├── komorebi_kitchen.html   # Alternate/backup page
├── First_Video.mp4         # Hero section background video
├── Menu_Loop.mp4           # Menu section ambient video
├── Ramen.mp4               # Food showcase video
├── Steak.mp4               # Food showcase video
├── Dumpling.png            # Food photography
├── Pancake.png             # Food photography
├── Tea_Pour.mp4            # Tea preparation video
└── Restaurant_close.mp4    # Closing/ambiance video
```

## Design Philosophy

The name *Komorebi* (木漏れ日) refers to the Japanese word for sunlight filtering through tree leaves — capturing the warm, intimate atmosphere the design aims to evoke.

- **Earth tones** create warmth and appetite appeal
- **Video loops** replace static imagery for a living, breathing page
- **Generous whitespace** and serif typography signal premium positioning
- **Frosted-glass nav** provides modern glassmorphism without sacrificing readability

## Local Development

No build tools required — this is pure HTML/CSS:

```bash
npx serve .
# or
python -m http.server 8000
```

## Deployment

Deployed on Vercel. Any static hosting platform works (Netlify, GitHub Pages, Vercel).

## License

MIT
