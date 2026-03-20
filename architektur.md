# Architektur & Projekt-Setup

> Erl-Bräu Brauereigasthof & Geiselhöringer Hof — Technische Entscheidungen, Tooling & Workflow

---

## 1 · Tech Stack — Entscheidungen

| Bereich | Entscheidung | Paket / Service | Status |
|---|---|---|---|
| CMS | PayloadCMS v3 — installiert sich direkt in Next.js | `payload` + `@payloadcms/next` | ✅ Entschieden |
| Framework | Next.js App Router (kommt mit Payload v3) | `next` | ✅ Entschieden |
| Sprache | TypeScript strict mode | `typescript` | ✅ Entschieden |
| Datenbank | Neon Postgres via Vercel Marketplace | `@payloadcms/db-vercel-postgres` | ✅ Entschieden |
| Media Storage | Vercel Blob für alle Uploads (Bilder, PDFs) | `@payloadcms/storage-vercel-blob` | ✅ Entschieden |
| Rich Text | Lexical Editor (Standard in Payload v3) | `@payloadcms/richtext-lexical` | ✅ Entschieden |
| Styling | Tailwind CSS — Design-System-Tokens aus CSS-Variablen | `tailwindcss` | ✅ Entschieden |
| E-Mail | Resend als Payload-E-Mail-Adapter + React Email Templates | `@payloadcms/email-resend` + `@react-email/*` | ✅ Entschieden |
| Hosting | Vercel (optimiert für Next.js + Payload) | Vercel Platform | ✅ Entschieden |
| i18n (Content) | Payload Localization (de, en) — CMS-Content pro Feld übersetzbar | Payload `localization` Config | ✅ Entschieden |
| i18n (Routing + UI) | next-intl — lokalisierte Routen (/de/zimmer, /en/rooms), UI-Strings, Formatierung | `next-intl` | ✅ Entschieden |
| Package Manager | pnpm (schnell, disk-effizient, Workspace-Support) | `pnpm` | ✅ Entschieden |

---

## 2 · Architekturprinzipien — SOLID & Co-Location

### SOLID

**S — Single Responsibility**
Jeder Block, jede Collection, jeder Hook hat genau eine Aufgabe. Ein `beforeChange`-Hook generiert Slugs — er validiert nicht gleichzeitig Preise. Payload-Configs werden in einzelne Dateien aufgeteilt, nicht in eine Mega-Config.

**O — Open/Closed**
Blocks sind erweiterbar ohne bestehende zu ändern. Neue Block-Typen werden hinzugefügt, indem man eine neue Datei erstellt und sie im Block-Array registriert. Der Block-Renderer resolved dynamisch — kein Switch-Statement das bei jedem Block wächst.

**L — Liskov Substitution**
Alle Hero-Varianten (Cinematic, SplitInfo, Compact) implementieren das gleiche Basis-Interface. Der Page-Renderer kann jeden Hero rendern, ohne den konkreten Typ zu kennen.

**I — Interface Segregation**
Schlanke Feld-Gruppen statt fetter Mega-Collections. Die `rooms`-Collection hat nur Zimmer-relevante Felder, nicht Hotel-weite Settings. Globals trennen: Navigation ≠ Footer ≠ SEO ≠ Contact.

**D — Dependency Inversion**
Frontend-Komponenten hängen von TypeScript-Interfaces ab, nicht von Payload-internen Typen. Payload generiert Types (`payload-types.ts`) — das Frontend importiert diese, nicht die Config selbst.

### Co-Location Pattern

| Regel | Umsetzung |
|---|---|
| Block = Einheit | Jeder Block hat Config + Component + Types in einem Ordner: `blocks/hero-cinematic/` enthält `config.ts`, `Component.tsx`, `index.ts` |
| Collection = Einheit | `collections/rooms/` enthält `config.ts`, `hooks/`, `access/`, `components/` (Admin-UI-Overrides) |
| Shared nur wenn geteilt | Wiederverwendbare Feld-Gruppen (z.B. CTA-Group, Breadcrumb-Array) leben in `fields/` — nur dort, nicht kopiert |
| Page-Routen co-located | Next.js Route `app/(frontend)/[slug]/page.tsx` liegt neben `layout.tsx`, `loading.tsx` etc. |
| Tests neben Code | `*.test.ts` im selben Ordner wie die Datei die getestet wird |

---

## 3 · Ordnerstruktur — Co-Located

```
erl-braeu/
├── src/
│   ├── payload.config.ts              # Haupt-Config (importiert alles)
│   │
│   ├── collections/                   # Payload Collections
│   │   ├── pages/
│   │   │   ├── config.ts              # Pages Collection mit Layout-Builder
│   │   │   └── hooks/
│   │   │       └── revalidate-page.ts # ISR Revalidation Hook
│   │   ├── rooms/
│   │   │   ├── config.ts
│   │   │   └── access/
│   │   ├── beers/
│   │   ├── events/
│   │   ├── posts/
│   │   ├── menu-categories/
│   │   ├── weekly-menu/
│   │   ├── dining-rooms/
│   │   ├── testimonials/
│   │   ├── drinks/
│   │   ├── media/
│   │   │   └── config.ts              # Upload-Config + imageSizes
│   │   └── users/
│   │       └── config.ts              # Auth-enabled Collection
│   │
│   ├── globals/                       # Payload Globals (7)
│   │   ├── navigation/
│   │   │   └── config.ts
│   │   ├── footer/
│   │   ├── seo/
│   │   ├── contact/
│   │   ├── opening-hours/
│   │   ├── sticky-cta/
│   │   └── index.ts                   # Re-export aller Globals
│   │
│   ├── blocks/                        # Payload Blocks (20) — CO-LOCATED
│   │   ├── hero-cinematic/
│   │   │   ├── config.ts              # Payload Block-Config
│   │   │   ├── Component.tsx          # React Frontend-Komponente
│   │   │   └── index.ts               # Re-export
│   │   ├── hero-split/
│   │   ├── hero-split-info/
│   │   ├── hero-compact/
│   │   ├── intro-band/
│   │   ├── welcome/
│   │   ├── pillars/
│   │   ├── gallery/
│   │   ├── video-embed/
│   │   ├── contact-split/
│   │   ├── feature-banner/
│   │   ├── feature-block/
│   │   ├── team-block/
│   │   ├── directions/
│   │   ├── tour-teaser/
│   │   ├── gift-card/
│   │   ├── highlights/
│   │   ├── stats-bar/
│   │   ├── seo-block/
│   │   ├── RenderBlocks.tsx           # Dynamischer Block-Renderer
│   │   └── index.ts                   # Alle Block-Configs exportiert
│   │
│   ├── fields/                        # Wiederverwendbare Feld-Gruppen
│   │   ├── cta.ts                     # {label, url} — verwendet in 8+ Blocks
│   │   ├── breadcrumb.ts              # [{label, url}] — in allen Heroes
│   │   ├── section-label.ts           # Oberkategorie-Label
│   │   └── slug.ts                    # Auto-generierter Slug + Hook
│   │
│   ├── hooks/                         # Globale Payload Hooks
│   │   ├── generate-slug.ts
│   │   └── revalidate.ts
│   │
│   ├── access/                        # Globale Access Control
│   │   ├── is-admin.ts
│   │   └── is-admin-or-self.ts
│   │
│   ├── components/                    # Frontend-Komponenten (NICHT Blocks)
│   │   ├── layout/
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── Navigation.tsx
│   │   ├── ui/                        # Basis-UI (Button, Card, etc.)
│   │   └── shared/                    # Breadcrumb, CTA-Button etc.
│   │
│   ├── lib/                           # Utilities & Helpers
│   │   ├── payload.ts                 # getPayload() Helper
│   │   ├── utils.ts                   # cn(), formatDate() etc.
│   │   └── fonts.ts                   # Playfair, Lato, EB Garamond
│   │
│   └── emails/                        # React Email Templates
│       ├── booking-confirmation.tsx
│       └── contact-form.tsx
│
├── app/                               # Next.js App Router
│   ├── (payload)/                     # Payload Admin Panel (auto-generiert)
│   │   └── admin/
│   │       └── [[...segments]]/page.tsx
│   ├── (frontend)/                    # Öffentliche Website
│   │   ├── layout.tsx                 # Header + Footer + Fonts
│   │   ├── page.tsx                   # Landing Page
│   │   ├── [slug]/
│   │   │   └── page.tsx               # Dynamische Seiten
│   │   ├── blog/
│   │   │   ├── page.tsx               # Blog-Übersicht
│   │   │   └── [slug]/
│   │   │       └── page.tsx
│   │   ├── zimmer/
│   │   └── veranstaltungen/
│   └── api/
│       └── [...payload]/              # Payload REST API
│
├── tailwind.config.ts                 # Design-System-Tokens
├── next.config.ts
├── tsconfig.json
├── .eslintrc.cjs
├── .prettierrc
├── CLAUDE.md                          # Claude Code Kontext
└── package.json
```

---

## 4 · Offizielle Payload Plugins

### Verwenden

| Plugin | Paket | Zweck |
|---|---|---|
| SEO Plugin | `@payloadcms/plugin-seo` | Meta-Felder (Title, Description, OG-Image), Auto-Generate, generateMetadata() |
| Redirects Plugin | `@payloadcms/plugin-redirects` | 301/302 Redirects im Admin Panel, SEO-Schutz bei URL-Änderungen |
| Vercel Blob Storage | `@payloadcms/storage-vercel-blob` | Alle Media-Uploads → Vercel Blob CDN |
| E-Mail Resend | `@payloadcms/email-resend` | Kontaktformulare, Admin-Notifications, Buchungsbestätigungen |

### Eigene Formulare (kein Plugin)

Eigene Formulare statt Form Builder Plugin — mehr Kontrolle über Validierung, UX und Design. Server Actions für Submissions, Resend für E-Mail-Notifications.

### Nachgelagert

| Plugin | Paket | Wann |
|---|---|---|
| Search Plugin | `@payloadcms/plugin-search` | Später, wenn Gäste-Suche gewünscht |

---

## 5 · Tooling & Developer Experience

### ESLint
- `eslint` + `@next/eslint-plugin-next`
- `@typescript-eslint/parser`
- `eslint-plugin-import` — Import-Sortierung
- `eslint-config-prettier` — kein Konflikt mit Prettier

### Prettier
- `prettier` + `prettier-plugin-tailwindcss`
- Semi: false, Single Quotes, Trailing Commas
- Tailwind Class Sorting automatisch

### Git Hooks
- `husky` — Git Hook Manager
- `lint-staged` — Nur geänderte Files
- Pre-Commit: Lint + Format + Type-Check

### Type Generation
- `payload generate:types` → auto-generiertes `payload-types.ts`
- Type-safe Frontend-Komponenten, Access Control & Hooks

### NPM Scripts

| Befehl | Beschreibung |
|---|---|
| `pnpm dev` | Next.js Dev Server + Payload Admin Panel (localhost:3000) |
| `pnpm build` | Production Build (Next.js + Payload) |
| `pnpm generate:types` | Payload TypeScript Types regenerieren |
| `pnpm lint` | ESLint über alle Dateien |
| `pnpm format` | Prettier über alle Dateien |
| `pnpm seed` | Seed-Daten in die Datenbank laden |
| `pnpm payload migrate:create` | Neue Datenbank-Migration erstellen |
| `pnpm payload migrate` | Ausstehende Migrationen ausführen |

---

## 6 · Claude Code Setup

### Payload Claude Plugin (offiziell)
```
/plugin install github:payloadcms/payload
```
Enthält: FIELDS.md, COLLECTIONS.md, HOOKS.md, ACCESS-CONTROL.md, QUERIES.md, ADAPTERS.md, ADVANCED.md

### Vercel Skills (automatisch via Vercel Plugin)
- **vercel:nextjs** — App Router, Server Components, Proxy
- **vercel:cms** — Headless CMS Patterns auf Vercel
- **vercel:vercel-storage** — Blob + Neon DB
- **vercel:email** — Resend Integration
- **vercel:shadcn** — UI-Komponenten
- **vercel:observability** — Analytics + Speed Insights
- **vercel:bootstrap** — Projekt-Setup Orchestrierung

### Figma MCP Server (offiziell)
Bereits konfiguriert. Design-to-Code: Figma-Designs lesen → Code generieren → an Projekt anpassen.

### Next.js DevTools MCP (offiziell von Vercel)
```
npm i -D @vercel/next-devtools-mcp
```
Gibt Claude Zugriff auf App-Internals zur Laufzeit — Routing, Components, Build-Errors.

### CLAUDE.md — zu erstellen
Wird automatisch in jede Claude-Session geladen. Enthält: Design-System-Tokens, Block-Schema-Referenz, Architektur-Entscheidungen, Naming Conventions, Befehle.

### Payload llms.txt
Verfügbar unter `payloadcms.com/llms.txt` — on-demand Doc-Fetching für spezifische Payload-Themen.

---

## 7 · Figma → Payload Komponenten — Workflow

```
1. Figma Design → 2. get_design_context → 3. Block Config → 4. Component.tsx → 5. Types generieren → 6. Admin testen
```

| Schritt | Was passiert | Tool / Methode |
|---|---|---|
| 1. Design in Figma | Komponente wird designed (oder aus HTML-Prototypen) | Figma / HTML-Referenz-Dateien |
| 2. Design lesen | Claude holt Design-Kontext via Figma MCP | `get_design_context` |
| 3. Block Config | Payload Block-Config: Felder, Validierung, Labels | Payload Skill + payload-blocks.html |
| 4. React Component | Frontend-Komponente mit Tailwind + Design-System-Tokens | Tailwind + CSS-Variablen |
| 5. Types | `pnpm generate:types` — aktualisiert payload-types.ts | Payload CLI |
| 6. Testen | Block im Admin Panel anlegen, Frontend prüfen | Dev Server + Browser |

### Bestehendes Material

| Datei | Verwendung |
|---|---|
| `payload-blocks.html` | Vollständige Block-Schema-Spezifikation (35 Komponenten) |
| `design-system.html` | Farben, Typografie, Spacing → tailwind.config.ts |
| `hero-varianten.html` + `hero-v2.html` | Hero-Designs → Block Components |
| `footer-varianten.html` | Footer-Varianten → Footer Global + Component |
| `komponenten.html` + `gasthof-komponenten.html` | Alle UI-Komponenten → Block Components |
| `icons.html` + `icon-vergleich.html` | Icon-Set-Entscheidung → Icon-System |

---

## 8 · Vercel Deployment

```
vercel link → Neon DB (Marketplace) → Blob Storage (Marketplace) → Resend (Marketplace) → vercel env pull → Deploy
```

### Marketplace Integrations

| Service | Befehl | Auto-provisioned Env Vars |
|---|---|---|
| Neon Postgres | `vercel integration add neon` | `POSTGRES_URL`, `POSTGRES_URL_NON_POOLING` |
| Vercel Blob | Automatisch | `BLOB_READ_WRITE_TOKEN` |
| Resend | `vercel integration add resend` | `RESEND_API_KEY` |

### Eigene Env Vars

| Variable | Beschreibung |
|---|---|
| `PAYLOAD_SECRET` | Encryption Key für Payload Auth (mind. 32 Zeichen) |
| `NEXT_PUBLIC_SERVER_URL` | Öffentliche URL (z.B. https://erl-braeu.de) |
| `REVALIDATION_KEY` | Secret für ISR Revalidation Webhooks |
| `CRON_SECRET` | Secret für Scheduled Publish Jobs |

---

## 9 · Roadmap — Setup-Reihenfolge

| # | Schritt | Details |
|---|---|---|
| 1 | Payload Plugin installieren | `/plugin install github:payloadcms/payload` in Claude Code |
| 2 | Projekt scaffolden | `npx create-payload-app` mit Vercel-Website Template |
| 3 | Vercel verlinken + Integrations | `vercel link` → Neon + Blob + Resend via Marketplace |
| 4 | CLAUDE.md erstellen | Projekt-Kontext, Design-System, Konventionen |
| 5 | Design-System → Tailwind | Farben, Fonts, Spacing aus design-system.html |
| 6 | Tooling einrichten | ESLint + Prettier + Husky + lint-staged |
| 7 | Shared Fields definieren | CTA, Breadcrumb, Section-Label, Slug |
| 8 | Globals implementieren (7) | Navigation, Footer, SEO, Contact, Opening Hours, Sticky CTA |
| 9 | Collections implementieren (~10) | Pages, Rooms, Beers, Events, Posts, Menu etc. |
| 10 | Erste 3 Blocks als Pattern | HeroCinematic + Welcome + Pillars |
| 11 | Restliche 17 Blocks | Parallelisierbar — Figma → Config → Component |
| 12 | Layout + Page Rendering | RenderBlocks, Header, Footer, [slug] Pages |
| 13 | SEO + Redirects | Plugin-Konfiguration + generateMetadata() |
| 14 | E-Mail Templates | React Email + Resend für Kontakt & Buchung |
| 15 | Seed Data + Content | Beispiel-Content aus HTML-Prototypen |
| 16 | Production Deploy | Domain anbinden, Analytics, Speed Insights |
