# Visit Bengaluru — Hometown Homepage

A solo HTML & CSS project showcasing Bengaluru ("The Garden City"). Built as part of **Day 11 & Day 12** of my **#BuildBeforeYouPrompt** daily web development journey, bringing together all the core HTML and CSS fundamentals I learned across earlier mini-projects into one complete website.

## Live Demo
- **Live Website:** [bangalore-hometown-homepage.netlify.app](https://bangalore-hometown-homepage.netlify.app/)

## Project Sections
1. **Hero Section:** Full-width Vidhana Soudha background image with centered title and subtitle styled to match the building's sandstone and granite tones.
2. **Activities Section:** Three curated highlights of Bengaluru arranged side by side using Flexbox:
   - Stroll through Cubbon Park
   - Savor Classic Masala Dosa
   - Chase Sunset Views by Ulsoor Lake
3. **Your Guide Card:** A personal guide card styled after the Digital Business Card layout, featuring a profile photo and a short introduction.

## Concepts Practiced & Applied
- **Background Images & Overlays:** Used `background-image`, `background-size: cover`, `background-position: center`, and semi-transparent `rgba()` colors for readable text over photography.
- **Flexbox Layouts:** Built multi-column activity rows and aligned the guide card using `display: flex`, `justify-content: space-around`, `align-items: flex-start`, `gap`, and `flex-wrap`.
- **Responsive Sizing:** Used `max-width` and percentage widths with `margin: 0 auto` / `margin: 50px auto` to keep sections centered and adaptable across screen sizes.
- **Images & Interactive Polish:** Shaped activity photos into uniform circles (`border-radius: 50%`, `object-fit: cover`) and added a smooth zoom effect on `:hover` using `transform: scale(1.08)` and `transition`.
- **Color Palette & Clean Markup:** Applied a warm, cohesive color scheme (`#F7F3EE`, `#E8DFD5`, `#6E5232`, `#3E2C1C`) inspired by Vidhana Soudha, and avoided unnecessary wrapper `div`s by controlling spacing directly on `.guide-card`.

## Project Structure
```text
bangalore-hometown/
├── index.html
├── style.css
└── images/
    ├── heroBackground.webp
    ├── cubbon.avif
    ├── dosa.avif
    ├── lake.avif
    └── sameera.jpg
