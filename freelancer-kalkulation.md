# Freelancer-Kalkulation, Vertrag & Fahrplan

> Interne Projektdokumentation — Vertraulich
> Stand: 20. Maerz 2026 | Projekt: Brauereigasthof Erl-Braeu & Geiselhoeringer Hof

---

## 1. Preiskalkulation

### Angebot an den Kunden

| Posten | Beschreibung | Preis |
|--------|-------------|-------|
| Design & Prototyp | 17 Seiten, 2 Marken (Gasthof + Hof), responsive, Figma | 600 EUR |
| CMS-Entwicklung | Payload v3, alle Seiten editierbar, Bilderverwaltung | 800 EUR |
| Formulare & Email | Kontakt, Reservierung, Shop-Anfrage, Bestaetigungs-Emails | 200 EUR |
| Setup & Go-Live | Hosting (Vercel), Domain-Anbindung, DNS, CMS-Einweisung | 200 EUR |
| **Gesamtpreis netto** | | **1.800 EUR** |
| + 19% MwSt | | 342 EUR |
| **Brutto-Rechnung** | | **2.142 EUR** |

### Optionale Extras

| Posten | Beschreibung | Preis |
|--------|-------------|-------|
| Onlineshop Phase 2 | n8n-Workflow, Google Sheets, Team-Benachrichtigung | 300 EUR |
| Stripe Gutscheine | Payment Links fuer Restaurantgutscheine | 200 EUR |
| Wartungsvertrag | Updates, Fixes, Support (bis 2h/Monat) | 40 EUR/Monat |

---

## 2. Was kostet es den Kunden tatsaechlich?

Die Webseite ist eine **Betriebsausgabe** — 100% absetzbar. MwSt wird ueber Vorsteuerabzug erstattet.

| Steuersatz Gasthof | Steuerersparnis | Effektive Kosten |
|---|---|---|
| 30% | 540 EUR | **1.260 EUR** |
| 35% | 630 EUR | **1.170 EUR** |
| 42% | 756 EUR | **1.044 EUR** |

**Verkaufsargument:** "Die 1.800 Euro koennen Sie komplett als Betriebsausgabe absetzen. Effektiv kostet Sie die Webseite nach Steuern ca. 1.100-1.300 Euro. Eine Agentur wuerde 5.000+ berechnen."

---

## 3. Was bleibt bei mir?

### Monatliche Business-Kosten (absetzbar)

| Tool / Service | Pro Monat | Pro Jahr |
|---|---|---|
| Claude Pro / Max | 18 EUR | 216 EUR |
| Cursor Pro | 18 EUR | 216 EUR |
| Wispr Flow | 10 EUR | 120 EUR |
| Vercel Pro | 18 EUR | 216 EUR |
| Figma (Free/Starter) | 0-12 EUR | 0-144 EUR |
| Domain tobihintzsche.de | 0,50 EUR | 5 EUR |
| Internet (anteilig 30%) | 12 EUR | 144 EUR |
| Laptop (Abschreibung) | 50 EUR | 600 EUR |
| **Gesamt** | **~140 EUR** | **~1.660 EUR** |

### Projekt-Ergebnis (6 Wochen Laufzeit)

| Position | Betrag |
|---|---|
| Einnahme netto | 2.000 EUR |
| Tool-Kosten (1,5 Monate) | -210 EUR |
| **Gewinn vor Steuern** | **1.790 EUR** |
| Einkommensteuer + Soli (~27%) | -483 EUR |
| Krankenversicherung (~15%) | -269 EUR |
| **Netto in der Tasche** | **~1.040 EUR** |

**Bei ~35h Aufwand = ~30 EUR/h netto**

### Warum sich das trotzdem lohnt

- **Portfolio-Stueck Nr. 2** — zeigst du dem naechsten Kunden
- **Wiederverwendbarer Stack** — naechstes Projekt in der halben Zeit (50+ EUR/h)
- **Wartungsvertrag** — 480 EUR/Jahr bei ~6h Aufwand = passives Einkommen
- **Weiterempfehlung** — zufriedener Gasthof-Betreiber kennt andere
- **Beim 3. Kunden** nimmst du 3.500 EUR mit Referenz + Erfahrung

---

## 4. Infrastruktur & Account-Struktur

### Vercel Setup

- **Dein Vercel Team** — ein Pro-Account, alle Kundenprojekte als separate Projekte
- **Kunde braucht keinen Vercel-Account** — nutzt nur Payload CMS
- **Bei Trennung:** Projekt kann transferiert werden

### Daten-Ownership

| Service | Laeuft unter | Eigentum | Bei Trennung |
|---|---|---|---|
| Vercel (Hosting) | Dein Team | Kunde (vertraglich) | Projekt transferieren |
| Neon (Datenbank) | Vercel Marketplace | Kunde (vertraglich) | DB-Export |
| Resend (Email) | Dein Account | Keine persistenten Daten | Neuen Account |
| GitHub (Code) | Dein Account | Kunde nach Bezahlung | Repo transferieren |
| Domain | Kunden-Account | Kunde | Nichts zu tun |

---

## 5. Werkvertrag

### SS1 Vertragsgegenstand
Erstellung einer responsiven Webseite fuer den Brauereigasthof Erl-Braeu und den Geiselhoeringer Hof. Umfang: 17 Seiten, CMS (Payload), Kontaktformulare, E-Mail-Benachrichtigungen, Hosting-Einrichtung.

### SS2 Verguetung & Zahlung
- Gesamtpreis: 1.800 EUR netto zzgl. 19% MwSt
- 50% Anzahlung bei Auftragserteilung
- 50% nach Abnahme und Go-Live
- Zahlungsziel: 14 Tage

### SS3 Zeitplan
Voraussichtliche Fertigstellung: 6 Wochen nach Auftragserteilung. Voraussetzung: Zeitnahe Zulieferung von Inhalten.

### SS4 Mitwirkungspflichten des Auftraggebers
- Bereitstellung von Texten, Bildern und Logo
- Rueckmeldung auf Entwuerfe innerhalb von 5 Werktagen
- Zugangsdaten (Domain-Registrar, Social Media)
- Fester Ansprechpartner

### SS5 Abnahme
- Preview-URL zur Pruefung
- 2 Korrekturschleifen inklusive
- Abnahme gilt als erteilt nach 10 Werktagen ohne Widerspruch

### SS6 Kuendigung durch den Auftraggeber
- **Vor Entwicklungsbeginn:** Erstattung abzgl. 200 EUR Aufwandspauschale
- **Waehrend Entwicklung:** Anteilige Berechnung nach Fertigstellungsgrad
- Uebergabe aller bis dahin erstellten Dateien und Zugaenge

### SS7 Kuendigung durch den Auftragnehmer
- Uebergabe aller Dateien und Zugaenge
- Anteilige Erstattung fuer nicht erbrachte Leistungen
- Kuendigung nur aus wichtigem Grund oder mit 4 Wochen Vorankuendigung

### SS8 Nutzungsrechte
- Alle Rechte gehen nach vollstaendiger Bezahlung an den Kunden
- Auftragnehmer darf Projekt als Referenz/Portfolio verwenden

### SS9 Gewaehrleistung
- 3 Monate nach Go-Live: Kostenlose Maengelbehebung
- Keine Gewaehrleistung fuer: Aenderungswuensche, Drittanbieter-Ausfaelle, vom Kunden verursachte Probleme

### SS10 Haftung
- Beschraenkt auf Auftragshoehe
- Keine Haftung fuer Drittanbieter-Ausfaelle oder entgangenen Gewinn

### SS11 Laufende Kosten
- Hosting (Vercel Pro, anteilig): ca. 20 EUR/Monat
- Domain: Bestandsdomain des Kunden
- Datenbank (Neon): Free-Tier, bei Bedarf ab 19 EUR/Monat

### SS12 Wartungsvertrag (optional)
- 40 EUR/Monat netto
- Inkl. 2h/Monat Support, Security-Updates
- Reaktionszeit 24h (Werktags)
- Kuendbar mit 4 Wochen zum Monatsende
- Mehraufwand: 80 EUR/h netto

---

## 6. Problemszenarien

| Szenario | Loesung | Wer zahlt? |
|---|---|---|
| Bug nach Go-Live | 3 Monate Gewaehrleistung, dann Wartungsvertrag | Du / Wartung |
| Vercel/Neon Ausfall | Managed Services, 99.99% SLA | Niemand |
| Kunde will neue Features | Neuer Auftrag | Kunde |
| Kleine Textaenderung | Kunde macht es selbst im CMS | Niemand |
| Du bist im Urlaub | Seite laeuft ohne dich | Niemand |
| Zusammenarbeit endet | Alle Daten/Code gehoeren dem Kunden | Ggf. Transfer-Aufwand |
| Kunde zahlt nicht | Anzahlung deckt Mindest-Aufwand, Arbeit pausieren | — |

---

## 7. Fahrplan

### Phase 1: Business-Setup (diese Woche)
- Domain tobihintzsche.de kaufen (Cloudflare)
- Email-Routing einrichten
- Vertrag finalisieren

### Phase 2: Kundengespraech
- Prototypen + Figma Demo zeigen
- Preis praesentieren (1.800 EUR + Wartung)
- Vertrag unterschreiben, Anzahlung

### Phase 3: Projekt starten (nach Unterschrift)

| Schritt | Was | Aufwand |
|---|---|---|
| 1 | Neues Projekt: create-payload-app, Vercel + Neon, Git | 2h |
| 2 | Design System: Tailwind, Fonts, CSS Variables, Komponenten | 4h |
| 3 | Payload Collections: pages, rooms, events, products, etc. | 6h |
| 4 | Payload Blocks: Heroes, Welcome, Pillars, Menu, Contact, etc. | 8h |
| 5 | Seiten bauen: Content aus Prototypen, Bilder hochladen | 6h |
| 6 | Formulare + Email: Server Actions, Resend, n8n-Webhook | 4h |
| 7 | Preview & Feedback: Deploy, Kunde testet, 2 Korrekturrunden | 3h |
| 8 | Go-Live: Domain, DNS, finale Checks | 2h |
| **Gesamt** | | **~35h** |
