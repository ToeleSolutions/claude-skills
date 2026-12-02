# Ideen-Werkzeugkasten

## A. Karten-Kategorien (für das Brainstorming mischen)

Klassische Superkräfte sind fast aufgebraucht (siehe Archiv). Überraschender sind diese Kategorien:

| Kategorie | Beispiele (nur Anstoß, nicht 1:1 übernehmen) |
|---|---|
| Alltagskräfte | Nie wieder warten müssen · jede Ampel grün · alles finden, was du verlierst · nie wieder müde |
| Deals | 10 Mio. € sofort, aber … · ein Wunsch pro Jahr, aber … · dein Traumjob, aber … |
| Wissen | jede Lüge sehen · Todesdatum über jedem Kopf · weißt, was jeder über dich denkt (Bewertung als Zahl) · kennst jedes Passwort |
| Körper | nie schlafen müssen · nie Schmerz fühlen · für immer 25 · unter Wasser atmen |
| Sozial | jeder mag dich sofort · jeder sagt dir die Wahrheit · du wirst berühmt · niemand kann dich anlügen |
| Welt-Regeln | du bestimmst das Wetter · Pause-Knopf für alle außer dich · Gravitation umdrehen · jedes Tier gehorcht |
| Besitz/Objekt | ein Knopf, der … · ein Handy, das morgen anzeigt · ein Spiegel, der … · ein Schlüssel, der jede Tür öffnet |
| Tausch | tausche Leben mit jedem für 24 h · übernimm Talente anderer (sie verlieren es) · Erinnerungen löschen |
| Sinne | Gefühle anderer als Farbe sehen · Röntgenblick · Gerüche der Vergangenheit |

Gute Karten haben eine **Regel, die man in einem Satz erklärt**, und einen Haken, der aus dieser Regel logisch folgt (nicht willkürlich angehängt).

## B. Twist-Bauweisen (gegen Wiederholung)

| Typ | Muster | Beispiel-Skizze |
|---|---|---|
| Ironie | die Kraft löst genau das Problem, das man am Ende behalten wollte | Lügen sehen → der Heiratsantrag leuchtet rot |
| Schuld | der Held selbst verursacht das Unglück | Wetter steuern → seine Sonne vertrocknet Opas Hof |
| Perspektivwechsel | das, was der Held anderen antut, passiert plötzlich ihm | Talente stehlen → jemand stiehlt seins |
| Dilemma im letzten Satz | Frage an den Zuschauer, beide Antworten tun weh | „Drückst du den Knopf noch einmal?“ |
| Enthüllung | ein Detail ändert rückwirkend alles | die Stimme, die ihm half, war die ganze Zeit … |
| Schwarzer Humor | trocken-böser Schluss statt Tränen | (sparsam, max. 1 pro Episode) |

Jede Episode mischt mindestens 3 verschiedene Twist-Typen.

## C. Neue Bildtricks – Umsetzung in der Engine

Szenen geben `(items, zoom, (fx,fy))` zurück. `{"raw": fn}` bekommt das fertige RGBA-Frame und darf es direkt verändern – damit geht fast jeder Effekt. Effekte, die mehrere Videos nutzen, in `epNcommon.py` ablegen.

| Trick | Umsetzung |
|---|---|
| Split-Screen | zwei Szenen-Funktionen rendern lassen, im `raw`-Overlay linke/rechte Hälfte zusammensetzen; Trennlinie als weißer Papierstreifen |
| Glas zerbricht übers Bild | `raw`: Frame einfrieren, Risslinien (ImageDraw.line, weiß + Schatten) wachsen lassen, dann Scherben-Polygone mit Versatz/Rotation wegfallen |
| Farbe verschwindet | `raw`: `Image.blend(frame, frame.convert("L").convert("RGBA"), k)` mit k steigend über die Szenen (Haken-Fortschritt) |
| Ego-Sicht | keine Hero-Figur, stattdessen Hände-Sprites unten im Bild, Personen schauen in die Kamera |
| Spiegelbild macht was anderes | Spiegelrahmen-Piece, darin Figur mit `ImageOps.mirror` und anderer Mimik als die echte |
| Puppenhaus-Querschnitt | mehrere kleine Räume (BG verkleinert, `s≈0.45`) in Raster übereinander, Kamera fährt per Zoom/Fokus von Raum zu Raum |
| Countdown im Bild | große Anton-Zahl als Papier-Piece neben der Figur (nicht über dem Gesicht), pop() bei jedem Wechsel + `pop`-SFX |
| Schatten löst sich | dunkles, halbtransparentes Figuren-Sprite (`alpha=0.5`, schwarz getönt) leicht versetzt, das sich unabhängig bewegt |
| Kamera kippt | `raw`: `frame.rotate(winkel, expand=False)` mit ease, dazu `whoosh_kurz` |
| Rückwärtslauf | Szenenzeit umdrehen: `t2 = start + (ende - t)` innerhalb der Szene, VHS-Streifen als Overlay |
| Glitch/Pixel-Zerfall | `raw`: horizontale Streifen zufällig verschieben, Kanäle R/B versetzen; bei Zerfall Pixelblöcke (resize klein → groß, NEAREST) |
| Zoom aus dem Bild heraus | Schlussbild als Sprite in ein Polaroid/Handy-Piece setzen, das in der Hand einer anderen Figur liegt, Zoom von 3.0 → 1.0 |
| Polaroid-Zeitraffer | `extra.polaroid` mehrfach gestapelt, jedes mit eigener Mini-Szene, schnell hintereinander auffächern |
| Röntgen/Lupe | runde Maske (`ImageDraw.ellipse` auf L-Maske), darin alternative Darstellung der Szene |

Neue SFX nur per Code (siehe `Schnitt/sfx.py` bzw. vorhandene `sfx/*.wav`), keine Musik.

## D. Neue Orte bauen

Hintergründe sind Funktionen, die ein dict `{tiefe: Sprite}` zurückgeben (siehe `theme3.prehistoric`, `theme3.casino`). Neue Funktion in `themeN.py`, mit `@_reg` dekorieren, dann `BG("name")`. Ruhig halten: wenige große Flächen, gedämpfte Farben, die Figur muss klar davor stehen. Vorhandene Requisiten in `theme2/theme3/extra` erst durchsehen, bevor man neue baut.
