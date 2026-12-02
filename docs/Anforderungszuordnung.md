# Anforderungszuordnung

Welche Anforderung aus dem Aufgabenblatt wo umgesetzt ist und welcher Test sie prüft. Alle Tests laufen mit `./gradlew test` und bei jedem Push in GitHub Actions.

## 1. Fachlicher Mindestumfang

| Anforderung | Umsetzung | Fundstelle | Test |
|---|---|---|---|
| Mindestens 3 zusammenhängende Anwendungsfälle | Kader verwalten, Aufstellung erstellen, Spiel abschließen | `KaderService`, `AufstellungService`, `SpielabschlussService` | siehe Abschnitt 2 |
| Mindestens 3 Tabellen mit Primärschlüssel, mindestens 2 Fremdschlüssel | `spieler`, `spiel`, `aufstellung`; `aufstellung.spiel_id` und `aufstellung.spieler_id` sind Fremdschlüssel | `src/main/resources/db/schema.sql`, `docs/Datenmodell.md` | alle Datenbanktests bauen das Schema auf |
| Anlegen | Spieler anlegen, Spiel planen, Aufstellung speichern | `SpielerRepository.einfuegen`, `SpielRepository.einfuegen`, `AufstellungRepository.einfuegen` | `KaderDatenbankTest.neuerSpielerWirdGespeichertUndIstNichtGesperrt` |
| Lesen | Kader, Spiele, Aufstellung anzeigen | `SpielerRepository.alle` / `finde`, `SpielRepository.alle` / `finde`, `AufstellungRepository.zuSpiel` | `AufstellungDatenbankTest.gueltigeAufstellungWirdGespeichertUndSpielWirdAufgestellt` |
| Ändern | Spieler ändern, Spielstatus und Ergebnis setzen, Sperre setzen | `SpielerRepository.aendern`, `SpielRepository.statusSetzen` / `ergebnisSetzen`, `SpielerRepository.sperreSetzen` | `SpielabschlussDatenbankTest.abschlussMitRoterKarteSpeichertErgebnisUndSperrtDenSpieler` |
| Löschen (nur unreferenzierte Datensätze) | Spieler löschen, abgelehnt wenn er in einer Aufstellung steht | `KaderService.loeschen`, `SpielerRepository.istInAufstellung` / `loeschen` | `KaderDatenbankTest.spielerInEinerAufstellungWirdNichtGeloescht` |
| Mindestens 1 parametrisierte Suche | Spieler nach Name (`LOWER(name) LIKE ?`) oder Position (`position = ?`), Spiele nach Zeitraum | `SpielerRepository.sucheNachName` / `sucheNachPosition`, `SpielRepository.sucheNachDatum` | `KaderDatenbankTest.neuerSpielerWirdGespeichertUndIstNichtGesperrt` (sucht nach „muster“) |
| Transaktion mit mindestens 2 Schreibschritten | Aufstellung: 14 Zeilen und Spielstatus. Spielabschluss: Ergebnis, Status, rote Karte, Sperre | `Datenbank.inTransaktion`, `AufstellungService.erstellen`, `SpielabschlussService.abschliessen` | `AufstellungDatenbankTest`, `SpielabschlussDatenbankTest` |
| Rollback bei Fehler | Bei jeder Exception `rollback()`, danach `DatenbankException` | `Datenbank.inTransaktion` | `AufstellungDatenbankTest.scheitertDerStatusSchreibenWirdAllesZurueckgenommen`, `SpielabschlussDatenbankTest.scheitertDasSetzenDerSperreWirdAllesZurueckgenommen` |
| Mindestens 5 Testdatensätze je Tabelle, per Skript | 16 Spieler, 6 Spiele, 28 Aufstellungszeilen | `src/main/resources/db/testdaten.sql` | `DatenbankTest` lädt sie vor jedem Datenbanktest |

## 2. Normal- und Fehlerfälle je Anwendungsfall

Ausgangslage ist immer der Bestand aus `testdaten.sql`.

### Anwendungsfall 1: Kader verwalten

| Art | Ausgangslage | Aktion | Erwartetes Ergebnis | Test |
|---|---|---|---|---|
| Normalfall | 16 Spieler, Trikotnummer 7 ist frei | Spieler „Max Muster“, Mittelfeld, Nummer 7 anlegen | „OK“, 17 Spieler, Suche nach „muster“ findet ihn, nicht gesperrt | `KaderDatenbankTest.neuerSpielerWirdGespeichertUndIstNichtGesperrt` |
| Fehlerfall | Trikotnummer 1 ist vergeben | Spieler „Doppelt“ mit Nummer 1 anlegen | Abgelehnt, weiterhin 16 Spieler | `KaderDatenbankTest.vergebeneTrikotnummerWirdAbgelehntUndBestandBleibtGleich` |
| Fehlerfall | Spieler 1 steht in einer Aufstellung | Spieler 1 löschen | Abgelehnt, Spieler 1 ist noch vorhanden | `KaderDatenbankTest.spielerInEinerAufstellungWirdNichtGeloescht` |
| Grenzfall | – | Trikotnummer 0, 100 oder -1 prüfen | Abgelehnt (erlaubt sind 1 bis 99) | `SpielerRegelnTest.trikotnummerAusserhalbVon1Bis99WirdAbgelehnt` |
| Normalfall (Regel) | – | Gültigen Namen und Nummer prüfen | Akzeptiert | `SpielerRegelnTest.gueltigerSpielerWirdAkzeptiert` |

### Anwendungsfall 2: Aufstellung erstellen

| Art | Ausgangslage | Aktion | Erwartetes Ergebnis | Test |
|---|---|---|---|---|
| Normalfall | Spiel 3 ist „geplant“ | Start 1, 3, 4, 5, 6, 8, 9, 10, 11, 13, 14, Bank 2, 7, 12 | „OK“, 14 Zeilen gespeichert, Spiel 3 ist „aufgestellt“ | `AufstellungDatenbankTest.gueltigeAufstellungWirdGespeichertUndSpielWirdAufgestellt` |
| Fehlerfall | Spieler 16 ist am Spieltag gesperrt | Dieselbe Aufstellung, Bank 2, 7, 16 | Abgelehnt, 0 Zeilen, Spiel 3 bleibt „geplant“ | `AufstellungDatenbankTest.gesperrterSpielerFuehrtZurAblehnungOhneGespeichertesErgebnis` |
| Fehlerfall (Rollback) | Spiel 3 ist „geplant“ | Gültige Aufstellung, Statuswechsel scheitert absichtlich | `DatenbankException`, 0 Zeilen, Spiel 3 bleibt „geplant“ | `AufstellungDatenbankTest.scheitertDerStatusSchreibenWirdAllesZurueckgenommen` |
| Grenzfall | – | Nur 10 Startspieler | Abgelehnt | `AufstellungsRegelnTest.zehnStartspielerWerdenAbgelehnt` |
| Fehlerfall | – | 11 Startspieler ohne Torwart | Abgelehnt | `AufstellungsRegelnTest.aufstellungOhneTorwartWirdAbgelehnt` |
| Fehlerfall | – | Gesperrter Spieler auf der Bank | Abgelehnt | `AufstellungsRegelnTest.gesperrterSpielerAufDerBankWirdAbgelehnt` |
| Normalfall (Regel) | – | Gültige Aufstellung prüfen | Akzeptiert | `AufstellungsRegelnTest.gueltigeAufstellungWirdAkzeptiert` |

### Anwendungsfall 3: Spiel abschließen

| Art | Ausgangslage | Aktion | Erwartetes Ergebnis | Test |
|---|---|---|---|---|
| Normalfall | Spiel 2 (29.11.2026) ist „aufgestellt“, Spieler 5 steht in der Aufstellung | Ergebnis 0:3, rote Karte für Spieler 5 | „OK“, Spiel „abgeschlossen“ mit 0:3, rote Karte gespeichert, Spieler 5 gesperrt bis 06.12.2026 | `SpielabschlussDatenbankTest.abschlussMitRoterKarteSpeichertErgebnisUndSperrtDenSpieler` |
| Fehlerfall (Rollback) | wie oben | Gleicher Abschluss, Setzen der Sperre scheitert absichtlich | `DatenbankException`, Spiel bleibt „aufgestellt“ ohne Tore, keine rote Karte, keine neue Sperre | `SpielabschlussDatenbankTest.scheitertDasSetzenDerSperreWirdAllesZurueckgenommen` |
| Grenzfall | – | Negative Toranzahl | Abgelehnt | `AbschlussRegelnTest.negativeToreWerdenAbgelehnt` |
| Fehlerfall | – | Rote Karte für Spieler, der nicht in der Aufstellung steht | Abgelehnt | `AbschlussRegelnTest.roteKarteNurFuerSpielerDerAufstellung` |

## 3. Qualitätsanforderungen

| Anforderung | Umsetzung | Fundstelle | Nachweis |
|---|---|---|---|
| Trennung Bedienung, Fachlogik, Datenzugriff | Pakete `ui`, `logik`, `daten`, `modell` | `src/main/java/de/hsw/spieltag/` | README, Abschnitt Aufbau |
| Ungültige Eingaben | Text statt Zahl, falsches Datum, unbekannte Position: Meldung und erneute Abfrage | `Konsole.zahl`, `zahlenListe`, `datum`, `position` | Demo in der README |
| Fehlende Datensätze | z. B. „Spieler 99 nicht gefunden.“ als fachliche Ablehnung | `KaderService`, `AufstellungService`, `SpielabschlussService` | Demo |
| Fachliche Ablehnung vs. technischer Fehler | Ablehnung ist ein Rückgabewert `Ergebnis.Abgelehnt`, technischer Fehler ist eine `DatenbankException` | `Ergebnis`, `DatenbankException` | Tests prüfen `Ergebnis.Abgelehnt` bzw. `assertThrows(DatenbankException.class, …)` |
| Datenbank nicht erreichbar | Meldung „Technischer Fehler … Es wurde nichts geändert.“ | `Konsole.starten` (fängt `DatenbankException`), beim Programmstart `Main` | Rollback-Tests |
| Ressourcen schließen | `Connection`, `PreparedStatement` und `ResultSet` immer in try-with-resources | `Datenbank.lesen` / `inTransaktion`, alle Repositories | Code |
| Mindestens 12 Tests, davon mindestens 6 mit Datenbank | 16 Tests: 8 Unit-Tests der Regeln, 8 Datenbanktests | `src/test/java` | `./gradlew test` |
| Tests unabhängig vom eigenen Datenbestand | Jeder Datenbanktest bekommt eine eigene H2-Datenbank im Arbeitsspeicher und lädt `schema.sql` und `testdaten.sql` | `DatenbankTest` | GitHub Actions |
| Reproduzierbare Messung | Aufstellung speichern: einzeln gegen Batch, 7 Läufe, Median | `AufstellungMessung`, `./gradlew messung` | `docs/Messung-und-Refactoring.md` |
| Refactoring mit Vorher-Nachher | Doppelter Code in `SpielerRepository` in `lesen` und `abbilden` zusammengeführt | `SpielerRepository`, Pull Request #5 | `docs/Messung-und-Refactoring.md`, dieselben Tests vorher und nachher grün |
| GitHub Actions | Build und alle Tests bei jedem Push und Pull Request auf `main`, H2 als Gradle-Abhängigkeit | `.github/workflows/build.yml` | Tab „Actions“ auf GitHub |
