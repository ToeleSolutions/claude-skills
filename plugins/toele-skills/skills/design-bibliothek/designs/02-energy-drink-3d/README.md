# 02 · Energy Drink 3D

**Typ:** Website (Produkt-Launch) · **Quelle:** @w.wearebrand ("Websites in 2026")
**Stimmung:** dunkel, neon-violett, premium, energiegeladen · **Gut für:** Getränke, Supplements, Kosmetik-Produkte, Tech-Gadgets, Sneaker

![Übersicht](screenshots/uebersicht.jpg)

## Kernidee
Ein **3D-Produkt** (Dose) steht im Mittelpunkt und begleitet den User durch die Seite. Start: Karussell mit allen Geschmacksrichtungen, die Dosen leicht schräg im Raum. Beim Scrollen bleibt eine Dose groß im Bild und dreht sich, links erscheinen Feature-Texte („MOINS DE SUCRE“, „STEVIA“). Riesige Outline-Headlines im Hintergrund („ZERO BULLSHIT“).

## Farben
| Rolle | Hex | Verwendung |
|---|---|---|
| Tiefschwarz | `#050507` | Grundhintergrund |
| Elektro-Violett | `#5B3FD0` | Feature-Sektionen, Verlauf |
| Indigo tief | `#1E1450` | Verlaufs-Ende, Schatten |
| Lavendel-Glow | `#A08CFF` | Lichtkanten, Hover |
| Weiß | `#FFFFFF` | Text, Labels |
| Flavor-Akzente | `#E5322D` `#2BB673` `#2F6BFF` `#C23BD4` | je Sorte eine Farbe |

## Typografie
- **Headlines:** extrabold, kursiv/kondensiert, VERSAL, z. B. *Archivo Black*, *Unbounded 900* oder *Anton Italic*. Riesige Hintergrundwörter als Outline (`-webkit-text-stroke`).
- **Labels:** kleine Versal-Tags in weißer Box (z. B. „NOUVEAU“).
- **Body:** *Inter* 14–15 px, weiß mit 80 % Deckkraft.

## Layout
- Minimal-Header: Logo mittig, „Menü“ und Button rechts, transparent.
- Hero: Produkt-Karussell, Dosen gefächert und perspektivisch, die mittlere vorne. Pfeile links und rechts.
- Feature-Sektion (sticky): links Text (Tag + Headline + 2 Zeilen), mittig die große Dose, rechts eine vertikale Icon-Leiste (4 runde Icons als Fortschritt).
- Abschluss: alle Sorten in einer Reihe, „Shop“-CTA.

## Komponenten
- 3D-Dosen-Karussell
- Sticky-Scroll-Feature mit wechselnden Texten
- Vertikaler Icon-Stepper (aktiv = weiß gefüllt)
- Riesige Outline-Typo hinter dem Produkt

## Animation & Interaktion
- Dose dreht sich scroll-gekoppelt (rotateY) und zoomt.
- Hintergrund-Verlauf wechselt von Schwarz zu Violett, wenn die Feature-Sektion beginnt.
- Text-Wechsel: alter Text nach oben raus, neuer von unten rein (y: 20 → 0, opacity).
- Karussell mit Federung (spring).

## Umsetzung (Tech-Tipps)
- Three.js / React Three Fiber mit GLB-Dosenmodell, oder eine Bildsequenz (Canvas, 60–120 Frames) für die Rotation.
- GSAP ScrollTrigger mit `pin: true` für die Sticky-Sektion.
- Radialer Verlauf: `radial-gradient(circle at 50% 60%, #5B3FD0, #1E1450 60%, #050507)`.

## Prompt-Baustein
> Produkt-Launch-Seite im Stil „Energy Drink 3D“: schwarzer Hintergrund, Elektro-Violett-Verläufe, 3D-Produkt im Zentrum, das sich beim Scrollen dreht (sticky), Feature-Texte links, vertikaler Icon-Stepper rechts, riesige kursive Versal-Headlines, Karussell aller Varianten im Hero.
