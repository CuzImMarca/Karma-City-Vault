---
type: feature
project: Karma-City
status: bestätigt
updated: 2026-12-09
tags:
  - karma-city
  - feature
---

# Ladenraub

**Status:** Bestätigt (2026-12-09)
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

Kennzeichnung: **(Konzept)** = steht im [[Spielkonzept]] · **(Entschieden)** = gemeinsam festgelegt 2026-12-09.

## Ziel
Ein Kleinkrimineller raubt die Kasse eines Ladens aus, die Polizei wird alarmiert, er muss mit der Beute fliehen. Das ist der Kern des ersten Spieltests. **(Konzept)**

## Ablauf (Phase 1, vereinfacht)
Zustände der Kasse: **Bereit → Raub läuft → Leer (Cooldown) → Bereit** (G3)

1. Spieler ab Stufe −1 drückt an der Kasse „Kasse ausrauben“ und hält die Taste 10 Sekunden. **(Entschieden)**
   - Ausspähen und Minispiel kommen später, in Phase 1 nur Halten. **(Entschieden)**
2. Mit dem Start läuft der stille Alarm: nach 20 Sekunden 2 Sterne und Alarm an alle Polizisten. **(Konzept: 20 s Kiosk, 2 Sterne)**
3. Fertig gehalten: Spieler trägt die Beute bei sich, Karma −15. Die Kasse ist 5 Minuten leer. **(Konzept: −15 / Entschieden: 5 Min)**
4. Flucht: Beute zur Abgabestelle bringen, dann ist sie gesichert. **(Konzept)**

## Abbruch
- Spieler entfernt sich mehr als 8 Studs von der Kasse oder stirbt während des Haltens: Raub abgebrochen, keine Beute, Kasse sofort wieder bereit. **(Entschieden)**
- Der stille Alarm läuft trotzdem weiter (versuchter Raub). **(Entschieden)**
- Tod mit Beute: Beute ist weg. **(Entschieden; im Konzept fällt sie erst mit dem Am-Boden-Zustand aus Phase 2)**
- Festnahme mit Beute: Beute wird beschlagnahmt. **(Konzept)**

## Spieler verlässt das Spiel
- Während des Raubs: Abbruch wie oben. Mitgetragene Beute ist weg. **(Entschieden)**
- Mit Fahndung: Gefängnis beim nächsten Beitritt (siehe [[Karma und Fahndung]]).

## Gleichzeitig
- Nur ein Räuber pro Kasse. Wer zuerst startet, raubt; der zweite kann erst nach dem Cooldown. **(Entschieden)**
- Raub zu zweit an einer Kasse kommt später (Crews). **(Entschieden)**

## Zahlen
Genaue Werte später in `Config/RobberyConfig.luau` (Regel B13).
- Haltezeit 10 s · Abbruch-Abstand 8 Studs · Alarm nach 20 s · Cooldown 5 Min **(Entschieden, Alarm aus Konzept)**
- Beute: 200–400 (Zufall), mal Beute-Multiplikator der Stufe (1,0 bei −1 bis 2,0 bei −3) **(Entschieden / Konzept)**
- Karma −15, 2 Sterne **(Konzept)**

## Betroffene Systeme
- KarmaService (−15), WantedService (2 Sterne)
- Polizei-Alarm (kommt mit dem Polizei-Blatt)
- Test-Gelände: Kasse `ShopRegister` ist schon da, Abgabestelle `LootDropOff` kommt dazu

## Optik
- Fortschrittsbalken beim Halten, Hinweis „Beute: 300“ in der Test-Anzeige. **(Entschieden)**

## Entschieden (2026-12-09)
- Beute ist in Phase 1 nur eine Zahl in der Test-Anzeige. An der Abgabestelle wird sie zu „Schwarzgeld“ (auch nur eine Zahl). Kein Geld-System.
- Abgebrochener Raub gibt trotzdem Sterne (versuchter Raub): Der stille Alarm läuft ab Start.
- Abgabestelle weit weg: seitlich im Test-Gelände, etwa 150 Studs vom Laden (bei x −150, z 20), weiter weg von der Wache. Erst war „nah am Laden“ gewünscht, verworfen, weil die Beute sonst vor dem Alarm gesichert wäre.

## Offene Fragen
- Keine.
