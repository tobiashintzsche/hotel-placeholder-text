# Payload CMS — Content-Editing-Experience fuer den Gasthof

> Projektdokumentation · Stand: 20. Maerz 2026
> Wie wir dem Gasthof-Betreiber das bestmoegliche Editing-Erlebnis geben — ohne Enterprise-Lizenz.

---

## 1. Verfuegbare Features (alle kostenlos)

### Live Preview
- Aenderungen im Admin-Panel erscheinen **sofort** in einer Vorschau der echten Webseite
- Kein "Speichern und hoffen" — der Editor sieht live was passiert
- Konfiguration: `admin.livePreview.url` in der Payload Config
- Funktioniert mit Server-side und Client-side Rendering
- Breakpoints konfigurierbar (Desktop, Tablet, Mobile Preview)

```ts
// Setup in payload.config.ts
admin: {
  livePreview: {
    url: 'http://localhost:3000',
    collections: ['pages', 'events', 'rooms'],
    breakpoints: [
      { label: 'Mobile', width: 375, height: 667 },
      { label: 'Tablet', width: 768, height: 1024 },
      { label: 'Desktop', width: 1440, height: 900 },
    ],
  }
}
```

### Draft/Publish + Autosave
- Aenderungen werden automatisch als **Entwurf** gespeichert
- Veroeffentlicht wird nur wenn der Editor explizit "Publish" klickt
- Die Live-Seite bleibt unberuehrt bis zur Veroeffentlichung
- Kein "Ich hab was kaputt gemacht" — Aenderungen sind erstmal nur Entwurf

### Versionshistorie
- **Jede Aenderung** wird als Version gespeichert
- Editor kann alle Versionen durchblaettern
- **Diff-Ansicht**: Zeigt was sich geaendert hat (vorher/nachher)
- **Ein-Klick-Rollback**: Jede fruehere Version wiederherstellen
- "Ups, das war falsch" → Version von gestern wiederherstellen → fertig

### Editor-Rolle (Access Control)
- **"Gasthof-Editor" Rolle** mit eingeschraenkten Rechten
- Kann: Seiten-Inhalte bearbeiten, Bilder hochladen, Events anlegen, Speisekarte aendern
- Kann NICHT: Navigation aendern, Footer aendern, Benutzer verwalten, Einstellungen aendern
- Admin-Panel zeigt automatisch nur das, was der Editor darf
- Buttons die der Editor nicht nutzen darf, werden ausgeblendet

### Bild-Management
- **Upload**: Drag & Drop oder Datei-Dialog
- **Automatische Groessen**: Ein Bild hochladen → Payload generiert Desktop, Tablet, Mobile Versionen
- **Focal Point**: Klick auf den wichtigsten Bildbereich → Bilder werden auf jedem Geraet richtig zugeschnitten
- **Zuschneiden**: Direkt im Browser, bevor das Bild gespeichert wird
- **Alt-Text**: Pflichtfeld fuer Barrierefreiheit

### Rich Text Editor (Lexical)
- Moderner WYSIWYG-Editor von Meta
- **Markdown-Shortcuts**: `**fett**`, `*kursiv*`, `- Liste`
- **Slash-Commands**: `/` tippen zeigt alle verfuegbaren Aktionen
- Bloecke koennen direkt im Text eingefuegt werden
- Links, Listen, Ueberschriften, Bilder — alles per Toolbar oder Tastatur

---

## 2. Was Enterprise zusaetzlich bietet (brauchen wir NICHT)

| Feature | Free | Enterprise |
|---|---|---|
| Live Preview | Ja | Ja |
| Draft/Publish | Ja | Ja |
| Versionen + Rollback | Ja | Ja |
| Access Control / Rollen | Ja | Ja |
| Bild-Crop + Focal Point | Ja | Ja |
| Rich Text (Lexical) | Ja | Ja |
| SSO (SAML/OIDC) | Nein | Ja |
| Visual Editor (Inline-Editing auf der Seite) | Nein | Ja |
| Content Link (Edit-Button auf der Webseite) | Nein | Ja |
| Scheduled Publishing | Nein | Ja |
| AI Features | Nein | Ja |
| Dedicated Support | Nein | Ja |
| **Preis** | **0 EUR** | **~500-2.000+ USD/Monat** |

**Fazit:** Enterprise ist fuer Unternehmen mit 50+ Editoren und Enterprise-SSO-Anforderungen. Fuer einen Gasthof mit 1-3 Editoren ist die kostenlose Version mehr als ausreichend.

---

## 3. Optimales Setup fuer Familie Erl

### Block-Typen mit klaren deutschen Labels

Statt technischer Namen bekommen alle Bloecke verstaendliche Bezeichnungen:

| Technischer Name | Admin-Label | Beschreibung im Admin |
|---|---|---|
| `heroCinematic` | Grosses Titelbild | Das grosse Bild ganz oben auf der Seite mit Ueberschrift |
| `heroSplit` | Geteiltes Titelbild | Titelbild links, Text rechts (fuer Hotel, Tagungen) |
| `heroCompact` | Kompaktes Titelbild | Zentrierter Text auf dunklem Hintergrund |
| `welcomeBlock` | Willkommenstext | Begruessung mit grossem Anfangsbuchstaben und Bild |
| `pillars` | Drei Saeulen | Drei Highlights nebeneinander mit Icon und Text |
| `menuSection` | Speisekarte | Gerichte mit Beschreibung und Preis |
| `weeklyMenu` | Wochenkarte | Tagesgerichte von Dienstag bis Sonntag |
| `roomCards` | Zimmerkarten | Hotel-Zimmer mit Bild, Ausstattung und Preis |
| `gallery` | Bildergalerie | Mehrere Bilder in einem Raster |
| `eventTimeline` | Veranstaltungen | Termine mit Datum, Titel und Beschreibung |
| `contactForm` | Kontaktformular | Anfrageformular mit E-Mail-Versand |
| `testimonials` | Gaestestimmen | Bewertungen von Gaesten mit Sternen |
| `teamBlock` | Team / Familie | Familienfoto mit Rollen der Mitglieder |
| `statsBar` | Kennzahlen-Leiste | Zahlen wie "1871 Gegruendet", "6. Generation" |
| `beerGarden` | Biergarten | Biergarten-Infos mit Saison-Tag und Features |
| `drinkMenu` | Getraenkekarte | Biere vom Fass und weitere Getraenke |

### Block-Vorschau: 3-Stufen-System

Damit der Editor immer weiss was er gerade auswaehlt, setzen wir ein 3-Stufen-System fuer Block-Vorschauen um. Alle drei Stufen werden implementiert:

#### Stufe 1: Labels + Beschreibungen (Pflicht)
Jeder Block-Typ bekommt einen deutschen Label-Namen und eine Beschreibung die direkt im Block-Selector angezeigt wird:
- `labels.singular`: "Grosses Titelbild" statt "heroCinematic"
- `admin.description`: "Das grosse Bild ganz oben auf der Seite mit Ueberschrift und Call-to-Action"
- Der Editor versteht sofort was der Block tut, auch ohne Vorschaubild

#### Stufe 2: Thumbnail-Bilder im Block-Selector (Pflicht)
Ein Custom Admin Component ersetzt den Standard-Block-Selector durch eine visuelle Auswahl mit Vorschaubildern:
- Fuer jeden der 16 Block-Typen wird ein Screenshot/Thumbnail erstellt (aus den Figma-Designs exportiert)
- Die Thumbnails werden als statische Bilder im Admin-Panel angezeigt (z.B. 300x180px)
- Der Editor sieht visuell wie der Block auf der fertigen Seite aussehen wird
- Thumbnail-Bilder liegen in `/public/block-previews/` und werden per Custom Component geladen

```ts
// Beispiel: Custom Block-Selector Component
// admin/components/BlockSelector.tsx
const blockPreviews = {
  heroCinematic: '/block-previews/hero-cinematic.jpg',
  heroSplit: '/block-previews/hero-split.jpg',
  welcomeBlock: '/block-previews/welcome.jpg',
  menuSection: '/block-previews/menu.jpg',
  roomCards: '/block-previews/rooms.jpg',
  gallery: '/block-previews/gallery.jpg',
  // ... alle 16 Block-Typen
}
```

Quelle der Thumbnails:
- Export aus den bestehenden Figma-Designs (die haben wir schon alle)
- Oder Screenshots von den HTML-Prototypen
- Jeder Block wird als 300x180px JPG exportiert

#### Stufe 3: Live Preview als Sofort-Feedback (Pflicht)
Nachdem der Editor einen Block eingefuegt hat, sieht er sofort im Live Preview wie der Block auf der echten Seite aussieht:
- Block einfuegen → Live Preview aktualisiert sich automatisch
- Felder ausfuellen → Vorschau zeigt die Aenderungen in Echtzeit
- Gefaellt der Block nicht → loeschen und anderen waehlen
- Kein "Speichern und hoffen" — alles ist sofort sichtbar

#### Zusammenspiel der 3 Stufen

```
Editor will neuen Block hinzufuegen
  |
  v
STUFE 1: Block-Selector zeigt Liste mit deutschen Namen + Beschreibungen
  |
  v
STUFE 2: Neben jedem Namen erscheint ein Thumbnail-Bild aus Figma
         Editor waehlt visuell den passenden Block
  |
  v
STUFE 3: Block wird eingefuegt, Live Preview zeigt sofort das Ergebnis
         Editor fuellt Felder aus, Preview aktualisiert sich live
```

---

### Feld-Beschreibungen (Hilfetext fuer Editoren)

Jedes Feld bekommt eine deutsche Beschreibung die dem Editor erklaert was erwartet wird:

```ts
{
  name: 'title',
  type: 'text',
  label: 'Seitentitel',
  admin: {
    description: 'Der Haupttitel der Seite. Erscheint gross im Titelbild. Zum Beispiel: "Bayerische Schmankerl & Slow Food"',
  }
}

{
  name: 'heroImage',
  type: 'upload',
  relationTo: 'media',
  label: 'Titelbild',
  admin: {
    description: 'Das grosse Bild oben auf der Seite. Mindestens 1400x800 Pixel. Querformat funktioniert am besten.',
  }
}

{
  name: 'price',
  type: 'number',
  label: 'Preis in Euro',
  admin: {
    description: 'Preis ohne Euro-Zeichen eingeben, z.B. 14.90',
    placeholder: '14.90',
  }
}
```

### Benutzer-Rollen

| Rolle | Wer | Rechte |
|---|---|---|
| Admin | Du (Entwickler) | Alles — Collections, Globals, Users, Settings |
| Gasthof-Editor | Familie Erl | Seiten bearbeiten, Bilder hochladen, Events/Speisekarte/Zimmer verwalten |
| Hof-Editor (optional) | Mitarbeiter Geiselhoeringer Hof | Nur Hof-Seiten und Hof-Events bearbeiten |

---

## 4. Typische Aufgaben des Editors

### "Ich will die Speisekarte aendern"
1. Im Admin-Panel auf "Speisekarte" klicken
2. Gericht auswaehlen oder neues anlegen
3. Name, Beschreibung, Preis aendern
4. Live Preview zeigt sofort wie es auf der Webseite aussieht
5. "Publish" klicken → Aenderung ist live

### "Ich will ein neues Event anlegen"
1. Im Admin-Panel auf "Veranstaltungen" klicken
2. "Neu erstellen" klicken
3. Datum, Titel, Beschreibung, Ort (Gasthof/Hof) eingeben
4. Optional: Bild hochladen
5. "Publish" klicken → Event erscheint auf der Webseite

### "Ich will ein Bild auf der Startseite tauschen"
1. Im Admin-Panel auf "Seiten" → "Startseite" klicken
2. Zum Block mit dem Bild scrollen
3. Neues Bild hochladen oder aus Mediathek waehlen
4. Focal Point setzen (Klick auf den wichtigsten Bereich)
5. Live Preview zeigt sofort das Ergebnis
6. "Publish" klicken

### "Ich hab was kaputt gemacht"
1. Im Admin-Panel auf die betroffene Seite gehen
2. "Versionen" Tab oeffnen
3. Fruehere Version auswaehlen
4. "Wiederherstellen" klicken → alles wie vorher

---

## 5. Video-Anleitung (geplant)

Kurze Screencasts (je 2-5 Minuten) fuer die wichtigsten Aufgaben:

| Video | Inhalt | Dauer |
|---|---|---|
| 1. Einloggen & Ueberblick | Admin-Panel oeffnen, Navigation erklaeren | 2 Min |
| 2. Seite bearbeiten | Text und Bilder auf einer Seite aendern | 3 Min |
| 3. Speisekarte aendern | Gerichte hinzufuegen, aendern, loeschen | 3 Min |
| 4. Event anlegen | Neues Event mit Datum und Beschreibung | 2 Min |
| 5. Bilder hochladen | Upload, Focal Point, Alt-Text | 3 Min |
| 6. Entwurf & Veroeffentlichen | Draft speichern, Preview, Publish | 2 Min |
| 7. Fehler rueckgaengig machen | Versionen anschauen, wiederherstellen | 2 Min |

Format: Loom oder OBS Aufnahme, gehostet auf YouTube (unlisted) oder Vercel Blob.

---

## 6. Zusammenfassung

**Was der Gasthof-Betreiber bekommt:**
- Modernes Admin-Panel mit deutschen Labels und Hilfetexten
- Live Preview — Aenderungen sofort sehen
- Draft/Publish — nichts geht kaputt
- Versionen — alles rueckgaengig machbar
- Einfache Bildverwaltung mit Focal Point
- Video-Anleitungen fuer die wichtigsten Aufgaben
- Editor-Rolle — nur das sehen was man braucht

**Was es kostet: 0 EUR** — alles Open Source, alles in der Free-Version von Payload enthalten.
