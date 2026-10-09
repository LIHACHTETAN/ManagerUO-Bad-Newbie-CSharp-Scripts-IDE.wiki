# UO.CloseMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Bricht alle aktiven alten Servermenüs über CancelForYoko ab.

## Genaue Syntax

```text
UO.CloseMenu() -> Unit
```

## Parameter

Keine Parameter.

## Rückgabewert

Unit – Es gibt keinen Rückgabewert.

## Verhalten

- Durchläuft den Snapshot ServerMenus und verwirft jedes Modell. Löscht automatische menu hooks nicht und schließt keine zufälligen gump/interface-Fenster.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Bricht alle aktiven alten Servermenüs über CancelForYoko ab. Zu diesem Zeitpunkt werden `CloseMenu` aufgerufen. Durchläuft den Snapshot ServerMenus und verwirft jedes Modell. Löscht automatische menu hooks nicht und schließt keine zufälligen gump/interface-Fenster.

```csharp
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. CloseMenu

Die `CloseMenu`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public void CloseMenu() => Invoke(() =>
        {
            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())
                menu.CancelForYoko();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CloseMenu`.

Ergebnis des externen Befehls: Unit – kein Rückgabewert.


## Beispiele

### Offene Menüs abbrechen

```vb
# Offene Menüs abbrechen
#
# Bricht alle aktiven alten Servermenüs über CancelForYoko ab.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die Stornierung gilt für alte MenuGump/Server-Menüs.

    # Die Stornierung gilt für alte MenuGump/Server-Menüs.
    UO.CloseMenu()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Stornierung gilt für alte MenuGump/Server-Menüs.

### Entfernen Sie hooks und brechen Sie das Menü ab

```vb
# Entfernen Sie hooks und brechen Sie das Menü ab
#
# Bricht alle aktiven alten Servermenüs über CancelForYoko ab.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Die automatische Auswahl und das Öffnen von Menüs werden durch separate Befehle verwaltet.

    # Die automatische Auswahl und das Öffnen von Menüs werden durch separate Befehle verwaltet.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die automatische Auswahl und das Öffnen von Menüs werden durch separate Befehle verwaltet.

### Nach Besichtigung abbrechen

```vb
# Nach Besichtigung abbrechen
#
# Bricht alle aktiven alten Servermenüs über CancelForYoko ab.
#
# Unit – Es gibt keinen Rückgabewert.

SUB Main()
    # Auch nach Abbruch des Menüs wird ein Schnappschuss der Liste in items gespeichert.

    # Auch nach Abbruch des Menüs wird ein Schnappschuss der Liste in items gespeichert.
    VAR items = UO.GetLastMenuItems()
    UO.Print(STR(GetArrayLength(items)))
    UO.CloseMenu()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Auch nach Abbruch des Menüs wird ein Schnappschuss der Liste in items gespeichert.

---

[ru](API-UO-CloseMenu) · [en](API-UO-CloseMenu-en) · [uk](API-UO-CloseMenu-uk) · [de](API-UO-CloseMenu-de) · [fr](API-UO-CloseMenu-fr) · [it](API-UO-CloseMenu-it) · [es](API-UO-CloseMenu-es) · [zh-tw](API-UO-CloseMenu-zh-tw) · [ja](API-UO-CloseMenu-ja) · [ko](API-UO-CloseMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
