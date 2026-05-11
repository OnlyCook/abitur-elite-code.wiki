# Level S10 – Musterlösung: Die erste Verbindung

<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_9_SOLUTION">
    <img src="https://img.shields.io/badge/←%20Zurück-Level%209-2ea44f" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_11_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%2011-2ea44f" />
  </a>
</p>

## Lösung

```sql
SELECT titel, nachname
FROM Buch, Autor
WHERE Buch.autorid_fk = Autor.id
```

---

## Erklärung

### Warum überhaupt mehrere Tabellen?

In einer Datenbank werden zusammengehörige Informationen bewusst auf mehrere Tabellen aufgeteilt. Der `nachname` eines Autors steht in `Autor`, der `titel` eines Buches in `Buch`. Das hat einen guten Grund: Wenn ein Autor drei Bücher geschrieben hat, müsste sein Name sonst dreimal gespeichert werden – einmal pro Buch. Bei einer Namensänderung müsste man ihn dann an drei Stellen anpassen. Stattdessen speichert `Buch` nur einen Verweis auf den zugehörigen Autor.

Damit du trotzdem Daten aus beiden Tabellen gleichzeitig abfragen kannst, musst du sie miteinander **verknüpfen**.

---

### Mehrere Tabellen in FROM

Um auf zwei Tabellen gleichzeitig zuzugreifen, listest du sie in `FROM` durch ein Komma getrennt auf:

```sql
FROM Buch, Autor
```

Damit hat SQL aber noch nicht gewusst, welche Zeile aus `Buch` zu welcher Zeile aus `Autor` gehört. Ohne weitere Angabe würde es einfach jede Zeile aus `Buch` mit jeder Zeile aus `Autor` kombinieren – also ein sogenanntes **Kreuzprodukt**. Bei 100 Büchern und 20 Autoren wären das 2000 Zeilen, die meisten davon völlig sinnlos.

---

### Die Verknüpfungsbedingung in WHERE

Damit nur die sinnvollen Kombinationen übrig bleiben, gibst du in `WHERE` an, wie die beiden Tabellen zusammengehören:

```sql
WHERE Buch.autorid_fk = Autor.id
```

Das bedeutet: Kombiniere nur die Zeilen, bei denen der Wert in `Buch.autorid_fk` mit dem Wert in `Autor.id` übereinstimmt. Aus 2000 potenziellen Kombinationen werden so nur die wirklich zusammengehörigen Paare – jedes Buch mit seinem richtigen Autor.

---

### Fremdschlüssel und Primärschlüssel

`Autor.id` ist der **Primärschlüssel** der Tabelle `Autor` – ein eindeutiger Wert, der jeden Autor unverwechselbar identifiziert.

`Buch.autorid_fk` ist ein **Fremdschlüssel** – eine Spalte in `Buch`, die auf den Primärschlüssel einer anderen Tabelle verweist. Das `_fk` im Namen steht für *foreign key* (Fremdschlüssel) und macht deutlich, dass dieser Wert aus einer anderen Tabelle stammt. Über diesen Verweis weiß die Datenbank, welcher Autor zu welchem Buch gehört.

---

### Tabellenname.Spaltenname

Sobald du mit mehreren Tabellen arbeitest, kann es vorkommen, dass zwei Tabellen eine Spalte mit demselben Namen haben. Um Verwechslungen zu vermeiden, schreibst du den Tabellennamen mit einem Punkt davor:

```sql
Buch.autorid_fk
Autor.id
```

Bei `titel` und `nachname` ist das hier nicht nötig, weil diese Spalten jeweils nur in einer der beiden Tabellen vorkommen. Bei `id` hingegen könnte es beide Tabellen betreffen – deshalb ist `Autor.id` hier eindeutig und wichtig. Es ist generell eine gute Gewohnheit, bei Abfragen über mehrere Tabellen immer den Tabellennamen dazuzuschreiben.