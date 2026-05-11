# Level S9 – Musterlösung: Der Schlüssel zum Erfolg

<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_8_SOLUTION">
    <img src="https://img.shields.io/badge/←%20Zurück-Level%208-2ea44f" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/SQL_LEVEL_10_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%2010-2ea44f" />
  </a>
</p>

## Lösung

```sql
SELECT id
FROM Autor
WHERE nachname = 'Goethe'
```

---

## Erklärung

### Eine neue Datenbank – dasselbe Prinzip

Ab jetzt arbeitest du mit einer neuen Datenbank: einer Bibliotheksverwaltung. Darin gibt es u. a. eine Tabelle `Autor`, die Informationen über Autoren speichert – darunter eine eindeutige `id`, den `vorname` und den `nachname`.

Die Abfrage selbst ist vom Aufbau her nichts Neues: `SELECT`, `FROM`, `WHERE` – das kennst du bereits. Was sich geändert hat, ist nur der Kontext.

---

### Was macht diese Abfrage?

Du suchst in der Tabelle `Autor` nach dem Eintrag, dessen `nachname` gleich `'Goethe'` ist – und gibst nur die `id` dieses Eintrags zurück.

Das ist ein typisches Muster in Datenbanken: Du kennst einen Namen und willst die zugehörige ID herausfinden, um sie später weiterzuverwenden – zum Beispiel, um alle Bücher dieses Autors abzurufen.