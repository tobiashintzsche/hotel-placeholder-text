# Projekt-Setup Anleitung — Erl-Braeu Payload CMS

> Schritt-fuer-Schritt Anleitung zum Aufsetzen des neuen Projekts.
> Diese Datei liegt im Prototyp-Repo und wird ins neue Projekt-Repo kopiert.

---

## 1. Neues Repo erstellen

```bash
# Payload v3 Projekt erstellen
pnpm create payload-app erl-braeu-website
# Template: "blank"
# DB: "postgres" (NICHT "vercel-postgres" — das ist sunset!)
# Package Manager: pnpm

cd erl-braeu-website
git init

# Neon Serverless Driver installieren
pnpm add @neondatabase/serverless

# shadcn/ui initialisieren
pnpm dlx shadcn@latest init
# Style: Default
# Base color: Slate (wird durch eigene Farben ersetzt)
# CSS variables: Yes

# shadcn Components installieren (nur was wir brauchen)
pnpm dlx shadcn@latest add button input textarea select label sheet dialog form toast separator badge
```

**WICHTIG**: `@vercel/postgres` und `@payloadcms/db-vercel-postgres` sind **sunset**.
Wir verwenden `@payloadcms/db-postgres` mit `@neondatabase/serverless` als Connection-Pool.

## 2. CLAUDE.md kopieren

```bash
# Aus dem Prototyp-Repo kopieren
cp ../hotel-placeholder-text/projekt-setup/CLAUDE.md ./CLAUDE.md
```

## 3. Claude Code Plugins sicherstellen

Diese Plugins sollten aktiv sein (in `~/.claude/settings.json`):
- `vercel@claude-plugins-official` — Vercel Skills (nextjs, cms, email, storage, etc.)
- `figma@claude-plugins-official` — Figma MCP (Design-to-Code)

Optional installieren:
```bash
# Payload CMS offizieller Claude Plugin (wenn verfuegbar)
claude plugin install github:payloadcms/payload
```

## 4. Vercel + Neon Setup

```bash
# Vercel CLI (falls nicht installiert)
npm i -g vercel@latest

# Projekt mit Vercel verknuepfen
vercel link

# Neon DB ueber Vercel Marketplace provisionieren
# WICHTIG: @vercel/postgres ist sunset — Neon direkt verwenden!
vercel integration add neon

# Resend fuer Email
vercel integration add resend

# Environment Variables ziehen (inkl. DATABASE_URL von Neon)
vercel env pull .env.local
```

**Neon provisioniert automatisch:**
- `DATABASE_URL` — Connection String fuer Payload
- `POSTGRES_URL` — Alternative Variable
- Neon Dashboard: Branching, Auto-Scaling, Connection Pooling

## 5. Projekt-Struktur

```
erl-braeu-website/
├── CLAUDE.md                    # Projekt-Kontext fuer Claude Code
├── src/
│   ├── app/                     # Next.js App Router
│   │   ├── (frontend)/          # Oeffentliche Seiten
│   │   │   ├── [locale]/        # i18n Routing (de/en)
│   │   │   │   ├── page.tsx     # Startseite
│   │   │   │   ├── [slug]/      # Dynamische Seiten
│   │   │   │   └── layout.tsx
│   │   │   └── layout.tsx
│   │   ├── (payload)/           # Payload Admin Panel
│   │   │   └── admin/
│   │   └── api/                 # API Routes
│   │       └── [...payload]/    # Payload REST API
│   │
│   ├── payload/
│   │   ├── collections/         # Payload Collections
│   │   │   ├── pages/
│   │   │   │   ├── config.ts
│   │   │   │   ├── access/
│   │   │   │   └── hooks/
│   │   │   ├── events/
│   │   │   ├── rooms/
│   │   │   ├── products/
│   │   │   ├── testimonials/
│   │   │   ├── posts/
│   │   │   ├── media/
│   │   │   ├── users/
│   │   │   ├── brands/
│   │   │   ├── categories/
│   │   │   ├── specialties/     # Biere
│   │   │   ├── venues/          # Gasträume
│   │   │   ├── menus/           # Wochenkarte
│   │   │   └── beverages/       # Getränkekarte
│   │   │
│   │   ├── blocks/              # Layout Blocks (co-located)
│   │   │   ├── hero-cinematic/
│   │   │   │   ├── config.ts
│   │   │   │   ├── Component.tsx
│   │   │   │   └── index.ts
│   │   │   ├── hero-split/
│   │   │   ├── hero-compact/
│   │   │   ├── welcome/
│   │   │   ├── pillars/
│   │   │   ├── menu-section/
│   │   │   ├── weekly-menu/
│   │   │   ├── room-cards/
│   │   │   ├── gallery/
│   │   │   ├── event-timeline/
│   │   │   ├── contact-form/
│   │   │   ├── testimonials/
│   │   │   ├── team-block/
│   │   │   ├── stats-bar/
│   │   │   ├── beer-garden/
│   │   │   ├── drink-menu/
│   │   │   ├── gift-card/
│   │   │   └── tour-teaser/
│   │   │
│   │   ├── globals/             # Payload Globals
│   │   │   ├── navigation.ts
│   │   │   ├── footer.ts
│   │   │   ├── sticky-cta.ts
│   │   │   ├── opening-hours.ts
│   │   │   ├── contact.ts
│   │   │   ├── seo.ts
│   │   │   └── cookie-consent.ts
│   │   │
│   │   ├── fields/              # Shared Fields
│   │   │   ├── cta.ts
│   │   │   ├── breadcrumb.ts
│   │   │   ├── slug.ts
│   │   │   ├── icon-label.ts
│   │   │   ├── link-groups.ts
│   │   │   ├── brand-ref.ts
│   │   │   ├── section-label.ts
│   │   │   └── rich-text-profiles.ts
│   │   │
│   │   ├── access/              # Shared Access Control
│   │   │   ├── isAdmin.ts
│   │   │   ├── isEditor.ts
│   │   │   └── isAdminOrSelf.ts
│   │   │
│   │   └── hooks/               # Shared Hooks
│   │       ├── formatSlug.ts
│   │       └── revalidatePage.ts
│   │
│   ├── components/              # React Components
│   │   ├── layout/
│   │   │   ├── Navigation.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── StickyCta.tsx
│   │   │   └── CookieBanner.tsx
│   │   ├── blocks/              # Block Renderer Components
│   │   │   └── RenderBlocks.tsx # Dynamic Block Renderer
│   │   ├── ui/                  # Shared UI Components
│   │   │   ├── Button.tsx
│   │   │   ├── SectionLabel.tsx
│   │   │   └── Breadcrumb.tsx
│   │   └── forms/               # Form Components
│   │       ├── ContactForm.tsx
│   │       ├── ReservationForm.tsx
│   │       └── OrderForm.tsx
│   │
│   ├── lib/                     # Utilities
│   │   ├── payload.ts           # Payload Client
│   │   ├── labels.ts            # German Admin Labels
│   │   └── utils.ts
│   │
│   ├── styles/
│   │   └── globals.css          # Tailwind + CSS Variables
│   │
│   └── config/
│       └── payload.config.ts    # Payload Config
│
├── public/
│   ├── block-previews/          # Block Thumbnail Images (fuer Admin)
│   │   ├── hero-cinematic.jpg
│   │   ├── hero-split.jpg
│   │   ├── welcome.jpg
│   │   └── ...
│   └── fonts/                   # Self-hosted Fonts
│
├── messages/                    # next-intl Translations
│   ├── de.json
│   └── en.json
│
├── .env.local                   # Environment Variables (git-ignored)
├── tailwind.config.ts
├── next.config.ts
├── tsconfig.json
├── payload.config.ts
└── package.json
```

## 6. Wichtige Referenzen aus dem Prototyp-Repo

| Was | Wo im Prototyp-Repo | Wofuer |
|---|---|---|
| Design System (Farben, Fonts, Buttons) | `design-system.html` | Tailwind Config + CSS Variables |
| Alle Content-Bloecke | `komponenten.html` + `gasthof-komponenten.html` | Block-Components bauen |
| Hero-Varianten | `hero-v2.html` | 3 Hero-Block-Typen |
| Footer-Varianten | `footer-varianten.html` | Footer Global + Component |
| Navigation-Varianten | `navigation-varianten.html` | Navigation Global + Component |
| Content-Modellierung | `content-modellierung-v2.md` | Collections + Globals + Fields |
| Architektur | `architektur.md` | Tech Stack Entscheidungen |
| Onlineshop-Strategie | `onlineshop-strategie.html` + `.md` | Shop-Flow + Stripe + n8n |
| Freelancer-Kalkulation | `freelancer-kalkulation.md` | Vertrag + Preise |
| Payload Editing UX | `payload-editing-experience.md` | Admin-Labels + Rollen + Preview |
| Alle Seiten-Prototypen | `gasthof-*.html` + `hof-*.html` | Content + Struktur je Seite |
| Bilder | Symlink `gasthof-erl-braeu/` | Alle Fotos sortiert nach Kategorie |

## 7. Erste Schritte nach Setup

1. `pnpm install`
2. `vercel env pull .env.local`
3. Tailwind Config mit Design-System-Farben aus `design-system.html`
4. Basis-Collections anlegen (pages, media, users, brands)
5. Erste Blocks bauen (heroCinematic, welcome, pillars)
6. Navigation + Footer als Globals
7. Startseite als erste Page mit Blocks
8. Live Preview konfigurieren
9. Deploy auf Vercel (Preview URL)
10. Kunde testen lassen
