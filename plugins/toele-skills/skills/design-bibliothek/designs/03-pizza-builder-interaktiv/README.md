# 03 · Pizza Builder interaktiv

**Typ:** Web-App / Shop-Konfigurator · **Quelle:** @online.by.annie ("next level web design")
**Stimmung:** verspielt, taktil, fotorealistisch, Top-Down · **Gut für:** Produkt-Konfiguratoren, Bestell-Apps (Pizza, Bowls, Burger, Salate, Müsli), Geschenkboxen, Custom-Merch

![Schritt](screenshots/schritt-4.jpg)

## Kernidee
Die ganze Seite ist eine **Arbeitsfläche von oben** (Edelstahl-Theke mit Mehlstaub). Mittig steht ein Pizzakarton. Zuerst ist er zu und trägt ein handgezeichnetes Logo, ein Klick auf „Start your order“ öffnet ihn. Links liegen Zutaten in kleinen Schälchen, die man per **Drag & Drop** auf die Pizza zieht; sie landen fotorealistisch darauf. Rechts wächst ein **Kassenbon** live mit (Positionen, Lieferung, Total, Barcode). Nach der Bestellung erscheint ein Timer und der Karton schließt sich wieder.

## Farben
| Rolle | Hex | Verwendung |
|---|---|---|
| Edelstahl | `#A7ADB0` | Hintergrund (mit Textur) |
| Tomaten-Rot (Marke) | `#C8102E` | Logo, „Place order“-Button, Illustrationen |
| Bon-Papier | `#FAFAF7` | Warenkorb-Karte |
| Karton | `#D9B98A` | Pizzakarton |
| Tinte | `#1A1A1A` | Text |
| Basilikum-Grün | `#3E8E41` | Häkchen und aktive Zustände |

## Typografie
- **Logo / Headlines:** dicke, handgezeichnet wirkende Display-Schrift, z. B. *Lilita One*, *Titan One* oder *Bagel Fat One*, in Rot.
- **Bon:** Monospace wie *Space Mono* oder *JetBrains Mono* für den echten Kassenzettel-Look.
- **UI-Labels:** *Inter* 12–13 px („Mozzarella + $2.00“).

## Layout
- Kein klassisches Scroll-Layout, alles passt auf einen Bildschirm (100vh, App-Feeling).
- Links: Überschrift „Make it yours.“ + 2×4-Raster mit Zutaten-Kacheln (Foto der Schale, Name, Preis, Häkchen-Badge wenn gewählt).
- Mitte: Produkt (Karton/Pizza) groß, darunter eine kleine Statuszeile („3 toppings · Bake it“).
- Rechts: schwebende Bon-Karte mit Logo, Positionen, Optionen (Delivery/Pickup), Total, roter Button, Barcode.

## Komponenten
- Zutaten-Kachel (Foto + Label + Preis + Check-Badge)
- Drag & Drop auf ein Ziel mit Snap
- Live-Kassenbon (Monospace, gestrichelte Trenner, Barcode)
- Zustandswechsel: Karton zu → offen → Pizza → gebacken → Timer

## Animation & Interaktion
- Toppings „fallen“ mit leichtem Bounce und zufälliger Rotation auf die Pizza.
- Eigener Cursor: Hand im Ofenhandschuh beim Ziehen.
- Karton-Deckel klappt per 3D-Flip (rotateX).
- „Bake“: Pizza wechselt per Crossfade von roh zu gebacken, dazu läuft ein runder Eieruhr-Timer.
- Bon-Zeilen gleiten von oben rein, das Total zählt hoch.

## Umsetzung (Tech-Tipps)
- React + Framer Motion (`drag`, `dragConstraints`, `onDragEnd` mit Hit-Test), Zustand mit Zustand/useReducer.
- Toppings als freigestellte PNGs; auf der Pizza mehrere Instanzen mit zufälliger Position und Rotation in einem Kreis platzieren.
- Hintergrund: hochauflösendes Edelstahlfoto mit `background-size: cover`.

## Prompt-Baustein
> Interaktiver Produkt-Konfigurator im Stil „Pizza Builder“: Top-Down-Fotolook auf Edelstahl-Theke, Produkt mittig, links Zutaten-Kacheln zum Drag & Drop, rechts ein live mitwachsender Kassenbon in Monospace mit Barcode, rote handgezeichnete Marke, verspielte Microanimationen (Bounce, 3D-Deckel, Timer).
