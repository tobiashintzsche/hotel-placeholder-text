# Content-Modellierung

> Feld-Analyse für alle 35 Komponenten — Required/Optional, Lokalisierung, Sidebar, Shared Fields, Admin-UX

## Legende

- **REQ** = Pflichtfeld
- **OPT** = Optional
- **i18n** = Lokalisiert (de/en)
- **NO-i18n** = Nicht lokalisiert
- **SIDEBAR** = Im Admin-Sidebar
- **SHARED** = Wiederverwendbares Feld
- **COND** = Conditional (ein-/ausgeblendet)
- **AUTO** = Auto-generiert
- **MERGE** = Zusammenführbar

---

## 1 · Grundprinzipien

### Required vs. Optional — Faustregel

| Regel | Begründung |
|---|---|
| Titel ist immer required | Ohne Titel kein sinnvoller Content — Admin-Liste wäre leer |
| Bilder: required bei Hero-Blocks, optional bei Content-Blocks | Ein Hero ohne Bild ist kaputt, ein Feature-Block kann auch ohne |
| CTAs sind immer optional | Nicht jede Section braucht einen Button |
| sectionLabel ist immer optional | Design-Element, nicht Content |
| Subtitle/Description: optional | Component passt Layout an wenn leer |
| Arrays: min 1 wenn strukturell nötig | z.B. Pillars ohne Items macht keinen Sinn → minRows: 1 |
| Select-Felder: required mit Default | Nie "leere Auswahl" erlauben |

### Lokalisierung — Faustregel

| Lokalisieren | NICHT lokalisieren |
|---|---|
| Titel, Subtitel, Beschreibungen | Bilder (gleiche Fotos in DE + EN) |
| CTA Labels ("Jetzt buchen" / "Book now") | URLs (gleiche Ziel-Seite) |
| Rich Text Body | Preise, Zahlen (€ ist €) |
| Menü-Item-Namen & Beschreibungen | Sortierung (sortOrder) |
| Alt-Texte von Bildern | Icons, Selects (technische Werte) |
| Section Labels | Telefon, E-Mail, Koordinaten |
| Allergen-Hinweise | Datum/Uhrzeit (formatiert via next-intl) |
| Opening Hours "note" Feld | Kapazitäten (Zahlen) |

> **Payload-Tipp:** Lokalisierung auf Feld-Ebene, nicht auf Block-Ebene. Wenn der gesamte Block lokalisiert wird, muss der Redakteur das Layout in beiden Sprachen separat pflegen — das ist Fehlerquelle #1.

---

## 2 · Shared Fields — Wiederverwendbare Feld-Gruppen

Definiert in `src/fields/`.

| Shared Field | Datei | Felder | Verwendet in | i18n |
|---|---|---|---|---|
| **CTA Group** | `fields/cta.ts` | `label` (text, i18n) + `url` (text) + `style` (select: primary\|secondary\|ghost) | heroSplit, heroCinematic, heroSplitInfo, heroCompact, videoEmbed, featureBanner, featureBlock, giftCard, footer — **9+ Blocks** | nur label |
| **CTA Array** | `fields/ctas.ts` | Array von CTA Groups, maxRows: 2 | heroCinematic, heroSplitInfo, heroCompact | pro label |
| **Breadcrumb** | `fields/breadcrumb.ts` | Array von `{label, url}` | heroCinematic, heroSplitInfo, heroCompact | pro label |
| **Section Label** | `fields/section-label.ts` | `sectionLabel` (text, optional, i18n) | welcome, videoEmbed, featureBanner, featureBlock — **4+ Blocks** | ja |
| **Slug** | `fields/slug.ts` | `slug` (text, unique, auto from title via Payload built-in slugField()) | pages, posts, rooms, events, beers | NEIN — ein Slug, next-intl routet |
| **Icon+Label Chip** | `fields/icon-label.ts` | `{icon: select, label: text (i18n)}` | featureBlock.chips, rooms.features, directions.rows, pillars.items | nur label |

> **Slug-Strategie:** Payload v3 hat ein eingebautes `slugField()` mit Admin-UI (Lock/Unlock, Re-Generate). Der Slug ist NICHT lokalisiert — `/de/zimmer/komfort-doppel` und `/en/rooms/komfort-doppel` teilen denselben Slug.

---

## 3 · Lokalisierungs-Strategie im Detail

> **Wichtig:** Payload lokalisiert auf Feld-Ebene. Das `layout`-Feld (Blocks) wird NICHT lokalisiert — nur die Text-Felder INNERHALB der Blocks. So bleibt das Layout identisch, nur die Texte wechseln.

| Komponente | Strategie | Begründung |
|---|---|---|
| **Pages (Layout Builder)** | Blocks-Feld NICHT lokalisieren. Felder innerhalb der Blocks einzeln. | Gleiche Seitenstruktur in DE + EN |
| **Posts (Blog)** | title, excerpt, body → i18n. image, publishedAt, category → nicht. | Artikel übersetzt, Bild/Datum gleich |
| **Speisekarte** | items[].name, items[].desc → i18n. items[].price → nicht. | "Schweinshaxe / Pork Knuckle" braucht Übersetzung, 14,90€ nicht |
| **Rooms** | name, description, features[].label → i18n. type, priceFrom, image → nicht. | Zimmerbeschreibung übersetzt, Foto gleich |
| **Beers** | award, style → i18n. name, abv → NICHT. | Biernamen sind Eigennamen |
| **Navigation** | links[].label, ctaLabel → i18n. URLs → nicht. | "Speisekarte" → "Menu" |
| **Opening Hours** | rows[].day, note → i18n. rows[].time → nicht. | Wochentage übersetzen, Uhrzeiten universell |
| **Footer** | motto, ctaBand.title, newsletter.title → i18n. socialLinks → nicht. | Social URLs global |
| **Testimonials** | text → i18n. author, source, rating → nicht. | Autorenname bleibt original |

---

## 4 · Globals (7)

### Navigation (`global: navigation`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `logo` | upload | REQ | — | Gleiches Logo für DE + EN |
| `gasthofLinks` | array | REQ | | Array-Ebene NICHT lokalisiert |
| → `label` | text | REQ | i18n | "Speisekarte" / "Menu" |
| → `url` | text | REQ | — | Interne URL, next-intl routet |
| → `children[]` | array | OPT | | Dropdown-Items |
| `hofLinks` | array | REQ | | Gleiche Struktur wie gasthofLinks |
| `ctaLabel` | text | REQ | i18n | "Tisch reservieren" / "Reserve a table" |
| `ctaUrl` | text | REQ | — | |

> **Shared Field:** gasthofLinks und hofLinks → `fields/nav-links.ts`

### Footer (`global: footer`)

| Feld | Typ | Req | i18n | Admin | Notizen |
|---|---|---|---|---|---|
| `variant` | select | REQ | — | SIDEBAR | Default: "klassisch". Steuert Conditional Fields |
| `gasthofLinks` | array | REQ | i18n label | | |
| `hofLinks` | array | REQ | i18n label | | |
| `socialLinks` | array {platform, url} | OPT | — | | platform: select |
| `motto` | text | OPT | i18n | | "Tradition seit 1690" |
| `ctaBand` | group | OPT | | COND | Nur wenn variant = "premium" |
| → `title` | text | REQ | i18n | | |
| → `subtitle` | text | OPT | i18n | | |
| → `phone` | text | REQ | — | | Aus Global "contact" ziehen? |
| → `cta` | group | OPT | | | SHARED: CTA |
| `newsletter` | group | OPT | | COND | Nur wenn variant ≠ "kompakt" |
| → `title` | text | REQ | i18n | | |
| → `subtitle` | text | OPT | i18n | | |

### Öffnungszeiten (`global: openingHours`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `rows` | array | REQ | | minRows: 1 |
| → `day` | text | REQ | i18n | "Montag–Freitag" |
| → `time` | text | REQ | — | "11:00–22:00" |
| `note` | textarea | OPT | i18n | "Ruhetag: Dienstag" |

### Kontaktdaten (`global: contact`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `address` | textarea | REQ | — | Straße ändert sich nicht |
| `phone` | text | REQ | — | |
| `email` | email | REQ | — | |
| `directions` | richText | OPT | i18n | Anfahrtsbeschreibung |
| `parkingInfo` | text | OPT | i18n | "50 Parkplätze" |

> **Single Source of Truth:** Footer und contactSplit ziehen phone/email aus diesem Global.

### Sticky CTA (`global: stickyCta`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `title` | text | REQ | i18n | |
| `subtitle` | text | OPT | i18n | |
| `phone` | text | REQ | — | Könnte aus Global contact kommen |
| `cta` | group | REQ | | SHARED: CTA |

### SEO / Meta (`global: seo`)

> Wird durch `@payloadcms/plugin-seo` ergänzt. Dieses Global nur für site-weite Defaults.

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `siteName` | text | REQ | i18n | Fallback für OG-Title |
| `defaultDescription` | textarea | REQ | i18n | Fallback |
| `ogImage` | upload | REQ | — | Default-OG |
| `favicon` | upload | REQ | — | |

---

## 5 · Hero Blocks (4 — bleiben separate Blocks)

> **Empfehlung:** 4 separate Blocks statt 1 Mega-Block. Die Felder sind zu unterschiedlich (Split hat Left/Right, Cinematic hat Stats, SplitInfo hat Infobox). Bessere Admin-UX mit Preview-Bildern pro Block.

### Hero Split — Landing (`block: heroSplit`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `leftTag` | text | OPT | i18n | "Brauereigasthof" |
| `leftTitle` | richText (minimal) | REQ | i18n | Nur Bold + Linebreaks |
| `leftSubtitle` | textarea | OPT | i18n | |
| `leftImage` | upload | REQ | — | Hero ohne Bild = kaputt |
| `leftCta` | group | OPT | | SHARED: CTA |
| `right*` | — | — | — | Gleiche Struktur wie left* |
| `badgeMain` | text | OPT | i18n | "Seit 1690" |
| `badgeSub` | text | OPT | i18n | |

### Hero Cinematic A (`block: heroCinematic`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `breadcrumb` | array | OPT | | SHARED: Breadcrumb |
| `title` | richText (minimal) | REQ | i18n | |
| `subtitle` | textarea | OPT | i18n | |
| `image` | upload | REQ | — | |
| `ctas` | array | OPT | | SHARED: CTA Array, maxRows: 2 |
| `stats` | array | OPT | | maxRows: 4 |
| → `value` | text | REQ | — | "350+" |
| → `label` | text | REQ | i18n | "Sitzplätze" / "Seats" |

### Hero Split Info B (`block: heroSplitInfo`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `breadcrumb` | array | OPT | | SHARED |
| `title` | richText (minimal) | REQ | i18n | |
| `subtitle` | textarea | OPT | i18n | |
| `image` | upload | REQ | — | |
| `ctas` | array | OPT | | SHARED: CTA Array |
| `infoboxLabel` | text | OPT | i18n | "Auf einen Blick" |
| `infoboxRows` | array | OPT | | |
| → `key` | text | REQ | i18n | "Fläche" / "Area" |
| → `value` | text | REQ | i18n | "45 m²" |

### Hero Compact C (`block: heroCompact`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `breadcrumb` | array | OPT | | SHARED |
| `title` | richText (minimal) | REQ | i18n | |
| `subtitle` | textarea | OPT | i18n | |
| `image` | upload | REQ | — | |
| `ctas` | array | OPT | | SHARED: CTA Array |

---

## 6 · Content Blocks

### Willkommen / Drop-Cap (`block: welcome`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `sectionLabel` | text | OPT | i18n | SHARED |
| `body` | richText (full) | REQ | i18n | Drop-Cap via CSS, nicht im Content |
| `signature` | text | OPT | i18n | "Familie Hösl" |
| `mainImage` | upload | OPT | — | |
| `thumbnails` | array [upload] | OPT | — | maxRows: 4 |

### Intro-Band (`block: introBand`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `quote` | text | REQ | i18n | Kurzes Zitat / Claim |
| `subtitle` | text | OPT | i18n | |

> Könnte später als Lexical Inline Block verfügbar sein.

### Drei-Säulen / USPs (`block: pillars`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `items` | array | REQ | | minRows: 1, maxRows: 3 |
| → `icon` | select | REQ | — | Phosphor Icons |
| → `title` | text | REQ | i18n | |
| → `desc` | textarea | OPT | i18n | |
| → `cta` | group | OPT | | SHARED: CTA |

### Masonry-Galerie (`block: gallery`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `images` | array | REQ | | minRows: 1 |
| → `image` | upload | REQ | — | |
| → `label` | text | OPT | i18n | Overlay-Text |
| → `size` | select | REQ | — | Default: normal. normal\|tall\|wide |

### Video-Embed (`block: videoEmbed`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `sectionLabel` | text | OPT | i18n | SHARED |
| `title` | text | REQ | i18n | |
| `description` | richText (full) | OPT | i18n | |
| `videoUrl` | text | REQ | — | YouTube/Vimeo, Regex-Validierung |
| `thumbnail` | upload | OPT | — | Custom statt YouTube-Auto |
| `cta` | group | OPT | | SHARED: CTA |

### Kontakt-Split (`block: contactSplit`)

| Feld | Typ | Req | i18n | Admin | Notizen |
|---|---|---|---|---|---|
| `title` | text | REQ | i18n | | |
| `useGlobalContact` | checkbox | | — | | Default: true → phone/email/address aus Global |
| `address` | richText | OPT | i18n | COND | Nur wenn useGlobalContact = false |
| `phone` | text | OPT | — | COND | |
| `email` | email | OPT | — | COND | |

### Feature Section (`block: featureSection`) — MERGE von featureBanner + featureBlock

| Feld | Typ | Req | i18n | Admin | Notizen |
|---|---|---|---|---|---|
| `sectionLabel` | text | OPT | i18n | | SHARED |
| `title` | text | REQ | i18n | | |
| `description` | richText (full) | OPT | i18n | | |
| `image` | upload | OPT | — | | |
| `imagePosition` | select | REQ | — | SIDEBAR | left\|right. Default: left |
| `seasonTag` | text | OPT | i18n | | "Biergarten-Saison" |
| `chips` | array | OPT | | | SHARED: IconLabel |
| `checklist` | array {text} | OPT | i18n text | | Checkmark-Liste |
| `cta` | group | OPT | | | SHARED: CTA |

### SEO-Block (`block: seoBlock`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `title` | text | REQ | i18n | |
| `text` | richText (full) | REQ | i18n | SEO-Text am Seitenende |

### Gutschein-Banner (`block: giftCard`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `title` | text | REQ | i18n | |
| `description` | richText (full) | OPT | i18n | |
| `amount` | number | OPT | — | Default-Betrag |
| `cta` | group | REQ | | SHARED: CTA — hier REQ weil Kauf |

### Team / Familie (`block: teamBlock`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `title` | text | REQ | i18n | |
| `description` | richText (full) | OPT | i18n | |
| `image` | upload | OPT | — | Familien-/Teamfoto |
| `members` | array | OPT | | |
| → `name` | text | REQ | — | Eigenname |
| → `role` | text | OPT | i18n | "Küchenchef" / "Head Chef" |
| → `icon` | select | OPT | — | |

### Anfahrt (`block: directions`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `title` | text | REQ | i18n | |
| `rows` | array | REQ | | minRows: 1 |
| → `icon` | select | REQ | — | |
| → `label` | text | REQ | i18n | "Mit dem Auto" / "By car" |
| → `text` | text | REQ | i18n | |
| `mapEmbed` | textarea | OPT | — | Google Maps Embed HTML |

### 360° Tour (`block: tourTeaser`)

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `title` | text | REQ | i18n | |
| `subtitle` | text | OPT | i18n | |
| `image` | upload | REQ | — | Preview-Bild |
| `tourUrl` | text | REQ | — | Externer Link |

### Stats Bar (`block: statsBar`) — MERGE von highlights + statsBar

| Feld | Typ | Req | i18n | Notizen |
|---|---|---|---|---|
| `items` | array | REQ | | minRows: 1, maxRows: 4 |
| → `icon` | select | OPT | — | Wenn leer → reiner Text (wie "highlights") |
| → `value` | text | REQ | — | "350+" |
| → `label` | text | REQ | i18n | "Sitzplätze" / "Seats" |

---

## 7 · Collections (10+)

### Pages (`collection: pages`)

| Feld | Typ | Req | i18n | Admin | Notizen |
|---|---|---|---|---|---|
| `title` | text | REQ | i18n | | useAsTitle |
| `slug` | text | AUTO | — | SIDEBAR | SHARED: slugField() |
| `site` | select | REQ | — | SIDEBAR | gasthof\|hof\|shared. Zwei-Marken-Discriminator |
| `layout` | blocks | REQ | — | | NICHT lokalisiert — Felder innerhalb sind einzeln i18n |
| `publishedAt` | date | OPT | — | SIDEBAR | Scheduled Publishing |
| `meta` (SEO) | — | | i18n | SIDEBAR | Auto via @payloadcms/plugin-seo |

### Posts (`collection: posts`)

| Feld | Req | i18n | Admin | Notizen |
|---|---|---|---|---|
| `title` | REQ | i18n | | useAsTitle |
| `slug` | AUTO | — | SIDEBAR | SHARED |
| `excerpt` | OPT | i18n | | Teaser |
| `body` | REQ | i18n | | richText (full) mit Inline-Blocks |
| `image` | OPT | — | | Hero-Bild |
| `publishedAt` | REQ | — | SIDEBAR | |
| `category` | OPT | — | SIDEBAR | relationship → categories |
| `site` | REQ | — | SIDEBAR | gasthof\|hof\|shared |

### Rooms (`collection: rooms`)

| Feld | Req | i18n | Admin | Notizen |
|---|---|---|---|---|
| `name` | REQ | i18n | | useAsTitle |
| `slug` | AUTO | — | SIDEBAR | SHARED |
| `type` | REQ | — | SIDEBAR | standard\|komfort\|premium |
| `description` | OPT | i18n | | richText (full) |
| `image` | REQ | — | | Hauptbild |
| `features` | OPT | | | SHARED: IconLabel |
| `priceFrom` | OPT | — | SIDEBAR | number |

### Speisekarte (`collection: menuCategories`)

| Feld | Req | i18n | Notizen |
|---|---|---|---|
| `name` | REQ | i18n | useAsTitle. "Vorspeisen" / "Starters" |
| `icon` | REQ | — | select: Phosphor Icons |
| `items` | REQ | | minRows: 1 |
| → `name` | REQ | i18n | "Schweinshaxe" / "Pork Knuckle" |
| → `desc` | OPT | i18n | |
| → `price` | REQ | — | number € |
| → `allergens` | OPT | i18n | |

### Beers (`collection: beers`)

| Feld | Req | i18n | Admin | Notizen |
|---|---|---|---|---|
| `name` | REQ | — | | useAsTitle. Eigenname! |
| `award` | OPT | i18n | | "Goldmedaille" / "Gold Medal" |
| `imageFront` | REQ | — | | |
| `imageBack` | OPT | — | | Flip-Animation |
| `abv` | OPT | — | | "5,2%" |
| `style` | OPT | i18n | | "Helles" / "Pale Lager" |
| `sortOrder` | OPT | — | SIDEBAR | number |

### Events (`collection: events`)

| Feld | Req | i18n | Admin | Notizen |
|---|---|---|---|---|
| `title` | REQ | i18n | | useAsTitle |
| `slug` | AUTO | — | SIDEBAR | SHARED |
| `description` | OPT | i18n | | richText (full) |
| `date` | REQ | — | SIDEBAR | Formatiert via next-intl |
| `location` | REQ | — | SIDEBAR | select: gasthof\|hof |
| `image` | OPT | — | | |

### Testimonials (`collection: testimonials`)

| Feld | Req | i18n | Admin | Notizen |
|---|---|---|---|---|
| `text` | REQ | i18n | | textarea |
| `author` | REQ | — | | Eigenname |
| `source` | REQ | — | SIDEBAR | select: google\|tripadvisor\|booking |
| `rating` | REQ | — | SIDEBAR | number, min: 1, max: 5 |

### Weitere Collections (analog)

- **Wochenkarte** (`weeklyMenu`): calendarWeek, dateRange, dishes[] — priceNOT i18n, dish names i18n
- **Gasträume** (`diningRooms`): tag, name (i18n), description (i18n), image, capacity
- **Getränkekarte** (`drinks`): category (select), name (i18n), info (i18n), prices[] (NOT i18n)
- **Saisonale Highlights** (`seasons`): name (i18n), timeRange, description (i18n), icon, isActive (SIDEBAR)

---

## 8 · Rich Text Strategie — Lexical Config

### Zwei Profile

| Profil | Features | Verwendet in |
|---|---|---|
| **Minimal** | Bold, Italic, Linebreak. Kein Heading, kein Link, kein Bild. | Hero-Titel |
| **Full** | H2-H4, Bold, Italic, Links, Lists, Blockquote, Inline-Code, Upload, Inline Blocks | welcome.body, posts.body, rooms.description, feature.description, seoBlock.text |

Pattern: `lib/richtext.ts` exportiert `minimalEditor()` und `fullEditor()`.

### Lexical Inline Blocks (nachgelagert)

| Inline Block | Kontext |
|---|---|
| Galerie (mini) | 2-3 Bilder inline im Blog-Post |
| Video Embed | YouTube mitten im Text |
| Intro-Band / Zitat | Hervorgehobenes Zitat im Fließtext |
| CTA Banner | "Jetzt reservieren" inline |

> Erst mit Layout-Blocks starten, Inline Blocks nachlagern wenn Redakteure es brauchen.

---

## 9 · Admin UX

### Sidebar-Felder (`admin.position: 'sidebar'`)

| Collection/Global | Sidebar-Felder |
|---|---|
| Pages | slug, site, publishedAt, SEO meta |
| Posts | slug, publishedAt, category, site |
| Rooms | slug, type, priceFrom |
| Events | slug, date, location |
| Beers | sortOrder |
| Testimonials | source, rating |
| Footer | variant |

### Conditional Fields (`admin.condition`)

| Feld | Condition |
|---|---|
| Footer: ctaBand | `variant === 'premium'` |
| Footer: newsletter | `variant !== 'kompakt'` |
| contactSplit: address/phone/email | `useGlobalContact === false` |

### Block Previews

Payload v3 Blocks unterstützen `imageURL` + `imageAltText` — Thumbnail im Block-Selektor. Screenshots aus HTML-Prototypen als Preview-Bilder verwenden.

### Helper Functions

| Helper | Datei | Beschreibung |
|---|---|---|
| `slugField()` | `fields/slug.ts` | Payload built-in: Auto-Slug, Admin UI Lock/Unlock, unique |
| `revalidatePage()` | `hooks/revalidate.ts` | afterChange: `revalidatePath()` für ISR |
| `populatePublishedAt()` | `hooks/populate-published-at.ts` | beforeChange: publishedAt = now() bei Erstveröffentlichung |
| `formatPreviewURL()` | `lib/preview.ts` | Live-Preview-URL aus Collection + Slug |
| `minimalEditor()` | `lib/richtext.ts` | Lexical: nur Bold/Italic/Linebreak |
| `fullEditor()` | `lib/richtext.ts` | Lexical: alle Features + Inline Blocks |

---

## 10 · Zusammenfassung

### Zusammengeführt (3 Merges)

- **featureBanner + featureBlock** → `featureSection` (generisch, optionale Checklist + Chips)
- **highlights + statsBar** → `statsBar` (mit optionalem Icon)
- **contactSplit** → zieht Kontaktdaten aus Global "contact"

### NICHT zusammengeführt

- **4 Hero-Varianten** bleiben separate Blocks (zu unterschiedliche Strukturen)
- **seoBlock** bleibt eigenständig (könnte später Inline Block werden)

### Ergebnis

- **18 Blocks** (vorher 20, nach 2 Merges)
- **10+ Collections** (pages, posts, rooms, events, beers, menuCategories, weeklyMenu, diningRooms, testimonials, drinks, seasons + users, media, categories)
- **7 Globals** (navigation, footer, seo, contact, openingHours, stickyCta + seo-plugin)
- **6 Shared Fields** (CTA, CTAs, Breadcrumb, SectionLabel, Slug, IconLabel)
- **6 Helper Functions** (slugField, revalidate, publishedAt, preview, minimalEditor, fullEditor)
