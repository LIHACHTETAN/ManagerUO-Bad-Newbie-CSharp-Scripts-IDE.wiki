# UO.CharacterTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Titel des Charakters.

## Genaue Syntax

```text
UO.CharacterTitle() -> String
```

## Parameter

Keine Parameter.

## Rückgabewert

String ist ein dem Client bekannter Titel. Eine leere Zeichenfolge bedeutet einen leeren/unbekannten Wert oder kein Objekt. Dies ist nicht serial und nicht der Profilpfad. Der Spielname/Titel ist nicht entsprechend der IDE-Sprache übersetzt.

## Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. RegisterCharacterGetterAliases

Liest den Titel des Charakters. Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern. Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

void AddText(Func<string> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddText(() => bridge.CharacterTitle, "CharTitle", "CharacterTitle");
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `RegisterCharacterGetterAliases`.

#### 2. Invoke

Liest den Titel des Charakters. String ist ein dem Client bekannter Titel. Eine leere Zeichenfolge bedeutet einen leeren/unbekannten Wert oder kein Objekt. Dies ist nicht serial und nicht der Profilpfad. Der Spielname/Titel ist nicht entsprechend der IDE-Sprache übersetzt.

```csharp
public string CharacterTitle => Invoke(() => CurrentPlayer?.Title ?? string.Empty);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Invoke`.

Ergebnis des externen Teams: String ist ein dem Auftraggeber bekannter Titel. Eine leere Zeichenfolge bedeutet einen leeren/unbekannten Wert oder kein Objekt. Dies ist nicht serial und nicht der Profilpfad. Der Spielname/Titel ist nicht entsprechend der IDE-Sprache übersetzt.


## Beispiele

### Text nach Anmeldung anzeigen

```vb
# Text nach Anmeldung anzeigen
#
# Liest den Titel des Charakters.
#
# String ist ein dem Client bekannter Titel. Eine leere Zeichenfolge bedeutet einen
# leeren/unbekannten Wert oder kein Objekt. Dies ist nicht serial und nicht der Profilpfad. Der
# Spielname/Titel ist nicht entsprechend der IDE-Sprache übersetzt.

SUB Main()
    # Es sind keine Parameter vorhanden: self lesen.
    # Die leere Zeichenfolge wird explizit behandelt; Dies ist nicht der Text "0".

    # Es sind keine Parameter vorhanden: self lesen.
    VAR text = UO.CharacterTitle()
    IF text <> '' THEN
        UO.Print(text)
    ELSE
        UO.Print('Text is unavailable')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es sind keine Parameter vorhanden: self lesen.
- Die leere Zeichenfolge wird explizit behandelt; Dies ist nicht der Text "0".

### Text zur Protokollnachricht hinzufügen

```vb
# Text zur Protokollnachricht hinzufügen
#
# Liest den Titel des Charakters.
#
# String ist ein dem Client bekannter Titel. Eine leere Zeichenfolge bedeutet einen
# leeren/unbekannten Wert oder kein Objekt. Dies ist nicht serial und nicht der Profilpfad. Der
# Spielname/Titel ist nicht entsprechend der IDE-Sprache übersetzt.

SUB Main()
    # Ihr Zeichen wird gelesen, der Wert wird als Zeile gespeichert.
    # Der +-Operator verbindet Zeichenfolgen; STR wird für dieses Ergebnis nicht benötigt.

    # Ihr Zeichen wird gelesen, der Wert wird als Zeile gespeichert.
    VAR text = UO.CharacterTitle()
    UO.Print('Player титул: ' + text)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ihr Zeichen wird gelesen, der Wert wird als Zeile gespeichert.
- Der +-Operator verbindet Zeichenfolgen; STR wird für dieses Ergebnis nicht benötigt.

### Vergleichen Sie zwei Fotos

```vb
# Vergleichen Sie zwei Fotos
#
# Liest den Titel des Charakters.
#
# String ist ein dem Client bekannter Titel. Eine leere Zeichenfolge bedeutet einen
# leeren/unbekannten Wert oder kein Objekt. Dies ist nicht serial und nicht der Profilpfad. Der
# Spielname/Titel ist nicht entsprechend der IDE-Sprache übersetzt.

SUB Main()
    # Beide Aufrufe beziehen sich auf self; WAIT legt die Pause 1000 ms fest.
    # Der Unterschied kann bedeuten, dass Daten aktualisiert werden oder die Welt verlassen wird.
    # Das Beispiel ändert weder den Namen noch den Titel.

    # Beide Aufrufe beziehen sich auf self; WAIT legt die Pause 1000 ms fest.
    VAR previous = UO.CharacterTitle()
    WAIT(1000)
    VAR current = UO.CharacterTitle()
    IF previous <> current THEN
        UO.Print('Updated text: ' + current)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Beide Aufrufe beziehen sich auf self; WAIT legt die Pause 1000 ms fest.
- Der Unterschied kann bedeuten, dass Daten aktualisiert werden oder die Welt verlassen wird. Das Beispiel ändert weder den Namen noch den Titel.

---

[ru](API-UO-CharacterTitle) · [en](API-UO-CharacterTitle-en) · [uk](API-UO-CharacterTitle-uk) · [de](API-UO-CharacterTitle-de) · [fr](API-UO-CharacterTitle-fr) · [it](API-UO-CharacterTitle-it) · [es](API-UO-CharacterTitle-es) · [zh-tw](API-UO-CharacterTitle-zh-tw) · [ja](API-UO-CharacterTitle-ja) · [ko](API-UO-CharacterTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
