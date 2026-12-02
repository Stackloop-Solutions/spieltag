# Messung und Refactoring

## Teil 1: Messung

### Fragestellung

Anwendungsfall 2 (Aufstellung erstellen) speichert pro Aufstellung 14 Zeilen in der Tabelle `aufstellung`. Die Anwendung schickt dafür einen SQL-Aufruf pro Zeile.

**Frage:** Wird das Speichern schneller, wenn alle Zeilen einer Aufstellung in einem einzigen Batch an die Datenbank gehen?

### Messgröße

- Gesamtzeit in Millisekunden für das Speichern von 200 Aufstellungen, gemessen mit `System.nanoTime()`.
- Zusätzlich die Zahl der SQL-Aufrufe je Aufstellung: 14 (einzeln) gegenüber 1 (Batch).

### Testdaten

- Frische H2-Datenbank im Arbeitsspeicher pro Durchgang, aufgebaut aus `schema.sql` und `testdaten.sql`.
- Zusätzlich 200 Spiele („Messgegner 0“ bis „Messgegner 199“). Sie werden vor dem Start der Zeitmessung angelegt und nicht mitgemessen.
- Jede Aufstellung hat dieselben 14 Zeilen: 11 Startspieler (IDs 1, 3, 4, 5, 6, 8, 9, 10, 11, 13, 14) und 3 Bankspieler (IDs 2, 7, 12).

### Vorgehen

Programm: `src/main/java/de/hsw/spieltag/messung/AufstellungMessung.java`, Start mit `./gradlew messung`.

1. Für jede Variante eine eigene, frische Datenbank anlegen und die 200 Spiele einfügen (nicht gemessen).
2. Zeitmessung starten. Für jedes der 200 Spiele die Aufstellung in einer eigenen Transaktion speichern:
   - **einzeln:** `AufstellungRepository.einfuegen` je Zeile, also 14 `executeUpdate`-Aufrufe,
   - **Batch:** `AufstellungRepository.einfuegenGesammelt`, also 14 × `addBatch` und 1 × `executeBatch`.
3. Zeitmessung beenden.
4. Insgesamt 8 Durchgänge. Der erste wärmt die JVM auf und wird verworfen. Aus den übrigen 7 wird der Median gebildet, damit einzelne Ausreißer das Ergebnis nicht verfälschen.

### Ergebnis

Umgebung: Java 27.0.1.1, macOS, H2 2.3.232 im Arbeitsspeicher, 7 Läufe (Median)

| Variante | SQL-Aufrufe je Aufstellung | Median Gesamtzeit für 200 Aufstellungen |
|---|---|---|
| einzeln | 14 | 14,1 ms |
| Batch | 1 | 14,3 ms |

### Bewertung

Beide Varianten sind praktisch gleich schnell. Der Batch bringt hier keinen messbaren Vorteil. Die Datenbank läuft im selben Prozess im Arbeitsspeicher, es gibt also keine Netzwerk-Rundreise, die ein Batch einsparen könnte. Bei einem Datenbankserver über das Netzwerk wäre ein Unterschied zu erwarten.

Die Anwendung bleibt deshalb beim einfacheren Einzelaufruf. Eine Beschleunigung war nicht gefordert.

---

## Teil 2: Refactoring

**Stelle:** `src/main/java/de/hsw/spieltag/daten/SpielerRepository.java`
**Änderung:** Pull Request #5, Commit `f213d7d`

### Problem (vorher)

Die vier lesenden Methoden `finde`, `alle`, `sucheNachName` und `sucheNachPosition` enthielten jeweils denselben Block, um ein `ResultSet` in `Spieler`-Objekte umzuwandeln. Beispiel aus `alle`:

```java
public List<Spieler> alle(Connection c) throws SQLException {
    String sql = "SELECT " + SPALTEN + " FROM spieler ORDER BY trikotnummer";
    try (PreparedStatement ps = c.prepareStatement(sql)) {
        List<Spieler> liste = new ArrayList<>();
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                Date sperre = rs.getDate("gesperrt_bis");
                liste.add(new Spieler(
                        rs.getInt("spieler_id"),
                        rs.getString("name"),
                        Position.vonText(rs.getString("position")),
                        rs.getInt("trikotnummer"),
                        sperre == null ? null : sperre.toLocalDate()));
            }
        }
        return liste;
    }
}
```

Folge: Jede Änderung am `Spieler`, zum Beispiel eine neue Spalte, hätte an vier Stellen gleich gemacht werden müssen. Eine vergessene Stelle wäre ein Fehler, den man leicht übersieht.

### Lösung (nachher)

Der Block wurde in zwei private Methoden mit je einer Aufgabe verschoben:

```java
/** Führt eine Abfrage aus und sammelt die Spieler. */
private List<Spieler> lesen(PreparedStatement ps) throws SQLException {
    List<Spieler> liste = new ArrayList<>();
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            liste.add(abbilden(rs));
        }
    }
    return liste;
}

/** Wandelt eine Datenbankzeile in ein Spieler-Objekt um. */
private Spieler abbilden(ResultSet rs) throws SQLException {
    Date sperre = rs.getDate("gesperrt_bis");
    return new Spieler(
            rs.getInt("spieler_id"),
            rs.getString("name"),
            Position.vonText(rs.getString("position")),
            rs.getInt("trikotnummer"),
            sperre == null ? null : sperre.toLocalDate());
}
```

Die öffentlichen Methoden setzen nur noch ihre SQL-Parameter und rufen `lesen` auf:

```java
public List<Spieler> alle(Connection c) throws SQLException {
    String sql = "SELECT " + SPALTEN + " FROM spieler ORDER BY trikotnummer";
    try (PreparedStatement ps = c.prepareStatement(sql)) {
        return lesen(ps);
    }
}
```

### Begründung

- **Keine Duplikate mehr:** Die Umwandlung einer Zeile steht genau einmal im Code.
- **Klarere Verantwortlichkeiten:** Jede öffentliche Methode beschreibt nur noch, *welche* Spieler sie sucht. *Wie* eine Zeile gelesen wird, regelt `abbilden`.
- **Ressourcen:** Das `ResultSet` wird an einer Stelle per try-with-resources geschlossen.

### Absicherung durch Tests

Das fachliche Verhalten ist unverändert. Das sichern die Datenbanktests ab, die über die Services `finde` und `alle` nutzen und das Ergebnis prüfen, unter anderem:

- `KaderDatenbankTest.neuerSpielerWirdGespeichertUndIstNichtGesperrt` (liest einen Spieler mit leerer Sperre)
- `AufstellungDatenbankTest.gesperrterSpielerFuehrtZurAblehnungOhneGespeichertesErgebnis` (liest einen Spieler mit Sperrdatum)
- `AufstellungDatenbankTest.gueltigeAufstellungWirdGespeichertUndSpielWirdAufgestellt` (lädt 14 Spieler über `finde`)

Alle 16 Tests laufen vor und nach dem Refactoring erfolgreich, auch in GitHub Actions.
