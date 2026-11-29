# Mahfujur Rahman: Developer Portfolio

My personal portfolio website, built with the **Next.js App Router** as a fully static, SEO-optimized site and deployed on Firebase Hosting.

**Live site: [mahfujur-rahman-b856b.web.app](https://mahfujur-rahman-b856b.web.app/)**

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_Hosting-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## Features

- **Sections:** hero banner with rotating roles, about, experience timeline, skills, projects and contact
- **Dark / light theme toggle** and a back-to-top button
- **Data-driven content:** experience, projects, skills and highlights live in `/data`, so updates don't touch components
- **SEO:** Next.js Metadata API (title template, description, keywords, Open Graph and Twitter cards), **JSON-LD structured data**, `sitemap.xml`, `robots.txt` and Google Search Console verification
- **Analytics:** Google Analytics 4
- **Static export:** `output: "export"` builds plain HTML/CSS/JS that any CDN can serve
- Downloadable resume

## Tech stack

Next.js 16 (App Router, static export) · React 19 · Tailwind CSS 4 · React Icons · Firebase Hosting

---

## Getting started

```bash
git clone https://github.com/mahfuj80/My-Portfolio.git
cd My-Portfolio
npm install
npm run dev
```

Open `http://localhost:3000`.

## Build and deploy

```bash
npm run build                # static site in ./out
firebase deploy --only hosting
```

## Project structure

```
app/          layout.js (metadata, structured data, analytics), page.js, globals.css
components/   Nav, Banner, RotatingRole, About, Experience, Skills, Projects, Contact, Footer, ThemeToggle, BackToTop
data/         experienceData, projectsData, skillsData, highlightsData
public/       resume, sitemap.xml, robots.txt
```

---

## License

The code is [MIT licensed](LICENSE). The personal content (text, resume, photos) is © Mahfujur Rahman and isn't covered by the license.

## Contact

[LinkedIn](https://www.linkedin.com/in/mahfuj80/) · [GitHub](https://github.com/mahfuj80)
