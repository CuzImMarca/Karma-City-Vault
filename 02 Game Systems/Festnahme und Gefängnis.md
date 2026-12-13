---
type: feature
project: Karma-City
status: bestätigt
updated: 2026-12-10
tags:
  - karma-city
  - feature
---

# Festnahme und Gefängnis

**Status:** Bestätigt (2026-12-10)
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

Kennzeichnung: **(Konzept)** = steht im [[Spielkonzept]] · **(Entschieden)** = gemeinsam festgelegt 2026-12-10.

## Ziel
Polizisten stoppen Gesuchte und bringen sie ins Gefängnis. Räuber verlieren ihre Beute und sitzen Haft ab. **(Konzept)**

## Ablauf (Phase 1)
Zustände eines Gesuchten: **Frei → Betäubt → Festgenommen (Haft) → Frei**

1. **Taser** (nur Polizisten im Dienst): Auf einen Gesuchten klicken, Reichweite 30 Studs. Getroffener ist 5 Sekunden betäubt (kann nicht laufen). **(Konzept: Taser / Entschieden: Werte)**
   - Nur Gesuchte können getasert werden, sonst passiert nichts. **(Entschieden)**
   - Taser bricht einen laufenden Raub ab. **(Entschieden)**
2. **Handschellen** (nur Polizisten im Dienst): Betäubten Gesuchten anklicken, Reichweite 6 Studs → Festnahme. **(Konzept: Handschellen / Entschieden: Ablauf)**
3. **Festnahme:**
   - Mitgetragene Beute wird beschlagnahmt. **(Konzept)** Dazu das gesamte Schwarzgeld (geändert 2026-12-13, siehe [[Am-Boden-Zustand]]). **(Nutzer)**
   - Polizist bekommt +20 Karma. **(Konzept)**
   - Gefangener kommt in die Zelle. **(Konzept)**
4. **Haft:** 1 Minute pro Stern. Countdown in der Test-Anzeige. **(Konzept)**
5. **Entlassung:** Teleport vor das Gefängnis, Fahndung auf 0. **(Entschieden in [[Karma und Fahndung]])**

Später (nicht Phase 1): Arbeit im Gefängnis für Karma, Ausbruch, Befreiung durch Crew, Festnahme am Boden. **(Konzept)**

## Aufgeben
- Gesuchter kann sich ergeben, wenn ein Polizist in 30 Studs ist: Knopf „Aufgeben“. Haft wird halbiert. **(Konzept: halbiert / Entschieden: Knopf)**

## Abbruch
- Betäubung endet nach 5 s, ohne Handschellen ist man wieder frei. **(Entschieden)**
- Polizist verlässt den Dienst oder stirbt: laufende Betäubung läuft normal aus. **(Entschieden)**
- Tod in Haft: Neustart in der Zelle, Haftzeit läuft weiter. **(Entschieden)**

## Spieler verlässt das Spiel
- Während Haft oder Betäubung: Beim nächsten Beitritt Gefängnis (wie bei Fahndung; Rest-Haft wird gespeichert, gebaut 2026-12-12). **(Entschieden in [[Karma und Fahndung]])**

## Gleichzeitig
- Zwei Polizisten nehmen dieselbe Person fest: Nur die erste Festnahme zählt, nur einer bekommt +20 Karma (Regel B4). **(Entschieden in [[Karma und Fahndung]])**
- Mehrere Gefangene teilen sich die Zelle. **(Entschieden)**

## Zahlen
Genaue Werte später in `Config/ArrestConfig.luau` (Regel B13).
- Taser: Reichweite 30 Studs, Betäubung 5 s, Nachladen 4 s **(Entschieden)**
- Handschellen: Reichweite 6 Studs **(Entschieden)**
- Haft: 1 Min pro Stern, Aufgeben halbiert **(Konzept)**
- Karma für Festnahme +20 **(Konzept)**

## Betroffene Systeme
- PoliceService (wer im Dienst ist), WantedService (Sterne, löschen), KarmaService (+20)
- RobberyService (Beute beschlagnahmen, Raub abbrechen)
- Test-Gelände: `JailCell`, `JailRelease` sind schon da

## Optik
- Taser und Handschellen als Werkzeuge in der Leiste (grau, ohne Modell). Betäubter bekommt ein ⚡ über dem Kopf. **(Entschieden)**

## Entschieden (2026-12-10)
- Einholen über den Taser. Später kommen Trainings für Spieler dazu (Idee in [[Idea Inbox]]).
- Aufgeben-Knopf kommt gleich in Phase 1 mit.

## Offene Fragen
- Keine.
