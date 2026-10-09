# UO.AddGumpIgnoreByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt den numerischen Wert ID gump zur lokalen Ausschlussliste hinzu, die von `UO.GetGumpInfo` verwendet wird.

## Genaue Syntax

```text
UO.AddGumpIgnoreByID(ID:Any) -> Unit
```

## Parameter

- `ID` — Numerisch ID gump, das `UO.GetGumpInfo` zurückgibt.

## Rückgabewert

`Unit`. Durch das Hinzufügen von ID wird das Fenster nicht geschlossen und es wird auch nicht bestätigt, dass der Server es verarbeitet hat.

## Verhalten

- Die Liste wird im aktuellen Zustand BASIC runtime gespeichert. Wenn ID mit dem aktuellen gump übereinstimmt, gibt der nachfolgende `UO.GetGumpInfo(index)` ein leeres Array zurück. Der Befehl schließt gump nicht und ändert auch nicht die Liste der sichtbaren Fenster. `UO.ClearGumpsIgnore()` löscht Ausnahmen für ID und serial.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Fügt den numerischen Wert ID gump zur lokalen Ausschlussliste hinzu, die von `UO.GetGumpInfo` verwendet wird. Der Status von `IgnoredGumpIds` wird gelesen oder geändert. Die Liste wird im aktuellen Zustand BASIC runtime gespeichert. Wenn ID mit dem aktuellen gump übereinstimmt, gibt der nachfolgende `UO.GetGumpInfo(index)` ein leeres Array zurück. Der Befehl schließt gump nicht und ändert nicht die Liste der sichtbaren Fenster. `UO.ClearGumpsIgnore()` löscht Ausnahmen für ID und serial.

```csharp
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Externes Befehlsergebnis: `Unit`. Durch das Hinzufügen von ID wird das Fenster nicht geschlossen und es wird auch nicht bestätigt, dass der Server es verarbeitet hat.


## Beispiele

### Schließen Sie gump mit ID 123 aus dem Ergebnis von UO.GetGumpInfo aus.

```vb
# Schließen Sie gump mit ID 123 aus dem Ergebnis von UO.GetGumpInfo aus.
#
# Fügt den numerischen Wert ID gump zur lokalen Ausschlussliste hinzu, die von `UO.GetGumpInfo`
# verwendet wird.
#
# `Unit`. Durch das Hinzufügen von ID wird das Fenster nicht geschlossen und es wird auch nicht
# bestätigt, dass der Server es verarbeitet hat.

SUB Main()
    # Schließen Sie gump mit ID 123 aus dem Ergebnis von UO.GetGumpInfo aus.

    # Schließen Sie gump mit ID 123 aus dem Ergebnis von UO.GetGumpInfo aus.
    UO.AddGumpIgnoreByID(123)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Schließen Sie gump mit ID 123 aus dem Ergebnis von UO.GetGumpInfo aus.

### Speichern Sie ID in einer Variablen, bevor Sie eine Ausnahme hinzufügen.

```vb
# Speichern Sie ID in einer Variablen, bevor Sie eine Ausnahme hinzufügen.
#
# Fügt den numerischen Wert ID gump zur lokalen Ausschlussliste hinzu, die von `UO.GetGumpInfo`
# verwendet wird.
#
# `Unit`. Durch das Hinzufügen von ID wird das Fenster nicht geschlossen und es wird auch nicht
# bestätigt, dass der Server es verarbeitet hat.

SUB Main()
    # Speichern Sie ID in einer Variablen, bevor Sie eine Ausnahme hinzufügen.

    # Speichern Sie ID in einer Variablen, bevor Sie eine Ausnahme hinzufügen.
    VAR ignoredId = 123
    UO.AddGumpIgnoreByID(ignoredId)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Speichern Sie ID in einer Variablen, bevor Sie eine Ausnahme hinzufügen.

### Fügen Sie etwas ID hinzu; Jede Ausnahme betrifft GetGumpInfo.

```vb
# Fügen Sie etwas ID hinzu; Jede Ausnahme betrifft GetGumpInfo.
#
# Fügt den numerischen Wert ID gump zur lokalen Ausschlussliste hinzu, die von `UO.GetGumpInfo`
# verwendet wird.
#
# `Unit`. Durch das Hinzufügen von ID wird das Fenster nicht geschlossen und es wird auch nicht
# bestätigt, dass der Server es verarbeitet hat.

SUB Main()
    # Fügen Sie etwas ID hinzu; Jede Ausnahme betrifft GetGumpInfo.

    # Fügen Sie etwas ID hinzu; Jede Ausnahme betrifft GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
    UO.AddGumpIgnoreByID(456)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Fügen Sie etwas ID hinzu; Jede Ausnahme betrifft GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreByID) · [en](API-UO-AddGumpIgnoreByID-en) · [uk](API-UO-AddGumpIgnoreByID-uk) · [de](API-UO-AddGumpIgnoreByID-de) · [fr](API-UO-AddGumpIgnoreByID-fr) · [it](API-UO-AddGumpIgnoreByID-it) · [es](API-UO-AddGumpIgnoreByID-es) · [zh-tw](API-UO-AddGumpIgnoreByID-zh-tw) · [ja](API-UO-AddGumpIgnoreByID-ja) · [ko](API-UO-AddGumpIgnoreByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
