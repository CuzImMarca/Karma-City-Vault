---
type: feature
project: Karma-City
status: vorschlag
updated: 2026-12-12
tags:
  - karma-city
  - feature
---

# Am-Boden-Zustand

**Status:** Vorschlag
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

Kennzeichnung: **(Konzept)** = steht im [[Spielkonzept]] · **(Vorschlag)** = von Claude vorgeschlagen, noch nicht entschieden.

## Ziel
Wer niedergeschossen wird, ist nicht sofort tot, sondern liegt eine Zeit lang am Boden. In dieser Zeit können andere eingreifen: wiederbeleben, festnehmen oder erledigen. „Verlieren darf wehtun, aber nicht frustrieren.“ **(Konzept)**

## Ablauf
Zustände: **Steht → Am Boden → (Wiederbelebt | Festgenommen | Erledigt | Ausgeblutet)**

1. **Zu Boden gehen:** Lebenspunkte fallen auf 0 → statt zu sterben, legt sich die Figur hin. **(Konzept: Niedergeschossene / Vorschlag: jeder Schaden, der auf 0 bringt)**
2. **Am Boden:** 60 Sekunden, Countdown auf dem Bildschirm. **(Konzept: 60 s)**
   - Nicht laufen, nicht springen, keine Werkzeuge. **(Vorschlag)**
   - Laufender Raub und Job-Schicht brechen ab. **(Vorschlag)**
   - Mitgetragene Beute fällt. **(Konzept)** Was genau damit passiert: siehe Offene Fragen.
3. **Ausgänge:**

| Ausgang | Wer | Folge |
|---|---|---|
| Wiederbelebt | Arzt (kommt mit [[Roadmap]] „Arzt-Job“), später Crew mit Verbandskasten | Steht auf, behält alles **(Konzept)** |
| Festgenommen | Polizist im Dienst (auch NPC-Polizei), nur bei Fahndung | Handschellen wie bei Betäubten → Haft wie in [[Festnahme und Gefängnis]] **(Konzept)** |
| Erledigt | Gegner | Tot, Respawn im Krankenhaus, Teil des Bargelds fällt **(Konzept)** |
| Ausgeblutet | Niemand, 60 s vorbei | Respawn im Krankenhaus mit Gebühr **(Konzept)** |

## Abbruch
- Wiederbelebung, Festnahme und Erledigen beenden den Zustand sofort. **(Konzept)**
- In Haft gibt es kein Am-Boden: Tod in der Zelle bleibt wie bisher (Neustart in der Zelle). **(Vorschlag)**
- Figur zurücksetzen (Esc → Zurücksetzen) am Boden zählt als Ausgeblutet, damit man sich nicht der Festnahme entzieht. **(Vorschlag)**

## Spieler verlässt das Spiel
- Am Boden gehen zählt wie Ausgeblutet (Gebühr wird abgezogen). **(Vorschlag)**
- Mit Fahndung: Haft beim nächsten Beitritt, wie schon gebaut ([[Karma und Fahndung]]).

## Gleichzeitig
- Polizist, Arzt und Gegner am selben Spieler: Die erste fertige Aktion zählt, alle anderen werden ignoriert (Regel B4). **(Vorschlag)**
- Zwei Polizisten: nur einer bekommt das Karma für die Festnahme (wie bisher). **(Konzept)**

## Zahlen
Genaue Werte später in `Config/DownedConfig.luau` (Regel B13).
- Dauer am Boden: 60 s **(Konzept)**
- Handschellen-Reichweite: wie bei Betäubten, 6 Studs **(Vorschlag)**
- Krankenhaus-Gebühr: offen
- Bargeld, das beim Erledigen fällt: offen („Teil“) **(Konzept)**

## Betroffene Systeme
- Neues System für den Zustand (Name kommt mit dem Steckbrief, S1)
- ArrestService (Handschellen auch an Am-Boden-Spielern), NpcPoliceService
- RobberyService (Raub abbrechen, Beute), JobService (Schicht abbrechen)
- MoneyService (Gebühr, fallendes Bargeld), SpawnService (Krankenhaus)
- Später: Arzt-Job (Wiederbeleben, +15 Karma laut Konzept)

## Optik
- Figur liegt am Boden, Countdown groß in der Bildschirmmitte. **(Vorschlag)**
- Symbol über dem Kopf, damit Ärzte und Polizei Liegende finden (graues Platzhalter-Symbol). **(Vorschlag)**

## Offene Fragen
1. **Womit kommt man zu Boden?** Es gibt noch keine Waffen und keinen Schaden im Spiel. Ohne Schadensquelle kann der Zustand nur über einen Test-Befehl ausgelöst werden. Vorschlag: zuerst ein eigenes Blatt „Waffen und Kampf“ (eine einfache Waffe) vor oder zusammen mit diesem Blatt, und solange einen Test-Befehl `/boden`.
2. **Beute am Boden:** Ist sie einfach weg (wie jetzt beim Tod) oder liegt sie als Tasche da, die andere aufheben können?
3. **Krankenhaus-Gebühr:** Wie hoch? Was, wenn man nicht genug Bargeld hat (Vorschlag: so viel wie da ist, nie unter 0)?
4. **Erledigen:** Schon jetzt als Knopf (Halten), oder erst mit dem Waffen-System? Wie viel Bargeld fällt, und kann man es aufheben?
5. **Früher aufgeben:** Gibt es einen Knopf „Ins Krankenhaus“, um nicht 60 s zu warten (z. B. wenn kein Arzt online ist)?
6. **Bewegung am Boden:** Gar nicht, oder langsam kriechen (z. B. hinter eine Deckung)?
