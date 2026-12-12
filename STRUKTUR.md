# Struktur von milligateapp.com

Statisches HTML ohne Build-Schritt. Jede Seite ist ein Ordner mit `index.html`, die URL ist der Ordnername mit Schrägstrich am Ende. Bestehende URLs nie umbenennen. Muss eine Seite doch umziehen, braucht es einen Redirect in `vercel.json`.

## Bereiche

| Bereich | Hub-Seite | Unterseiten | Zielgruppe |
| --- | --- | --- | --- |
| Für Veranstalter | `/veranstalter/` | `/preise/`, `/scanner/`, `/partner/`, `/event-einreichen/` | Veranstalter |
| Anwendungen | `/anwendungen/` | `/maturaball/`, `/party/`, `/konzerte/`, `/vereinsfeste/`, `/einlass/` | Veranstalter |
| Ratgeber | `/ratgeber/` | `/ratgeber/<thema>/` | Veranstalter |
| Was ist los? | `/was-ist-los/` | `/<stadt>/wochenende/`, zurzeit nur `/linz/wochenende/` | Besucher |
| Für Besucher | `/besucher/` | `/warteliste/` | Besucher |
| Hilfe und Rechtliches | `/support/` | `/impressum/`, `/datenschutz/`, `/konto-loeschen/` | alle |

Die englischen Seiten unter `/en/` haben eine eigene, kleinere Navigation und werden nur bei Bedarf mitgezogen.

## Navigation und Footer

Header und Footer sind auf allen deutschen Seiten gleich und verwenden absolute Pfade (`/ratgeber/`). Ändern heißt: in einer Seite ändern und denselben Block per Suchen und Ersetzen in allen deutschen `index.html` übernehmen. Pro Seite unterscheidet sich nur der Link des Sprachumschalters `EN` (zeigt auf die englische Fassung, sonst `/en/`).

- Hauptmenü: Für Veranstalter (Aufklappmenü), Preise, Ratgeber, Für Besucher (Aufklappmenü), Hilfe. Keine weiteren Hauptpunkte. Neues kommt in ein Aufklappmenü oder auf eine Hub-Seite.
- Den aktiven Menüpunkt setzt `assets/main.js` anhand der URL. `aria-current` muss nicht von Hand gesetzt werden.
- Footer: vier Spalten (Für Veranstalter, Für Besucher, Ratgeber, Hilfe und Rechtliches). In der Spalte Ratgeber stehen höchstens vier Artikel, der Rest ist über „Alle Ratgeber“ erreichbar.
- `/event-einreichen/` und `/vorregistrierung/` sind Landingpages für Anzeigen und haben bewusst nur das Logo im Header.

## Bausteine im CSS (`assets/style.css`)

- `.crumbs`: Brotkrümel im Hero. Markup: `<nav class="crumbs" aria-label="Brotkrümelnavigation"><ol><li><a href="/">Milligate</a></li>…<li aria-current="page">Seitenname</li></ol></nav>`. Dazu passend das JSON-LD `BreadcrumbList` im `<head>` mit denselben Namen und URLs.
- `.card-grid` mit `.tile`: Karten-Raster für Hubs. Trägt beliebig viele Karten und bricht von selbst um. Karte: `<a class="tile reveal" href="…"><div class="kicker">Typ</div><h3>Titel</h3><p>Kurztext</p><span class="more">Lesen →</span></a>`.
- `.hub-group` mit `h2.hub-title`: Gruppen auf einer Hub-Seite (zum Beispiel „Nach Art des Events“).
- `.article`: Fließtext für Ratgeber-Artikel. `.event-card` für einzelne Termine auf den Wochenend-Seiten.
- `.also`: Querverweise zwischen Anwendungsseiten („Milligate auch für:“).

## Neue Ratgeber-Seite

1. Ordner `ratgeber/<thema>/` anlegen und `ratgeber/event-bewerben/index.html` als Vorlage kopieren.
2. Im `<head>` anpassen: `title`, `description`, `canonical`, `og:*`, `twitter:*`, JSON-LD `Article` (Titel, Datum), `BreadcrumbList` (Milligate › Ratgeber › Thema), bei Fragen-Abschnitt `FAQPage`.
3. Im Hero die Brotkrümel anpassen. Inhalt in `<div class="wrap article">`.
4. Auf `/ratgeber/` eine `.tile` ins `.card-grid` einfügen und das JSON-LD `ItemList` dort um den Eintrag ergänzen.
5. Optional im Footer in der Spalte Ratgeber verlinken (höchstens vier).
6. `sitemap.xml`: neuen `<url>`-Eintrag mit `lastmod` anlegen, bei `/ratgeber/` `lastmod` aktualisieren.

## Neue Stadt bei „Was ist los?“

1. Ordner `<stadt>/wochenende/` anlegen (kleingeschrieben, ohne Umlaute, zum Beispiel `wels/wochenende/`) und `linz/wochenende/index.html` als Vorlage kopieren.
2. Texte, Termine, JSON-LD `ItemList` mit den Events und `BreadcrumbList` (Milligate › Was ist los? › Stadt am Wochenende) anpassen.
3. Auf `/was-ist-los/` eine `.tile` für die Stadt einfügen und das JSON-LD `ItemList` ergänzen.
4. Ab der zweiten Stadt im Menü „Für Besucher“ und im Footer statt einzelner Städte nur „Was ist los?“ verlinken, damit beides schlank bleibt.
5. `sitemap.xml`: Eintrag mit `<changefreq>weekly</changefreq>` anlegen.
6. Wöchentliches Update: nur Hero, Termine, JSON-LD und `lastmod` in der Sitemap ändern, die URL bleibt gleich.

## Neue Anwendungsseite

1. Ordner im Stamm anlegen (zum Beispiel `/firmenfeier/`) und `konzerte/index.html` als Vorlage kopieren.
2. `<head>`, Hero, FAQ (Text und JSON-LD `FAQPage`) und `BreadcrumbList` (Milligate › Anwendungen › Name) anpassen.
3. Auf `/anwendungen/` eine `.tile` in die passende Gruppe einfügen und das JSON-LD `ItemList` ergänzen.
4. Im Menü „Für Veranstalter“ unter „Für dein Event“ eintragen, solange dort höchstens sechs Einträge stehen. Sonst reicht „Alle Anwendungen“.
5. In der `.also`-Zeile der anderen Anwendungsseiten verlinken.
6. `sitemap.xml` ergänzen.

## Vor dem Merge prüfen

- Lokal starten: `python -m http.server 8000` im Repo-Ordner, dann `http://localhost:8000/` öffnen.
- Auf 375 px Breite und am Desktop ansehen, Menü am Handy öffnen.
- Alle internen Links prüfen, es darf kein 404 geben.
