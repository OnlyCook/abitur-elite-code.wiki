# Level S16 – Musterlösung: Doppelte Einträge
 
<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_15_SOLUTION">
    <img src="https://img.shields.io/badge/←%20Zurück-Level%2015-2ea44f" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_17_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%2017-2ea44f" />
  </a>
</p>

## Lösung
 
```sql
SELECT DISTINCT g.stadt
FROM Ticket t
JOIN Gast g ON t.gastid_FK = g.id
WHERE t.bereich = 'VIP'
```
 
---
 
## Erklärung
 
### DISTINCT – Duplikate entfernen
 
`DISTINCT` ist ein Schlüsselwort, das direkt nach `SELECT` steht und dafür sorgt, dass jede Zeile im Ergebnis **eindeutig** ist – doppelte Zeilen werden einfach weggelassen.
 
Ohne `DISTINCT` würde die Abfrage jede Stadt so oft ausgeben, wie es VIP-Gäste aus dieser Stadt gibt. Berlin zum Beispiel kommt zweimal vor (Müller und Schneider haben beide ein VIP-Ticket), München ebenfalls (Weber). Das Ergebnis wäre:
 
| stadt |
|---|
| Berlin |
| Berlin |
| München |
 
Mit `DISTINCT` bleibt davon nur:
 
| stadt |
|---|
| Berlin |
| München |
 
---
 
### Die Reihenfolge der Schritte
 
Es lohnt sich, die Abfrage gedanklich in drei Schritte aufzuteilen:
 
1. **JOIN** – `Ticket` und `Gast` werden über `gastid_FK` verknüpft, sodass zu jedem Ticket der passende Gast mit seiner Stadt bekannt ist.
2. **WHERE** – Nur die Zeilen mit `bereich = 'VIP'` bleiben übrig.
3. **DISTINCT** – Aus den verbleibenden Zeilen werden doppelte Städte entfernt.
`DISTINCT` wirkt also immer auf das **bereits gefilterte** Ergebnis – nicht auf die Rohdaten. Die Reihenfolge im SQL-Code spiegelt das wider: `WHERE` kommt nach dem `JOIN`, `DISTINCT` steht ganz vorne beim `SELECT`, wird aber als letztes auf das Ergebnis angewendet.
 
---
 
### Zum ER-Diagramm
 
Das Diagramm zeigt eine 1:n-Beziehung: Ein Gast kann mehrere Tickets haben `(0,n)`, ein Ticket gehört aber immer zu genau einem Gast `(1,1)`. Der Fremdschlüssel `gastid_FK` sitzt deshalb in `Ticket` – auf der n-Seite. Daher starten wir den `JOIN` von `Ticket` aus und verknüpfen zu `Gast`.
 