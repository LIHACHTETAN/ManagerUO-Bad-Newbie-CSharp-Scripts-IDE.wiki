# UO.GetMenuItemsEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Elemente des bereits geöffneten alten Servermenüs.

## Genaue Syntax

```text
UO.GetMenuItemsEx(Caption:Any) -> Any
```

## Parameter

- `Caption` — Teilzeichenfolge des alten Servermenütitels; Suche OrdinalIgnoreCase. Eine leere Zeile entspricht einer beliebigen Überschrift.

## Rückgabewert

Array-Zeilen. Die Zeilen graphicHex|hueHex|index|name, zum Beispiel 0x0001|0x0000|1|choice. Das Fehlen eines geeigneten Menüs führt zu einem leeren Array.

## Verhalten

- Das letzte Nicht-Disposed-Menü mit einer passenden Titelteilzeichenfolge wird ausgewählt. Der Befehl öffnet das Menü nicht, setzt hook nicht und wählt das Element nicht aus. Dies ist kein Kontextmenü und kein regulärer Server gump.
- Die Reihenfolge entspricht den Punkten des Modells. Die Liste ist eine Momentaufnahme; Nachfolgende Menüänderungen aktualisieren das gespeicherte Array nicht.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest die Elemente des bereits geöffneten alten Servermenüs. Zu diesem Zeitpunkt werden `GetMenuItems` aufgerufen. Das letzte Nicht-Disposed-Menü mit einer passenden Titelteilzeichenfolge wird ausgewählt. Der Befehl öffnet das Menü nicht, setzt hook nicht und wählt das Element nicht aus. Dies ist kein Kontextmenü und kein regulärer Server gump. Die Reihenfolge entspricht den Punkten des Modells. Die Liste ist eine Momentaufnahme; Nachfolgende Menüänderungen aktualisieren das gespeicherte Array nicht.

```csharp
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. StringArray

Die `StringArray`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `StringArray`.

#### 3. StringArray

Die `StringArray`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `StringArray`.

#### 4. GetMenuItems

Die `GetMenuItems`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string[] GetMenuItems(string caption, bool extended) => Invoke(() =>
        {
            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed
                && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0);
            return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetMenuItems`.

#### 5. GetYokoItemsEx

Die `GetYokoItemsEx`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
internal string[] GetYokoItemsEx() => Items.Select(i => $"0x{i.Graphic:X4}|0x{i.Hue:X4}|{i.Index}|{i.Name}").ToArray();
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; Funktion `GetYokoItemsEx`.

Ergebnis des externen Befehls: Array Zeilen. Die Zeilen graphicHex|hueHex|index|name, zum Beispiel 0x0001|0x0000|1|choice. Das Fehlen eines geeigneten Menüs führt zu einem leeren Array.


## Beispiele

### Alle Artikel anzeigen

```vb
# Alle Artikel anzeigen
#
# Liest die Elemente des bereits geöffneten alten Servermenüs.
#
# Array-Zeilen. Die Zeilen graphicHex|hueHex|index|name, zum Beispiel 0x0001|0x0000|1|choice.
# Das Fehlen eines geeigneten Menüs führt zu einem leeren Array.

SUB Main()
    # Ein leeres Array ist schleifensicher.

    # Ein leeres Array ist schleifensicher.
    VAR items = UO.GetMenuItemsEx('')
    FOR i = 0 TO GetArrayLength(items)-1
        UO.Print(items[i])
    NEXT
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein leeres Array ist schleifensicher.

### Erster Punkt

```vb
# Erster Punkt
#
# Liest die Elemente des bereits geöffneten alten Servermenüs.
#
# Array-Zeilen. Die Zeilen graphicHex|hueHex|index|name, zum Beispiel 0x0001|0x0000|1|choice.
# Das Fehlen eines geeigneten Menüs führt zu einem leeren Array.

SUB Main()
    # Der Index 0 ist nach Überprüfung der Größe nur lesbar.

    # Der Index 0 ist nach Überprüfung der Größe nur lesbar.
    VAR items = UO.GetMenuItemsEx('')
    IF GetArrayLength(items) > 0 THEN
        UO.Print(items[0])
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Index 0 ist nach Überprüfung der Größe nur lesbar.

### Speichern Sie den Snapshot vor dem Schließen

```vb
# Speichern Sie den Snapshot vor dem Schließen
#
# Liest die Elemente des bereits geöffneten alten Servermenüs.
#
# Array-Zeilen. Die Zeilen graphicHex|hueHex|index|name, zum Beispiel 0x0001|0x0000|1|choice.
# Das Fehlen eines geeigneten Menüs führt zu einem leeren Array.

SUB Main()
    # Das Array bleibt auch nach Abbruch des Servermenüs verfügbar.

    # Das Array bleibt auch nach Abbruch des Servermenüs verfügbar.
    VAR items = UO.GetMenuItemsEx('')
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Array bleibt auch nach Abbruch des Servermenüs verfügbar.

---

[ru](API-UO-GetMenuItemsEx) · [en](API-UO-GetMenuItemsEx-en) · [uk](API-UO-GetMenuItemsEx-uk) · [de](API-UO-GetMenuItemsEx-de) · [fr](API-UO-GetMenuItemsEx-fr) · [it](API-UO-GetMenuItemsEx-it) · [es](API-UO-GetMenuItemsEx-es) · [zh-tw](API-UO-GetMenuItemsEx-zh-tw) · [ja](API-UO-GetMenuItemsEx-ja) · [ko](API-UO-GetMenuItemsEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
