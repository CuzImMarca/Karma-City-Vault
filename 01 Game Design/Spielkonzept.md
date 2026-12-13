---
type: game-design
project: Karma-City
status: entwurf
updated: 2026-12-07
tags:
  - karma-city
  - game-design
---

# Spielkonzept – Roblox City-RPG mit Karma-System

Alle Zahlen sind Startwerte fürs Balancing. Roadmap: [[Roadmap]] · Aufgaben: [[Current Tasks]]

## Vision und Kern

Ein Open-World-City-RPG für Roblox, in dem dein **Karma** bestimmt, welche Seite der Stadt dir offensteht: Polizei und Ärzte auf der guten Seite, Räuber, Schmuggler und Kopfgeldjäger auf der dunklen. Arbeitstitel: offen.

**Pitch:** Verdiene dein Geld ehrlich oder kriminell. Jede Entscheidung verschiebt dein Karma und schaltet neue Jobs, Verbrechen und Ausrüstung frei. Die Polizei besteht aus echten Spielern, die bei jedem Raub alarmiert werden.

**Abgrenzung zu BlockSpin und Hoodside:** Dort schießen alle auf alle. Hier gibt es zwei Seiten mit klaren Rollen, die sich gegenseitig brauchen. Raube, Verfolgungen, Festnahmen und Wiederbelebungen sind Spielmomente zwischen Spielern, nicht nur Deathmatch.

**Stil: Hood statt Heist (2026-12-07):** Kriminalität auf Straßenebene: Straßenraub, Kassen, Geldautomaten, Autos, Einbrüche, Gang-Rivalitäten und Reviere. Keine Großcoups wie Bank- oder Zugüberfälle, kein zweites Jailbreak oder Wanted. Konflikte entstehen zwischen Spielern und Crews.

**Roblox-Regeln:** Keine Drogen und kein Drogenhandel, auch nicht angedeutet. Schmuggel und Hehlerei laufen mit neutraler Ware (Kisten, Elektronik, Autoteile).

**Kern-Spielschleife:**
1. Geld verdienen: legaler Job, Verbrechen oder Polizei- bzw. Arzteinsatz.
2. Karma verschiebt sich je nach Handlung und schaltet die nächste Stufe frei.
3. Geld sichern: Bank für sauberes Geld, Geldwäsche für Schwarzgeld, Safe im Haus für Items.
4. Ausgeben: Waffen, Fahrzeuge, Haus-Upgrades, Ausrüstung der eigenen Seite.
5. Größere Ziele angehen: bessere Jobs, lukrativere Verbrechen, Crew-Reviere.

**Designprinzipien:**
- Risiko gegen Belohnung: Mitgeführtes ist in Gefahr, Gesichertes nicht.
- Beide Seiten müssen gleich attraktiv sein, sonst kippt die Spielerverteilung.
- Verlieren darf wehtun, aber nicht frustrieren: lieber Festnahme oder Wiederbelebung als sofortiger Totalverlust.
- Anfänger mit neutralem Karma sind geschützt.

## Karma-System und Fahndung
Details und Entscheidungen: [[Karma und Fahndung]].

Zwei getrennte Werte: **Karma** ist der dauerhafte Ruf (−1000 bis +1000, gespeichert), die **Fahndungsstufe** (Heat, 0 bis 5 Sterne) gilt nur für die aktuelle Session. Polizisten dürfen nur Spieler mit Fahndungsstufe festnehmen.

### Karma-Stufen

| Stufe | Karma | Name | Schaltet frei |
|---|---|---|---|
| +3 | 600 bis 1000 | Held | Polizei-Kommissar, Chefarzt, Kopfgelder auf gesuchte Kriminelle, Elite-Ausrüstung |
| +2 | 300 bis 599 | Angesehen | Polizist, Arzt |
| +1 | 100 bis 299 | Anständig | Mechaniker, Taxi, Lieferfahrer, Sanitäter-Ausbildung |
| 0 | −99 bis 99 | Neutral | Einstiegsjobs, Taschendiebstahl (Einstieg ins Minus), Anfängerschutz |
| −1 | −100 bis −299 | Kleinkriminell | Straßenraub, Ladenraub, Geldautomat knacken, Autoknacken, Hehler |
| −2 | −300 bis −599 | Gangster | Juwelier, Hauseinbruch, Schmuggel, Geldwäsche, Crew-Reviere |
| −3 | −600 bis −1000 | Unterwelt | Lager-Überfall, Kopfgeldaufträge, eigenes Hehler-Netz |

Je tiefer im Minus, desto mehr bringt jedes Verbrechen: Beute-Multiplikator von 1,0 (Stufe −1) bis 2,0 (Stufe −3).

### Karma gewinnen und verlieren

| Handlung | Karma |
|---|---|
| Legale Job-Schicht abschließen | +5 |
| Spieler wiederbeleben (Arzt) | +15 |
| Gesuchten Spieler festnehmen | +20 |
| Gestohlene Ware zurückbringen | +10 |
| Ladenraub / Taschendiebstahl | −15 / −10 |
| Juwelier, Einbruch, Schmuggelfahrt | −30 bis −50 |
| Lager-Überfall, Kopfgeldauftrag | −80 bis −120 |
| Neutralen, nicht gesuchten Spieler töten | −150 und sofort 3 Sterne |
| Polizist tötet nicht gesuchten Spieler | Warnung, beim 3. Mal Dienstsperre (siehe [[Waffen und Kampf]]) |

### Fahndungsstufe (Heat)
- Steigt durch beobachtete Verbrechen, Alarme und Angriffe auf Polizisten.
- Sinkt nach etwa 60 Sekunden ohne Sichtkontakt zur Polizei um einen Stern.
- Ab 3 Sternen live auf der Polizeikarte, ab 5 Sternen zusätzlich NPC-Verstärkung.

### Regeln für Seitenwechsel
- Wer unter die Schwelle seines Jobs fällt, verliert ihn sofort und kann erst nach 30 Minuten Spielzeit wieder einsteigen.
- Weg zurück aus dem Minus: Gefängniszeit und Sozialstunden-Jobs geben extra Karma.
- Karma bewegt sich nie von allein, jede Veränderung kommt aus einer Handlung.

### Anfängerschutz
Wer einen neutralen Spieler ohne Fahndung tötet, verliert viel Karma und wird sofort gesucht.

## Legale Seite: Jobs, Polizei und Ärzte

### Zivile Jobs
Jeder Job ist ein kurzes Minispiel mit eigenem Job-Level (höheres Level = schneller und mehr Lohn).

| Job | Ab Stufe | Minispiel |
|---|---|---|
| Hausmeister, Regale einräumen | 0 | Aufgaben im Laden, dient als Tutorial |
| Lieferfahrer | +1 | Pakete mit Zeitlimit zustellen |
| Mechaniker | +1 | Autos reparieren, auch die anderer Spieler |
| Taxifahrer | +1 | NPC- oder Spieler-Fahrgäste transportieren |
| Sozialstunden | −1 und tiefer | Straßenreinigung, wenig Lohn, viel Karma |

### Polizei
Jeder Raub löst einen Alarm aus, der bei allen Polizisten im Dienst auf Karte und Funk erscheint.
- **Ausrüstung:** Taser, Handschellen, Streifenwagen, Schutzweste, nur für Polizisten.
- **Verdienst:** Grundlohn pro Minute im Dienst, Prämie pro Festnahme, 25 % des beschlagnahmten Schwarzgelds.
- **Ränge:** Polizist (+2), Kommissar (+3) mit besseren Fahrzeugen und Kopfgeld-Brett.
- **Gegen Machtmissbrauch:** Nicht gesuchte Spieler dürfen weder festgenommen noch getötet werden (Warnung, beim 3. Mal Dienstsperre; siehe [[Waffen und Kampf]]).
- **NPC-Ersatz:** Unter 2 Spieler-Polizisten pro 10 Spieler rückt NPC-Polizei aus, Stärke nach Fahndungsstufe.

### Ärzte
- Am Boden liegende Spieler wiederbeleben, der Gerettete behält sein Inventar.
- Bezahlung pro Wiederbelebung, Trinkgeld möglich.
- Dürfen jeden wiederbeleben, Angriff auf Ärzte im Einsatz kostet extra Karma.
- Ränge: Arzt (+2), Chefarzt (+3) mit Krankenwagen.

## Illegale Seite: Verbrechen, Schwarzgeld und Reviere

### Verbrechen nach Stufe

| Verbrechen | Ab Stufe | Fahndung | Ablauf |
|---|---|---|---|
| Taschendiebstahl | 0 | 1 Stern | NPCs oder Spieler unbemerkt bestehlen |
| Straßenraub | −1 | 2 Sterne | NPC oder Spieler mit Waffe bedrohen, Bargeld abnehmen |
| Geldautomat knacken | −1 | 2 Sterne | Minispiel, Bargeld fällt heraus |
| Ladenraub | −1 | 2 Sterne | Kasse leeren, stiller Alarm |
| Autoknacken | −1 | 1 Stern | Schloss-Minispiel, beim Hehler verkaufen |
| Juwelier | −2 | 3 Sterne | Vitrinen aufbrechen, Beute abgeben |
| Hauseinbruch | −2 | 3 Sterne | Nur wenn Besitzer online |
| Schmuggel | −2 | 2–4 Sterne | Hehlerware (Kisten, Elektronik, Autoteile) von A nach B, Polizei kann abfangen |
| Lager-Überfall | −3 | 4 Sterne | Lager einer rivalisierenden Crew oder eines Hehlers ausräumen, Crew-Aktion |
| Kopfgeldauftrag | −3 | 3 Sterne | Spieler vom Kopfgeld-Brett ausschalten |

### Raube in Phasen
1. **Ausspähen:** Ziel ansehen, Kameras und Wachen erkennen, Werkzeug besorgen.
2. **Einbruch:** Minispiel, Alarm mit Verzögerung (20 s Kiosk, 5 s Lager).
3. **Flucht:** Beute zur Abgabestelle oder zum Hehler. Wer vorher am Boden liegt, lässt sie fallen.

### Schwarzgeld und Geldwäsche
- Illegale Beute wird zu Schwarzgeld, einem eigenen Kontostand.
- Ausgeben nur beim Hehler und auf dem Schwarzmarkt.
- Geldwäsche: 20–30 % Gebühr und Wartezeit, über Waschsalon oder Haus-Upgrade.
- Bei Festnahme wird mitgeführtes Schwarzgeld beschlagnahmt.

### Crew-Reviere
- Crews ab Stufe −2 erobern Gebiete, indem sie einen Punkt halten.
- Revier bringt passives Schwarzgeld und Hehler-Rabatte.
- Andere Crews können angreifen, Polizeieinsätze senken das Einkommen.

## Am Boden, Festnahme, Gefängnis und Kopfgelder

Niedergeschossene liegen 60 Sekunden am Boden.

| Ausgang | Wer | Folge |
|---|---|---|
| Wiederbelebt | Arzt (oder Crew mit Verbandskasten) | Steht auf, behält alles |
| Festgenommen | Polizist, nur bei Fahndung | Gefängnis, illegale Items und Schwarzgeld weg |
| Erledigt | Gegner | Tot, Items und Teil des Bargelds fallen |
| Ausgeblutet | Niemand | Respawn im Krankenhaus mit Gebühr, Items bleiben liegen |

### Festnahme und Gefängnis
- Festnahme am Boden, getasert oder nach Aufgabe.
- Haft: 1 Minute pro Stern, Aufgeben halbiert.
- Spielbares Gefängnis: Arbeit für Karma, Ausbruch als Minispiel, Befreiung durch Crew (4 Sterne).

### Kopfgeld-Brett
- Spieler setzen Kopfgelder mit eigenem Geld aus (Mindestbetrag, Cooldown).
- Kriminelle ab −3 nehmen Aufträge an, Auftraggeber anonym.
- Polizisten ab +3 sehen automatische Kopfgelder auf Spieler mit 4–5 Sternen.
- Kein Kopfgeld auf Neutrale und Neulinge (erste 2 Spielstunden).
- Das Ziel wird gewarnt, sobald jemand den Auftrag annimmt.

## Häuser mit Upgrades

### Claim und Respawn
1. Spieler claimt ein freies Grundstück.
2. Server lädt die gespeicherte Upgrade-Liste.
3. Basismodell spawnt, dann jedes Upgrade an seinem Andockpunkt.
4. Safe und Lager werden geladen, beim Verlassen wird das Grundstück frei.

Gespeichert wird nur die Upgrade-Liste, nie das Modell.

### Upgrades

| Upgrade | Bereich | Wirkung |
|---|---|---|
| Lagerplatz 1–3 | Lager | Mehr Plätze im Schrank |
| Safe 1–3 | Lager | Plätze, die bei Einbruch sicher sind |
| Verstärkte Fenster | Verteidigung | Einbruch durchs Fenster schwerer |
| Sicherheitstür | Verteidigung | Längeres Schloss-Minispiel |
| Alarmanlage | Verteidigung | Warnt Besitzer und Polizei |
| Kameras | Verteidigung | Einbrecher bekommt sofort Fahndung |
| Zweite Etage | Ausbau | Platz für weitere Upgrades |
| Garage | Ausbau | Fahrzeuge lagern und spawnen |
| Werkbank | Ausbau | Waffen-Mods und Werkzeug herstellen |
| Spawnpunkt | Komfort | Zu Hause starten |
| Büro | Legal, ab +1 | Passives sauberes Einkommen |
| Geheimzimmer | Illegal, ab −2 | Lager, das Polizei bei Razzien nicht findet |
| Geldwäsche-Hinterzimmer | Illegal, ab −2 | Schwarzgeld zu Hause waschen |

### Regeln für Hauseinbrüche
- Nur wenn der Besitzer auf dem Server ist.
- Nur aus dem Lager, nie aus dem Safe, höchstens 30 % pro Einbruch.
- Danach 30 Minuten Schutz, Besitzer wird beim Schloss-Knacken gewarnt.

## Wirtschaft und technischer Aufbau

### Geldarten

| Geldart | Woher | Wofür | Beim Tod / bei Festnahme |
|---|---|---|---|
| Bargeld | Jobs, Polizei- und Arztlohn | Läden, Fahrzeuge, Upgrades | Teil fällt beim Tod |
| Bank | Eingezahltes Bargeld | Wie Bargeld | Sicher |
| Schwarzgeld | Verbrechen | Hehler, Schwarzmarkt, Geldwäsche | Fällt beim Tod, wird beschlagnahmt |

### Geld aus dem Spiel ziehen
- Haus-Upgrades und Fahrzeuge, Geldwäsche- und Krankenhausgebühren, Munition und Werkzeug, Kopfgelder.

### Technische Module (Roblox)
Erster Entwurf, nicht verbindlich. Jedes System wird erst per Steckbrief (Regel S1 in CLAUDE.md) festgelegt.

| Modul | Aufgabe |
|---|---|
| PlayerData (ProfileStore) | Karma, Geldarten, Inventar, Job-Level, Haus-Upgrades, Safe |
| KarmaService | Karma nur über definierte Handlungen, Stufe, Job-Zugang |
| HeatService | Fahndung pro Session, Abbau, Alarme |
| JobService | Grundgerüst für alle Jobs |
| CrimeService | Raub-Phasen, Alarmverzögerung, Beute, Abgabe |
| CombatService | Waffen mit Serverprüfung, Schaden, Am-Boden |
| JusticeService | Festnahme, Haft, Gefängnis, Beschlagnahme |
| BountyService | Kopfgeld-Brett |
| HousingService | Grundstücke, Claim, Zusammenbau, Einbrüche |
| EconomyService | Läden, Hehler, Bank, Geldwäsche |
| NPCPoliceService | NPC-Polizei nach Fahndung und Spieler-Polizisten |

### Sicherheitsregeln gegen Exploits
Siehe Projekt `CLAUDE.md`, Regeln B1–B8.

## Bauplan
Vier Phasen, Details und Checklisten in der [[Roadmap]]: Kern (MVP) → Rollen → Unterwelt → Langzeit.

## Offene Fragen
Siehe [[Current Tasks#Offene Fragen]]. Außerdem: Altersfreigabe-Fragebogen ehrlich ausfüllen, im Spiel „Kopfgeldjagd“ statt „Auftragsmord“ verwenden.
