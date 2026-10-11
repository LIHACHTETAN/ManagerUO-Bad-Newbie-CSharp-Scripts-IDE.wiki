[Українська](API-UO-VendorMenu) · [Русский](RU-API-UO-VendorMenu) · [English](EN-API-UO-VendorMenu) · [Deutsch](DE-API-UO-VendorMenu) · [Français](FR-API-UO-VendorMenu) · [Italiano](IT-API-UO-VendorMenu) · [Español](ES-API-UO-VendorMenu) · [繁體中文](ZH-TW-API-UO-VendorMenu) · [日本語](JA-API-UO-VendorMenu) · [한국어](KO-API-UO-VendorMenu)

# UO.VendorMenu

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.VendorMenu(object? arg0);
void UO.VendorMenu(object? arg0, object? arg1);
```

Verwendet einen Verkäufer oder registriert einen permanenten Menü-Hook.

## Parameter

- `vendor` – Formular mit einem Argument: serial/Alias ​​des Verkäuferobjekts.
- `menu` – Ein Formular mit zwei Argumenten: einem Titel und einem Menüelement, beide als Text. Dies ist eine andere Operation; das erste Argument ist nicht serial.
- `choice` – Ein Formular mit zwei Argumenten: einem Titel und einem Menüelement, beide als Text. Dies ist eine andere Operation; das erste Argument ist nicht serial.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Ein Argument nennt Bridge.UseObject. Die beiden Argumente rufen „bridge.AddMenuHook(menu,choice,true)“ auf, wobei „true“ einen wiederholbaren Hook bedeutet.
- Kauft oder verkauft nicht automatisch. Das Öffnen und Auswählen von Menüs wird vom Server bestimmt; Der registrierte Hook wirkt auf die nächsten passenden Menüs, bis er abgebrochen wird.
- Bei Menü-/Auswahlformularen wählt der Manager das erste Menü aus, dessen Titel Eingabeaufforderung enthält, ohne Berücksichtigung der Groß- und Kleinschreibung; SessionMenu wählt das erste Element aus, dessen Name eine Auswahl enthält, wobei die Groß- und Kleinschreibung ebenfalls nicht berücksichtigt wird. Leerer Text ist für jeden geeignet; Numerischer Text ist ein Fragment des Namens, kein Index. Bei erfolgreicher Auswahl wird eine Antwort gesendet und das lokale Menü geschlossen. Ein einmaliger Hook wird erst nach erfolgreicher Auswahl gelöscht; Es bleibt ein permanenter Haken übrig.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Verwendet einen Verkäufer oder registriert einen permanenten Menü-Hook.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Ein Argument nennt Bridge.UseObject. Die beiden Argumente rufen „bridge.AddMenuHook(menu,choice,true)“ auf, wobei „true“ einen wiederholbaren Hook bedeutet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Kauft oder verkauft nicht automatisch. Das Öffnen und Auswählen von Menüs wird vom Server bestimmt; Der registrierte Hook wirkt auf die nächsten passenden Menüs, bis er abgebrochen wird.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```
