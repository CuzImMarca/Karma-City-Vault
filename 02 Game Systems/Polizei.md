---
type: feature
project: Karma-City
status: bestätigt
updated: 2026-12-09
tags:
  - karma-city
  - feature
---

# Polizei

**Status:** Bestätigt (2026-12-09)
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

Kennzeichnung: **(Konzept)** = steht im [[Spielkonzept]] · **(Entschieden)** = gemeinsam festgelegt 2026-12-09.

Dieses Blatt: Dienst und Alarm. Festnehmen und Gefängnis stehen im eigenen Blatt „Festnahme und Gefängnis“.

## Ziel
Spieler mit gutem Karma gehen als Polizist in den Dienst, werden bei Raub alarmiert und jagen Gesuchte. **(Konzept)**

## Ablauf (Phase 1)
Zustände eines Spielers: **Bürger ↔ Polizist im Dienst**

1. **Dienst antreten:** In der Wache „Dienst antreten“ drücken. Nur ab Stufe +2 und ohne Fahndung. **(Konzept: +2 / Entschieden: Ort, ohne Fahndung)**
   - Spieler kommt ins Team „Polizei“ (blaue Teamfarbe, Name blau). **(Entschieden)**
2. **Im Dienst:**
   - Sieht die Fahndungssterne über dem Kopf aller Gesuchten. **(Entschieden in [[Karma und Fahndung]])**
   - Bei einem Raub-Alarm: Meldung oben am Bildschirm „Alarm: Ladenraub!“ und ein Marker über dem Laden, 60 Sekunden lang. **(Konzept: Alarm / Entschieden: Form)**
   - Gesuchte ab 3 Sternen: Marker über dem Kopf, auch durch Wände sichtbar (Ersatz für die Polizeikarte aus dem Konzept). **(Entschieden)**
   - Wiederbelebung nach Tod in der Wache. **(Entschieden)**
3. **Dienst beenden:** Gleicher Knopf in der Wache. Zurück ins Team „Bürger“. **(Entschieden)**

## Abbruch
- Karma fällt unter +2: Dienst endet sofort, 30 Minuten Sperre. **(Konzept)**
- Tod im Dienst: bleibt im Dienst, Neustart in der Wache. **(Entschieden)**

## Spieler verlässt das Spiel
- Dienst endet, nichts wird gespeichert. **(Entschieden)**

## Gleichzeitig
- Mehrere Polizisten gleichzeitig sind erlaubt. Keine Höchstzahl in Phase 1. **(Entschieden)**
- Alarm geht an alle Polizisten im Dienst. **(Konzept)**

## Zahlen
Genaue Werte später in `Config/PoliceConfig.luau` (Regel B13).
- Mindeststufe +2, Sperre 30 Min **(Konzept)**
- Alarm-Marker 60 s **(Entschieden)**
- Lohn, Prämie, 25 % vom Schwarzgeld: erst mit dem Geld-System **(Konzept, später)**

## Betroffene Systeme
- KarmaService (Stufe prüfen), WantedService (Sterne, Gesuchte)
- RobberyService meldet den Alarm (kleine Änderung dort)
- Test-Gelände: Knopf in der Wache an `PoliceSpawn`

## Optik
- Teamfarbe blau, Alarm-Meldung, Marker über Laden und Gesuchten. Ausrüstung (Uniform, Streifenwagen) später. **(Entschieden)**

## Offene Fragen
- Keine. Hinweis: Räuber und Polizist laufen gleich schnell; die Lösung (z. B. Taser) gehört ins Blatt „Festnahme und Gefängnis“.
