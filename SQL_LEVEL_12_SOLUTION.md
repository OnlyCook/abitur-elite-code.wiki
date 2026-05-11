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
FROM Ausleihe a
JOIN Schueler s ON s.id = a.schuelerid_fk
JOIN Buch b ON b.id = a.buchid_fk
```

---

## Erklärung

### Eine Tabelle als Brücke

`Schueler` und `Buch` haben keine direkte Verbindung zueinander – eine Schülerin kann viele Bücher ausleihen, und ein Buch kann von vielen Schülerinnen ausgeliehen werden. Solche Beziehungen lassen sich nicht mit einem einzigen Fremdschlüssel abbilden.

Stattdessen gibt es die Tabelle `Ausleihe`, die genau das festhält: jede Zeile steht für einen Ausleihvorgang und enthält einen Verweis auf eine Schülerin (`schuelerid_fk`) und einen Verweis auf ein Buch (`buchid_fk`). `Ausleihe` ist die Brücke zwischen den beiden Tabellen – und deshalb ist sie der Ausgangspunkt in `FROM`.

---

### Zwei JOINs hintereinander

Du kannst beliebig viele `JOIN`s aneinanderhängen. SQL baut die Tabelle Schritt für Schritt auf:

```sql
FROM Ausleihe a
JOIN Schueler s ON s.id = a.schuelerid_fk
JOIN Buch b ON b.id = a.buchid_fk
```

Zuerst wird `Ausleihe` mit `Schueler` verknüpft – jeder Ausleihvorgang bekommt die zugehörigen Schülerdaten. Dann wird das Ergebnis mit `Buch` verknüpft – jeder Ausleihvorgang bekommt zusätzlich die zugehörigen Buchdaten. Am Ende hat jede Zeile Informationen aus allen drei Tabellen, und du kannst dir mit `SELECT` herauspicken, was du davon brauchst.

---

### Tabellenaliase

Wenn du mit mehreren Tabellen arbeitest, wird `Tabellenname.Spaltenname` schnell lang. Mit einem **Alias** vergibst du einer Tabelle direkt in `FROM` oder `JOIN` einen kürzeren Namen:

```sql
FROM Ausleihe a
JOIN Schueler s ...
JOIN Buch b ...
```

Ab diesem Punkt kannst du überall in der Abfrage `a`, `s` und `b` statt der vollen Tabellennamen verwenden – auch rückwirkend in `SELECT`:

```sql
SELECT s.name, b.titel
```

Der Alias gilt für die gesamte Abfrage. Sobald du ihn vergeben hast, musst du ihn auch konsequent nutzen – den vollen Tabellennamen daneben zu verwenden würde einen Fehler verursachen. Kurze, einprägsame Aliase wie der erste Buchstabe des Tabellennamens haben sich dabei als Standard etabliert.