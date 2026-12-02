# Projektsteckbrief: Spieltag und Aufstellung

**Team:** Florian Klass, Tim, Julian Drews · Modul Fortgeschrittene Programmierung (HSW)

## Problem

Trainer im Amateurfußball planen ihre Aufstellungen oft auf Papier oder im Gruppenchat. Dabei passieren Fehler: Ein gesperrter Spieler wird aufgestellt, ein Torwart fehlt, oder nach einer roten Karte wird die Sperre vergessen. Solche Fehler fallen oft erst am Spieltag auf und können zu Strafen durch den Verband führen.

## Zielgruppe

Trainer und Betreuer einer Amateurmannschaft, die ihren Kader und ihre Spiele an einem Rechner verwalten.

## Nutzen

- Ungültige Aufstellungen werden vor dem Spiel erkannt und abgelehnt, mit verständlichem Grund.
- Rote Karten führen automatisch zu einer Sperre, die bei der nächsten Aufstellung beachtet wird.
- Kader, Spiele, Aufstellungen und Sperren sind dauerhaft gespeichert und jederzeit abrufbar.

## Anwendungsfälle und zentrale Fachregeln

**1. Kader verwalten**
Spieler anlegen, anzeigen, suchen (nach Name oder Position), ändern und löschen.
- Name ist Pflicht, höchstens 100 Zeichen.
- Trikotnummer zwischen 1 und 99, im Kader eindeutig.
- Ein Spieler, der in einer Aufstellung steht, kann nicht gelöscht werden.

**2. Aufstellung erstellen**
Für ein geplantes Spiel 11 Startspieler und beliebig viele Bankspieler festlegen.
- Das Spiel muss den Status „geplant“ haben.
- Genau 11 Startspieler, mindestens einer davon Torwart.
- Kein Spieler doppelt, kein Spieler am Spieltag gesperrt.
- Aufstellungszeilen und Spielstatus („aufgestellt“) werden gemeinsam in einer Transaktion gespeichert.

**3. Spiel abschließen**
Ergebnis eintragen und rote Karten vergeben.
- Das Spiel muss den Status „aufgestellt“ haben.
- Tore dürfen nicht negativ sein.
- Rote Karten nur für Spieler aus der Aufstellung dieses Spiels.
- Eine rote Karte sperrt den Spieler bis 7 Tage nach dem Spieldatum (bewusste Vereinfachung).
- Ergebnis, Status, rote Karten und Sperren werden gemeinsam in einer Transaktion gespeichert.

## Dauerhaft gespeicherte Daten

H2-Datenbank in einer lokalen Datei, drei Tabellen:

- **spieler:** Name, Position, Trikotnummer, gesperrt bis
- **spiel:** Gegner, Datum, Status, eigene Tore, Gegentore
- **aufstellung:** verbindet Spiel und Spieler (2 Fremdschlüssel), mit Rolle (Start/Bank) und roter Karte

## Wichtige Fehlerfälle

| Fehlerfall | Verhalten |
|---|---|
| Ungültige Eingabe (Text statt Zahl, falsches Datum, unbekannte Position) | Meldung und erneute Abfrage, kein Absturz |
| Fehlender Datensatz (Spieler- oder Spiel-ID gibt es nicht) | Fachliche Ablehnung mit Grund |
| Verletzte Fachregel (z. B. gesperrter Spieler, Nummer vergeben) | Fachliche Ablehnung mit Grund, nichts gespeichert |
| Fehler in einem Schreibschritt einer Transaktion | Rollback, Datenbestand unverändert |
| Datenbank nicht erreichbar | Meldung „Technischer Fehler … Es wurde nichts geändert.“ |

## Aufgabenverteilung (laut Git-Verlauf)

- **Julian:** Gradle-Projekt, GitHub Actions, Transaktionshilfe und Testbasis, Anwendungsfall 1, Konsole, README
- **Florian:** SQL-Skripte für Schema und Testdaten, Anwendungsfall 2, Refactoring
- **Tim:** Modellklassen, Repositories, Anwendungsfall 3, Messung
