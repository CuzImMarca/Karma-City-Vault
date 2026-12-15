---
type: feature
project: Karma-City
status: bestätigt
updated: 2026-12-13
tags:
  - karma-city
  - feature
---

# Waffen und Kampf

**Status:** Bestätigt (2026-12-13)
Gebaut wird nur „Bestätigt“. Offene Fragen → bleibt „Vorschlag“ (Regeln G1, G2 in CLAUDE.md).

Kennzeichnung: **(Konzept)** = steht im [[Spielkonzept]] · **(Nutzer)** = vom Nutzer entschieden · **(Vorschlag)** = von Claude vorgeschlagen, noch nicht entschieden.

## Ziel
Spieler können sich mit Waffen gegenseitig Schaden machen. Das ist die Grundlage für den [[Am-Boden-Zustand]], später für Straßenraub („mit Waffe bedrohen“) und Kopfgelder. Kein Deathmatch: Schießen hat Folgen für Karma und Fahndung. **(Konzept)**

## Umfang in Phase 2
- **Eine Waffe:** Pistole. Weitere Waffen kommen später. **(Vorschlag)**
- **Waffenladen** mit festem Preis für Bargeld. **(Nutzer)** Ab Karma-Stufe „Unterwelt“ (−600 und schlechter) gesperrt **(Nutzer: „sehr schlechtes Karma“; Grenze Vorschlag)**; später evtl. andere Wege. **(Nutzer)**
- **Schwarzmarkt-Kisten** erst, wenn es mehrere Waffen gibt (mit einer Waffe gibt es nichts zu ziehen), mit eigenem Blatt. **(Vorschlag)**
- **Leben:** 100 Lebenspunkte, als Leiste in der Test-Anzeige. **(Vorschlag)**
- Im Spiel heißt die Waffe „Pistole“, nicht „Glock“ (echter Markenname). **(Vorschlag)**

## Waffen bekommen
Zwei Wege **(Nutzer)**:
- **Waffenladen (sicher):** Waffe direkt für Bargeld kaufen, fester Preis. Teurer als der Durchschnitt aus den Kisten.
- **Schwarzmarkt-Kisten (Glück):** Kiste für Schwarzgeld **(Nutzer)** kaufen, zufällige Waffe. Mehrere Kisten-Stufen: teurere Kisten haben bessere Waffen, schwache fallen dort ganz raus. Man kann Gewinn oder Verlust machen.
  - Beispiel vom Nutzer: Kiste 1 für 500 $ kann die Pistole enthalten, Kiste 2 für 1.000 $ mit höherer Chance, eine Kiste für 10.000 $ enthält nur noch bessere Waffen.
  - Die Chancen werden an der Kiste angezeigt (Roblox verlangt das, sobald Kisten indirekt mit Robux bezahlt werden könnten, z. B. über gekauftes Geld). **(Vorschlag)**
- Bis der Laden gebaut ist: Test-Befehl `/waffe`. **(Vorschlag)**

## Ablauf
1. **Ausrüsten:** Pistole in der Leiste wählen (wie Taser). **(Vorschlag)**
2. **Schießen:** Klick (Handy: Knopf). Der Client schickt nur „Schuss in diese Richtung“. Der Server prüft den Treffer selbst von der Position der Figur aus und zieht Leben ab (Regeln B1, B6). **(Vorschlag)**
   - Kein Schuss durch Wände. **(Vorschlag)**
   - Kopftreffer machen mehr Schaden (nötig für die Headshot-Effekte aus der [[Idea Inbox]]). **(Vorschlag)**
3. **Nachladen:** Magazin leer → Taste R oder automatisch. Verbraucht gekaufte Munition. **(Vorschlag)**
4. **0 Leben:** Spieler geht zu Boden ([[Am-Boden-Zustand]]). Bis der Zustand gebaut ist: normaler Tod mit Respawn im Krankenhaus. **(Vorschlag)**

## Munition
- Muss gekauft werden. **(Nutzer)**
- Im Waffenladen für Bargeld. **(Vorschlag)**

## Polizei
- Polizisten im Dienst bekommen eine Dienstpistole zusätzlich zum Taser. **(Nutzer)**
- Die Dienstpistole fällt beim Erledigen nur mit geringer Chance (5–10 %, Startwert 7 %) als normale Pistole auf den Boden **(Nutzer; Startwert Vorschlag)**, sonst verschwindet sie. Beim Dienstende verschwindet sie immer. **(Vorschlag)**
- Erledigt ein Polizist einen nicht Gesuchten: erstmal kein Karma-Abzug (nicht zu streng; weicht vom Konzept ab), nur eine Warnung. **(Nutzer, 2026-12-13)** Beim 3. Mal endet der Dienst und er ist vorerst für den Polizeidienst gesperrt. **(Nutzer)** Sperre 30 min Spielzeit **(Vorschlag)**, Zähler wird gespeichert **(Nutzer)** und nach der Sperre zurückgesetzt. **(Vorschlag)**
- NPC-Polizei schießt abhängig von den Sternen, ab 4 Sternen auf jeden Fall. **(Nutzer)** Bei 1–3 Sternen nur Taser. **(Nutzer)**
- Dienstmunition: 36 Schuss bei Dienstbeginn und nach jedem Respawn im Dienst, nicht gespeichert. **(Vorschlag)**
- NPC-Schuss: erst nach der Warnung „Stehen bleiben!“, 1 Schuss pro Sekunde, Reichweite 60 Studs, trifft zu 50 %. **(Vorschlag)**

## Folgen für Karma und Fahndung
| Was | Folge |
|---|---|
| Neutralen, nicht gesuchten Spieler erledigen | −150 Karma und sofort 3 Sterne **(Konzept)**; zählt erst beim Erledigen, nicht beim Zu-Boden-Bringen **(Nutzer)** |
| Polizist erledigt nicht gesuchten Spieler | erstmal kein Karma-Abzug, Warnung, beim 3. Mal Dienstende und Sperre **(Nutzer)**, siehe Polizei |
| Treffer auf nicht Gesuchten (ohne Erledigen) | 1 Stern **(Nutzer)**, pro Ziel höchstens alle 60 s **(Vorschlag)**; nur wenn eine Kamera es sieht **(Nutzer, 2026-12-15)** |
| Auf Gesuchte schießen | keine Strafe **(Vorschlag)** |

## Sichere Orte
- Kein Schaden im Krankenhaus und am Erst-Start im Stadtpark. **(Nutzer)**
- Später weitere Läden; wird geplant, wenn es so weit ist. **(Nutzer)**

## Abbruch
- Betäubt, in Haft oder am Boden: kein Schießen. **(Vorschlag)**
- In Haft wird die Waffe weggenommen und bei der Entlassung zurückgegeben. **(Vorschlag)**
- Laufender Raub bricht durch eigenes Schießen nicht ab. **(Vorschlag)**

## Spieler verlässt das Spiel
- Waffen und Munition werden gespeichert (DataService). **(Vorschlag)**

## Gleichzeitig
- Mehrere Schützen auf ein Ziel: Schaden zählt zusammen. Wer den letzten Treffer setzt, gilt als Täter (Karma, Sterne). **(Vorschlag)**
- Zwei Spieler schießen sich gleichzeitig zu Boden: Der Server verarbeitet die Treffer nacheinander, beide können zu Boden gehen. **(Vorschlag)**

## Zahlen
Genaue Werte später in `Config/WeaponConfig.luau` (Regel B13). Alles **(Vorschlag)**:
- Leben: 100
- Pistole: 20 Schaden (5 Treffer), Kopftreffer ×2 (40)
- Magazin: 12 Schuss, Nachladen 2 s, höchstens 3 Schuss pro Sekunde
- Reichweite: 150 Studs
- Pistole im Waffenladen: 2.500 $ (Zahl vom Nutzer als Beispiel)
- Munition: 12 Schuss für 100 $
- NPC-Polizei-Schuss: 15 Schaden
- Leben heilt von selbst: nach 8 s ohne Schaden +10 Leben pro Sekunde (geändert 2026-12-13, Arzt-Job gestrichen, siehe [[Am-Boden-Zustand]]) **(Nutzer)**

## Betroffene Systeme
- Neues System für Waffen und Schaden, neuer Waffenladen (Namen kommen mit dem Steckbrief, S1)
- MoneyService (Bezahlen), DataService (Speichern)
- KarmaService, WantedService (Folgen), PoliceService (Dienstpistole, Suspendierung)
- ArrestService (kein Schießen betäubt oder in Haft), NpcPoliceService (Schießen ab 4 Sternen)
- Später: [[Am-Boden-Zustand]], Schwarzmarkt-Kisten, Arzt-Job, Straßenraub

## Optik
- Pistole als graues Platzhalter-Modell, kleines Mündungsfeuer, Treffer-Markierung beim Schützen. **(Vorschlag)**
- Lebensleiste in der Test-Anzeige. **(Vorschlag)**
- Waffenladen als Blockout-Gebäude mit Theke. **(Vorschlag)**

## Erledigt werden
- Bis der [[Am-Boden-Zustand]] gebaut ist, zählt der normale Tod bei 0 Leben als „erledigt“. **(Vorschlag)**
- Wer erledigt wird, lässt alle Waffen und Munition fallen, dazu 30–40 % seines Bargelds und Schwarzgelds. **(Nutzer)** Startwert 35 %, genauer Wert beim Testen. **(Nutzer)** Obergrenze 10.000 $ pro Geldart. **(Nutzer)**
- Alles fällt als Items auf den Boden und kann aufgehoben werden. **(Nutzer)**
- Autos bleiben beim Besitzer. **(Nutzer)**
- Gilt bei jedem Erledigen, auch durch NPC-Polizei oder Sturz. **(Vorschlag)**
- Ausnahme: Tod in der Haftzelle, dann fällt nichts. **(Vorschlag)**
- Liegezeit: 60 s, danach verschwindet es. **(Vorschlag)**
- Aufheben darf jeder (auch der Täter). **(Vorschlag)**
- Ein Polizist im Dienst, der Schwarzgeld aufhebt, beschlagnahmt es: es verschwindet, der Polizist bekommt nichts. **(Vorschlag)**

## Items
- Später läuft alles über Items, auch das Auto-Spawnen. **(Nutzer)**
- Waffen und Munition kommen gleich in ein kleines Inventar (eigenes System mit Steckbrief). Spätere Items (Autoschlüssel usw.) hängen sich dort an. **(Nutzer)**

## Offene Fragen
1. **NPC-Polizei treffen:** Kann man NPC-Polizisten anschießen? Vorerst nein (Kugel stoppt an ihnen).
2. **Kampf verlassen:** Wer kurz vor dem Erledigen das Spiel verlässt, behält alles. Teilweise gelöst: Verlassen am Boden zählt wie Erledigt ([[Am-Boden-Zustand]]). Offen: Verlassen kurz nach einem Treffer, noch stehend.
