---
type: feature
project: Karma-City
status: vorschlag
updated: 2026-12-09
tags:
  - karma-city
  - feature
---

# Karma und Fahndung

**Status:** Vorschlag
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

Kennzeichnung: **(Konzept)** = steht schon im [[Spielkonzept]] · **(Vorschlag)** = neu, von Claude, noch nicht entschieden.

## Ziel
Karma ist der dauerhafte Ruf eines Spielers und entscheidet, welche Jobs und Verbrechen offen sind. Die Fahndung zeigt, wer gerade gesucht wird und festgenommen werden darf. **(Konzept)**

## Ablauf

### Karma
- Wert von −1000 bis +1000, Start bei 0, Stufen −3 bis +3 laut [[Spielkonzept#Karma-Stufen]]. **(Konzept)**
- Ändert sich nur durch Handlungen, nie von allein. **(Konzept)**
- Andere Systeme ändern Karma nur über das Karma-System (Regel S3), z. B. Raub-System meldet „Ladenraub erledigt“. **(Vorschlag)**
- Werte außerhalb von −1000 bis +1000 werden auf die Grenze gesetzt. **(Vorschlag)**
- Wechselt die Stufe, bekommen andere Systeme Bescheid (z. B. Job verlieren, kommt mit dem Job-System). **(Vorschlag)**

### Fahndung
- 0 bis 5 Sterne, gilt nur für die aktuelle Sitzung. **(Konzept)**
- Nur Spieler mit mindestens 1 Stern dürfen festgenommen werden. **(Konzept)**
- Steigt durch ein Verbrechen: neue Sterne = höherer Wert aus „Sterne des Verbrechens“ und „bisherige Sterne + 1“, höchstens 5. Beispiel: Ladenraub bei 0 → 2 Sterne, zweiter Ladenraub → 3 Sterne. **(Vorschlag)**
- Sinkt um 1 Stern nach 60 Sekunden ohne Sichtkontakt zur Polizei. **(Konzept)**
  - Für Phase 1 vereinfacht: „kein Spieler-Polizist näher als 100 Studs“ statt echter Sichtprüfung. **(Vorschlag)**
- Nach der Haft: Fahndung auf 0. **(Vorschlag)**

Zustände: Karma und Fahndung sind Zahlen, keine Abläufe mit Zuständen. G3 greift hier nicht.

## Abbruch
- Tod durch einen anderen Spieler: Fahndung auf 0, der Tod ist die Strafe. **(Entschieden 2026-12-09)**
- Selbst verschuldeter Tod: Fahndung bleibt. **(Entschieden 2026-12-09)**
  - Genauer: Die Fahndung geht nur auf 0, wenn ein anderer Spieler in den letzten 10 Sekunden vor dem Tod Schaden gemacht hat. Alles andere zählt als selbst verschuldet (Reset, Fallschaden, Ertrinken). **(Vorschlag)**
- Phase 1 hat noch keinen Am-Boden-Zustand (kommt in Phase 2).

## Spieler verlässt das Spiel
- Karma bleibt (wird später gespeichert, Roadmap Schritt 10). **(Konzept)**
- Wer mit Fahndung geht, startet beim nächsten Beitritt im Gefängnis (Haft nach Sternen). Braucht Speichern, wird mit Roadmap Schritt 10 gebaut. **(Entschieden 2026-12-09)**

## Gleichzeitig
- Mehrere Karma-Änderungen gleichzeitig: Der Server rechnet sie nacheinander ab, keine geht verloren. **(Vorschlag)**
- Zwei Polizisten nehmen dieselbe Person fest: Nur die erste Festnahme zählt, nur einer bekommt +20 Karma (Regel B4). **(Vorschlag)**

## Zahlen
Genaue Werte später in `Config/KarmaConfig.luau` (Regel B13).
- Stufengrenzen: siehe Spielkonzept. **(Konzept)**
- Karma für Phase-1-Handlungen: Ladenraub −15, Festnahme eines Gesuchten +20, Job-Schicht +5 (Jobs erst Schritt 7). **(Konzept)**
- Fahndung durch Ladenraub: 2 Sterne. **(Konzept)**
- Abbau: 1 Stern pro 60 Sekunden ohne Polizei in der Nähe, Nähe = 100 Studs. **(Konzept / Vorschlag)**

## Betroffene Systeme
- Ladenraub (meldet Verbrechen) – eigenes Blatt
- Polizei und Festnahme (prüft Fahndung, meldet Festnahme) – eigenes Blatt
- Daten-System (hält Karma, später gespeichert)

## Einstieg ins Minus
- Ein kleines Verbrechen ist schon bei Stufe 0 offen, z. B. Taschendiebstahl (−5). Ladenraub bleibt ab Stufe −1. **(Entschieden 2026-12-09)**

## Optik
- Fahndungssterne sehen nur Polizisten. Ab 3 Sternen sehen sie alle. **(Entschieden 2026-12-09)**

## Offene Fragen
1. **Freunde löschen die Fahndung:** Ein Crew-Mitglied erschießt den Gesuchten, und die Fahndung ist weg. Einen gesuchten Spieler zu töten kostet laut Konzept kein Karma, der Trick ist also gratis.
   - a) Nur der Tod durch einen Polizisten setzt die Fahndung auf 0, sonst bleibt sie.
   - b) Wer einen Gesuchten tötet und kein Polizist ist, bekommt selbst Fahndung.
   - c) So lassen und beim Spieltest beobachten.
2. **Weg ins Minus dauert lange:** Mit Taschendiebstahl (−5) braucht man 20 Taten bis −100 und damit bis zum Ladenraub. Ist das gewollt, oder soll Taschendiebstahl mehr Karma kosten?
3. **Taschendiebstahl fehlt in Phase 1:** In der Roadmap steht für Phase 1 nur Ladenraub. Ohne Taschendiebstahl kommt im Spieltest niemand an den Ladenraub, außer per Test-Befehl, der Karma setzt.
   - a) Taschendiebstahl kommt mit in Phase 1 (eigenes Blatt).
   - b) Für den Spieltest reicht ein Test-Befehl (nur in Studio und auf privaten Test-Servern aktiv).
- Für den Polizei-Test braucht es sowieso einen Test-Befehl (+300 Karma = 60 Job-Schichten, Jobs kommen erst in Schritt 7).
