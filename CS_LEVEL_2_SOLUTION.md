# Level 2 – Musterlösung: Kapselung und Validierung
 
<p align="center">
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/CS_LEVEL_1_SOLUTION">
    <img src="https://img.shields.io/badge/Zurück%20←-Level%201-2ea44f" />
  </a>
  
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/CS_LEVEL_SOLUTIONS">
    <img src="https://img.shields.io/badge/⌂%20Übersicht-Alle%20Level-blue" />
  </a>
  
  <a href="https://github.com/OnlyCook/abitur-elite-code/wiki/CS_LEVEL_3_SOLUTION">
    <img src="https://img.shields.io/badge/Weiter%20→-Level%203-2ea44f" />
  </a>
</p>

## Lösung
 
```csharp
public class Tier
{
    private int alter = 5;
 
    public int GetAlter()
    {
        return alter;
    }
 
    public void SetAlter(int neuesAlter)
    {
        if (neuesAlter > alter)
        {
            alter = neuesAlter;
        }
    }
}
```
 
> **Tipp:** Getter, die nur einen Wert zurückgeben, lassen sich in C# kürzer mit einer **Lambda-Schreibweise** ausdrücken:
> ```csharp
> public int GetAlter() => alter;
> ```
> Beide Varianten sind gleichwertig – die Lambda-Schreibweise ist kompakter, aber optional.
 
---
 
## Erklärung
 
### Getter – Kontrollierter Lesezugriff
 
Da das Attribut `alter` `private` ist, kann von außen nicht direkt darauf zugegriffen werden. Ein **Getter** stellt einen öffentlichen Lesezugriff bereit, ohne die Kapselung zu brechen.
 
```csharp
public int GetAlter()
{
    return alter;
}
```
 
Die Namenskonvention im Abitur (Hessen) ist `getAttribut()` in Java – in C# wird derselbe Name verwendet, aber mit **großem Anfangsbuchstaben**: `GetAlter()`. Beide Varianten können jedoch in der App sowie in den Abitur-Klausuren verwendet werden.
 
Der Rückgabetyp (`int`) muss mit dem Typ des Attributs übereinstimmen. Das Schlüsselwort `return` gibt den Wert zurück und beendet die Methode sofort.
 
---
 
### Setter – Kontrollierter Schreibzugriff mit Validierung
 
Ein **Setter** ermöglicht das Ändern eines Attributs von außen – aber mit der Möglichkeit, dabei Regeln durchzusetzen. Das ist der eigentliche Kern der **Kapselung**: nicht nur verstecken, sondern auch schützen.
 
```csharp
public void SetAlter(int neuesAlter)
{
    if (neuesAlter > alter)
    {
        alter = neuesAlter;
    }
}
```
 
Hier gilt die Regel: Das Alter darf nur erhöht, nie verringert werden. Der Setter prüft das mit einer `if`-Bedingung, bevor er den Wert überschreibt. Ist die Bedingung nicht erfüllt, passiert einfach nichts.
 
Der Rückgabetyp ist `void`, weil der Setter keinen Wert zurückgibt – er verändert nur den internen Zustand des Objekts.
 
> **Vergleich mit Level 1:** In Level 1 war `this.name = name` nötig, weil Parameter und Attribut gleich hießen. Hier heißt der Parameter `neuesAlter` und das Attribut `alter` – es gibt keine Namenskollision, `this` ist also nicht zwingend erforderlich, aber weiterhin erlaubt.
 
---
 
### Kapselung im Überblick
 
Das Zusammenspiel aus `private`-Attribut, Getter und Setter nennt sich **Datenkapselung** (*Encapsulation*). Sie sorgt dafür, dass ein Objekt seinen eigenen Zustand kontrolliert und Außenstehende ihn nicht beliebig manipulieren können.
 
```
von außen:    tier.SetAlter(10)   →   Setter prüft Regel   →   alter wird gesetzt
von außen:    tier.GetAlter()     →   Getter gibt Wert zurück
von außen:    tier.alter          →   ❌ Compilerfehler (private)
```