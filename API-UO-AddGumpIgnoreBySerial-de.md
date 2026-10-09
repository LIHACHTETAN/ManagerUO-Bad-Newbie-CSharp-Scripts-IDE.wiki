# UO.AddGumpIgnoreBySerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fügt serial gump zur lokalen Ausschlussliste hinzu, die von `UO.GetGumpInfo` verwendet wird.

## Genaue Syntax

```text
UO.AddGumpIgnoreBySerial(Serial:Any) -> Unit
```

## Parameter

- `Serial` — Numerisch serial gump, das `UO.GetGumpInfo` zurückgibt.

## Rückgabewert

`Unit`. Durch das Hinzufügen von serial wird das Fenster nicht geschlossen und es wird auch nicht bestätigt, dass der Server es verarbeitet hat.

## Verhalten

- Die Liste wird im aktuellen Zustand BASIC runtime gespeichert. Wenn serial mit dem aktuellen gump übereinstimmt, gibt der nachfolgende `UO.GetGumpInfo(index)` ein leeres Array zurück. Der Befehl schließt gump nicht und ändert auch nicht die Liste der sichtbaren Fenster. `UO.ClearGumpsIgnore()` löscht Ausnahmen für serial und ID.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Fügt serial gump zur lokalen Ausschlussliste hinzu, die von `UO.GetGumpInfo` verwendet wird. Der Status von `IgnoredGumpSerials` wird gelesen oder geändert. Die Liste wird im aktuellen Zustand BASIC runtime gespeichert. Wenn serial mit dem aktuellen gump übereinstimmt, gibt der nachfolgende `UO.GetGumpInfo(index)` ein leeres Array zurück. Der Befehl schließt gump nicht und ändert nicht die Liste der sichtbaren Fenster. `UO.ClearGumpsIgnore()` löscht Ausnahmen für serial und ID.

```csharp
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Externes Befehlsergebnis: `Unit`. Durch das Hinzufügen von serial wird das Fenster nicht geschlossen und es wird auch nicht bestätigt, dass der Server es verarbeitet hat.


## Beispiele

### Schließen Sie gump mit serial 1073741824 aus dem Ergebnis von UO.GetGumpInfo aus.

```vb
# Schließen Sie gump mit serial 1073741824 aus dem Ergebnis von UO.GetGumpInfo aus.
#
# Fügt serial gump zur lokalen Ausschlussliste hinzu, die von `UO.GetGumpInfo` verwendet wird.
#
# `Unit`. Durch das Hinzufügen von serial wird das Fenster nicht geschlossen und es wird auch
# nicht bestätigt, dass der Server es verarbeitet hat.

SUB Main()
    # Schließen Sie gump mit serial 1073741824 aus dem Ergebnis von UO.GetGumpInfo aus.

    # Schließen Sie gump mit serial 1073741824 aus dem Ergebnis von UO.GetGumpInfo aus.
    UO.AddGumpIgnoreBySerial(1073741824)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Schließen Sie gump mit serial 1073741824 aus dem Ergebnis von UO.GetGumpInfo aus.

### Übergeben Sie serial aus der Variablen.

```vb
# Übergeben Sie serial aus der Variablen.
#
# Fügt serial gump zur lokalen Ausschlussliste hinzu, die von `UO.GetGumpInfo` verwendet wird.
#
# `Unit`. Durch das Hinzufügen von serial wird das Fenster nicht geschlossen und es wird auch
# nicht bestätigt, dass der Server es verarbeitet hat.

SUB Main()
    # Übergeben Sie serial aus der Variablen.

    # Übergeben Sie serial aus der Variablen.
    VAR ignoredSerial = 1073741824
    UO.AddGumpIgnoreBySerial(ignoredSerial)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Übergeben Sie serial aus der Variablen.

### Schließen Sie zwei serial gump von der Ausstellung von GetGumpInfo aus.

```vb
# Schließen Sie zwei serial gump von der Ausstellung von GetGumpInfo aus.
#
# Fügt serial gump zur lokalen Ausschlussliste hinzu, die von `UO.GetGumpInfo` verwendet wird.
#
# `Unit`. Durch das Hinzufügen von serial wird das Fenster nicht geschlossen und es wird auch
# nicht bestätigt, dass der Server es verarbeitet hat.

SUB Main()
    # Schließen Sie zwei serial gump von der Ausstellung von GetGumpInfo aus.

    # Schließen Sie zwei serial gump von der Ausstellung von GetGumpInfo aus.
    UO.AddGumpIgnoreBySerial(1073741824)
    UO.AddGumpIgnoreBySerial(1073741825)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Schließen Sie zwei serial gump von der Ausstellung von GetGumpInfo aus.

---

[ru](API-UO-AddGumpIgnoreBySerial) · [en](API-UO-AddGumpIgnoreBySerial-en) · [uk](API-UO-AddGumpIgnoreBySerial-uk) · [de](API-UO-AddGumpIgnoreBySerial-de) · [fr](API-UO-AddGumpIgnoreBySerial-fr) · [it](API-UO-AddGumpIgnoreBySerial-it) · [es](API-UO-AddGumpIgnoreBySerial-es) · [zh-tw](API-UO-AddGumpIgnoreBySerial-zh-tw) · [ja](API-UO-AddGumpIgnoreBySerial-ja) · [ko](API-UO-AddGumpIgnoreBySerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
