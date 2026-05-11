# Level S13 – Musterlösung: Klasse 10b
 
<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_12_SOLUTION">
    <img src="https://img.shields.io/badge/←%20Zurück-Level%2012-2ea44f" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_14_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%2014-2ea44f" />
  </a>
</p>

## Lösung
 
```sql
SELECT s.name, b.titel
FROM ausleihe a
JOIN Schueler s ON s.id = a.schuelerid_FK
JOIN Buch b ON b.id = a.buchid_FK
WHERE s.klasse = '10b'
```
 
---
 
## Erklärung
 
### JOIN und WHERE – beides zusammen
 
Die Abfrage ist dieselbe wie in Level 12, ergänzt um eine `WHERE`-Bedingung. Das zahlt sich jetzt aus, dass `JOIN ... ON` und `WHERE` zwei verschiedene Aufgaben haben:
 
- `JOIN ... ON` → *Wie hängen die Tabellen zusammen?*
- `WHERE` → *Welche Zeilen will ich davon sehen?*
Die `WHERE`-Klausel kommt nach allen `JOIN`s und filtert das bereits zusammengesetzte Ergebnis. Da `klasse` eine Spalte von `Schueler` ist und wir den Alias `s` vergeben haben, schreiben wir einfach `s.klasse`:
 
```sql
WHERE s.klasse = '10b'
```
 
---
 
### ER-Diagramme lesen (Chen-Notation)
 
Ab diesem Level wird das relationale Modell nicht mehr direkt vorgegeben – du leitest es selbst aus dem ER-Diagramm ab. Deshalb lohnt es sich, die Notation einmal systematisch durchzugehen.
 
Ein ER-Diagramm in der Chen-Notation besteht aus drei Bausteinen:
 
**Entitäten** sind die „Dinge", über die Daten gespeichert werden – dargestellt als Rechtecke. Jede Entität wird später zu einer Tabelle. Der unterstrichene Attributname ist der Primärschlüssel.
 
**Beziehungen** (Relationships) verbinden zwei Entitäten – dargestellt als Rauten. Ob die Beziehung eine eigene Tabelle wird, hängt von den Kardinalitäten ab.
 
**Kardinalitäten** stehen in der Min-Max-Notation an den Verbindungslinien, zum Beispiel `(0,n)`. Dabei gilt: Die Kardinalität, die **neben einer Entität** steht, beschreibt, wie oft diese Entität **auf der anderen Seite** vorkommen kann – nicht wie oft sie selbst vorkommt. Das klingt zunächst kontraintuitiv, ist aber die in Abituraufgaben verwendete Konvention.
 
---
 
### Vom ER-Diagramm zum relationalen Schema
 
Für dieses Level sieht das Diagramm vereinfacht so aus:
 
```
Schueler ──(0,n)── ausleihe ──(0,m)── Buch
```
 
Das `(0,n)` neben `Schueler` bedeutet: Ein Buch kann von null bis n Schülern ausgeliehen werden. Das `(0,m)` neben `Buch` bedeutet: Ein Schüler kann null bis m Bücher ausleihen. Es handelt sich also um eine **m:n-Beziehung** – die Beziehung selbst (`ausleihe`) wird zur eigenen Tabelle mit den Fremdschlüsseln beider Seiten.
 
Die Faustregel zum Ableiten:
 
| Kardinalität | Ergebnis |
|---|---|
| 1:1 | FK in einer der beiden Tabellen |
| 1:n | FK in der Tabelle auf der n-Seite |
| m:n | Eigene Relationstabelle mit zwei FKs |
 
Für `ausleihe` ergibt sich damit:
 
```
Schueler   (id, name, klasse)
Buch       (id, titel)
ausleihe   (#schuelerid_FK, #buchid_FK, datum)
```
 
Die Raute (`#`) markiert dabei Fremdschlüssel. In der Datenbank werden sie mit `_FK` benannt. Zusammen bilden `schuelerid_FK` und `buchid_FK` den zusammengesetzten Primärschlüssel der Relationstabelle.
 