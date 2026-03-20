# Finale offene Punkte — Entscheidungen

> Letzte Klärungen vor dem Projekt-Scaffolding

---

## 1. Lexical Rich Text Custom Blocks — ENTSCHIEDEN

### `fullEditor()` bekommt 4 Custom Blocks

Definiert in `lib/richtext.ts` via `BlocksFeature`:

```ts
fullEditor = lexicalEditor({
  features: [
    HeadingFeature({ enabledHeadingSizes: ['h2', 'h3', 'h4'] }),
    BlocksFeature({
      blocks: [
        galleryBlock,      // Grid/Slider mit 2-6 Bildern
        videoEmbedBlock,   // YouTube/Vimeo URL + opt. Thumbnail
        ctaBannerBlock,    // CTA inline im Text
        calloutBlock,      // Zitat / Hinweiskasten
      ],
    }),
    UploadFeature(),        // Einzelbilder im Text
    RelationshipFeature(),  // Links zu Rooms, Events, Posts etc.
    LinkFeature(),          // Interne + externe Links
    UnorderedListFeature(),
    OrderedListFeature(),
    ChecklistFeature(),
    InlineToolbarFeature(),
  ]
})
```

### Die 4 Lexical Blocks im Detail

#### Gallery Block (`lexical-gallery`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `images` | array [upload] | REQ | — | minRows: 2, maxRows: 6 |
| `layout` | select | REQ | — | grid \| slider. Default: grid |
| `caption` | text | OPT | i18n | Bildunterschrift für die ganze Galerie |

> Admin-Preview: Rendert Thumbnail-Grid direkt im Lexical Editor via `admin.components.Block`.

#### Video Embed Block (`lexical-video`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `url` | text | REQ | — | YouTube/Vimeo URL. Regex-Validierung |
| `caption` | text | OPT | i18n | |

> Leichtgewichtig — nur URL + Caption. Kein eigenes Thumbnail (YouTube liefert eins).

#### CTA Banner Block (`lexical-cta`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `title` | text | REQ | i18n | |
| `cta` | group | REQ | | SHARED: CTA |
| `variant` | select | OPT | — | subtle \| prominent. Default: subtle |

#### Callout Block (`lexical-callout`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `text` | textarea | REQ | i18n | Zitat oder Hinweis |
| `attribution` | text | OPT | i18n | Quelle/Autor |
| `type` | select | OPT | — | quote \| info \| tip. Default: quote |

### `minimalEditor()` — unverändert

Nur: Bold, Italic, Linebreak. Für Hero-Titel.

---

## 2. Video-Strategie — ENTSCHIEDEN: Nur Embeds

| Szenario | Lösung |
|---|---|
| Videos auf der Website | YouTube/Vimeo Embed (Layout-Block `videoEmbed` + Lexical Block `lexical-video`) |
| Selbst-gehostete Videos | NEIN — kein Upload in Vercel Blob für Videos |
| Imagefilm, Brauprozess etc. | Auf YouTube/Vimeo hochladen, dann einbetten |

**Begründung:**
- Vercel empfiehlt explizit keine großen Videodateien zu hosten (Bandbreite)
- YouTube/Vimeo bieten adaptives Streaming, CDN, Kompression gratis
- Server-Upload-Limit bei Vercel: 4.5MB (clientUploads umgeht das zwar, aber Videos in Blob = unnötige Kosten)

**Konsequenz für Media Collection:**
- `media` Collection: nur `image/*` + `application/pdf`
- Keine separate `videos` Collection nötig
- Video-URLs werden als Text-Felder in Blocks gespeichert

---

## 3. Media Collection — ENTSCHIEDEN

Eine Collection, klar definiert:

```ts
// collections/media/config.ts
{
  slug: 'media',
  upload: {
    mimeTypes: ['image/*', 'application/pdf'],
    imageSizes: [
      { name: 'hero',  width: 1920, height: 1080 },
      { name: 'card',  width: 800,  height: 600 },
      { name: 'thumb', width: 400,  height: 300 },
      { name: 'og',    width: 1200, height: 630 },
    ],
    adminThumbnail: 'thumb',
    focalPoint: true,   // Payload v3: Fokuspunkt für Bild-Cropping
  },
  fields: [
    { name: 'alt', type: 'text', required: true, localized: true },
    { name: 'caption', type: 'text', localized: true },
  ]
}
```

> **alt-Text ist required + lokalisiert** — SEO + Accessibility. Kein Bild ohne Alt-Text.

---

## 4. Cookie Consent — DSGVO

### Empfehlung: orestbida/cookieconsent

`cookieconsent` von [orestbida/cookieconsent](https://github.com/orestbida/cookieconsent) — lightweight (~10KB), React-kompatibel, DSGVO-compliant, Google Consent Mode v2 Support. Kein SaaS, kein Abo, Open Source.

### Cookie-Kategorien

| Kategorie | Cookies | Consent nötig? | Google Consent Mode |
|---|---|---|---|
| **Essentiell** | Payload Auth Session, CSRF | Nein — technisch notwendig | — |
| **Analyse** | Vercel Analytics + Google Analytics (GA4) | **Ja** — GA4 braucht Consent | `analytics_storage` |
| **Marketing** | Google Ads, ggf. Meta Pixel (Zukunft) | **Ja** | `ad_storage`, `ad_personalization` |
| **Externe Medien** | YouTube/Vimeo Embeds | **Ja** — 2-Klick-Lösung zusätzlich | — |

### Implementierung

**1. Cookie-Banner (orestbida/cookieconsent):**
- Beim ersten Besuch: Banner mit "Alle akzeptieren" / "Nur notwendige" / "Einstellungen"
- Einstellungen: Toggles pro Kategorie (Essentiell immer an, Rest optional)
- Consent wird in Cookie gespeichert (nicht localStorage — überlebt Browser-Resets)
- Erneut aufrufbar via Footer-Link "Cookie-Einstellungen"

**2. Google Consent Mode v2:**
- Consent-Signale an Google Tag Manager senden
- Bei "Analyse abgelehnt" → GA4 läuft im cookieless mode (eingeschränkte Daten, aber legal)
- Bei "Marketing abgelehnt" → keine Ads-Cookies

**3. 2-Klick für Video-Embeds (zusätzlich):**
- Auch wenn "Externe Medien" akzeptiert → YouTube-Embeds trotzdem erst nach Klick laden
- Wenn Consent erteilt: direkt laden ohne Klick

```
┌─────────────────────────────────────┐
│  ▶  [Thumbnail / Placeholder]       │
│                                     │
│  Durch Klick wird eine Verbindung   │
│  zu YouTube aufgebaut.              │
│  [Datenschutz]                      │
│                                     │
│  [Video laden]  ☐ Immer erlauben    │
└─────────────────────────────────────┘
```

### Consent-fähige Architektur

Scripts werden nur geladen wenn Consent erteilt:

```ts
// Vereinfachtes Pattern
onConsent(({ acceptedCategories }) => {
  if (acceptedCategories.includes('analytics')) {
    loadGA4()        // Google Analytics 4
  }
  if (acceptedCategories.includes('marketing')) {
    loadGTM()        // Google Tag Manager (Ads etc.)
  }
})
```

### Verwaltbar im CMS?

Optional: Google Analytics ID (`GA_MEASUREMENT_ID`) als Feld in der SEO Global. Dann kann der Kunde die ID selbst ändern ohne Code-Deploy. Aber: Script-Loading bleibt im Code.

### Zusätzlich nötig (rechtlich)

| Seite | Inhalt | Umsetzung |
|---|---|---|
| **Impressum** | Pflichtangaben nach §5 TMG | Eigene Page in Payload (brand: shared) |
| **Datenschutz** | DSGVO Art. 13/14 Informationspflichten | Eigene Page, Rich Text, Abschnitte für: Hosting (Vercel), Analytics, Cookies, Kontaktformular, E-Mail (Resend) |
| **Cookie-Richtlinie** | Optional, kann Teil der Datenschutzseite sein | Abschnitt in Datenschutz |

---

## Zusammenfassung — Alles entschieden

| Thema | Entscheidung |
|---|---|
| Lexical Custom Blocks | 4 Blocks: Gallery, Video Embed, CTA Banner, Callout |
| Video-Strategie | Nur Embeds (YouTube/Vimeo), keine selbst-gehosteten Videos |
| Media Collection | Eine Collection, image/* + PDF, 4 imageSizes, focalPoint, required alt (i18n) |
| Cookie Consent | orestbida/cookieconsent mit 4 Kategorien (Essentiell, Analyse, Marketing, Externe Medien) + Google Consent Mode v2 + 2-Klick für Embeds |
| Impressum + Datenschutz | Eigene Pages in Payload (brand: shared) |

---

## Gesamtstatus: BEREIT ZUM SCAFFOLDING

Alle Entscheidungen sind getroffen. Nächste Schritte:

1. `/plugin install github:payloadcms/payload` (Claude Code Payload Skill)
2. `npx create-payload-app` mit Vercel-Website Template
3. `vercel link` → Neon + Blob + Resend
4. CLAUDE.md erstellen (aus architektur.md + content-modellierung-v2.md)
5. Design-System → Tailwind
6. Erste Blocks implementieren
