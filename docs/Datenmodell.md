# Datenmodell

Drei Tabellen, zwei Fremdschlüssel. `aufstellung` löst die Viele-zu-viele-Beziehung zwischen `spiel` und `spieler` auf.

```mermaid
erDiagram
  spiel ||--o{ aufstellung : "hat"
  spieler ||--o{ aufstellung : "steht in"
  spieler {
    int spieler_id PK "automatisch"
    varchar name "1 bis 100 Zeichen"
    varchar position "Torwart, Abwehr, Mittelfeld, Sturm"
    int trikotnummer UK "1 bis 99"
    date gesperrt_bis "leer = nicht gesperrt"
  }
  spiel {
    int spiel_id PK "automatisch"
    varchar gegner "max. 100 Zeichen"
    date spieldatum
    varchar status "geplant, aufgestellt, abgeschlossen"
    int tore_eigen "leer bis Abschluss, ab 0"
    int tore_gegner "leer bis Abschluss, ab 0"
  }
  aufstellung {
    int aufstellung_id PK "automatisch"
    int spiel_id FK "UK zusammen mit spieler_id"
    int spieler_id FK "UK zusammen mit spiel_id"
    varchar rolle "Start oder Bank"
    boolean rote_karte "Standard: false"
  }
```
