# AGENTS.md

Repo: **starter-kit landing page** — a single static marketing page.

## Structure

- `index.html` — the marketing landing page
- `docs.html` — the documentation site (JS-driven SPA, same design system)

## Stack (in-page, in order)

Vanilla HTML + CSS (custom properties) + JS. No framework, no bundler.

Fonts: Inter (body) + JetBrains Mono (ui/code) via Google Fonts.

## Running

Open `index.html` in any browser. No dev server needed.

## Page content

This page markets `sirconscious/starter-kit` — a Next.js 15 boilerplate (Clerk, Prisma, Neon, Stripe, shadcn/ui, Resend, Zod, Playwright, Vitest). **This repo is not the boilerplate itself**, just its landing page.

## Editor hints

- All CSS is inline in `<style>` — CSS custom properties (e.g. `--indigo: #6D5EF5`) are defined in `:root`.
- All JS is inline in a single `<script>` block — terminal typing animation, FAQ accordion, scroll-aware nav bar, animated star counters.
- Responsive breakpoints: 960px, 600px.
- `prefers-reduced-motion` and `pointer: coarse` media queries respected.
