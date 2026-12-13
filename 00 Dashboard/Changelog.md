---
type: dashboard
project: Karma-City
tags:
  - karma-city
---

# Changelog

## 2026-12-13
- Mechanik-Blatt [[Waffen und Kampf]] bestätigt und gebaut: Inventar (Items werden gespeichert), Pistole (20 Schaden, Kopf ×2, 12 Schuss, Nachladen 2 s), 100 Leben ohne Heilung, sichere Zonen am Krankenhaus und am Erst-Start. Treffer auf Unschuldige 1 Stern, Erledigen −150 Karma und 3 Sterne.
- Wer erledigt wird, lässt Waffen, Munition und 35 % von Bargeld und Schwarzgeld (je höchstens 10.000 $) fallen, 60 s zum Aufheben. Polizei beschlagnahmt Schwarzgeld.
- Waffenladen gegenüber vom Supermarkt: Pistole 2.500 $, 12 Schuss 100 $, ab Stufe „Unterwelt“ gesperrt.
- Polizei: Dienstpistole im Dienst (fällt nur zu 7 %), Warnung beim Erledigen Unschuldiger, bei der 3. Dienstende mit 30 Min Sperre (Spielzeit, gespeichert). NPC-Polizei schießt ab 4 Sternen. Test-Befehl `/waffe`.

## 2026-12-12
- Phase 1, Schritt 9: Spielstand wird gespeichert (DataService). Karma, Bargeld, Schwarzgeld und gekaufte Haus-Upgrades bleiben erhalten. Wer in Haft oder mit Sternen geht, sitzt beim nächsten Beitritt die Strafe ab. Speichern beim Verlassen, alle 2 Minuten und beim Herunterfahren.

## 2026-12-11
- Mechanik-Blatt [[NPC-Polizei]] bestätigt und gebaut: NPCs jagen Gesuchte, wenn weniger als 1 Spieler-Polizist je angefangene 5 Spieler im Dienst ist (ab 5 Sternen immer). 1–3 NPCs nach Sternen, höchstens 8, erscheinen 80–100 Studs hinter dem Gesuchten, Taser und Handschellen wie Spieler-Polizei, Aufgeben auch bei NPCs, NPCs zählen beim Sterne-Abbau als Polizei.
- NPC-Polizei warnt vor dem ersten Taser („Stehen bleiben!“, 3 s), damit man noch aufgeben kann.
- Mechanik-Blatt [[Haus]] bestätigt: Häuser stehen fest auf der Karte, Claim lädt nur die Upgrades, 2 Upgrades in Phase 1 (Büro, Zweite Etage), Spawnpunkt gestrichen. Idee: Upgrade Garten und Zaun.
- Respawn nach dem Tod im Krankenhaus gebaut (SpawnService), erster Start weiter im Stadtpark, Polizisten weiter an der Wache.
- Haus gebaut: 24 graue Basishäuser im Wohnviertel, Schild am Gehweg (beziehen, abgeben, 5 Min Wartezeit), Upgrade-Tafel innen (E: Zweite Etage 1.500 $, F: Büro 3.000 $ ab +1), Büro zahlt 50 $ alle 5 Min. Test-Befehl `/geld <Betrag>`.

## 2026-12-10
- Polizei gebaut: Teams Bürger/Polizei, Dienst-Knopf in der Wache (ab +2, ohne Fahndung, 30 Min Sperre bei Karma-Absturz), Respawn in der Wache, Raub-Alarm mit Marker, Sterne über dem Kopf (Polizisten immer, alle ab 3, Polizei ab 3 durch Wände).
- Meldungen unten rechts (grün/rot/grau) für Dienst antreten, beenden, abgelehnt mit Grund und Dienst verloren. Regel B2 ergänzt: normale Spielregeln bekommen eine Meldung, nur Cheat-Anfragen bleiben still.
- Idee: Polizei-Panel für aktive Räuber statt großer Alarm-Anzeige (Idea Inbox).
- Mechanik-Blatt [[Festnahme und Gefängnis]] bestätigt: Taser (30 Studs, 5 s), Handschellen, Haft 1 Min pro Stern, Aufgeben halbiert. Idee: Trainings (Ausdauer, Stärke, Schießen).
- Festnahme gebaut: Taser und Handschellen für Polizisten im Dienst, Aufgeben-Knopf (halbe Haft), Zelle mit Countdown, Entlassung vor dem Gefängnis, Test-Befehl `/haft <Min>`.
- Spielertest ans Ende von Phase 1 verschoben (Roadmap Schritt 10), Zettel [[Spielertest 1]] liegt bereit. Schritt 3 Kern fertig.
- [[Karten-Plan]] bestätigt: 24 Spieler, US-Stadt, 24 Grundstücke, 5 Viertel, 3 Raubziele, Respawn im Krankenhaus, Jobs Regale und Lieferfahrer.
- Stadt-Blockout gebaut: graue Stadt nach dem Karten-Plan, 3 Raubziele (Supermarkt, Kiosk, Tankstelle), Wache, Gefängnis, Hehler, 24 Grundstücke. Test-Gelände verschoben.
- Stadt vergrößert (1800 × 1800, Downtown doppelt mit ca. 27 Deko-Hochhäusern, Stadtpark mit Brunnen und Basketballplatz in der Mitte, Spawn im Park). Altes Test-Gelände gelöscht.
- Stadt überarbeitet (ca. 2000 × 2000): 1 Spur je Richtung, Bürgersteige 12 Studs, Grünstreifen nur im Wohnviertel, Parkstreifen in den Hoods, neue Hoods Westside und Eastside mit Geschäften als Puffer. Stadt wird aus `docs/map/layout.json` gebaut.
- Stadt ca. 30 % kleiner (ca. 1460 × 1550): Westen und Süden näher an die Mitte, Downtown 3 × 3 Blöcke, Füllgebäude (Motel, Waschstraße, Gewerbe- und Industriehallen, Hafenlager, mehr Southside-Blöcke).
- Fahrbahnen um 50 % breiter (Hauptstraße 54, Stadtstraße 48, Wohnstraße 55, Hood 68), Park etwas kleiner.
- Zivile Jobs gebaut: Regale einräumen (Supermarkt) und Lieferfahrer (Depot, 16 Briefkästen in der Stadt), Lohn nach jeder Aufgabe, +5 Karma pro Schicht. Neu: Bargeld (MoneyService). Siehe [[Zivile Jobs]].

## 2026-12-09
- Mechanik-Blatt [[Karma und Fahndung]] bestätigt. Neu u. a.: Taschendiebstahl ab Stufe 0 (−10), Fahndung nur für Polizisten sichtbar (ab 3 Sternen für alle), Tod durch andere löscht Fahndung, Täter eines Gesuchten wird selbst gesucht, Test-Befehl für Karma im Spieltest.
- Karma und Fahndung gebaut: Test-Anzeige oben (Karma, Stufe, Sterne), Chat-Befehle `/karma <Zahl>` und `/sterne <Zahl>`, Sterne bauen nach 60 s ab.
- Idee: Ränge oder wählbare Titel über dem Kopf (Idea Inbox).
- Mechanik-Blatt [[Ladenraub]] bestätigt: 10 s Kasse halten, stiller Alarm nach 20 s, Beute als Zahl, Abgabestelle weit weg.
- Mechanik-Blatt [[Polizei]] bestätigt: Dienst in der Wache ab +2, Alarm mit Marker, Gesuchte ab 3 Sternen durch Wände sichtbar.
- Ladenraub gebaut: Kasse 10 s halten, stiller Alarm nach 20 s, Beute und Schwarzgeld in der Test-Anzeige, Abgabestelle im Test-Gelände.

## 2026-12-08
- Entwicklungsregeln in CLAUDE.md: Arbeitsablauf (A1–A4), Fertig-Regeln (F1–F4) System-Steckbrief (S1–S4) Bau-Regeln Sicherheit (B1–B8), Code-Aufbau (B9–B16) und Spielregeln (G1–G4). Regelwerk komplett.
- Vault an Regeln angepasst: System Template gelöscht (Steckbrief steht im Code), Feature Template mit Pflichtfragen aus G2, Spielkonzept-Technikteil als Entwurf markiert und Sicherheitsregeln auf CLAUDE.md verwiesen.
- Vault per Git auf GitHub gesichert (privat).
- Roadmap Phase 1 neu sortiert: erst Kern (Raub gegen Polizei) auf Test-Gelände, dann Stadt, Jobs, Haus, Speichern. Phase 3: Lager-Überfall statt Bankraub.
- Phase 1, Schritt 1: Grundgerüst fertig. Lader (Init/Start) und Netzwerk-Modul, das Client-Anfragen auf Typ, Anzahl und Tempo prüft (in Studio getestet).
- Phase 1, Schritt 2: Graues Test-Gelände im Place (Laden, Polizeiwache, Gefängnis, 6 Hindernisse; Laden–Wache ca. 150 Studs, Vorschlag).

## 2026-12-07
- Spielkonzept auf Hood-Stil umgestellt: Bankraub gestrichen, dafür Straßenraub, Geldautomat und Lager-Überfall. Crew-Reviere einheitlich ab −2. Regel: keine Drogen.
- Idea Inbox: Fraktionen (Gebiete pro Server) und Passivmodus.
- Projektgerüst: Rojo, Git (`main`, GitHub privat), Ordner `src/`, Studio-Place veröffentlicht und per Rojo verbunden. Vault ist Hauptquelle fürs Konzept, Claude-Doc nur zum Teilen.

## 2026-12-06
- Projekt angelegt: Projektordner, Vault, [[Spielkonzept]], [[Roadmap]]
