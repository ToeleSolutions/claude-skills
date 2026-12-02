# 07 · Animation Styles für Videos

**Typ:** Video (Stil-Katalog für KI-Videos und Reels) · **Quelle:** @turboclip_ai ("10 Animation styles – Claude & ChatGPT")
**Stimmung:** Katalog · **Gut für:** KI-generierte Clips, Reels/TikToks, Erklärvideos, Thumbnails, Storyboards

![Reel](screenshots/reel-layout.jpg)

## Die Stile
Im Screenshot sind die ersten 6 von 10 benannt (7–10 waren noch leer). Pro Stil ein Prompt-Baustein für Bild-/Video-KI:

| # | Stil | Look | Prompt-Baustein |
|---|---|---|---|
| 1 | **Claymation** | Knete, Fingerabdrücke, Stop-Motion-Ruckeln | `claymation style, plasticine characters, visible fingerprints, stop-motion, soft studio lighting` |
| 2 | **Anime** | Cel-Shading, große Augen, dramatische Himmel | `anime style, cel shading, vibrant colors, detailed background, cinematic lighting` |
| 3 | **Pixel Art** | 8/16-Bit, begrenzte Palette, Retro-Game | `16-bit pixel art, limited palette, retro video game, crisp pixels, no anti-aliasing` |
| 4 | **Flat Vector** | flache Flächen, keine Texturen, geometrisch | `flat vector illustration, minimal shapes, solid colors, no gradients, clean lines` |
| 5 | **Comic Book** | Tusche-Outlines, Rasterpunkte, Sprechblasen | `comic book style, bold ink outlines, halftone dots, dynamic angles, speech bubbles` |
| 6 | **3D Animation** | Pixar-artig, weiche Formen, Kino-Licht | `3D animated movie style, stylized character, soft global illumination, cinematic bokeh, night scene with warm lights` |
| 7–10 | *(offen)* | Vorschläge: Aquarell, Papercut/Scherenschnitt, Low-Poly, Rotoscope/Film Noir | ergänzen, sobald bekannt |

Beispiel im Video (Stil 6): Stilisierter Regisseur mit Baskenmütze, gelbem Schal und Filmklappe läuft durch ein nächtliches Filmset mit großem Vollmond, Lichterketten und Spiegelungen auf nassem Boden. Warmes Gold gegen kühles Blauviolett.

## Design des Reels selbst (wiederverwendbar als Video-Template)
- **Format:** 9:16, dunkler Hintergrund mit tiefviolettem Verlauf (`#120A24` → `#2A1550`) und feinen Glitzerpunkten.
- **Titel:** Mix aus fetter Grotesk (weiß, „10 … styles“) und **kursiver Serif in Violett/Lavendel** („Animation“, `#8B6CFF`). Darunter Logo-Zeile mit Markenfarben.
- **Links:** nummerierte Liste 1)–10). Der aktive Punkt ist weiß und fett, die erledigten grau, die kommenden zeigen nur die Nummer. So entsteht eine Fortschrittsanzeige.
- **Rechts:** Hochformat-Clip in einer abgerundeten Karte (Radius ~16 px) mit violettem Glow-Rand.
- **Rhythmus:** pro Stil 2–3 s; beim Wechsel springt die Liste weiter, der Clip macht einen schnellen Crossfade oder Zoom.

## Umsetzung
- Template mit Remotion (React → MP4) oder CapCut/After Effects. Clips aus Runway, Kling, Veo oder Sora.
- Fonts: *Inter Tight 800* + *Instrument Serif Italic* bzw. *Playfair Display Italic*.

## Prompt-Baustein (Reel)
> Hochformat-Reel 9:16: dunkelvioletter Verlauf, Titel aus weißer fetter Grotesk + violetter kursiver Serif, links nummerierte Liste als Fortschrittsanzeige (aktiv = weiß/fett), rechts abgerundete Videokarte mit violettem Glow, 2–3 s pro Punkt, schnelle Crossfades.
