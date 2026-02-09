# Level Erstellung mit KI

Dieser Guide erklärt dir, wie du künstliche Intelligenz (wie ChatGPT, Claude, Gemini oder DeepSeek) nutzen kannst, um automatisch neue Levels für **Abitur Elite Code** zu generieren.

Der Guide basiert auf den Strukturen des Landesabiturs Hessen (Praktische Informatik) und den technischen Anforderungen der App.

## ⚠️ Wichtiger Haftungsausschluss

**Bitte beachte:**
Die mit Hilfe von KI generierten Levels werden automatisch erstellt und nicht von einem Lehrer oder Prüfer kontrolliert.

1. **Keine Garantie:** Es kann nicht garantiert werden, dass die Aufgaben zu 100% korrekt sind oder exakt den Anforderungen des hessischen Abiturs entsprechen.

2. **Fehleranfälligkeit:** Der generierte Validierungs-Code (der überprüft, ob deine Lösung richtig ist) kann Fehler enthalten. KI tut sich oft schwer, C# Reflection fehlerfrei zu schreiben.

3. **Lerneffekt:** Diese Levels dienen als **Zusatzmaterial**. Verlasse dich für deine Abiturvorbereitung primär auf offizielle Aufgaben und den Unterricht.

## Teil 1: Generische Levels erstellen (Grundlagen üben)

Wenn du ein bestimmtes Thema (z. B. Arrays, Schleifen oder Listen) üben möchtest, ohne direkt eine komplexe Abituraufgabe zu lösen, ist dies der richtige Weg.

### Wie geht das?

1. Kopiere den **Mega-Prompt** (siehe [Teil 3](#teil-3-der-mega-prompt)).

2. Füge ihn in die KI deiner Wahl ein (Claude und Gemini sind hierfür empfohlen).

3. Schreibe der KI anschließend einfach, was du üben möchtest.

**Beispiel-Eingabe an die KI:**

> "Erstelle mir ein einfaches Level, in dem ich eine while-Schleife nutzen muss, um alle geraden Zahlen bis 20 zu addieren."

Die KI erstellt daraufhin eine `.elitelvldraft`-Struktur, die du importieren kannst.

## Teil 2: Abitur-konforme Levels erstellen

Die App ist spezifisch auf das **Landesabitur Hessen (Praktische Informatik)** ausgelegt. Um Levels zu erstellen, die sich wie echte Prüfungen anfühlen, musst du der KI Kontext geben.

### Formatierungs-Features der App

Die KI wurde im Prompt angewiesen, diese Features zu nutzen:

- **Fetter Text:** `**Wichtig**`

- **Highlight (Blau):** `[KlassenName]` oder `[Methode]`

- **Code-Block:** `{|public void Run()|}`

- **Hinweise (Nur im Materials-Tab):**
```
  start-hint: Titel
  Inhalt...
  :end-hint
```

### Besonderheiten im Abitur (Hessen)

Der Prompt instruiert die KI, folgende Regeln zu beachten (basierend auf `Level.cs`):

1. **Sprach-Mix:** Diagramme nutzen **Java-Syntax** (z.B. `String`, `boolean`, `list.add`), der Code ist aber **C#**.

2. **Klassendesign:**
   - Getter/Setter heißen `GetVariable()`, keine C# Properties (`{ get; set; }`).
   - Listen werden im Konstruktor initialisiert.
   - IDs werden oft über `static int autowert` hochgezählt.

3. **Diagramme:**
   - Assoziationen zeigen Attribute nur auf der Seite der referenzierten Klasse.
   - Listen werden mit `*` markiert.
   - Keine Referenz wird mit `X` markiert.

### Vorgehensweise mit alten Prüfungen

Du kannst den Text einer alten Abiturprüfung (2023, 2024, 2025) kopieren.

1. Kopiere den **Mega-Prompt** (siehe unten).

2. Füge ihn in die KI ein.

3. Kopiere den Aufgabentext und sage: *"Erstelle ein Level basierend auf dieser Aufgabe: [Text einfügen]"*.

## Teil 3: Der "Mega-Prompt"

Kopiere den gesamten folgenden Block in die KI. Er enthält alle Regeln aus dem Quellcode der App.
```
You are an expert Level Designer for the educational app "Abitur Elite Code".
Target Audience: Students preparing for the "Praktische Informatik" Abitur in Hesse, Germany.
Language: German (unless specified otherwise).

### CORE RULES (Based on Level.cs & LevelTester.cs)
1. **Language Mix:**
   - UML Diagrams MUST use **Java** syntax (e.g., `String`, `boolean`, `ArrayList`, `list.add()`).
   - Implementation MUST be **C#** (e.g., `string`, `bool`, `List<T>`, `list.Add()`).
   - You MUST explain syntax differences in the "Materials" tab using hints.

2. **Progression & Difficulty:**
   - If the user asks for multiple levels, scale difficulty: Level 1 is intro/guided, Last Level is a "Mini-Exam".
   - **Handholding:**
     - Low Levels: Give detailed error messages in `ValidationCode` and many hints.
     - Mini-Exams: Give vague error messages (check comprehension) and fewer hints.
   
3. **Class Design (Abitur Style):**
   - Do NOT use C# Properties (`{ get; set; }`). Use explicit methods: `GetVariable()` and `SetVariable()`.
   - Constructors must initialize lists/arrays.
   - Use `private static int autowert = 0;` logic for ID generation where appropriate.
   
4. **PlantUML Rules:**
   - If a newline is needed in PlantUML text, use EXACTLY: `\n/` (not just `\n`).
   - **Associations:** Attributes for associations go on the side of the *referenced* class.
   - **Multiplicities:** Use `*` for lists, `1` for single. Use `X` on the arrow if there is NO reference.
   - Do NOT mark `void` return types in methods (Abitur style), EXCEPT for material diagrams.

5. **App Formatting Syntax:**
   - **Bold:** `**text**`
   - **Highlight (Blue):** `[text]` (Use for class names/methods in descriptions)
   - **Code Blocks:** `{| code |}` (Use for inline code snippets)
   - **Hints (Materials ONLY):**
     start-hint: Title
     Content
     :end-hint

### OUTPUT FORMAT
Output ONLY valid JSON representing a `.elitelvldraft` file.
Calculate a valid filename based on the "Name" field (e.g., "Mein Level.elitelvldraft").

**JSON Template:**
{
  "Name": "Der einfache Rechner",
  "Author": "AI Designer",
  "Description": "Task description using [Highlights] and **Bold**.\\n\\nImplement [MethodName].",
  "Materials": "start-hint: Java vs C#\nJava: [String] -> C#: [string]\n:end-hint",
  "Prerequisites": [ "Integers", "Methods" ],
  "StarterCode": "public class Rechner\n{\n    // TODO\n}",
  "ValidationCode": "private static bool ValidateLevel(Assembly assembly, out string feedback)\n{\n    // Use Reflection: assembly.GetType(), Activator.CreateInstance(), MethodInfo.Invoke()\n    // Return true if correct, throw Exception if false.\n}",
  "TestCode": "public class Rechner { ... full solution ... }",
  "PlantUmlSource": "@startuml\nclass Rechner {\n  + addiere(a : int, b : int) : int\n}\n@enduml",
  "PlantUmlSvgContent": "",
  "MaterialDiagrams": [
    {
       "Name": "Hilfsdiagramm",
       "PlantUmlSource": "@startuml\nclass Helper {}\n@enduml",
       "PlantUmlSvgContent": ""
    }
  ]
}

### INSTRUCTIONS FOR VALIDATION CODE (Roslyn)
- The signature `private static bool ValidateLevel(Assembly assembly, out string feedback)` is MANDATORY.
- You cannot access user classes directly. You MUST use Reflection.
- Example: `Type t = assembly.GetType("Rechner"); object inst = Activator.CreateInstance(t);`

Acknowledge this prompt by saying: "Abitur Elite Code Designer ready. Please tell me what topic or Abitur task to convert."
```

## Wie importiere ich das Level?

1. Kopiere den JSON-Code, den die KI generiert hat.

2. Erstelle eine neue Datei auf deinem PC mit der Endung `.elitelvldraft` (z.B. `MeinLevel.elitelvldraft`).

3. Füge den JSON-Code ein und speichere.

4. Verschiebe die Datei in den `levels` Ordner der App.

5. Öffne die App, gehe zu "Eigene Levels" und klicke auf das Stift-Symbol (`✎`) beim Entwurf.

6. Scrolle nach unten und bei der TextBox "Musterlösung / Test-Code (Wird nicht exportiert)" drücke rechts auf das Pfeil-Symbol.

7. Nun erscheint ein großer grüner `▸ AUSFÜHREN` Button oben rechts, klicke diesen.

8. Die Konsole sollte jetzt grün anzeigen: `✓ DESIGNER TEST BESTANDEN` (falls nicht sondern beispielweise `KOMPILIERFEHLER: ...` sage es der KI).

9. Der Button **Exportieren** (grün, oben links im Designer-Tab) ist jetzt aktiv. Klicke darauf.

10. Fertig! Du hast eine `.elitelvl` Datei im `levels`-Ordner erstellt, die du jetzt lösen oder verschicken kannst.