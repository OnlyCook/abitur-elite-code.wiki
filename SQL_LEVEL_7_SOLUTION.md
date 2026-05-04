# Level S7 – Musterlösung: Daten Löschen (DELETE)

<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_6_SOLUTION">
    <img src="https://img.shields.io/badge/←%20Zurück-Level%206-2ea44f" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_8_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%208-2ea44f" />
  </a>
</p>

## Lösung

```sql
DELETE FROM Schueler
WHERE klasse = 13
```

---

## Erklärung

### DELETE – Zeilen entfernen

Mit `DELETE FROM` löschst du gezielt Zeilen aus einer Tabelle. Die Syntax ist bewusst einfach gehalten:

```sql
DELETE FROM Tabellenname
WHERE Bedingung
```

Es gibt kein `SET`, keine Spaltenliste – du löschst immer ganze Zeilen, nie einzelne Werte innerhalb einer Zeile.

---

### Hier ist WHERE über klasse in Ordnung

Im Gegensatz zum letzten Level muss diesmal nicht nach `id` gefiltert werden – denn die Aufgabe verlangt ausdrücklich, **alle** Schüler der Klasse 13 zu löschen. Da `WHERE klasse = 13` genau das trifft, ist die Bedingung hier korrekt.

---

### DELETE ohne WHERE – absolut vermeiden

Genau wie bei `UPDATE` gilt: Wer die `WHERE`-Klausel weglässt, löscht den **gesamten Inhalt** der Tabelle:

```sql
-- Löscht ALLE Schüler, nicht nur die aus Klasse 13!
DELETE FROM Schueler
```

Die Tabellenstruktur bleibt dabei erhalten, aber alle Zeilen sind weg – ohne Rückfrage, ohne Rückgängig-Funktion.