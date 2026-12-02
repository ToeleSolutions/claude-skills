# Stimme über den ElevenLabs-Connector

Feste Vorgaben (vom Nutzer): Stimme „Jones Thriller“, `voice_id 6t8LORFSPwBBPJsBLSYZ`, Modell `eleven_v4`, **1 Take** (generations_count auf Standard lassen). Jede Generierung kostet Credits, also **einen fehlgeschlagenen Aufruf nicht einfach wiederholen**. Erst über `creative_get_flow_run_status` prüfen, ob die Generierung nicht doch läuft oder schon fertig ist.

## Ablauf pro Karte

1. Tools laden: `ToolSearch` mit `select:mcp__claude_ai_ElevenLabs__creative_create_flow,mcp__claude_ai_ElevenLabs__creative_generate_speech,mcp__claude_ai_ElevenLabs__creative_get_flow_run_status,mcp__claude_ai_ElevenLabs__creative_transcribe_audio,mcp__claude_ai_ElevenLabs__creative_get_model_schema`.
2. **Einen** Flow für die ganze Episode anlegen (`creative_create_flow`, Name z. B. „nimm.nur.eine Ep N“) und dessen `flow_id` für alle Aufrufe nutzen. Dann lassen sich Sprache und Transkription verbinden.
3. `creative_generate_speech` mit dem Sprechertext **genau** aus `epN_texte.md`, denn die Satzzeichen steuern die Pausen. Voice + Modell wie oben (bei Unsicherheit über Parameternamen zuerst `creative_get_model_schema`).
4. Mit `creative_get_flow_run_status` pollen (`poll_after_seconds` abwarten), bis `all_completed` oder `has_failures`.
5. Audio-URL aus dem Ergebnis mit curl nach `vo/<name>.mp3` herunterladen.
6. Wortzeiten: `creative_transcribe_audio` mit `connect_from` = Node der Sprachgenerierung. Ergebnis in das Format `{"words":[{"text":..,"start":..,"end":..,"type":"word"}]}` umwandeln und als `vo/<name>.json` speichern.
   - Liefert die Transkription **keine Wortzeiten**: lokal mit `faster-whisper` (`pip install faster-whisper`, `word_timestamps=True`, Sprache `de`) aus der mp3 erzeugen. Texte der Wörter dann mit dem Originaltext abgleichen (Schreibweise aus dem Skript übernehmen).
7. `python tools/voice_prep.py <name>` ausführen. Es entstehen `vo/<name>3.mp3/.json`, die Wortzeiten werden gedruckt.
8. Kurz gegenhören geht nicht, also prüfen: Dauer plausibel (~28–38 s nach voice_prep)? Stimmt die Wortanzahl im JSON ungefähr mit dem Text überein? Fehlen Wörter, ist der Take vermutlich verschluckt. Das dem Nutzer melden, statt still neu zu generieren.

## Erkenntnisse aus echten Läufen

(Nach jedem Lauf hier ergänzen: tatsächliche Parameternamen, Format der Transkription, Stolpersteine.)

**Ep. 4 (30.11.2026) – so hat es geklappt:**
- `creative_generate_speech(flow_id, prompt=<Text>, model_id="eleven_v4", voice_id="6t8LORFSPwBBPJsBLSYZ", generations_count=1)` – alle 4 Karten parallel starten. Kosten ≈ 600 Credits pro Karte (~40 s).
- Status liefert pro Generation `content_url` (mp3) → `curl -sfL -o vo/<name>.mp3 "<url>"`.
- Transkription: `creative_transcribe_audio(flow_id, model_id="eleven_scribe_v1", connect_from=[<node_id der Sprachgenerierung>])` – **kein Upload nötig, 0 Credits**. Ergebnis hat `words` mit start/end und `words_download_url` (JSON `{"words":[{"text","type","start","end"}]}`) → herunterladen, `spacing`-Einträge rausfiltern, als `vo/<name>.json` speichern. Wortanzahl mit dem Text vergleichen.
- Stolpersteine: ffmpeg nicht im PATH der Shell (siehe CLAUDE.md 1), `scipy` fehlte → `pip install -r requirements.txt`. Skripte immer aus dem Projektordner starten (relative Pfade `vo/…`).
