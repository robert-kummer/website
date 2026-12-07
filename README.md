# robert-kummer.de

Quellcode der Website von Robert Kummer IT.

## Aufbau

```
src/layout.html                Rahmen jeder Seite: Kopf, Navigation, Fußzeile mit h-card
src/pages/                     Seiten: index.html (Startseite), now.md, uses.md, impressum.md, datenschutz.md, 404.html
src/pages/index.md             Markdown-Fassung der Startseite
src/data/site.json             Alle Fakten an einer Stelle: Kontakt, Angebot, Preise, FAQ
src/assets/                    CSS, JavaScript, Schriften (Geist, selbst gehostet), Bilder
src/static/                    Dateien für das Wurzelverzeichnis: Favicons, vCard, .htaccess
build.py                       Baut alles nach dist/ (nur Python-Standardbibliothek)
tools/og-image.*               Vorlage und Skript für das Share-Bild (og:image)
.github/workflows/pages.yml    Live-Seite auf GitHub Pages (robert-kummer.de) bei jedem Push auf main
.github/workflows/deploy.yml   zusätzlich: Deployment zu Mittwald bei jedem Release
```

Kontaktdaten, Preise und FAQ stehen nur in `src/data/site.json`. Seite, Markdown, JSON-LD, `llms.txt` und die WebMCP-Werkzeuge lesen alle daraus.

## Lokal bauen

Python 3.9 oder neuer, keine weiteren Abhängigkeiten.

```bash
python3 build.py              # baut nach dist/
python3 build.py --serve      # baut und zeigt die Seite unter http://localhost:8000
python3 build.py --pages      # wie auf GitHub Pages: ohne .htaccess, mit CNAME
python3 build.py --preview    # noindex, robots.txt sperrt alles (z. B. für eine Testumgebung)
```

Neue Seite: eine Markdown-Datei mit Front Matter (`title`, `nav_title`, `description`, `path`, `llms_section`, `priority`) in `src/pages/` legen. Sie landet automatisch in Sitemap, `llms.txt`, `llms-full.txt` und im WebMCP-Werkzeug `get_page_markdown`.

### Vorschau in sozialen Netzwerken

Jede Seite bekommt Open-Graph- und Twitter-Card-Tags (`summary_large_image`). Breite, Höhe und Typ des Bildes liest der Build aus der Datei. Standard ist `src/assets/img/og-image.jpg` (1200 × 630). Eine Seite kann im Front Matter ein eigenes Bild setzen: `image: assets/img/….jpg` (Pfad unter `src/`, JPEG oder PNG, am besten etwa 1,91:1) und `image_alt: …`. `og:title` ist der Seitentitel ohne „ – Robert Kummer IT“, abweichend geht `og_title: …`.

Das Standardbild entsteht aus `tools/og-image.html`. Nach Änderungen an Text oder Foto `tools/og-image.sh` ausführen (braucht Google Chrome) und das neue Bild einchecken. Netzwerke speichern Vorschauen lange zwischen, eine Aktualisierung erzwingt man mit dem [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) bzw. dem [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/).

## Was die Seite kann

- **Barrierefreiheit nach WCAG 2.2 AAA, soweit technisch prüfbar:** Kontrast mindestens 7:1, Klickflächen ab 44 px, sichtbarer Fokus, Skip-Link, Landmarks, `prefers-reduced-motion`, `prefers-contrast`, `forced-colors`, Abkürzungen mit Erklärung, englische Begriffe mit `lang="en"`.
- **Maschinenlesbar:** Microformats (`h-card` im Fuß jeder Seite, `h-product` für das Angebot), JSON-LD (Person, ProfessionalService, Service mit Preisen, FAQPage), vCard, `rel="me"`.
- **Für Sprachmodelle:** jede Seite auch als Markdown (`/index.md`, `/now/index.md` …, verlinkt per `<link rel="alternate" type="text/markdown">`), `Accept: text/markdown` liefert auf Apache (Mittwald) direkt Markdown, dazu `/llms.txt` und `/llms-full.txt`.
- **WebMCP:** Die Seite bietet Browser-Agenten die Werkzeuge `get_contact`, `get_workshop_offer`, `calculate_workshop_price` und `get_page_markdown` an, imperativ über `document.modelContext` und deklarativ über das Preisformular. Übersicht unter `/.well-known/webmcp`.
- **Sicherheit:** strenge Content Security Policy ohne Inline-Skripte, Trusted Types, Subresource Integrity, `/.well-known/security.txt`. Keine Cookies, kein Tracking, keine Anfragen an Dritte. Auf Apache (Mittwald) kommen per `.htaccess` HSTS, COOP/COEP/CORP, Permissions-Policy und `frame-ancestors` dazu; GitHub Pages erlaubt keine eigenen Header, dort greift nur die CSP per `<meta>`.
- **Tempo:** Lighthouse 100 als Ziel, Schriften lokal mit `font-display: swap` und angepasster Ersatzschrift, Bilder als AVIF mit `srcset` und Lazy Loading, CSS und JS mit Hash im Dateinamen und ein Jahr Cache, Speculation Rules für sofortige Seitenwechsel, View Transitions.

### WebMCP aktivieren

WebMCP läuft in Chrome derzeit hinter einem Flag oder über einen Origin Trial. Für den Trial unter https://developer.chrome.com/origintrials ein Token für `https://robert-kummer.de` holen und in `src/data/site.json` bei `site.webmcpOriginTrial` eintragen. Der Build setzt dann das passende `<meta http-equiv="origin-trial">`.

## Hosting

Die Live-Seite liegt auf **GitHub Pages** unter **https://robert-kummer.de/**. Jeder Push auf `main` baut mit `build.py --pages` und veröffentlicht sofort. Es gibt keine separate Vorschau mehr: vor dem Push lokal mit `python3 build.py --serve` prüfen.

Einmalig einzurichten:

1. **Domain verifizieren:** GitHub → (Profil-)Settings → Pages → *Add a domain* → `robert-kummer.de`, den angezeigten TXT-Eintrag `_github-pages-challenge-robert-kummer` beim DNS-Anbieter setzen. Schützt vor Domain-Übernahme.
2. **DNS:** `A`-Einträge für `robert-kummer.de` auf `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, `AAAA` auf `2606:50c0:8000::153` bis `2606:50c0:8003::153`, `www` als `CNAME` auf `robert-kummer.github.io`. Alte A/AAAA-Einträge entfernen, MX/SPF/DKIM/DMARC für die Mail unverändert lassen.
3. **Repo → Settings → Pages:** Source *GitHub Actions*, Custom domain `robert-kummer.de`, nach erfolgreichem DNS-Check *Enforce HTTPS* anhaken. `www` leitet GitHub dann selbst auf die Apex-Domain um.

Alle Links zwischen den Seiten sind relativ (`../now/`, `index.md`). Deshalb funktioniert dieselbe Ausgabe unter einem Unterpfad (`--base-path`), lokal und live, ohne dass ein Basispfad in den Links steht. Nur die 404-Seite verlinkt absolut, weil sie unter beliebigen Adressen erscheint. Absolute Adressen (canonical, JSON-LD, Markdown, `llms.txt`, Sitemap) zeigen immer auf https://robert-kummer.de/.

## Deployment zu Mittwald (Release)

Zusätzlich zu GitHub Pages lädt jeder **Release** die Seite per SFTP zu Mittwald hoch. Ausgeliefert wird robert-kummer.de von dort nur, solange die Domain per DNS auf Mittwald zeigt:

1. Änderungen auf `main` pushen.
2. Auf GitHub einen Release anlegen (Releases → Draft a new release, Tag z. B. `v1.0.0`) und veröffentlichen.
3. GitHub Actions baut die Seite aus diesem Tag und lädt `dist/` per SFTP zu Mittwald hoch.

Per Kommandozeile:

```bash
gh release create v1.0.0 --generate-notes
```

Ein Rollback ist ein erneutes Deployment eines älteren Tags: Den Workflow-Lauf des alten Releases unter Actions erneut starten („Re-run all jobs“).

> **Achtung:** Der Upload spiegelt `dist/` auf den Zielordner (`mirror --delete`). Dateien im Zielordner, die nicht in `dist/` liegen, werden gelöscht. `SFTP_PATH` muss deshalb auf den Ordner zeigen, der nur die Website enthält.

## Einstellungen auf GitHub

Unter **Settings → Secrets and variables → Actions** (oder am Environment `production`):

| Name | Art | Inhalt |
|---|---|---|
| `SFTP_HOST` | Variable | SSH/SFTP-Host aus dem Mittwald mStudio |
| `SFTP_PORT` | Variable | optional, Standard `22` |
| `SFTP_USER` | Variable | SFTP-/SSH-Benutzer aus dem mStudio |
| `SFTP_PATH` | Variable | Zielordner auf dem Server, z. B. `/html/robert-kummer.de` |
| `SFTP_KNOWN_HOSTS` | Variable | Host-Key des Servers, siehe unten |
| `SFTP_PRIVATE_KEY` | Secret | privater SSH-Schlüssel (empfohlen) |
| `SFTP_PASSWORD` | Secret | Passwort, nur falls kein Schlüssel genutzt wird |

Es reicht entweder `SFTP_PRIVATE_KEY` oder `SFTP_PASSWORD`. Ist beides gesetzt, wird der Schlüssel genommen.

**Host-Key ermitteln** (einmalig, Fingerprint mit den Angaben im mStudio abgleichen):

```bash
ssh-keyscan -p 22 <SFTP_HOST>
```

Die komplette Ausgabe als `SFTP_KNOWN_HOSTS` eintragen. Ohne passenden Host-Key bricht das Deployment ab, damit nicht versehentlich an einen fremden Server übertragen wird.

**Deploy-Schlüssel erzeugen** (ohne Passphrase, nur für GitHub Actions):

```bash
ssh-keygen -t ed25519 -N "" -C "github-actions website" -f mittwald-deploy
```

`mittwald-deploy.pub` im mStudio beim SFTP-/SSH-Benutzer hinterlegen, den Inhalt von `mittwald-deploy` als Secret `SFTP_PRIVATE_KEY` eintragen und die beiden Dateien danach lokal löschen.
