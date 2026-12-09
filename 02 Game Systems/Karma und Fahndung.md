---
type: feature
project: Karma-City
status: bestätigt
updated: 2026-12-09
tags:
  - karma-city
  - feature
---

# Karma und Fahndung

**Status:** Bestätigt (2026-12-09)
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

Kennzeichnung: **(Konzept)** = steht schon im [[Spielkonzept]] · **(Entschieden 2026-12-09)** = neu, gemeinsam festgelegt.

## Ziel
Karma ist der dauerhafte Ruf eines Spielers und entscheidet, welche Jobs und Verbrechen offen sind. Die Fahndung zeigt, wer gerade gesucht wird und festgenommen werden darf. **(Konzept)**

## Ablauf

### Karma
- Wert von −1000 bis +1000, Start bei 0, Stufen −3 bis +3 laut [[Spielkonzept#Karma-Stufen]]. **(Konzept)**
- Ändert sich nur durch Handlungen, nie von allein. **(Konzept)**
- Andere Systeme ändern Karma nur über das Karma-System (Regel S3), z. B. Raub-System meldet „Ladenraub erledigt“. **(Entschieden 2026-12-09)**
- Werte außerhalb von −1000 bis +1000 werden auf die Grenze gesetzt. **(Entschieden 2026-12-09)**
- Wechselt die Stufe, bekommen andere Systeme Bescheid (z. B. Job verlieren, kommt mit dem Job-System). **(Entschieden 2026-12-09)**

### Fahndung
- 0 bis 5 Sterne, gilt nur für die aktuelle Sitzung. **(Konzept)**
- Nur Spieler mit mindestens 1 Stern dürfen festgenommen werden. **(Konzept)**
- Steigt durch ein Verbrechen: neue Sterne = höherer Wert aus „Sterne des Verbrechens“ und „bisherige Sterne + 1“, höchstens 5. Beispiel: Ladenraub bei 0 → 2 Sterne, zweiter Ladenraub → 3 Sterne. **(Entschieden 2026-12-09)**
- Sinkt um 1 Stern nach 60 Sekunden ohne Sichtkontakt zur Polizei. **(Konzept)**
  - Für Phase 1 vereinfacht: „kein Spieler-Polizist näher als 100 Studs“ statt echter Sichtprüfung. **(Entschieden 2026-12-09)**
- Nach der Haft: Fahndung auf 0. **(Entschieden 2026-12-09)**

Zustände: Karma und Fahndung sind Zahlen, keine Abläufe mit Zuständen. G3 greift hier nicht.

## Abbruch
- Tod durch einen anderen Spieler: Fahndung auf 0, der Tod ist die Strafe. **(Entschieden 2026-12-09)**
- Selbst verschuldeter Tod: Fahndung bleibt. **(Entschieden 2026-12-09)**
  - Genauer: Die Fahndung geht nur auf 0, wenn ein anderer Spieler in den letzten 10 Sekunden vor dem Tod Schaden gemacht hat. Alles andere zählt als selbst verschuldet (Reset, Fallschaden, Ertrinken). **(Entschieden 2026-12-09)**
- Phase 1 hat noch keinen Am-Boden-Zustand (kommt in Phase 2).

## Spieler verlässt das Spiel
- Karma bleibt (wird später gespeichert, Roadmap Schritt 10). **(Konzept)**
- Wer mit Fahndung geht, startet beim nächsten Beitritt im Gefängnis (Haft nach Sternen). Braucht Speichern, wird mit Roadmap Schritt 10 gebaut. **(Entschieden 2026-12-09)**

## Gleichzeitig
- Mehrere Karma-Änderungen gleichzeitig: Der Server rechnet sie nacheinander ab, keine geht verloren. **(Entschieden 2026-12-09)**
- Zwei Polizisten nehmen dieselbe Person fest: Nur die erste Festnahme zählt, nur einer bekommt +20 Karma (Regel B4). **(Entschieden 2026-12-09)**

## Zahlen
Genaue Werte später in `Config/KarmaConfig.luau` (Regel B13).
- Stufengrenzen: siehe Spielkonzept. **(Konzept)**
- Karma für Phase-1-Handlungen: Ladenraub −15, Festnahme eines Gesuchten +20, Job-Schicht +5 (Jobs erst Schritt 7). **(Konzept)**
- Fahndung durch Ladenraub: 2 Sterne. **(Konzept)**
- Abbau: 1 Stern pro 60 Sekunden ohne Polizei in der Nähe, Nähe = 100 Studs. **(Konzept / Entschieden 2026-12-09)**

## Betroffene Systeme
- Ladenraub (meldet Verbrechen) – eigenes Blatt
- Polizei und Festnahme (prüft Fahndung, meldet Festnahme) – eigenes Blatt
- Daten-System (hält Karma, später gespeichert)

## Einstieg ins Minus
- Ein kleines Verbrechen ist schon bei Stufe 0 offen: Taschendiebstahl, −10 Karma (10 Taten bis Stufe −1). Ladenraub bleibt ab Stufe −1. **(Entschieden 2026-12-09)**

## Optik
- Fahndungssterne sehen nur Polizisten. Ab 3 Sternen sehen sie alle. **(Entschieden 2026-12-09)**

## Gesuchte töten
- Wer einen Gesuchten tötet und kein Polizist ist, wird selbst gesucht. **(Entschieden 2026-12-09)**
  - Der Täter bekommt so viele Sterne wie das Opfer hatte, mindestens 1 (gleiche Regel wie beim Verbrechen: höherer Wert aus diesen Sternen und „bisherige + 1“). **(Entschieden 2026-12-09)**
  - Folge: Der Freunde-Trick verschiebt die Fahndung nur auf einen anderen Spieler, sie verschwindet nicht.

## Spieltest Phase 1
- Taschendiebstahl kommt erst später. Für den Spieltest gibt es einen Test-Befehl, der Karma setzt. **(Entschieden 2026-12-09)**
  - Nur der Besitzer des Spiels darf ihn benutzen, geprüft auf dem Server (Regel B1, B2). **(Entschieden 2026-12-09)**
  - Wird auch für den Polizei-Test gebraucht (+300 Karma, Jobs kommen erst in Schritt 7).

## Offene Fragen
- Keine.
