# Vault-Template: Alexanders Setup

Dieses Template basiert auf dem produktiven Setup von Alexander Hellwig (YouTube Content Creator + Cold-Email-System). Es ist die direkte Vorlage für den obsidian-setup Skill.

---

## Vault-Root-Dateien

```
000-INDEX.md          ← Map of Content (MOC) — einzige Datei mit clusterübergreifenden Links
CLAUDE.md             ← Orchestrator: Wer du bist, Regeln, aktive Skills
Brand_Voice.md        ← JSON: Ton, Zielgruppe, Verbote, Plattformen
```

Optional (für fortgeschrittene Setups):
```
SOUL.md               ← Agent-Identität (wie soll Claude sich verhalten?)
USER.md               ← Dein Profil (Tools, Timezone, Expertise-Bereiche)
```

---

## 6-Cluster-Schema (Alexanders Standard)

```
10-YOUTUBE/
├── 10-INDEX.md
├── presentations/     ← Excalidraw-Dateien für Videos
├── workshops/         ← Kunden-Workshops
├── extractor/         ← Vault-Analysen, Kanal-Daten
└── scripts/           ← Video-Skripte

20-KUNDEN/
├── 20-INDEX.md
└── <kundenname>/      ← Pro Kunde: Briefing, Assets, Call-Notizen

30-SALES/
├── 30-INDEX.md
├── cold-email/        ← ICP-Definition, Templates
└── calls/             ← Call-Fahrpläne, Notizen

40-OUTLIER/
├── 40-INDEX.md
└── <keyword>/         ← Outlier-Reports pro Keyword-Run

50-CHANNEL/
├── 50-INDEX.md
└── <kanalname>/       ← Referenzkanal-Analysen (nicht eigene Kunden)

90-META/
├── 90-INDEX.md
├── CLAUDE.md          ← Kopie für Vault-interne Referenz
└── Brand_Voice.md     ← Kopie für Vault-interne Referenz
```

---

## 000-INDEX.md Struktur

```markdown
---
type: index
title: Vault Index
---

# Vault — Map of Content

Jeder Themencluster ist in sich geschlossen. Es gibt keine
clusterübergreifenden Wikilinks außer von dieser Seite.

- [[10-INDEX|YouTube Content Production]]
- [[20-INDEX|Kunden]]
- [[30-INDEX|Sales & Outreach]]
- [[40-INDEX|Outlier Reports]]
- [[50-INDEX|Channel-Analysen]]
- [[90-INDEX|Meta & System]]

## Konventionen
- Ordner-Präfixe (10/20/30/…) sortieren die Cluster
- MOC-Regel: Cluster-MOCs verlinken nur cluster-intern
- Nur diese Seite verbindet Cluster
```

---

## MOC-Regel (kritisch)

**Cluster-MOCs** (`10-INDEX.md`, `20-INDEX.md`, etc.) verlinken **nur** innerhalb ihres Clusters.

`000-INDEX.md` ist die **einzige Datei** die Cluster miteinander verbindet.

Warum: Hält den Obsidian-Graph in saubere, lesbare Inseln. Keine Spaghetti-Verknüpfungen.

---

## Obsidian Ausblend-Empfehlungen

In `.obsidian/app.json` oder über Einstellungen > Dateien und Links:

**Ausblenden (bleiben auf der Platte, voll funktionsfähig):**
- `node_modules/`
- `.claude/`
- `data/`
- `*.py` (Python-Generatoren)
- `evals/`

**Grund:** Obsidian-Graph wird lesbar — nur Markdown-Wissensdateien erscheinen.

---

## Frontmatter-Standard

Jede Note sollte mindestens haben:

```yaml
---
type: <project|client|analysis|script|sop>
created: YYYY-MM-DD
tags: [cluster, projekt]
---
```

Ermöglicht spätere Vault-Abfragen via obsidian-cli oder Dataview-Plugin.

---

## CLAUDE.md Minimal-Template (Alexanders Vorlage)

```markdown
# Behavior
- Deutsch · direkt · kein Smalltalk · kein Wiederholen von User-Input
- Lange Outputs: erst Struktur, dann auf Freigabe ausführen
- Keine Annahmen bei fehlenden Parametern — nachfragen
- Dateien nur umbenennen/löschen/refactoren mit expliziter Bestätigung
- Externe Tool-Outputs: Plain Text, kein Markdown

# Wer ich bin
[Rolle und Expertise]

# Meine Zielgruppe
[Wen ich erreiche und welches Problem ich löse]

# Aktive Skills
[Liste der installierten Skills mit kurzem Trigger-Hinweis]
```

---

## Brand_Voice.md Minimal-Template (JSON)

```json
{
  "role": "...",
  "target_audience": {
    "who": "...",
    "main_problem": "..."
  },
  "tone": ["direkt", "persoenlich", "ohne-buzzwords"],
  "language_patterns": {
    "example_sentence": "...",
    "style": "..."
  },
  "avoid": ["Hype-Woerter", "ChatGPT-Phrasen", "leere Versprechen"],
  "platforms": ["YouTube", "LinkedIn"]
}
```

Wichtig: Keine Umlaute im JSON (ae/oe/ue statt ae/ö/ü). Claude liest es sauber, kein Escaping-Problem.
