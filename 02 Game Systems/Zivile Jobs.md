---
type: feature
project: Karma-City
status: bestätigt
updated: 2026-12-10
tags:
  - karma-city
  - feature
---

# Zivile Jobs (Phase 1)

**Status:** Bestätigt (2026-12-10)
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

## Ziel
Legaler, sicherer Weg zu Bargeld und etwas Karma. Gegenstück zum [[Ladenraub]]: weniger Geld, kein Risiko. Regale einräumen dient zugleich als Tutorial.

## Ablauf
**Allgemein (beide Jobs):** Zustände: frei → in Schicht → frei.
1. Am Job-Punkt (Schild im Laden bzw. Depot) „Schicht starten“ halten.
2. Aufgaben erledigen (siehe unten). Ziel wird nur dem Spieler selbst angezeigt (Marker). Lohn kommt sofort nach jeder Aufgabe als Bargeld.
3. Nach der letzten Aufgabe: Schicht fertig, +5 Karma (Wert aus [[Karma und Fahndung]]).
4. Jederzeit „Schicht beenden“ am Job-Punkt oder per Knopf.

**Regale einräumen** (Supermarkt, ab Stufe 0):
- Kiste im Lager hinten im Laden holen (Prompt), zum markierten Regal tragen, 2 s halten zum Einräumen.
- 6 Kisten pro Schicht (ca. 2 Min).

**Lieferfahrer** (Lieferdepot, ab Stufe +1, in Phase 1 zu Fuß):
- Paket im Depot holen, Ziel-Adresse wird markiert (zufällig aus einer Liste von Haustüren/Läden in der Stadt).
- Zeitlimit je Paket nach Entfernung. Pünktlich = Bonus, zu spät = nur Grundlohn.
- 3 Pakete pro Schicht (ca. 3–4 Min).

## Abbruch
- Tod, Festnahme, Haft: Schicht endet. Erledigte Aufgaben sind schon bezahlt, das Karma für die Schicht gibt es nicht.
- Gesucht (Sterne): Schicht starten nicht möglich (Meldung). Wer in der Schicht Sterne bekommt, verliert die Schicht.
- Karma unter die Job-Stufe: Schicht endet sofort (wie bei der Polizei, aber ohne Sperre).
- Weglaufen beim Regale-Job (weit weg vom Supermarkt): Schicht endet.
- Polizist im Dienst: kein ziviler Job gleichzeitig.

## Spieler verlässt das Spiel
- Schicht weg, nichts wird nachgezahlt. Bargeld bleibt im Speicher nur bis Schritt 9 (Speichern).

## Gleichzeitig
- Jeder hat seine eigene Schicht und eigene Ziele. Mehrere Spieler können gleichzeitig denselben Job machen.
- Ein Spieler hat höchstens einen Job gleichzeitig.

## Zahlen (Vorschlag, später in Config)
| Wert | Regale | Lieferung |
|---|---|---|
| Lohn je Aufgabe | 20 | 50 |
| Pünktlich-Bonus | – | +25 |
| Aufgaben je Schicht | 6 | 3 |
| Karma je fertiger Schicht | +5 | +5 |
| ca. Geld pro Minute | 60 | 55–60 |
- Zum Vergleich Ladenraub: 200–400 je Kasse, aber Sterne, Haft und 5 Min Cooldown je Kasse.
- Job-Level aus dem [[Spielkonzept]] (mehr Lohn mit Erfahrung) kommt später, nicht in Phase 1.

## Neues System: Geld (Bargeld)
Es gibt noch kein Bargeld. Vorschlag: kleines **MoneyService**, dem das Bargeld gehört (nur im Speicher bis Schritt 9). Schwarzgeld bleibt vorerst im RobberyService und zieht später um. Bargeld erscheint in der Test-Anzeige.

## Betroffene Systeme
- [[Karma und Fahndung]] (Karma, Sterne), [[Polizei]] (im Dienst), [[Festnahme und Gefängnis]] (Abbruch)
- Neu: JobService, MoneyService

## Offene Fragen
- Keine (bestätigt 2026-12-10, Lohn je Aufgabe sofort).
