# Hatem-BS4.github.io

Source code of my personal portfolio website — **[hatem-bs4.github.io](https://hatem-bs4.github.io)**.

The site presents who I am, what I study, what I've built and how to reach me:

- **About me** — mechatronics engineering student at INSAT, CSWP-certified in SOLIDWORKS, with education, activities and languages
- **Eurobot 2026** — national champions with team HRISSA: team photo, results strip and project story
- **Skills & tools** — CAD & 3D printing, PCB design & fabrication, embedded systems, creative media, plus the full tech stack
- **Projects** — Eurobot 2026 robot & custom PCBs, Aerobotix LED matrix, FPV RC car driven by a racing wheel, real-time air-quality monitor, maze-solving robot, lumbar spine finite-element study, Smart Light Switch and Bluetooth gamepad rover
- **Certifications & awards** — CSWP certification and Aeroday 13th Edition CAD competition winner
- **Experience** — internships and teaching
- **Contact** — email, LinkedIn, GitHub and CV download

## Tech

- Single-file, dependency-free **HTML + CSS + JavaScript** (`index.html`)
- No frameworks, no build step, no external requests
- **Visual cards** in `assets/` — the same WebP cards and logos used on my GitHub profile README, plus the GitHub profile portrait in the hero
- Light/dark theme following the system (`prefers-color-scheme`) with a manual toggle saved in `localStorage`
- Scroll-based reveal animations (composited transforms/opacity only), keyboard accessible, responsive down to 320 px, respects `prefers-reduced-motion`
- Print styles keep all revealed content visible on paper
- Inline SVG favicon

## Structure

| File | Description |
| --- | --- |
| `index.html` | The whole site — markup, styles and scripts |
| `assets/` | WebP visual cards (projects, skills, awards, footer CTA), the hero profile portrait and theme-aware PNG logos |
| `logo.png` | Personal logo |
| `Hatem_Ben_Salha_CV.pdf` | One-page CV (English, no phone number) |

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

The site is published with **GitHub Pages** from the `main` branch (repository root). Push to `main` and GitHub Pages rebuilds automatically.

## Contact

- Email: hatembensalha4@gmail.com
- LinkedIn: [hatem-ben-salha-bb228a319](https://www.linkedin.com/in/hatem-ben-salha-bb228a319)
- Portfolio: [hatem-bs4.github.io](https://hatem-bs4.github.io)
