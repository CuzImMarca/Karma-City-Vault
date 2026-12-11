---
type: feature
project: Karma-City
status: bestätigt
updated: 2026-12-11
tags:
  - karma-city
  - feature
---

# NPC-Polizei (Phase 1)

**Status:** Bestätigt (2026-12-11)
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

Kennzeichnung: **(Konzept)** = steht im [[Spielkonzept]] · **(Entschieden 2026-12-11)** = neu, bitte bestätigen.

## Ziel
Verbrechen bleiben riskant, auch wenn zu wenige Spieler Polizist sind. NPC-Polizisten jagen Gesuchte und nehmen sie fest, mit denselben Regeln wie Spieler-Polizisten ([[Festnahme und Gefängnis]]). **(Konzept)**

## Wann rückt NPC-Polizei aus?
- Wenn weniger als 2 Spieler-Polizisten pro 10 Spieler im Dienst sind. **(Konzept)**
  - Gebraucht werden 1 Polizist je angefangene 5 Spieler: 1–5 Spieler → 1, 6–10 → 2, 24 → 5. Darunter kommen NPCs. **(Entschieden 2026-12-11)**
- Ab 5 Sternen kommt immer NPC-Verstärkung, auch wenn genug Spieler-Polizisten da sind. **(Konzept)**
- NPCs jagen nur Gesuchte (ab 1 Stern). Den Raub-Alarm am Laden bekommen weiter nur Spieler-Polizisten. **(Entschieden 2026-12-11)**

## Ablauf
Zustände eines NPC-Polizisten: **Anrücken → Verfolgen → Festnehmen → Abziehen**

1. **Anrücken:** Wird ein Spieler gesucht und die Regel oben greift, erscheinen NPCs zu Fuß 80–100 Studs hinter ihm auf der Straße, außer Sichtweite. **(Entschieden 2026-12-11)**
   - Anzahl nach Sternen: 1–2 Sterne → 1 NPC, 3–4 → 2, 5 → 3. **(Entschieden 2026-12-11)**
2. **Verfolgen:** Laufen dem Gesuchten nach (Wegfindung um Häuser herum), etwas langsamer als Spieler (14 statt 16), damit man entkommen kann. **(Entschieden 2026-12-11)**
3. **Taser:** In 30 Studs und mit freier Sicht schießt der NPC, Betäubung 5 s, Nachladen 4 s (wie bei Spielern). **(Entschieden 2026-12-11, Werte wie Festnahme-Blatt)** Vorher warnt er einmal mit „Polizei: Stehen bleiben!“ und schießt erst 3 s später, damit man aufgeben oder wegrennen kann. **(Entschieden 2026-12-11, nach Test)**
4. **Festnehmen:** Betäubter in 6 Studs → Handschellen → Haft wie gewohnt (1 Min pro Stern, Beute weg). **(Entschieden 2026-12-11)**
5. **Abziehen:** NPC verschwindet, wenn der Gesuchte keine Sterne mehr hat, festgenommen ist, stirbt oder das Spiel verlässt. Auch wenn er 60 s keinen Sichtkontakt hatte. **(Entschieden 2026-12-11)**

## Fahndung und Aufgeben
- NPC-Polizisten zählen als „Polizei in der Nähe“: Solange einer in 100 Studs ist, bauen die Sterne nicht ab. **(Entschieden 2026-12-11)**
- Aufgeben-Knopf erscheint auch bei einem NPC in 30 Studs, Haft halbiert. **(Entschieden 2026-12-11)**

## Abbruch
- Gesuchter stirbt: NPCs ziehen ab. Bleibt die Fahndung (selbst verschuldeter Tod), rücken nach 20 s neue an. **(Entschieden 2026-12-11)**
- Spieler-Polizist nimmt den Gesuchten fest: NPCs ziehen ab. **(Entschieden 2026-12-11)**
- NPCs können in Phase 1 nicht angegriffen werden (es gibt noch keine Waffen). **(Entschieden 2026-12-11)**

## Spieler verlässt das Spiel
- NPCs, die ihn jagen, verschwinden sofort. Was mit der Fahndung passiert, regelt [[Karma und Fahndung]].

## Gleichzeitig
- Mehrere Gesuchte: Jeder bekommt seine eigenen NPCs. **(Entschieden 2026-12-11)**
- Höchstens 8 NPC-Polizisten auf dem Server, damit es flüssig bleibt. Sind alle unterwegs, kommen neue erst, wenn welche abziehen. **(Entschieden 2026-12-11)**
- Spieler-Polizist und NPC jagen denselben: Wer zuerst Handschellen anlegt, nimmt fest. Karma für die Festnahme bekommt nur ein Spieler-Polizist. **(Entschieden 2026-12-11)**

## Zahlen
Startwerte, Feinschliff beim Spielertest. Werte in `NpcPoliceConfig`.

| Wert | Startwert |
|---|---|
| Polizisten gebraucht | 1 je angefangene 5 Spieler |
| NPCs je Gesuchtem | 1 (1–2 Sterne), 2 (3–4), 3 (5) |
| Abstand beim Erscheinen | 80–100 Studs |
| Lauftempo | 14 (Spieler 16) |
| Taser | 30 Studs, 5 s Betäubung, 4 s Nachladen |
| Warnung vor dem ersten Taser | 3 s |
| Handschellen | 6 Studs |
| Abzug ohne Sichtkontakt | 60 s |
| Neue NPCs nach Tod | 20 s |
| Höchstzahl auf dem Server | 8 |

## Betroffene Systeme
- Neu: NpcPoliceService (Server), NpcPoliceConfig
- Nutzt: WantedService (Sterne), PoliceService (Zahl der Spieler-Polizisten), ArrestService (Betäubung, Festnahme, Haft)
- Kleine Änderungen nötig: ArrestService (Festnahme durch NPC, Aufgeben bei NPC in der Nähe), WantedService (NPC zählt als Polizei in der Nähe)

## Optik
- Graue Blockfigur in Polizeiblau mit Namen „Polizei“ über dem Kopf. Taser-Schuss als kurzer gelber Strahl. **(Entschieden 2026-12-11)**

## Offene Fragen
- Keine (alle Vorschläge bestätigt 2026-12-11).
