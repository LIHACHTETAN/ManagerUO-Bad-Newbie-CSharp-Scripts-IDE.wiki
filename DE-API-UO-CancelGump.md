[Українська](API-UO-CancelGump) · [Русский](RU-API-UO-CancelGump) · [English](EN-API-UO-CancelGump) · [Deutsch](DE-API-UO-CancelGump) · [Français](FR-API-UO-CancelGump) · [Italiano](IT-API-UO-CancelGump) · [Español](ES-API-UO-CancelGump) · [繁體中文](ZH-TW-API-UO-CancelGump) · [日本語](JA-API-UO-CancelGump) · [한국어](KO-API-UO-CancelGump)

# UO.CancelGump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.CancelGump();
void UO.CancelGump(object? gumpId);
```

Schließt den ausgewählten Server-Gump über einen kompatiblen Resolver CloseSimpleGump.

## Parameter

- `gumpId` – Optionaler int/numerischer Wert. Der Resolver sucht zunächst nach einem passenden Server/Lokal serial und dann nach dem Server-Gump-Index. Ohne Argument wird -1 übergeben und der letzte Gump ausgewählt.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Ein Argument namens gumpId garantiert nicht, dass nur ID gesucht wird. CloseGumpUnsafe für Server-Gump sendet die Schaltfläche 0 und löscht dann das lokale Fenster. Wenn kein Gump gefunden wird, gibt es keine Aktion. Dies ist weder CancelMenu, noch löscht es das ausstehende WaitGump.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CancelGump");
UO.CancelGump();
```

### 1. Letzte Lücke schließen – direktes Skript

**Parameter und Ablauf:**

- Das Formular ohne Argument wählt den neuesten verfügbaren Server-Gump aus.

```csharp
UO.CancelGump();
```

### 2. Gump mit bekannter ID-Skriptfunktion schließen

**Parameter und Ablauf:**

- Es wird der tatsächliche ID des ersten Gumps verwendet; Die Liste kann sich zwischen Anrufen ändern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Expliziter letzter Index – Skriptklasse

**Parameter und Ablauf:**

- Der Wert -1 wählt explizit den letzten Gump im Resolver aus.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.CancelGump(-1);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

### `UO.CancelGump()` — `UO.CancelGump()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-9#helper-90d06d1767bfe638).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](DE-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

### `UO.CancelGump(gumpId)` — `UO.CancelGump(Any)`

**Parameter:** `gumpId` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-9#helper-90d06d1767bfe638).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](DE-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
