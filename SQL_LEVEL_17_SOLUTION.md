# Level S17 – Musterlösung: Die Problem-Gäste
 
<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_16_SOLUTION">
    <img src="https://img.shields.io/badge/←%20Zurück-Level%2016-2ea44f" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_18_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%2018-2ea44f" />
  </a>
</p>

## Lösung
 
```sql
SELECT DISTINCT Vip.name
FROM Vip
LEFT JOIN Reservierung r ON r.vipid_FK = Vip.id
WHERE (r.bereich = 'Hauptbereich' AND r.tischNr IS NULL)
   OR r.vipid_FK IS NULL
```
 
---
 
## Erklärung
 
### Strategie: Die Aufgabe in Fälle zerlegen
 
Bevor man mit dem Schreiben anfängt, lohnt es sich hier, die Aufgabe auf Papier in konkrete Fälle zu zerlegen:
 
- **Fall A:** VIP hat eine Reservierung für den `'Hauptbereich'`, aber noch keine Tischnummer.
- **Fall B:** VIP hat überhaupt keine Reservierung.
Beide Fälle sollen im Ergebnis auftauchen. Das bedeutet: Wir brauchen ein `OR` in der `WHERE`-Klausel.
 
---
 
### AND und OR – logische Operatoren
 
`AND` und `OR` verknüpfen mehrere Bedingungen miteinander:
 
- `AND` → **beide** Bedingungen müssen zutreffen
- `OR` → **mindestens eine** Bedingung muss zutreffen
Für Fall A brauchen wir `AND`, weil *gleichzeitig* gelten muss: Bereich ist Hauptbereich *und* Tischnummer fehlt. Für die Verbindung der beiden Fälle brauchen wir `OR`, weil entweder Fall A *oder* Fall B zutreffen soll.
 
Das ergibt:
 
```sql
WHERE (r.bereich = 'Hauptbereich' AND r.tischNr IS NULL)
   OR r.vipid_FK IS NULL
```
 
---
 
### Warum die Klammern wichtig sind
 
Ohne Klammern würde SQL die Bedingungen so lesen:
 
```sql
r.bereich = 'Hauptbereich'  AND  (r.tischNr IS NULL OR r.vipid_FK IS NULL)
```
 
Das liegt daran, dass `AND` in SQL eine höhere Priorität hat als `OR` – ähnlich wie Punkt vor Strich in der Mathematik. Das Ergebnis wäre falsch: Die Abfrage würde dann zum Beispiel VIPs ohne Reservierung nur ausgeben, wenn sie *zusätzlich* einen Hauptbereich-Eintrag haben – was sich gegenseitig ausschließt.
 
Die Klammern erzwingen die richtige Reihenfolge: Erst wird die `AND`-Bedingung als Einheit ausgewertet, dann das `OR` auf die gesamte Einheit angewendet.
 
---
 
### Fall B: Warum `r.vipid_FK IS NULL`?
 
Für VIPs ohne jede Reservierung (hier: Rihanna) gibt es nach dem `LEFT JOIN` keine Zeile in `Reservierung` – alle Spalten der rechten Tabelle sind `NULL`. Um diese zu erwischen, prüft man auf `NULL` in einer Spalte der rechten Tabelle. `r.vipid_FK` eignet sich hier besonders gut, weil es der Fremdschlüssel ist – er wäre bei einer echten Reservierung nie leer.
 
Man könnte auch `r.tischNr IS NULL` nehmen, das wäre aber mehrdeutig: Eine `NULL`-Tischnummer kann auch bedeuten, dass eine Reservierung existiert, der Tisch aber noch nicht zugewiesen wurde (genau wie bei Beyoncé in Fall A). `r.vipid_FK IS NULL` ist eindeutig: Wenn der Fremdschlüssel fehlt, gibt es schlicht keinen Eintrag.
 
---
 
### Das Gesamtbild
 
Dieses Level ist die Abschlussprüfung von Sektion 3 – und es zeigt, dass die einzelnen Bausteine erst zusammen ihre volle Stärke entfalten:
 
- `LEFT JOIN` → damit VIPs ohne Reservierung überhaupt sichtbar sind
- `IS NULL` → um fehlende Werte gezielt zu prüfen
- `AND` / `OR` mit Klammern → um mehrere Fälle präzise zu formulieren
- `DISTINCT` → falls ein VIP durch mehrere Reservierungen mehrfach auftauchen würde
Solche mehrteiligen `WHERE`-Bedingungen in Kombination mit einem `LEFT JOIN` und `IS NULL` sind ein klassisches Abitur-Muster. Die Technik, die Aufgabe zuerst in klare Fälle zu zerlegen und diese dann direkt in `AND`/`OR`-Bedingungen zu übersetzen, funktioniert dort genauso.
 