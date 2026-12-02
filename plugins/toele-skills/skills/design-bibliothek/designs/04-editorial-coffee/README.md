# 04 · Editorial Coffee

**Typ:** Website (Brand / Shop) · **Quelle:** @enkywebstudio
**Stimmung:** edel, warm, ruhig, Magazin-Look, sinnlich · **Gut für:** Cafés, Röstereien, Kosmetik, Parfum, Mode, Schmuck, Boutique-Hotels, Bäckereien

![Hero](screenshots/szene-0.5.jpg)

## Kernidee
Klassisches **Editorial-Layout**: cremefarbener Hintergrund, große kontrastreiche Serifen-Headline links, rechts ein schwebendes, fotorealistisches Produkt (Kaffeebohne in einer Messing-Presse, Espresso-Strahl, Pour-over). Beim Scrollen fließt Flüssigkeit von Sektion zu Sektion und verbindet die nummerierten Schritte („1. Wake the beans → 2. Let it bloom → 3. …“). Zum Schluss schweben Sticker-Etiketten um eine Latte-Tasse („ORIGIN“, „ROAST“, „FLAVOR“).

## Farben
| Rolle | Hex | Verwendung |
|---|---|---|
| Creme | `#F2EBDD` | Hintergrund |
| Latte | `#E6D3B8` | Flächen, Verläufe |
| Espresso | `#2B1D14` | Headlines, Buttons |
| Karamell | `#C8883E` | Flüssigkeits-Akzente, Highlights |
| Messing | `#B58A3C` | Linien, Icons, Hover |
| Terrakotta | `#B5654A` | Keramik-Akzent |

## Typografie
- **Headlines:** Didone/High-Contrast-Serif, VERSAL, eng gesetzt, 3 Zeilen, z. B. *Playfair Display*, *Bodoni Moda* oder *DM Serif Display*.
- **Overline:** kleine gesperrte Versalien, Sans, 11–12 px („SPECIALTY COFFEE“, „SIP THE UNEXPECTED“).
- **Nav / Body:** *Jost* oder *Inter*, klein und luftig.
- Logo als Text mit Schrägstrich: „POUR / PLAY“.

## Layout
- Feine Top-Bar (Info-Zeile) + Navbar: Logo links, Links mittig rechts, Icons (Suche, Konto, Warenkorb).
- Hero 50/50: Text links (Overline, Headline, kleiner Outline-Button „Find your cup“), Produkt rechts, angeschnitten.
- Linker Rand: vertikale Mini-Leiste mit Sektionsnummer („01“) und Strich als Fortschritt.
- Unten mittig: Slider-Punkte. Rechts unten: runder Chat-Button.
- Viel Weißraum, max. 2 Elemente pro Bildschirm.

## Komponenten
- Schwebendes Produkt mit weichem Bodenschatten
- Nummerierte Schritt-Sektionen (große Ziffer + „Let it bloom“)
- Pill-Buttons: dunkel gefüllt (Espresso) oder Outline
- Sticker-Tags: weiße Rechtecke, leicht gedreht, mit Schatten
- Fließende Flüssigkeits-Bänder als Sektions-Verbinder

## Animation & Interaktion
- Scroll-gekoppelte Videosequenz: Flüssigkeit fließt (Bildsequenz oder Video, scroll-scrubbed).
- Headlines: Zeile für Zeile Masken-Reveal (clip-path von unten).
- Sticker schweben in Endlosschleife leicht (y ±6 px, Rotation ±2°).
- Langsame, elegante Easings (0.8–1.2 s, `power3.out`).

## Umsetzung (Tech-Tipps)
- GSAP ScrollTrigger + Canvas-Bildsequenz oder `<video>` mit `currentTime` an den Scroll gebunden.
- Bilder per KI: „hyperreal product shot, cream background, floating coffee bean in brass press, soft studio light“.
- Lenis für weiches Scrollen.

## Prompt-Baustein
> Edle Brand-Website im Stil „Editorial Coffee“: cremefarbener Hintergrund, große Didone-Versal-Headline links (Playfair Display), schwebendes fotorealistisches Produkt rechts, nummerierte Scroll-Story mit fließender Flüssigkeit als Übergang, kleine gesperrte Overlines, Pill-Buttons in Espresso-Braun, schwebende Sticker-Tags, viel Weißraum, langsame Easings.
