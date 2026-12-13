---
type: world
project: Karma-City
status: bestätigt
updated: 2026-12-10
tags:
  - karma-city
  - world
---

# Karten-Plan (2D)

**Status:** Bestätigt (2026-12-10)
Grundlage: 24 Spieler pro Server, US-Stadt heute, 24 Grundstücke. Überarbeitet am 2026-12-10: breitere Straßen und Bürgersteige, Westside und Eastside als Hoods, danach ca. 30 % kleiner mit Füllgebäuden.
Maße stehen im Projekt in `docs/map/layout.json`; das Bild und die Stadt in Studio werden daraus erzeugt. x und z im Bild = Roblox-Koordinaten.

![[Karten-Plan.svg]]

## Größe und Straßen
- Stadt ca. 1460 × 1550 Studs, quer durch zu Fuß ca. 95 s (16 Studs/s). Downtown 3 × 3 Blöcke mit Park in der Mitte.
- Überall 1 Spur je Richtung.
- Hauptstraßen 54 Studs, Stadtstraßen 48, Wohnstraßen 55 mit Grünstreifen (10) in der Mitte, Hood-Straßen 68 mit Parkstreifen (je 10) am Rand (2026-12-10 um 50 % verbreitert).
- Bürgersteige überall 12 Studs je Seite.
- Wege und Abstände dürfen sich nach dem Spielertest noch ändern (Roadmap Schritt 10).

## Viertel
| Viertel | Wofür | Warum dort |
|---|---|---|
| Downtown (Mitte) | Stadtpark mit Spawn, Polizei, Gefängnis, Krankenhaus, Supermarkt, Juwelier, Hochhäuser | Zentrum, Polizei nah an der Mitte |
| Wohnviertel (Norden) | 24 Grundstücke mit festen Basishäusern ([[Haus]]) | Ruhige Ecke, Geschäfte als Puffer zu den Hoods |
| Westside (Hood, Nordwesten) | Wohnblöcke | Hood westlich vom Highway |
| Eastside (Hood, Nordosten) | Wohnblöcke | Hood am Wasser |
| Geschäfte (West und Ost) | Deko-Läden | Puffer zwischen Hood und Wohnviertel |
| Southside (Hood, Süden) | Kiosk, Hehler, Waschsalon, Revier | Illegale Seite, weit weg von der Wache |
| Highway West | Tankstelle, Diner, Autohaus, Motel, Waschstraße | Stadtrand, Durchgangsverkehr |
| Gewerbe West | Deko-Gewerbe | Füllt den Streifen zwischen Highway und Downtown |
| Industrie und Hafen (Osten) | Lieferdepot, Werkstatt, Waffenladen, Lager, Pier | Lange Wege für Lieferungen und Schmuggel |

## Orte
| Nr. | Ort | Wofür | Phase |
|---|---|---|---|
| 1 | Spawn im Stadtpark | Neue Spieler starten hier | 1 |
| 2 | Polizeiwache | Dienst antreten | 1 |
| 3 | Gefängnis | Haft, südlich der Wache | 1 |
| 4 | Krankenhaus | Respawn, später Ärzte | 1 (Respawn) |
| 5 | Supermarkt 24/7 | Ladenraub, Job „Regale einräumen“ | 1 |
| 6 | Juwelier | Juwelier-Raub | 2 |
| 7 | Kiosk | Ladenraub | 1 |
| 8 | Hehler / Abgabestelle | Beute abgeben | 1 |
| 9 | Waschsalon | Geldwäsche | 2 |
| 10 | Basketballplatz im Park | Später Minispiel | später |
| 11 | Tankstelle mit Shop | Ladenraub | 1 |
| 12 | Diner | Treffpunkt, später Job | später |
| 13 | Autohaus / Garage | Fahrzeuge | 2 |
| 14 | Lieferdepot | Job Lieferfahrer | 1 |
| 15 | Lagerhallen | Lager-Überfall mit Crew | 3 |
| 16 | Werkstatt | Job Mechaniker | 2 |
| 19 | Waffenladen | Pistole und Munition für Bargeld, gegenüber vom Supermarkt ([[Waffen und Kampf]]) | 2 |
| 17 | Hafen-Pier | Ziel für Schmuggel | 2 |
| 18 | Hinterhof (Southside) | Crew-Revierpunkt | 3 |

## Abstände (zu Fuß)
- Wache → Tankstelle ca. 30 s, → Supermarkt ca. 36 s, → Kiosk ca. 36 s (Luftlinie)
- Raubziele → Hehler ca. 48–61 s (Hehler bewusst weit weg, siehe [[Ladenraub]])
- Spawn → Wache ca. 20 s
- In Phase 1 ohne Autos sind die Wege lang. Beim Spielertest prüfen.

## Entschieden (2026-12-10)
- Jobs in Phase 1: Regale einräumen (Supermarkt, ab 0) und Lieferfahrer (Depot, ab +1, in Phase 1 zu Fuß).
- Respawn nach dem Tod im Krankenhaus (gebaut 2026-12-11, Gebühr kommt mit dem Geld-System).
- 3 Hoods (Southside, Westside, Eastside), passend zu Crew-Revieren in Phase 3. Hehler vorerst nur in Southside.
- Grünstreifen nur auf den Wohnstraßen.

## Offene Fragen
- Keine.
