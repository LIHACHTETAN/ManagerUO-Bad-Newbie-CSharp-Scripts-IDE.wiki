[Українська](API-UO-WaitingForMenu) · [Русский](RU-API-UO-WaitingForMenu) · [English](EN-API-UO-WaitingForMenu) · [Deutsch](DE-API-UO-WaitingForMenu) · [Français](FR-API-UO-WaitingForMenu) · [Italiano](IT-API-UO-WaitingForMenu) · [Español](ES-API-UO-WaitingForMenu) · [繁體中文](ZH-TW-API-UO-WaitingForMenu) · [日本語](JA-API-UO-WaitingForMenu) · [한국어](KO-API-UO-WaitingForMenu)

# UO.WaitingForMenu

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.WaitingForMenu(object? delay);
int UO.WaitingForMenu(object? delay, object? menuCount);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu);
int UO.WaitingForMenu(object? delay, object? menuCount, object? blockMenu, object? menuName);
int UO.WaitingForMenu(object? delayValue, object? menuCountValue, object? blockMenuValue, object? menuNameValue, object? skillOrSerial);
```

Die erforderliche Anzahl an Servermenüauftritten ist begrenzt.

## Parameter

- `delay` – int-Timeout in Millisekunden, negativ wird zu 0. Auch bei 0 wird eine Prüfung durchgeführt.
- `delayValue` – int-Timeout in Millisekunden, negativ wird zu 0. Auch bei 0 wird eine Prüfung durchgeführt.
- `menuCount` – Optionale Anzahl von Auftritten, mindestens 1; Der Standardwert ist 1. Dies ist nicht die Anzahl der Menüpunkte.
- `menuCountValue` – Optionale Anzahl von Auftritten, mindestens 1; Der Standardwert ist 1. Dies ist nicht die Anzahl der Menüpunkte.
- `blockMenu` – Eine optionale Zahl ungleich Null schließt das Menü, wenn die Bedingung erfüllt ist; 0 verlässt ihn.
- `blockMenuValue` – Eine optionale Zahl ungleich Null schließt das Menü, wenn die Bedingung erfüllt ist; 0 verlässt ihn.
- `menuName` – Optionaler genauer Titel, Groß- und Kleinschreibung beachten; leer erlaubt jedem.
- `menuNameValue` – Optionaler genauer Titel, Groß- und Kleinschreibung beachten; leer erlaubt jedem.
- `skillOrSerial` – Optionales letztes Argument: TriggerWaitAction kann zuerst die Fertigkeit mit dem Namen oder das Objekt mit dem Namen serial verwenden. Standardmäßig ist 0 keine Aktion.

## Rückgabewert

Numerisches Flag int: 1 – mindestens menuCount verschiedene Vorkommen werden bemerkt und das letzte hat den gewünschten Titel; 0 – Zeitüberschreitung. Das vorhandene Menü kann sofort gezählt werden.

## Verhalten

- Nach TriggerWaitAction steht GetLastMenuIdentity; Die neue Identität erhöht den Zähler. Eine leere Identität setzt den Speicher der vorherigen zurück, sodass dasselbe Menü nach dem Schließen/Neuöffnen erneut gezählt werden kann.
- Der Zähler wird bei einer neuen Menü-ID geprüft. Die native Engine erhält bei einer Menüänderung ein Signal. Bei einem Treffer schließt blockMenu das Menü, wenn der Wert ungleich null ist. Der gesamte Titel wird unter Beachtung der Groß- und Kleinschreibung verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.WaitingForMenu(3000);
UO.Print("WaitingForMenu: " + Convert.ToString(result));
```

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Die erforderliche Anzahl an Servermenüauftritten ist begrenzt.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Nach TriggerWaitAction steht GetLastMenuIdentity; Die neue Identität erhöht den Zähler. Eine leere Identität setzt den Speicher der vorherigen zurück, sodass dasselbe Menü nach dem Schließen/Neuöffnen erneut gezählt werden kann.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Zähler wird bei einer neuen Menü-ID geprüft. Die native Engine erhält bei einer Menüänderung ein Signal. Bei einem Treffer schließt blockMenu das Menü, wenn der Wert ungleich null ist. Der gesamte Titel wird unter Beachtung der Groß- und Kleinschreibung verglichen.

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

### `UO.WaitingForMenu(delay)` — `UO.WaitingForMenu(Any)`

**Parameter:** `delay` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](DE-Runtime-Helpers-C#helper-c266c0e309441c25).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](DE-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay) => WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

### `UO.WaitingForMenu(delay, menuCount)` — `UO.WaitingForMenu(Any,Any)`

**Parameter:** `delay` (Any), `menuCount` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](DE-Runtime-Helpers-1#helper-1d8ff5e268bceb82).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](DE-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount) => WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

### `UO.WaitingForMenu(delay, menuCount, blockMenu)` — `UO.WaitingForMenu(Any,Any,Any)`

**Parameter:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](DE-Runtime-Helpers-4#helper-4e33d14c3de6e531).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](DE-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```

### `UO.WaitingForMenu(delay, menuCount, blockMenu, menuName)` — `UO.WaitingForMenu(Any,Any,Any,Any)`

**Parameter:** `delay` (Any), `menuCount` (Any), `blockMenu` (Any), `menuName` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](DE-Runtime-Helpers-1#helper-16bd62baa91c74d2).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](DE-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName) => WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero);
```

### `UO.WaitingForMenu(delayValue, menuCountValue, blockMenuValue, menuNameValue, skillOrSerial)` — `UO.WaitingForMenu(Any,Any,Any,Any,Any)`

**Parameter:** `delayValue` (Any), `menuCountValue` (Any), `blockMenuValue` (Any), `menuNameValue` (Any), `skillOrSerial` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](DE-Runtime-Helpers-6#helper-60bebe6b17e89fb4).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(delayValue)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `menuNameValue.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](DE-Runtime-Helpers-4#helper-4b34b4cd7f79f627): `TriggerWaitAction(skillOrSerial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuIdentity`](DE-Runtime-Helpers-B#helper-b1dc7714eb69ca02): `bridge.GetLastMenuIdentity()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`](DE-Runtime-Helpers-D#helper-de73435894a0a88c): `bridge.GetLastMenuCaption()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](DE-Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](DE-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(Math.Min(25, Math.Max(1, delay)))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial)

        {

            int delay = Math.Max(0, NumberConversions.ToInt(delayValue));

            int requiredMenuCount = Math.Max(1, NumberConversions.ToInt(menuCountValue));

            bool blockMenu = NumberConversions.ToInt(blockMenuValue) != 0;

            string expectedName = menuNameValue.ToString() ?? string.Empty;

            DateTime deadline = timeSource.Now.AddMilliseconds(delay);

            string previousIdentity = string.Empty;

            int observedMenuCount = 0;



            TriggerWaitAction(skillOrSerial);



            do

            {

                string identity = bridge.GetLastMenuIdentity() ?? string.Empty;

                if (identity.Length == 0)

                {

                    // Reset between server menus so an identical menu opened again

                    // still counts as a new appearance.

                    previousIdentity = string.Empty;

                }

                else if (!identity.Equals(previousIdentity, StringComparison.Ordinal))

                {

                    previousIdentity = identity;

                    observedMenuCount++;

                    string caption = bridge.GetLastMenuCaption() ?? string.Empty;

                    bool nameMatches = expectedName.Length == 0

                        || caption.Equals(expectedName, StringComparison.Ordinal);

                    if (observedMenuCount >= requiredMenuCount && nameMatches)

                    {

                        if (blockMenu)

                            bridge.CloseMenu();

                        return 1;

                    }

                }



                if (timeSource.Now >= deadline)

                    break;

                bridge.Wait(Math.Min(25, Math.Max(1, delay)));

            }

            while (true);



            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
