# Claude-Skills von Töle Solutions

Persönliche Skill-Sammlung für Claude Code, damit sie auch in **Cloud-Sitzungen** (claude.ai/code, Handy-App) verfügbar ist.

| Paket | Inhalt |
|---|---|
| `toele-skills` | 100 Skills: Marketing, SEO, Social Media, Design, Video/Reels, Entwicklung, Dokumente |
| `agb-recht-pruefer`, `agb-werkstatt`, `datenschutzrecht`, `it-recht`, `softwarerecht-de-eu-us`, `verarbeitungsverzeichnis`, `ki-halluzinationsreduzierer`, `wettbewerbsrecht`, `web-rechtstexte`, `arbeitsrecht` | Deutsche Rechts-Skills (Ergebnisse sind Entwürfe, keine Rechtsberatung) |

Fremde Skills behalten ihre Lizenz (MIT bzw. Apache 2.0, jeweils im Skill-Ordner). Neue fremde Skills werden vor der Übernahme
mit [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) geprüft.

## In Cloud-Sitzungen nutzen

Auf claude.ai/code die Umgebung öffnen und ins **Einrichtungs-Skript** (Setup script) eintragen:

```bash
claude plugin marketplace add ToeleSolutions/claude-skills
claude plugin install toele-skills@toele --scope user
```

Rechts-Pakete bei Bedarf zusätzlich, z. B. `claude plugin install datenschutzrecht@toele --scope user`.

## Am PC nutzen

```text
/plugin marketplace add ToeleSolutions/claude-skills
/plugin install toele-skills@toele
```

## Aktualisieren

Skills am PC liegen in `~/.claude/skills`. Nach Änderungen den Ordner hierher kopieren (`plugins/toele-skills/skills/`),
Version in `plugins/toele-skills/.claude-plugin/plugin.json` erhöhen, committen und pushen.
