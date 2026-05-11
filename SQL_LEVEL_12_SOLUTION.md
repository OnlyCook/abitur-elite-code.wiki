# Level S12 – Musterlösung: Wer liest was?
 
<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_11_SOLUTION">
    <img src="https://img.shields.io/badge/←%20Zurück-Level%2011-2ea44f" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_13_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%2013-2ea44f" />
  </a>
</p>

## Lösung
 
```sql
SELECT s.name, b.titel
FROM ausleihe a
JOIN Schueler s ON s.id = a.schuelerid_FK
JOIN Buch b ON b.id = a.buchid_FK
```
 
---
 
## Erklärung
 
### Die Relationstabelle – das Bindeglied bei m:n
 
Bisher hatten wir immer eine „1-zu-n"-Beziehung: Ein Autor schreibt mehrere Bücher, aber jedes Buch hat genau einen Autor. Ein Fremdschlüssel in der Buch-Tabelle hat dafür gereicht.
 
Hier ist es anders: Ein Schüler kann **viele** Bücher ausleihen, und ein Buch kann (über die Zeit) von **vielen** Schülern ausgeliehen werden – das ist eine **m:n-Beziehung**. Die lässt sich nicht mit einem einfachen Fremdschlüssel abbilden.
 
Die Lösung ist eine eigene **Relationstabelle** (`ausleihe`), die nichts anderes tut, als Paare zu speichern:
 
| schuelerid_FK | buchid_FK | datum      |
|---------------|-----------|------------|
| 1             | 100       | 2023-01-01 |
| 2             | 101       | 2023-01-05 |
| 2             | 100       | 2023-02-01 |
 
Jede Zeile steht für eine Ausleihe. Die Kombination aus `schuelerid_FK` und `buchid_FK` bildet zusammen den Primärschlüssel – keine der beiden Spalten allein ist eindeutig, aber das Paar ist es.
 
---
 
### Aliase – Tabellennamen abkürzen
 
Sobald mehrere Tabellen im Spiel sind, wird die `Tabelle.spalte`-Schreibweise schnell lang. Mit einem **Alias** vergibst du direkt hinter dem Tabellennamen ein Kürzel, das du danach überall verwenden kannst:
 
```sql
FROM ausleihe a     -- ab hier heißt ausleihe einfach "a"
JOIN Schueler s     -- Schueler heißt "s"
JOIN Buch b         -- Buch heißt "b"
```
 
Dadurch wird `Schueler.name` zu `s.name` und `ausleihe.schuelerid_FK` zu `a.schuelerid_FK`. Das spart Tipparbeit und macht die Abfrage übersichtlicher – besonders bei drei oder mehr Tabellen.
 
---
 
### Der 3-Wege-Join
 
Die Idee ist dieselbe wie beim 2-Wege-Join, nur verlängerst du die Kette um einen weiteren `JOIN`:
 
```sql
FROM ausleihe a
JOIN Schueler s ON s.id = a.schuelerid_FK   -- verknüpft ausleihe mit Schueler
JOIN Buch b     ON b.id = a.buchid_FK       -- verknüpft ausleihe mit Buch
```
 
Die Relationstabelle `ausleihe` steht dabei in der Mitte – sie ist der Ausgangspunkt, von dem aus wir in beide Richtungen springen. `Schueler` und `Buch` selbst haben keine direkte Verbindung zueinander; sie kennen sich nur über `ausleihe`.
 
Das Muster lässt sich beliebig verlängern: Vier, fünf Tabellen funktionieren genauso – immer ein `JOIN` nach dem anderen.
 