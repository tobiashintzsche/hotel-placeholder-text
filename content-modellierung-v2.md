# Content-Modellierung V2 (Generisch / Wiederverwendbar)

> Hotel CMS Template — generische Code-Namen, projektspezifische Admin-Labels

---

## Kernprinzip

**Code-Ebene:** Alle Feldnamen sind generisch und wiederverwendbar.
`linkGroups`, `brand`

**Admin-Ebene:** Payload `label` + `admin.description` machen es projektspezifisch.
`groupLabel: "Gasthof"`, `admin.description: "Navigation für den Brauereigasthof"`

**Ergebnis:** Redakteure sehen "Gasthof" als Gruppen-Titel, Code sagt `linkGroups[0].groupLabel`. Nächstes Hotel-Projekt ändert nur Labels.

### Was sich pro Projekt ändert

| Anpassbar (Labels) | Fix (Code) |
|---|---|
| Collection Labels (singular/plural) | Collection slugs |
| Feld-Labels + Beschreibungen | Feldnamen |
| Select-Option Labels | Select-Option Values |
| Admin Gruppen-Titel | Feld-Typen + Validierung |
| Block-Labels + Thumbnails | Block-Slug + Feld-Struktur |
| Brand-Anzahl + Brand-Namen | Multi-Brand Architektur |

> **Tipp:** Projektspezifische Labels in `src/config/labels.ts` zentralisieren. Eine Datei zum Anpassen für ein neues Hotel.

---

## Vollständige Rename-Map — V1 → V2

| V1 (projektspezifisch) | → | V2 (generisch) | Payload Admin Label (Erl-Bräu) | Kontext |
|---|---|---|---|---|
| ~~gasthofLinks + hofLinks~~ | → | `linkGroups[].links` | Gruppen-Labels: "Gasthof", "Hof" | Navigation, Footer — unbegrenzte Gruppen + Links + Children |
| ~~site: gasthof\|hof\|shared~~ | → | `brand` (relationship → brands) | "Marke" | Pages, Posts, Events |
| ~~leftTag/Title/Image/Cta~~ | → | `primaryTag/Title/Image/Cta` | "Linke Seite" | heroSplit |
| ~~rightTag/Title/Image/Cta~~ | → | `secondaryTag/Title/Image/Cta` | "Rechte Seite" | heroSplit |
| ~~location: gasthof\|hof~~ | → | `venue` (relationship → venues) | "Veranstaltungsort" | Events |
| ~~diningRooms~~ | → | `venues` | "Räume & Orte" | Gasträume, Biergarten, Terrasse |
| ~~beers~~ | → | `specialties` | "Spezialitäten" | Bier, Wein, Käse etc. |
| ~~weeklyMenu~~ | → | `featured-menus` | "Wochenkarten" | Auch Tages-/Saisonkarte |
| ~~drinks~~ | → | `beverages` | "Getränkekarte" | Semantisch klarer |
| ~~seasons~~ | → | `highlights` | "Saisonale Highlights" | Breiter als nur Saisons |
| ~~motto~~ | → | `tagline` | "Motto" | Generischer |
| ~~seasonTag~~ | → | `badge` | "Badge/Tag" | Nicht nur Saison |

---

## Multi-Brand Architektur

Statt hardcoded `site: select('gasthof' | 'hof' | 'shared')` → eigene **Brands Collection**.

### Brands (`collection: brands`) — NEU

| Feld | Typ | Req | i18n | Admin | Notizen |
|---|---|---|---|---|---|
| `name` | text | REQ | i18n | | useAsTitle. "Brauereigasthof Erl-Bräu" |
| `slug` | text | AUTO | — | SIDEBAR | unique. "erl-braeu" |
| `shortName` | text | REQ | i18n | | "Gasthof" — für Badges |
| `logo` | upload | OPT | — | | Brand-spezifisches Logo |
| `colorAccent` | text | OPT | — | | Hex-Farbe |
| `isDefault` | checkbox | | — | SIDEBAR | Fallback-Brand |

**Erl-Bräu:** 3 Dokumente → "Brauereigasthof" (gasthof), "Geiselhöringer Hof" (hof), "Übergreifend" (shared, isDefault)

**Brand-Referenz überall:** Pages, Posts, Events, Rooms, Venues, Specialties → `brand: relationship → brands`

### Venues (`collection: venues`) — ersetzt diningRooms

| Feld | Typ | Req | i18n | Admin | Notizen |
|---|---|---|---|---|---|
| `name` | text | REQ | i18n | | useAsTitle |
| `slug` | text | AUTO | — | SIDEBAR | SHARED |
| `type` | select | REQ | — | SIDEBAR | indoor\|outdoor\|mixed |
| `brand` | relationship | REQ | — | SIDEBAR | → brands |
| `tag` | text | OPT | i18n | | "Biergarten" |
| `description` | textarea | OPT | i18n | | |
| `image` | upload | OPT | — | | |
| `capacity` | number | OPT | — | SIDEBAR | |

---

## Globals V2

### Navigation (`global: navigation`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `logo` | upload | REQ | — | |
| `linkGroups` | array | REQ | | Unbegrenzt. Jede Gruppe = eine Nav-Sektion |
| → `groupLabel` | text | OPT | i18n | Gruppen-Titel, z.B. "Gasthof". Leer = Links direkt in Nav |
| → `brand` | relationship | OPT | — | → brands. Verknüpft Gruppe mit Marke |
| → `links` | array | REQ | | minRows: 1. Unbegrenzt. |
| &nbsp;&nbsp;→ `label` | text | REQ | i18n | "Speisekarte" / "Menu" |
| &nbsp;&nbsp;→ `url` | text | OPT | — | Leer = nur Titel (Dropdown-Trigger) |
| &nbsp;&nbsp;→ `openInNewTab` | checkbox | | — | Für externe Links |
| &nbsp;&nbsp;→ `children` | array | OPT | | Sub-Links (Dropdown/Mega-Menu) |
| &nbsp;&nbsp;&nbsp;&nbsp;→ `label` | text | REQ | i18n | |
| &nbsp;&nbsp;&nbsp;&nbsp;→ `url` | text | REQ | — | |
| &nbsp;&nbsp;&nbsp;&nbsp;→ `description` | text | OPT | i18n | Kurzbeschreibung für Mega-Menu |
| `cta` | group | OPT | | SHARED: CTA |

> **Erl-Bräu:** 2 linkGroups — Gruppe 1: "Gasthof" mit Speisekarte, Biergarten etc. Gruppe 2: "Hof" mit Zimmer, Events etc.
> **Single-Brand:** 1 linkGroup ohne groupLabel — Links direkt in der Nav.

### Footer (`global: footer`)

| Feld | Typ | V1 | Req | i18n | Notizen |
|---|---|---|---|---|---|
| `variant` | select | | REQ | — | SIDEBAR. classic\|compact\|premium |
| `linkGroups` | array | ~~gasthofLinks + hofLinks~~ | REQ | | Gleiche Struktur wie Navigation.linkGroups |
| `socialLinks` | array {platform, url} | | OPT | — | |
| `tagline` | text | ~~motto~~ | OPT | i18n | Generischer |
| `ctaBand` | group | | OPT | | COND: variant=premium |
| `newsletter` | group | | OPT | | COND: variant≠compact |

### Contact, Opening Hours, Sticky CTA, SEO

Unverändert — waren bereits generisch. Siehe V1.

---

## Heroes V2

### Hero Split (`block: heroSplit`)

| Feld | Typ | V1 | Req | i18n | Notizen |
|---|---|---|---|---|---|
| `primaryTag` | text | ~~leftTag~~ | OPT | i18n | |
| `primaryTitle` | richText (min) | ~~leftTitle~~ | REQ | i18n | |
| `primarySubtitle` | textarea | ~~leftSubtitle~~ | OPT | i18n | |
| `primaryImage` | upload | ~~leftImage~~ | REQ | — | |
| `primaryCta` | group | ~~leftCta~~ | OPT | | SHARED: CTA |
| `secondaryTag` | text | ~~rightTag~~ | OPT | i18n | |
| `secondaryTitle` | richText (min) | ~~rightTitle~~ | REQ | i18n | |
| `secondarySubtitle` | textarea | ~~rightSubtitle~~ | OPT | i18n | |
| `secondaryImage` | upload | ~~rightImage~~ | REQ | — | |
| `secondaryCta` | group | ~~rightCta~~ | OPT | | SHARED: CTA |
| `badge` | group | ~~badgeMain+badgeSub~~ | OPT | | Zusammengefasst |
| → `title` | text | | OPT | i18n | "Seit 1690" |
| → `subtitle` | text | | OPT | i18n | |

> Hero Cinematic, Hero Split Info, Hero Compact — keine Änderungen, waren bereits generisch.

---

## Content Blocks V2

### Feature Section (`block: featureSection`)

| Feld | V1 | V2 | Begründung |
|---|---|---|---|
| ~~seasonTag~~ | seasonTag | `badge` | Nicht nur Saison — "Neu", "Beliebt", "Ausgezeichnet" |

### Contact Section

| V1 | V2 | Begründung |
|---|---|---|
| ~~contactSplit~~ | `contactSection` | "Split" ist Layout-Detail, nicht Funktion |

Alle anderen Blocks (introBand, welcome, pillars, gallery, videoEmbed, seoBlock, giftCard, teamBlock, directions, tourTeaser, statsBar) — **keine Änderungen**, waren bereits generisch.

---

## Collections V2

| V1 Slug | → | V2 Slug | Admin Label (Erl-Bräu) | Brand-Feld |
|---|---|---|---|---|
| pages | → | `pages` | Seiten | REQ |
| posts | → | `posts` | Blog / News | REQ |
| rooms | → | `rooms` | Zimmer | OPT |
| events | → | `events` | Veranstaltungen | REQ |
| testimonials | → | `testimonials` | Gästestimmen | OPT |
| ~~beers~~ | → | `specialties` | Spezialitäten (Biere) | OPT |
| ~~diningRooms~~ | → | `venues` | Räume & Orte | REQ |
| ~~menuCategories~~ | → | `menu-categories` | Speisekarte | — |
| ~~weeklyMenu~~ | → | `featured-menus` | Wochenkarten | — |
| ~~drinks~~ | → | `beverages` | Getränkekarte | — |
| ~~seasons~~ | → | `highlights` | Saisonale Highlights | — |
| NEU | → | `brands` | Marken | — |
| — | → | `categories` | Kategorien | — |
| media | → | `media` | Medien | — |
| users | → | `users` | Benutzer | — |

### Specialties (`collection: specialties`) — ersetzt beers

| Feld | Typ | Req | i18n | V1-Name | Notizen |
|---|---|---|---|---|---|
| `name` | text | REQ | — | | useAsTitle. Eigenname |
| `category` | text | OPT | i18n | ~~style~~ | "Helles" / "Rotwein" / "Hartkäse" |
| `distinction` | text | OPT | i18n | ~~award~~ | Auszeichnung / Herkunft |
| `imagePrimary` | upload | REQ | — | ~~imageFront~~ | |
| `imageSecondary` | upload | OPT | — | ~~imageBack~~ | Rückseite, Detail |
| `details` | text | OPT | — | ~~abv~~ | "5,2%" / "750ml" / "12 Monate gereift" |
| `brand` | relationship | OPT | — | | → brands. SIDEBAR |
| `sortOrder` | number | OPT | — | | SIDEBAR |

### Events — V2 Änderung

| Feld | V1 | V2 |
|---|---|---|
| ~~location: select~~ | Hardcoded gasthof\|hof | `venue: relationship → venues` |

---

## Shared Fields V2

| Shared Field | Datei | V2-Änderung |
|---|---|---|
| CTA Group | `fields/cta.ts` | Unverändert |
| CTA Array | `fields/ctas.ts` | Unverändert |
| Breadcrumb | `fields/breadcrumb.ts` | Unverändert |
| Section Label | `fields/section-label.ts` | Unverändert |
| Slug | `fields/slug.ts` | Unverändert |
| Icon+Label | `fields/icon-label.ts` | Unverändert |
| **Link Groups** | `fields/link-groups.ts` | **NEU** — Array von Gruppen mit optionalem Titel, Brand-Ref und unbegrenzten Links (mit Children). Für Navigation + Footer |
| **Brand Ref** | `fields/brand.ts` | **NEU** — Relationship → brands. Sidebar. Für Pages, Posts, Events, Rooms, Venues, Specialties |

---

## Zentrale Labels-Konfiguration

**Neue Datei: `src/config/labels.ts`**

```typescript
// src/config/labels.ts — Erl-Bräu Beispiel

export const labels = {
  // Brands
  brands: { singular: 'Marke', plural: 'Marken' },

  // Navigation
  linkGroups: 'Navigations-Gruppen',
  groupLabel: 'Gruppen-Titel',

  // Collections
  specialties: { singular: 'Bier', plural: 'Biere' },
  venues: { singular: 'Gastraum', plural: 'Gasträume' },
  featuredMenus: { singular: 'Wochenkarte', plural: 'Wochenkarten' },
  beverages: { singular: 'Getränk', plural: 'Getränkekarte' },
  highlights: { singular: 'Saison-Highlight', plural: 'Saisonale Highlights' },

  // Hero Split
  heroSplit: {
    primaryTag: 'Linke Seite — Oberkategorie',
    primaryTitle: 'Linke Seite — Titel',
    secondaryTag: 'Rechte Seite — Oberkategorie',
    secondaryTitle: 'Rechte Seite — Titel',
  },

  // Specialty fields (Erl-Bräu = Bier)
  specialty: {
    category: 'Bierstil',
    distinction: 'Auszeichnung',
    details: 'Alkoholgehalt',
  },
} as const
```

---

## Zusammenfassung

### Renamed (12 Felder/Collections)

- ~~gasthofLinks + hofLinks~~ → `linkGroups[].links` (unbegrenzt, verschachtelt)
- ~~leftTitle/Image/Cta~~ → `primaryTitle/Image/Cta`
- ~~rightTitle/Image/Cta~~ → `secondaryTitle/Image/Cta`
- ~~site: select~~ → `brand: relationship`
- ~~beers~~ → `specialties`
- ~~diningRooms~~ → `venues`
- ~~weeklyMenu~~ → `featured-menus`
- ~~drinks~~ → `beverages`
- ~~seasons~~ → `highlights`
- ~~motto~~ → `tagline`
- ~~seasonTag~~ → `badge`

### Neu hinzugefügt

- Collection `brands` (Multi-Brand-Architektur)
- Shared Field `fields/brand.ts`
- Shared Field `fields/link-groups.ts`
- Config `config/labels.ts` (zentrale Labels)

### Ergebnis

- **18 Blocks** — alle generisch benannt
- **14 Collections** — +brands, generische Slugs
- **7 Globals** — primaryLinks/secondaryLinks
- **8 Shared Fields** — +navLinks, +brand
- **1 Labels-Config** — einzige Datei die pro Projekt angepasst wird
