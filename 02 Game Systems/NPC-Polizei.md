---
type: feature
project: Karma-City
status: vorschlag
updated: 2026-12-11
tags:
  - karma-city
  - feature
---

# NPC-Polizei (Phase 1)

**Status:** Vorschlag
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

Kennzeichnung: **(Konzept)** = steht im [[Spielkonzept]] · **(Vorschlag)** = neu, bitte bestätigen.

## Ziel
Verbrechen bleiben riskant, auch wenn zu wenige Spieler Polizist sind. NPC-Polizisten jagen Gesuchte und nehmen sie fest, mit denselben Regeln wie Spieler-Polizisten ([[Festnahme und Gefängnis]]). **(Konzept)**

## Wann rückt NPC-Polizei aus?
- Wenn weniger als 2 Spieler-Polizisten pro 10 Spieler im Dienst sind. **(Konzept)**
  - Gebraucht werden 1 Polizist je angefangene 5 Spieler: 1–5 Spieler → 1, 6–10 → 2, 24 → 5. Darunter kommen NPCs. **(Vorschlag)**
- Ab 5 Sternen kommt immer NPC-Verstärkung, auch wenn genug Spieler-Polizisten da sind. **(Konzept)**
- NPCs jagen nur Gesuchte (ab 1 Stern). Den Raub-Alarm am Laden bekommen weiter nur Spieler-Polizisten. **(Vorschlag)**

## Ablauf
Zustände eines NPC-Polizisten: **Anrücken → Verfolgen → Festnehmen → Abziehen**

1. **Anrücken:** Wird ein Spieler gesucht und die Regel oben greift, erscheinen NPCs zu Fuß 80–100 Studs hinter ihm auf der Straße, außer Sichtweite. **(Vorschlag)**
   - Anzahl nach Sternen: 1–2 Sterne → 1 NPC, 3–4 → 2, 5 → 3. **(Vorschlag)**
2. **Verfolgen:** Laufen dem Gesuchten nach (Wegfindung um Häuser herum), etwas langsamer als Spieler (14 statt 16), damit man entkommen kann. **(Vorschlag)**
3. **Taser:** In 30 Studs und mit freier Sicht schießt der NPC, Betäubung 5 s, Nachladen 4 s (wie bei Spielern). **(Vorschlag, Werte wie Festnahme-Blatt)**
4. **Festnehmen:** Betäubter in 6 Studs → Handschellen → Haft wie gewohnt (1 Min pro Stern, Beute weg). **(Vorschlag)**
5. **Abziehen:** NPC verschwindet, wenn der Gesuchte keine Sterne mehr hat, festgenommen ist, stirbt oder das Spiel verlässt. Auch wenn er 60 s keinen Sichtkontakt hatte. **(Vorschlag)**

## Fahndung und Aufgeben
- NPC-Polizisten zählen als „Polizei in der Nähe“: Solange einer in 100 Studs ist, bauen die Sterne nicht ab. **(Vorschlag)**
- Aufgeben-Knopf erscheint auch bei einem NPC in 30 Studs, Haft halbiert. **(Vorschlag)**

## Abbruch
- Gesuchter stirbt: NPCs ziehen ab. Bleibt die Fahndung (selbst verschuldeter Tod), rücken nach 20 s neue an. **(Vorschlag)**
- Spieler-Polizist nimmt den Gesuchten fest: NPCs ziehen ab. **(Vorschlag)**
- NPCs können in Phase 1 nicht angegriffen werden (es gibt noch keine Waffen). **(Vorschlag)**

## Spieler verlässt das Spiel
- NPCs, die ihn jagen, verschwinden sofort. Was mit der Fahndung passiert, regelt [[Karma und Fahndung]].

## Gleichzeitig
- Mehrere Gesuchte: Jeder bekommt seine eigenen NPCs. **(Vorschlag)**
- Höchstens 8 NPC-Polizisten auf dem Server, damit es flüssig bleibt. Sind alle unterwegs, kommen neue erst, wenn welche abziehen. **(Vorschlag)**
- Spieler-Polizist und NPC jagen denselben: Wer zuerst Handschellen anlegt, nimmt fest. Karma für die Festnahme bekommt nur ein Spieler-Polizist. **(Vorschlag)**

## Zahlen
Startwerte, Feinschliff beim Spielertest. Werte in `NpcPoliceConfig`.

| Wert | Vorschlag |
|---|---|
| Polizisten gebraucht | 1 je angefangene 5 Spieler |
| NPCs je Gesuchtem | 1 (1–2 Sterne), 2 (3–4), 3 (5) |
| Abstand beim Erscheinen | 80–100 Studs |
| Lauftempo | 14 (Spieler 16) |
| Taser | 30 Studs, 5 s Betäubung, 4 s Nachladen |
| Handschellen | 6 Studs |
| Abzug ohne Sichtkontakt | 60 s |
| Neue NPCs nach Tod | 20 s |
| Höchstzahl auf dem Server | 8 |

## Betroffene Systeme
- Neu: NpcPoliceService (Server), NpcPoliceConfig
- Nutzt: WantedService (Sterne), PoliceService (Zahl der Spieler-Polizisten), ArrestService (Betäubung, Festnahme, Haft)
- Kleine Änderungen nötig: ArrestService (Festnahme durch NPC, Aufgeben bei NPC in der Nähe), WantedService (NPC zählt als Polizei in der Nähe)

## Optik
- Graue Blockfigur in Polizeiblau mit Namen „Polizei“ über dem Kopf. Taser-Schuss als kurzer gelber Strahl. **(Vorschlag)**

## Offene Fragen
- Regel „1 Polizist je angefangene 5 Spieler“: passt das?
- Erscheinen hinter dem Spieler auf der Straße statt aus der Wache: einverstanden? (Aus der Wache wäre der Weg oft zu weit, weil es noch keine Autos gibt.)
- Anzahl nach Sternen und Höchstzahl 8: passt das?
- NPCs etwas langsamer als Spieler: einverstanden?
- NPCs zählen für den Sterne-Abbau als Polizei in der Nähe: einverstanden?
- Aufgeben auch bei NPCs: einverstanden?
