# Küchenhelfer

Eiweißreiche Rezepte, die richtig satt machen. Eine Webseite ohne Server, ohne Cookies und ohne Tracking. Alles läuft im Browser.

## Funktionen

- **75 Rezepte** für Frühstück, Hauptgericht und Snack (44 vegetarisch, davon 21 vegan), inklusive schneller Gerichte und Meal-Prep, jedes mit mindestens 30 g Eiweiß, mit Nährwerten, Zutaten, Schritten und eigener Zeichnung
- **Kühlschrank-Check:** eintragen, was da ist, und passende Rezepte mit möglicher Portionenzahl bekommen
- **Wochenplan:** Lieblingszutaten wählen, erlaubte Extras festlegen, mit Meal-Prep-Option
- **Einkaufsliste** mit geschätzten Preisen, Kühlschrank-Abzug und Abhaken
- **Tagesplaner** mit Protein- und Kalorienziel und **Ziel-Rechner**
- **Favoriten und Sterne:** Lieblinge stehen oben, Rezepte mit 1 Stern kommen nicht mehr in den Wochenplan

Alle Eingaben werden im Local Storage des Browsers gespeichert.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | die komplette Seite |
| `impressum.html` | Impressum |
| `datenschutz.html` | Datenschutzerklärung |
| `README.md` | diese Beschreibung |

## Auf GitHub Pages veröffentlichen

1. Auf [github.com](https://github.com) anmelden und oben rechts **New repository** wählen.
2. Einen Namen vergeben, zum Beispiel `kuechenhelfer`, auf **Public** stellen und **Create repository** klicken.
3. Auf der leeren Repository-Seite **uploading an existing file** wählen, die vier Dateien hineinziehen und mit **Commit changes** bestätigen.
4. Im Repository auf **Settings** gehen, links **Pages** wählen.
5. Unter **Build and deployment** bei **Source** die Option **Deploy from a branch** wählen, als Branch **main** und als Ordner **/ (root)**, dann **Save**.
6. Nach ein bis zwei Minuten steht oben die Adresse, zum Beispiel `https://deinname.github.io/kuechenhelfer/`.

Änderungen später: Datei im Repository öffnen, auf den Stift klicken, bearbeiten und **Commit changes** drücken. Die Seite aktualisiert sich nach kurzer Zeit.

## Eigene Domain (optional)

1. Domain bei einem Anbieter kaufen, zum Beispiel `kuechenhelfer.de`.
2. In GitHub unter **Settings → Pages → Custom domain** die Domain eintragen und speichern.
3. Beim Domain-Anbieter die DNS-Einträge setzen, die GitHub in seiner Anleitung nennt (Suchbegriff: „GitHub Pages custom domain“).
4. Sobald es funktioniert, in GitHub **Enforce HTTPS** anhaken.

## Hinweise

- Nährwerte sind Richtwerte aus üblichen Nährwerttabellen, Preise grobe Schätzungen für Discounter-Packungen.
- Die Synchronisierung zwischen Geräten funktioniert nur in der Version, die über Claude geöffnet wird. Auf GitHub Pages bleiben die Daten im jeweiligen Browser.
- Impressum und Datenschutzerklärung sind Vorlagen und keine Rechtsberatung. Vor dem Veröffentlichen selbst prüfen.
