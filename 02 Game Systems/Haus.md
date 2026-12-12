---
type: feature
project: Karma-City
status: bestätigt
updated: 2026-12-11
tags:
  - karma-city
  - feature
---

# Haus mit Upgrades (Phase 1)

**Status:** Bestätigt (2026-12-11)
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

**Die Upgrades:**

| Upgrade | Wirkung | Voraussetzung |
|---|---|---|
| Büro | Passives Bargeld alle paar Minuten, solange man online ist | Karma-Stufe ab +1 |
| Zweite Etage | Nur Optik in Phase 1, später Platz für weitere Upgrades | – |

Nicht in Phase 1, weil das System dahinter fehlt: Safe und Lager (kein Inventar), Garage (keine Fahrzeuge), Verteidigung (kein Hauseinbruch), illegale Räume (kein Schwarzgeld).

## Abbruch
- Tod, Festnahme, Haft: Haus bleibt belegt. Respawn nach dem Tod immer im Krankenhaus, auch mit Haus. Entlassung aus der Haft wie bisher vor dem Gefängnis.
- Büro-Einkommen pausiert, solange man in Haft ist.

## Spieler verlässt das Spiel
- Upgrades werden vom Haus entfernt, das Basishaus bleibt stehen und ist wieder frei.
- Gekaufte Upgrades werden gespeichert und beim nächsten Claim neu gebaut (gebaut 2026-12-12). Haus und Wartezeit werden nicht gespeichert.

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
| Zweite Etage | 1.500 $ |
| Büro | 3.000 $ |
| Büro-Einkommen | 50 $ alle 5 Min |
| Abstand Schild → Spieler (Server-Prüfung) | 10 Studs |

## Betroffene Systeme
- Neu: HouseService (Server), HouseController (Client), HouseConfig
- Nutzt: MoneyService (Kauf, Büro-Lohn), KarmaService (Stufe fürs Büro), ArrestService (Haft), NotificationService (Meldungen)
- Vorher: Respawn im Krankenhaus bauen
- Speichern der Upgrades gebaut (Schritt 9, 2026-12-12)
- Karte: 24 Basishäuser im Wohnviertel (nur im Place, über Layout und Bau-Skript)

## Optik
- Graues Blockout wie die Stadt. Haus vorne am Gehweg, Hof dahinter (siehe [[Idea Inbox]]).
- Schild am Haus zeigt „Frei“ oder den Namen des Besitzers.

## Offene Fragen
- Keine.

## Entschieden (2026-12-10)
- Upgrades Büro und Zweite Etage. Spawnpunkt gestrichen (2026-12-11), Garten und Zaun als Idee für später ([[Idea Inbox]]). Phase 1 mit 2 Upgrades (2026-12-11), weitere kommen mit Inventar, Fahrzeugen und Einbruch.
- Preise und Büro-Einkommen als Startwerte, Balancing später.
- Respawn nach dem Tod immer im Krankenhaus, auch mit Haus.
- Haus wechseln erlaubt, 5 Min Wartezeit.
- Respawn im Krankenhaus wird vor dem Haus gebaut.
- Häuser stehen immer auf der Karte, beim Claim werden nur die Upgrades des Spielers geladen.

## Umsetzung (2026-12-11)
- Code: HouseService, HouseConfig; Basishäuser aus `docs/map/build-city.luau` (Tag `House`, Schild `HouseSign`, Tafel `HouseUpgradeBoard`, Andockpunkte `Dock_<UpgradeId>`).
- Kauf an der Tafel mit eigener Taste je Upgrade: E = Zweite Etage, F = Büro (zwei Knöpfe mit derselben Taste würden sich gegenseitig verdecken).
- Bestätigt (2026-12-11): Büro zahlt nur, solange man ein Haus bezogen hat. Sinkt das Karma nach dem Kauf unter +1, zahlt das Büro weiter.
