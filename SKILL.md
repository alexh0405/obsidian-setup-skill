---
name: obsidian-setup
description: |
  Führt den User per 5-Fragen-Fragebogen durch das Einrichten von Obsidian als Claude-Gedächtnis.
  Generiert CLAUDE.md, Brand_Voice.md und vault-struktur.md direkt aus den Antworten.
  Trigger: "obsidian-setup", "obsidian aufsetzen", "obsidian einrichten", "obsidian setup"
---

# obsidian-setup

Dieser Skill wird einmalig ausgeführt. Er ersetzt stundenlange Setup-Arbeit mit 5 Fragen.

---

## Phase 1 — Fragebogen

Stell dem User ALLE 5 Fragen in einer einzigen Nachricht. Keine einzelnen Nachfragen — er antwortet in einem Block.

Formulierung:

---

**Obsidian-Setup — 5 Fragen, dann ist dein System fertig.**

1. **Wer bist du?** Beschreibe kurz deine Rolle und Expertise (1–2 Sätze).

2. **Wen willst du erreichen?** Deine Zielgruppe — wer sind sie, was ist ihr Hauptproblem?

3. **Wie klingst du?** Schreib einen Beispiel-Satz, so wie du normalerweise schreibst oder sprichst. Dein echter Ton, nicht poliert.

4. **Was soll Claude NIE tun?** Wörter, Phrasen, Verhaltensweisen, die du nicht willst.

5. **Welche Plattformen bespielst du?** (z.B. YouTube, LinkedIn, Newsletter, Instagram, Podcast)

---

## Phase 2 — Output generieren

Sobald der User geantwortet hat, generiere **drei Code-Blöcke zum Kopieren** — ohne Zwischentext, ohne Erklärungen dazwischen. Direkt hintereinander.

### Block 1: CLAUDE.md

Passe den Inhalt an die Antworten an. Leere Abschnitte weglassen.

```markdown
# Wer ich bin
[Aus Antwort 1 — Rolle und Expertise in 2–3 Sätzen]

# Meine Zielgruppe
[Aus Antwort 2 — wer sie sind, was sie wollen]

# Kommunikations-Regeln
- Sprache: [Deutsch/Englisch aus Kontext ableiten]
- Ton: [3 Adjektive aus Antwort 3 — z.B. direkt, persönlich, ohne Buzzwords]
- Kein Smalltalk, keine langen Einleitungen
- Nie: [Verbote aus Antwort 4]

# Aktive Plattformen
[Aus Antwort 5 — eine Zeile pro Plattform mit kurzem Kontext]

# Aktive Skills
[Aus Plattformen ableiten, z.B.:
- youtube-script (für Video-Skripte)
- repurpose (für Multi-Plattform-Verwertung)
- youtube-outlier (für Content-Recherche)]
```

### Block 2: Brand_Voice.md

JSON — keine Umlaute, keine Sonderzeichen. ASCII-Ersatz verwenden (ue/oe/ae statt ü/ö/ä).

```json
{
  "role": "[Rolle aus Antwort 1, 1 Satz]",
  "target_audience": {
    "who": "[Zielgruppe aus Antwort 2]",
    "main_problem": "[Hauptproblem aus Antwort 2]"
  },
  "tone": ["[Adjektiv 1]", "[Adjektiv 2]", "[Adjektiv 3]"],
  "language_patterns": {
    "example_sentence": "[Beispiel-Satz aus Antwort 3]",
    "style": "[kurze Beschreibung des Stils]"
  },
  "avoid": ["[Verbot 1 aus Antwort 4]", "[Verbot 2]"],
  "platforms": ["[Plattform 1]", "[Plattform 2]"]
}
```

### Block 3: vault-struktur.md

Passe die Variante an den Use Case an:
- 1 Person, kein Team → **4-Cluster-Variante**
- Mehrere Kunden / Agentur / Team → **6-Cluster-Variante**

**4-Cluster-Variante (Solo-Creator):**
```markdown
# Vault-Struktur

10-CONTENT/          ← Videos, Posts, Scripts, Ideen
20-KUNDEN/           ← Pro Kunde ein Unterordner
30-SALES/            ← Outreach, Angebote, Calls
90-META/             ← CLAUDE.md, Brand_Voice.md, diese Datei

000-INDEX.md         ← Einzige Datei die alle Cluster verbindet
```

**6-Cluster-Variante (Agentur / Team):**
```markdown
# Vault-Struktur

10-CONTENT/          ← Produktion: Videos, Posts, Scripts
20-KUNDEN/           ← Pro Kunde ein Unterordner (Briefings, Assets)
30-SALES/            ← Cold-Email, ICP, Funnels
40-RESEARCH/         ← Outlier-Analysen, Trend-Notizen
50-REFERENZ/         ← Kanäle, Wettbewerber, Benchmarks
90-META/             ← CLAUDE.md, Brand_Voice.md, Skills

000-INDEX.md         ← Einzige Datei die alle Cluster verbindet
```

MOC-Regel: Notizen innerhalb eines Clusters verlinken nur cluster-intern.
Nur 000-INDEX.md verbindet Cluster.

---

## Phase 3 — Abschluss (3 Schritte)

Nach den drei Blöcken immer diesen Text ausgeben:

---

**Nächste Schritte:**

1. **Obsidian installieren** — obsidian.md (kostenlos, lokal, kein Cloud-Zwang)
2. **Vault anlegen** — Neuer Vault auf deiner Festplatte. Ordner aus vault-struktur.md anlegen.
3. **Dateien ablegen** — CLAUDE.md und Brand_Voice.md in den Vault-Root legen.

Ab jetzt: Öffne Claude Code in deinem Vault-Ordner. Claude liest CLAUDE.md automatisch und kennt dich — kein Kontext-Paste mehr nötig.

---

## Regeln

- Alle 5 Fragen in EINER Nachricht stellen — nicht nacheinander
- Output sofort nach Antwort — kein "Ich fasse zusammen" oder "Hier ist dein Setup:"
- JSON immer ohne Umlaute (ae/oe/ue, keine ä/ö/ü)
- Wenn Antwort zu kurz: Block trotzdem generieren, Platzhalter in [eckigen Klammern] lassen
- Skills-Liste in CLAUDE.md nur aus tatsächlich genannten Plattformen ableiten — nicht erfinden
