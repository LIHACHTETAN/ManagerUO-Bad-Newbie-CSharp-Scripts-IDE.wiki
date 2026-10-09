# UO.AddJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt einen lokalen Textfilter für Spielprotokolleinträge ClassicUO hinzu.

## Genaue Syntax

```text
UO.AddJournalIgnore(Str:Any) -> Unit
```

## Parameter

- `Str` — ein nicht leeres Textfragment, das im Text des Protokolleintrags durchsucht werden soll.

## Rückgabewert

`Unit`. Der Befehl gibt die Anzahl der Übereinstimmungen nicht zurück.

## Verhalten

- Der Text ist an den Rändern abgeschnitten; Es wird keine Leerzeile hinzugefügt. Bei der Überprüfung eines Datensatzes erfolgt die Suche nach einem Teilstring ohne Berücksichtigung der Groß-/Kleinschreibung. Der übereinstimmende Eintrag wird lokal im Client-Protokoll ausgeblendet; Der Server empfängt den Filter nicht. `UO.ClearJournalIgnore()` löscht alle hinzugefügten Textfilter. Bereits angezeigte Einträge werden beim Löschen nicht wiederhergestellt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Fügt einen lokalen Textfilter für ClassicUO-Spielprotokolleinträge hinzu. Zu diesem Zeitpunkt werden `AddJournalIgnore` aufgerufen. Der Text ist an den Rändern abgeschnitten; Es wird keine Leerzeile hinzugefügt. Bei der Überprüfung eines Datensatzes erfolgt die Suche nach einem Teilstring ohne Berücksichtigung der Groß-/Kleinschreibung. Der übereinstimmende Eintrag wird lokal im Client-Protokoll ausgeblendet; Der Server empfängt den Filter nicht. `UO.ClearJournalIgnore()` löscht alle hinzugefügten Textfilter. Bereits angezeigte Einträge werden beim Löschen nicht wiederhergestellt.

```csharp
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. AddJournalIgnore

Die `AddJournalIgnore`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `AddJournalIgnore`.

#### 3. AddYokoIgnoredText

Die `AddYokoIgnoredText`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; Funktion `AddYokoIgnoredText`.

#### 4. ShouldDisplay

Die `ShouldDisplay`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; Funktion `ShouldDisplay`.

Externes Befehlsergebnis: `Unit`. Der Befehl gibt die Anzahl der Übereinstimmungen nicht zurück.


## Beispiele

### Verstecke neue Beiträge, die diesen Satz enthalten.

```vb
# Verstecke neue Beiträge, die diesen Satz enthalten.
#
# Fügt einen lokalen Textfilter für Spielprotokolleinträge ClassicUO hinzu.
#
# `Unit`. Der Befehl gibt die Anzahl der Übereinstimmungen nicht zurück.

SUB Main()
    # Verstecke neue Beiträge, die diesen Satz enthalten.

    # Verstecke neue Beiträge, die diesen Satz enthalten.
    UO.AddJournalIgnore('You see')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Verstecke neue Beiträge, die diesen Satz enthalten.

### Der Filter sucht nach einer Teilzeichenfolge, bei der die Groß-/Kleinschreibung nicht beachtet wird.

```vb
# Der Filter sucht nach einer Teilzeichenfolge, bei der die Groß-/Kleinschreibung nicht beachtet
# wird.
#
# Fügt einen lokalen Textfilter für Spielprotokolleinträge ClassicUO hinzu.
#
# `Unit`. Der Befehl gibt die Anzahl der Übereinstimmungen nicht zurück.

SUB Main()
    # Der Filter sucht nach einer Teilzeichenfolge, bei der die Groß-/Kleinschreibung nicht beachtet
    # wird.

    # Der Filter sucht nach einer Teilzeichenfolge, bei der die Groß-/Kleinschreibung nicht beachtet wird.
    VAR phrase = 'vendor'
    UO.AddJournalIgnore(phrase)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Filter sucht nach einer Teilzeichenfolge, bei der die Groß-/Kleinschreibung nicht beachtet wird.

### Durch mehrere Aufrufe werden unabhängige Textfilter hinzugefügt.

```vb
# Durch mehrere Aufrufe werden unabhängige Textfilter hinzugefügt.
#
# Fügt einen lokalen Textfilter für Spielprotokolleinträge ClassicUO hinzu.
#
# `Unit`. Der Befehl gibt die Anzahl der Übereinstimmungen nicht zurück.

SUB Main()
    # Durch mehrere Aufrufe werden unabhängige Textfilter hinzugefügt.

    # Durch mehrere Aufrufe werden unabhängige Textfilter hinzugefügt.
    UO.AddJournalIgnore('You see')
    UO.AddJournalIgnore('vendor')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Durch mehrere Aufrufe werden unabhängige Textfilter hinzugefügt.

---

[ru](API-UO-AddJournalIgnore) · [en](API-UO-AddJournalIgnore-en) · [uk](API-UO-AddJournalIgnore-uk) · [de](API-UO-AddJournalIgnore-de) · [fr](API-UO-AddJournalIgnore-fr) · [it](API-UO-AddJournalIgnore-it) · [es](API-UO-AddJournalIgnore-es) · [zh-tw](API-UO-AddJournalIgnore-zh-tw) · [ja](API-UO-AddJournalIgnore-ja) · [ko](API-UO-AddJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
