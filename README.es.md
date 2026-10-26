<div align="center">

# 日本語 Aruberuto Makoto

**Landing page de un curso de japonés online**

![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

[Demo en vivo](https://aruberuto.vercel.app) · [English](README.md) · Español

</div>

![Screenshot](https://raw.githubusercontent.com/GonzaloRosano/aruberuto/master/docs/screenshot.webp)

## Acerca de

> Propuesta no solicitada, desarrollada por iniciativa propia para Alberto Alonso Cividanes (Aruberuto Makoto) como muestra de trabajo. No es un desarrollo comisionado por él.

Landing de una sola página para vender el curso de japonés online de **Aruberuto Makoto**, dictado por Alberto Alonso Cividanes. Es una página de venta, no un sitio informativo: comunica el método, genera confianza con testimonios y lleva al visitante al bloque de inscripción. El contenido del sitio está en español.

## Funcionalidades

- Hero con la promesa principal y video de vista previa de Vimeo embebido
- Beneficios del método
- Detalles del curso
- Sensei: presentación del instructor
- Testimonios de alumnos
- Precio y CTA de compra (enlace de pago de Hotmart)
- Bonus y garantía
- Sección de contacto y footer con enlaces legales
- Páginas adicionales: `/terminos` y `/privacidad`
- Metadatos SEO: URL canónica, etiquetas Open Graph y Twitter Card

## Stack

| Área | Tecnología |
| --- | --- |
| Framework | Astro 6, salida estática (`output: 'static'`) |
| Estilos | Tailwind CSS 4 con `@tailwindcss/vite` |
| Tipografía | Shippori Mincho (títulos), DM Sans (cuerpo), cargadas desde Google Fonts |
| Tokens de diseño | `src/styles/global.css` (`@theme`) |
| Gestor de paquetes | pnpm |
| Contenedor | Docker multi-stage (`node:22-alpine` para el build, `nginx:alpine` en runtime) |
| Hosting | Vercel |

## Desarrollo

```bash
pnpm install
pnpm dev        # servidor de desarrollo en http://localhost:4321
pnpm build      # build estático en dist/
pnpm preview    # sirve el build localmente
```

### Docker

```bash
docker build -t aruberuto .
docker run -p 8080:80 aruberuto
```

La imagen compila el sitio con pnpm y sirve `dist/` con nginx en el puerto 80. El sitio queda disponible en `http://localhost:8080`.

## Estructura

```
src/
├─ components/    # Secciones de la landing (Hero, Pricing, Sensei, etc.)
├─ layouts/       # Layout.astro: head, SEO, Open Graph/Twitter, fuentes
├─ pages/         # index, terminos, privacidad
└─ styles/        # global.css: tokens de color y tipografía
```

## Despliegue

Publicado en <https://aruberuto.vercel.app>. La salida es estática, así que se puede alojar en cualquier hosting estático o con la imagen Docker de arriba.

## Estado

Propuesta en revisión. Contenido, precios y enlace de pago sujetos a validación antes de pasar a producción.

## Licencia

[MIT](LICENSE) - Gonzalo Rosano
