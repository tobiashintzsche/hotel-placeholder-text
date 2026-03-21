# Prompt fuer die naechste Claude Code Session

Kopiere diesen Text als ersten Prompt in eine neue Claude Code Session.
Arbeitsverzeichnis sollte das NEUE Projekt sein (nach pnpm create payload-app).

---

## Prompt:

Ich bin Tobias, Freelance Webentwickler. Wir starten jetzt die Implementierung meines Kundenprojekts: Eine Payload CMS v3 Webseite fuer den Brauereigasthof Erl-Braeu & Geiselhoeringer Hof.

**Die komplette Vorarbeit ist erledigt:**
- 17 HTML-Prototypen mit echtem Content, Design System, lokalen Bildern
- Alle Architektur-Entscheidungen getroffen und dokumentiert
- Figma-File mit allen Designs: https://www.figma.com/design/6pRYWtUutBtJhrVk5g13ac
- Prototyp-Repo als Referenz: /Users/tobiashintzsche/dev/hotel-placeholder-text/

**Lies bitte zuerst diese Dateien aus dem Prototyp-Repo:**
1. `/Users/tobiashintzsche/dev/hotel-placeholder-text/projekt-setup/CLAUDE.md` — kompletter Tech Stack, Architektur, Conventions
2. `/Users/tobiashintzsche/dev/hotel-placeholder-text/projekt-setup/projekt-setup-anleitung.md` — Ordnerstruktur, Schritte
3. `/Users/tobiashintzsche/dev/hotel-placeholder-text/content-modellierung-v2.md` — Collections, Blocks, Globals, Fields
4. `/Users/tobiashintzsche/dev/hotel-placeholder-text/architektur.md` — detaillierte Architektur
5. `/Users/tobiashintzsche/dev/hotel-placeholder-text/payload-editing-experience.md` — Live Preview, Block-Vorschau, Editor UX

**Entscheidungen die bereits getroffen sind (nicht nochmal diskutieren):**
- Payload v3 + Next.js App Router
- Neon Postgres (`@payloadcms/db-postgres` + `@neondatabase/serverless`) — NICHT @vercel/postgres (sunset)
- Vercel Blob fuer Media
- Resend fuer Email
- shadcn/ui selektiv (button, input, sheet, dialog, form, toast, separator, badge, label, textarea, select)
- Tailwind CSS mit Custom Design Tokens (Green #026b30, Gold #c9a84c, Cream #f5f0e8)
- Fonts: Playfair Display (Headings), EB Garamond (Body), Lato (UI)
- SOLID Principles, Co-location Pattern (Block = config.ts + Component.tsx + index.ts)
- Dynamic Block Renderer (kein Switch-Statement)
- Generic Code Names + deutsche Admin-Labels via labels.ts
- Custom Forms (Server Actions + Resend), KEIN Form Builder Plugin
- Onlineshop: Formular + n8n, KEIN Shopify/Payload E-Commerce
- Cookie Consent: orestbida/cookieconsent
- next-intl fuer i18n Routing
- pnpm als Package Manager

**Infrastruktur die schon steht:**
- Domain: tobiashintzsche.de (INWX)
- Email: mail@tobiashintzsche.de (funktioniert)
- GitHub Organisation erstellt
- Vercel Account erstellt

**Was jetzt passieren muss:**
1. Payload-Projekt bootstrappen (pnpm create payload-app)
2. CLAUDE.md aus Prototyp-Repo kopieren
3. Vercel + Neon + Resend einrichten
4. shadcn/ui + Tailwind Config mit Design-System-Farben
5. Ordnerstruktur anlegen (wie in projekt-setup-anleitung.md dokumentiert)
6. Erste Collections (pages, media, users, brands)
7. Erste Blocks (heroCinematic, welcome, pillars)
8. Navigation + Footer als Globals
9. Live Preview konfigurieren
10. Erster Deploy auf Vercel

Fang an mit Schritt 1. Lies erst die Referenz-Dateien, dann bootstrappe das Projekt. Frag mich wenn du unsicher bist, aber die meisten Entscheidungen sind schon getroffen — du findest sie in den Docs.
