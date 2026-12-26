# Alam Car Care Centre

**[View the live site](https://kyla-zeit.github.io/alam-car-care/)**

A modern, responsive auto-detailing website for Alam Car Care Centre in Lincoln, Ontario, built with Next.js 15, React 19, and Tailwind CSS 4, and exported as a static site for GitHub Pages.

## What's on the site

- Hero, services, and detailing packages sections
- About and testimonials sections
- Contact section with location, phone, email, and hours
- Responsive layout with a mobile menu, from phone to desktop

## Tech stack

Next.js 15 (static export), React 19, TypeScript, Tailwind CSS 4, Radix UI primitives, pnpm, GitHub Actions, and GitHub Pages.

## Run locally

```bash
git clone https://github.com/Kyla-Zeit/alam-car-care.git
cd alam-car-care
pnpm install
pnpm dev
```

Then open `http://localhost:3000`.

## Build and deployment

```bash
pnpm build
```

Because `next.config.mjs` sets `output: 'export'`, the build produces a static site in `out/`. Pushing to `main` runs `.github/workflows/pages.yml`, which builds with the repository base path and deploys to GitHub Pages.

## Scope

A front-end marketing site. The contact form is a front-end demonstration only — it is not connected to an email service or booking backend, so messages entered there are not sent; the phone and email links beside it are the working contact routes. Testimonials and business details are content stored in the components under `components/`.

## Licence

No licence file is included, so no licence to reuse this code is granted.
