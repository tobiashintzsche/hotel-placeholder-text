# Domain, Email & Accounts Setup — tobiashintzsche.de

> Schritt-fuer-Schritt Anleitung zum Einrichten deiner Freelancer-Infrastruktur.
> Alles laeuft ueber tobiashintzsche.de als zentrale Domain.

---

## Schritt 1: Domain kaufen (Cloudflare Registrar)

**Warum Cloudflare:** Guenstigste .de Preise (~5 EUR/Jahr), kein Upselling, DNS + Email Routing kostenlos inklusive.

1. Gehe zu https://dash.cloudflare.com → Account erstellen (falls noch keiner)
2. "Domain Registration" → "Register Domain"
3. `tobiashintzsche.de` suchen und kaufen
4. Bezahlen (Kreditkarte oder PayPal)
5. Domain ist sofort aktiv, DNS wird von Cloudflare verwaltet

**Dauer:** 5 Minuten

---

## Schritt 2: Email einrichten (Cloudflare Email Routing)

**Warum:** Kostenlos, leitet `mail@tobiashintzsche.de` an dein bestehendes Gmail/Outlook weiter. Kein Extra-Mailserver noetig.

1. Cloudflare Dashboard → tobiashintzsche.de → "Email" → "Email Routing"
2. "Enable Email Routing" klicken
3. Route erstellen:
   - **Custom Address:** `mail@tobiashintzsche.de`
   - **Destination:** deine bestehende Gmail/Outlook Adresse
   - Bestaetigungs-Email an deine Gmail/Outlook klicken
4. Optional weitere Adressen:
   - `kontakt@tobiashintzsche.de` → gleiche Weiterleitung
   - `rechnungen@tobiashintzsche.de` → gleiche Weiterleitung

**Senden als `mail@tobiashintzsche.de`:**
Cloudflare Email Routing kann nur empfangen, nicht senden. Zum Senden als deine Domain hast du zwei Optionen:

**Option A: Gmail "Send as" (kostenlos, etwas technisch)**
1. Cloudflare DNS → DKIM/SPF Records hinzufuegen (Cloudflare macht das automatisch)
2. Gmail → Settings → "Accounts and Import" → "Send mail as" → `mail@tobiashintzsche.de`
3. Gmail fragt nach SMTP-Server — du brauchst dafuer einen SMTP Relay:
   - Resend (den wir sowieso haben) als SMTP nutzen: `smtp.resend.com`, Port 465
   - Oder: Brevo Free (300 Emails/Tag kostenlos, SMTP inklusive)

**Option B: Mailbox.org (1 EUR/Monat, einfach)**
1. https://mailbox.org → Konto erstellen (1 EUR/Monat Standard-Tarif)
2. Eigene Domain einrichten: `tobiashintzsche.de`
3. DNS Records in Cloudflare setzen (MX, SPF, DKIM — Mailbox.org gibt dir die Werte)
4. Fertig — senden UND empfangen ueber `mail@tobiashintzsche.de`
5. IMAP/SMTP Zugang → in jeder Mail-App nutzbar (Apple Mail, Outlook, Thunderbird)
6. **Vorteil:** DSGVO-konform (deutsche Server), eigener Kalender, Kontakte

**Empfehlung:** Option B (Mailbox.org) fuer 1 EUR/Monat. Spart Frickelei mit Gmail SMTP und ist professioneller.

**Dauer:** 15-30 Minuten

---

## Schritt 3: Vercel Account erstellen

1. Gehe zu https://vercel.com/signup
2. **Registriere dich mit GitHub** (nicht mit Email — einfacher fuer Deployments)
3. Nach Login: "Create Team" → Team-Name z.B. "Tobias Hintzsche" oder "TH Web"
4. Plan: **Pro** (20 USD/Monat) — brauchst du fuer Kundenprojekte
   - Oder erstmal **Hobby** (kostenlos) zum Testen, spaeter upgraden
5. Profil-Email auf `mail@tobiashintzsche.de` setzen

**Dauer:** 5 Minuten

---

## Schritt 4: GitHub Account / Organisation

Du hast vermutlich schon einen GitHub Account. Fuer Kundenprojekte:

**Option A: Alles unter deinem persoenlichen Account**
- Repos wie `tobiashintzsche/erl-braeu-website`
- Einfach, reicht fuer den Anfang

**Option B: GitHub Organisation erstellen (spaeter)**
- z.B. `th-web` Organisation
- Repos wie `th-web/erl-braeu-website`
- Sauberer wenn du mehrere Kunden hast
- Kostenlos (GitHub Free fuer Orgs)

**Empfehlung:** Erstmal Option A. Organisation kannst du spaeter machen.

---

## Schritt 5: Neon Account

Wird automatisch ueber Vercel Marketplace erstellt:

```bash
vercel integration add neon
```

- Kein separater Account noetig
- Laeuft ueber dein Vercel Team
- Free Tier: 0.5 GB Storage, 190h Compute/Monat
- Dashboard: https://console.neon.tech

Falls du doch einen separaten Neon Account willst:
1. https://neon.tech → "Sign Up" mit GitHub
2. Projekt erstellen: "erl-braeu"
3. Connection String kopieren → als `DATABASE_URL` in Vercel

---

## Schritt 6: Resend Account

Wird auch ueber Vercel Marketplace erstellt:

```bash
vercel integration add resend
```

Falls separater Account:
1. https://resend.com → "Sign Up" mit GitHub
2. Free Tier: 3.000 Emails/Monat, 100 Emails/Tag
3. Domain verifizieren: `tobiashintzsche.de` (oder Kunden-Domain spaeter)
4. API Key generieren → als `RESEND_API_KEY` in Vercel

**Domain-Verifizierung (im Resend Dashboard):**
1. "Domains" → "Add Domain" → `tobiashintzsche.de`
2. Resend gibt dir DNS Records (MX, SPF, DKIM)
3. Diese Records in Cloudflare DNS eintragen
4. Verifizierung dauert 1-5 Minuten

---

## Schritt 7: Stripe Account (fuer Gutscheine, spaeter)

Noch nicht noetig fuer den Launch. Wenn es soweit ist:

1. https://stripe.com → "Konto erstellen"
2. Geschaeftskonto verifizieren (Ausweis, Bankverbindung)
3. **Dauer:** Verifizierung kann 1-3 Tage dauern — frueh anfangen!
4. Payment Links erstellen (25€, 50€, 100€ Gutschein)
5. Webhook URL in n8n konfigurieren

---

## Zusammenfassung: Reihenfolge und Kosten

| Schritt | Was | Kosten | Dauer |
|---|---|---|---|
| 1 | Domain tobiashintzsche.de (Cloudflare) | ~5 EUR/Jahr | 5 Min |
| 2 | Email (Mailbox.org oder Cloudflare Routing) | 0-1 EUR/Monat | 15-30 Min |
| 3 | Vercel Account + Team | 0-20 USD/Monat | 5 Min |
| 4 | GitHub (bestehendes Konto nutzen) | 0 EUR | 0 Min |
| 5 | Neon DB (via Vercel Marketplace) | 0 EUR (Free Tier) | 2 Min |
| 6 | Resend (via Vercel Marketplace) | 0 EUR (Free Tier) | 5 Min |
| 7 | Stripe (spaeter) | 0 EUR + 1.4%/Tx | 10 Min + Verifizierung |
| **Gesamt** | | **~7 EUR/Monat** | **~45 Min** |

---

## Checkliste

- [ ] Cloudflare Account erstellt
- [ ] tobiashintzsche.de Domain gekauft
- [ ] Email eingerichtet (mail@tobiashintzsche.de funktioniert)
- [ ] Senden als mail@tobiashintzsche.de funktioniert
- [ ] Vercel Account erstellt (GitHub Login)
- [ ] Vercel Team erstellt
- [ ] GitHub Repo fuer Projekt bereit
- [ ] Neon DB provisioniert (via Vercel)
- [ ] Resend provisioniert (via Vercel)
- [ ] Alle Env-Vars lokal gezogen (`vercel env pull`)
- [ ] Erste Test-Email ueber Resend versendet

---

## Nach dieser Anleitung

Wenn alles eingerichtet ist, gehst du zur `projekt-setup-anleitung.md` und fuehrst das technische Projekt-Setup aus:
1. `pnpm create payload-app`
2. `vercel link`
3. shadcn + Tailwind
4. CLAUDE.md reinkopieren
5. Erster Deploy
