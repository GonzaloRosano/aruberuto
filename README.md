<div align="center">

<img src="docs/banner.png" alt="Aruberuto Makoto" width="100%">

[Live demo](https://aruberuto.vercel.app) · English · [Español](README.es.md)

</div>

![Screenshot](https://raw.githubusercontent.com/GonzaloRosano/aruberuto/master/docs/screenshot.webp)

## About

> Unsolicited proposal, built on my own initiative for Alberto Alonso Cividanes (Aruberuto Makoto) as a work sample. Not a project commissioned by him.

Single-page landing to sell **Aruberuto Makoto**'s online Japanese course, taught by Alberto Alonso Cividanes. It is a sales page, not an informational site: it communicates the method, builds trust with testimonials, and leads the visitor to the enrollment block. The site content is in Spanish.

## Features

- Hero with the main promise and an embedded Vimeo preview video
- Benefits of the method
- Course details
- Sensei: instructor introduction
- Student testimonials
- Pricing and purchase CTA (Hotmart payment link)
- Bonuses and guarantee
- Contact section and footer with legal links
- Extra pages: `/terminos` and `/privacidad`
- SEO metadata: canonical URL, Open Graph and Twitter Card tags

## Stack

| Area | Technology |
| --- | --- |
| Framework | Astro 6, static output (`output: 'static'`) |
| Styling | Tailwind CSS 4 via `@tailwindcss/vite` |
| Typography | Shippori Mincho (headings), DM Sans (body), loaded from Google Fonts |
| Design tokens | `src/styles/global.css` (`@theme`) |
| Package manager | pnpm |
| Container | Docker multi-stage build (`node:22-alpine` build, `nginx:alpine` runtime) |
| Hosting | Vercel |

## Development

```bash
pnpm install
pnpm dev        # dev server at http://localhost:4321
pnpm build      # static build into dist/
pnpm preview    # serve the build locally
```

### Docker

```bash
docker build -t aruberuto .
docker run -p 8080:80 aruberuto
```

The image builds the site with pnpm and serves `dist/` with nginx on port 80. The site is then available at `http://localhost:8080`.

## Structure

```
src/
├─ components/    # Landing sections (Hero, Pricing, Sensei, etc.)
├─ layouts/       # Layout.astro: head, SEO, Open Graph/Twitter, fonts
├─ pages/         # index, terminos, privacidad
└─ styles/        # global.css: color and typography tokens
```

## Deploy

Published at <https://aruberuto.vercel.app>. The build output is static, so it can be hosted on any static host or through the Docker image above.

## Status

Proposal under review. Content, pricing and payment link are subject to validation before going to production.

## License

[MIT](LICENSE) - Gonzalo Rosano
