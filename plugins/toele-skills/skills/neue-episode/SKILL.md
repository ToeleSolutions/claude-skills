---
name: neue-episode
description: Baut eine komplette neue Episode für den Kanal nimm.nur.eine („Nimm nur eine | Was wäre wenn“) – 4 überraschende Karten mit Haken und Twist, Sprechertexte, Stimme über ElevenLabs, 4 Reels per Python-Code (Paper-Cutout, PIL + ffmpeg), 4 Cover und Captions – mit Inszenierungen, die es in früheren Folgen noch nie gab. Unbedingt nutzen, sobald es um eine neue Folge/Episode, neue Karten, neue Superkräfte, das nächste Reel-Set, „Ep. 5“ usw. im Projekt NimmNurEine/nimm-nur-eine geht, oder wenn eine angefangene Episode (z. B. Ep. 4) fertig gebaut werden soll – auch wenn das Wort „Skill“ nicht fällt.
---

# Neue Episode – nimm.nur.eine

Projektordner: das Repo `nimm-nur-eine` (am PC im Ordner `Unreal\NimmNurEine\nimm-nur-eine`) (alle Befehle von dort, `python src/...`).
Die technische Anleitung und die festen Regeln des Kanalinhabers stehen in **`CLAUDE.md` im Projektordner** – zuerst komplett lesen, sie gilt immer. Dieser Skill ergänzt sie um den kreativen Teil und den automatischen Ablauf.

Ziel des Kanalinhabers: Jede Folge soll **umhauen**. Das heißt konkret:
1. **Überraschende Karten** – nicht schon wieder klassische Superkräfte, die jeder kennt.
2. **Neue Orte** – jede Folge zeigt Orte, die es noch nie gab.
3. **Neue Bildideen** – jedes Video hat mindestens einen visuellen Trick, den es auf dem Kanal noch nicht gab.
Außerdem gilt weiter aus CLAUDE.md: der härteste Moment kommt ganz am Ende (krasser Twist).

Der Ablauf läuft **automatisch durch**. Der Nutzer will nur früh sehen, dass richtig gearbeitet wird (siehe Schritt 5). Rückfragen nur, wenn etwas wirklich blockiert.

## Schritt 0 – Stand prüfen

- `CLAUDE.md`, `episoden/archiv.md` und die Episoden-Tabelle in CLAUDE.md lesen.
- Ist eine Episode noch „in Arbeit“ (Texte da, Videos fehlen)? Dann **diese zuerst fertig bauen** (Schritte 3–8), statt eine neue zu beginnen. Das Archiv prüfen: Wiederholen ihre geplanten Szenen alte Ideen, dürfen sie in den Szenen aufgewertet werden; Texte und Karten bleiben.
- Nächste Episodennummer N bestimmen.

## Schritt 1 – Karten finden (das Wichtigste)

Erst breit sammeln, dann hart aussieben. Mindestens **12 Kandidaten** brainstormen, gemischt aus den Kategorien in `references/ideen.md` (Alltagskräfte, Deals, Wissen, Körper, Sozial, Welt-Regeln …). Dann jede Karte gegen diese Fragen prüfen:

- **Daumen-Stopp:** Versteht man die Karte in 2 Sekunden, und will man sofort „ja!“ sagen?
- **Haken mit Biss:** Fühlt sich der Haken zuerst harmlos an und wird dann immer schlimmer?
- **Twist neu?** Twist-Typ mit Archiv Abschnitt 1 vergleichen. Übernutzte Typen (Einsamkeit, Verlust, Vergessen, Identität) nur mit wirklich neuem Dreh. Lieber Ironie, Schuld, Perspektivwechsel, Dilemma.
- **Bildbar:** Lässt sich jeder Moment mit Papierfiguren klar zeigen? Abstrakte Gefühle ohne Bild fliegen raus.
- **Nicht doppelt:** Keine Karte, die einer Archiv-Karte zu ähnlich ist.

4 Gewinner wählen, die sich untereinander stark unterscheiden (Farbe, Stimmung, Orte). Reihenfolge = Profilraster: die stärkste Karte als 1.

## Schritt 2 – Texte + Inszenierung (`episoden/epN_texte.md`)

Format exakt wie `episoden/ep4_texte.md` (Tabelle oben mit Farbe, Stimmen-Name, Cover-Schlagzeile; pro Karte Codeblock mit Sprechertext + „Szenen-Idee“; am Ende Captions). Textaufbau aus CLAUDE.md Abschnitt 6.2.

Für jede Karte zusätzlich eine kurze **Inszenierungs-Notiz** unter der Szenen-Idee:
- `Neue Orte:` welche, mindestens 2 pro Video, die im Archiv fehlen (Archiv-Regel: höchstens 2 Szenen pro Episode in „sehr oft“-Orten).
- `Neuer Bildtrick:` ein Effekt aus dem Archiv-Abschnitt „Noch nie gemacht“ oder ein selbst erfundener. Wie er im Code umgesetzt wird → `references/ideen.md`.
- `Hook-Bild:` Was sieht man in Sekunde 0? Es muss der stärkste oder seltsamste Moment sein, kein ruhiges Establishing.

Die 3 Vorteile spielen an 3 verschiedenen Orten. Mimik/Gestik bei jedem Stimmungswechsel ändern.

Cover-Schlagzeilen: 3–6 Wörter, zwei Zeilen, deuten den Twist an, ohne ihn zu verraten.

## Schritt 3 – Stimme über ElevenLabs

Ablauf in `references/elevenlabs.md`. Kurz: pro Karte Sprache mit „Jones Thriller“ (`6t8LORFSPwBBPJsBLSYZ`), `eleven_v4`, 1 Take erzeugen → als `vo/<name>.mp3` speichern → Wortzeiten als `vo/<name>.json` → `python tools/voice_prep.py <name>` → `vo/<name>3.*`. Die gedruckten Wortzeiten sind die Grundlage für alle Szenenzeiten.

## Schritt 4 – Theme + Common

`src/themeN.py` nach Vorlage `theme4.py` (`TILESN`, `FLASHN`, `iconN` mit Papier-Symbolen pro Karte, neue Hintergründe/Requisiten unten, mit `_reg` in theme3 registrieren, damit `BG()` sie findet). `src/epNcommon.py` nach Vorlage `ep4common.py`, importiert `themeN`. Neue Effekte, die mehrere Videos nutzen, gehören in `epNcommon.py`.

## Schritt 5 – Erstes Video + früher Blick für den Nutzer

Erstes Video `src/v_<name>.py` nach Vorlage `v_tier.py`/`v_reise.py` (GA/GB/HK/OUT aus den Wortzeiten, siehe CLAUDE.md 6.7).

**Sobald Hook und die ersten 2–3 Szenen stehen**, einen Kontaktbogen machen:
```
python src/v_<name>.py sheet 0.3,1,2,3,4,5,6,8,10,12 out/check_<name>_frueh.jpg
```
Selbst ansehen (Read auf das JPG), offensichtliche Fehler beheben, dann **dem Nutzer zeigen**: mit SendUserFile schicken (falls verfügbar) und den vollständigen Pfad nennen, dazu 2–3 Sätze, was zu sehen ist (Karte, Orte, neuer Bildtrick). Dann **ohne zu warten weiterarbeiten**. Meldet sich der Nutzer mit Korrekturen, diese einbauen.

## Schritt 6 – Alle 4 Videos bauen und prüfen

Für jedes Video: Szenen an Wortzeiten ausrichten → Kontaktbogen etwa alle 1–2 s über die ganze Länge → selbst prüfen und korrigieren → `render` nach `out/<name>_v1.mp4` → das gerenderte Video erneut per Kontaktbogen kontrollieren.

Prüfliste pro Kontaktbogen (die häufigsten Fehler):
- Text oder Sprechblase über einem Gesicht? Requisit über dem Kopf? Symbol am oberen Rand?
- Figur und Hauptobjekt klar im Vordergrund, Hintergrund ruhig?
- Passt die Mimik zum Satz in dem Moment?
- Leere oder statische Abschnitte über ~1,5 s?
- Ist der neue Bildtrick wirklich sichtbar und verständlich?

Rendern dauert 2–5 Min. pro Video. Lange Renders mit `run_in_background` starten und währenddessen das nächste Video coden.

## Schritt 7 – Cover + Captions

`src/cover_epN.py` nach Vorlage `cover_ep4.py` → `covers/cover_<name>.png`. Jedes Cover ansehen: Schlagzeile vollständig im 3:4-Ausschnitt (y ≈ 260–620)?
Captions stehen schon in `epN_texte.md`. Im Abschlussbericht jeden Text als eigenen Codeblock ausgeben (Instagram, TikTok, angepinnter Kommentar pro Video).

## Schritt 8 – Archiv + CLAUDE.md nachtragen

- `episoden/archiv.md`: Karten + Twist-Typen, neue Orte (Häufigkeit anpassen), neue Bildtricks (aus „Noch nie gemacht“ nach oben verschieben), Episoden-Log.
- `CLAUDE.md` Abschnitt 5: Episoden-Tabelle aktualisieren.
- Neue Erkenntnisse über die Technik (z. B. ElevenLabs-Format) in `references/elevenlabs.md` bzw. CLAUDE.md festhalten, damit die nächste Folge schneller geht.

## Abschlussbericht an den Nutzer

Kurz und auf Deutsch: die 4 Karten mit Twist in je einem Satz, was diesmal neu ist (Orte, Bildtricks), Pfade zu den 4 Videos und 4 Covern, Posting-Reihenfolge, dann die Captions als Codeblöcke. Ehrlich sagen, was nicht geklappt hat oder noch auffällt.

Dateien nie ohne Rückfrage löschen (CLAUDE.md 9). Alte Versionen bleiben liegen, neue bekommen `_v2` usw.
