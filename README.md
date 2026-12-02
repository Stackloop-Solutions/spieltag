# Spieltag und Aufstellung

Konsolenanwendung für Amateurfußballvereine: Der Trainer verwaltet den Kader, erstellt Aufstellungen und schließt Spiele ab. Ungültige Aufstellungen werden verhindert (gesperrte Spieler, fehlender Torwart, falsche Anzahl), rote Karten sperren Spieler automatisch.

Projekt von Florian, Tim und Julian im Modul Fortgeschrittene Programmierung (HSW).

## Voraussetzungen

- JDK 21 oder neuer (getestet mit 21 in GitHub Actions und lokal mit neueren Versionen). Das Aufgabenblatt nennt Java 25; der Code nutzt nur Sprachmittel bis Java 21 (Records, sealed interface, switch mit Pfeil) und läuft deshalb auch mit Java 25.
- Git
- Internetzugang beim ersten Start (Gradle lädt die Abhängigkeiten, darunter H2 und JUnit)

Eine Datenbank muss nicht installiert werden. H2 läuft eingebettet und legt die Datei `daten/spieltag.mv.db` selbst an.

## Datenbank

**Wahl:** H2, eingebettet. Gründe: keine Installation nötig, dauerhafte Speicherung in einer lokalen Datei, und in GitHub Actions läuft sie ohne zusätzlichen Service-Container.

**Version:** H2 `2.3.232`, festgelegt in `build.gradle` (`runtimeOnly 'com.h2database:h2:2.3.232'`). Anwendung, lokale Tests und CI verwenden dieselbe Version.

**JDBC-Konfiguration** (in `daten/Datenbank.java`):

| Verwendung | JDBC-URL | Benutzer / Passwort |
|---|---|---|
| Anwendung | `jdbc:h2:file:./daten/spieltag` | `sa` / leer |
| Tests und Messung | `jdbc:h2:mem:<zufällige UUID>;DB_CLOSE_DELAY=-1` | `sa` / leer |

Testdaten und Anwendungsdaten sind damit getrennt: Die Tests schreiben nie in die Datei der Anwendung.

**SQL-Skripte und Reihenfolge:**

1. `src/main/resources/db/schema.sql`: legt die drei Tabellen an (`CREATE TABLE IF NOT EXISTS`, darf mehrfach laufen, löscht keine Daten).
2. `src/main/resources/db/testdaten.sql`: 16 Spieler, 6 Spiele, 28 Aufstellungszeilen. Nur auf einer leeren Datenbank ausführen, weil die IDs in der Reihenfolge der Zeilen entstehen.

Es gibt keine Änderungsskripte. Das Datenmodell ist in [docs/Datenmodell.md](docs/Datenmodell.md) beschrieben.

**Testzustand wiederherstellen:**

- Anwendung: Ordner `daten/` löschen und neu starten. Die Anwendung erkennt die leere Datenbank, legt das Schema an und lädt die Testdaten.
- Tests: Nichts zu tun. Jeder Datenbanktest erzeugt vorher eine eigene, frische Datenbank im Arbeitsspeicher und führt beide Skripte aus.

## Starten

```
./gradlew run          (Windows: gradlew.bat run)
```

Alternativ in IntelliJ `src/main/java/de/hsw/spieltag/Main.java` mit dem grünen Pfeil starten.

Beim ersten Start ist die Datenbank leer. Die Anwendung baut dann das Schema auf und lädt die Testdaten (siehe Abschnitt Datenbank).

## Tests

```
./gradlew test         (Windows: gradlew.bat test)
```

16 Tests: 8 Unit-Tests der Fachregeln ohne Datenbank und 8 Datenbanktests, darunter je ein Rollback-Test für Aufstellung und Spielabschluss. Der Testbericht liegt danach unter `build/reports/tests/test/index.html`.

## Messung

```
./gradlew messung
```

Vergleicht das Speichern einer Aufstellung mit einem SQL-Aufruf pro Zeile gegen einen Batch. Fragestellung, Vorgehen und Ergebnis stehen in [docs/Messung-und-Refactoring.md](docs/Messung-und-Refactoring.md).

## Demo in 3 Schritten

Nach `./gradlew run` im Menü (vorher `daten/` löschen, damit die Testdaten frisch sind):

1. **Kader verwalten:** `2` (Spieler anlegen), Name `Max Muster`, Position `Mittelfeld`, Nummer `7` ergibt „OK“. Dann noch einmal `2` mit Nummer `7` ergibt „Abgelehnt: Die Trikotnummer 7 ist schon vergeben.“
2. **Aufstellung erstellen:** `8`, Spiel `3`, Startspieler `1, 3, 4, 5, 6, 8, 9, 10, 11, 13, 14`, Bank `2, 7, 16` ergibt „Abgelehnt“, weil Hannes Roth (16) am Spieltag gesperrt ist. Noch einmal mit Bank `2, 7, 12` ergibt „OK“.
3. **Spiel abschließen:** `9`, Spiel `3`, Tore `2` und `1`, rote Karte für `5` ergibt „OK“. Mit `1` (Kader anzeigen) steht Nico Schulz jetzt als gesperrt bis 13.12.2026 in der Liste.

Hinweis zur Suche (`3`): Zuerst `1` (Name) oder `2` (Position) eingeben, danach den Suchbegriff.

## Aufbau

| Paket | Aufgabe |
|---|---|
| `ui` | Konsole: Ein- und Ausgabe, kein SQL, keine Fachregeln |
| `logik` | Fachregeln und Anwendungsfälle, Transaktionen |
| `daten` | JDBC-Zugriff mit PreparedStatement, Transaktionshilfe, SQL-Skripte laden |
| `modell` | Records und Enums (Spieler, Spiel, Aufstellungszeile) |
| `messung` | Messprogramm zur Aufstellung |

Fachliche Ablehnungen (zum Beispiel gesperrter Spieler) sind ein normaler Rückgabewert (`Ergebnis.Abgelehnt`). Technische Fehler (zum Beispiel Datenbank nicht erreichbar) sind eine `DatenbankException`. Beim technischen Fehler wird die Transaktion zurückgenommen.

## Dokumente

- Projektsteckbrief: [docs/Projektsteckbrief.md](docs/Projektsteckbrief.md)
- Datenmodell: [docs/Datenmodell.md](docs/Datenmodell.md)
- Anforderungszuordnung: [docs/Anforderungszuordnung.md](docs/Anforderungszuordnung.md)
- Messung und Refactoring: [docs/Messung-und-Refactoring.md](docs/Messung-und-Refactoring.md)
- Quellen und KI-Hinweise: [docs/KI-und_Quellen.md](docs/KI-und_Quellen.md)
