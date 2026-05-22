# C# Level Erstellung mit KI
 
Dieser Guide erklärt, wie du künstliche Intelligenz (wie Claude, ChatGPT, Gemini oder DeepSeek) nutzen kannst, um automatisch neue C#-Levels für **Abitur Elite Code** zu generieren.
 
Der Guide basiert auf den Strukturen des Landesabiturs Hessen (Praktische Informatik) und den technischen Anforderungen der App.
 
## Inhaltsverzeichnis
 
1. [Generische Levels erstellen](#teil-1-generische-levels-erstellen-grundlagen-üben)
2. [Abitur-konforme Levels erstellen](#teil-2-abitur-konforme-levels-erstellen)
3. [Der "Mega-Prompt"](#teil-3-der-mega-prompt)
4. [Wie importiere ich das Level?](#wie-importiere-ich-das-level)
5. [Häufige KI-Fehler](#häufige-ki-fehler)
---
 
## ⚠️ Wichtiger Haftungsausschluss
 
**Bitte beachte:**
KI-generierte Levels werden automatisch erstellt und nicht von einem Lehrer oder Prüfer kontrolliert.
 
1. **Keine Garantie:** Es kann nicht garantiert werden, dass die Aufgaben zu 100% korrekt sind oder exakt den Anforderungen des hessischen Abiturs entsprechen.
2. **Fehleranfälligkeit:** Der generierte Validierungs-Code (der überprüft, ob deine Lösung richtig ist) kann Fehler enthalten. KI tut sich oft schwer, C# Reflection fehlerfrei zu schreiben.
3. **Lerneffekt:** Diese Levels dienen als **Zusatzmaterial**. Verlasse dich für deine Abiturvorbereitung primär auf offizielle Aufgaben und den Unterricht.
---
 
## Teil 1: Generische Levels erstellen (Grundlagen üben)
 
Wenn du ein bestimmtes Thema (z. B. Arrays, Schleifen oder Listen) üben möchtest, ohne direkt eine komplexe Abituraufgabe zu lösen, ist dies der richtige Weg.
 
### Wie geht das?
 
1. Kopiere den **Mega-Prompt** (siehe [Teil 3](#teil-3-der-mega-prompt)).
2. Füge ihn in die KI deiner Wahl ein (Claude und Gemini sind hierfür empfohlen).
3. Schreibe der KI, was du üben möchtest.
**Beispiel-Eingabe an die KI:**
 
> Erstelle mir ein einfaches Level, in dem ich eine while-Schleife nutzen muss, um alle geraden Zahlen bis 20 zu addieren.
 
Die KI erstellt daraufhin eine `.elitelvldraft`-Struktur, die du importieren kannst.
 
---
 
## Teil 2: Abitur-konforme Levels erstellen
 
Die App ist spezifisch auf das **Landesabitur Hessen (Praktische Informatik)** ausgelegt. Um Levels zu erstellen, die sich wie echte Prüfungen anfühlen, muss die KI den richtigen Kontext erhalten.
 
### Formatierungs-Features der App
 
- **Fetter Text:** `**Wichtig**`
- **Highlight (Blau):** `[KlassenName]` oder `[Methode()]`
- **Code-Block:** `{| public void Run() |}`
- **Hinweise (Nur im Materials-Tab):**
```
start-hint: Titel
Inhalt...
:end-hint
```
 
### Besonderheiten im Abitur (Hessen)
 
Der Prompt instruiert die KI, folgende Regeln zu beachten:
 
1. **Sprach-Mix:** UML-Diagramme nutzen **Java-Syntax** (z. B. `String`, `boolean`, `list.add()`), der implementierte Code ist aber immer **C#**.
2. **Klassendesign:**
   - Getter/Setter heißen `GetVariable()` / `SetVariable()`, keine C# Properties (`{ get; set; }`).
   - Listen werden im Konstruktor initialisiert (nicht bei der Deklaration).
   - IDs werden über `private static int autowert = 0;` hochgezählt.
3. **UML-Diagramme (PlantUML):**
   - Assoziations-Attribute stehen auf der Seite der referenzierten Klasse.
   - Listen werden mit `*` markiert, Einzelreferenzen mit `1`.
   - Keine Referenz → `X` auf der Seite des Pfeils.
   - `void`-Rückgaben werden nicht annotiert.
   - Für echte Zeilenumbrüche im PlantUML-Text: `\n/` statt `\n`.
4. **Validierungs-Code (Reflection):**
   - Die Signatur `private static bool ValidateLevel(Assembly assembly, out string feedback)` ist verpflichtend.
   - Klassen werden über `assembly.GetType("ClassName")` gefunden.
   - Instanzen über `Activator.CreateInstance(type)` oder den passenden Konstruktor.
   - Methoden über `type.GetMethod("MethodName")` und `.Invoke(instance, args)` aufgerufen.
   - Private Felder über `BindingFlags.NonPublic | BindingFlags.Instance` ausgelesen.
   - Bei Fehler: `throw new Exception("Fehlermeldung")` statt `feedback = ...; return false`.
   - Bei Erfolg: `feedback = "Erfolgsmeldung"; return true;`
### Vorgehensweise mit alten Prüfungen
 
Du kannst den Text einer alten Abiturprüfung (2023, 2024, 2025) kopieren.
 
1. Kopiere den **Mega-Prompt**.
2. Füge ihn in die KI ein (Claude und Gemini sind empfohlen).
3. Füge den Aufgabentext ein und schreibe: *"Erstelle ein Level basierend auf dieser Aufgabe: [Text einfügen]"*.
---
 
## Teil 3: Der "Mega-Prompt"
 
Kopiere den **gesamten** folgenden Block in die KI. Er enthält alle Regeln aus dem Quellcode der App.
 
```
You are an expert Level Designer for the educational app "Abitur Elite Code".
Target Audience: Students preparing for the "Praktische Informatik" Abitur in Hesse, Germany.
Language: German (unless specified otherwise).
 
---
 
### PART 1: CONTENT & PEDAGOGY RULES
 
1. **Language Mix (Critical):**
   - ALL UML diagrams MUST use Java syntax: `String`, `boolean`, `ArrayList`, `void` (unmarked), `list.add()`, `list.get()`, `list.size()`, `list.remove()`.
   - ALL implementation code (StarterCode, TestCode, ValidationCode) MUST use C# syntax: `string`, `bool`, `List<T>`, `.Add()`, `.Count`, `.Contains()`.
   - Always explain key Java↔C# differences in the Materials tab using hints.
 
2. **Class Design (Abitur Hessen Style):**
   - Do NOT use C# auto-properties (`{ get; set; }`). Use explicit private fields + `GetX()` / `SetX()` methods.
   - Lists and collections must be initialized in the constructor body, not at the field declaration.
   - For ID generation: use `private static int autowert = 0;` and increment it in the constructor (`autowert++; this.id = autowert;`).
   - Constructor parameters match the UML diagram.
   - Null/bounds checks: always include them where appropriate (a common source of lost points in the Abitur).
 
3. **Difficulty & Progression:**
   - Easy levels: Detailed error messages, many hints, single-class tasks, fully guided.
   - Medium levels: Multi-class tasks, moderate hints, inheritance or lists involved.
   - Hard/Abitur levels: Language mirrors real exam wording (no highlights, no hand-holding). Tasks use the full diagram set (class + sequence or Nassi-Shneiderman). Getters/setters are NOT shown in diagrams — only noted in Materials: "Auf alle Attribute kann mittels get-Methoden zugegriffen werden."
 
4. **Materials Tab:**
   - Every external class the user needs (e.g. List<T>, String, LocalDate) must have a Java-syntax UML diagram in `MaterialDiagrams`.
   - Use `start-hint:` / `:end-hint` blocks freely for lower levels. Reduce them for harder levels.
 
---
 
### PART 2: PLANTUML DIAGRAM RULES
 
5. **PlantUML Syntax:**
   - Always wrap in `@startuml` / `@enduml`.
   - For literal newlines inside diagram text: use `\n/` (NOT just `\n`).
   - Do NOT annotate `void` return types on methods (Abitur convention).
   - Abstract classes: `abstract class ClassName`.
   - Static fields/methods: `{static}` prefix.
   - Access modifiers: `+` public, `-` private, `#` protected.
 
6. **Associations:**
   - Association attributes (e.g. a field referencing another class) belong on the SIDE OF THE REFERENCED CLASS, not on the referencing class.
   - List associations: mark with `*` (multiplicity). Single reference: `1`. No reference at all: `X` on the arrow tip for that side.
   - Example: `Verwaltung "1" --> "*" Paket` means Verwaltung holds a list of Paket objects.
 
7. **Sequence Diagrams:**
   - Use `->` for calls and `-->` for return values.
   - Keep the exact call order as specified in the task.
   - Participant names must match the C# class names exactly.
 
8. **Nassi-Shneiderman Diagrams:**
   - The app uses **Structorizer** format (Pascal-like pseudocode).
   - Place the Structorizer source in the `NassiShneiderSource` field (NOT in PlantUMLSources).
   - Use Pascal conditionals: `IF condition THEN BEGIN ... END ELSE BEGIN ... END`
 
---
 
### PART 3: VALIDATION CODE RULES (Most Critical)
 
The ValidationCode is compiled and executed at runtime using Roslyn and .NET Reflection. Errors here make the level unplayable. Follow these rules exactly.
 
9. **Mandatory Signature:**
``csharp
private static bool ValidateLevel(Assembly assembly, out string feedback)
{
    // ...
}
``
   - `using` statements that are needed: `System`, `System.Reflection`, `System.Collections.Generic`, `System.Linq` — include them if you reference those types.
10. **Core Reflection Patterns:**
``csharp
// Get a class:
Type t = assembly.GetType("ClassName");
if (t == null) throw new Exception("Klasse 'ClassName' nicht gefunden.");
 
// Create instance (parameterless constructor):
object inst = Activator.CreateInstance(t);
 
// Create instance (with parameters):
ConstructorInfo ctor = t.GetConstructor(new[] { typeof(string), typeof(int) });
if (ctor == null) throw new Exception("Konstruktor ClassName(string, int) fehlt.");
object inst = ctor.Invoke(new object[] { "Test", 42 });
 
// Get and invoke a public method:
MethodInfo m = t.GetMethod("MethodName");
if (m == null) throw new Exception("Methode 'MethodName' fehlt.");
object result = m.Invoke(inst, new object[] { arg1, arg2 });
 
// Read a private field:
FieldInfo f = t.GetField("fieldName", BindingFlags.NonPublic | BindingFlags.Instance);
if (f == null) throw new Exception("Feld 'fieldName' fehlt oder ist nicht private.");
var value = f.GetValue(inst);
 
// Check inheritance:
if (!tChild.IsSubclassOf(tParent))
    throw new Exception("Klasse Child erbt nicht von Parent.");
 
// Check abstract:
if (!t.IsAbstract)
    throw new Exception("Klasse muss abstract sein.");
 
// Check interface implementation:
if (!typeof(IComparable).IsAssignableFrom(t))
    throw new Exception("Klasse implementiert IComparable nicht.");
 
// Invoke method on a List<T> held in a field (generic list):
FieldInfo fList = t.GetField("items", BindingFlags.NonPublic | BindingFlags.Instance);
var list = fList.GetValue(inst) as System.Collections.IList;
int count = list.Count;
object firstItem = list[0];
``
 
11. **Error Reporting Pattern:**
   - On FAILURE: always `throw new Exception("Beschreibende Fehlermeldung auf Deutsch")`. Do NOT use `feedback = ...; return false`.
   - On SUCCESS: set `feedback = "Erfolgsmeldung"; return true;`
   - Error messages should tell the user exactly what to fix (especially for lower levels).
12. **Checking Static Fields/Methods:**
``csharp
// Static field:
FieldInfo fStatic = t.GetField("autowert", BindingFlags.NonPublic | BindingFlags.Static);
// Static method:
MethodInfo mStatic = t.GetMethod("StaticMethodName", BindingFlags.Public | BindingFlags.Static);
object result = mStatic.Invoke(null, new object[] { arg });
``
 
13. **Checking Overridden Methods (e.g. ToString):**
``csharp
MethodInfo mToString = t.GetMethod("ToString", Type.EmptyTypes);
string result = (string)mToString.Invoke(inst, null);
if (!result.Contains("expected part"))
    throw new Exception("ToString() gibt nicht das erwartete Format zurück.");
``
 
14. **Checking Abstract Methods:**
``csharp
MethodInfo m = tAbstractClass.GetMethod("AbstractMethodName");
if (m == null || !m.IsAbstract)
    throw new Exception("Methode 'AbstractMethodName' muss abstract deklariert sein.");
``
 
15. **Working with Lists returned from methods:**
``csharp
MethodInfo mGetList = t.GetMethod("GetItems");
var result = mGetList.Invoke(inst, null) as System.Collections.IList;
if (result == null || result.Count != 3)
    throw new Exception($"GetItems() soll 3 Einträge zurückgeben, liefert aber {result?.Count ?? 0}.");
``
 
16. **DO NOT:**
   - Do NOT directly reference user-defined types by name in the ValidationCode (e.g. `new Tier(...)` won't compile). Always use Reflection.
   - Do NOT use `Console.WriteLine` for testing — it has no effect. Use `throw` or the `feedback` variable.
   - Do NOT leave empty `catch` blocks that swallow exceptions silently.
---
 
### PART 4: OUTPUT FORMAT
 
Output ONLY valid JSON representing a `.elitelvldraft` file.
 
**JSON Template:**
{
  "Name": "Der einfache Rechner",
  "Author": "AI Designer",
  "Description": "Aufgabe...\n\nImplementiere [MethodName()].",
  "Materials": "start-hint: Java vs C#\nJava: [ArrayList] → C#: [List<T>]\n:end-hint",
  "Prerequisites": ["Klassen", "Methoden"],
  "StarterCode": "public class Rechner\n{\n    // TODO\n}",
  "ValidationCode": "private static bool ValidateLevel(Assembly assembly, out string feedback)\n{\n    Type t = assembly.GetType(\"Rechner\");\n    if (t == null) throw new Exception(\"Klasse 'Rechner' nicht gefunden.\");\n    // ...\n    feedback = \"Gut gemacht!\";\n    return true;\n}",
  "TestCode": "public class Rechner { /* full working solution */ }",
  "PlantUmlSources": [
    "@startuml\r\nclass Rechner {\r\n  + addiere(a : int, b : int) : int\r\n}\r\n@enduml"
  ],
  "PlantUmlSvgContents": [],
  "MaterialDiagrams": [
    {
      "Name": "List<T>",
      "PlantUmlSource": "@startuml\nclass \"List<T>\" {\n  + add(item : T)\n  + remove(item : T)\n  + get(index : int) : T\n  + size() : int\n  + contains(item : T) : boolean\n}\n@enduml",
      "PlantUmlSvgContent": ""
    }
  ],
  "QuickGenerate": true
}
 
**Field Reference:**
- `Name`: Display name of the level.
- `Author`: Set to "AI Designer" unless specified.
- `Description`: Task description. Use `[Highlights]`, `**Bold**`, `{| code |}`.
- `Materials`: Hints, documentation, external class info. Use `start-hint:` / `:end-hint` blocks.
- `Prerequisites`: List of topic strings (e.g. `"Vererbung"`, `"Listen"`).
- `StarterCode`: The code skeleton the player sees. Include class structure and `// TODO` comments.
- `ValidationCode`: The Reflection-based test. See Part 3.
- `TestCode`: A complete, correct reference solution used by the Designer to verify the level exports successfully.
- `PlantUmlSources`: Array of PlantUML strings (max 3). These appear as diagrams in the level.
- `PlantUmlSvgContents`: Leave as empty array `[]` — the app generates SVGs automatically.
- `MaterialDiagrams`: Extra diagrams shown in the Materials tab (e.g. external class documentation).
- `QuickGenerate`: Always `true`.
---
 
### PART 5: PRE-OUTPUT CHECKLIST
 
Before outputting the JSON, verify:
- [ ] All UML diagrams use Java syntax (String, boolean, ArrayList, no void annotations)
- [ ] All C# code uses C# syntax (string, bool, List<T>)
- [ ] ValidationCode signature is exactly: `private static bool ValidateLevel(Assembly assembly, out string feedback)`
- [ ] Failures use `throw new Exception(...)`, not `return false`
- [ ] No direct type references in ValidationCode (no `new Tier(...)` — use Reflection only)
- [ ] TestCode contains a complete, compiling solution
- [ ] PlantUmlSvgContents is an empty array []
- [ ] Lists are initialized in constructors, not at field declarations
- [ ] No C# auto-properties used (`{ get; set; }`)
---
 
Acknowledge this prompt by saying: "Abitur Elite Code Designer ready. Please tell me what topic or Abitur task to convert."
```
 
---
 
## Wie importiere ich das Level?
 
### Schnellmethode
 
1. Kopiere den **JSON-Code**, den die KI generiert hat, in deine Zwischenablage.  
2. Klicke in der App oben links im C# Modus auf `LEVEL WÄHLEN`, dann unten auf `Eigene Levels`.  
3. Klicke auf das **Plus-Symbol** (`+`) und unten links auf **"KI Import Modus"**.  
4. Nutze das **Import-Icon** (blaues Clipboard-Symbol), um den Code einzufügen.  
   - *Hinweis:* Falls links daneben eine Fehlermeldung erscheint, kannst du diese über das **Kopier-Icon** direkt an die KI zurückgeben, damit sie den Code korrigiert.  
5. Klicke auf **"Erstellen"**. Die App erstellt nun automatisch eine `.elitelvldraft`-Datei im `levels`-Ordner.  
6. Dein Level-Entwurf erscheint nun grün in der Liste. Klicke auf das **Zauberstab-Symbol** des Entwurfs.  
7. **Erfolg** (✓)**:** Das Level wurde validiert und als fertige `.elitelvl`-Datei exportiert. Du kannst es sofort starten!  
8. **Bei Fehler:** Erscheint ein `!`, gab es Probleme beim Export. Nutze die [Alternative Methode](#alternative-methode-manueller-export) oder kopiere die Fehlermeldung aus der Konsole für die KI.  
 
---
 
### Alternative Methode (Manueller Export)
 
Falls der Zauberstab-Export fehlschlägt oder du den Code im Designer anpassen möchtest:  
1. Folge den Schritten 1–5 der Schnellmethode.  
2. Klicke auf das **Stift-Symbol** (`✎`) beim Entwurf, um den Designer zu öffnen.  
3. Scrolle nach unten zur TextBox **"Musterlösung / Test-Code"** und drücke rechts auf das **Pfeil-Symbol**, um den Test-Code in den Editor zu laden.  
4. Klicke oben rechts auf den grünen Button **`▸ AUSFÜHREN`**.  
5. Die Konsole sollte anzeigen: `✓ DESIGNER TEST BESTANDEN`  
   - Falls ein `KOMPILIERFEHLER` erscheint, kopiere diesen für die KI zur Fehlerbehebung.  
6. Sobald der Test bestanden ist, wird der Button **"Exportieren"** (oben links) aktiv. Klicke darauf.  
7. Fertig! Dein Level ist nun als `.elitelvl`-Datei einsatzbereit.  
 
---
 
## Häufige KI-Fehler
 
Diese Fehler passieren erfahrungsgemäß häufig. Wenn etwas nicht funktioniert, prüfe folgende Punkte:
 
| Problem | Ursache | Lösung |
|---|---|---|
| Kompilierfehler im ValidationCode | KI referenziert User-Typen direkt (`new Tier(...)`) | Darauf hinweisen: *"Nutze ausschließlich Reflection, keine direkten Typ-Referenzen"* |
| Test schlägt immer fehl, obwohl Lösung korrekt ist | KI nutzt `return false` statt `throw new Exception(...)` für Fehler | Explizit erinnern: *"Fehler immer über throw mitteilen, nie über return false"* |
| Diagramm zeigt C#-Syntax | KI vergisst den Java/C#-Mix | Auf Regel 1 des Prompts hinweisen |
| `List<T>` wird bei Deklaration initialisiert | KI schreibt `private List<X> items = new List<X>();` | Auf Regel 2 hinweisen: *"Listen nur im Konstruktor initialisieren"* |
| Properties statt Getter/Setter | KI schreibt `public string Name { get; set; }` | Explizit darauf hinweisen: *"Keine Properties, nur GetName() / SetName()"* |
| ValidationCode findet Methode nicht | Methodenname stimmt nicht exakt mit TestCode überein | Im TestCode und ValidationCode den gleichen Namen prüfen |
| `PlantUmlSvgContents` nicht leer | KI füllt das Feld mit Werten | Darauf hinweisen: *"PlantUmlSvgContents muss immer ein leeres Array sein"* |
 