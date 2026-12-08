# ArborMetrix — Responsive Landing Page Concept

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**🔗 Live demo: https://sohanchandra123.github.io/ArborMetrix-Website/**

A responsive marketing landing page concept for a **healthcare data-analytics company**, built from scratch with semantic HTML, modern CSS and vanilla JavaScript, with no frameworks. It was built as a front-end design exercise and is not affiliated with ArborMetrix.

---

## Features

- **Sticky navigation bar** that collapses into an animated **hamburger menu** on mobile (vanilla JS toggles CSS classes).
- **Hero section** with gradient typography, a call-to-action and an inline **SVG dashboard illustration**, which scales crisply at any size with no image requests.
- **Service cards** with hover transitions.
- **Multi-column footer** that reflows on small screens.
- **Responsive layout** built with Flexbox/Grid and media queries (breakpoint at 768px).

## Run locally

No build step needed:

```bash
git clone https://github.com/Sohanchandra123/ArborMetrix-Website.git
cd ArborMetrix-Website
open index.html        # or: python -m http.server 8000
```

## Structure

```
.
├── index.html    # page markup
├── styles.css    # layout, components, responsive rules, animations
└── app.js        # mobile menu toggle
```

## License

[MIT](LICENSE) © Sohan Chandra
