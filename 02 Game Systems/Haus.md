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

**Status:** Vorschlag
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

## Ziel
Der Spieler hat einen eigenen Ort in der Stadt, auf den er Geld aus Jobs und Raub ausgibt. In Phase 1 soll vor allem der Ablauf aus dem [[Spielkonzept]] funktionieren: Claim → Basishaus spawnt → Upgrades docken an. Gespeichert wird nur die Upgrade-Liste, nie das Modell.

## Ablauf
Zustände je Grundstück: frei → belegt → frei.
1. Am Schild eines freien Grundstücks (Wohnviertel, 24 Stück) „Grundstück beziehen“ halten. Kostet nichts.
2. Server baut das Basishaus (grau) und danach jedes gekaufte Upgrade an seinem Andockpunkt.
3. Im Haus steht ein Upgrade-Schild: Liste der 3 Upgrades mit Preis, Kauf per Knopf. Nur der Besitzer kann kaufen.
4. Gekauftes Upgrade erscheint sofort am Haus.
5. Pro Spieler höchstens 1 Grundstück. „Grundstück abgeben“ am Schild ist möglich; die Upgrades bleiben dem Spieler (gehören zum Spieler, nicht zum Grundstück).

**Vorschlag für die 3 Upgrades** (nur solche, die schon mit vorhandenen Systemen funktionieren):

| Upgrade | Wirkung | Voraussetzung |
|---|---|---|
| Spawnpunkt | Nach dem Tod zu Hause starten statt im Krankenhaus/Park | – |
| Büro | Passives Bargeld alle paar Minuten, solange man online ist | Karma-Stufe ab +1 |
| Zweite Etage | Nur Optik in Phase 1, später Platz für weitere Upgrades | – |

Nicht in Phase 1, weil das System dahinter fehlt: Safe und Lager (kein Inventar), Garage (keine Fahrzeuge), Verteidigung (kein Hauseinbruch), illegale Räume (kein Schwarzgeld).

## Abbruch
- Tod, Festnahme, Haft: Grundstück bleibt belegt. Spawnpunkt gilt nicht nach Haft (Entlassung wie bisher vor dem Gefängnis).
- Gesucht (Sterne): Kein Spawn zu Hause, solange man Sterne hat (sonst ist das Haus ein sicherer Fluchtpunkt).
- Büro-Einkommen pausiert, solange man in Haft ist.

## Spieler verlässt das Spiel
- Haus wird abgebaut, Grundstück wird frei.
- Upgrades gehören dem Spieler. Bis Schritt 9 (Speichern) sind sie nach dem Verlassen weg; danach werden sie gespeichert und beim nächsten Claim neu gebaut.

## Gleichzeitig
- Zwei Spieler am selben freien Grundstück: Wer zuerst beim Server ankommt, bekommt es; der andere bekommt eine Meldung „Grundstück schon vergeben“.
- 24 Spieler, 24 Grundstücke: Jeder findet immer eins.
- Andere Spieler können in Phase 1 das Haus betreten (keine Türen mit Schloss).

## Zahlen
Vorschlag, Werte später in `HouseConfig`. Vergleich: Regale-Schicht ca. 120 $ in 2 Min, Ladenraub 200–400 $.

| Wert | Vorschlag |
|---|---|
| Grundstück beziehen | 0 $ |
| Spawnpunkt | 500 $ |
| Zweite Etage | 1.500 $ |
| Büro | 3.000 $ |
| Büro-Einkommen | 50 $ alle 5 Min |
| Abstand Schild → Spieler (Server-Prüfung) | 10 Studs |

## Betroffene Systeme
- Neu: HouseService (Server), HouseController (Client), HouseConfig
- Nutzt: MoneyService (Kauf, Büro-Lohn), KarmaService (Stufe fürs Büro), WantedService (Sterne beim Spawn), ArrestService (Haft), NotificationService (Meldungen)
- Später: Speichern (Schritt 9), Respawn im Krankenhaus

## Optik
- Graues Blockout wie die Stadt. Haus vorne am Gehweg, Hof dahinter (siehe [[Idea Inbox]]).
- Grundstücksschild zeigt „Frei“ oder den Namen des Besitzers.

## Offene Fragen
- Sind die 3 Upgrades so richtig (Spawnpunkt, Büro, Zweite Etage)?
- Passen die Preise und das Büro-Einkommen?
- Kein Spawn zu Hause mit Sternen: einverstanden?
- Darf man das Grundstück wechseln (abgeben und ein anderes beziehen)? Vorschlag: ja, mit 5 Min Wartezeit.
- Respawn im Krankenhaus vorher bauen? Vorschlag: ja, zuerst, weil der Spawnpunkt davon abhängt.
