# Bothy & Björk — Webseite (GitHub Pages)

Datengetriebene statische Seite für **bothyandbjork.com**. Kein Build, kein Framework,
keine Tracker, keine externen Schriften. `index.html` liest `content.json` und rendert
daraus Kacheln und Subpages (Hash-Routen wie `#akte-02-hamburger-akte`).

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Design + Renderer. Für neue Inhalte **nicht** anfassen. |
| `content.json` | **Alle Inhalte**: Beiträge (`posts`), Produkte (`products`), Texte der Bereiche, Impressum, Datenschutz. |
| `assets/` | Bilder (Kollagen) als JPG-Dateien. |
| `CNAME` | Custom Domain `bothyandbjork.com` für GitHub Pages. |
| `.nojekyll` | Verhindert Jekyll-Verarbeitung auf GitHub Pages. |
| `404.html`, `robots.txt`, `sitemap.xml` | Fehlerseite und SEO-Basis. |

## Neuen Beitrag einpflegen (Akte)

1. Kollage als JPG nach `assets/` legen, z. B. `assets/kollage-akte-03.jpg`
   (quadratisch oder 4:3, möglichst unter ~800 KB).
2. In `content.json` in `posts[]` **oben** einen neuen Eintrag einfügen
   (Reihenfolge = Anzeigereihenfolge, neueste zuerst):

```json
{
  "slug": "akte-03-kurztitel",
  "category": "akten",
  "kicker": "akte 03 / veröffentlicht",
  "date": "2026-12-20",
  "title": "titel in kleinschreibung",
  "seoTitle": "Ausführlicher Titel mit Keywords für Google und die Beitragsseite",
  "teaser": "ein bis zwei sätze für die kachel.",
  "image": "assets/kollage-akte-03.jpg",
  "imageAlt": "Beschreibung der Kollage mit Keywords",
  "caption": "kollage …",
  "body": [
    "erster absatz …",
    "zweiter absatz …"
  ],
  "source": "Quelle, Datum, ggf. URL",
  "credits": "Kollage selbst erstellt.",
  "hashtags": ["#Provenienz", "#UnderstatementLuxury", "#BothyAndBjork"]
}
```

3. Optional: neue URL in `sitemap.xml` ergänzen.
4. Commit + Push. GitHub Pages veröffentlicht automatisch (ca. 1 Minute).
   Kachel auf Startseite und `#akten`, Subpage `#akte-03-kurztitel`,
   Vor-/Zurück-Navigation, SEO-Titel und strukturierte Daten entstehen automatisch.

Wichtig: gültiges JSON (Kommas zwischen Einträgen, Anführungszeichen im Text als `\"`
oder deutsche „…“ verwenden). `slug` nur Kleinbuchstaben, Zahlen und Bindestriche,
eindeutig, danach nicht mehr ändern (Links/Pinterest zeigen darauf).

## Neues Produkt einpflegen (Objekte)

Gleiches Schema, aber in `products[]` und mit `"category": "objekte"`, dazu optional
`price` und `status`:

```json
{
  "slug": "objekt-01-tolomeo",
  "category": "objekte",
  "kicker": "objekt 01 / verfügbar",
  "date": "2026-12-20",
  "title": "artemide tolomeo, tischleuchte",
  "seoTitle": "Artemide Tolomeo Tischleuchte — kuratiertes Sammlerstück mit Historie",
  "teaser": "kurzer teaser für die kachel.",
  "image": "assets/objekt-01-tolomeo.jpg",
  "imageAlt": "Artemide Tolomeo Tischleuchte, kuratiertes Sammlerstück",
  "caption": "tolomeo / zustand sehr gut",
  "price": "145 €",
  "status": "verfügbar",
  "body": ["geschichte des stücks …", "zustand, echtheit, lieferumfang …"],
  "source": "",
  "credits": "Foto selbst erstellt.",
  "hashtags": ["#Designklassiker", "#BothyAndBjork"]
}
```

Sobald das erste Produkt eingetragen ist, verschwindet der Leerzustand automatisch.
Verkauft: `status` auf `"verkauft"` setzen (bleibt als Referenz sichtbar) oder
Eintrag löschen. **Vor dem ersten Verkauf** an Gewerbe, Widerrufsbelehrung/AGB und
Steuern denken — die Seite hat dafür noch keine Kaufabwicklung, Kontakt läuft über
`hej@bothyandbjork.com`.

## Texte ändern

- Startseite/Manifest: `content.json` → `site`
- Bereiche Objekte/Bothy inkl. Leerzustände: `content.json` → `pages.objekte` / `pages.bothy`
- Impressum/Datenschutz: `content.json` → `pages.impressum` / `pages.datenschutz`

## Lokal testen

```sh
cd bothy-github
python3 -m http.server 8000
# http://localhost:8000 öffnen (content.json braucht einen Server, file:// geht nicht)
python3 -m json.tool content.json > /dev/null && echo "JSON ok"
```

## GitHub Pages einrichten (einmalig)

1. Neues **öffentliches** Repository auf GitHub anlegen, z. B. `bothyandbjork`.
2. Inhalt dieses Ordners ins Repo-Root pushen (inkl. `CNAME` und `.nojekyll`).
3. Repo → **Settings → Pages**: Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
4. Unter **Custom domain** `bothyandbjork.com` eintragen (steht schon in `CNAME`).
5. DNS bei Spaceship umstellen (siehe unten), danach **Enforce HTTPS** aktivieren,
   sobald das Zertifikat bereit ist (kann einige Minuten bis Stunden dauern).

## DNS-Umstellung bei Spaceship (Domain bothyandbjork.com)

Nur die Web-Einträge ändern. **Zoho-Mail-Einträge (MX, SPF-TXT, DKIM-TXT
`zmail._domainkey`, Zoho-Verifizierungs-TXT) unverändert lassen**, sonst kommt keine
Mail mehr an `hej@bothyandbjork.com` an.

Entfernen/ersetzen (aktuell Netlify):

- `A @ 75.2.60.5` → ersetzen durch die vier GitHub-A-Records unten
- `CNAME www bothyandbjork.netlify.app` → ersetzen durch `CNAME www <github-username>.github.io`

Neu setzen:

| Typ | Name | Wert |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | `<github-username>.github.io` |

AAAA ist optional (IPv6), aber empfohlen. Keine weiteren A/AAAA/CNAME-Einträge für
`@` oder `www`, sonst kann GitHub kein HTTPS-Zertifikat ausstellen.
TTL niedrig lassen (z. B. 30–60 Minuten), Propagation kann bis zu 24 Stunden dauern,
meist deutlich schneller. Reihenfolge: erst Repo + Pages aktivieren, dann DNS
umstellen, dann HTTPS erzwingen. Netlify-Projekt erst löschen, wenn die Domain
nachweislich auf GitHub Pages zeigt und HTTPS läuft.

## Hinweise

- Hash-Routen (`#akte-…`) sind für Suchmaschinen schwächer als echte Unterseiten,
  dafür braucht es keinerlei Build. Titel/Description/OG werden per Route gesetzt,
  strukturierte Daten (Blog/BlogPosting) erzeugt die Seite aus `content.json`.
- Bilder: nur eigene Kollagen/Fotos oder Pressebilder mit Credits im Feld `credits`.
- Keine Cookies, kein Tracking, keine externen Requests außer der eigenen Domain.
