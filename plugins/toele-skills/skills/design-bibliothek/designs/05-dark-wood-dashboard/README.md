# 05 · Dark Wood Dashboard

**Typ:** Web-App (Admin-Dashboard) · **Quelle:** @code.xr ("Dashboard V32")
**Stimmung:** dunkel, edel, haptisch, Glas + Holz, orange Glut · **Gut für:** Shop-Backends, Inventar, CRM, Admin-Panels, interne Tools

![Ansicht](screenshots/ansicht-3.jpg)

## Kernidee
Ein dunkles Glas-Dashboard mit einem unerwarteten Detail: Die **Sidebar ist eine Holzleiste** (Walnuss-Textur), auf der die Menüpunkte als dunkle, eingelassene Glas-Buttons sitzen. Unten in der Sidebar sitzt eine **Digitaluhr** (z. B. „17:23“) wie ein Gerätedisplay. Rechts liegen Glas-Karten mit KPIs, orangefarbene Balkendiagramme und eine Halbkreis-Gauge.

## Farben
| Rolle | Hex | Verwendung |
|---|---|---|
| Hintergrund | `#0B0B0D` | App-Hintergrund |
| Karte | `#16171B` | Glas-Karten (mit 60–80 % Deckkraft) |
| Rand | `rgba(255,255,255,.08)` | 1-px-Kartenrand |
| Orange (Akzent) | `#F97316` | Balken, aktive Punkte, Avatar, Gauge |
| Bernstein | `#F59E0B` | Verlaufs-Ende der Balken |
| Smaragd | `#34D399` | positive Veränderung (+12 %) |
| Walnuss | `#5A3A22` | Sidebar-Holz (Textur) |
| Text | `#FFFFFF` / `rgba(255,255,255,.6)` | primär / sekundär |

## Typografie
- **UI:** *Inter* oder *Geist*; Kennzahlen 24–28 px bold, Labels 12–13 px mit 60 % Weiß.
- **Uhr:** Digital-/LED-Schrift, z. B. *Orbitron* oder *Share Tech Mono*, in Orange/Bernstein.
- **Überschrift:** „Hi, Mira! Welcome back.“, freundlich und persönlich.

## Layout
- Sidebar links (~220 px): Logo-Kachel oben (orange), Badge, Menügruppen als eingelassene Buttons mit Akkordeon-Unterpunkten, Uhr, „Help Desk“.
- Topbar: Begrüßung + Untertitel links, Suchfeld mittig, runde Icon-Buttons + Avatar rechts.
- Content: Reihe mit 4 KPI-Karten → 2/3 Performance-Chart + 1/3 Gauge → Tabellen (Sales by Country, Top Pages).

## Komponenten
- Glas-Karte (`backdrop-blur`, 1-px-Rand, rounded-2xl)
- KPI-Karte: Titel, große Zahl, Trend mit Pfeil (smaragdgrün), Icon mit Verlauf
- Orangefarbenes Balkendiagramm + Liniendiagramm überlagert
- Halbkreis-Gauge aus Segmenten (Prozentwert mittig)
- Akkordeon-Navigation, Kategorie-Grid mit Produkt-Kacheln
- Skeleton-Loader (Shimmer) beim Seitenwechsel

## Animation & Interaktion
- Karten heben sich beim Hover (`whileHover={{ y: -5 }}`).
- Seitenwechsel: Skeleton-Shimmer, danach Content-Fade.
- Balken wachsen gestaffelt von unten (stagger 40 ms).
- Akkordeon klappt mit Höhen-Animation auf.

## Umsetzung (Tech-Tipps)
- React + Tailwind + Framer Motion + lucide-react (so im Video gezeigt). Charts: Recharts.
- Utility: `.glass-card { background: rgba(22,23,27,.7); backdrop-filter: blur(16px); border: 1px solid rgba(255,255,255,.08); }`
- Holz: kachelbare Textur + innerer Schatten; Buttons darauf: `box-shadow: inset 0 2px 4px rgba(0,0,0,.6)`.

## Prompt-Baustein
> Admin-Dashboard im Stil „Dark Wood“: fast schwarzer Hintergrund, Glas-Karten mit 1-px-Rand und Blur, orange/bernsteinfarbene Akzente und Balkencharts, Halbkreis-Gauge, Sidebar aus Walnussholz-Textur mit eingelassenen dunklen Buttons und einer orangen Digitaluhr, React + Tailwind + Framer Motion (Hover-Lift, Skeleton-Shimmer).
