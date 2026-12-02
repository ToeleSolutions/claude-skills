# Design-Bibliothek: Installation

Dieser Ordner ist ein **Claude-Code-Skill**.

## Installieren (einmalig)

**macOS / Linux**
```bash
mkdir -p ~/.claude/skills
unzip design-bibliothek.zip -d ~/.claude/skills/
```

**Windows (PowerShell)**
```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Expand-Archive design-bibliothek.zip -DestinationPath "$HOME\.claude\skills"
```

Danach muss es so aussehen: `~/.claude/skills/design-bibliothek/SKILL.md`

## Benutzen

Claude Code im Terminal starten und zum Beispiel sagen:
- „Bau mir eine Landingpage für mein Café im Stil von Design 04.“
- „Welches Design aus meiner Bibliothek passt zu einem Fitness-Studio?“
- „Dashboard wie Design 06, aber mit den Farben von Design 05.“

Mit `/design-bibliothek` kannst du den Skill auch direkt aufrufen.
