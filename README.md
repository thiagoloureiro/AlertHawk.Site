<p align="center">
  <img src="public/logo.png" alt="AlertHawk logo" width="120" />
</p>

<h1 align="center">AlertHawk.Site</h1>

<p align="center">
  <strong>Marketing site for <a href="https://alerthawk.net">AlertHawk</a> — self-hosted monitoring for APIs, websites, servers, and Kubernetes</strong>
</p>

<p align="center">
  <a href="https://alerthawk.net">Website</a> ·
  <a href="https://github.com/thiagoloureiro/AlertHawk">Main repo</a> ·
  <a href="https://github.com/thiagoloureiro/AlertHawk/tree/main/AlertHawk.Docs">Docs</a>
</p>

<p align="center">
  <a href="https://alerthawk.net"><img src="https://img.shields.io/badge/website-alerthawk.net-0A7EA4?style=flat-square" alt="Website" /></a>
  <a href="https://nextjs.org/"><img src="https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js&logoColor=white" alt="Next.js" /></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-4-38BDF8?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" /></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" /></a>
  <a href="https://github.com/thiagoloureiro/AlertHawk.Site/stargazers"><img src="https://img.shields.io/github/stars/thiagoloureiro/AlertHawk.Site?style=flat-square" alt="Stars" /></a>
  <a href="https://github.com/thiagoloureiro/AlertHawk.Site/commits/main"><img src="https://img.shields.io/github/last-commit/thiagoloureiro/AlertHawk.Site?style=flat-square" alt="Last commit" /></a>
</p>

---

## Overview

This repository powers the public marketing site at [alerthawk.net](https://alerthawk.net). It is built with **Next.js** (App Router) for server-rendered HTML, strong SEO, and a fast production Docker image.

For the monitoring platform itself, see **[AlertHawk](https://github.com/thiagoloureiro/AlertHawk)**.

## Stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 16 (App Router) |
| UI | React 19, Tailwind CSS 4 |
| Language | TypeScript |
| Deploy | Docker (standalone Next.js server on port `8080`) |

## Development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Production build

```bash
npm run build
npm start
```

## Docker

```bash
docker build -t alerthawk-site .
docker run -p 8080:8080 alerthawk-site
```

The container listens on port **8080** and serves the Next.js standalone server.

## SEO

- Server-rendered pages with the Next.js Metadata API
- JSON-LD structured data (`src/seo/structuredData.ts`)
- Dynamic `sitemap.xml` and `robots.txt` via App Router
- `/privacy.html` redirects permanently to `/privacy`

## Related

- [AlertHawk](https://github.com/thiagoloureiro/AlertHawk) — core monitoring platform
- [AlertHawk.UI](https://github.com/thiagoloureiro/AlertHawk.UI) — web dashboard
- [AlertHawk.Mobile](https://github.com/thiagoloureiro/AlertHawk.Mobile) — mobile app
- [AlertHawk.Chart](https://github.com/thiagoloureiro/AlertHawk.Chart) — Helm charts
