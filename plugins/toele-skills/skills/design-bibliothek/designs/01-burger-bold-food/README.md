# 01 · Burger Bold Food

**Typ:** Website (Restaurant / Food-Brand) · **Quelle:** @w.wearebrand ("Websites in 2026")
**Stimmung:** laut, appetitlich, American Diner, selbstbewusst · **Gut für:** Burger-Läden, Streetfood, Lieferdienste, Food-Trucks, Snack-Marken

![Übersicht](screenshots/uebersicht.jpg)

## Kernidee
Das Essen ist der Held. Riesige, freigestellte Food-Fotos auf dunklem bzw. Edelstahl-Hintergrund. Darüber eine helle, cremefarbene Navigationsleiste und knallige orange Buttons. Beim Scrollen wechselt jede Sektion zu einem neuen „Hero-Produkt“ (Burger → Combo-Box → Verpackung → Menükarte).

## Farben
| Rolle | Hex | Verwendung |
|---|---|---|
| Creme (Nav, Flächen) | `#F3E6CC` | Header-Leiste, Menü-Hintergrund |
| Orange (CTA) | `#F26A1B` | „Order now“-Buttons, Hover |
| Ketchup-Rot (Marke) | `#C8202F` | Logo, Badges, Sterne |
| Kohle | `#141414` | Hintergrund, Verpackung, Text |
| Edelstahl | `#8C9196` | Küchen-/Theken-Hintergründe |
| Käse-Gelb (Akzent) | `#F6B61E` | Highlights, Preise |

## Typografie
- **Headlines:** fett, kondensiert, VERSAL, z. B. *Anton*, *Bebas Neue* oder *Oswald 700*. Oft mit Stern ★ als Trenner („ALL ★ STAR“).
- **Fließtext / UI:** *Inter* oder *DM Sans*, 14–16 px.
- Menüseite: Gerichtnamen als Headline, Preise klein darunter, mit Retro-Diner-Charme.

## Layout
- Fixe, schmale Creme-Navbar: Logo links, 3–4 Links mittig, orangefarbener CTA rechts.
- Full-Bleed-Hero (100vh) mit Produktfoto mittig bis unten, Headline links oben, 2 Buttons (primär orange, sekundär creme).
- Menü-Sektion: 3-spaltiges Raster, oben Name + Preis, unten Foto (Pommes, Chicken, Shakes).
- Viel Kontrast: dunkle Foto-Sektionen wechseln mit hellen Creme-Sektionen.

## Komponenten
- Hero mit Produkt-Packshot und Schatten auf Teller oder Papier
- „Combo“-Karte: Box mit Burger, Pommes, Drink, schräg angeschnitten, Titel wie „GAME DAY COMBO“
- Marken-Packaging-Shot (schwarze Box mit rundem Logo-Siegel) als eigene Sektion
- Menü-Grid mit Kategorie-Überschriften

## Animation & Interaktion
- Scroll-Storytelling: Produkte faden, zoomen oder skalieren beim Sektionswechsel (scale 0.9 → 1, opacity 0 → 1).
- Leichtes Parallax beim Food-Foto.
- Buttons: Hover etwas dunkler und `translateY(-2px)`.

## Umsetzung (Tech-Tipps)
- Next.js/Astro + Tailwind; Scroll-Effekte mit GSAP ScrollTrigger oder Framer Motion `whileInView`.
- Fotos als freigestellte PNG/WebP mit `drop-shadow`. KI-Bilder: „studio food photography, dramatic lighting, dark background“.

## Prompt-Baustein
> Restaurant-Website im Stil „Bold Food“: cremefarbene schmale Navbar, orange CTA-Buttons, riesige freigestellte Food-Fotos auf dunklem/Edelstahl-Hintergrund, kondensierte Versal-Headlines (Anton), Scroll-Storytelling mit einem Hero-Produkt pro Sektion, Menü als 3-Spalten-Grid.
