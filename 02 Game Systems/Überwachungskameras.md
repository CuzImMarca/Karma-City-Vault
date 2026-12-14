---
type: feature
project: Karma-City
status: vorschlag
updated: 2026-12-14
tags:
  - karma-city
  - feature
---

# Überwachungskameras

**Status:** Vorschlag
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

Kennzeichnung: **(Nutzer)** = vom Nutzer entschieden · **(Vorschlag)** = von Claude vorgeschlagen, noch nicht entschieden.

## Ziel
Gewalt gibt nur Sterne, wenn sie gesehen wird. Kameras an Hauptplätzen decken Bereiche ab; wer in der Hintergasse jemanden erledigt, bleibt ungesucht. So gibt es sichere und riskante Ecken auf der Karte. **(Nutzer, 2026-12-13)**

## Was zählt als „gesehen“
- Tat im Bereich einer Kamera. **(Nutzer)**
- Ein Polizist im Dienst sieht die Tat selbst. **(Nutzer)** Besonders sorgfältig bauen und testen, damit es nicht verbuggt (z. B. Sicht durch Wände, Entfernung). **(Nutzer)**

## Was davon abhängt
| Was | Ungesehen | Gesehen |
|---|---|---|
| Treffer auf nicht Gesuchten | kein Stern | 1 Stern **(Nutzer)** |
| Erledigen eines nicht Gesuchten | keine Sterne | 3 Sterne **(Nutzer)** |
| Karma (−150 beim Erledigen) | wird immer abgezogen | wird immer abgezogen **(Nutzer)** |

## Bau-Reihenfolge
- Erst [[Am-Boden-Zustand]] bauen. Dabei fragen Treffer und Erledigen an einer Stelle „gesehen?“; bis Kameras da sind, ist die Antwort immer „ja“ (wie jetzt). Danach Kameras als eigenes System, ohne Am-Boden umzubauen. **(Nutzer, 2026-12-14)**

## Offene Fragen
1. **Aussehen und Orte:** Wie Kameras aussehen und wo sie stehen (erklärt der Nutzer später). Braucht die Karte zusätzliche Gassen?
2. **Sichtbarkeit:** Sieht man den abgedeckten Bereich (z. B. Kegel am Boden) oder nur die Kamera selbst?
3. **Zerstörbar:** Kann man Kameras ausschießen? Wenn ja, wie lange sind sie aus?
4. **Polizei-Sicht:** Reichweite und ob Gesuchte durch Wände (ab 3 Sternen) dabei zählen.
5. **Ladenraub:** Läden zählen weiter immer als gesehen (Alarm wie bisher)?
6. **NPC-Polizei als Zeuge:** Zählen NPC-Polizisten, die die Tat sehen, auch?
