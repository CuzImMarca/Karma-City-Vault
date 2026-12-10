---
type: feature
project: Karma-City
status: vorschlag
updated: 2026-12-10
tags:
  - karma-city
  - feature
---

# Haus mit 3 Upgrades (Phase 1)

**Status:** Vorschlag (nur noch eine offene Frage: Spawnpunkt)
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

## Ziel
Der Spieler hat einen eigenen Ort in der Stadt, auf den er Geld aus Jobs und Raub ausgibt. Die 24 Häuser stehen immer auf der Karte (Basishaus). Beim Claim werden nur die Upgrades des Spielers an das Haus gebaut. Gespeichert wird nur die Upgrade-Liste, nie das Modell.

## Ablauf
Zustände je Haus: frei → belegt → frei.
1. Am Schild eines freien Hauses (Wohnviertel, 24 Stück, stehen immer da) „Haus beziehen“ halten. Kostet nichts.
2. Server baut jedes gekaufte Upgrade des Spielers an seinem Andockpunkt ans Haus.
3. Im Haus steht ein Upgrade-Schild: Liste der 3 Upgrades mit Preis, Kauf per Knopf. Nur der Besitzer kann kaufen.
4. Gekauftes Upgrade erscheint sofort am Haus.
5. Pro Spieler höchstens 1 Haus. „Haus abgeben“ am Schild ist möglich, danach 5 Min Wartezeit bis zum nächsten Claim. Die Upgrades gehören dem Spieler, nicht dem Haus: Sie verschwinden vom alten Haus und erscheinen beim nächsten Claim am neuen.

**Die 3 Upgrades:**

| Upgrade | Wirkung | Voraussetzung |
|---|---|---|
| Spawnpunkt | Offen, siehe Fragen (Respawn nach dem Tod ist immer im Krankenhaus) | – |
| Büro | Passives Bargeld alle paar Minuten, solange man online ist | Karma-Stufe ab +1 |
| Zweite Etage | Nur Optik in Phase 1, später Platz für weitere Upgrades | – |

Nicht in Phase 1, weil das System dahinter fehlt: Safe und Lager (kein Inventar), Garage (keine Fahrzeuge), Verteidigung (kein Hauseinbruch), illegale Räume (kein Schwarzgeld).

## Abbruch
- Tod, Festnahme, Haft: Haus bleibt belegt. Respawn nach dem Tod immer im Krankenhaus, auch mit Haus. Entlassung aus der Haft wie bisher vor dem Gefängnis.
- Büro-Einkommen pausiert, solange man in Haft ist.

## Spieler verlässt das Spiel
- Upgrades werden vom Haus entfernt, das Basishaus bleibt stehen und ist wieder frei.
- Bis Schritt 9 (Speichern) sind die Upgrades nach dem Verlassen weg; danach werden sie gespeichert und beim nächsten Claim neu gebaut.

## Gleichzeitig
- Zwei Spieler am selben freien Haus: Wer zuerst beim Server ankommt, bekommt es; der andere bekommt eine Meldung „Haus schon vergeben“.
- 24 Spieler, 24 Häuser: Jeder findet immer eins.
- Andere Spieler können in Phase 1 das Haus betreten (keine Türen mit Schloss).

## Zahlen
Startwerte, Feinschliff später beim Balancing. Werte in `HouseConfig`. Vergleich: Regale-Schicht ca. 120 $ in 2 Min, Ladenraub 200–400 $.

| Wert | Startwert |
|---|---|
| Haus beziehen | 0 $ |
| Wartezeit nach Abgeben | 5 Min |
| Spawnpunkt | 500 $ |
| Zweite Etage | 1.500 $ |
| Büro | 3.000 $ |
| Büro-Einkommen | 50 $ alle 5 Min |
| Abstand Schild → Spieler (Server-Prüfung) | 10 Studs |

## Betroffene Systeme
- Neu: HouseService (Server), HouseController (Client), HouseConfig
- Nutzt: MoneyService (Kauf, Büro-Lohn), KarmaService (Stufe fürs Büro), ArrestService (Haft), NotificationService (Meldungen)
- Vorher: Respawn im Krankenhaus bauen
- Später: Speichern (Schritt 9)
- Karte: 24 Basishäuser im Wohnviertel (nur im Place, über Layout und Bau-Skript)

## Optik
- Graues Blockout wie die Stadt. Haus vorne am Gehweg, Hof dahinter (siehe [[Idea Inbox]]).
- Schild am Haus zeigt „Frei“ oder den Namen des Besitzers.

## Offene Fragen
- Spawnpunkt: Respawn ist immer im Krankenhaus. Was soll das Upgrade dann tun? Vorschlag A: Beim Betreten des Spiels zu Hause starten (nur sinnvoll ab Schritt 9, vorher hat man beim Betreten noch kein Haus). Vorschlag B: Spawnpunkt streichen und durch ein anderes Upgrade ersetzen.

## Entschieden (2026-12-10)
- Upgrades Büro und Zweite Etage; Spawnpunkt noch offen.
- Preise und Büro-Einkommen als Startwerte, Balancing später.
- Respawn nach dem Tod immer im Krankenhaus, auch mit Haus.
- Haus wechseln erlaubt, 5 Min Wartezeit.
- Respawn im Krankenhaus wird vor dem Haus gebaut.
- Häuser stehen immer auf der Karte, beim Claim werden nur die Upgrades des Spielers geladen.
