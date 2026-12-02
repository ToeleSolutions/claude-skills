# 06 · Midnight SaaS Analytics

**Typ:** Web-App (SaaS-Dashboard) · **Quelle:** @_code_and_chill_ ("SaaS revenue analytics dashboard")
**Stimmung:** nachtblau, leuchtend, präzise, datenstark, ruhig · **Gut für:** SaaS-Produkte, Marketing-Analytics, Funnel-/Kampagnen-Tools, Finanz-Dashboards, CRM

![Campaigns](screenshots/campaigns.jpg)

## Kernidee
Ein tiefes Nachtblau mit **weichem Lichtschein** (radiale Blau-Glows). Die Karten sind kaum sichtbar abgesetzt, die Daten leuchten: mintgrüne Funnel-Balken, blaue Verlaufsbalken, eine Kohorten-Heatmap in Blauabstufungen. Die Navigation zwischen Seiten (Campaigns, Cohorts, Funnels) erfolgt über eine schmale Icon-Sidebar. Ein **gleitender „Pill“-Indikator** (GSAP, clip-path) springt weich zum aktiven Tab.

## Farben
| Rolle | Hex | Verwendung |
|---|---|---|
| Hintergrund | `#050816` | Basis |
| Navy | `#0A1A4A` | Glow-Zentrum, Flächen |
| Karte | `rgba(15,25,60,.55)` | Panels |
| Rand | `rgba(120,150,255,.12)` | Panel-Rand |
| Primär-Blau | `#3B82F6` | Buttons („+ New“), aktive Pills, Balken |
| Hellblau | `#60A5FA` | Verlaufs-Ende, Hover |
| Mint | `#34D399` | Funnel-Balken, „Live“-Badge |
| Text | `#E6ECFF` / `#8A96B8` | primär / sekundär |

## Typografie
- *Inter* oder *Geist*; Seitentitel 28 px Regular („Campaigns“), Kennzahlen 20–24 px, Labels 11–12 px in Blaugrau.
- Zahlen tabellarisch (`font-variant-numeric: tabular-nums`).

## Layout
- Schmale Icon-Sidebar links (~56 px), aktives Icon in blauer Kapsel.
- Topbar: Breadcrumb („Analytics › Funnels“), Suche mit ⌘K-Hinweis, „Live“-Badge, Theme-Toggle, Benachrichtigungen, „+ New“-Button, Avatar.
- Seitenkopf: Titel + Untertitel mit Kennzahl, Aktionen rechts (Export, Primär-Button).
- Content: links Liste gespeicherter Funnels (Mini-Sparkbars), rechts großes Funnel-Panel mit Stufen (Zahl + %), darunter Detail-Karten.

## Komponenten
- Funnel-Chart: 4–5 Säulen, die zwischen den Stufen schmaler werden, Prozent-Badges an den Übergängen, gestrichelte Muster für „letzte Periode“
- Kohorten-Heatmap (Treppenform, Blauintensität = Retention)
- Filter-Pills mit farbigen Punkten (Kanäle)
- Segment-Tabs mit gleitendem Indikator
- KPI-Zeilen mit Mini-Fortschrittsbalken

## Animation & Interaktion
- Sliding Pill: GSAP `to()` mit `power3.out` (~0.36 s), animiert `clip-path`, Vorlauf-Kante schneller als Nachlauf (elastischer Effekt).
- Seitenwechsel: Inhalt blendet aus, Glow bleibt, neuer Inhalt baut sich gestaffelt auf.
- Balken wachsen von unten, Zahlen zählen hoch.
- Hover auf einer Funnel-Stufe hebt sie mit Rahmen hervor, der Rest wird abgedunkelt.

## Umsetzung (Tech-Tipps)
- React/Next + Tailwind + GSAP; Charts selbst mit SVG/divs oder visx/Recharts.
- Hintergrund: `radial-gradient(1200px 600px at 30% 20%, #0A1A4A, transparent), radial-gradient(800px 500px at 80% 90%, #0B2A6F55, transparent), #050816`.
- Gestrichelte Balken: `repeating-linear-gradient(45deg, …)`.

## Prompt-Baustein
> SaaS-Analytics-Dashboard im Stil „Midnight“: tiefes Nachtblau mit weichen radialen Blau-Glows, dezente halbtransparente Panels, mintgrüne und blaue Verlaufs-Balken, Funnel-Chart mit Prozent-Übergängen, Kohorten-Heatmap, schmale Icon-Sidebar, Topbar mit ⌘K-Suche und Live-Badge, gleitender Tab-Indikator mit GSAP.
