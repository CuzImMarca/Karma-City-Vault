---
type: feature
project: Karma-City
status: bestätigt
updated: 2026-12-13
tags:
  - karma-city
  - feature
---

# Am-Boden-Zustand

**Status:** Bestätigt (2026-12-13)
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

Kennzeichnung: **(Konzept)** = steht im [[Spielkonzept]] · **(Nutzer)** = vom Nutzer entschieden · **(Vorschlag)** = von Claude vorgeschlagen, noch nicht entschieden.

## Ziel
Wer niedergeschossen wird, liegt kurz am Boden statt sofort zu sterben. Sterben soll schnell gehen und kein Weltuntergang sein, aber immer etwas kosten. Viel schießen und „Scheiße bauen“ soll Spaß machen, ohne lange Wartezeiten oder Abhängigkeit von anderen Spielern. **(Nutzer, 2026-12-13)**

## Ablauf
Zustände: **Steht → Am Boden → (Aufgeholfen | Erledigt | Festgenommen | Ausgeblutet | Ins Krankenhaus)**

1. **Zu Boden gehen:** Leben fällt auf 0 durch Schüsse (Spieler oder NPC-Polizei). **(Nutzer)**
2. **Am Boden: 20 s** (vorher 30 s, Nutzer 2026-12-17), Countdown auf dem Bildschirm. Nur langsam kriechen (Tempo 3), keine Werkzeuge. **(Nutzer)**
   - Laufender Raub und Job-Schicht brechen ab. **(Vorschlag)**
   - Mitgetragene Raub-Beute fällt als Tasche; wer sie aufhebt, trägt sie als eigene Beute weiter. Polizei im Dienst beschlagnahmt sie. **(Nutzer)**
3. **Ausgänge:**

| Ausgang | Wer | Folge |
|---|---|---|
| Aufgeholfen | Jeder andere Spieler, Knopf halten | Steht vor Ort auf, behält alles, kostenlos **(Nutzer)** |
| Erledigt | Gegner: 3 Treffer auf den Liegenden oder Knopf „Erledigen“ 3 s halten | Krankenhaus, Sachen fallen **(Nutzer)**; Karma und Sterne bzw. Polizei-Warnung siehe [[Waffen und Kampf]] |
| Festgenommen | Polizist im Dienst (auch NPC), nur bei Fahndung | Handschellen → Haft wie in [[Festnahme und Gefängnis]] **(Konzept)** |
| Ausgeblutet | Niemand, 20 s vorbei | Krankenhaus, kostenlos, Sachen fallen **(Nutzer)**; für den Schützen, der zu Boden geschossen hat, wie Erledigt (Karma, Sterne nur wenn gesehen); sitzt der Schütze schon in Haft, nur Karma, keine Sterne **(Nutzer, 2026-12-15)** |
| Ins Krankenhaus | Liegender selbst, Knopf | Sofort Krankenhaus, Gebühr, Sachen fallen **(Nutzer)** |

**Sachen fallen** heißt immer: Waffen, Munition und 35 % von Bargeld und Schwarzgeld (je höchstens 10.000 $), wie in [[Waffen und Kampf]]. Egal wie man stirbt, man verliert etwas. **(Nutzer)**

## Gesuchte
- Gesuchte, die ausbluten, kommen direkt in Haft. Die Sterne bestimmen die Haftzeit (1 Min pro Stern), Sachen fallen trotzdem. **(Nutzer)**
- Haft wird auch abgesessen, wenn man in der Zelle stirbt (wie schon gebaut). **(Nutzer)**
- Gesuchte bekommen den Knopf „Ins Krankenhaus“ nicht (sonst Flucht in die sichere Zone). **(Vorschlag)**
- Die Polizei bekommt für Ausgeblutete kein Karma (niemand hat festgenommen). **(Vorschlag)**

## Abbruch
- Aufhelfen, Erledigen, Festnahme, Ausbluten und der Krankenhaus-Knopf beenden den Zustand sofort. Die erste fertige Aktion zählt (Regel B4). **(Vorschlag)**
- Zurücksetzen (Esc) am Boden zählt wie Erledigt. **(Nutzer)** Die Folgen bekommt, wer zu Boden geschossen hat, auch beim Verlassen. **(Vorschlag, gebaut 2026-12-15)**
- In Haft gibt es kein Am-Boden: Tod in der Zelle bleibt wie bisher. **(Vorschlag)**

## Spieler verlässt das Spiel
- Verlassen am Boden zählt wie Erledigt: Sachen fallen an der Stelle. **(Nutzer)**
- Mit Fahndung zusätzlich Haft beim nächsten Beitritt, wie schon gebaut.
- **Combat-Logging:** Wer in den letzten 15 s getroffen wurde oder selbst jemanden getroffen hat (egal wen, auch Polizei), gilt beim Verlassen als erledigt: Sachen fallen an der Stelle. Kein Karma, keine Sterne, keine Haft dafür. **(Nutzer, 2026-12-17)**

## Gleichzeitig
- Mehrere helfen auf oder erledigen gleichzeitig: Die erste fertige Aktion zählt, die anderen brechen ab. **(Vorschlag)**

## Arzt
- Der Arzt-Job wird gestrichen: zu viel Abhängigkeit von anderen Spielern. **(Nutzer, 2026-12-13; weicht vom Konzept ab)**

## Zahlen
Genaue Werte später in `Config/DownedConfig.luau` (Regel B13).
- Am Boden: 20 s (Nutzer, 2026-12-17), Kriech-Tempo 3 **(Nutzer)**
- Erledigen-Knopf: 3 s halten, bis 6 Studs **(Nutzer: 3 s; Reichweite Vorschlag)**
- Aufhelfen: siehe Offene Fragen
- Krankenhaus-Gebühr: 10 % des Bargelds, höchstens 500 $, nie unter 0 **(Nutzer)**
- Aufstehen nach dem Aufhelfen mit 25 Leben **(Vorschlag)**

## Betroffene Systeme
- Neues System für den Zustand (Name kommt mit dem Steckbrief, S1)
- CombatService (0 Leben → zu Boden statt Tod, Treffer auf Liegende), DropService (Fallen bei allen Ausgängen außer Aufgeholfen und Festgenommen)
- ArrestService (Handschellen an Liegenden, Haft beim Ausbluten), NpcPoliceService
- RobberyService (Beute-Tasche), JobService (Schicht abbrechen), MoneyService (Gebühr), SpawnService (Krankenhaus)

## Optik
- Figur liegt am Boden, Countdown groß in der Bildschirmmitte. **(Vorschlag)**
- Symbol über dem Kopf, damit andere Liegende finden (graues Platzhalter-Symbol). **(Vorschlag)**

## Leben, Medkit, Aufhelfen (2026-12-13)
- Leben heilt wieder von selbst: nach 8 s ohne Schaden +10 Leben pro Sekunde. **(Nutzer)** Gilt auch für [[Waffen und Kampf]].
- Selbst aufstehen nur mit Medkit: 5 s halten, Medkit wird verbraucht. **(Nutzer)** Medkit als Item im Krankenhaus für 250 $ Bargeld. **(Vorschlag)**
- Aufhelfen durch andere: 5 s halten, ohne Medkit. **(Nutzer)**

## Festnahme am Boden
- Es fallen keine Sachen. Man verliert nur Illegales: Raub-Beute und das gesamte Schwarzgeld. **(Nutzer)** Gilt für jede Festnahme, auch ohne Am-Boden (Änderung an [[Festnahme und Gefängnis]]).
- Illegale Items sollen später im Inventar sichtbar markiert sein (z. B. rot), damit klar ist, was bei einer Festnahme verschwindet. **(Nutzer, Idee für die Inventar-Anzeige)**

## Offene Fragen
Keine.
