# Level S9 – Musterlösung: Der Schlüssel zum Erfolg
 
<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_8_SOLUTION">
    <img src="https://img.shields.io/badge/←%20Zurück-Level%208-2ea44f" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_10_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%2010-2ea44f" />
  </a>
</p>

## Lösung
 
```sql
SELECT id
FROM Autor
WHERE nachname = 'Goethe'
```
 
---
 
## Erklärung
 
### Willkommen in Sektion 2
 
Ab jetzt dreht sich alles um **Relationen** – also darum, wie mehrere Tabellen miteinander in Verbindung stehen. Die SQL-Abfrage selbst ist in diesem Level noch sehr einfach, das eigentliche Thema sind die Konzepte dahinter: Primärschlüssel, Fremdschlüssel und warum überhaupt zwei Tabellen existieren.
 
---
 
### Normalisierung – warum zwei Tabellen?
 
In Sektion 1 hatte die Tabelle `Buch` eine Spalte `autor`, in der direkt der Name des Autors stand – also zum Beispiel `'Goethe'`. Das ist praktisch, hat aber einen entscheidenden Nachteil: Wenn Goethe drei Bücher hat, steht `'Goethe'` dreimal in der Tabelle. Tritt ein Tippfehler auf oder ändert sich etwas an den Autorendaten, muss man jeden einzelnen Eintrag anpassen.
 
Die Lösung heißt **Normalisierung**: Man lagert die Autorendaten in eine eigene Tabelle `Autor` aus und vergibt jedem Autor eine eindeutige Nummer. Die Bücher speichern dann nur noch diese Nummer statt des vollständigen Namens. So liegen die Autorendaten genau einmal in der Datenbank – änderst du etwas, gilt es sofort überall.
 
---
 
### Primärschlüssel (PRIMARY KEY)
 
Damit die Verknüpfung funktioniert, braucht jeder Datensatz eine eindeutige Identifikation. Genau das ist die Aufgabe des **Primärschlüssels**.
 
In der Tabelle `Autor` ist `id` der Primärschlüssel:
 
| id  | vorname              | nachname  |
|-----|----------------------|-----------|
| 101 | Johann Wolfgang von  | Goethe    |
| 102 | Friedrich            | Schiller  |
 
Jede `id` kommt genau einmal vor – sie identifiziert einen Autor eindeutig. In SQL wird das bei der Tabellenerstellung mit `PRIMARY KEY` festgelegt. Im relationalen Modell erkennst du den Primärschlüssel an der Unterstreichung.
 
---
 
### Fremdschlüssel (FOREIGN KEY)
 
Die Tabelle `Buch` hat eine Spalte `autorid_FK`. Der Zusatz `_FK` steht für **Foreign Key** (Fremdschlüssel) – er zeigt an, dass diese Spalte auf den Primärschlüssel einer anderen Tabelle verweist:
 
| id | titel      | autorid_FK |
|----|------------|------------|
| 1  | Faust      | 101        |
| 2  | Die Räuber | 102        |
 
Die `101` in `autorid_FK` ist keine zufällige Zahl – sie ist genau die `id`, unter der Goethe in der `Autor`-Tabelle gespeichert ist. Das Buch "Faust" sagt damit: *„Mein Autor ist der Eintrag mit der ID 101."*
 
Im relationalen Modell wird der Fremdschlüssel mit einer Raute (`#`) markiert. Da SQL-Datenbanken keine Rauten in Spaltennamen akzeptieren, wird stattdessen die Konvention `_FK` verwendet.
 
---
 
### Die Abfrage selbst
 
Die eigentliche SQL-Abfrage ist mit dem Wissen aus Sektion 1 sofort verständlich: Wir wollen die `id` von Goethe wissen – also filtern wir die Tabelle `Autor` nach seinem Nachnamen.
 
```sql
SELECT id
FROM Autor
WHERE nachname = 'Goethe'
```
 
Das Ergebnis (`101`) ist die Zahl, die in der `Buch`-Tabelle als Fremdschlüssel verwendet wird. In späteren Leveln wirst du genau diese Verknüpfung nutzen, um beide Tabellen gleichzeitig abzufragen.
 