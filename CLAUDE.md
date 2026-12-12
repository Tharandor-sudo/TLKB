# Haushalts-Navigator 2032 – Projektgedächtnis für Claude Code

Diese Datei liest Claude Code bei jedem Start. Sie hält fest, was das Team entschieden hat und warum.
Wer eine Entscheidung ändert, trägt das hier ein (mit Datum), damit alle denselben Stand haben.

## Worum es geht

Projektarbeit (Leistungsnachweis 2, CAS AI in Product Management HS 26, Gruppe 1).
Fiktive Thurlindner Kantonalbank (TLKB). Die Individualbesteuerung gilt ab 1.1.2032.
Das Tool erstellt jeden Monat eine Anrufliste für die Kampagne «Fitness-Check 2032»:
14 Spezialisten, rund 200 Beratungen pro Monat, 3'000 Kandidaten pro Monat.
Pitch vor der Geschäftsleitung: 12.12.2026. Alle Daten sind frei erfunden.

## So arbeiten wir mit Claude

- Antworten auf Deutsch, in einfacher Sprache, ohne Fachjargon.
- Nichts über eine Datei behaupten, die nicht geöffnet wurde: zuerst nachschauen, dann antworten.
- Ist eine Anfrage mehrdeutig: nachfragen, statt die wahrscheinlichste Variante zu wählen.
- Zahlen nur aus Rechnungen auf den Daten, nicht aus dem Gedächtnis.
- Nach jeder Änderung an Modell oder Regeln: `python modell/trainieren.py` laufen lassen und die Kontrollwerte prüfen.

## Dateien

- `index.html` – der Navigator (eine Datei, läuft im Browser, Daten bleiben im Browser).
- `modell/trainieren.py` – rechnet beide Modelle und setzt Werte und Demo-Daten in `index.html` ein.
- `modell/parameter.json` – die gespeicherten Modellwerte.
- `daten/TLKB_Datensatz2_Testwelle.csv` – Testwelle, 3'000 Haushalte (Lerndaten).
- `daten/demo_testhaushalte.csv` – die 900 Testhaushalte ohne Ergebnis (Demo-Datei).

Die Werte in `index.html` (Zeile `const PARAMS = …`) und die Demo-Daten nie von Hand ändern,
immer über `modell/trainieren.py`.

## Entscheidungen (Stand 01.12.2026)

| Nr. | Thema | Entscheidung | Grund |
|---|---|---|---|
| 1 | Liste | Alle Kandidaten gerankt, Marke dort, wo das Ziel an Terminen erwartet erreicht ist; Ziel verschiebbar | 200 Beratungen brauchen rund 380 Anrufe, nicht 200 |
| 2 | Haushaltstyp | Entfällt im Tool | Die Bank hat die 13 Spalten für die Typen im Betrieb nicht; ohne Typ sortiert die Liste gleich gut |
| 2b | Gespräch | Richtet sich nach der Richtung des geschätzten Deltas | Ersetzt den Leitfaden pro Typ |
| 3 | Betroffenheit | Nur wer geschätzt ≥ +500 CHF mehr zahlt; Sortierung nach Chance × Delta | Auftrag: Beratung für die, die mehr zahlen |
| 4 | Weniger-Zahler | Rubrik «Information statt Beratung» (Delta ≤ −500), strikt getrennt von der Anrufliste | Rentner gewinnen, wollen aber kaum Beratung |
| 4b | Kaum Änderung | Zwischen −500 und +500: fallen heraus | Auftragsblatt |
| – | Konkubinat | Fällt heraus | Wird schon heute einzeln besteuert |
| 5 | Rückmeldung | Ergebnis-Spalte und Export im MVP; Vergleichsgruppe (zufälliger Anteil) als Antrag für den Pilot | MVP einfach halten, Wirkung im Pilot sauber messen |
| 6 | Form | Webseite, Rechnung im Browser | Datenschutz: Kundendaten verlassen den Computer nicht |
| 7 | Nutzen | Über besser eingesetzte Beratungszeit (nicht über eingesparte Kontakte) | Anrufzahl bleibt fast gleich; Gewinn: Beratungen landen bei den Richtigen |
| 8 | Hypothek, Depot | Nicht für die Sortierung; Anzeige: Hypothek ja/nein, Depot in Stufen (<50'000 / 50'000–250'000 / >250'000) | Bringen der Liste nichts; Vermögensdaten sparsam; «nicht nach Vermögen sortieren» |
| 9a | Unsicherheit | Delta mit Bandbreite gut sichtbar; dem Kunden nie eine geschätzte Zahl nennen | Schätzung liegt bei Einzelfällen auch in der Richtung falsch |
| 9b | Kanton | Nur Bundessteuer, klar beschriftet; Kanton als offener Punkt im Pitch | Kanton Thurlinden hat noch nicht entschieden |
| 10 | Kanal | Immer Telefon für die Anrufliste; Information per Brief oder E-Banking | Kanal in der Testwelle per Los zugeteilt: Telefon klar am besten |
| 11 | Beraterkontakte | Nicht für die Sortierung, nur Anzeige | Sonst werden Kunden ohne bisherigen Kontakt benachteiligt; Ursache/Wirkung unklar |
| 13 | Demo | Die 900 echten Testhaushalte; Modelle nur auf 70 % gelernt | Ehrliche Demo |
| – | Regressionszahlen | Die der Musterlösung 4 (nachrechenbar) | Auftragsblatt nennt abweichende Zahlen (165, 450/Kind, 620), die sich nicht nachrechnen lassen |
| – | Vergleich im Pitch | «Rund 380 Anrufe statt rund 1'130 Kontakte» (zufällig, gemischte Kanäle) | Teamentscheid; Reserve-Antwort: zufällig, alle per Telefon ≈ 870 |
| – | Block 2 und 3 | Namen, Deutungen und Sätze der Musterlösungen 2 und 3 gelten als unsere | Teamentscheid |
| 14 | Angebote (27.11.2026) | Pro Haushalt passende Bankangebote als Hilfe für die Beratung; nie am Telefon. Telefonskript nur mit Halbsatz «…, zum Beispiel bei der Vorsorge oder beim Sparen.» | Termin-Chance schützen; Schätzung unsicher; Anlagen brauchen Eignungsprüfung |
| 14b | Ort der Angebote | Leitfaden, Teil «Beratung vorbereiten»: Haushalte mit «Termin vereinbart» (Umschaltung auf alle); Knopf in der Anrufliste; keine Spalte, nichts im Export | Anrufer sieht keine Produkte; Vermögensdaten bleiben im Browser |
| 14c | Regeln | R1 Lohn → Säule 3a; R2 Anteil 0–20 % → 3a zweite Person; R3 Anteil 0 % → Vorsorge Person ohne Einkommen; R4 Hypothek → Hypothek / indirekte Amortisation; R5 Delta > 1'500 und Alter ≥ 45 → PK-Einkauf; R6 Depot ≥ 50'000 → Anlageberatung; R7 Kinder und Depot < 50'000 → Fondssparplan. Reihenfolge R2, R3, R1, R5, R4, R6, R7, höchstens 3. Feste Regeln, kein Modell, ändern den Rang nicht | Nachvollziehbar; keine Daten zu Abschlüssen |
| 15 | Vormonat (01.12.2026) | Wer in einem früheren Monat «Termin» oder «kein Interesse» hatte, kommt nicht mehr auf die Liste (eigener Teil im Balken); «nicht erreicht» bleibt. Quelle: Einträge im Browser oder eingelesene Anrufliste des Vormonats (neuere Einträge im Browser bleiben). Export enthält dafür `eingetragen_am` und die früher erreichten Haushalte | Blatt «Von der Analyse zum Tool»: Rückmeldungen aus dem Vormonat gehören zu den Eingangsdaten; sonst stimmt die Marke nicht |
| 16 | Prüfung beim Einlesen (01.12.2026) | Doppelte Haushalte zählen einmal. Nicht bewertet: Zivilstand unbekannt, Anteil ausserhalb 0–50 %, Lohn/Rente negativ, unter 1'000 (aber > 0) oder über 100'000 CHF im Monat, Kinder nicht ganzzahlig 0–10. Depot unter 1'000 CHF gilt als unklar und wird nicht verwendet. Gründe werden gezählt angezeigt | Grenzen aus der bereinigten Testwelle (kleinster Lohn 2'421, kleinste Rente 1'416, kleinstes Depot 5'000); Fehlerarten aus der Bereinigung |
| 17 | Wirkung (01.12.2026) | Nach dem Fitness-Check («Beratung vorbereiten»): Beratung abgeschlossen ja/nein und Bundessteuer laut Unterlagen in 3 Stufen (≥ 500 mehr / kaum / ≥ 500 weniger), nie ein Frankenbetrag. Management-Übersicht: Abschlüsse pro 200 Anrufe (zufällig ≈ 36) und Anteil «bei den Richtigen» (Erwartung gut 9 von 10) | Messgrösse aus dem Blatt und eigener Nutzen-Satz (Entscheid 7) |
| 18 | Aufteilung (01.12.2026) | Kein «Team festlegen»: Die Liste bis zur Marke wird reihum (Schlangenreihenfolge) auf alle Berater verteilt, die sich in diesem Browser angemeldet haben; meldet sich ein weiterer an, wird neu aufgeteilt. Unter der Anmeldung: Häkchen «Nur meine Haushalte» (Filter und Export: bis zur Marke nur die eigenen, nach der Marke alle) und die Namen der Aufteilung (Klick entfernt einen Namen). Export pro Person über das Häkchen | Blatt: 14 Spezialisten arbeiten die Liste ab; Wunsch: Aufteilung hängt an der angemeldeten Person |
| 14d | Formulierung | Pro Angebot eine Einstiegsfrage; «Nicht tun»: erst Steuer rechnen, keine geschätzte Zahl, Anlagen erst nach Anlegerprofil, Karte ist Vorschlag | Gespräch öffnen statt verkaufen |

## Kennzahlen (geprüft)

- Steuer-Delta: Startwert −432; je 1'000 CHF Lohn +145; je 1'000 CHF Rente +102; je Prozentpunkt Anteil tieferes Einkommen −49; Kind −16; Alter −1. Mittlerer Fehler 583 CHF; 8 von 10 Fehlern zwischen −918 und +900.
- Anrufliste: rund 380 Anrufe für 200 Termine pro Monat (Spanne etwa 300–400 über 6 Aufteilungen), statt rund 1'130 Kontakte bei zufälliger Auswahl.
- Mit Liste gehen gut 9 von 10 Beratungen an Haushalte, die wirklich ≥ 500 CHF mehr zahlen, statt rund die Hälfte: 70–90 Beratungen pro Monat mehr bei den Richtigen.
- Nutzen-Szenarien (Annahme 120 CHF pro Stunde; 60 / 90 / 120 Minuten pro Beratung): ≈ 100'000–130'000 / 150'000–195'000 / 200'000–260'000 CHF pro Jahr an besser eingesetzter Beratungszeit. Keine Einsparung auf dem Konto.
- Demo (900 Haushalte): Anrufliste 215, Information 391, kaum Änderung 176, Konkubinat 118; Marke bei Rang 115 für 60 Termine.

## Offene Punkte

- Tabelle «Von der Analyse zum Tool» und Folien für den Pitch (Botschaften vom Team noch zu bestätigen).
- Pilot: gemeinsame Ablage der Ergebnisse für 14 Spezialisten (heute speichert jeder Browser für sich). Betrifft auch die Aufteilung (Entscheid 18): Sie kennt nur die Berater, die sich im selben Browser angemeldet haben.
- Pilot: Vergleichsgruppe (z. B. 10 % zufällig gezogene Mehrzahler) beantragen.
- Kantons- und Gemeindesteuer nachziehen, sobald der Kanton entscheidet.
- Team bestätigen: Depot löst neu Angebote aus (R6, R7), ändert die Nutzung aus Entscheid 8 (Rang bleibt unberührt).
- Grenzen der Angebots-Regeln (20 %, 1'500 CHF, 45 Jahre, 50'000 CHF) von Team oder Vorsorge-Fachperson prüfen. Demo (215 Haushalte auf der Liste): R1 auf allen Karten, R3 auf 187; Depot ≥ 50'000 trifft auf 201 zu.
- Pilot: pro Angebot festhalten, was daraus wurde (nicht angesprochen / kein Interesse / Interesse / abgeschlossen); Übersicht nur mit Summen, ohne Haushalt-Nummern. Braucht gemeinsame Ablage und Vergleichsgruppe.
- Pilot: prüfen, ob die Termin-Quote mit dem neuen Halbsatz im Telefonskript gleich bleibt.
- Team klären: Die «Chance Termin» ist auf `beratung_abgeschlossen` der Testwelle gelernt (17,8 % Ja). Seit Entscheid 17 werden Termin und Abschluss getrennt erfasst.
- Team klären: Das Blatt nennt «Abschlüsse pro 200 Termine» und «19 von 100»; der Navigator zeigt Abschlüsse pro 200 Anrufe und rechnet mit 17,8 %.
- Beispieldaten der Management-Übersicht: 65 Termine aus 304 Anrufen (21 %) liegen weit unter der Erwartung mit Liste (rund 52 %); Abschlüsse dort 34 pro 200 Anrufe, also unter dem Vergleichswert 36. Vor dem Pitch anpassen oder bewusst so lassen.
- Pilot: Modell mit den gesammelten Ergebnissen (Entscheid 17) neu lernen («Das Modell lernt weiter»).
