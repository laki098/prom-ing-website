# CLAUDE.md — PROM-ING Website Build Contract

> **This file is the single source of truth for Claude Code / coding agent.**
>
> Build the complete PROM-ING corporate website described below as a production-quality project. Follow these instructions in priority order. Do not replace the specification with a generic template.

---

# A. AGENT OPERATING RULES

## A1. Work mode

You are implementing a real production website, not producing a demo snippet.

You must:

1. inspect the existing repository before changing files;
2. keep the project runnable after every meaningful phase;
3. use the existing package manager and lockfile if they already exist;
4. if this repository was created with `create-next-app`, preserve that foundation;
5. prefer Server Components by default;
6. create Client Components only where browser interactivity is required;
7. keep dependencies minimal;
8. run lint, typecheck and production build before declaring work complete;
9. fix errors rather than suppressing them;
10. leave the repo in a state that can be deployed to Vercel.

Do **not** stop after making only the homepage. Implement all core routes defined in this document.

Do **not** ask for information that can safely remain a typed placeholder/config value. For business facts that are not confirmed, do not invent them. Use the `company` configuration described below and either omit the unconfirmed claim from the UI or mark it as a clearly non-production TODO in data/config — never show fake facts to site visitors.

---

## A2. Truthfulness / business-data rules

Never invent or publicly display:

- fake client names;
- fake partner logos;
- fake Google reviews;
- fake review counts;
- fake years of experience;
- fake project counts;
- fake percentages;
- fake awards/certifications;
- fake addresses;
- fake email addresses;
- fake working hours;
- fake technical results such as “+18% productivity” unless supplied as real data;
- stock photography labelled as an actual PROM-ING completed project.

Known data that may be used:

```text
Company: PROM-ING D.O.O.
Business: hydraulics and pneumatics
Location: Donji Ribnik
Postal code: 37243
Area: Trstenik, Serbia
Phone display: 063 605705
Phone link/E.164: +38163605705
```

Everything else must be represented in `src/data/company.ts` as optional/unconfirmed until real data is supplied.

If a design section requires unknown statistics, either:
- hide the stats section through data-driven rendering, or
- replace it with non-numeric value propositions.

Never ship a made-up number just to match a mockup.

---

# B. TECHNOLOGY STACK

Use the modern Next.js stack below.

## B1. Core

- **Next.js App Router** created with `create-next-app@latest`
- **React** version installed by current Next.js
- **TypeScript**
- **Tailwind CSS** using the current Next.js/Tailwind setup
- **Turbopack** for local development/default Next.js tooling
- **pnpm** as package manager
- Node compatible with the currently installed Next.js version; do not downgrade dependencies just to support an obsolete Node version

Do not add Pages Router.

Do not create a separate Express backend.

---

## B2. UI / animation

Install only what is actually used:

```bash
pnpm add motion lucide-react clsx tailwind-merge
```

Use:

- `motion` imported from `motion/react` for meaningful React animations;
- CSS transitions for basic hover/focus effects;
- `lucide-react` for generic interface icons;
- custom inline SVG for the PROM-ING blueprint/engineering motif;
- `clsx` + `tailwind-merge` through a small `cn()` helper.

Animation rule:

> If CSS is enough, use CSS. Use Motion for scroll reveals, SVG path drawing, staggered hero entrance, project transitions and other behavior that materially benefits from it.

Respect `prefers-reduced-motion`.

---

## B3. Forms / validation

Install:

```bash
pnpm add react-hook-form zod @hookform/resolvers
```

Use:

- React Hook Form for contact UX;
- Zod schema shared with server-side validation;
- a Server Action or Route Handler for submission;
- accessible loading, success and error states;
- honeypot/rate-limit friendly architecture.

Email delivery must be abstracted:

```text
src/lib/email/
  send-contact-email.ts
```

If no production email provider/API key exists, the build must still succeed. Do not hardcode secrets. Provide `.env.example` with documented variables.

Recommended production provider: Resend or SMTP adapter, but keep the form/provider boundary isolated so it can be changed later.

---

## B4. SEO

Do **not** add a generic SEO plugin.

Use native Next.js capabilities:

- `Metadata`
- `generateMetadata`
- metadata files
- `app/sitemap.ts`
- `app/robots.ts`
- `alternates`
- canonical URLs
- Open Graph
- structured data rendered as JSON-LD
- semantic HTML
- Server Components

Create reusable SEO helpers rather than duplicating strings.

---

## B5. Quality tooling

Use:

- ESLint from current Next.js setup
- Prettier
- `prettier-plugin-tailwindcss`
- TypeScript `tsc --noEmit`

Install:

```bash
pnpm add -D prettier prettier-plugin-tailwindcss
```

Add scripts:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint",
    "lint:fix": "eslint --fix",
    "typecheck": "tsc --noEmit",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "check": "pnpm lint && pnpm typecheck && pnpm format:check && pnpm build"
  }
}
```

Do not disable TypeScript strictness to make errors disappear.

---

# C. INITIAL PROJECT CREATION

This repository should be initialized by the human with:

```bash
pnpm create next-app@latest prom-ing-website
```

Choose/use:

```text
TypeScript: Yes
Linter: ESLint
React Compiler: No unless the current default enables it and build is stable
Tailwind CSS: Yes
src/ directory: Yes
App Router: Yes
Import alias: @/*
Package manager: pnpm
```

Then:

```bash
cd prom-ing-website
```

Copy this file to:

```text
CLAUDE.md
```

Claude should then inspect the generated repository and continue from there.

If Claude receives this file in an already initialized Next.js repository, it must **not** recreate the project.

---

# D. GIT / GITHUB RULES

## D1. Files that must be committed

Commit:

- `CLAUDE.md`
- `README.md`
- `package.json`
- `pnpm-lock.yaml`
- `tsconfig.json`
- Next.js config
- PostCSS config
- ESLint config
- Prettier config
- `.env.example`
- source code
- public assets that the project owns/has rights to
- `.github/workflows/ci.yml`

Never commit:

- `.env`
- `.env.local`
- production API keys
- Google credentials
- Vercel tokens
- email provider secrets
- `.next/`
- `node_modules/`
- local IDE junk
- private client files that do not have permission to be public.

---

## D2. Branch model

Use:

```text
main
feat/*
fix/*
seo/*
perf/*
a11y/*
```

Examples:

```text
feat/homepage
feat/hydraulics-page
seo/local-business-schema
perf/hero-images
a11y/mobile-navigation
```

For a solo project, short-lived feature branches are enough. Do not introduce Git Flow/develop/release branches unless the team actually needs them.

---

## D3. Commit convention

Use Conventional Commit-style messages:

```text
chore: initialize nextjs project
feat: add global industrial design system
feat: implement homepage hero and services
feat: add about page
feat: add hydraulics landing page
feat: add pneumatics landing page
feat: add project portfolio
feat: add contact form
seo: add page metadata and canonical urls
seo: add local business structured data
seo: add sitemap and robots metadata routes
perf: optimize responsive industrial imagery
a11y: improve navigation and reduced motion
docs: add project architecture and seo notes
```

Avoid:

```text
update
fix stuff
final
final2
new version
```

---

## D4. Recommended initial Git commands

After `create-next-app` and adding `CLAUDE.md`:

```bash
git status
git add .
git commit -m "chore: initialize prom-ing website"
```

If the GitHub repository has not been created yet:

```bash
git branch -M main
git remote add origin <YOUR_GITHUB_REPOSITORY_URL>
git push -u origin main
```

Do not invent the remote URL.

---

# E. GITHUB ACTIONS CI

Create:

```text
.github/workflows/ci.yml
```

Requirements:

- run on push to `main`;
- run on pull requests to `main`;
- use pnpm;
- install with frozen lockfile;
- run lint;
- run TypeScript check;
- run Prettier check;
- run production build.

Suggested workflow structure:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  quality:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup pnpm
        uses: pnpm/action-setup@v4
        with:
          run_install: false

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Lint
        run: pnpm lint

      - name: Typecheck
        run: pnpm typecheck

      - name: Format check
        run: pnpm format:check

      - name: Build
        run: pnpm build
```

If the current Next.js/runtime requires a newer supported Node version at implementation time, update the CI Node version consistently rather than downgrading the app.

---

# F. ENVIRONMENT VARIABLES

Create `.env.example`.

Minimum shape:

```env
NEXT_PUBLIC_SITE_URL=http://localhost:3000

# Email provider - configure for production
CONTACT_EMAIL_TO=
CONTACT_EMAIL_FROM=
RESEND_API_KEY=

# Optional analytics/search verification
NEXT_PUBLIC_GA_ID=
GOOGLE_SITE_VERIFICATION=
```

Rules:

- code must tolerate optional analytics variables;
- production contact sending should fail gracefully if provider configuration is missing;
- never leak secrets to `NEXT_PUBLIC_*`;
- public variables must contain only intentionally public information.

---

# G. PROJECT ARCHITECTURE

Use approximately:

```text
prom-ing-website/
├── .github/
│   └── workflows/
│       └── ci.yml
├── public/
│   ├── brand/
│   ├── images/
│   │   ├── home/
│   │   ├── about/
│   │   ├── hydraulics/
│   │   ├── pneumatics/
│   │   └── projects/
│   ├── og/
│   └── icons/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── globals.css
│   │   ├── o-nama/page.tsx
│   │   ├── usluge/page.tsx
│   │   ├── hidraulika/page.tsx
│   │   ├── pneumatika/page.tsx
│   │   ├── projekti/
│   │   │   ├── page.tsx
│   │   │   └── [slug]/page.tsx
│   │   ├── kontakt/page.tsx
│   │   ├── politika-privatnosti/page.tsx
│   │   ├── sitemap.ts
│   │   ├── robots.ts
│   │   └── not-found.tsx
│   ├── components/
│   │   ├── layout/
│   │   ├── ui/
│   │   ├── motion/
│   │   ├── seo/
│   │   ├── home/
│   │   ├── about/
│   │   ├── services/
│   │   ├── hydraulics/
│   │   ├── pneumatics/
│   │   ├── projects/
│   │   └── contact/
│   ├── data/
│   │   ├── company.ts
│   │   ├── navigation.ts
│   │   ├── services.ts
│   │   ├── projects.ts
│   │   └── seo.ts
│   ├── lib/
│   │   ├── cn.ts
│   │   ├── site.ts
│   │   ├── seo.ts
│   │   ├── structured-data.ts
│   │   ├── validation/
│   │   └── email/
│   └── types/
├── .env.example
├── .gitignore
├── CLAUDE.md
├── README.md
├── package.json
├── pnpm-lock.yaml
└── tsconfig.json
```

Do not create one giant `page.tsx` with the entire site.

---

# H. DESIGN SYSTEM CONTRACT

## H1. Direction

The visual direction is:

> **Premium Industrial Editorial + restrained Engineering Blueprint.**

The result should feel like a modern European engineering company, not a startup dashboard and not a cyberpunk game.

Core qualities:

- dark graphite/navy foundation;
- large editorial typography;
- industrial photography;
- strong whitespace;
- subtle cobalt/steel-blue accents;
- very thin technical diagram lines;
- asymmetrical but disciplined layouts;
- low-glow borders;
- no neon overload;
- no random glassmorphism;
- no generic gradient blobs.

---

## H2. Suggested color tokens

Implement semantic tokens in CSS:

```css
:root {
  --background: #07111b;
  --surface: #0b1722;
  --surface-soft: #101e2a;
  --surface-elevated: #122231;

  --foreground: #f4f7fa;
  --muted-foreground: #9ca9b6;

  --brand: #2463c7;
  --brand-soft: #3b78d4;
  --brand-muted: #183e78;

  --border: rgba(148, 163, 184, 0.18);
  --border-strong: rgba(148, 163, 184, 0.30);
}
```

Tailwind can consume CSS variables.

Avoid hardcoding 20 different blues through individual components.

---

## H3. Typography

Use `next/font`.

Preferred body family:
- Geist if available through current Next.js/font ecosystem;
- otherwise Inter.

Use large, bold, editorial headings with tight leading.

Do not make paragraph text tiny. Desktop body should normally be around 16–18 px depending on section.

---

## H4. Layout

Create reusable:

- `Container`
- `Section`
- `SectionLabel`
- `Button`
- `BlueprintLine`
- `ProjectCard`
- `ServiceCard`
- `ContactCTA`

Desktop max width roughly 1280–1440px.

Use responsive grid, not fixed pixel screenshot recreation.

The design must work at:
- 360px;
- 390px;
- 768px;
- 1024px;
- 1440px+.

---

## H5. Image strategy

The final site needs real PROM-ING images.

Until those images exist:

- use clearly replaceable local placeholder assets;
- prefer abstract/technical SVG or neutral licensed placeholder imagery;
- do not pretend placeholders are completed PROM-ING jobs;
- centralize image paths in data objects so real photos can be swapped later.

Use `next/image`.

Never ship remote hotlinked Google Maps/Google Photos URLs as primary production assets.

---

# I. MOTION CONTRACT

Motion must be subtle.

Implement:

1. hero headline reveal;
2. hero image fade/scale reveal;
3. blueprint SVG path drawing;
4. section entrance only where it improves hierarchy;
5. project image hover scale around 1.02–1.04;
6. arrow movement 4–6 px;
7. nav underline transition;
8. optional subtle counter animation only when stats exist.

Do not animate every card on every scroll.

Do not create constant glowing/pulsing UI.

Do not break SEO by hiding meaningful content until JavaScript runs.

All content must remain understandable without animation.

---

# J. RESPONSIVE / ACCESSIBILITY CONTRACT

Required:

- semantic HTML;
- keyboard accessible mobile menu;
- visible `:focus-visible`;
- no color-only form errors;
- proper form labels;
- at least WCAG AA-minded contrast;
- no horizontal overflow;
- minimum useful touch target size;
- responsive images;
- reduced motion support;
- logical heading hierarchy;
- single main H1 per page;
- skip link to main content.

Do not add ARIA when native semantics already solve the problem.

---

# K. SEO IMPLEMENTATION CONTRACT

This is one of the highest-priority parts of the project.

## K1. Global

Implement:

- `metadataBase`;
- title template;
- default description;
- Open Graph defaults;
- favicon/icons using Next.js metadata files where appropriate;
- `lang="sr"`;
- crawlable server-rendered content;
- canonical URLs;
- robots;
- sitemap;
- LocalBusiness/Organization structured data;
- Search Console verification variable support.

---

## K2. Page SEO

Every core route must have:

- unique title;
- unique description;
- canonical;
- one H1;
- meaningful H2/H3 hierarchy;
- internal links;
- image alt text;
- OG title/description/image;
- breadcrumb UI where relevant;
- breadcrumb JSON-LD where relevant.

Do not keyword-stuff.

---

## K3. Local SEO

The site must clearly expose in normal HTML:

```text
PROM-ING D.O.O.
Donji Ribnik
37243
Trstenik, Srbija
063 605705
```

Create a central company configuration so footer/contact/schema all share the same values.

Use `LocalBusiness` JSON-LD with only confirmed data.

No fake AggregateRating or Review schema.

---

## K4. Serbian / English

Primary production language: Serbian.

Prepare architecture so English can exist under:

```text
/en
/en/about
/en/services
/en/hydraulics
/en/pneumatics
/en/projects
/en/contact
```

If the English implementation is completed, add proper `alternates.languages`.

Do not expose a language switch that leads to incomplete/broken pages.

If English is not finished in this implementation phase, hide/disable the EN route link cleanly rather than create thin duplicate pages.

---

## K5. Sitemap

Include only canonical, indexable pages.

Dynamic real project pages must be included when they exist.

Do not add internal form endpoints or filtered query URLs.

---

## K6. Robots

Production:

```text
Allow: /
Sitemap: canonical production sitemap
```

Do not accidentally ship `noindex`.

Preview deployments may be non-indexed via hosting configuration, but production must be indexable.

---

# L. CONTENT / PAGE REQUIREMENTS

Implement all core pages described in the detailed product specification appended below.

Core pages:

```text
/
o-nama
usluge
hidraulika
pneumatika
projekti
kontakt
politika-privatnosti
```

Minimum every page must feel intentionally designed; do not repeat the homepage hero with only a different title.

---

# M. CONTACT FORM

Requirements:

- RHF + Zod;
- semantic labels;
- fields:
  - name;
  - email;
  - phone;
  - company;
  - inquiry type;
  - message;
  - privacy consent;
- Serbian validation messages;
- server-side validation;
- loading state;
- success state;
- failure state;
- preserve accessibility;
- phone link available independently of form;
- no client-side secret.

Inquiry types:

```text
Opšte informacije
Ponuda
Hidraulika
Pneumatika
Servis
Remont
Tehničko pitanje
```

---

# N. PERFORMANCE CONTRACT

Target good Core Web Vitals and avoid performance regressions.

Rules:

- optimize hero;
- correctly size images;
- lazy load below-the-fold;
- avoid unnecessary client bundles;
- avoid giant animation libraries/plugins;
- no background 4K autoplay video on mobile;
- no layout shifts from images/fonts;
- prefer CSS/Server Components;
- build must complete with no obvious performance anti-pattern.

Before completion, inspect the production build output and fix obvious route/client bundle problems.

---

# O. README REQUIREMENTS

Create a strong `README.md` aimed at recruiters and engineers.

It should include:

1. project overview;
2. screenshot placeholder/real screenshot when available;
3. live demo placeholder;
4. business use case;
5. core pages;
6. stack;
7. architecture;
8. SEO strategy;
9. local SEO strategy;
10. performance approach;
11. accessibility;
12. getting started;
13. environment variables;
14. scripts;
15. folder structure;
16. deployment;
17. future improvements;
18. disclaimer that public portfolio content must use authorized company/client assets.

README must not expose secrets.

---

# P. DEFINITION OF DONE

Do not say the project is complete unless all relevant items pass:

```bash
pnpm lint
pnpm typecheck
pnpm format:check
pnpm build
```

And manually verify:

- homepage;
- about;
- services;
- hydraulics;
- pneumatics;
- projects;
- contact;
- privacy;
- mobile navigation;
- form validation;
- phone link;
- metadata;
- sitemap;
- robots;
- structured data;
- no broken internal links;
- no fake business claims;
- no obvious horizontal overflow.

---

# Q. IMPLEMENTATION ORDER

Use this order:

## Phase 1 — repository foundation
- inspect current scaffold;
- install required dependencies;
- add formatting;
- add scripts;
- add `.env.example`;
- add central company/site config;
- add CI;
- create folder architecture.

Commit:

```text
chore: configure project foundation
```

## Phase 2 — design system
- global CSS/tokens;
- typography;
- Container;
- buttons;
- Header;
- Footer;
- mobile menu;
- blueprint SVG motif;
- basic motion helpers.

Commit:

```text
feat: add industrial design system
```

## Phase 3 — homepage
- hero;
- services preview;
- value proposition;
- project preview;
- contact CTA.

Commit:

```text
feat: build homepage
```

## Phase 4 — core pages
Implement O nama, Usluge, Hidraulika, Pneumatika, Projekti, Kontakt, Privacy.

Commit logically by page or feature.

## Phase 5 — SEO
- per-page metadata;
- canonical;
- LocalBusiness;
- Organization;
- breadcrumbs;
- sitemap;
- robots;
- OG structure;
- internal links.

Commit:

```text
seo: implement technical and local seo
```

## Phase 6 — polish
- responsive;
- reduced motion;
- image optimization;
- accessibility;
- build fixes.

Commit examples:

```text
perf: optimize page media and client bundles
a11y: improve navigation forms and motion preferences
```

## Phase 7 — documentation
- README;
- launch checklist;
- production env notes.

Commit:

```text
docs: document architecture deployment and seo
```

---

# R. DO NOT DO THESE THINGS

- no giant single component for entire pages;
- no `any` unless truly unavoidable and documented;
- no `@ts-ignore` to hide normal type errors;
- no excessive Client Components;
- no fake REST API/backend;
- no database unless a real requirement appears;
- no CMS in v1;
- no authentication;
- no ecommerce;
- no Google Maps scraping;
- no copied competitor text;
- no fake testimonials;
- no fake logos;
- no made-up metrics;
- no random dependencies that duplicate native Next.js features;
- no SEO keyword stuffing;
- no 50 city landing pages;
- no autoplay audio/video;
- no strong neon glow on every panel;
- no inaccessible hover-only information.

---

# S. HANDOFF OUTPUT

When implementation is finished, report:

1. what was implemented;
2. routes created;
3. packages added;
4. business data still awaiting confirmation;
5. env variables required;
6. SEO features implemented;
7. commands run and their result;
8. any remaining launch-only steps:
   - production domain;
   - Google Search Console;
   - Google Business Profile;
   - real photos;
   - confirmed email/hours;
   - real project/client data.

Do not claim Search Console or Google Business Profile is configured unless it actually was.

---

# T. DETAILED PRODUCT / SEO SPECIFICATION

The following section contains the complete previously agreed website and SEO specification. Where it conflicts with sections A–S above, sections A–S take priority.



# PROM-ING Website — Project Specification

> Cilj: napraviti moderan, profesionalan i SEO-optimizovan sajt za **PROM-ING D.O.O.**, hidrauliku i pneumatiku, koji dobro izgleda, brzo radi, predstavlja ozbiljan GitHub portfolio projekat i daje Google-u jasne signale o firmi, lokaciji i uslugama.

---

# 0. Šta znači „da izlazi na Google-u“

Postoje tri različite stvari:

1. **Organski Google rezultat** — na ovo utiče SEO.
2. **Google Maps / Local Pack** — mapa, ocene, telefon, radno vreme; ovde su ključni Google Business Profile + lokalni SEO.
3. **Sponsored / Sponzorisano** — Google Ads. To nije SEO.

SEO ne može da garantuje prvo mesto. Cilj je da napravimo sve tehničke, sadržajne i lokalne signale kako bi PROM-ING imao maksimalno dobru osnovu za pretrage kao što su:

- PROM-ING
- PROM ING Donji Ribnik
- hidraulika i pneumatika
- hidraulika Trstenik
- pneumatika Trstenik
- servis hidraulike
- remont hidraulike
- hidraulični sistemi
- pneumatski sistemi
- hidraulični cilindri
- hidraulični agregati
- industrijska pneumatika
- projektovanje hidraulike i pneumatike

---

# 1. Podaci o firmi — source of truth

Pre produkcije sve podatke potvrditi sa vlasnikom.

| Podatak | Vrednost |
|---|---|
| Naziv | PROM-ING D.O.O. |
| Delatnost | Hidraulika i pneumatika |
| Lokacija | Donji Ribnik |
| Poštanski broj | 37243 |
| Oblast | Trstenik, Srbija |
| Telefon | 063 605705 |
| Tačan format adrese | POTVRDITI |
| E-mail | POTVRDITI |
| Radno vreme | POTVRDITI |
| Godina osnivanja | POTVRDITI |
| Broj projekata | NE IZMIŠLJATI — potvrditi |
| Reference / klijenti | prikazati samo uz dozvolu |
| Google Business Profile URL | dodati nakon potvrde |
| Domen | potvrditi vlasništvo/dostupnost |

## NAP pravilo

Naziv, adresa i telefon moraju biti konzistentni na sajtu, Google Business Profile-u, direktorijumima i društvenim profilima.

---

# 2. Stack

- Next.js — App Router
- TypeScript
- Tailwind CSS
- Motion / Framer Motion
- `next/image`
- `next/font`
- React Hook Form
- Zod
- Server Actions ili API route za kontakt formu
- Vercel + custom domen + HTTPS

SEO se ugrađuje od prvog dana, ne dodaje poslednjeg dana.

---

# 3. Rute

```text
/
├── /o-nama
├── /usluge
├── /hidraulika
├── /pneumatika
├── /projekti
│   └── /[slug]
├── /kontakt
├── /politika-privatnosti
├── /en
│   ├── /about
│   ├── /services
│   ├── /hydraulics
│   ├── /pneumatics
│   ├── /projects
│   └── /contact
├── /robots.txt
└── /sitemap.xml
```

Važne teme moraju imati svoje crawlable URL-ove. Ne stavljati celu hidrauliku, pneumatiku i usluge samo u JavaScript tabove na jednoj stranici.

---

# 4. Dizajn

## Pravac

**Premium Industrial Editorial + suptilni Engineering Blueprint detalji**

Treba da izgleda:

- ozbiljno;
- precizno;
- moderno;
- industrijski;
- tehnološki;
- pouzdano.

Ne treba da izgleda kao:

- gaming sajt;
- previše neon futurizam;
- generički template;
- pretrpani dashboard.

## Paleta

```css
--background: #07111b;
--surface: #0b1722;
--surface-soft: #101e2a;
--border: rgba(148, 163, 184, 0.18);
--text-primary: #f4f7fa;
--text-secondary: #9ca9b6;
--brand-blue: #2463c7;
--brand-blue-soft: #3b78d4;
```

## Font

- Geist
- Inter
- Manrope

Može uži display font za velike naslove, ali body mora ostati vrlo čitljiv.

---

# 5. Globalni layout

Sve strane koriste:

- Header
- Desktop i mobile navigaciju
- SR / EN switch
- CTA `Zatražite ponudu`
- Footer
- Contact CTA
- isti grid/container
- isti button sistem
- isti blueprint line motif
- isti SEO utilities

Desktop header:

```text
PROM-ING    Početna  O nama  Usluge  Projekti  Kontakt    SR | EN    [Zatražite ponudu →]
```

---

# 6. Početna — `/`

## H1

```text
PRECIZNOST
U POKRETU.
```

## Hero copy treba prirodno da spomene

- hidrauliku;
- pneumatiku;
- projektovanje;
- proizvodnju;
- servis;
- remont;
- industrijska rešenja.

## Sekcije

1. Hero
2. Trust / partner strip — samo stvarni partneri/reference
3. Usluge teaser:
   - Hidraulika
   - Pneumatika
   - Inženjering
   - Tehnička podrška
4. Zašto PROM-ING?
5. Potvrđene statistike
6. Istaknuti projekti
7. Contact CTA
8. Footer

Hero desno: jedna jaka industrijska fotografija + 2–3 diskretne tehničke anotacije, ne previše HUD elemenata.

---

# 7. O nama — `/o-nama`

## H1

```text
Inženjering koji pokreće industriju.
```

## Sekcije

- Hero sa pravom fotografijom radionice/tima
- Naša priča
- Naše vrednosti:
  - Pouzdanost
  - Preciznost
  - Partnerstvo
  - Kvalitet
- Naš pristup:
  1. Analiza i konsultacije
  2. Projektovanje
  3. Proizvodnja i testiranje
  4. Isporuka i podrška
- Tim
- Potvrđene statistike
- Timeline — samo stvarni datumi
- CTA

Stvarne fotografije ljudi i pogona imaju veću vrednost od stock fotografija.

---

# 8. Usluge — `/usluge`

## H1

```text
Kompletna rešenja za hidrauliku i pneumatiku.
```

## Usluge

### 01 Projektovanje
Koncept, proračun, 2D/3D, tehnička dokumentacija.

### 02 Inženjering
Dimenzionisanje, izbor komponenti, analiza i optimizacija.

### 03 Proizvodnja
Agregati, razvodnici, sklopovi, specijalna rešenja.

### 04 Montaža
Montaža, povezivanje, testiranje, puštanje u rad.

### 05 Servis
Dijagnostika, preventivno održavanje, intervencije.

### 06 Remont
Obnova, zamena komponenti, modernizacija.

### 07 Tehnička podrška
Konsultacije, izbor komponenti, podrška posle isporuke.

Prikazati samo industrije za koje firma stvarno ima iskustva.

---

# 9. Hidraulika — `/hidraulika`

Ovo je jedna od najvažnijih SEO landing stranica.

## Keyword cluster

Primarno:

- hidraulika
- hidraulični sistemi

Sekundarno, prirodno u sadržaju:

- hidraulični agregati
- hidraulični cilindri
- hidraulični ventili
- hidraulična creva
- cevi i priključci
- servis hidraulike
- remont hidraulike
- industrijska hidraulika

## H1

```text
Hidraulična snaga. Precizna kontrola.
```

## Sekcije

- Hidraulični agregati
- Cilindri
- Ventili
- Cevi i priključci
- Servis i remont
- Zašto PROM-ING hidraulika?
- Proces:
  `Analiza → Projektovanje → Proizvodnja → Testiranje → Isporuka`
- Blueprint hidraulične šeme
- Stvarni case study
- CTA

Case study treba da ima problem, zahtev, rešenje, tehnički pristup, fotografije i rezultat. Ne izmišljati procente.

---

# 10. Pneumatika — `/pneumatika`

## Keyword cluster

- pneumatika
- pneumatski sistemi
- industrijska pneumatika
- pneumatski cilindri
- pneumatski ventili
- priprema vazduha
- pneumatska automatizacija
- servis pneumatike

## H1

```text
Pneumatika. Pokret za automatizaciju.
```

## Sekcije

- Pneumatski sistemi
- Cilindri
- Ventili
- Priprema vazduha
- Automatizacija i održavanje
- Prednosti:
  - Preciznost i kontrola
  - Efikasnost
  - Čist rad
  - Fleksibilna integracija
- Primene
- Istaknuti projekat
- CTA

---

# 11. Projekti — `/projekti`

## H1

```text
Realizovani projekti.
```

## Filteri

- Sve
- Hidraulika
- Pneumatika
- Inženjering
- Servis
- Remont

## Data model

```ts
type Project = {
  slug: string;
  title: string;
  category: string[];
  shortDescription: string;
  client?: string;
  industry?: string;
  problem?: string;
  solution?: string;
  result?: string;
  image: string;
};
```

## Detaljna project strana

Primer:

```text
/projekti/hidraulicna-stanica-industrijska-presa
```

Sekcije:

1. Naslov
2. Industrija
3. Problem
4. Zahtev klijenta
5. PROM-ING rešenje
6. Tehnički pristup
7. Fotografije
8. Rezultat
9. Povezane usluge
10. CTA

Ovo je odlično za long-tail SEO.

---

# 12. Kontakt — `/kontakt`

## H1

```text
Kontaktirajte PROM-ING.
```

Prikazati kao pravi HTML tekst:

- PROM-ING D.O.O.
- Donji Ribnik, 37243
- Trstenik, Srbija
- 063 605705
- potvrđen email
- potvrđeno radno vreme

Ne stavljati ključne poslovne podatke samo unutar slike.

## Forma

- Ime i prezime
- E-mail
- Telefon
- Kompanija
- Tema upita
- Poruka
- Privacy checkbox

Tema:

- Opšte informacije
- Ponuda
- Hidraulika
- Pneumatika
- Servis
- Remont
- Tehničko pitanje

Dodati mapu sa tačno potvrđenim pinom.

---

# 13. Animacije

Cilj: živ sajt, ali ne cirkus.

## Dozvoljeno

- hero image reveal;
- mask reveal za naslov;
- blagi stagger;
- SVG blueprint `pathLength`;
- service card image `scale 1 → 1.03`;
- strelica 4–6 px na hover;
- project image reveal;
- animirani counters samo za stvarne brojeve;
- diskretan scroll cue.

Obavezno:

```css
@media (prefers-reduced-motion: reduce) {
  /* smanjiti/ugasiti dekorativne animacije */
}
```

---

# 14. SEO arhitektura — obavezno

Svaka važna stranica mora imati:

- tačno jedan glavni H1;
- unikatan `<title>`;
- unikatan meta description;
- jasan URL;
- canonical;
- `index, follow`;
- Open Graph;
- kvalitetne interne linkove;
- slike sa dobrim `alt` tekstom;
- semantic HTML;
- originalan sadržaj;
- SR/EN alternates kada dodamo EN.

---

# 15. Metadata plan

| URL | SEO Title | H1 | Tema |
|---|---|---|---|
| `/` | `PROM-ING | Hidraulika i pneumatika | Trstenik` | `Preciznost u pokretu.` | hidraulika i pneumatika |
| `/o-nama` | `O nama | PROM-ING hidraulika i pneumatika` | `Inženjering koji pokreće industriju.` | kompanija |
| `/usluge` | `Hidraulika i pneumatika – projektovanje, servis i remont | PROM-ING` | `Kompletna rešenja za hidrauliku i pneumatiku.` | usluge |
| `/hidraulika` | `Hidraulika – agregati, cilindri, ventili i servis | PROM-ING` | `Hidraulična snaga. Precizna kontrola.` | industrijska hidraulika |
| `/pneumatika` | `Pneumatika – sistemi, cilindri, ventili i automatizacija | PROM-ING` | `Pneumatika. Pokret za automatizaciju.` | industrijska pneumatika |
| `/projekti` | `Projekti hidraulike i pneumatike | PROM-ING` | `Realizovani projekti.` | reference |
| `/kontakt` | `Kontakt | PROM-ING Donji Ribnik, Trstenik` | `Kontaktirajte PROM-ING.` | lokalni kontakt |

---

# 16. Meta descriptions

## Home

```text
PROM-ING D.O.O. iz Donjeg Ribnika kod Trstenika pruža rešenja iz oblasti hidraulike i pneumatike: projektovanje, proizvodnju, servis i remont.
```

## Hidraulika

```text
Projektovanje, proizvodnja, servis i remont hidrauličnih sistema. Hidraulični agregati, cilindri, ventili, cevi i priključci – PROM-ING.
```

## Pneumatika

```text
Pneumatski sistemi, cilindri, ventili, priprema vazduha i industrijska automatizacija. Rešenja projektovana prema zahtevima vašeg procesa.
```

## Usluge

```text
Kompletna inženjerska rešenja za hidrauliku i pneumatiku: projektovanje, proizvodnja, montaža, servis, remont i tehnička podrška.
```

## Kontakt

```text
Kontaktirajte PROM-ING D.O.O. u Donjem Ribniku, Trstenik za hidrauliku, pneumatiku, servis, remont i industrijska rešenja po meri.
```

Google može da prikaže drugačiji snippet; description je naš predlog, ne komanda Google-u.

---

# 17. Next.js Metadata API

`app/layout.tsx`:

```tsx
import type { Metadata } from "next";

const siteUrl =
  process.env.NEXT_PUBLIC_SITE_URL ?? "https://example.com";

export const metadata: Metadata = {
  metadataBase: new URL(siteUrl),

  title: {
    default: "PROM-ING | Hidraulika i pneumatika | Trstenik",
    template: "%s | PROM-ING",
  },

  description:
    "PROM-ING D.O.O. – hidraulika i pneumatika, projektovanje, proizvodnja, servis i remont.",

  applicationName: "PROM-ING",

  openGraph: {
    type: "website",
    locale: "sr_RS",
    siteName: "PROM-ING",
    title: "PROM-ING | Hidraulika i pneumatika",
    description:
      "Projektovanje, proizvodnja, servis i remont hidrauličnih i pneumatskih sistema.",
    url: "/",
    images: [
      {
        url: "/og/prom-ing-home.jpg",
        width: 1200,
        height: 630,
        alt: "PROM-ING hidraulika i pneumatika",
      },
    ],
  },

  robots: {
    index: true,
    follow: true,
  },
};
```

Primer za `/hidraulika`:

```tsx
export const metadata: Metadata = {
  title: "Hidraulika – agregati, cilindri, ventili i servis",
  description:
    "Projektovanje, proizvodnja, servis i remont hidrauličnih sistema. Hidraulični agregati, cilindri, ventili, cevi i priključci – PROM-ING.",

  alternates: {
    canonical: "/hidraulika",
  },

  openGraph: {
    title: "Hidraulika | PROM-ING",
    description:
      "Industrijska hidraulika, sistemi i komponente po meri.",
    url: "/hidraulika",
    images: ["/og/hidraulika.jpg"],
  },
};
```

---

# 18. `robots.txt`

`app/robots.ts`:

```ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  const baseUrl =
    process.env.NEXT_PUBLIC_SITE_URL ?? "https://example.com";

  return {
    rules: {
      userAgent: "*",
      allow: "/",
      disallow: ["/api/"],
    },
    sitemap: `${baseUrl}/sitemap.xml`,
  };
}
```

Nikada ne ostaviti `Disallow: /` ili `noindex` na production sajtu.

---

# 19. Sitemap

`app/sitemap.ts`:

```ts
import type { MetadataRoute } from "next";

export default function sitemap(): MetadataRoute.Sitemap {
  const baseUrl =
    process.env.NEXT_PUBLIC_SITE_URL ?? "https://example.com";

  const routes = [
    "",
    "/o-nama",
    "/usluge",
    "/hidraulika",
    "/pneumatika",
    "/projekti",
    "/kontakt",
  ];

  return routes.map((route) => ({
    url: `${baseUrl}${route}`,
    lastModified: new Date(),
  }));
}
```

Sitemap treba submitovati u Google Search Console. On pomaže otkrivanju URL-ova, ali nije trik za rangiranje.

---

# 20. LocalBusiness JSON-LD

```tsx
const siteUrl =
  process.env.NEXT_PUBLIC_SITE_URL ?? "https://example.com";

const localBusinessJsonLd = {
  "@context": "https://schema.org",
  "@type": "LocalBusiness",

  name: "PROM-ING D.O.O.",
  url: siteUrl,

  description:
    "Projektovanje, proizvodnja, servis i remont hidrauličnih i pneumatskih sistema.",

  telephone: "+38163605705",

  address: {
    "@type": "PostalAddress",
    streetAddress: "Donji Ribnik",
    postalCode: "37243",
    addressLocality: "Donji Ribnik",
    addressRegion: "Trstenik",
    addressCountry: "RS",
  },

  // dodati tek kada se potvrdi:
  // email
  // openingHoursSpecification
  // geo
  // hasMap
  // logo
  // image
  // sameAs
};
```

Render:

```tsx
<script
  type="application/ld+json"
  dangerouslySetInnerHTML={{
    __html: JSON.stringify(localBusinessJsonLd),
  }}
/>
```

JSON-LD mora odgovarati stvarnim, vidljivim podacima.

Ne dodavati lažne ocene, fake review count, lažne lokacije, lažno radno vreme ili izmišljene klijente.

Structured data pomaže Google-u da razume stranicu, ali ne garantuje rich result.

---

# 21. Breadcrumbs

Primer:

```text
Početna > Usluge > Hidraulika
```

Koristiti pravi HTML breadcrumb i `BreadcrumbList` structured data gde odgovara.

---

# 22. SR + EN SEO

Engleska verzija mora imati poseban URL.

Dobro:

```text
/hidraulika
/en/hydraulics
```

Primer:

```tsx
alternates: {
  canonical: "/hidraulika",
  languages: {
    "sr-RS": "/hidraulika",
    "en": "/en/hydraulics",
  },
}
```

Serbian layout:

```html
<html lang="sr">
```

Ne raditi samo JavaScript prevod bez posebnih URL-ova.

---

# 23. URL pravila

Dobro:

```text
/hidraulika
/pneumatika
/projekti/hidraulicna-stanica-industrijska-presa
```

Loše:

```text
/page?id=12
/service1
/novo123
```

Slug mora biti kratak, čitljiv i smislen.

---

# 24. Heading struktura

```html
<h1>glavna tema stranice</h1>
<h2>glavne sekcije</h2>
<h3>podsekcije</h3>
```

Ne koristiti heading tagove samo radi veličine fonta.

---

# 25. SEO copy

Ne raditi keyword stuffing.

Loše:

```text
Hidraulika Trstenik servis hidraulike Trstenik najbolja hidraulika Trstenik...
```

Dobro:

```text
PROM-ING u Donjem Ribniku kod Trstenika projektuje, izrađuje i servisira
hidraulične sisteme za industrijske primene.
```

Svaka uslužna strana mora odgovoriti:

- šta nudimo;
- za koga;
- koje probleme rešavamo;
- kako radimo;
- koje sisteme/komponente radimo;
- gde poslujemo;
- kako nas kontaktirati.

---

# 26. Google Business Profile — kritično za local SEO

Checklist:

- [ ] Claim / verify profil
- [ ] Tačan naziv firme
- [ ] Ne gurati keyword u naziv ako nije deo stvarnog naziva
- [ ] Tačna adresa
- [ ] Tačan map pin
- [ ] Tačan telefon
- [ ] Tačno radno vreme
- [ ] Website URL
- [ ] Najpreciznija primarna kategorija
- [ ] Relevantne sekundarne kategorije
- [ ] Uneti usluge
- [ ] Dobar poslovni opis
- [ ] Logo
- [ ] Fotografije radionice
- [ ] Fotografije sistema/projekata
- [ ] Fotografije tima
- [ ] Redovno dodavati nove fotografije
- [ ] Tražiti stvarne recenzije
- [ ] Odgovarati na recenzije
- [ ] Ne kupovati fake reviews

Google lokalno rangiranje uglavnom posmatra:

1. **Relevance**
2. **Distance**
3. **Prominence**

Distance ne možemo „SEO-ovati“. Relevance i prominence možemo poboljšavati kroz tačne podatke, kvalitetan profil, sajt, sadržaj, recenzije, linkove i reputaciju.

---

# 27. Image SEO

Koristiti originalne fotografije kada je moguće.

Format:

- WebP
- AVIF

Dobar filename:

```text
hidraulicna-stanica-prom-ing.webp
pneumatski-sistem-prom-ing.webp
servis-hidraulike-prom-ing.webp
```

Loše:

```text
IMG_4920.jpg
final-new-2.jpg
```

Alt:

```html
alt="Hidraulična stanica projektovana i izrađena u PROM-ING-u"
```

Ne puniti alt keywordima.

---

# 28. Core Web Vitals

Ciljevi:

```text
LCP <= 2.5 s
INP <= 200 ms
CLS <= 0.1
```

na 75. percentilu realnih korisnika.

Pravila:

- `next/image`;
- hero slika optimizovana;
- ne učitavati nepotreban JS;
- Server Components po default-u;
- Client Components samo za interakcije;
- `next/font`;
- lazy load slika ispod fold-a;
- definisane dimenzije slika;
- bez ogromnog autoplay videa na mobile-u;
- animacije ne smeju blokirati render.

---

# 29. Mobile

Obavezno proveriti:

- navigaciju;
- touch targets;
- CTA;
- font veličine;
- kontakt formu;
- mapu;
- grid projekata;
- horizontal overflow;
- animacije;
- performanse na slabijem telefonu.

Mobile-first, ne desktop koji se samo smanji.

---

# 30. Accessibility

Minimum:

- semantic HTML;
- `nav`, `main`, `section`, `footer`;
- keyboard navigation;
- visible focus;
- kontrast;
- pravi `label` za svako polje;
- jasne error poruke;
- alt tekst;
- reduced motion.

---

# 31. Internal linking

Sa homepage-a:

```text
Hidraulika → /hidraulika
Pneumatika → /pneumatika
Servis → /usluge#servis
Projekti → /projekti
Kontakt → /kontakt
```

Sa hidraulike:

```text
Pogledajte projekte → /projekti
Zatražite ponudu → /kontakt?tema=hidraulika
```

Sa project detalja:

```text
Povezana usluga → /hidraulika
Slični projekti → drugi project URL
```

---

# 32. Content SEO — Phase 2

Dodati kasnije:

```text
/znanje
```

Bolje 10 stručnih tekstova nego 100 slabih AI članaka.

Teme:

1. Kako odabrati hidraulični cilindar?
2. Najčešći kvarovi hidrauličnih sistema
3. Kada je potreban remont hidraulike?
4. Hidraulika ili pneumatika — kada koristiti koji sistem?
5. Kako održavanje smanjuje zastoj mašine?
6. Čemu služi priprema vazduha?
7. Kako odabrati pneumatski ventil?
8. Znaci da hidraulična pumpa zahteva servis
9. Zašto je filtracija važna?
10. Sistem po meri vs. standardno rešenje

Tekst treba da koristi stvarno stručno znanje firme.

---

# 33. Poverenje / E-E-A-T

Dodati:

- prave fotografije pogona;
- prave fotografije tima;
- stvarne projekte;
- tačne tehničke podatke;
- podatke firme;
- reference uz dozvolu;
- autentične tehničke tekstove;
- autora/stručnjaka kada ima smisla.

---

# 34. Ne praviti copy/paste location SEO

Ne praviti 30 istih strana:

```text
/hidraulika-trstenik
/hidraulika-krusevac
/hidraulika-kraljevo
...
```

Ako firma stvarno pokriva područje, location landing page raditi samo kada imamo jedinstven, koristan sadržaj za tu lokaciju.

---

# 35. Canonical

Self canonical:

```tsx
alternates: {
  canonical: "/hidraulika",
}
```

Filter URL-ove na `/projekti` ne pretvarati automatski u nove index stranice.

---

# 36. Open Graph

Napraviti 1200×630 slike:

```text
/og/home.jpg
/og/hidraulika.jpg
/og/pneumatika.jpg
/og/usluge.jpg
/og/projekti.jpg
```

OG vizual:

- PROM-ING logo;
- kratak naslov;
- jaka industrijska fotografija;
- bez sitnog teksta.

---

# 37. Google Search Console

Posle deploy-a:

- [ ] Dodati Domain Property
- [ ] DNS verifikacija
- [ ] Submit `sitemap.xml`
- [ ] URL Inspection `/`
- [ ] URL Inspection `/hidraulika`
- [ ] URL Inspection `/pneumatika`
- [ ] URL Inspection `/usluge`
- [ ] URL Inspection `/projekti`
- [ ] URL Inspection `/kontakt`
- [ ] Pratiti indexing
- [ ] Pratiti queries
- [ ] Pratiti impressions
- [ ] Pratiti clicks
- [ ] Pratiti CTR
- [ ] Pratiti average position

SEO odluke kasnije donositi iz stvarnih Search Console podataka, ne iz nagađanja.

---

# 38. Analytics / conversions

Preporučeno: GA4 ili drugi privacy-aware analytics.

Meriti:

```text
phone_click
email_click
contact_form_submit
quote_request
project_contact_click
map_directions_click
```

SEO nije uspešan samo kada raste traffic. Uspešan je kada relevantni korisnici kontaktiraju firmu.

---

# 39. Security kontakt forme

Obavezno:

- server-side validation;
- Zod;
- rate limit;
- anti-spam;
- env variables;
- ne izlagati API keys;
- privacy checkbox;
- success/error state.

---

# 40. Folder structure

```text
prom-ing/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── globals.css
│   ├── o-nama/page.tsx
│   ├── usluge/page.tsx
│   ├── hidraulika/page.tsx
│   ├── pneumatika/page.tsx
│   ├── projekti/
│   │   ├── page.tsx
│   │   └── [slug]/page.tsx
│   ├── kontakt/page.tsx
│   ├── politika-privatnosti/page.tsx
│   ├── sitemap.ts
│   └── robots.ts
│
├── components/
│   ├── layout/
│   ├── ui/
│   ├── home/
│   ├── about/
│   ├── services/
│   ├── hydraulics/
│   ├── pneumatics/
│   ├── projects/
│   ├── contact/
│   └── seo/
│       ├── JsonLd.tsx
│       └── BreadcrumbJsonLd.tsx
│
├── data/
│   ├── company.ts
│   ├── services.ts
│   ├── projects.ts
│   └── navigation.ts
│
├── lib/
│   ├── seo.ts
│   ├── site.ts
│   └── validation.ts
│
└── public/
    ├── logo/
    ├── images/
    ├── icons/
    └── og/
```

---

# 41. Centralni company config

Ne hardcode-ovati adresu i telefon na 20 mesta.

```ts
export const company = {
  name: "PROM-ING D.O.O.",
  brand: "PROM-ING",

  address: {
    locality: "Donji Ribnik",
    postalCode: "37243",
    region: "Trstenik",
    country: "Srbija",
    countryCode: "RS",
  },

  phone: {
    display: "063 605705",
    href: "tel:+38163605705",
  },

  email: null,        // potvrditi
  workingHours: null, // potvrditi
};
```

Footer, kontakt i JSON-LD koriste isti source.

---

# 42. GitHub kvalitet

README:

- screenshot;
- opis;
- live demo;
- feature list;
- stack;
- arhitektura;
- SEO pristup;
- performance;
- accessibility;
- setup;
- env variables;
- folder structure;
- future improvements.

Dobri commit primeri:

```text
feat: add hydraulics service page
feat: implement local business structured data
seo: add page-specific metadata and canonical urls
seo: add sitemap and robots metadata routes
perf: optimize hero image loading
a11y: improve mobile menu keyboard navigation
```

---

# 43. SEO acceptance criteria

## Technical

- [ ] HTTPS
- [ ] Sve glavne strane HTTP 200
- [ ] Nema slučajnog `noindex`
- [ ] `robots.txt` radi
- [ ] `sitemap.xml` radi
- [ ] Unique title po stranici
- [ ] Unique description
- [ ] Jedan glavni H1
- [ ] Ispravan canonical
- [ ] `lang="sr"`
- [ ] SR/EN alternates kada EN bude spreman
- [ ] LocalBusiness JSON-LD validan
- [ ] Breadcrumb schema gde treba
- [ ] OG metadata
- [ ] favicon
- [ ] custom 404
- [ ] nema broken linkova

## Content

- [ ] Nema lorem ipsum
- [ ] Nema izmišljenih brojeva
- [ ] Nema izmišljenih klijenata
- [ ] Nema stock slika predstavljenih kao PROM-ING projekti
- [ ] Hidraulika ima originalan stručan sadržaj
- [ ] Pneumatika ima originalan stručan sadržaj
- [ ] Kontakt podaci potvrđeni
- [ ] Projekti stvarni

## Local SEO

- [ ] Google Business Profile claimed
- [ ] Verified
- [ ] Tačan NAP
- [ ] Tačna kategorija
- [ ] Website povezan
- [ ] Tačno radno vreme
- [ ] Usluge unesene
- [ ] Fotografije dodate
- [ ] Recenzije se prate
- [ ] Na recenzije se odgovara

## Performance

- [ ] LCP target <= 2.5 s
- [ ] INP target <= 200 ms
- [ ] CLS target <= 0.1
- [ ] Mobile test
- [ ] Slike optimizovane
- [ ] Hero nije pretežak

---

# 44. Launch checklist

## Pre deploy

- [ ] Confirm company data
- [ ] Confirm domain
- [ ] Confirm logo rights
- [ ] Confirm project photo rights
- [ ] Confirm partner logo/reference permissions
- [ ] Final copy
- [ ] Titles
- [ ] Descriptions
- [ ] JSON-LD
- [ ] Sitemap
- [ ] Robots
- [ ] Mobile
- [ ] Forms
- [ ] Privacy policy
- [ ] 404

## Posle deploy-a

- [ ] Search Console
- [ ] Submit sitemap
- [ ] URL Inspection
- [ ] Google Business Profile website link
- [ ] Rich Results Test
- [ ] Lighthouse
- [ ] PageSpeed Insights
- [ ] Test call CTA
- [ ] Test form
- [ ] Test real mobile device

---

# 45. Faze rada

## Phase 1 — Foundation
Next.js, TypeScript, Tailwind, fontovi, colors, layout, Header/Footer, company config, base SEO.

## Phase 2 — Homepage
Hero, services, projects, CTA, animations.

## Phase 3 — Pages
O nama, Usluge, Hidraulika, Pneumatika, Projekti, Kontakt.

## Phase 4 — SEO audit
Metadata, canonical, internal links, JSON-LD, sitemap, robots, image SEO, local SEO.

## Phase 5 — Polish
Animations, responsive, performance, accessibility, browser/device testing.

## Phase 6 — Production
Custom domen, Search Console, Google Business Profile, analytics, monitoring.

---

# 46. Prioriteti za Google

1. Tačni poslovni podaci
2. Google Business Profile
3. Odlična `/hidraulika`
4. Odlična `/pneumatika`
5. Stvarni projekti
6. Brz mobile sajt
7. Search Console
8. Stvarne recenzije
9. Relevantni linkovi i reputacija

---

# 47. Ne raditi

- kupovati backlink pakete;
- kupovati fake Google reviews;
- keyword stuffing;
- skrivati SEO tekst;
- 50 copy/paste location stranica;
- stotine slabih AI članaka;
- izmišljene klijente;
- izmišljene metrike;
- menjati Google Business naziv samo da se ubace keywordi;
- slučajno ostaviti `noindex`;
- praviti ceo sajt kao JS/canvas bez semantic HTML-a.

---

# 48. Rezultat koji želimo

Za query:

```text
prom ing hidraulika
```

cilj organskog prikaza:

```text
PROM-ING | Hidraulika i pneumatika | Trstenik
PROM-ING
https://prom-ing.rs

Projektovanje, proizvodnja, servis i remont hidrauličnih
i pneumatskih sistema...
```

I, kada Google proceni da je relevantno, lokalni poslovni rezultat:

```text
PROM-ING D.O.O.
Hydraulic engineer

Google rating
Donji Ribnik
063 605705
Radno vreme
Directions
Website
```

Ovo se ne hardcode-uje u sajt. Do toga dolazimo kombinacijom:

```text
dobar website SEO
+ Google Business Profile
+ tačni poslovni podaci
+ stvarni sadržaj
+ stvarni projekti
+ recenzije
+ relevantni linkovi/reputacija
+ vreme i konzistentan rad
```

---

# 49. Zvanične reference koje pratimo pri implementaciji

Pre svakog finalnog SEO audita proveriti aktuelnu dokumentaciju:

- Google Search Central — title links, crawling, indexing
- Google Search Central — LocalBusiness structured data
- Google Search Central — structured data guidelines
- Google Search Console
- Google Business Profile Help — local ranking
- Next.js Metadata API
- Next.js sitemap / robots conventions
- web.dev — Core Web Vitals

---

# 50. Finalni princip

Ne pokušavamo da „prevarimo Google“.

Cilj je da Google-u i korisniku bude potpuno jasno:

> **PROM-ING D.O.O. je stvarna firma u Donjem Ribniku kod Trstenika koja pruža profesionalna rešenja iz hidraulike i pneumatike, sa jasnim uslugama, stvarnim projektima, tačnim poslovnim podacima i dokazivom stručnošću.**

Ako to uradimo dobro, dobijamo istovremeno:

- ozbiljan sajt za firmu;
- odličnu SEO osnovu;
- jak local SEO;
- kvalitetan production-grade GitHub portfolio projekat.
