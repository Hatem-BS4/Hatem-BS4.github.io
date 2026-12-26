# Hatem-BS4.github.io

Source code of my personal portfolio website — **[hatem-bs4.github.io](https://hatem-bs4.github.io)**.

The site presents who I am, what I study, what I've built and how to reach me:

- **About me** — mechatronics engineering student at INSAT, Tunis
- **Skills & tools** — PCB design, embedded systems, CAD, programming
- **Experience** — internships and teaching
- **Projects** — Eurobot 2026 custom PCBs, LED matrix controller, FPV RC car, air quality monitor and more
- **Contact** — email, LinkedIn and GitHub

## Tech

- Single-file, dependency-free **HTML + CSS + JavaScript** (`index.html`)
- No frameworks, no build step, no external requests
- Light/dark theme following the system (`prefers-color-scheme`) with a manual toggle saved in `localStorage`
- Scroll-based reveal animations, keyboard accessible, responsive down to 320 px, respects `prefers-reduced-motion`
- Inline SVG favicon

## Structure

| File | Description |
| --- | --- |
| `index.html` | The whole site — markup, styles and scripts |
| `logo.png` | Personal logo |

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
