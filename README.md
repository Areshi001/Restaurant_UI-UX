# Komorebi Kitchen

A premium restaurant landing page concept for a fictional Japanese-fusion dining experience in Dhaka. This repo is a focused frontend design piece built to communicate atmosphere, elegance, and brand tone through motion and layout.

**Live Demo:** [restaurant-ui-ux-beta.vercel.app](https://restaurant-ui-ux-beta.vercel.app)  
**Status:** UI showcase  
**Stack:** HTML, CSS, Google Fonts, embedded media  
**Focus:** Brand presentation, landing-page polish, hospitality UI

## Why this project

Restaurant websites often feel templated or visually flat. Komorebi Kitchen explores how video-led storytelling, warm typography, and careful spacing can make a single-page hospitality site feel premium and memorable.

## Core capabilities

- Full-screen cinematic hero section
- Frosted-glass navigation and smooth-scroll behavior
- Video-led menu and ambience presentation
- Responsive single-page layout with strong visual hierarchy

## Architecture list

1. Entry layer
   a. Main landing page in `index.html`  
   b. Alternate page variant in `komorebi_kitchen.html`
2. Media layer
   a. Hero and menu background videos  
   b. Supporting food imagery and ambience clips
3. Presentation layer
   a. Typography pairings for display, serif, and body text  
   b. Warm palette, spacing, and glassmorphism-inspired surfaces
4. Delivery layer
   a. Static hosting on any HTML-friendly platform  
   b. No build process required

## Implementation diagram

```mermaid
flowchart LR
    Visitor[Visitor] --> Hero[Hero Section]
    Hero --> Nav[Animated Navigation]
    Hero --> Menu[Menu Showcase]
    Menu --> Media[Food Videos + Images]
    Nav --> CTA[Reservation CTA]
    Media --> Style[HTML + CSS Styling System]
    CTA --> Style
    Style --> Page[Responsive Landing Page]
```

## Project structure

```text
Restaurant_UI-UX/
├── index.html
├── komorebi_kitchen.html
├── First_Video.mp4
├── Menu_Loop.mp4
├── Ramen.mp4
├── Steak.mp4
├── Tea_Pour.mp4
├── Dumpling.png
├── Pancake.png
└── Restaurant_close.mp4
```

## Design goal

The project aims to evoke warmth, appetite, elegance, and a cinematic sense of place. The use of serif display type, earthy tones, and looping food imagery is deliberate: the page is trying to feel like an invitation, not a menu dump.

## Run locally

```bash
npx serve .
```

## What this demonstrates

- Frontend taste and presentation quality
- Motion used to support brand storytelling
- Strong hierarchy in a single-page layout
- A portfolio-ready hospitality concept site
