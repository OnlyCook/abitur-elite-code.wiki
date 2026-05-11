# Level S11 – Musterlösung: Bücher und Autoren II

<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_10_SOLUTION">
    <img src="https://img.shields.io/badge/←%20Zurück-Level%2010-2ea44f" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_12_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%2012-2ea44f" />
  </a>
</p>

## Lösung

```sql
SELECT titel, nachname
FROM Autor
JOIN Buch ON Autor.id = Buch.autorid_fk
```

---

## Erklärung

### Dasselbe Ergebnis – eine sauberere Schreibweise

Das Ergebnis dieser Abfrage ist identisch mit dem aus Level 10. Was sich geändert hat, ist die Art, wie die Verknüpfung ausgedrückt wird: statt Komma und `WHERE` jetzt `JOIN` mit `ON`.

---

### JOIN ... ON

```sql
FROM Autor
JOIN Buch ON Autor.id = Buch.autorid_fk
```

Mit `JOIN` sagst du SQL explizit, dass du eine zweite Tabelle hinzuziehen möchtest. Die Bedingung, nach der die Zeilen zusammengeführt werden, steht direkt dahinter hinter `ON` – sie gehört also nicht mehr in die `WHERE`-Klausel, sondern direkt zur Verknüpfung selbst.

Das hat einen klaren Vorteil: Wenn du später noch echte Filterbedingungen in `WHERE` hinzufügst, bleibt sofort erkennbar, was eine Verknüpfungsbedingung ist und was ein Filter. Bei der Komma-Schreibweise aus Level 10 landet beides in `WHERE`, was bei komplexeren Abfragen schnell unübersichtlich wird.

---

### JOIN ist INNER JOIN

`JOIN` allein ist in SQL gleichbedeutend mit `INNER JOIN` – du kannst beides schreiben, das Ergebnis ist dasselbe. Der INNER JOIN ist der häufigste JOIN-Typ: Er gibt nur die Zeilen zurück, für die in **beiden** Tabellen ein passender Eintrag existiert. Ein Buch ohne zugewiesenen Autor würde also nicht auftauchen.

Andere JOIN-Typen wie `LEFT JOIN` oder `RIGHT JOIN` lernst du in späteren Leveln kennen.

---

### Die neue Standardschreibweise

Ab jetzt ist `JOIN ... ON` die bevorzugte Schreibweise für Tabellenverknüpfungen. Die Komma-Variante aus Level 10 funktioniert zwar, gilt aber als veraltet. Im Abitur und in der Praxis wirst du fast ausschließlich der expliziten `JOIN`-Syntax begegnen.