# Level S14 – Musterlösung: VIPs ohne Tisch
 
<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_13_SOLUTION">
    <img src="https://img.shields.io/badge/←%20Zurück-Level%2013-2ea44f" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_15_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%2015-2ea44f" />
  </a>
</p>

## Lösung
 
```sql
SELECT Vip.name, r.tischNr
FROM Vip
LEFT JOIN Reservierung r ON Vip.id = r.vipid_FK
```
 
---
 
## Erklärung
 
### Das Problem mit INNER JOIN
 
Bisher haben alle Joins exakt das getan: nur Zeilen ausgeben, für die auf **beiden Seiten** ein passender Partner existiert. Das nennt sich `INNER JOIN` – und ist in den meisten Fällen genau das Richtige.
 
Hier aber nicht. In der Tabelle `Vip` stehen drei Personen, aber nur zwei von ihnen haben eine Reservierung. Ein `INNER JOIN` würde Elon Musk einfach verschlucken, weil es für ihn keinen passenden Eintrag in `Reservierung` gibt. Das Ergebnis wäre:
 
| name | tischNr |
|---|---|
| Taylor Swift | 101 |
| Beyoncé | 102 |
 
Elon Musk taucht gar nicht auf – dabei soll er ja gerade sichtbar sein, damit das Event-Team weiß, dass er noch keinen Tisch hat.
 
---
 
### LEFT JOIN – niemand geht verloren
 
Der `LEFT JOIN` löst genau dieses Problem. Die Grundidee: **Alle Zeilen der linken Tabelle** (also der Tabelle direkt nach `FROM`) werden immer ausgegeben – egal ob auf der rechten Seite ein Partner gefunden wird oder nicht.
 
```sql
FROM Vip
LEFT JOIN Reservierung r ON Vip.id = r.vipid_FK
```
 
`Vip` ist die linke Tabelle, `Reservierung` die rechte. Der Join läuft genauso wie ein `INNER JOIN` – er prüft für jede Zeile in `Vip`, ob es in `Reservierung` einen Eintrag gibt, bei dem `vipid_FK` mit `Vip.id` übereinstimmt. Der Unterschied: Findet er keinen Partner, wirft er die Zeile nicht weg, sondern behält sie und füllt alle Spalten der rechten Tabelle mit `NULL` auf.
 
Das Ergebnis:
 
| name | tischNr |
|---|---|
| Taylor Swift | 101 |
| Elon Musk | NULL |
| Beyoncé | 102 |
 
---
 
### Was ist NULL?
 
`NULL` ist kein Wert – es ist die Abwesenheit eines Wertes. Es bedeutet: *hier ist nichts eingetragen*, weder 0 noch ein leerer Text, sondern schlicht nichts.
 
In diesem Fall heißt `NULL` bei `tischNr`: Elon Musk hat keine Reservierung in der Tabelle `Reservierung` – es gibt schlicht keine Zeile für ihn dort. Der `LEFT JOIN` macht dieses „Loch" sichtbar, anstatt es zu verstecken.
 
---
 
### Das ER-Diagramm
 
Das Diagramm zeigt die Beziehung `bucht` zwischen `Vip` und `Reservierung`:
 
```
Vip ──(0,1)── bucht ──(1,1)── Reservierung
```
 
Die `(0,1)` neben `Vip` bedeutet: Eine Reservierung gehört zu genau einem VIP – mindestens einem, höchstens einem. Die `(1,1)` neben `Reservierung` bedeutet: Ein VIP kann null oder eine Reservierung haben – muss aber keine haben.
 
Es handelt sich also um eine **1:0..1-Beziehung** (ein optionales 1:1). Weil die Reservierung auf der „optionalen Seite" liegt, bekommt sie den Fremdschlüssel `vipid_FK`. Es braucht keine eigene Relationstabelle – der Fremdschlüssel wandert direkt in `Reservierung`.
 
Genau diese Optionalität (`0` im Minimum) ist der Grund, warum ein `LEFT JOIN` hier sinnvoll ist: Ein VIP *kann* ohne Reservierung existieren, und wir wollen ihn trotzdem sehen.
 