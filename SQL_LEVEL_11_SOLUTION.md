# Level S11 – Musterlösung: Modernes Verbinden
 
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
SELECT Buch.titel, Autor.nachname
FROM Autor
JOIN Buch ON Autor.id = Buch.autorid_FK
```
 
---
 
## Erklärung
 
### INNER JOIN – die moderne Schreibweise
 
Das Ergebnis ist identisch mit Level 10. Was sich ändert, ist nur die Syntax: Statt zwei Tabellen im `FROM` und der Verknüpfungsbedingung im `WHERE` gibt es jetzt einen eigenen Schlüsselbegriff dafür – `JOIN ... ON`:
 
```sql
FROM Autor
JOIN Buch ON Autor.id = Buch.autorid_FK
```
 
Das `ON` übernimmt dabei genau die Rolle, die im impliziten Join das `WHERE` hatte. Der entscheidende Unterschied: Die **Verknüpfungslogik** (welche Tabellen gehören zusammen?) ist jetzt klar von der **Filterlogik** (welche Zeilen will ich?) getrennt. Kommt später noch ein `WHERE` hinzu, weiß man sofort: Das dort ist eine inhaltliche Bedingung, kein technischer Klebstoff.
 
Das `INNER` vor `JOIN` ist optional – `JOIN` allein verhält sich genauso wie `INNER JOIN`. Beide Schreibweisen sind korrekt und im Abitur akzeptiert.
 
---
 
### Der Aufbau im Überblick
 
```sql
SELECT   Buch.titel, Autor.nachname   -- Welche Spalten?
FROM     Autor                        -- Starttabelle
JOIN     Buch                         -- Welche Tabelle dazunehmen?
ON       Autor.id = Buch.autorid_FK   -- Wie sind sie verknüpft?
```
 
Die Reihenfolge der Tabellen in `FROM` und `JOIN` spielt für das Ergebnis keine Rolle – du kannst auch mit `FROM Buch JOIN Autor ON ...` beginnen und erhältst dieselben Zeilen. Wichtig ist nur, dass `ON` die richtigen Schlüssel verbindet.
 