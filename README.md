# Portfolio

A lightweight, modern, and fully responsive personal portfolio designed for software developers. Built with modular HTML5 architecture, bilingual `EN / ES` support, and a custom design system compiled via the standalone Tailwind CSS v4 engine.

**Live Website:** [https://dottyspice.github.io/web-portfolio/](https://dottyspice.github.io/web-portfolio/)

---

## Features

- **Bilingual (`EN / ES`):** Instant language switching with automatic browser detection and `localStorage` persistence.
- **Dark / Light Mode Toggle:** Seamless theme switching with `localStorage` persistence and system preference detection.
- **Custom Modern Indigo Theme:** Deep slate backgrounds (`#020617`) paired with crisp typography, SVG icons, and subtle indigo highlights.
- **Zero Node Dependencies:** Compiled entirely via standalone Tailwind CSS v4 CLI for lightweight, fast static builds.
- **100% Responsive Design:** Optimized grid layouts tailored for mobile, tablet, and desktop viewports.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Markup** | HTML5 Semantic Elements |
| **Styling** | Tailwind CSS v4 (Standalone CLI), Custom CSS Modules |
| **Logic** | Vanilla JavaScript (Theme & Bilingual i18n Switching) |
| **Hosting** | GitHub Pages |

---

## Local Build

```powershell
.\tailwindcss.exe -i .\components.css -o .\output.css --minify
```
