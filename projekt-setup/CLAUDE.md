# Erl-Braeu & Geiselhoeringer Hof — Payload CMS Projekt

## Projekt-Kontext
Webseite fuer den Brauereigasthof Erl-Braeu und den Geiselhoeringer Hof in Geiselhoering, Niederbayern.
Zwei Marken unter einem Dach: Gasthof (Restaurant, Hotel, Tagungen) + Hof (Hochzeiten, Konzerte, Geburtstage).
Payload CMS v3 mit Next.js App Router, deployed auf Vercel.

## Tech Stack
- **CMS**: Payload CMS v3 (native Next.js integration)
- **Framework**: Next.js App Router (Server Components default)
- **DB**: Neon Postgres via Vercel Marketplace (`@payloadcms/db-postgres` + `@neondatabase/serverless`)
- **Media**: Vercel Blob (`@payloadcms/storage-vercel-blob`)
- **Rich Text**: Lexical (`@payloadcms/richtext-lexical`)
- **UI Components**: shadcn/ui (selektiv) + Tailwind CSS
- **Styling**: Tailwind CSS mit Custom Design Tokens
- **Email**: Resend (`@payloadcms/email-resend`)
- **Hosting**: Vercel
- **i18n Content**: Payload Localization (de, en)
- **i18n UI**: next-intl
- **Package Manager**: pnpm
- **TypeScript**: strict mode

## Plugins
- USE: `@payloadcms/plugin-seo`, `@payloadcms/plugin-redirects`, `@payloadcms/storage-vercel-blob`, `@payloadcms/email-resend`
- SKIP: `@payloadcms/plugin-form-builder` (custom forms instead)
- LATER: `@payloadcms/plugin-search`

## Architektur-Regeln
- **SOLID Principles** in der Payload-Architektur
- **Co-location**: Block = `config.ts` + `Component.tsx` + `index.ts` in einem Ordner
- **Co-location**: Collection = `config.ts` + `hooks/` + `access/` in einem Ordner
- **Shared Fields** (CTA, Breadcrumb, Slug) in `/fields/`
- **Dynamic Block Renderer** — kein wachsendes Switch-Statement
- **Generic Code Names** mit project-spezifischen Admin-Labels via `config/labels.ts`

## Content-Modellierung
- 18 Layout Blocks, 14 Collections, 7 Globals, 8 Shared Fields
- Multi-Brand: `brands` Collection (nicht hardcoded select)
- Navigation: `linkGroups[]` mit unbegrenzten Gruppen/Links/Children
- Localization: per-field (nicht per-block)
- 2 Rich Text Profile: `minimalEditor()` (Bold/Italic) + `fullEditor()` (H2-H4, Listen, Links, Upload, Custom Blocks)
- Media: image/* + PDF, 4 imageSizes (hero/card/thumb/og), focalPoint, required alt

## Design System
- Farben: `green: #026b30`, `green-dark: #014d22`, `green-light: #038040`, `gold: #c9a84c`, `gold-light: #e8c97a`, `cream: #f5f0e8`, `cream-dark: #e8e0d0`, `text-dark: #1a1208`
- Fonts: Playfair Display (Headings, font-display), EB Garamond (Body, font-body), Lato (UI/Nav/Buttons, font-ui)
- Icons: Phosphor Icons (ph-thin variant)
- Responsive Breakpoint: 900px

## shadcn/ui (selektiv)
Nur diese Components installieren — kein volles shadcn Setup:
- **Installieren**: button, input, textarea, select, label, sheet (Mobile Nav), dialog (Lightbox), form (React Hook Form), toast (Feedback), separator, badge
- **NICHT installieren**: table, data-table, command, popover, menubar, tabs, dropdown-menu
- Button-Varianten: `gold` (CTA), `green` (Primary), `outline` (Secondary), `outlineWhite` (auf dunklem Hintergrund)
- cn() Utility fuer Classname-Handling
- Sheet Component fuer Mobile Hamburger Navigation (slide-in von rechts)

## Formulare
Custom Server Actions + Resend. Kein Form Builder Plugin.
- Kontakt/Reservierung: Name, Email, Telefon, Datum, Art der Anfrage, Nachricht
- Hochzeitsanfrage: + Gaestezahl, Wunschtermin
- Tagungsanfrage: + Firma, Raumkonfiguration
- Shop-Bestellung: + Produkt-Checkboxen, Menge → n8n Webhook

## Onlineshop
Kein Shopify, kein Payload E-Commerce Plugin. Stattdessen:
- Produkt-Karten aus `products` Collection
- Bestellformular → Email + n8n Webhook
- Gutscheine: Stripe Payment Links
- DHL: manuell, spaeter optional Sendcloud

## Cookie Consent
- Library: `orestbida/cookieconsent` (~10KB, OSS, Google Consent Mode v2)
- Kategorien: Essential, Analytics (GA4), Marketing, External Media (YouTube)
- 2-Click-Pattern fuer Video-Embeds

## Editing-Experience
- Live Preview aktiviert (alle Collections)
- Draft/Publish + Autosave
- Versionshistorie mit Rollback
- 3-Stufen Block-Vorschau: Labels → Thumbnails → Live Preview
- Editor-Rolle mit eingeschraenkten Rechten
- Deutsche Admin-Labels und Feld-Beschreibungen

## Code-Konventionen
- Alle Commit-Messages auf Englisch
- Keine Files erstellen die nicht angefragt sind
- Immer erst lesen bevor editiert wird
- Nur offizielle Plugins/Skills verwenden (keine Community-Packages ohne Pruefung)
- Payload Docs bei Unsicherheit pruefen: `payloadcms.com/docs`
- TypeScript strict, keine `any` Types
