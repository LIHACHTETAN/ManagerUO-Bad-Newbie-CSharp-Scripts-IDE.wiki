[Українська](API-UO-Connect) · [Русский](RU-API-UO-Connect) · [English](EN-API-UO-Connect) · [Deutsch](DE-API-UO-Connect) · [Français](FR-API-UO-Connect) · [Italiano](IT-API-UO-Connect) · [Español](ES-API-UO-Connect) · [繁體中文](ZH-TW-API-UO-Connect) · [日本語](JA-API-UO-Connect) · [한국어](KO-API-UO-Connect)

# UO.Connect

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Connect();
```

Fordert eine Verbindung oder erneute Verbindung der aktuellen Clientsitzung an.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Ruft in einer Managersitzung SessionControl.RequestConnect auf. Im Standalone-Client bleibt die aktive/vorbereitete Verbindung unverändert.
- Für GameScene ist eine gespeicherte Wiederverbindung geplant, um die Szene während der Aktualisierung nicht zu verändern. In LoginScene werden das aktuelle Konto und das gespeicherte Passwort verwendet, Reconnect aktiviert und Connect mit dem gespeicherten Shard/Charakter aufgerufen, auch wenn die automatische Reconnect-Funktion deaktiviert ist.
- Das Team wartet nicht darauf, die Welt zu betreten. Überprüfen Sie UO.Connected nach einer separaten Wartezeit, ob für weitere Aktionen eine Verbindung erforderlich ist.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Connect – direktes Skript

**Parameter und Ablauf:**

- Durch den Anruf wird lediglich eine Verbindung aufgebaut.

```csharp
UO.Connect();
```

### 2. Verbinden, wenn keine Verbindung besteht – Skriptfunktion

**Parameter und Ablauf:**

- Durch die Überprüfung kann eine erneute Anfrage vermieden werden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Status später prüfen – Skriptklasse

**Parameter und Ablauf:**

- Das Warten von 1000 ms garantiert keinen Eintritt; Die Ausgabe zeigt das tatsächliche aktuelle Flag.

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
