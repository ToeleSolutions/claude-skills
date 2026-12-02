---
name: design-bibliothek
description: Persönliche Design-Bibliothek mit Vorbildern für Websites, Web-Apps, Dashboards und Videos (Farben, Schriften, Layouts, Animationen, fertige CSS-Tokens). Nutze diesen Skill immer, wenn eine Website, Landingpage, Web-App, ein Dashboard, ein UI oder ein Video gestaltet oder gebaut werden soll, wenn nach einem Stil, Design-Vorbild oder einer Design-Idee gefragt wird, oder wenn auf "Design 01", "Design 02" usw. bzw. einen Design-Namen aus der Bibliothek verwiesen wird.
---

# Design-Bibliothek

Sammlung von Design-Vorbildern, analysiert aus Referenz-Videos. Jedes Design hat einen eigenen Ordner unter `designs/` mit:

- `README.md`: Stil, Farben, Typografie, Layout, Komponenten, Animationen, Umsetzungstipps
- `tokens.css`: CSS-Variablen zum direkten Einsetzen (bei Video-Stilen nicht vorhanden)
- `screenshots/`: Standbilder aus dem Originalvideo (bei Bedarf mit dem Read-Tool ansehen)

Originalvideos liegen in `quellvideos/`.

## Übersicht

| Nr | Name | Typ | Stimmung | Gut für |
|----|------|-----|----------|---------|
| 01 | [Burger Bold Food](designs/01-burger-bold-food/README.md) | Website | laut, appetitlich, American Diner | Restaurants, Food-Brands, Lieferdienste |
| 02 | [Energy Drink 3D](designs/02-energy-drink-3d/README.md) | Website | dunkel, neon-violett, Premium-Produkt | Getränke, Produkt-Launches, Tech-Gadgets |
| 03 | [Pizza Builder interaktiv](designs/03-pizza-builder-interaktiv/README.md) | Web-App / Shop | verspielt, taktil, Top-Down | Konfiguratoren, Bestell-Apps, Bowls/Burger/Salat-Builder |
| 04 | [Editorial Coffee](designs/04-editorial-coffee/README.md) | Website | edel, warm, Magazin-Look | Café, Kosmetik, Mode, Boutique-Brands |
| 05 | [Dark Wood Dashboard](designs/05-dark-wood-dashboard/README.md) | Web-App | dunkel, Glas + Holz, orange Akzente | Admin-Panels, Shop-Backends, CRMs |
| 06 | [Midnight SaaS Analytics](designs/06-midnight-saas-analytics/README.md) | Web-App | Nachtblau, Glow, datenstark | SaaS-Dashboards, Marketing-Analytics, Funnels |
| 07 | [Animation Styles für Videos](designs/07-animation-styles-video/README.md) | Video | Stil-Katalog | KI-Videos, Reels, Erklärvideos, Thumbnails |

## So benutzt du die Bibliothek

1. Passt die Anfrage zu einem Design (oder nennt der User eines), lies dessen `README.md` und schau dir 1–2 Screenshots an.
2. Übernimm Palette, Typografie und Bewegungsprinzipien. `tokens.css` kann 1:1 in neue Projekte kopiert werden.
3. Ohne Vorgabe: schlage 2–3 passende Designs aus der Tabelle vor (nach "Gut für"), kurz begründet.
4. Kombinieren ist erlaubt, z. B. "Layout von 04 + Farben von 02". Dann ausdrücklich sagen, was woher kommt.
5. Die Designs sind **Inspiration**, keine Kopiervorlage: keine fremden Markennamen, Logos oder Produktfotos übernehmen. Eigene Inhalte und Bilder verwenden bzw. Platzhalter setzen.

## Neues Design hinzufügen

1. Ordner `designs/NN-kurzname/` mit `README.md`, `tokens.css`, `screenshots/` anlegen (Vorlage: `designs/_VORLAGE.md`).
2. Frames aus Videos: `ffmpeg -ss <sek> -i video.mp4 -frames:v 1 screenshots/name.jpg`
3. Zeile in der Übersichtstabelle oben ergänzen.
