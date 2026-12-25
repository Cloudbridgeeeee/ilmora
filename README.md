# Ilmora

**Find struggling classrooms before exams do.**

AI early-warning software that combines exam results, attendance and teacher-deployment data so state education boards can see which schools and subjects need support, and plan teacher postings and interventions with evidence.

Marketing website and interactive product demonstration for Ilmora.

- Industry: Education & Skills
- Founder: Halima Abdullahi (Founder & CEO)
- Co-founder: Uchenna Agu (Co-founder & CTO)
- Co-founder: Ayodele Ogunleye (Co-founder, Assessment)
- Contact: halima@ilmora.website
- Business model: Annual licences per state board

## Stack

Vite · React 19 · TypeScript · Tailwind CSS v4 · React Router · Lucide React · Recharts.

No API keys or backend are needed. The workspace demo runs on seeded mock data kept in the browser (localStorage), and `npm test` runs the Vitest unit tests.

## Motion and interaction

- Custom cursor (`glow` style) that grows over links, shows labels on `data-cursor` elements and hides on touch devices
- First-visit preloader and a `curtain` route transition between pages
- Split-word headline reveals, scroll reveals, scroll parallax and pointer-following ambient light
- Magnetic buttons with a fill sweep, and 3D tilt cards with glare
- Everything falls back to static content for `prefers-reduced-motion`

## Getting started

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build into dist/
npm run preview    # serve the production build
npm test           # unit tests
```

Requires Node 20 or later.

## Routes

| Route | Page |
| --- | --- |
| `/` | Home: problem, solution, features, workflow, AWS, safeguards, customers, MVP, pricing, team, roadmap, FAQ |
| `/product` | Core features in detail |
| `/how-it-works` | Step-by-step workflow |
| `/use-cases` | State Universal Basic Education Boards, Private school networks, Examination bodies, Education NGOs |
| `/technology` | How Ilmora uses AWS (SageMaker AI, S3, Glue, Lambda, DynamoDB, Bedrock) |
| `/security` | Safeguards and data handling |
| `/pricing` | Annual licences per state board (illustrative) |
| `/about` | Story, principles and team |
| `/contact` | Contact and demo request (`?type=demo`) |
| `/privacy`, `/terms` | Legal drafts |
| `/workspace/*` | Interactive demo: Planning workspace |

## Editing content

Everything: copy, founders, pricing, AWS services, theme colours and fonts, cursor and transition style, and the workspace data model: lives in `src/config/business.ts`. After changing the theme there, regenerate `src/theme.css` with the values shown in that file (or edit `src/theme.css` directly).

## Deploying

`npm run build` produces a static site in `dist/`. `vercel.json` (Vercel) and `public/_redirects` + `public/_headers` (Netlify / Cloudflare Pages) set the SPA fallback, security headers and caching.

The proposed AWS architecture is described in `docs/architecture.md`.

### Before launch

- Pricing, roadmap, FAQ, privacy notice and terms are drafts.
- The workspace uses fictional demo data; the organisation and people in it are not real.
