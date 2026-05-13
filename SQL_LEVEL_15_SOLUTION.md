# Level S15 – Musterlösung: Die Geister-Gäste
 
<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_14_SOLUTION">
    <img src="https://img.shields.io/badge/←%20Zurück-Level%2014-2ea44f" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_16_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%2016-2ea44f" />
  </a>
</p>

## Lösung
 
```sql
SELECT Vip.name
FROM Vip
LEFT JOIN Reservierung r ON r.vipid_FK = Vip.id
WHERE r.tischNr IS NULL
```
 
---
 
## Erklärung
 
### Die Idee
 
Das ist die direkte Weiterführung von Level 14. Dort haben wir gesehen, dass der `LEFT JOIN` VIPs ohne Reservierung mit `NULL` bei `tischNr` anzeigt. Jetzt wollen wir genau diese herausfiltern – also nur die Zeilen behalten, bei denen `tischNr` leer ist.
 
Dafür brauchen wir eine `WHERE`-Bedingung. Das klingt einfach, hat aber einen Haken.
 
---
 
### Warum nicht `= NULL`?
 
Man könnte meinen, `WHERE r.tischNr = NULL` wäre die logische Schreibweise – ist es aber nicht. In SQL ist `NULL` kein normaler Wert, mit dem man vergleichen kann. Jeder Vergleich mit `NULL` über `=` ergibt in SQL immer `UNKNOWN`, nicht `TRUE`. Die Zeile wird also nie gefiltert.
 
Für NULL gibt es stattdessen einen eigenen Operator:
 
```sql
WHERE r.tischNr IS NULL
```
 
`IS NULL` prüft explizit, ob eine Spalte keinen Wert hat. Das Gegenteil davon – Zeilen mit einem tatsächlichen Wert – wäre `IS NOT NULL`.
 
---
 
### Warum `r.tischNr` und nicht `Vip.id`?
 
Man könnte sich fragen: Welche Spalte soll man eigentlich auf `NULL` prüfen? Die Antwort ist: immer eine Spalte aus der **rechten Tabelle** (also der Tabelle nach `LEFT JOIN`).
 
Wenn der `LEFT JOIN` keinen Partner findet, werden alle Spalten der rechten Tabelle – hier `Reservierung` – auf `NULL` gesetzt. `Vip.id` hingegen ist immer gefüllt, weil `Vip` die linke Tabelle ist. Eine Prüfung auf `Vip.id IS NULL` würde nie zutreffen und damit nichts filtern.
 
`r.tischNr` ist eine Spalte aus `Reservierung` (der rechten Tabelle) – und genau dort sitzt das `NULL`, wenn kein Eintrag vorhanden ist.
 
Das Muster „LEFT JOIN + IS NULL auf eine Spalte der rechten Tabelle" ist eine der klassischsten Abitur-Abfragen überhaupt. Es lohnt sich, es auswendig zu kennen.
 