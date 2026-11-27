# Eyad Gamal — Full-Stack Web Developer & Technical Operations Manager

[![Live Portfolio](https://img.shields.io/badge/Portfolio-eyad--gamal.github.io%2Fmyportfolio-fbbf24?style=for-the-badge&logo=google-chrome&logoColor=000)](https://eyad-gamal.github.io/myportfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-eyadgamal99-0A66C2?style=for-the-badge&logo=linkedin&logoColor=fff)](https://linkedin.com/in/eyadgamal99)
[![GitHub](https://img.shields.io/badge/GitHub-Eyad--Gamal-181717?style=for-the-badge&logo=github&logoColor=fff)](https://github.com/Eyad-Gamal)
[![Download CV](https://img.shields.io/badge/Resume-Download_PDF-10b981?style=for-the-badge)](./Eyad_Gamal_CV.pdf)

![Eyad Gamal Portfolio Preview](./og.jpg)

Bilingual (Arabic RTL / English LTR) portfolio showcasing production e-commerce platforms, payment & shipping API integrations, and Linux VPS / Docker infrastructure management.

- **Live Portfolio:** [https://eyad-gamal.github.io/myportfolio/](https://eyad-gamal.github.io/myportfolio/)
- **Location:** Cairo, Egypt (Available for Remote & Freelance Roles)
- **Contact:** [eyad.g.saleh@gmail.com](mailto:eyad.g.saleh@gmail.com) · [WhatsApp (+20 150 004 3512)](https://wa.me/201500043512)

---

## Featured Production Case Studies

| Project | Role & Timeline | Stack | Links |
| :--- | :--- | :--- | :--- |
| **Pinky Bunny Store & Dasta Market** | Full-Stack Developer & Technical Operations Manager (`Feb 2025 – Present`) | Laravel 12, PHP 8.4, MySQL, Ubuntu VPS, Render, Docker Evolution API | [Live Store](https://pinkbunny-new.onrender.com/) · [GitHub Repo](https://github.com/Eyad-Gamal/pinkbunny_new) |
| **Black & White Streetwear** | Full-Stack Developer — Client Project (`May – Jun 2026`, delivered in 7 weeks) | Node.js, Express, MongoDB, React Storefront, React Admin CMS | [Live Store](https://blackandwhite.live) · [Backend](https://github.com/Eyad-Gamal/black-white-backend) · [Frontend](https://github.com/Eyad-Gamal/black-white-frontend) · [Admin](https://github.com/Eyad-Gamal/black-white-adminpanel) |
| **Fakhm (فخم) Luxury Perfumes** | Full-Stack MERN Developer (`Nov 2025 – Jan 2026`) | React + Vite, Node.js, Express, MongoDB Atlas, Cloudinary CDN, `react-i18next` | [Live Store](https://fakhm-frontend.onrender.com/) · [Main Repo](https://github.com/Eyad-Gamal/fakhm) · [Admin Repo](https://github.com/Eyad-Gamal/fakhm-adminpanel) |

### More Projects & Systems

- **Mostawa (مُستوى) — AI Educational SaaS Platform** *(In Development · Team Lead of 7 Developers)*: Graduation project connecting Students, Parents, Teachers, and Admins with Dynamic QR attendance and Python ML early academic-risk prediction (`Laravel & MySQL`, `React & Next.js`, `Flutter`, `Python AI`).
- **Fresh Cart — React E-Commerce App**: React storefront integrated with a live REST API using `React Query` caching to avoid redundant product refetches across routes ([Live Demo](https://e-commerce-six-eta-63.vercel.app/login)).

---

## Performance, Accessibility & SEO Highlights

- **Pre-compiled Tailwind CSS (`tailwind.css`)**: Replaced the runtime CDN script with a minified build (`~28 KB`).
- **WebP Asset Pipeline (`assets/`)**: Extracted all inline base64 images into optimized `.webp` files with explicit `width`/`height` attributes and `loading="lazy"` below the fold.
- **Zero-Flash Bilingual Switching**: Respects saved `localStorage` preference and browser language (`ar` / `en`) while preventing untranslated text flash via `html.i18n-ready`.
- **Adaptive Three.js Background**: Respects `prefers-reduced-motion: reduce`, pauses `requestAnimationFrame` when the tab is hidden (`visibilitychange`), and reduces particle count on mobile viewports.
- **Full Keyboard & Screen Reader Accessibility**: Includes a skip-to-content link, `aria-pressed` filter states, `role="dialog"` modal with `Escape` key and focus restoration, and `role="status"` toast notifications.

---

## Local Development

To rebuild `tailwind.css` after editing `index.html` or `input.css`:

```bash
npm install
npx tailwindcss -i input.css -o tailwind.css --minify
```

