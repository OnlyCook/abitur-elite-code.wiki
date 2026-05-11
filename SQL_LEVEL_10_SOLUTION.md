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
SELECT Buch.titel, Autor.nachname
FROM Buch, Autor
WHERE Buch.autorid_FK = Autor.id
```
 
---
 
## Erklärung
 
### Das kartesische Produkt – was passiert ohne Bedingung?
 
Wenn du im `FROM` zwei Tabellen angibst, kombiniert SQL zunächst **jede Zeile der ersten Tabelle mit jeder Zeile der zweiten**. Das nennt sich **kartesisches Produkt**.
 
Mit den Daten aus diesem Level sieht das so aus:
 
| Buch.titel       | Autor.nachname |
|------------------|----------------|
| Faust            | Goethe         |
| Faust            | Kafka          |
| Die Verwandlung  | Goethe         |
| Die Verwandlung  | Kafka          |
| Der Prozess      | Goethe         |
| Der Prozess      | Kafka          |
 
Drei Bücher × zwei Autoren = sechs Zeilen – und die meisten davon sind Unsinn. "Faust" von Kafka hat nie existiert.
 
---
 
### Der Implicit Join – mit WHERE filtern
 
Um nur die sinnvollen Kombinationen zu behalten, verknüpft man die Bedingung direkt im `WHERE`:
 
```sql
WHERE Buch.autorid_FK = Autor.id
```
 
Das bedeutet: Behalte nur die Zeilen, bei denen der Fremdschlüssel des Buches mit dem Primärschlüssel des Autors übereinstimmt. SQL streicht damit alle Kombinationen heraus, die keine echte Verbindung darstellen – übrig bleiben:
 
| Buch.titel       | Autor.nachname |
|------------------|----------------|
| Faust            | Goethe         |
| Die Verwandlung  | Kafka          |
| Der Prozess      | Kafka          |
 
Diese Schreibweise – zwei Tabellen im `FROM`, Verknüpfung im `WHERE` – nennt sich **impliziter Join** (Implicit Join). Sie ist älter und in vielen Abituraufgaben anzutreffen.
 
---
 
### Tabelle.spalte – warum die Punkt-Schreibweise?
 
Sobald mehrere Tabellen im Spiel sind, kann Mehrdeutigkeit entstehen: Beide Tabellen `Buch` und `Autor` haben eine Spalte namens `id`. Schreibst du nur `id`, weiß SQL nicht, welche du meinst, und wirft einen Fehler.
 
Mit der Punkt-Schreibweise `Tabelle.spalte` ist das eindeutig:
 
```sql
Buch.autorid_FK   -- die Spalte 'autorid_FK' aus der Tabelle Buch
Autor.id          -- die Spalte 'id' aus der Tabelle Autor
```
 
Auch bei Spalten, die nur in einer Tabelle vorkommen – wie `titel` oder `nachname` – ist es guter Stil, sie mit dem Tabellennamen zu präfixieren. So ist auf den ersten Blick erkennbar, wo jede Information herkommt.
 